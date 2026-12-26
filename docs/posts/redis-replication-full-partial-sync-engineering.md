---
title: Redis 主从复制工程实践：全量同步、复制积压缓冲区与复制风暴治理
date: 2026-12-26
category: 后端开发
cover: /covers/backend.svg
tags: [redis, 主从复制, 高可用, psync, 复制积压缓冲区, 读写分离, 缓存]
excerpt: "Redis 主从复制默认是异步的：主节点把写命令流持续发给副本，断线时先用 repl_backlog 做部分重同步，补不上才退回全量 RDB。真正决定生产稳定性的，是 replid 与 offset 的匹配规则、两个 buffer 的分工、全量同步风暴的治理，以及 WAIT 与 min-replicas 能保证什么、不能保证什么。本文以 Redis Open Source 8.8 为基线，把复制链路拆到可观测、可调优、可排障。"
---

# Redis 主从复制工程实践：全量同步、复制积压缓冲区与复制风暴治理

<img src="/images/posts/redis-replication-full-partial-sync-engineering-knowledge-map.png" alt="Redis 主从复制工程实践：全量同步、复制积压缓冲区与复制风暴治理知识串联图" style="border-radius: 10px;" />

Redis 主从复制默认是异步的：主节点把写命令流持续发给副本，断线时先用 repl_backlog 做部分重同步，补不上才退回全量 RDB。真正决定生产稳定性的，是 replid 与 offset 的匹配规则、两个 buffer 的分工、全量同步风暴的治理，以及 WAIT 与 min-replicas 能保证什么、不能保证什么。本文以 Redis Open Source 8.8 为基线，把复制链路拆到可观测、可调优、可排障。

> 本文基线：Redis Open Source **8.8**（2026-05-25 GA）的 `redis.conf` 复制段、`src/replication.c`、`src/server.c`、`src/config.c` 源码，以及 redis.io 官方 Replication、INFO、WAIT、REPLICAOF 命令文档；**事实核对日期 2026-12-26**。Sentinel 与 Cluster 的选主和故障转移策略属于另一层，本文只在必要处点到，不展开其投票细节。

## 一、先说结论

1. **复制默认异步**：主节点收到写命令、执行完就返回客户端，不等副本确认；副本每秒用 `REPLCONF ACK <offset>` 汇报自己的进度。主节点知道谁跟上了，但不会主动等。
2. **同步只有两条路**：`PSYNC` 能匹配上历史就 `+CONTINUE`（部分重同步），只补差异命令；匹配不上就 `+FULLRESYNC`（全量重同步），fork 出 RDB 整包发送。
3. **两个 buffer 管两件不同的事**：`repl_backlog` 是主节点唯一一份的环形历史，决定断线后能不能续传；replication buffer 是每个副本一条的客户端输出缓冲，决定全量或写入高峰时这个副本会不会被踢掉。
4. **`repl-backlog-size` 默认只有 1mb**：对写入稍高的实例，一次短断连就可能把历史覆盖掉，于是“网络抖一下”变成“全量同步风暴”。
5. **全量同步不是免费的**：fork 带来的 COW 内存压力、RDB 传输带宽、副本加载期间阻塞、大量副本同时重连，这四件事叠在一起才是雪崩风险。
6. **`WAIT` 和 `min-replicas-to-write` 只是收敛丢写窗口，不是强一致**：它们提高“故障时那个写还在”的概率，但不把 Redis 变成 CP 系统；故障转移仍可能丢失已确认的写。
7. **可观测优先看五个信号**：`master_link_status`、副本 `state`、副本 `lag`、`repl_backlog_histlen/repl_backlog_size`、副本输出缓冲区是否接近上限。

**一句话结论：主从复制的主线是“先续传、后全量；主节点异步、副本报进度；积压够大才有资格续传，副本够健康才允许继续写”。**

## 二、完整分类：理解主从复制的六个维度

先把地图画全，避免把“主从复制”等同于“配一行 `replicaof`”。

| 维度 | 可选形态 | 说明 | 主要代价或边界 |
| --- | --- | --- | --- |
| 部署拓扑 | 单主多从、链式（副本再挂副本）、主从 + Sentinel、Cluster 分片内主从 | 主节点收写并广播复制流；副本只读提供服务或作为备份 | 链式省主节点带宽但延迟叠加；Sentinel / Cluster 负责选主，不改变复制是异步的 |
| 同步方式 | 全量重同步、部分重同步（旧版 `SYNC` 仅全量，已不用于新版本） | 断线重连先尝试部分重同步，失败才全量 | 全量成本高；部分重同步依赖 backlog 与 replid 匹配 |
| RDB 传输方式 | 磁盘中转、无盘直传 socket（`repl-diskless-sync`） | 主节点 fork 子进程产生 RDB 后落盘再发，或直接写 socket | 无盘更快但同一轮只能服务当前批次副本；磁盘中转可排队共享一份 RDB |
| 副本加载方式 | `repl-diskless-load`：`disabled` / `swapdb` / `flushdb` / `on-empty-db` | 副本收到 RDB 后是先落盘再读，还是边收边解析 | 边收边解析省磁盘但可能双倍内存或清空旧数据 |
| 确认与写入约束 | 默认异步、`WAIT`、`min-replicas-to-write` + `min-replicas-max-lag` | 控制主节点在什么条件下才认为写“足够安全” | 提高了数据安全，代价是延迟或可用性 |
| 传播内容 | 写命令、过期/淘汰产生的 `DEL`、Lua 脚本效果、事务、主节点周期性 `PING` | 复制流是标准 Redis 协议的命令流，不是逻辑日志 | 副本按命令重放，双方数据集必须按相同规则处理 |
| 观测与运维 | `INFO replication`、`ROLE`、`repl-backlog-*`、`client-output-buffer-limit`、`replica-priority`、`replica-announced`、`replica-announce-ip/port` | 判断链路、延迟、同步风暴和选主资格 | 字段随版本增删，解析要容忍未知字段 |

下面按这条主线展开：**全量 → 部分 → 传播与确认 → 故障边界 → Java 落地**。

## 三、一次复制的全生命周期：从 `REPLICAOF` 到命令传播

### 1. 配置入口

```ini
# 副节点 redis.conf：把本实例设为指定主节点的副本
replicaof 10.0.0.11 6379
```

运行时也可以执行 `REPLICAOF 10.0.0.11 6379`。已经是从节点时切换主节点，会用新主的数据覆盖旧数据集；`REPLICAOF NO ONE` 则是解除复制、把自己变成主节点，且保留已有数据。

### 2. 握手与同步决策

副本连上主节点后，先打招呼，再请求同步：

```mermaid
flowchart LR
  A["副本发起握手<br/>REPLCONF + PSYNC"] --> B{"主节点能否匹配<br/>replid 与 offset"}
  B -->|能：差异仍在备份缓冲区| C["+CONTINUE<br/>只发缺失命令"]
  B -->|不能：replid 不认识或 offset 已被覆盖| D["+FULLRESYNC<br/>fork 生成 RDB"]
  D --> E["传输 RDB<br/>同时写入该副本的缓冲区"]
  E --> F["副本加载 RDB<br/>再消化缓冲区中的命令"]
  C --> G["online：复制流持续传播"]
  F --> G
  G --> H["副本周期性 REPLCONF ACK"]
```

各步骤拆开看：

| 步骤 | 方向 | 报文或动作 | 说明 |
| --- | --- | --- | --- |
| 1. 上报端口 | 副本 → 主 | `REPLCONF listening-port <port>` | 主节点据此在 `INFO replication` 与 `ROLE` 里展示副本地址；配置了 `replica-announce-ip` 时还会上报 `ip-address` |
| 2. 声明能力 | 副本 → 主 | `REPLCONF capa eof capa psync2` | `eof` 表示支持无盘/EOF 分隔的 RDB 传输；`psync2` 表示理解 `+CONTINUE <new replid>` |
| 3. 请求同步 | 副本 → 主 | `PSYNC <replid> <offset>` | 首次连接携带 `? -1`，主节点必然返回全量 |
| 4. 主节点决策 | 主 → 副本 | `+FULLRESYNC <replid> <offset>` 或 `+CONTINUE [replid]` | 前者进入全量同步；后者只传缺失部分 |
| 5. 全量传输 | 主 → 副本 | RDB 文件（落盘后发送，或直接写 socket） | 期间主节点不阻塞，新写命令进入该副本的复制缓冲区 |
| 6. 副本上线 | 副本 → 主 | `REPLCONF ACK <offset>` | 主节点收到首个 ACK 后才把副本状态置为 `online` |
| 7. 持续传播 | 主 → 副本 | 写命令流，以及每 `repl-ping-replica-period`（默认 10 秒）一次 `PING` | 副本周期回 ACK；主节点复制超时 `repl-timeout` 默认 60 秒 |

这也是为什么排查复制问题不能只看“有没有配 `replicaof`”：握手、决策、传输、加载、传播五个阶段各有自己的失败方式。

## 四、全量同步：一次 RDB 交付的成本与边界

全量同步要解决的是“副本手上没有可复用的历史”——首次连接、`replid` 对不上、offset 已被 backlog 覆盖，都走这条路。

### 1. 主节点侧：fork、RDB 与复制缓冲区

主节点启动一个后台保存进程（`BGSAVE` 路径的 fork）生成 RDB，同时继续处理客户端写命令，把这些新命令写入该副本对应的 replication buffer；RDB 传完后，再把缓冲区里的命令作为命令流发给副本。**主节点在同步期间不阻塞**，但 fork 会造成短暂停顿，写多的实例还要承担写时复制（COW）带来的额外内存。

如果多个副本同时请求全量同步，主节点**只做一次后台保存**，让这些副本共享同一份 RDB 文件。这一点在批量重启副本时尤其重要。

### 2. 磁盘中转还是无盘直传

```ini
# 8.8 默认开启无盘复制：子进程直接写 socket，不落盘
repl-diskless-sync yes
# 收到第一个请求后等 5 秒，让更多副本凑成一批
repl-diskless-sync-delay 5
# 0 表示不设副本数量上限，等满整个延迟窗口
repl-diskless-sync-max-replicas 0
```

两者的差别不只是“省不省磁盘”：

| 方式 | 批次行为 | 适合场景 | 风险 |
| --- | --- | --- | --- |
| 磁盘中转 | 生成期间新来的副本可以排队，共用同一份 RDB | 副本多、磁盘快、希望一批带完 | 磁盘慢时生成和维护文件压力大；占用磁盘空间 |
| 无盘直传 | 传输一旦开始，新到达的副本只能等下一轮 RDB | 磁盘慢、网络带宽大 | 每次传输窗口只服务一批连接；需 `capa eof` 支持 |

注意：`repl-diskless-sync-delay` 的等待会直接体现在“从发出 `REPLICAOF` 到副本开始全量传输”的耗时里，不是复制坏了。

### 3. 副本侧：RDB 怎么接收和加载

副本收到 RDB 后有四种处理方式，由 `repl-diskless-load` 控制：

| 取值 | 行为 | 代价 |
| --- | --- | --- |
| `disabled`（默认） | 先把 RDB 存到磁盘，再加载 | 磁盘写和加载耗时都会计入同步时长 |
| `swapdb` | 直接解析 socket，期间保留旧数据集在内存 | 新旧两份数据同时占内存，内存不足会被 OOM |
| `flushdb` | 解析前清空旧数据集 | 边收边解析失败时会丢掉原有数据 |
| `on-empty-db` | 仅当本地为空时才用无盘加载，否则走落盘 | 更安全，但首次同步之外仍按落盘路径走 |

无论哪种方式，**加载新 RDB 都在主线程完成，期间副本会阻塞并拒绝连接**。数据集越大，副本“失联”的窗口越长，要按数据集大小评估。

### 4. 8.x 的并行传输：RDB 与命令流同时走

Redis 8.0 起新增 `replica-full-sync-buffer-limit`：全量同步时，主节点可以一面发 RDB，一面把复制流发给副本，由副本自己在加载 RDB 之前先把复制流攒起来，加载完后再回放。值为 `0` 时继承主节点 `client-output-buffer-limit` 对副本类的硬上限。

配套的可观测字段也在 `INFO replication` 里：

- 副本侧：`replica_full_sync_buffer_size`、`replica_full_sync_buffer_peak`
- 主节点的副本状态：同步过程中会出现 `state=send_bulk_and_stream`，而不仅是 `send_bulk`

这条优化把“缓冲新命令”的责任从主节点部分转移到了副本；但要算清楚副本的可用内存，否则解析完 RDB 还没回放缓冲区就可能被内存打满。

### 5. 缓冲区溢出：副本被踢掉，然后再次全量

主节点为每个副本维护客户端输出缓冲区，副本类连接的默认限额是：

```ini
# <class> <hard limit> <soft limit> <soft seconds>
client-output-buffer-limit replica 256mb 64mb 60
```

硬上限 256mb 立即断开；软上限 64mb 且连续 60 秒超过也会断开。副本一旦因输出缓冲区溢出被断开，重连时它的 offset 很可能已经落在 backlog 之外，于是**又一次进入全量同步**——这是“越同步越糟”的典型死循环。

### 6. 全量同步风暴的成因与治理

| 成因 | 现象 | 治理 |
| --- | --- | --- |
| `repl-backlog-size` 太小 | 一次短暂网络抖动后所有副本都要求全量 | 按写入流速率 × 可容忍断连时间扩容 |
| 大量副本同时重启 | 主节点单次 fork + 大量连接同时涌入 | 副本错峰重启；利用无盘延迟窗口或磁盘中转排队共享 RDB |
| 副本输出缓冲区太小 | 大写入或慢副本持续被断开重连 | 评估写入峰值与副本消费能力，调整 `client-output-buffer-limit` 并监控 |
| 链式或跨机房复制串行放大 | 延迟叠加，重连放大 | 控制链式层级；跨机房单独评估带宽与优先级 |
| 数据集过大导致加载时间长 | 副本反复在“同步中”与“阻塞”间徘徊 | 评估加载耗时窗口，避开业务高峰做切换和扩容 |

要说明一点：在 `redis.conf` 的复制段里没有“复制流限速”这类指令，需要限速或错峰时，应从部署层（网络 QoS、变更窗口、副本批次）解决，而不是找一个不存在的开关。

## 五、部分重同步：replid、offset 与两个 buffer

部分重同步是主从复制的“续传机制”，能不能续传由三个东西决定：**复制历史标识（replid）、复制偏移量（offset）、主节点的积压缓冲区（backlog）**。

### 1. `(replid, offset)` 标识数据集的一个精确版本

- 每个 Redis 主实例维护一个 `replication id`，用来标记某段数据集历史；副本握手后继承主节点的 replid。
- 每发出一个字节的复制流，offset 就加一；即使当前没有任何副本连接，主节点的 offset 也会继续增长。
- 两个实例的 `(replid, offset)` 相同，就意味着数据集完全一致；同 replid 不同 offset 时，offset 小的一方补几个命令即可追上。

为了在故障转移后还能续传，实例会保留两个 replid：

- `master_replid`：当前主 ID；
- `master_replid2`：第二 ID；副本被提升为主节点时，先把旧主 ID 记到第二 ID，并记录切换点的 offset（`second_repl_offset`），再生成新的随机主 ID。

于是其他副本连到新主节点时，拿着旧主的 replid 和 offset 来 `PSYNC`，只要 offset 不超过 `second_repl_offset` 且击中了新主的第二 ID，依然可以续传，不必全量。这也是“选了新主之后从节点不用把整个数据集再传一遍”的原因。

### 2. PSYNC 能否命中，取决于三种匹配结果

| 场景 | 结果 |
| --- | --- |
| replid 等于 `master_replid`，且 offset 落在 backlog 有效范围内 | `+CONTINUE`，发送缺失的字节区间 |
| replid 等于 `master_replid2`，且 offset 不超过 `second_replid_offset` | `+CONTINUE`，用于故障转移后续传 |
| replid 不认识，或 offset 已被环形缓冲覆盖 / offset 大于主节点当前 offset | `+FULLRESYNC`，退回全量 |

### 3. `repl_backlog`：主节点唯一一份的环形历史

- 它是一个**环形缓冲区**，记录主节点最近一段复制流，用于断线后补差。
- 一个主节点**只分配一份**，且只有在至少有一个副本连接时才分配。
- 默认 `repl-backlog-size 1mb`；写满后覆盖最旧的数据，被覆盖的 offset 就只能走全量。
- 默认 `repl-backlog-ttl 3600`：主节点在没有副本连接 1 小时后释放 backlog；设为 0 表示永不释放。
- **副本不会因为超时释放自己的 backlog**，因为它们可能被提升为主节点，需要保留与旧历史续传的能力。
- 该参数可在运行期通过 `CONFIG SET` 调整，不用重启。

### 4. replication buffer 与 repl_backlog 的区别

这是面试和排障都最容易混的一对：

| 对比项 | repl_backlog | replication buffer（副本客户端输出缓冲区） |
| --- | --- | --- |
| 出现阶段 | 增量复制阶段，断线续传用 | 全量同步阶段和增量复制阶段都存在 |
| 数量 | 每个主节点一份 | 每个连接的副本各一份 |
| 满了以后 | 环形覆盖最旧数据，副本 offset 落到区间外就退化成全量 | 连接被主节点断开，副本重连后大概率再次全量 |
| 关键配置 | `repl-backlog-size`、`repl-backlog-ttl` | `client-output-buffer-limit replica`、`replica-full-sync-buffer-limit` |
| 观测方式 | `repl_backlog_active/size/first_byte_offset/histlen` | `slaveN` 状态、客户端缓冲区指标、`replica_full_sync_buffer_size/peak` |

### 5. backlog 要设多大：用数据算，而不是拍脑袋

估算只需要三个量：

```
所需 backlog ≥ 复制流写入速率 × 可容忍的最长断连时间 × 冗余系数
```

- **复制流速率**：隔 60 秒采两次主节点 `master_repl_offset`，差值除以 60，得到字节/秒。
- **可容忍断连时间**：一次发布重启、网络割接或主从切换通常持续的时间，再乘 1.5~2 倍冗余。
- **反例计算**：若采样得到写流约 3 MB/s，希望断连 10 分钟仍能续传，则至少需要 3 MB/s × 600 s = 1800 MB，取 2 GB 才留有余量；默认 1 MB 在这种负载下几乎是“任何断连都全量”。

实际运行中不需要猜，直接盯 `INFO replication` 的 `repl_backlog_histlen` 与 `repl_backlog_size`：histlen 逼近 size 就说明历史快被覆盖了，该扩容了。

### 6. 还有哪些情况会让部分重同步失效

- 主节点重启（RDB/AOF 恢复后 replid 变化，副本拿旧 replid 来对不上）。
- 副本被重新指向了另一个主节点（`REPLICAOF` 切换主），数据集会被替换。
- 副本以 **AOF** 方式重启：RDB 里会保存复制所需信息，因此优雅 `SHUTDOWN` 后重启可以续传；但 AOF 重启无法做部分重同步。
- 主节点 backlog 太小，或副本输出缓冲区溢出被踢，offset 落在可用区间之外。

## 六、命令传播、ACK 与一致性边界

### 1. 复制流传播的是什么

主节点不是发“逻辑变更日志”，而是把导致数据集变化的命令按原样或等价形式传播给副本，主要包括：

1. 客户端写命令（`SET`、`HSET`、`LPUSH`、`EXPIRE`、`DEL` 等）。
2. 过期键被删除、或键因内存淘汰被驱逐时，主节点合成的 `DEL` / `UNLINK` 命令。
3. Lua 脚本执行后产生的效果命令（`EVAL` 不是把整个脚本发给副本重跑，而是传播脚本产生的写命令）。
4. 事务相关的 `MULTI` / `EXEC` 以及事务内的写命令。
5. 主节点固定周期发出的 `PING`，以及副本 `WAIT` 时主节点发出的控制消息。

因为传播的是命令流，副本必须能对同一命令给出相同结果；这也是“可写副本可能导致数据分歧”的根源。

### 2. 过期键：副本不自己删，只在读时“当作已过期”

Redis 的副本不主动过期键，而是等主节点过期或淘汰后传播 `DEL`；在此之前，副本会用逻辑时钟判断，对**只读操作**把逻辑上已过期的键报告为不存在。Lua 脚本执行期间不会发生过期，相当于把时间冻结，保证主从执行同一脚本的输入一致。副本被提升为主节点后，才开始自己过期键。

### 3. ACK 与 lag：主节点眼中的“进度条”

- 副本在 `replicationCron` 中周期性发送 `REPLCONF ACK <offset>`，正常情况约每秒一次；故障转移期间调度会加快到 100 毫秒。
- 主节点在 `INFO replication` 的 `slaveN` 行里给出每个副本的 `ip`、`port`、`state`、`offset`、`lag`；其中 `lag` 是“距离上次收到该副本 ACK 的秒数”，只在副本 `online` 时计算。
- 副本状态取值：`wait_bgsave`（等待/生成 RDB）、`send_bulk`（传输 RDB）、`send_bulk_and_stream`（8.x 并行传输）、`online`。

所以 `slave0:ip=...,port=...,state=online,offset=...,lag=0` 这一行，比“复制看起来正常”可靠得多。

### 4. `WAIT`：让当前连接等 N 个副本确认

```text
WAIT numreplicas timeout
```

- 阻塞当前客户端，直到当前连接之前的写命令被至少 `numreplicas` 个副本确认，或到达 `timeout`（毫秒，`0` 表示一直等）。
- 返回值是**实际确认的副本数**；无论是否超时都返回这个数，客户端要自己判断是否达到期望值。
- 在 `MULTI` 事务或脚本等不允许阻塞的上下文中不会阻塞，而是立即返回当前确认数。
- `WAIT` 只针对当前连接上已发出的写；换连接、换客户端的写不享受这个保证。

`WAIT` 不会把 Redis 变成强一致系统。它提高的是“故障转移后那个写大概率还在”的概率，Sentinel 和 Cluster 在选主时会尽量挑 offset 最大的副本，但依然是 best-effort。

### 5. `min-replicas-to-write`：健康副本不够就拒绝写入

```ini
# 至少 1 个延迟不超过 10 秒的健康副本，主节点才接受写入；两个值任一为 0 都会关闭该特性
min-replicas-to-write 1
min-replicas-max-lag 10
```

不满足时主节点直接返回：

```text
(error) NOREPLICAS Not enough good replicas to write.
```

开启后，写入客户端会收到 `NOREPLICAS` 错误，业务要么失败要么重试。这是“确定性”的安全边界（宁可写失败也不写进可能丢失的分区），代价是失去部分可用性，必须和业务方一起定夺。

### 6. 副本读的边界与相关开关

| 配置 | 默认值 | 生产含义 |
| --- | --- | --- |
| `replica-read-only` | `yes`（2.6 起） | 副本拒绝写命令；只读只是防误操作，不是安全边界，`CONFIG`、`DEBUG` 等管理命令仍然可用 |
| `replica-serve-stale-data` | `yes` | 断链或同步中，副本仍用旧数据/空数据响应；设为 `no` 后除少数命令外一律返回 `MASTERDOWN` 错误 |
| `replica-ignore-maxmemory` | `yes`（5.0 起） | 副本忽略自身 `maxmemory`，过期和淘汰由主节点传播；副本内存可能高于配置值，要按主节点的淘汰节奏多留余量 |
| `replica-priority` | `100` | Sentinel 选主时的优先级，数字越小越优先；`0` 表示永不被提升 |
| `replica-announced` | `yes` | 设为 `no` 后 Sentinel 报告里不出现该副本，但 `replica-priority` 不为 0 时仍可被提升 |
| `propagation-error-behavior` | `ignore` | 重放复制流出错时默认忽略并继续；可选 `panic` / `panic-on-replicas`，官方计划未来收紧默认值 |
| `repl-disable-tcp-nodelay` | `no` | 设为 `yes` 合并 TCP 包、省带宽，但会增加主从延迟（Linux 默认配置下可达数十毫秒） |
| `repl-timeout` | `60` 秒 | 必须大于 `repl-ping-replica-period`（默认 10 秒），否则低流量时会误判超时 |
| `replica-full-sync-buffer-limit` | `0`（8.0 起） | 全量期间副本可缓冲的复制流上限，`0` 表示继承主节点的副本类输出缓冲硬上限 |

另外，**无盘复制带来的持久化风险要单独记住**：`repl-diskless-sync yes` 时副本不把 RDB 落盘，如果副本在故障转移后被提升、随后又重启，就可能因为本地没有 RDB 而丢失数据。生产上若依赖副本作为数据恢复来源，副本应保留 RDB 或 AOF 持久化配置。

## 七、真实示例：订单缓存的读写分离与复制监控

假设一个订单详情缓存：写请求量不大但要求“写后立即读到新值”，读请求是写入的 50 倍，部署为 1 主 2 从。目标有三条：

1. 普通读流量走副本，主节点只承担写和强一致读；
2. 主从链路、延迟、积压缓冲区可观测；
3. 主从故障切换时，有确定性的写入保护边界。

### 1. 主从配置

```ini
# ===== 主节点 redis.conf（仅复制相关）=====
# 写入流不高也要按“速率 × 可容忍断连时间”算，不要停在默认 1mb
repl-backlog-size 2gb
repl-backlog-ttl 3600
# 8.x 默认无盘复制；5 秒延迟等待同批副本，减少重复 fork
repl-diskless-sync yes
repl-diskless-sync-delay 5
# 每个副本输出缓冲：硬上限 256mb / 软上限 64mb 持续 60s
client-output-buffer-limit replica 256mb 64mb 60
# 至少要 1 个 lag <= 10s 的健康副本才允许写入；这个取舍要和业务确认
min-replicas-to-write 1
min-replicas-max-lag 10

# ===== 副本 redis.conf（仅复制相关）=====
replicaof 10.0.0.11 6379
# 密码由密钥管理系统注入占位模板，不要把明文写进仓库
masterauth ${REDIS_MASTER_PASSWORD}
replica-read-only yes
# 本地为空时才允许无盘加载，避免双倍内存和失败清库风险
repl-diskless-load on-empty-db
# 优先级保持 100（数值越小越优先提升）；如需禁止该副本被提升设为 0
replica-priority 100
# 跨 Docker / NAT 时，向主节点和 Sentinel 宣告真实可达地址
# replica-announce-ip 10.0.0.23
# replica-announce-port 6379
```

### 2. Java：读写分离的两个 `RedisTemplate`

```java
package com.example.redis.replication;

import io.lettuce.core.ReadFrom;
import org.springframework.boot.context.properties.ConfigurationProperties;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.data.redis.connection.RedisStandaloneConfiguration;
import org.springframework.data.redis.connection.RedisStaticMasterReplicaConfiguration;
import org.springframework.data.redis.connection.lettuce.LettuceClientConfiguration;
import org.springframework.data.redis.connection.lettuce.LettuceConnectionFactory;
import org.springframework.data.redis.core.StringRedisTemplate;

import java.util.ArrayList;
import java.util.List;

/**
 * 订单缓存读写分离配置。
 * 主模板只连主节点，负责写、WAIT 和强一致读；
 * 读模板用静态主从配置 + REPLICA_PREFERRED，读请求优先落到副本。
 */
@Configuration
public class RedisReadWriteConfig {

    /**
     * 主模板：不设置 readFrom，所有命令固定发往主节点。
     * 注意：读写分离模板可能把非写命令路由到副本，所以 WAIT 必须用这个模板执行。
     */
    @Bean
    public StringRedisTemplate masterRedisTemplate(RedisReplicationProperties props) {
        LettuceConnectionFactory factory = new LettuceConnectionFactory(
                new RedisStandaloneConfiguration(props.getMasterHost(), props.getMasterPort()));
        // 作为 Bean 交给 Spring 时容器会调用 afterPropertiesSet，这里显式调用方便独立测试
        factory.afterPropertiesSet();
        return new StringRedisTemplate(factory);
    }

    /**
     * 读模板：静态主从拓扑 + 优先读副本，副本不可用时回退到主节点。
     */
    @Bean
    public StringRedisTemplate readRedisTemplate(RedisReplicationProperties props) {
        // 静态主从配置需要显式列出主节点和副本节点，Lettuce 才能知道有哪些副本可选
        RedisStaticMasterReplicaConfiguration topology =
                new RedisStaticMasterReplicaConfiguration(props.getMasterHost(), props.getMasterPort());
        for (String replica : props.getReplicas()) {
            String[] hostAndPort = replica.split(":");
            topology.addNode(hostAndPort[0], Integer.parseInt(hostAndPort[1]));
        }
        LettuceClientConfiguration clientConfig = LettuceClientConfiguration.builder()
                .readFrom(ReadFrom.REPLICA_PREFERRED)
                .build();
        LettuceConnectionFactory factory = new LettuceConnectionFactory(topology, clientConfig);
        factory.afterPropertiesSet();
        return new StringRedisTemplate(factory);
    }

    /**
     * 复制连接配置，对应 application.yml 中的 app.redis.replication.*。
     */
    @ConfigurationProperties(prefix = "app.redis.replication")
    public static class RedisReplicationProperties {
        /** 主节点地址 */
        private String masterHost = "127.0.0.1";
        /** 主节点端口 */
        private int masterPort = 6379;
        /** 副本节点，格式为 host:port，例如 10.0.0.12:6379 */
        private List<String> replicas = new ArrayList<>();

        public String getMasterHost() {
            return masterHost;
        }

        public void setMasterHost(String masterHost) {
            this.masterHost = masterHost;
        }

        public int getMasterPort() {
            return masterPort;
        }

        public void setMasterPort(int masterPort) {
            this.masterPort = masterPort;
        }

        public List<String> getReplicas() {
            return replicas;
        }

        public void setReplicas(List<String> replicas) {
            this.replicas = replicas;
        }
    }
}
```

```java
package com.example.redis.replication;

import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.stereotype.Service;

import java.nio.charset.StandardCharsets;

/**
 * 订单详情缓存服务：演示读写分离下如何处理“写后立即读”。
 */
@Service
public class OrderCacheService {

    private final StringRedisTemplate masterTemplate;
    private final StringRedisTemplate readTemplate;

    public OrderCacheService(StringRedisTemplate masterRedisTemplate, StringRedisTemplate readRedisTemplate) {
        this.masterTemplate = masterRedisTemplate;
        this.readTemplate = readRedisTemplate;
    }

    /**
     * 写订单缓存后，要求至少 1 个副本确认再返回。
     * WAIT 必须发到主节点连接，否则读写分离模板可能把它发到副本，返回 0 或语义错误。
     *
     * @param orderId 订单号
     * @param json    订单详情 JSON
     */
    public void updateOrder(String orderId, String json) {
        masterTemplate.opsForValue().set("order:" + orderId, json);
        Long acked = masterTemplate.execute((connection) -> (Long) connection.execute(
                "WAIT",
                "1".getBytes(StandardCharsets.UTF_8),
                "200".getBytes(StandardCharsets.UTF_8)));
        if (acked == null || acked < 1L) {
            // 200ms 内没有副本确认：记录指标，让调用方决定重试还是继续
            throw new IllegalStateException("订单缓存未被任何副本确认, orderId=" + orderId);
        }
    }

    /**
     * 普通查询走副本模板；强一致的“写后立即读”应直接调用 masterTemplate。
     *
     * @param orderId 订单号
     * @return 订单详情；未命中时由调用方回源数据库
     */
    public String getOrder(String orderId) {
        return readTemplate.opsForValue().get("order:" + orderId);
    }

    /**
     * 强一致读：写后立即读同一订单时使用，避免副本延迟读到旧值。
     */
    public String getOrderStrongConsistent(String orderId) {
        return masterTemplate.opsForValue().get("order:" + orderId);
    }
}
```

### 3. Java：读取 `INFO replication` 做复制巡检

```java
package com.example.redis.replication;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.data.redis.connection.RedisConnection;
import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.scheduling.annotation.Scheduled;
import org.springframework.stereotype.Component;

import java.util.ArrayList;
import java.util.List;
import java.util.Properties;

/**
 * 主从复制巡检组件。
 * 从主节点的 INFO replication 读出副本状态、延迟与积压缓冲区水位，
 * 生产环境应把结果接入 Micrometer / 告警系统，而不是只写日志。
 */
@Component
public class ReplicationHealthMonitor {

    private static final Logger log = LoggerFactory.getLogger(ReplicationHealthMonitor.class);

    /** 允许的最大副本延迟（秒），超过即告警 */
    private static final long MAX_REPLICA_LAG_SECONDS = 5L;
    /** 积压缓冲区使用率告警阈值：接近写满说明断线后很容易全量 */
    private static final double BACKLOG_USED_RATIO_THRESHOLD = 0.8d;

    private final StringRedisTemplate masterTemplate;

    public ReplicationHealthMonitor(StringRedisTemplate masterRedisTemplate) {
        this.masterTemplate = masterRedisTemplate;
    }

    /**
     * 每 15 秒巡检一次；巡检周期要显著小于 repl-timeout（默认 60 秒）。
     */
    @Scheduled(fixedDelay = 15_000L)
    public void check() {
        ReplicationSnapshot snapshot = readSnapshot();
        if (!"master".equals(snapshot.role())) {
            // 主从切换后，这个连接可能指向了被降级的副本
            log.warn("当前连接的角色不是 master: role={}", snapshot.role());
            return;
        }

        // 1. 积压缓冲区水位：histlen 越接近 size，断线后越可能退化为全量同步
        if (snapshot.backlogActive() && snapshot.backlogSize() > 0) {
            double used = (double) snapshot.backlogHistLen() / snapshot.backlogSize();
            if (used >= BACKLOG_USED_RATIO_THRESHOLD) {
                log.warn("复制积压缓冲区使用率过高: used={}%, histlen={}, size={}",
                        Math.round(used * 100), snapshot.backlogHistLen(), snapshot.backlogSize());
            }
        }

        // 2. 在线副本数量：为 0 时若开启了 min-replicas-to-write，主节点会返回 NOREPLICAS
        long online = snapshot.replicas().stream().filter(r -> "online".equals(r.state())).count();
        if (online == 0) {
            log.warn("没有 online 状态的副本: connected_slaves={}, 写入可能被拒绝",
                    snapshot.connectedSlaves());
        }

        // 3. 每个副本的状态与延迟：wait_bgsave / send_bulk 说明正在全量同步
        for (ReplicaInfo replica : snapshot.replicas()) {
            log.info("副本状态: {}:{}, state={}, offset={}, lag={}s",
                    replica.ip(), replica.port(), replica.state(), replica.offset(), replica.lagSeconds());
            if ("online".equals(replica.state()) && replica.lagSeconds() > MAX_REPLICA_LAG_SECONDS) {
                log.warn("副本延迟过大: {}:{}, lag={}s, offset={}",
                        replica.ip(), replica.port(), replica.lagSeconds(), replica.offset());
            }
        }
    }

    /**
     * 读取主节点的 INFO replication 并解析成不可变快照。
     * INFO 字段会随版本增删，解析时忽略未知字段。
     */
    public ReplicationSnapshot readSnapshot() {
        return masterTemplate.execute((RedisConnection connection) -> {
            Properties info = connection.serverCommands().info("replication");
            if (info == null) {
                throw new IllegalStateException("INFO replication 返回为空");
            }
            List<ReplicaInfo> replicas = new ArrayList<>();
            for (int i = 0; ; i++) {
                // 主节点会输出 slave0、slave1 ... 直到某一行为空
                String line = info.getProperty("slave" + i);
                if (line == null) {
                    break;
                }
                replicas.add(ReplicaInfo.parse(line));
            }
            return new ReplicationSnapshot(
                    info.getProperty("role", "unknown"),
                    Long.parseLong(info.getProperty("connected_slaves", "0")),
                    Long.parseLong(info.getProperty("master_repl_offset", "0")),
                    "1".equals(info.getProperty("repl_backlog_active", "0")),
                    Long.parseLong(info.getProperty("repl_backlog_size", "0")),
                    Long.parseLong(info.getProperty("repl_backlog_histlen", "0")),
                    List.copyOf(replicas));
        });
    }

    /** 主节点复制状态快照 */
    public record ReplicationSnapshot(
            String role,
            long connectedSlaves,
            long masterReplOffset,
            boolean backlogActive,
            long backlogSize,
            long backlogHistLen,
            List<ReplicaInfo> replicas) {
    }

    /** 单个副本的状态，对应 INFO 中的 slaveN 一行 */
    public record ReplicaInfo(String ip, int port, String state, long offset, long lagSeconds) {

        /**
         * 解析形如 ip=10.0.0.12,port=6379,state=online,offset=12345,lag=0,io-thread=0 的一行，
         * 未知键（如后续版本新增字段）直接跳过。
         */
        static ReplicaInfo parse(String line) {
            String ip = "";
            int port = 0;
            String state = "";
            long offset = 0L;
            long lag = 0L;
            for (String part : line.split(",")) {
                String[] kv = part.split("=", 2);
                if (kv.length != 2) {
                    continue;
                }
                switch (kv[0]) {
                    case "ip" -> ip = kv[1];
                    case "port" -> port = Integer.parseInt(kv[1]);
                    case "state" -> state = kv[1];
                    case "offset" -> offset = Long.parseLong(kv[1]);
                    case "lag" -> lag = Long.parseLong(kv[1]);
                    default -> {
                        // 忽略未知字段，兼容不同版本新增的属性
                    }
                }
            }
            return new ReplicaInfo(ip, port, state, offset, lag);
        }
    }
}
```

副本侧要单独巡检自己的视角，字段名不同：`master_link_status`（`up` / `down`）、`master_link_down_since_seconds`、`master_sync_in_progress`、`master_last_io_seconds_ago`、`slave_repl_offset`、`slave_read_repl_offset`、`master_total_sync_attempts`，以及 8.x 的 `replica_full_sync_buffer_size` / `replica_full_sync_buffer_peak`。把 `master_repl_offset` 与副本的 `slave_repl_offset` 相减，就能算出该副本落后了多少字节的复制流。

## 八、常见追问

### 1. 主从延迟怎么量？

两条线一起看：主节点看 `slaveN` 的 `lag`（ACK 间隔，粗粒度、感知断流）和 `offset` 差值；副本看 `master_link_status`、`master_last_io_seconds_ago`、`slave_repl_offset`。字节差 ÷ 复制流速率 ≈ 秒级延迟，比单纯看 `lag` 更准。

### 2. 为什么一次网络抖动之后所有副本都在全量同步？

按可能性排序：`repl-backlog-size` 太小被覆盖；副本输出缓冲区溢出被断开；主节点重启或切换过导致 replid 变化；副本以 AOF 重启。先看 `repl_backlog_histlen` 与 `repl_backlog_size`，再看 `master_total_sync_attempts` 与 `master_link_down_since_seconds`。

### 3. 断线时间多长会退化成全量？

不是固定秒数，而是“断线期间主节点写入的复制流字节数是否超过 backlog 有效窗口”。默认 1 MB 的 backlog 在高写入实例上可能只够几十毫秒；所以要看字节，不看时间。

### 4. 可以用 `WAIT` 替代 `min-replicas-to-write` 吗？

不能互相替代。`WAIT` 是单连接、单次写的等待，适合“关键写要等副本确认”；`min-replicas-to-write` 是主节点的全局写入闸门，副本不够时拒绝**所有**写。前者增加延迟，后者牺牲可用性，按业务选择。

### 5. 为什么 `WAIT 1 1000` 返回 1 了，主节点挂了还是可能丢？

`WAIT` 只保证某个副本已经收到并确认了该 offset，不保证 Sentinel/Cluster 一定把这个副本选为新主；选主是异步的 best-effort 过程，最坏情况仍可能选到没收到该写的副本，或新主自身随后宕机且没有持久化。`WAIT` 降低概率，不提供线性一致。

### 6. 副本可以写吗？

默认 `replica-read-only yes` 拒绝写。改成可写只是历史遗留能力：副本的本地写不会传播给下级副本，还会因为主节点传播的 `DEL`、`INCR`、`RPOP` 等命令在两边产生不同结果而数据不一致。7.0 之后官方明确列出的可写副本用途均已过时，应改用只读命令（`SORT_RO`、`EVAL_RO`、`SUNION` 等）。

### 7. 为什么副本内存比主节点高，甚至超过 `maxmemory`？

副本默认 `replica-ignore-maxmemory yes`，自己不淘汰，等主节点淘汰后发 `DEL`；加上复制缓冲区、RDB 加载时的临时内存，副本内存天然可能高于主节点。给副本留内存余量，别用和主节点一样的上限去卡它。

### 8. 无盘复制（`repl-diskless-sync yes`）是不是一定更好？

不是。它适合“磁盘慢、网络快、副本成批到达”的场景；代价是同一轮传输期间新来的副本要等下一轮，且副本侧如果不落盘，故障转移后重启可能丢数据。磁盘快或希望副本排队共享一份 RDB 时，磁盘中转更合适。

### 9. 为什么主从切换后新主拒绝写入？

检查两件事：是否开启了 `min-replicas-to-write`，而新主暂时没有健康副本；以及客户端是否还连着已被降级的旧主（旧主只读，写入会报错）。前者是预期行为，后者需要客户端/Sentinel 订阅及时更新拓扑。

### 10. 副本 `state` 一直是 `wait_bgsave` 或 `send_bulk` 怎么办？

先用 `INFO replication` 看主节点侧：`wait_bgsave` 通常意味着主节点在等 fork/排队的后台保存，`send_bulk` 表示 RDB 在传输。再对照主节点磁盘、内存、网络与 RDB 大小；如果一直反复出现，说明在“全量 → 缓冲区溢出 → 断开 → 再全量”的循环里，需要先处理 backlog 和输出缓冲区配置。

## 九、踩坑清单

| 坑 | 后果 | 正确做法 |
| --- | --- | --- |
| 直接沿用 `repl-backlog-size` 默认 1mb | 每次短暂断连都全量同步 | 按复制流速率 × 可容忍断连时间扩容，并监控 `histlen/size` |
| 以为“配了主从就不会丢数据” | 异步复制窗口内的写会丢 | 关键写配合 `WAIT` 或 `min-replicas-to-write`，并接受对应延迟/可用性代价 |
| 副本也设了 `maxmemory` 且期待它自己淘汰 | 副本内存打满或数据与主不一致 | 理解 `replica-ignore-maxmemory yes`，给副本留足内存 |
| 把 `WAIT` 放在读写分离模板上执行 | `WAIT` 被路由到副本，确认数不可信 | `WAIT` 固定在主节点连接上执行 |
| 副本用 AOF 重启后期待部分重同步 | 每次重启都全量 | 需要续传时用 RDB 持久化并优雅 `SHUTDOWN` |
| 一次性重启所有副本 | 全量同步风暴、主节点抖动 | 错峰重启；利用无盘延迟窗口或磁盘中转共享 RDB |
| 跨 Docker/NAT 没配 `replica-announce-ip/port` | 主节点与 Sentinel 记录的是容器内地址，选主后客户端连不上 | 显式宣告可达地址，并做切换演练 |
| 给副本留的磁盘/内存按主节点规格配 | 全量加载或持久化时 OOM / 磁盘满 | 副本内存与磁盘按“数据集 + 缓冲 + 持久化”另行评估 |
| 修改 `repl-timeout` 小于 `repl-ping-replica-period` | 低流量时被误判超时，反复断链 | 保持 `repl-timeout` 大于 ping 周期 |

## 十、选择建议与最佳实践

### 1. 按场景选拓扑与参数

| 场景 | 建议拓扑 | 关键配置取向 |
| --- | --- | --- |
| 缓存可重建、能容忍秒级丢失 | 单主多从 + 客户端读写分离 | 重点是读扩展与延迟；`min-replicas-to-write` 可不开，但要有降级回源 |
| 会话/订单状态等“不该丢”的数据 | 主从 + Sentinel 或 Cluster，副本作为数据源 | 开启 `min-replicas-to-write`；关键写用 `WAIT`；主从都保留 RDB/AOF |
| 读多写少、副本多 | 单主多从；必要时一层链式 | 副本多时关注主节点输出带宽与输出缓冲区；链式不超过一层 |
| 跨机房容灾 | 跨机房副本 + 本地优先 | 跨机房延迟大，`repl-disable-tcp-nodelay` 视带宽取舍；不在跨机房副本上做读扩展 |

### 2. 上线前的落地清单

1. **算 backlog**：用 `master_repl_offset` 采样算出复制流速率，按最长可容忍断连时间设置 `repl-backlog-size`，留 2 倍余量。
2. **调输出缓冲区**：结合写入峰值与副本数量评估 `client-output-buffer-limit replica`，把“副本被踢”纳入告警。
3. **明确写入闸门**：`min-replicas-to-write` 与 `min-replicas-max-lag` 要么显式配置，要么显式决定不配，不要默认“以为开了”。
4. **副本持久化**：不要因为无盘复制快就放弃副本落盘；至少要保证提升后重启有数据。
5. **监控五项**：`master_link_status`、副本 `state` 分布、`lag` 与 offset 差、`repl_backlog_histlen/size`、`master_total_sync_attempts` 的增长速率。
6. **演练**：至少演练一次“主节点停机 → 副本提升 → 原主回归为副本”的完整流程，确认部分重同步是否发生、客户端是否及时切换。

## 十一、总结

Redis 主从复制是一条非常朴素的设计：**一段历史（replid）、一个进度（offset）、一份环形历史（backlog）、每个副本一条缓冲，断线能续就续，续不上就整包重来**。它的复杂度不在机制，而在工程边界：

1. 默认异步，`WAIT` 与 `min-replicas-to-write` 只能收敛丢写窗口；
2. 部分重同步依赖 backlog 覆盖范围，默认 1mb 对多数真实写入都偏小；
3. 全量同步的代价是 fork + RDB 传输 + 副本加载阻塞，副本多时会放大成全量同步风暴；
4. 副本默认只读、不自行过期、不自行淘汰，这些行为都要在主从两端一起理解；
5. 可观测性要从 `INFO replication` 的字段开始，而不是从业务报错开始。

把这几条想清楚，主从复制就不再是“配一行 `replicaof`”，而是一套可容量规划、可告警、可演练的高可用底座。

## 参考

- Redis 官方文档 — Replication（How Redis replication works、Diskless replication、Read-only replica、Replication ID、Partial sync after restarts and failovers）
- Redis 官方文档 — INFO、WAIT、REPLICAOF 命令
- Redis Open Source 8.8 `redis.conf` 的 REPLICATION 段与 MEMORY MANAGEMENT 段
- Redis Open Source 8.8 源码 `src/replication.c`、`src/server.c`、`src/config.c`
- Spring Data Redis — `RedisStaticMasterReplicaConfiguration`、`LettuceClientConfiguration#readFrom`、`RedisServerCommands#info`
- Lettuce — `io.lettuce.core.ReadFrom`
- 本博客《Redis Sentinel 故障转移工程实践：主观下线、客观下线与数据安全》
- 本博客《Redis Cluster 工程实践：哈希槽、重定向与故障转移》

> 核对日期：2026-12-26。以上默认值、字段名与协议行为以 Redis Open Source 8.8 为准；升级到更高版本或使用 Redis Software / Redis Cloud 时，请以对应版本文档重新核对。

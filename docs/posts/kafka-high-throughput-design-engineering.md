---
title: Kafka 高性能工程实践：顺序日志、页缓存、零拷贝与批量压缩边界
date: 2026-12-20
category: 后端开发
cover: /covers/backend.svg
tags: [kafka, 高性能, 零拷贝, 页缓存, 批处理, 压缩, 消息队列]
excerpt: "Kafka 的快不是某一个“零拷贝”开关带来的，而是顺序追加日志、操作系统页缓存、统一消息格式、批量与端到端压缩、拉取式消费和分区并行共同作用的结果。本文以 Apache Kafka 4.4 为基线，拆清每条加速机制的收益、适用边界与代价，并给出可落地的生产者、消费者配置与排查顺序。"
---

# Kafka 高性能工程实践：顺序日志、页缓存、零拷贝与批量压缩边界

<img src="/images/posts/kafka-high-throughput-design-engineering-knowledge-map.png" alt="Kafka 高性能工程实践：顺序日志、页缓存、零拷贝与批量压缩边界知识串联图" style="border-radius: 10px;" />

Kafka 的快不是某一个“零拷贝”开关带来的，而是顺序追加日志、操作系统页缓存、统一消息格式、批量与端到端压缩、拉取式消费和分区并行共同作用的结果。本文以 Apache Kafka 4.4 为基线，拆清每条加速机制的收益、适用边界与代价，并给出可落地的生产者、消费者配置与排查顺序。

> 本文基线：Apache Kafka **4.4** 官方文档的 Design、Producer Configs、Consumer Configs、Topic Configs 章节；**事实核对日期 2026-12-20**。Kafka 设计文档里“顺序写约 600 MB/s、随机写约 100 kB/s”的数字来自早期硬件环境，仅用于说明数量级差异，不能当作今天任何机器的性能承诺；上线前必须以自己的硬件、消息体大小、副本数和消费逻辑压测为准。

## 一、先说结论

Kafka 高性能的本质，是把一件本来很贵的事情拆成几件便宜的事情：

1. **写变成顺序追加**：每个分区是一条只追加的日志，写入是 O(1) 的末尾追加，读不会阻塞写；分区日志再切成段文件和稀疏索引。
2. **缓存交给操作系统**：消息先写进内核页缓存（page cache），由内核决定何时刷盘；Kafka 不把消息堆在 JVM 堆里，避免对象开销和 GC 抖动。
3. **数据搬运尽量少拷贝**：生产者、Broker、消费者共用同一套二进制消息格式；Fetch 路径在条件满足时用 `sendfile` 从页缓存直达网卡，省掉用户态往返。
4. **固定开销被批量摊薄**：生产端按分区攒批，Broker 一次追加整个批次，消费端一次拉取一大块日志；压缩也是按批次做，批量越大压缩比通常越好。
5. **并行度由分区决定**：生产、存储、消费都以分区为单位扩展；但单分区内有序，分区数不是越多越好。
6. **性能与可靠性、延迟要一起算账**：`acks=all`、副本复制、TLS、压缩 CPU、`linger.ms` 都会影响吞吐或延迟，不存在只赚不赔的参数。

**一句话结论：调 Kafka 性能不是找“最快配置”，而是先定位瓶颈在攒批、网络、页缓存、磁盘、副本还是消费处理，再动对应的旋钮。**

## 二、完整分类：影响 Kafka 吞吐的九个层面

先把地图画全，避免把某一条机制当成全部。

| 层面 | 核心机制 | 解决什么问题 | 主要代价或边界 |
| --- | --- | --- | --- |
| 存储结构 | 分区追加日志、段文件、稀疏索引 | 随机写变顺序写，读写互不阻塞 | 只能按 offset 读，不支持按消息 ID 单条删除 |
| 页缓存 | 依赖操作系统 page cache，而非 JVM 堆缓存 | 减少磁盘读、避免 GC 开销、重启后缓存仍温热 | 内存预算要给操作系统，容器内存上限会约束缓存 |
| 零拷贝 | `sendfile` + 统一消息格式 | 减少内核态与用户态之间的数据拷贝 | 启用 SSL、旧格式转换、Broker 重压缩时会退化 |
| 生产者批量 | `RecordAccumulator` 按分区攒批，Sender 线程发送 | 把网络往返和请求开销摊到一批消息上 | `linger.ms` 与 `batch.size` 会增加延迟和内存占用 |
| 端到端压缩 | 生产者按批次压缩，Broker 存储压缩批次，消费者解压 | 省网络带宽、省磁盘、提升单盘有效吞吐 | 消耗 CPU；批次小或数据本身已压缩时收益有限 |
| 拉取式消费 | 消费者主动 `fetch`，长轮询等待数据 | 消费者不会被 Broker 强行推爆，天然适合批量拉取 | 需要调 `fetch.min.bytes` 等等待参数，否则空轮询或延迟高 |
| 分区并行 | Topic 拆成多个分区分布到多个 Broker | 水平扩展生产、存储和消费吞吐 | 分区过多带来文件、元数据、重平衡和攒批不足问题 |
| 副本与 ISR | Follower 主动向 Leader 批量拉取 | 在保证一定可靠性的前提下复制数据 | 写放大：RF=3 意味着 3 份网络与磁盘写入 |
| 资源治理 | 配额、保留策略、日志压缩、后台线程 | 防止“吵闹邻居”和磁盘无限增长 | 配置和运维复杂度上升，需要监控与演练 |

下面逐层展开。

## 三、顺序日志：为什么 Kafka 不建 B+ 树

Kafka 的 Topic 在物理上由若干分区组成，每个分区在磁盘上就是一组只追加的日志文件。生产者写入时，Broker 把消息追加到分区日志末尾；消费者读取时，按 offset 顺序从日志里取。没有随机更新、没有页分裂、没有按主键查找的树结构。

官方 Design 文档给出的理由很直接：

- 磁盘顺序写的吞吐远高于随机写。设计文档在当时的硬件上给出的量级是对比超过 6000 倍；今天 NVMe 的随机性能已经强很多，但顺序写仍然显著更友好。
- 追加日志的所有操作是 O(1)，读不阻塞写，写也不阻塞读，性能与数据量基本解耦。
- 日志按段文件（segment）切分，配合稀疏索引定位 offset，而不是给每条消息建完整索引。

### 1. 段文件与保留策略

Topic 级配置里和存储直接相关、经常需要核对的有：

| 配置 | Kafka 4.4 默认值 | 作用 |
| --- | --- | --- |
| `log.segment.bytes`（Topic 配置名 `segment.bytes`） | `1073741824`（1 GiB） | 单个日志段文件大小，写满后滚动新段 |
| `log.roll.ms`（Topic 配置名 `segment.ms`） | `604800000`（7 天） | 按时间强制滚动段文件，保证老数据能被保留策略处理 |
| `log.retention.ms`（Topic 配置名 `retention.ms`） | `604800000`（7 天） | `delete` 策略下数据保留时长 |
| `log.cleanup.policy`（Topic 配置名 `cleanup.policy`） | `delete` | 清理策略，可选 `delete`、`compact` 或两者组合 |
| `log.preallocate`（Topic 配置名 `preallocate`） | `false` | 创建新段文件时是否预分配磁盘空间 |

这些配置说明了一件工程上很重要的事：**Kafka 的删除和清理以段文件为单位，不是以单条消息为单位**。调小 `segment.bytes` 可以让保留和清理更细粒度，但段文件数量、索引数量和文件句柄都会上升；调大则相反。不要为了“删得快”把段文件设得过小。

### 2. 日志压缩（Log Compaction）

`cleanup.policy=compact` 时，Kafka 保留每个 key 的最新值，清理旧值。它适合“状态快照”“配置变更”“用户最新画像”这类只关心最新值的主题。官方 Design 文档明确：压缩由后台线程定期重写日志段，**不阻塞读**，并且可以限流控制占用的 I/O。

注意区分两个容易混淆的概念：

- **保留策略（delete）**：按时间或大小整段删除，适合事件流、日志流。
- **日志压缩（compact）**：按 key 保留最新值，适合变更日志（changelog）和状态恢复。

如果业务需要“每条消息都保留一段时间、过期整段删除”，用 `delete`；如果业务需要“重启后按 key 恢复最新状态”，用 `compact`。两者也可以组合成 `delete,compact`。

### 3. 对工程设计的直接影响

- **消息 key 决定分区，也就决定顺序和热点**。相同 key 会落到同一分区，换取该 key 内的顺序；但如果某个 key 的消息量远大于其他 key，就会形成热点分区，单分区只能由一个消费者消费，扩容也无法拆分它。
- **分区数决定并行上限**。消费者组内一个分区同一时刻只由组内一个消费者消费，消费者数量超过分区数后多出来的实例只会空闲。
- **不要依赖“消息被消费后自动删除”**。Kafka 的保留由时间/大小控制，消费位点只记录消费进度，不会立即释放磁盘。磁盘容量要按“峰值写入速率 × 保留时长 × 副本数 × 压缩后膨胀余量”估算。

## 四、页缓存：把内存留给操作系统

Kafka 的读写性能高度依赖操作系统的页缓存。消息写入时先进入内核页缓存，Broker 不要求每条消息立刻 `fsync` 落盘，由操作系统按自己的策略回写磁盘；读取时如果命中页缓存，直接从内存返回。

### 1. 为什么不用 JVM 堆内缓存

官方 Design 文档明确对比过 JVM 堆内缓存和页缓存的差异：

- Java 对象内存开销高，同样的数据放在堆里往往要占用更多内存，还会带来 GC 压力；
- 页缓存由操作系统统一管理，能利用机器上所有空闲内存；文档举例 32 GB 机器可以形成约 28–30 GB 的缓存，且没有 GC 惩罚；
- 进程重启后页缓存仍然温热，而 JVM 堆内缓存需要重新构建，冷启动阶段性能会明显下降。

因此，Kafka Broker 的常见调优原则是：**堆内存不要盲目开大，给操作系统页缓存留足空间**。具体堆大小要结合分区数量、连接数、请求并发、压缩和副本拉取压测确定，不能照搬一个固定数字。

### 2. 容器化部署的注意点

在容器或 Kubernetes 中，Broker 进程的内存上限往往由 cgroup 限制。页缓存虽然由内核管理，但在 cgroup v2 下也计入该容器的内存用量；如果容器内存 limit 只按 JVM 堆大小来申请，页缓存增长时可能触发内存回收，导致读命中率下降、磁盘读增加。工程上要给 Broker 容器预留明显高于堆内存的余量。

### 3. 怎么观察页缓存是否在起作用

- 用 `iostat -x` 观察磁盘读写吞吐与 await：如果网络出口吞吐很高但磁盘读吞吐很低，通常说明读取大量命中页缓存。
- 观察 Broker 的 JVM GC 日志和堆占用：如果堆很大、Full GC 频繁，而磁盘和网络并不是瓶颈，优先怀疑堆配置过大挤压了页缓存。
- 关注系统可用内存和容器 memory.events 中的回收计数，而不是只看 Broker 堆使用率。

## 五、零拷贝：sendfile 到底省了什么

“零拷贝”是 Kafka 高性能叙事里被说得最多、也最容易被误解的一条。它并不是说数据完全不拷贝，而是尽量减少内核态和用户态之间的往返拷贝。

### 1. 传统文件到网络的四次拷贝

不使用 `sendfile` 时，把磁盘文件发送到网络通常要经过：

1. 操作系统把数据从磁盘读入内核页缓存；
2. 应用程序把数据从内核页缓存读入用户态缓冲区；
3. 应用程序把数据写回内核态的 socket 缓冲区；
4. 操作系统把 socket 缓冲区数据拷贝到网卡缓冲区发送。

这条路径有四次拷贝、两次系统调用，CPU 和内存带宽都被浪费在搬运上。

### 2. sendfile 的优化路径

使用 `sendfile` 后，操作系统允许把页缓存中的数据直接发送到网络，只需最后拷贝到网卡缓冲区，避免了内核态到用户态的来回拷贝。

Kafka 能走这条路的关键前提是：**生产者、Broker、消费者共用同一套二进制消息格式**。Broker 收到的批次按原格式落盘，Fetch 时再从日志文件直接发出去，不需要把消息解析成对象再重新序列化。多个消费者读取同一个 Topic 时，同一份数据在页缓存里只存一份，可以被重复使用；官方文档甚至指出，当消费者基本追平时，集群磁盘上可能看不到什么读活动，数据全部由页缓存提供。

### 3. 零拷贝的四个现实边界

| 边界 | 说明 | 工程影响 |
| --- | --- | --- |
| 启用 SSL/TLS | Kafka 官方 Design 文档明确：TLS/SSL 库运行在用户空间，Kafka 当前不支持内核态 `SSL_sendfile`，因此启用 SSL 时不使用 `sendfile` | 安全链路下 CPU 开销上升、吞吐下降，容量评估要按 TLS 场景单独压测 |
| 旧版消息格式转换 | 消费者请求旧版本消息格式时，Broker 需要做格式转换（down-conversion），无法原样直传 | 客户端与服务端尽量使用匹配的新版本格式，减少 Broker 侧转换 |
| Broker 重压缩 | Topic 的 `compression.type` 默认是 `producer`，即保留生产者的压缩编码；如果强制指定成另一种编码，Broker 需要解压后重新压缩 | 想让压缩端到端生效，就保持 `producer` 或统一生产者编码，不要让 Broker 反复重压缩 |
| 批次校验 | 官方 Design 文档说明 Broker 会解压批次做校验（例如核对记录数与批次头一致），然后仍以压缩形态写入日志 | 这不代表 Broker 帮消费者解压；正常 Fetch 仍把压缩批次直接给消费者，由消费者解压 |

还有一个容易忽略的点：**压缩和零拷贝并不矛盾，但压缩的收益要在消费者侧兑现**。Broker 日志里存的是压缩后的批次，网络传输的也是压缩后的批次，消费者拉取后在自己进程里解压。这样既省了 Broker 的 CPU，也省了磁盘和网络带宽。

## 六、批量：Kafka 吞吐的基本单位是批次

Kafka 的协议围绕“消息集/批次（batch）”设计。单条消息单独发一次请求，网络往返、请求处理、磁盘寻址的固定成本都很高；把一批消息合并成一个请求，这些固定成本就被摊薄了。

### 1. 生产端：RecordAccumulator 与 Sender

Kafka Producer 的发送路径可以简化为：

```text
应用线程 send()
   ↓
RecordAccumulator：按分区维护批次队列
   ↓  批次达到 batch.size 或等待达到 linger.ms
Sender 线程：取批次、压缩、组装 ProduceRequest
   ↓
Leader Broker：追加日志、副本同步
```

关键配置与 Kafka 4.4 默认值如下：

| 配置 | 4.4 默认值 | 说明 |
| --- | --- | --- |
| `batch.size` | `16384` 字节 | 单个分区的批次大小上限，达到后立即发送 |
| `linger.ms` | `5` 毫秒 | 批次等待上限；Kafka 4.0 起默认值从 `0` 改为 `5`，用少量等待换更饱满的批次 |
| `buffer.memory` | `33554432` 字节（32 MiB） | Producer 可用于缓冲待发送消息的总内存；耗尽时 `send()` 会阻塞，超过 `max.block.ms` 后抛异常 |
| `compression.type` | `none` | 批次压缩编码，可选 `none`、`gzip`、`snappy`、`lz4`、`zstd` |
| `acks` | `all` | 生产端确认级别；`all` 等价于 `-1` |
| `enable.idempotence` | `true` | 幂等生产者默认开启，避免重试导致 Broker 侧重复写入 |
| `max.in.flight.requests.per.connection` | `5` | 单连接上未确认请求的最大数量 |
| `retries` | `2147483647` | 瞬态错误重试次数上限；官方建议通常保持默认，用 `delivery.timeout.ms` 控制总时长 |
| `delivery.timeout.ms` | `120000` | 从 `send()` 返回起，报告成功或失败的总时限 |
| `request.timeout.ms` | `30000` | 单次请求等待响应的最大时间 |

几个容易踩的细节：

- **`batch.size` 是按分区计算的，不是全局**。如果 Topic 有 100 个分区，每个分区每秒只有几条消息，那么每个分区各自攒批，批次很难填满，实际吞吐会明显低于“单分区大流量”的测试结果。
- **`linger.ms` 是等待上限，不是必须等满**。批次先达到 `batch.size` 或先到 `linger.ms`，任一条件满足就发送。官方文档特别说明，Kafka 4.0 把默认值从 0 调到 5，是因为更大批次带来的效率提升通常能在相近甚至更低的延迟下获得更高吞吐。
- **`buffer.memory` 是缓冲预算，不是硬性内存上限**。压缩、在途请求等还会占用额外内存；高吞吐场景要结合消息大小、分区数、重试和在途请求量评估。
- **异步发送不要逐条 `.get()`**。`KafkaProducer.send()` 返回 `Future`，逐条阻塞等待会彻底抵消攒批收益。应通过回调处理成功和失败，在应用关闭时统一 `flush()` 和 `close()`。

### 2. Broker 侧：批次追加与副本拉取

Broker 收到 ProduceRequest 后，以批次为单位追加到分区日志。副本同步不是 Leader 主动推送，而是 Follower 像普通消费者一样向 Leader 发 Fetch 请求，天然可以批量拉取日志条目。这样设计的好处是复制路径也能批量化和流水线化，代价是副本复制会带来额外的网络与磁盘写放大：

- 副本因子 RF=3 时，一份数据要写入 3 个 Broker 的日志文件，占用 3 份磁盘和相应的网络带宽；
- 生产端 `acks=all` 要等同步副本集合（ISR）确认，跨机房或高延迟链路下，确认延迟会直接抬高生产延迟；
- 官方 Topic 配置文档对 `min.insync.replicas` 的说明有一个常被忽略的细节：当 `acks=all` 时，**所有当前 ISR 成员都要确认写入**，`min.insync.replicas` 是允许成功的最小 ISR 数量门槛，而不是“只等这么多个副本”。例如 RF=3、ISR 有 3 个成员、`min.insync.replicas=2`，此时 `acks=all` 仍要 3 个成员都确认；只有 ISR 缩到 2 个时，2 个确认即可成功；ISR 少于 2 个则抛 `NotEnoughReplicas` 或 `NotEnoughReplicasAfterAppend`。

因此，“高性能”和“高可靠”不是同一个维度：`acks=1` 或 `acks=0` 可能降低生产端等待时间，但会改变丢消息语义；而消费可见性还受高水位和 ISR 复制情况约束。可靠交付的完整链路见本博客《Kafka 消息不丢失工程实践：确认、ISR 与端到端提交》，本文只讨论它对吞吐的影响。

### 3. 消费端：Pull 模型与长轮询

Kafka 消费者主动向 Broker 发 Fetch 请求拉取数据。Pull 模型的好处是消费者按自己的处理能力拉取，不会被 Broker 的推送压垮；同时消费者可以一次拉取大块连续日志，天然适合批量处理。

但朴素的 Pull 模型会有空轮询问题：没有数据时消费者不断轮询，浪费 CPU 和网络。Kafka 用长轮询解决：Fetch 请求可以带两个参数，服务端等到“攒够最少字节”或“等待超过最长时间”再返回。

| 消费者配置 | Kafka 4.4 默认值 | 作用 |
| --- | --- | --- |
| `fetch.min.bytes` | `1` | 单次 Fetch 最少返回的字节数；调大可以让服务端等数据攒多再返回，提高吞吐但增加延迟 |
| `fetch.max.wait.ms` | `500` | 数据不足 `fetch.min.bytes` 时，服务端最多等待多久 |
| `fetch.max.bytes` | `52428800`（50 MiB） | 单次 Fetch 响应总字节上限；不是绝对上限，首个批次超过时仍会返回以保证进度 |
| `max.partition.fetch.bytes` | `1048576`（1 MiB） | 单个分区每次返回的最大字节数 |
| `max.poll.records` | `500` | 单次 `poll()` 最多返回的记录数；它不改变底层 Fetch 行为，只在客户端缓存里分批返回 |

消费端最常见的性能问题不在拉取，而在处理：只要业务处理慢于生产速率，消费滞后（lag）就会持续增长；这时加消费者最多加到分区数，超过分区数不会继续提升消费并行度。优化方向通常是批量写库/批量调用下游、把耗时逻辑异步化、合理设置 `max.poll.records` 避免一次拉太多导致超过 `max.poll.interval.ms` 触发重平衡。

## 七、压缩：省带宽、省磁盘，但花 CPU

Kafka 的压缩是**按批次**进行的，不是单条消息压缩。官方 Producer 配置 `compression.type` 的完整可选值是：

| 取值 | 含义 | 一般适用场景 |
| --- | --- | --- |
| `none` | 不压缩 | 已压缩的二进制负载、极低延迟且网络不紧张的场景 |
| `gzip` | Gzip 压缩 | 兼容性要求高、对压缩率有要求且能接受 CPU 开销 |
| `snappy` | Snappy 压缩 | 需要较低 CPU 开销的通用场景 |
| `lz4` | LZ4 压缩 | 高吞吐、低延迟场景的常见默认选择 |
| `zstd` | Zstandard 压缩 | 更看重压缩率、且 CPU 预算可控的场景 |

这些是编码选项；具体压缩率、CPU 消耗和延迟受消息内容、批次大小、压缩级别影响很大，不能只看网上的一组对比数字。正确的做法是用真实消息样本，在目标 Broker 和客户端版本上做 A/B 压测。

### 1. 端到端批压缩怎么走

按官方 Design 文档的描述：

1. 生产者把同一批次的消息一起压缩后发送；
2. Broker 会解压批次做校验，例如核对批次里的记录数是否与批次头声明一致；
3. 校验后，批次仍以压缩形式写入磁盘日志；
4. 消费者拉取时，网络传输的也是压缩批次，由消费者自行解压。

Topic 级 `compression.type` 默认是 `producer`，意思是**保留生产者设置的压缩编码**；也可以显式指定 `uncompressed`、`gzip`、`snappy`、`lz4`、`zstd`。如果 Topic 强制指定了与生产者不同的编码，Broker 就需要解压后重新压缩，既增加 CPU 开销，也破坏了“存储字节原样直传”的路径。

### 2. 什么时候压缩不划算

- **批次太小**：压缩需要足够的数据量才能找到重复模式，单条或几条消息压缩收益很低，甚至因为压缩头导致体积变大。
- **消息本身已经压缩**：图片、视频、已压缩的归档文件再压缩通常没有收益，反而浪费 CPU。
- **消息结构随机或加密**：高熵数据难以压缩。
- **客户端 CPU 已是瓶颈**：压缩把成本从网络/磁盘转移到了 CPU，如果生产者或消费者 CPU 已经打满，开压缩会更慢。
- **Broker 被迫重压缩**：Topic 配置与生产者编码不一致时，Broker CPU 会被额外消耗。

## 八、并行与扩展：分区、线程和磁盘

### 1. 分区数是吞吐与治理的平衡

分区是 Kafka 并行度的基本单位：

- 生产端可以同时向多个分区所在的不同 Broker 发送；
- Broker 可以把不同分区分布到不同磁盘和不同节点；
- 消费组内不同消费者可以并行消费不同分区。

但分区不是免费午餐：

| 分区过多的代价 | 说明 |
| --- | --- |
| 攒批变差 | `batch.size` 按分区计算，分区越多，单分区流量越小，批次越难填满 |
| 文件与索引增多 | 每个分区每个 Broker 都有一组段文件、索引文件，文件句柄和页缓存压力上升 |
| 元数据和控制器负担 | Topic 分区数越多，元数据、Leader 选举和控制器管理成本越高 |
| 重平衡变慢 | 消费者组重平衡要迁移/重新分配更多分区，故障恢复时间变长 |
| 端到端延迟可能上升 | 请求要等更多分区、更多副本确认，尾巴延迟更难控制 |

实践建议：先用压测确定单个分区的可持续吞吐，再按目标吞吐量和消费者并行度反推分区数，并留出增长余量；不要为了“以后可能扩容”一次开几千个分区。Topic 创建时显式指定分区数和副本数，不要依赖 Broker 的默认自动创建。

### 2. Broker 线程模型

Broker 侧几个和吞吐直接相关的线程池/配置：

| 配置 | 作用 | 调优方向 |
| --- | --- | --- |
| `num.network.threads` | 处理网络请求收发、请求队列 | 高并发连接和高网络吞吐时结合 CPU 核数压测调整 |
| `num.io.threads` | 处理磁盘 I/O 和请求执行 | 磁盘/请求处理成为瓶颈时结合磁盘数量和 CPU 压测调整 |
| `num.replica.fetchers` | Follower 从 Leader 拉取副本的并发度 | 副本同步延迟高、分区多时评估调大，但会增加 Leader 负载 |
| `log.dirs` | Broker 日志目录，可配置多个 | 配到多块独立磁盘上，让不同分区分散 I/O；注意已经存在的分区不会自动重新分布 |

这些参数没有放之四海而皆准的数值。正确顺序是：先看 CPU、磁盘 util/await、网络和请求队列指标，确认瓶颈在哪一层，再一次只改一个变量做压测。

### 3. 消息体大小与 `message.max.bytes`

Broker 级 `message.max.bytes` 与 Topic 级 `max.message.bytes` 的默认值均为 `1048588` 字节（约 1 MiB，压缩后的批次大小）。大消息会带来几个连锁反应：

- 单次请求和单次 Fetch 占用更多内存与网络时间，尾延迟上升；
- 大消息会放大积压时的磁盘占用和副本复制时间；
- 消费者单条处理时间变长，更容易触发 `max.poll.interval.ms` 超时和重平衡。

如果确实需要传大消息，优先考虑把大对象放到对象存储、Kafka 只传引用和元数据；必须直接传输时，要同时评估 Broker、生产者、消费者三端的缓冲区和超时配置，并单独压测。

## 九、真实示例：订单事件的生产者与消费者

下面以“订单支付成功事件”为例，给出 Java 客户端的配置方式。示例假设消息体是 JSON 字符串，生产端和消费端都使用 `StringSerializer`/`StringDeserializer`。

### 1. 高吞吐生产者

```java
package com.example.kafka;

import org.apache.kafka.clients.producer.KafkaProducer;
import org.apache.kafka.clients.producer.ProducerConfig;
import org.apache.kafka.clients.producer.ProducerRecord;
import org.apache.kafka.clients.producer.RecordMetadata;
import org.apache.kafka.common.serialization.StringSerializer;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import java.io.Closeable;
import java.time.Duration;
import java.util.Objects;
import java.util.Properties;
import java.util.concurrent.atomic.AtomicLong;

/**
 * 订单事件生产者。
 * KafkaProducer 是线程安全的，通常整个应用共享一个实例，不要每条消息新建。
 */
public final class OrderEventProducer implements Closeable {

    private static final Logger log = LoggerFactory.getLogger(OrderEventProducer.class);

    private final KafkaProducer<String, String> producer;
    private final String topic;
    // 仅用于示例观测：真实项目应接入 Micrometer 等指标系统
    private final AtomicLong failedCount = new AtomicLong();

    /**
     * @param bootstrapServers Kafka 集群地址，多个地址用逗号分隔
     * @param topic            目标 Topic，建议由运维提前创建并明确分区数、副本数
     */
    public OrderEventProducer(String bootstrapServers, String topic) {
        Properties props = new Properties();
        props.put(ProducerConfig.BOOTSTRAP_SERVERS_CONFIG, bootstrapServers);
        props.put(ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG, StringSerializer.class.getName());
        props.put(ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG, StringSerializer.class.getName());

        // 可靠性基线：幂等 + acks=all + 在途请求不超过 5，保持单分区内顺序
        props.put(ProducerConfig.ACKS_CONFIG, "all");
        props.put(ProducerConfig.ENABLE_IDEMPOTENCE_CONFIG, true);
        props.put(ProducerConfig.MAX_IN_FLIGHT_REQUESTS_PER_CONNECTION, 5);

        // 吞吐调优：用 20ms 的等待上限换取更饱满的批次
        // 注意：延迟敏感业务应把 linger.ms 调小并单独压测尾延迟
        props.put(ProducerConfig.LINGER_MS_CONFIG, 20);
        props.put(ProducerConfig.BATCH_SIZE_CONFIG, 128 * 1024);
        props.put(ProducerConfig.COMPRESSION_TYPE_CONFIG, "lz4");
        // 缓冲内存要能容纳在途批次；耗尽时 send() 会阻塞，超过 max.block.ms 抛异常
        props.put(ProducerConfig.BUFFER_MEMORY_CONFIG, 64L * 1024 * 1024);

        // 总投递时限要覆盖重试和等待；官方要求不小于 request.timeout.ms + linger.ms
        props.put(ProducerConfig.DELIVERY_TIMEOUT_MS_CONFIG, 120_000);
        props.put(ProducerConfig.REQUEST_TIMEOUT_MS_CONFIG, 30_000);

        this.producer = new KafkaProducer<>(props);
        this.topic = Objects.requireNonNull(topic, "topic 不能为空");
    }

    /**
     * 异步发送订单支付成功事件。
     * 使用订单号作为 key，保证同一订单的事件进入同一分区并按顺序消费。
     *
     * @param orderId  订单号，作为分区 key
     * @param payload  事件 JSON
     */
    public void sendOrderPaid(String orderId, String payload) {
        ProducerRecord<String, String> record = new ProducerRecord<>(topic, orderId, payload);
        // 不要逐条调用 Future.get()，否则会退化为同步发送并失去攒批收益
        producer.send(record, (RecordMetadata metadata, Exception exception) -> {
            if (exception != null) {
                failedCount.incrementAndGet();
                // 生产环境应写入失败补偿表或告警，而不是只打印日志
                log.error("订单事件发送失败, orderId={}", orderId, exception);
                return;
            }
            log.debug("订单事件发送成功, orderId={}, partition={}, offset={}",
                    orderId, metadata.partition(), metadata.offset());
        });
    }

    /** 获取发送失败计数，供指标采集或健康检查使用。 */
    public long getFailedCount() {
        return failedCount.get();
    }

    /**
     * 关闭生产者：先 flush 把缓冲中的批次发完，再关闭网络连接。
     * 应用优雅停机时必须在销毁 Bean 之前调用。
     */
    @Override
    public void close() {
        producer.flush();
        producer.close(Duration.ofSeconds(30));
    }
}
```

几个和性能直接相关的点：

- `linger.ms=20` 不是让每条消息都等 20ms，而是“最多等 20ms”。流量足够大时批次会被 `batch.size` 提前填满并立即发送。
- `buffer.memory=64 MiB` 比默认 32 MiB 更宽裕，但最终要按峰值生产速率、分区数、消息体和下游抖动评估；盲目调大只是把 OOM 风险推迟。
- `lz4` 是一个常见的吞吐优先起点，但必须用真实消息验证压缩率与 CPU 收益；如果 CPU 已经很高，可以退回 `none` 或换用其他编码压测对比。
- 回调里的失败处理不能只打日志；重试耗尽或缓冲超时后要有业务补偿，具体方案取决于可靠性要求。

### 2. 批量拉取与手动提交的消费者

```java
package com.example.kafka;

import org.apache.kafka.clients.consumer.ConsumerConfig;
import org.apache.kafka.clients.consumer.ConsumerRecord;
import org.apache.kafka.clients.consumer.ConsumerRecords;
import org.apache.kafka.clients.consumer.KafkaConsumer;
import org.apache.kafka.common.serialization.StringDeserializer;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import java.time.Duration;
import java.util.List;
import java.util.Properties;

/**
 * 订单事件消费者。
 * 按批拉取、按批提交位点，适合归档、统计等可以批量处理的场景。
 */
public final class OrderEventConsumer {

    private static final Logger log = LoggerFactory.getLogger(OrderEventConsumer.class);

    private OrderEventConsumer() {
    }

    /**
     * 构建消费者配置。
     * 消费组内消费者数量不要超过 Topic 分区数，否则多出来的实例会空闲。
     */
    public static Properties buildProperties(String bootstrapServers, String groupId) {
        Properties props = new Properties();
        props.put(ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG, bootstrapServers);
        props.put(ConsumerConfig.GROUP_ID_CONFIG, groupId);
        props.put(ConsumerConfig.KEY_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class.getName());
        props.put(ConsumerConfig.VALUE_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class.getName());

        // 关闭自动提交，等一批业务处理完成后再手动提交，避免“先提交后处理失败”丢数据
        props.put(ConsumerConfig.ENABLE_AUTO_COMMIT_CONFIG, false);

        // 长轮询：数据不足 1MiB 时最多等 100ms，用一点延迟换更大的拉取批次
        // 低延迟场景把这两个值调小，例如 fetch.min.bytes=1、fetch.max.wait.ms=50
        props.put(ConsumerConfig.FETCH_MIN_BYTES_CONFIG, 1024 * 1024);
        props.put(ConsumerConfig.FETCH_MAX_WAIT_MS_CONFIG, 100);
        props.put(ConsumerConfig.MAX_PARTITION_FETCH_BYTES_CONFIG, 4 * 1024 * 1024);

        // 单次 poll 最多处理的记录数；不要设得过大导致处理时间超过 max.poll.interval.ms
        props.put(ConsumerConfig.MAX_POLL_RECORDS_CONFIG, 2000);
        return props;
    }

    /**
     * 消费主循环示例。
     * 业务处理必须幂等：手动提交位点只能保证 at-least-once，进程崩溃或重平衡可能重复消费。
     */
    public static void run(String bootstrapServers, String groupId, String topic) {
        try (KafkaConsumer<String, String> consumer =
                     new KafkaConsumer<>(buildProperties(bootstrapServers, groupId))) {
            consumer.subscribe(List.of(topic));
            while (!Thread.currentThread().isInterrupted()) {
                // poll 的超时时间只影响没有数据时的返回间隔，不代表业务处理超时
                ConsumerRecords<String, String> records = consumer.poll(Duration.ofMillis(200));
                if (records.isEmpty()) {
                    continue;
                }

                // 实际项目建议批量落库或批量调用下游，单条 RPC 往往才是消费瓶颈
                for (ConsumerRecord<String, String> record : records) {
                    handle(record);
                }

                // 一批处理完再提交位点；同步提交的耗时也要纳入单批处理时间评估
                consumer.commitSync();
            }
        }
    }

    /** 单条事件处理，示例只记录关键字段；真实实现必须保证幂等。 */
    private static void handle(ConsumerRecord<String, String> record) {
        log.debug("消费订单事件, key={}, partition={}, offset={}",
                record.key(), record.partition(), record.offset());
    }
}
```

这个示例刻意把“拉取配置”和“业务处理”分开看：拉取参数只决定一次从 Broker 拿多少数据，真正决定消费速度的往往是 `handle()` 里的数据库写入或下游调用。如果单条处理慢，再大的 `fetch.min.bytes` 也救不了；这时应该做批量写、并发处理或扩容消费者。

## 十、常见追问与踩坑

### 1. 开了压缩就一定更快吗？

不一定。压缩省的是网络和磁盘，花的是生产者和消费者的 CPU。批次小、消息本身已压缩、CPU 已接近打满时，压缩可能反而变慢。正确做法是固定消息样本和硬件，分别测试 `none`、`lz4`、`zstd` 等配置下的生产吞吐、消费吞吐、P99 延迟和 CPU 使用率。

### 2. 为什么上了 TLS 之后吞吐掉得厉害？

除了 TLS 握手和加解密本身的 CPU 开销外，Kafka 官方 Design 文档明确指出：TLS/SSL 库在用户空间运行，Kafka 当前不支持内核态 `SSL_sendfile`，所以**启用 SSL 时不使用 `sendfile`**。零拷贝路径失效后，CPU 拷贝和加密成本叠加，吞吐下降是正常现象。容量规划要按启用 TLS 的链路单独压测，不能拿明文压测数据直接推算。

### 3. 把 `linger.ms` 设为 0 是不是就不攒批了？

`linger.ms=0` 表示不额外等待，但并不意味着生产者完全不做批量发送。不过相比 4.0 之后的默认值 `5`，它通常会降低批次填充率，在低流量分区或消息体较小时更明显。延迟敏感且吞吐不高的场景可以设为 0 或很小值；高吞吐场景建议保留几毫秒到几十毫秒，并通过 P99 延迟验证收益。

### 4. 为什么 Topic 分区很多，吞吐却没上去？

常见原因有三个：一是每个分区的流量太小，批次填不满，固定开销没有摊薄；二是 Broker 磁盘、网络或页缓存先到了瓶颈，增加分区只是增加争用；三是消费者处理速度跟不上，或者消费者数量已经达到分区上限仍不够处理。分区数要配合压测和监控调整，不能拍脑袋。

### 5. 消费者 lag 持续增长，应该先加机器吗？

先区分是“拉不到”还是“处理不完”：

- 如果 Fetch 延迟正常、`poll()` 能拉到数据但处理耗时长，瓶颈在消费业务逻辑，优先做批量处理、减少同步 I/O、异步化，再加消费者（上限是分区数）。
- 如果 Fetch 很慢或 Broker 磁盘/网络饱和，瓶颈在集群侧，加消费者只会加重 Broker 负担，需要先扩容 Broker、分散分区磁盘或降低副本/压缩压力。
- 如果是生产端流量突增，先确认是否有合理的限流和降级，再考虑扩容。

### 6. 常见踩坑清单

- **逐条同步发送**：在循环里对每条消息 `send().get()`，攒批完全失效。
- **每条消息新建 Producer/Consumer**：连接、元数据、缓冲全部重复创建，启动和销毁开销巨大。
- **Broker 堆内存开太大**：挤压页缓存，导致读性能下降和 GC 停顿增加。
- **忽略 `buffer.memory` 耗尽**：生产速率高但网络抖动时 `send()` 阻塞，业务线程被拖慢。
- **Topic 强制指定压缩编码**：Broker 不得不解压重压缩，CPU 升高且失去端到端直传优势。
- **把大对象直接塞进 Kafka**：放大网络、磁盘、副本和消费处理时间，尾延迟恶化。
- **只看 Broker CPU 不看消费 lag**：消费滞后、页缓存命中下降、磁盘 await 上升往往更早暴露问题。
- **分区 key 分布倾斜**：某个大客户或大订单号的 key 独占一个分区，成为单分区热点。

## 十一、调优顺序与最佳实践

### 1. 推荐的排查顺序

1. **先量基线**：记录生产速率、消费速率、端到端 P50/P99 延迟、消费 lag、Broker CPU/磁盘/网络、JVM GC、页缓存情况。
2. **看消费侧**：业务处理是否是瓶颈？批量化、异步化是否还有空间？消费者数量是否匹配分区数？
3. **看生产侧**：是否同步发送？批次是否填满？`linger.ms`、`batch.size`、`buffer.memory` 是否匹配流量特征？
4. **看网络与压缩**：是否需要压缩？编码选择是否用真实数据压测过？是否启用了 TLS 导致零拷贝失效？
5. **看存储与副本**：磁盘是否打满？分区是否分布不均？副本因子和 `acks` 是否符合可靠性要求而不是一味追吞吐？
6. **最后才调 Broker 线程与分区数**：每次只改一个变量，用相同负载复测，避免多个参数同时改动无法归因。

### 2. 不同场景的配置取向

| 场景 | 生产者取向 | 消费者取向 | 额外注意 |
| --- | --- | --- | --- |
| 支付、订单等可靠性优先 | `acks=all`、幂等开启、保留默认重试与投递超时 | 手动提交位点、业务幂等 | 不要为了吞吐关闭幂等或降低 `acks`，先优化批量和消费逻辑 |
| 日志、埋点等吞吐优先 | 适当增大 `linger.ms` 和 `batch.size`、开启压缩 | 调大 `fetch.min.bytes`/`fetch.max.wait.ms`，批量处理 | 监控消费滞后和磁盘保留周期，防止积压撑爆磁盘 |
| 低延迟控制、实时通知 | 较小 `linger.ms`、按需关闭压缩 | 较小的 `fetch.min.bytes` 和 `fetch.max.wait.ms` | 重点看 P99 而不是平均吞吐，确认分区数不过多 |
| 大消息传输 | 控制批量与缓冲，评估是否改用对象存储引用 | 控制 `max.poll.records`，避免单批处理超时 | 同步调整 `message.max.bytes`、`max.partition.fetch.bytes` 等并单独压测 |
| 高安全要求（TLS） | 按 TLS 链路单独压测容量 | 同上 | 接受 `sendfile` 不可用的现实，增加 CPU 余量或做集群扩容 |

### 3. 最佳实践清单

- **Topic 显式创建**：明确分区数、副本数、保留时间、清理策略和压缩编码，避免依赖自动创建。
- **一个应用共享一个 Producer/Consumer 实例**：`KafkaProducer` 线程安全；`KafkaConsumer` 非线程安全，需单线程使用或自行做线程隔离。
- **生产端全异步 + 回调**：用回调处理失败和观测，应用关闭前 `flush()`。
- **消费端批量处理 + 幂等**：手动提交位点前完成业务处理，重复消费用唯一键或状态机兜底。
- **优先保证端到端压缩**：生产者设置压缩编码，Topic 保持 `compression.type=producer`，避免 Broker 重压缩。
- **给页缓存留内存**：Broker 堆不要盲目开大，容器内存上限要覆盖页缓存需求。
- **分区数按压测反推**：同时考虑攒批、文件句柄、重平衡和消费者并行度。
- **监控四类指标**：生产端（如 `record-send-rate`、`batch-size-avg`、`record-queue-time-avg`、`buffer-exhausted-rate`）、Broker（如 `BytesInPerSec`、`BytesOutPerSec`、`RequestHandlerAvgIdlePercent`、磁盘和网络）、消费端（如 `records-lag-max`、`fetch-latency-avg`）、操作系统（磁盘 await、页缓存命中情况、容器内存回收）。
- **用真实负载压测**：消息大小、key 分布、副本数、TLS、压缩编码、消费逻辑都会改变结论；网上的“最优参数”只能作为起点。

## 十二、总结

Kafka 高性能不是单点魔法，而是一条从上到下的配合链：

1. **顺序追加日志**把随机写变成线性写，**页缓存**把内存压力交给操作系统，**统一消息格式 + sendfile** 减少数据拷贝；
2. **生产者攒批、Broker 批量追加、Follower 批量拉取、消费者批量 Fetch** 把固定开销摊薄，**端到端压缩**进一步降低网络和磁盘压力；
3. **分区并行**决定扩展上限，**副本与 ISR** 决定可靠性成本，**TLS、旧格式转换、Broker 重压缩**会让零拷贝路径退化；
4. 调优必须先定位瓶颈，再在延迟、吞吐、可靠性和成本之间做显式取舍；任何参数都要用自己的负载和硬件验证。

## 参考

- Apache Kafka 4.4 Documentation — Design（Efficiency、The Producer、The Consumer、Replication）
- Apache Kafka 4.4 Documentation — Producer Configs
- Apache Kafka 4.4 Documentation — Consumer Configs
- Apache Kafka 4.4 Documentation — Topic Configs
- Apache Kafka 4.4 Documentation — Broker Configs
- 本博客《Kafka 消息不丢失工程实践：确认、ISR 与端到端提交》

> 核对日期：2026-12-20。以上默认值与机制以 Apache Kafka 4.4 官方文档为准；升级版本或修改 Topic 配置后请重新核对。

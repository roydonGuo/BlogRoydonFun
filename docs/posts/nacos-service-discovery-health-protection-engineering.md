---
title: Nacos 服务发现工程实践：临时与持久实例、健康检查、保护阈值与订阅推送
date: 2026-12-13
category: 后端开发
cover: /covers/backend.svg
tags: [nacos, spring-cloud-alibaba, service-discovery, health-check, distro, registry]
excerpt: "临时实例靠客户端活着，持久实例靠服务端主动检查——这一句决定了下线延迟、脑裂行为和流量去向。顺着实例生命周期往下推，health 与 enabled 的区别、心跳三参数、保护阈值、Distro 与 CP 路径、订阅推送、Spring Cloud Alibaba 的接入边界就能一口气对上。"
---

# Nacos 服务发现工程实践：临时与持久实例、健康检查、保护阈值与订阅推送

<img src="/images/posts/nacos-service-discovery-health-protection-engineering-knowledge-map.png" alt="Nacos 服务发现工程实践：临时与持久实例、健康检查、保护阈值与订阅推送知识串联图" style="border-radius: 10px;" />

临时实例靠客户端活着，持久实例靠服务端主动检查——这一句决定了下线延迟、脑裂行为和流量去向。顺着实例生命周期往下推，`health` 与 `enabled` 的区别、心跳三参数、保护阈值、Distro 与 CP 路径、订阅推送、Spring Cloud Alibaba 的接入边界就能一口气对上。

> 本文适用范围：**Nacos 3.x（服务发现 Naming 模块）、Spring Cloud Alibaba 2023.x starter、Java 17**，事实核对时间为 **2026-12-13**。Nacos 1.x/2.x 的 API 前缀、通信层（HTTP 长短轮询 → gRPC）与 3.x 有差异，升级前请对照 [Nacos 实例生命周期](https://nacos.io/docs/latest/manual/user/naming/instance-lifecycle) 与 [健康、权重与元数据](https://nacos.io/docs/v3.2/manual/user/naming/health-and-metadata) 核对。

## 一、先说结论：注册中心回答的是"现在有哪些可用实例"

很多线上问题被归因成"注册中心有 bug"，实际是三个问题被混成了一个：

1. **实例是否还在**——由生命周期决定，临时实例绑定客户端存活，持久实例由服务端维护。
2. **实例是否健康**——`healthy` 字段，可能来自心跳、主动健康检查、手动更新或节点间同步。
3. **实例是否会被消费者选中**——还要再过 `enabled`、cluster 过滤、权重和**保护阈值**这几道闸。

一个实例"注册成功了"和"消费者能调到它"之间隔着上面三层。把这三层拆开，下面这些现象就都不神秘了：服务明明停了，发现列表里还挂着 30 秒；实例活着但被摘掉；健康实例只剩一台，流量却还在往挂掉的节点上打；扩容后新实例长时间不接流量。

**核心结论：`ephemeral` 不是实例的一个小开关，而是 Service 级的语义，决定了这条实例数据走哪条一致性路径、由谁来判活、多久清理。**

## 二、资源模型：五层定位，缺一层就会串环境

Nacos 服务发现的资源层级是固定的：

```text
namespaceId → groupName → serviceName → clusterName → instance
```

| 层级 | 作用 | 常见误用 |
| --- | --- | --- |
| Namespace | 环境、租户、业务域的**强制隔离** | 拿 group 当环境隔离用 |
| Group | 命名空间内的**弱隔离**，区分同名服务 | 全部塞 `DEFAULT_GROUP` |
| Service | 发现单元，消费者按服务名查询 | 服务名带版本号又带环境后缀 |
| Cluster | 机房、区域、部署单元 | 同机房实例不设 cluster，跨机房乱调 |
| Instance | ip + port + weight + metadata | 用 metadata 当配置中心 |

Namespace 是硬隔离，Group 是软隔离。把测试环境服务注册进生产的 `public` 命名空间，只靠 Group 区分，是一次配置写错就能打穿的事故；正确做法是按环境切 Namespace，Group 留给"同一环境下不同业务线的同名服务"。

Cluster 的价值在**同机房优先**：消费者带上 `clusterName` 查询时，服务端只返回该集群实例；集群内实例全挂且保护阈值生效时，才可能放宽返回范围。跨机房调用延迟和失败率不是靠重试能补回来的，这一层要在部署时定好。

## 三、临时实例与持久实例：两条完全不同的生命周期

这是全文的地基。同样是一次"注册"，背后是两套实现。

### 1. 临时实例：连接即生命，或心跳即生命

临时实例（`ephemeral=true`，Spring Cloud Alibaba 的默认值）是**运行时状态**，不写磁盘持久化，只保留必要的元数据。

判活方式取决于客户端形态，这点最容易被忽略：

- **gRPC SDK 客户端（Nacos 2.x 起的主流形态）**：实例挂在客户端连接上，**连接活着实例就在**。连接断开或释放时，服务端从连接维度移除该 publisher 的注册状态和 subscriber 的订阅状态；客户端重连后，SDK 按 redo 数据重新注册实例、恢复订阅。业务侧不需要再自己实现一套 gRPC 心跳。
- **HTTP / 兼容客户端**：靠**心跳续约**维持存活。心跳只表示"这个实例还活着"，**不会重新解析完整实例元数据**；如果实例已经过期被移除，客户端必须重新注册完整实例信息，而不是继续发心跳。

HTTP 客户端的心跳节奏由三个保留元数据 key 控制（服务端返回的实例字段里能直接看到对应值）：

| 字段 | 元数据 key | 默认值 | 含义 |
| --- | --- | --- | --- |
| `instanceHeartBeatInterval` | `preserved.heart.beat.interval` | 5000 ms | 期望心跳间隔 |
| `instanceHeartBeatTimeOut` | `preserved.heart.beat.timeout` | 15000 ms | 超过此时长未续约标记 unhealthy |
| `ipDeleteTimeout` | `preserved.ip.delete.timeout` | 30000 ms | 超过此时长未续约删除实例 |

三个值的工程含义是：**进程被 kill -9 之后，消费者最多还会看到它"健康"约 15 秒，最多约 30 秒后这条实例才从注册表消失。** 所以"下线要等半分钟"不是慢，是设计使然；要更快，就让应用优雅停机主动发起注销，而不是把心跳间隔调到 1 秒——那只是把注册中心的写入压力乘五。

### 2. 持久实例：服务端主动检查，不随应用下线消失

持久实例（`ephemeral=false`）由服务端持久路径维护，可从服务端 snapshot 恢复，**不会**因为进程停止或连接断开自动删除。

判活方式反过来：**Nacos 服务端主动发起健康检查**。检查类型与端口行为由 Cluster 元数据决定，内置的主动检查器包括：

- `TCP`：能建立连接即视为健康，最常用；
- `HTTP`：按约定路径探测返回码；
- `MySQL`：数据库场景专用；
- `NONE`：不检查，此时**才允许**通过控制台、Admin API 或 Maintainer SDK 手动更新健康状态。

注意 `NONE` 的语义：它是"把判活权交给人/运维系统"，不是"这个实例永远健康"。选 `NONE` 就必须有外部巡检补位，否则宕机实例会一直被返回。

持久实例适合**不集成 Nacos 客户端、但需要长期稳定登记**的东西：自建 MySQL、DNS/CoreDNS、老系统里只能手工登记的设备。云原生环境里 IP 频繁变化的业务应用用它，只会得到一堆永远清不掉的僵尸实例。

### 3. 不要混用：`ephemeral` 是 Service 级语义

官方文档写得很明确：`ephemeral` 是 **Service 级**语义，实例请求里的 `ephemeral` 必须与所属 Service 类型匹配，**不要在同一个 Service 下混用临时实例和持久实例**。

原因不难推：两条路径的数据来源、一致性协议和清理逻辑都不同，混在一起时"这个服务到底谁说了算"就没有答案了。如果服务已经按临时服务创建，再想写入持久实例，正确做法是**重新设计服务结构**（比如拆成两个服务名），而不是强行混合。

```mermaid
flowchart TD
    A[应用启动] --> B{ephemeral}
    B -- true 临时实例 --> C[注册到运行时状态]
    C --> D1[gRPC: 连接存活即健康]
    C --> D2[HTTP: 心跳续约]
    D1 --> E1[连接断开: 移除 publisher 状态]
    D2 --> E2[15s 未续约: 标记 unhealthy]
    E2 --> F2[30s 未续约: 删除实例]
    B -- false 持久实例 --> G[写入持久路径, 可 snapshot 恢复]
    G --> H[服务端主动健康检查 TCP/HTTP/MySQL]
    H --> I[不健康则标记, 实例不自动删除]
```

## 四、一致性：Distro 偏 AP，持久路径偏 CP

注册中心自己也是分布式系统，选型争议大多来自这一层。

按官方资源的表述：

- **临时服务**：实例是"存活客户端持有的运行时状态"，同步走 **偏 AP 的 Distro 路径**。
- **持久服务**：实例是"可恢复的持久资源"，走 **偏 CP 的路径**，依赖元数据持久化与 snapshot 恢复。

Distro 的设计要点可以概括成四条，理解它们就能预判故障行为：

1. **节点平等**：每个节点都能处理写请求，客户端连任意节点都行。
2. **异步复制 + 定期校验**：写入先进本机内存，再异步同步给其他节点，不追求每次写都强一致。
3. **本地读**：查询直接读本机数据，不做跨节点转发，所以读延迟低、可用性高。
4. **新节点全量拉取**：新加入的节点从其他节点拉全量数据补齐。

代价是明确的：**网络分区期间不同节点可能返回不一致的实例视图**，恢复后再收敛。对服务发现来说这是合理取舍——注册中心短暂返回稍旧的列表，比"少数派节点直接拒绝服务"要好得多。反过来说，**不要拿 Nacos 临时实例当配置或状态存储**，它不是强一致存储。

持久实例走 CP 路径，代价是写入需要集群多数派可用。集群只剩一个节点时，临时实例还能读能写，持久实例的写入会失败，而且**不会回退到临时路径**。所以把关键服务设成持久实例之前，先确认 Nacos 集群节点数和数据库（生产环境应外置）都是可靠的。

## 五、健康视图的四个开关：`healthy`、`enabled`、`weight`、`protectThreshold`

发现结果是一个"被过滤过的视图"，不是实例表原样输出。四个开关各管一件事，混用就会互相背锅。

### 1. `healthy` 与 `enabled` 不是一回事

- **`healthy`**：实例当前是否被健康逻辑认为可用。来源可能是临时实例心跳、持久实例主动检查、手动健康更新，或节点间同步。
- **`enabled`**：实例**是否允许接收发现流量**。被禁用的实例不应返回给运行时 OpenAPI 消费者，Java SDK 的选择逻辑也会把它过滤掉。

这个区分在发布和排障时特别有用：想临时把一台机器从流量里摘出来做排查，用 `enabled=false`（控制台/Admin API）；而 `healthy` 是系统判定的结果，人工硬改只应出现在 `NONE` 检查器场景。

**排查口径：实例存在但消费者拿不到，按 `enabled` → `healthy` → cluster 过滤 → 保护阈值 的顺序查，四步内必定位。**

### 2. `weight` 只影响选择，不承诺均衡

`weight` 是实例级字段，供客户端做权重选择，运行时选择通常会忽略 `weight <= 0` 的实例。服务端负责保存和返回权重，但**不保证所有消费者都按权重负载均衡**——最终是否加权，取决于客户端或上层框架（Spring Cloud LoadBalancer、Dubbo 各自有实现）。

所以"我把权重调成 0 了怎么还有流量"这类问题，先看客户端有没有真的按权重选，而不是怀疑服务端。

### 3. 保护阈值：可用性优先的兜底视图

`protectThreshold` 是 0 到 1 之间的浮点数，语义是：

> 当服务下**健康实例占比小于等于**该阈值时，服务端进入**保护视图**，返回更宽的实例集合，并在该视图中把 unhealthy 实例表现为 healthy。

它解决的问题是雪崩：假设 10 台实例挂了 8 台，剩下 2 台本来就会被压垮，此时"只返回健康实例"反而是加速死亡。保护视图把 8 台不健康的也返回，让流量摊薄，赌一部分请求还能成功。

必须记住三条边界：

1. **保护视图里的 healthy 是"表现"，不是真实状态**，服务端记录的健康状态并没有改变；
2. 保护阈值作用在**发现出口**，不影响心跳检查、主动健康检查等状态更新链路；
3. 阈值越接近 1 越容易触发（更倾向返回全部实例），越接近 0 越坚持只返回健康实例。核心流量服务建议 0.5~0.8。

**看到保护阈值生效，要做的不是庆祝"服务没挂"，而是立刻查真实健康实例为什么少了。** 它掩盖的是故障，不是修复故障。

### 4. 元数据的两套来源，运维态覆盖运行时

同一个实例有两类元数据来源：应用注册/心跳时提交的**运行时元数据**（优先级较低），以及通过控制台、Admin API、Maintainer SDK 写入的**运维态元数据**（优先级较高）。同一个 key 同时存在时，对外发现视图以运维态为准。

这条规则很实用：线上要临时改某个实例的行为参数（比如灰度标记），走 Admin API 写运维态元数据，不会被应用下次心跳覆盖掉；但也要清楚，**应用自己改 metadata 配置是改不动这层的**，别在代码里反复折腾。

## 六、订阅与推送：消费者到底怎么拿到变化

服务发现不是每次调用都去问注册中心。链路是"查询 → 缓存 → 订阅 → 推送/失效"。

1. **首次查询**：消费者按 `namespace + group + serviceName`（可选 `clusterName`、`healthyOnly`）拉取实例列表，服务端返回一个视图，包含实例列表、`cacheMillis`、`lastRefTime` 等信息。
2. **本地缓存**：客户端把结果缓存到本地，按 `cacheMillis` 控制新鲜度，避免每次调用都走网络。
3. **订阅**：客户端对关注的 service 建立订阅关系（gRPC 场景走长连接推送），服务端在实例增删、健康状态变化、元数据变更时**主动推送**变更，而不是等客户端轮询。
4. **故障容错**：注册中心短时间不可用时，消费者用本地快照继续工作；Spring Cloud Alibaba 提供 `spring.cloud.nacos.discovery.failure-tolerance-enabled` 开关，开启后在获取实例失败时返回上一次的实例结果，避免 Nacos 抖动把所有调用打挂。

第 4 点是生产必答题：**注册中心不是调用链路上的单点，但"启动时拿不到实例列表"是单点。** 新 Pod 启动瞬间 Nacos 不可用，如果 `failFast=true`（默认）就会直接启动失败，这通常是想要的——总比起飞后带着空实例列表对外服务要好。但如果你的场景是"边缘节点离线可用"，就要显式评估 `failFast`、本地快照目录和容错开关的组合。

另外提醒一句存储位置：Nacos 客户端会把服务快照和 failover 数据写到用户目录下的 `nacos/naming/...` 结构中。容器里 `HOME` 只读或每次重建都会丢的用户，要挂一个可写卷，否则离线容错能力等于没有。

## 七、Spring Cloud Alibaba 落地

### 1. 依赖与最小配置

```xml
<!-- Nacos 服务注册与发现 starter，版本由 Spring Cloud Alibaba BOM 统一管理 -->
<dependency>
  <groupId>com.alibaba.cloud</groupId>
  <artifactId>spring-cloud-starter-alibaba-nacos-discovery</artifactId>
</dependency>
```

```yaml
spring:
  application:
    name: order-service          # 默认注册的服务名，等于 spring.cloud.nacos.discovery.service
  cloud:
    nacos:
      discovery:
        server-addr: 10.0.0.11:8848,10.0.0.12:8848   # 集群地址用逗号分隔，别只写一个
        namespace: prod-ns-id                         # 必须填 namespace 的 ID，不是名字
        group: ORDER_GROUP                            # 弱隔离；同名服务跨业务线时必填
        cluster-name: shanghai-a                      # 机房/可用区，配合同机房优先
        ephemeral: true                               # 临时实例：连接/心跳判活，断开自动摘除
        metadata:
          version: "2.3.1"                            # 版本号放元数据，供灰度路由读取
          zone: sh-c
        register-enabled: true                        # 本地调试可设 false，避免污染注册表
        failure-tolerance-enabled: true               # Nacos 短时不可用时返回上次实例结果
        naming-load-cache-at-start: true              # 启动即加载本地快照，缩短空窗
```

关键配置项速查（默认值来自 Spring Cloud Alibaba 2023.x 官方参考）：

| 配置项 | 默认值 | 说明 |
| --- | --- | --- |
| `spring.cloud.nacos.discovery.ephemeral` | `true` | 临时/持久实例，须与 Service 类型一致 |
| `spring.cloud.nacos.discovery.register-enabled` | `true` | 是否自动注册 |
| `spring.cloud.nacos.discovery.weight` | `1` | 权重，运行时会忽略 `<= 0` |
| `spring.cloud.nacos.discovery.cluster-name` | `DEFAULT` | 集群名 |
| `spring.cloud.nacos.discovery.group` | `DEFAULT_GROUP` | 分组 |
| `spring.cloud.nacos.discovery.fail-fast` | `true` | 获取实例失败是否让启动失败 |
| `spring.cloud.nacos.discovery.naming-load-cache-at-start` | `false` | 启动是否加载本地快照 |
| `spring.cloud.nacos.discovery.failure-tolerance-enabled` | `false` | 获取失败时返回上次结果 |
| `spring.cloud.nacos.discovery.watch.enabled` | `false` | 是否开启 Nacos Watch |

### 2. 注册发生的时机

starter 遵循 Spring Cloud Common 标准，实现了 `AutoServiceRegistration`、`ServiceRegistry`、`Registration`。注册动作由 `WebServerInitializedEvent` 触发——**Web 容器初始化完成、端口确定之后才注册**。这解释了两个常见现象：

- 只注册 `management` 端口以外的业务端口时，注册 IP/端口来自容器实际监听值，而不是配置文件里写的值；
- 在 `ApplicationRunner` 里立刻调用本服务，可能还查不到自己，因为注册事件与 runner 的执行顺序并不保证。

需要"注册完成后再做某事"时，监听 `WebServerInitializedEvent` 之后的事件（如 `ApplicationReadyEvent`），或直接轮询/订阅自身服务实例，而不是在 `@PostConstruct` 里赌时序。

### 3. 优雅停机：主动注销比调心跳更划算

临时实例的默认节奏意味着进程退出后仍有最长约 30 秒的"半死"窗口。Kubernetes 下的标准做法是让窗口尽量落在"流量已经摘除、进程还没退出"的区间：

```yaml
# k8s 容器生命周期钩子片段：先摘流量，再等注册中心感知，最后退出
lifecycle:
  preStop:
    exec:
      command: ["sh", "-c", "sleep 6 && kill -TERM 1"]
```

```java
// Spring Boot 应用侧：优雅停机，让框架先注销实例再关闭线程池
// server.shutdown=graceful 配合 spring.lifecycle.timeout-per-shutdown-phase 控制等待时长
```

思路是：K8s 从 Endpoint 摘流量 → `preStop` 睡几秒覆盖 Nacos 心跳超时与客户端缓存 → 应用收到 SIGTERM → Spring 关闭阶段调用 `deregister` 主动注销、等在途请求结束。**顺序比参数值更重要**；只把 `server.shutdown` 设成 `graceful` 而不处理摘流量顺序，仍然会在滚动发布时打出 5xx。

### 4. 消费端：查询、订阅与容错

```java
// 直接用 Nacos SDK 读取实例视图，用于自定义路由/预热
@Service
public class InstanceViewService {

    private final NamingService namingService;

    public InstanceViewService(NamingService namingService) {
        this.namingService = namingService;
    }

    /** 查询健康实例；clusterName 用于同机房优先，避免跨机房调用 */
    public List<Instance> healthyInstances(String serviceName, String clusterName) throws NacosException {
        // subscribe=true 表示同时建立订阅，后续变更通过 EventListener 推送
        return namingService.selectInstances(serviceName, clusterName, true);
    }

    /** 订阅服务变更；回调里只做轻量缓存刷新，不要做耗时逻辑 */
    public void watch(String serviceName, Consumer<List<Instance>> onChanged) throws NacosException {
        namingService.subscribe(serviceName, "DEFAULT_GROUP", event -> {
            if (event instanceof NamingEvent namingEvent) {
                onChanged.accept(namingEvent.getInstances());
            }
        });
    }
}
```

工程上更推荐让 Spring Cloud LoadBalancer 走标准链路：`@LoadBalanced RestClient/RestTemplate` 或 `@FeignClient(name = "order-service")`，由框架负责实例选择、重试与缓存。手写 SDK 调用只适合两类场景——**路由规则需要业务参与**（灰度、单元化、按 metadata 选版本）和**启动预热**。

## 八、常见追问

**Q1：服务已经停了，为什么列表里还有它？**

临时实例的清理是三段式：心跳超时（默认 15s）标记 unhealthy → 删除超时（默认 30s）移除。想缩短只能走主动注销，或者改 `preserved.heart.beat.*` 元数据，代价是注册中心写入压力上升。

**Q2：Nacos 是 AP 还是 CP？**

分路径回答：临时实例偏 AP（Distro，异步复制 + 本地读），持久实例偏 CP（持久化 + 多数派写入）。一篇文章说"Nacos 是 AP"或"Nacos 是 CP"都不完整，要问清楚说的是哪类服务、哪个模块。

**Q3：`ephemeral=false` 是不是更"稳"？**

不是。它换来的是"不会被自动摘除"，代价是"宕机了也不会被自动摘除，只被标记不健康"。业务应用要的是自动摘除，持久实例适合的是需要人工审计登记的资产类服务。

**Q4：保护阈值能不能替代熔断？**

不能。保护阈值只影响**发现出口返回哪些实例**，不控制调用量、不做失败率统计、不触发降级。它和熔断降级是两层：一个在注册中心侧兜底可用性，一个在调用侧控制失败传播。

**Q5：改了实例元数据为什么不生效？**

两套元数据来源有优先级：运维态（控制台/Admin API）高于运行时（应用注册/心跳提交）。如果运维态已经写了同名 key，应用侧改 metadata 不会覆盖它；反过来，想固化参数就走 Admin API，而不是塞进代码。

## 九、踩坑清单

| 现象 | 根因 | 处理 |
| --- | --- | --- |
| 滚动发布稳定出现少量 5xx | 摘流量与注销顺序错，缓存仍指向旧实例 | `preStop` 覆盖心跳超时，应用侧优雅停机 + 主动注销 |
| 消费者拿到另一个环境的实例 | 用 Group 代替 Namespace 做环境隔离 | 环境切 Namespace，Group 只做业务分组 |
| 扩容后新实例长时间零流量 | 客户端缓存未刷新 / 未建立订阅 | 确认订阅建立，检查 `cacheMillis` 与 watch 配置 |
| 大量实例突然"健康"，但调用全失败 | 保护阈值生效，unhealthy 被表现为 healthy | 查真实健康实例减少原因，别把保护当恢复 |
| 新节点启动偶发失败 | Nacos 抖 + `failFast=true` | 打开 `naming-load-cache-at-start`、`failure-tolerance-enabled` |
| 容器里离线容错失效 | `HOME` 不可写，快照没落盘 | 挂可写卷，或固定快照目录 |
| 持久实例列表里全是僵尸 | 业务应用用了 `ephemeral=false` | 改回临时实例，持久实例只留给资产类服务 |

## 十、选择建议与最佳实践

1. **默认用临时实例**，除非你能明确说出"这个服务需要人工维护、不跑 Nacos 客户端"的理由。
2. **环境用 Namespace 隔离，业务线用 Group 分组，机房用 Cluster 表达**，三层各司其职，别互相顶替。
3. **不要调小心跳间隔来加速下线**，用优雅停机 + 主动注销解决，注册中心的写放大会反噬。
4. **核心服务设保护阈值 0.5~0.8**，同时给它配告警——保护生效必须是告警事件，不能是沉默状态。
5. **Nacos 地址写全集群、开容错、开启动快照**，别让注册中心成为启动期单点。
6. **权重、保护阈值都不是流量治理**，真正的限流、熔断、灰度在网关和调用侧做。
7. **升级前核对版本差异**：Nacos 3.3 起 Client API、SDK 与 gRPC 请求默认需要身份信息，老客户端直连会直接失败；这类变更必须查官方升级说明，不能凭经验。
8. **把 discovery 的配置和 config 的配置分开看**：两者前缀都是 `spring.cloud.nacos`，但 namespace、group、超时、鉴权是各自独立的，混着抄配置是高频事故源。

## 十一、总结

Nacos 服务发现的复杂度不在 API，而在"一份实例数据有多大权力"。`ephemeral` 决定了谁判活、走哪条一致性路径、多久清理；`healthy` 与 `enabled` 把"系统判定"和"人工干预"分开；保护阈值是在健康实例不够时的一次有意识的降级；订阅推送和本地缓存则决定了注册中心抖动会不会变成业务抖动。

把这四层当成四个独立的问题去配置和排障，注册中心就从"玄学组件"变成一个行为可预测的基础设施。

**参考与核对**

- Nacos 官方：[实例生命周期](https://nacos.io/docs/latest/manual/user/naming/instance-lifecycle)、[健康、权重与元数据](https://nacos.io/docs/v3.2/manual/user/naming/health-and-metadata)、[Nacos 概览](https://nacos.io/docs/latest/overview/)
- Spring Cloud Alibaba 官方：[Nacos 服务注册与发现进阶指南](https://sca.aliyun.com/docs/2023/user-guide/nacos/advanced-guide/)（配置项默认值）、[快速开始](https://sca.aliyun.com/en/docs/2023/user-guide/nacos/quick-start/)（实例心跳字段示例）
- 事实核对日期：**2026-12-13**。默认值随版本可能调整，上线前以实际版本返回的实例字段为准。

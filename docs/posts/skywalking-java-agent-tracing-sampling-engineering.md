---
title: SkyWalking 链路追踪工程实践：Java Agent 插桩、sw8 传播与三级采样治理
date: 2026-12-27
category: 后端开发
cover: /covers/backend.svg
tags: [skywalking, 链路追踪, APM, 分布式追踪, java-agent, 采样, 可观测性]
excerpt: "SkyWalking 的接入只是加一行 -javaagent，真正决定生产效果的是四件事：探针在字节码层创建了哪些 Span、Trace/Segment/Span 如何组织、sw8 头如何跨进程与跨线程接力，以及 Agent 头采样、OAP 服务端采样、BanyanDB 尾部采样这三道闸如何分工。本文以 SkyWalking 11.1.0 与 Java Agent 9.8.0 为基线，拆清数据模型、传播协议、日志关联、性能剖析、告警与成本治理的工程边界。"
---

# SkyWalking 链路追踪工程实践：Java Agent 插桩、sw8 传播与三级采样治理

<img src="/images/posts/skywalking-java-agent-tracing-sampling-engineering-knowledge-map.png" alt="SkyWalking 链路追踪工程实践：Java Agent 插桩、sw8 传播与三级采样治理知识串联图" style="border-radius: 10px;" />

SkyWalking 的接入只是加一行 -javaagent，真正决定生产效果的是四件事：探针在字节码层创建了哪些 Span、Trace/Segment/Span 如何组织、sw8 头如何跨进程与跨线程接力，以及 Agent 头采样、OAP 服务端采样、BanyanDB 尾部采样这三道闸如何分工。本文以 SkyWalking 11.1.0 与 Java Agent 9.8.0 为基线，拆清数据模型、传播协议、日志关联、性能剖析、告警与成本治理的工程边界。

> 本文基线：Apache SkyWalking **11.1.0**（2026-11-06 发布，官方文档 Commit `d34eff2`）、SkyWalking Java Agent **9.8.0**（2026-10-08 发布，支持 JDK 8–25）、BanyanDB **0.11.x** 的存储层尾部采样；**事实核对日期 2026-12-27**。SkyWalking OAP、Java Agent、Horizon UI、BanyanDB 各自独立发版，版本号并不一一对应，升级前必须以对应版本文档与兼容性说明重新核对。UI 方面，社区已决定由 **Horizon UI** 接替 Booster，Booster 不再新增功能或修复缺陷。

## 一、先说结论

SkyWalking 不是“挂个探针就有调用链”的单点工具，而是一套从**字节码插桩 → 上下文传播 → 数据模型 → 后端分析 → 存储与界面**的完整链路。把它用稳，只需要抓住下面六个判断：

1. **探针只负责“记”，不负责“存”**：Java Agent 用字节码增强在方法进出、HTTP 调用、JDBC 执行、MQ 收发等位置自动创建 Span，再通过 gRPC 批量上报给 OAP；Agent 挂了不影响业务，但后端不可达且 `agent.keep_tracing=false` 时，数据会被丢弃。
2. **Trace 不是“一组 Span”，而是“一组 Segment”**：SkyWalking 以 `TraceSegment` 为上报、采样和分析的基本单位。同一线程内的 Span 组成一个 Segment；跨线程、跨进程都会产生新的 Segment，并用 `Ref` 指回父级。
3. **拓扑和指标来自分析，不是来自“猜”**：OAP 的 OAL 规则从 Segment 与 Span 中聚合出服务、实例、端点的 SLA、延迟、吞吐和调用拓扑；Trace 存不存、存多少，与这些指标是否准确是两件可以分开治理的事。
4. **跨进程靠 `sw8`，跨线程靠上下文快照**：`sw8` 头携带 Trace ID、父 Segment、父 Span、服务与实例信息；线程池、`CompletableFuture`、定时任务等异步场景不会自动继承 `ThreadLocal`，需要用 Agent 自带的线程池增强或 `@TraceCrossThread`、`RunnableWrapper` 等工具显式传递。
5. **采样有三道闸，作用点和代价完全不同**：Agent 侧 `agent.sample_n_per_3_secs` 在起点按“每 3 秒 N 条 Segment”限流；OAP 服务端采样按比例保留 Segment，但保证指标与拓扑不受影响；BanyanDB 尾部采样在落盘后的 compaction 中看到**整条 Trace**，按端到端时长、错误、标签和健康抽样决定去留。
6. **可观测性必须闭环**：Trace ID 要能写进日志（`%tid` / `%sw_ctx`）、返回给调用方排查、关联性能剖析与告警，否则链路追踪只是一堆点不开的瀑布图。

**一句话结论：SkyWalking 的难点不在接入，而在“数据模型怎么读、上下文在哪里断、采样在哪一层做、成本由谁承担”。把默认值当成显式决策逐项核对，才算真正会用。**

## 二、完整组成：四层架构与核心对象

### 1. 四个组成部分

官方把 SkyWalking 逻辑上拆成四部分。生产环境里它们通常分布在不同的主机或集群中：

| 组成部分 | 职责 | 关键边界 |
| --- | --- | --- |
| Probe 探针 | 采集 Trace、Metrics、Log、Event、Profiling 数据；Java Agent 是其中最主要的一种 | 运行在业务 JVM 内，任何异常或重开销都会直接影响应用 |
| OAP（Platform Backend） | 接收、聚合、分析、流式处理；提供查询与告警 | 可单机或集群部署，集群通过 Kubernetes、ZooKeeper、Consul、Etcd、Nacos 等协调器组成 |
| Storage 存储 | 保存 Trace、Metrics、Logs、拓扑等数据 | 通过 `storage.selector` 可插拔：BanyanDB（官方配置示例默认）、Elasticsearch/OpenSearch、MySQL/PostgreSQL、H2 等 |
| UI 控制台 | 可视化查询、拓扑、告警与运维 | 新一代 **Horizon UI** 已接替 Booster；Horizon 与 OAP 独立发布，有 OAP 版本兼容边界 |

OAP 的默认对外端口是 **gRPC 11800** 与 **HTTP 12800**（两者在 11.1.0 中均改为 boot 完成后统一绑定）。Agent 的 `collector.backend_service` 默认值是 `127.0.0.1:11800`，只适用于本地演示，生产必须改成 OAP 集群地址或负载均衡入口。

### 2. 核心对象与关系

SkyWalking 的对象模型比通用 OpenTracing 多了 Segment 与 Layer，这一点决定了你如何读懂它的 UI：

| 对象 | 含义 | 工程要点 |
| --- | --- | --- |
| Layer | 一类框架或运行时的抽象，如 Java 服务、Kubernetes、Service Mesh、数据库 | 同一个服务在服务网格里可能同时属于多个 Layer |
| Service | 提供相同行为的一组工作负载，通常对应一个应用名或逻辑服务名 | 由 `agent.service_name` 或平台侧定义；多个实例共享同一服务名 |
| Service Instance | 服务中的一个具体工作负载；使用 Agent 时对应一个真实进程 | 默认是 `UUID@hostname`，长度上限 50 个 UTF-8 字符 |
| Endpoint | 服务对外入口，如 HTTP URI 路径、gRPC 方法签名 | 一个 Segment 中第一个 Entry Span 的 operationName 即该 Segment 的 Endpoint |
| Trace | 一次完整请求的端到端链路，由多个 Segment 通过引用关系拼成 | 同一 Trace 的 Segment 可能落在不同服务、实例和线程上 |
| TraceSegment | 一次请求在**单个线程**内采集到的 Span 集合，是 SkyWalking 的上报单位 | 跨线程会新建 Segment，并带一个 `CrossThread` 引用；跨进程带 `CrossProcess` 引用 |
| Span | 一次具体操作，如一次 RPC 调用、一次 SQL 执行、一个本地方法 | 分 Entry、Exit、Local 三类；`spanId` 从 0 开始，根 Span 的 `parentSpanId=-1` |
| Ref | 新 Segment 指向父 Segment 的引用，包含 traceId、父 segmentId、父 spanId、父服务/实例/端点等 | 批量消费 MQ 时一个 Span 可以带多个 Ref |
| Tag / Log | Span 上的键值标签与带时间戳的日志事件 | 不要放密码、令牌、完整身份证号等敏感数据 |

### 3. 一次请求在 SkyWalking 中的完整数据流

```mermaid
flowchart LR
    A["业务线程<br/>Entry Span"] --> B["Exit Span<br/>HTTP / JDBC / MQ"]
    A --> C["Local Span<br/>@Trace 方法"]
    B -->|"sw8 头"| D["下游服务<br/>新 Segment + CrossProcess Ref"]
    A -->|"跨线程快照"| E["线程池任务<br/>新 Segment + CrossThread Ref"]
    A --> F["同线程 Segment 上报"]
    D --> G["OAP Receiver"]
    E --> G
    F --> G
    G --> H["OAL 分析<br/>指标 / 拓扑 / 端点"]
    G --> I["采样与持久化"]
    I --> J["BanyanDB / ES / SQL"]
    J --> K["Horizon UI / 告警"]
```

这张图里最容易被忽略的是 **Segment 的边界**：一个线程里从 Entry 到所有 Exit 的 Span 在同一个 Segment；一旦把任务丢进线程池，或者发出一条 MQ 消息被另一个消费者处理，就进入新的 Segment。调用树能否拼起来，取决于新 Segment 是否正确带上了 Ref。

## 三、Java Agent：无侵入插桩到底做了什么

### 1. Agent 的启动与插桩机制

Java Agent 通过 `-javaagent` 挂到目标 JVM，在业务主类加载之前完成字节码增强。它自身启动时做四件事：

1. 加载 `agent.config`（可被系统属性、环境变量、动态配置覆盖）；
2. 发现并加载 `/plugins`、`/bootstrap-plugins`、`/activations` 目录中的插件；
3. 对目标类做字节码增强，在方法入口/出口插入 Span 生命周期、头部注入与提取逻辑；
4. 启动 gRPC 客户端、采样器、JVM 指标收集器、心跳与上下文传播服务等内核服务。

Agent 包目录结构在官方文档中很明确：

```text
+-- agent
    +-- activations        # 工具包激活包（如 logback/log4j 的 trace 上下文）
    +-- config
    |   +-- agent.config   # 主配置
    +-- plugins            # 默认激活的插件，移除 jar 即禁用
    +-- optional-plugins   # 有性能影响或需按条件开启的可选插件
    +-- bootstrap-plugins  # 需在启动早期增强 JDK 类的插件
    +-- expired-plugins    # 过期插件，不保证可用与维护
    +-- logs               # 默认日志目录，可配置
    +-- skywalking-agent.jar
```

插件机制有三个关键点：

- **`/plugins` 下的 jar 全部生效**：要禁用某个插件，直接删掉或移出对应 jar；也可用 `plugin.exclude_plugins` 按名称排除多个插件。
- **可选插件必须显式搬进 `/plugins`**：官方把“会影响性能”或“只有特定条件才需要”的插件放在 `optional-plugins`，例如 Spring 注解追踪、Spring Cloud Gateway、MyBatis、Spring Transaction、Sentinel、Guava Cache、Kotlin 协程、Nacos 客户端等。它们会生成大量 Local Span，带来额外的 CPU、内存和网络开销。
- **启动参数顺序有要求**：`-javaagent` 必须写在 `-jar` 之前，否则 Jar 启动器会先拉起应用，Agent 来不及增强。容器环境可把参数写到 `JAVA_TOOL_OPTIONS` 或启动脚本中。

### 2. 常用生产配置与默认值

以下默认值来自 Java Agent 9.8.0 的官方配置属性表，核对日期 2026-12-27：

| 配置项 | 默认值 | 说明 | 生产建议 |
| --- | --- | --- | --- |
| `agent.service_name` | `Your_ApplicationName` | 逻辑服务名，最长 50 个 UTF-8 字符 | 必须显式设置为稳定的服务名；支持 `group::name` 分组写法 |
| `agent.namespace` | 未设置 | 隔离跨进程传播的 Header 命名空间 | 多环境共用同一 OAP 时，用命名空间或独立 OAP 隔离 |
| `agent.instance_name` | 空（默认 `UUID@hostname`） | 实例标识，服务内唯一，最长 50 个字符 | 容器内建议用 Pod 名或主机名，便于从实例定位到节点 |
| `collector.backend_service` | `127.0.0.1:11800` | OAP gRPC 接收地址 | 指向内网 OAP 集群或网关，不要暴露公网 |
| `agent.sample_n_per_3_secs` | 未设置 | 小于等于 0 表示采样限制关闭（全量追踪）；正数表示每 3 秒最多采样 N 个 Segment | 除非容量吃紧，否则保持全量，把削减放在服务端或存储层 |
| `agent.span_limit_per_segment` | `300` | 单个 Segment 的 Span 上限 | 过大增加内存与上报体积，过小会截断链路并标记 `isSizeLimited` |
| `agent.trace_segment_ref_limit_per_span` | `500` | 单个 Span 的 Ref 上限 | 批量消费类场景需评估，避免上下文膨胀 |
| `agent.operation_name_threshold` | `150` | operationName 最大长度，不建议超过 190 | 促使端点名参数化，避免高基数 URL 污染指标 |
| `agent.ignore_suffix` | 未设置 | 首 Span 的 operationName 命中后缀则忽略该 Segment | 常用于过滤 `/health`、`/metrics`、`.js`、`.css` 等 |
| `agent.keep_tracing` | `false` | 后端不可用时是否继续追踪 | 默认 false，保护业务；排查探针问题时才临时打开 |
| `agent.force_tls` | `false` | 是否强制 gRPC 通道使用 TLS | 跨网段或合规场景开启，并配置 CA/证书 |
| `agent.authentication` | 未设置 | 后端开启 Token 认证时的匹配令牌 | 与 OAP `receiver-shared`/认证配置配套 |
| `logging.level` | `INFO` | Agent 自身日志级别 | 生产不要开 `DEBUG`，避免自身日志放大 |
| `logging.output` | `FILE` | Agent 日志输出方式 | 保持文件并接入日志采集，防止占满容器磁盘 |
| `profile.active` | `true` | 是否允许执行剖析任务 | 不需要线上剖析可关闭，减少潜在风险面 |
| `meter.active` | `true` | 是否采集并上报 Meter 指标 | 与 `meter.report_interval`（默认 20 秒）一起评估 |

最小启动命令：

```bash
# -javaagent 必须位于 -jar 之前，配置文件路径可在 jar 之后用 -D 指定
java -javaagent:/opt/skywalking-agent/skywalking-agent.jar \
     -Dskywalking.collector.backend_service=oap.internal:11800 \
     -Dskywalking.agent.service_name=order-service \
     -Dskywalking.agent.instance_name=order-service-pod-7f9c \
     -jar order-service.jar
```

系统属性覆盖配置文件中的同名配置，是官方支持的方式。实际落地时更推荐把配置集中在 `agent.config` 或容器环境变量里，避免每个启动脚本各写一套。

### 3. 插件能覆盖什么、不覆盖什么

Java Agent 的插件覆盖了主流 Web 容器、HTTP 客户端、RPC、HTTP Server、JDBC、连接池、缓存客户端、消息中间件、调度框架与日志框架。**它不会自动理解你的业务方法**：你的 Service 内部调用了三个 Repository、做了两次缓存查询，这些是否出现在瀑布图里，取决于 JDBC/Redis 插件是否激活，以及你是否显式加了 `@Trace` 或自定义增强。

因此要建立两个预期：

- **自动插桩负责“边界”**：请求进出服务、访问外部依赖、消息收发，这些是链路的主干；
- **业务关键路径按需补充**：真正需要定位耗时的本地方法，再用 `@Trace` 或 `customize-enhance-trace` 文件增强，不要把所有方法都变成 Span。

## 四、数据模型：Trace、Segment 与 Span 的正确读法

### 1. 三种 Span 类型

| 类型 | 语义 | 典型场景 | 在拓扑中的作用 |
| --- | --- | --- | --- |
| Entry | 服务端入口、MQ 消费者 | Tomcat/Undertow 接收 HTTP、gRPC 服务端、Kafka/RabbitMQ 消费 | 标识“请求进入了一个服务”，其 operationName 作为 Endpoint |
| Exit | 客户端出口、MQ 生产者 | HTTP 客户端调用、JDBC 查询、Redis 访问、发送 MQ 消息 | 标识“服务依赖了谁”，OAP 由此推导服务依赖与调用关系 |
| Local | 进程内的普通方法 | `@Trace` 标注的方法、部分可选插件生成的本地 Span | 不参与拓扑，只用于补充调用栈细节 |

官方协议对 Span 的建议非常直接：**只在跨进程和跨线程等真正必要的位置创建 Span**，因为 Span 越多，序列化、上报体积和存储成本越高。

### 2. Segment 的边界：为什么一次请求会有多个 Segment

一个 `TraceSegment` 包含单个操作系统进程中、单个请求上下文在**同一线程**内产生的所有 Span。由此可以推出几条常见现象：

- **同步调用同服务**：一次 HTTP 请求进来，业务代码里查了 MySQL、调了 Redis、又调了下游服务，这些 Entry/Exit/Local Span 通常都在同一个 Segment 里。
- **线程池异步**：主线程 `submit` 一个任务，子线程里产生的是**新 Segment**，通过 `CrossThread` Ref 指回主线程的 Span；如果没做上下文传递，子线程的 Span 会成为一个新的孤立 Trace，或者根本没有 Trace。
- **跨服务调用**：下游服务收到 `sw8` 头后创建新 Segment，通过 `CrossProcess` Ref 指回上游的 Exit Span。UI 上看到的瀑布图，是后端按这些 Ref 把多个 Segment 拼起来的。
- **MQ 异步**：生产消息是一个 Exit Span；消费消息是另一个服务里的 Entry Span，通过消息头中的 `sw8` 与发送时间戳关联。批量消费时，一个 Span 可以带多个 Ref。

协议里还有一个字段值得注意：`isSizeLimited`。当采集的 Span 数量超过 `agent.span_limit_per_segment` 时，Agent 会截断并把这个 Segment 标记为 `isSizeLimited=true`，提示后端这条链路并不完整。排查“链路缺了一截”时，除了看采样，也要看这个标记和 Agent 日志。

### 3. 指标是怎么从链路中算出来的

OAP 不是把原始 Span 简单存起来就完事。它通过 OAL（Observability Analysis Language）对 Segment 做流式分析，产生：

- 服务、服务实例、端点的响应时间、吞吐、成功率、SLA；
- 服务间、实例间、端点间的调用关系与拓扑；
- 慢 SQL、慢端点等记录；
- 与告警规则匹配的指标序列。

这也是为什么**服务端采样可以只丢 Trace 而不影响指标**：OAL 分析发生在采样决策之前，指标按全量 Segment 计算；被采样丢掉的只是存储中的 Trace 明细。理解这一点，才能正确回答“为什么指标图正常、但点开 Trace 变少了”。

## 五、跨进程传播：sw8 协议与上下文边界

### 1. `sw8` 头到底带了什么

SkyWalking 跨进程传播协议 v3（常称 sw8 协议）规定的标准头是 `sw8`，值为 `-` 分隔的 8 个字段，所有字符串字段都经过 BASE64 编码，整个头值长度应小于 2KB：

| 序号 | 字段 | 含义 | 说明 |
| --- | --- | --- | --- |
| 1 | Sample | 是否采样，0 或 1 | 协议保留字段；SkyWalking Agent 实际总是写 1，接收方不据此重新采样 |
| 2 | Trace ID | 全局唯一 Trace 标识 | BASE64 编码 |
| 3 | Parent Trace Segment ID | 父 Segment 的 ID | BASE64 编码 |
| 4 | Parent Span ID | 父 Span 在父 Segment 中的编号 | 整数，从 0 开始 |
| 5 | Parent Service | 父服务名 | BASE64 编码，长度受限 |
| 6 | Parent Service Instance | 父服务实例名 | BASE64 编码 |
| 7 | Parent Endpoint | 父 Segment 第一个 Entry Span 的操作名 | BASE64 编码，长度小于 150 个 UTF-8 字符 |
| 8 | Peer Host | 客户端访问目标服务使用的网络地址 | BASE64 编码，用于拓扑分析 |

扩展头 `sw8-x` 目前包含两类字段：一是 Tracing Mode（空、0 或 1，为 1 时该上下文产生的所有 Span 都标记 `skipAnalysis=true`）；二是客户端发送时间戳，用于 MQ 等异步 RPC，消费端据此自动打上 `transmission.latency` 标签。

此外还有可选的跨进程关联头 `sw8-correlation`，格式为逗号分隔的 `base64(key):base64(value)`，官方建议总键数少于 3 个、每个值小于 128 字节，Java 侧通过 `TraceContext.putCorrelation` / `getCorrelation` 读写。它适合放少量业务关联字段（例如订单号、租户标识），不适合放大段上下文。

### 2. 谁负责注入，谁负责提取

在 Java 生态中，HTTP 客户端的 Exit Span 负责把当前上下文编码进 `sw8` 请求头；服务端插件的 Entry Span 负责从入站请求头提取。消息中间件同理：生产者把上下文写进消息属性，消费者读取后继续链路。只要链路中的每个节点都使用支持该协议的探针，并原样传递请求头/消息头，Trace 就能串起来。

最常见的断链原因恰恰在“中间那一跳”：

- 网关、Nginx、CDN、WAF 配置了“只透传白名单 Header”，把 `sw8`、`sw8-x`、`sw8-correlation` 过滤掉；
- 自己写的 HTTP 客户端或 MQ 生产者绕过了被插桩的库（例如直接用底层 Socket、手动拼 HTTP 报文）；
- 异步任务提交到线程池前没有传递上下文；
- 消息经过中转服务时，业务代码重新构造了消息体与消息头，丢掉了原始属性。

### 3. 采样决策在入口做一次

最新协议文档特别强调：SkyWalking 的 Agent 默认对 Trace 采样 100%，`sw8` 中的 Sample 字段在实际中不用于接收端重新决策；**采样应由发起 Trace 的服务决定一次**，后续服务收到合法 `sw8` 后直接继续追踪，不再按自己的采样率二次丢弃。否则一条链路的各段各自采样，会出现大量“半条链路”。

这条原则同样适用于服务端采样与尾部采样：它们是在 Trace 已经完整上报之后，在 OAP 或存储层做的取舍，而不是在传播协议里重新掷骰子。

### 4. 安全边界：`sw8` 是诊断上下文，不是信任凭证

- **入口要清洗**：来自公网的请求不应被信任其自带的 `sw8`，网关应剥离外部传入的追踪头，由内部探针重新生成，避免被伪造 Trace ID 污染链路或实施日志注入。
- **不要放敏感信息**：`sw8` 与 `sw8-correlation` 的值只是 BASE64，不是加密；关联字段只放业务 ID，不放手机号、身份证号、令牌。
- **保护 OAP 入口**：Agent 到 OAP 的 gRPC 通道应限制在内网，跨网段时开启 TLS 与 Token 认证；OAP 的查询端口不应直接对公网开放。

## 六、异步与跨线程：上下文为什么总在这里丢

### 1. 丢失的根因

SkyWalking 在 Java 侧使用线程上下文保存当前 Trace 与 Segment。普通 `ThreadLocal` 不会自动跨线程复制，所以把 `Runnable` 提交给线程池、用 `CompletableFuture.supplyAsync` 异步执行、或者用 `@Scheduled` 跑定时任务时，子线程默认看不到父线程的上下文。

即使 Agent 对 JDK 线程池、`CompletableFuture` 等做了增强，生产代码里仍有大量边界需要显式处理：自建线程、`parallelStream`、ForkJoinPool、反应式编程、第三方调度框架、事件总线等。

### 2. 按侵入程度选择合适的传递方式

| 方式 | 适用场景 | 侵入性 | 注意事项 |
| --- | --- | --- | --- |
| Agent 自动增强 | JDK 线程池、`CompletableFuture`、部分调度框架 | 无 | 依赖插件支持范围，升级 Agent 后应回归验证 |
| `@TraceCrossThread` | 自定义 `Callable` / `Supplier` 实现类 | 低 | 给类加注解即可，在任务执行时恢复上下文 |
| 包装器 API | 匿名类、Lambda 形式的异步任务 | 低 | `RunnableWrapper`、`CallableWrapper`、`SupplierWrapper`、`FunctionWrapper`、`ConsumerWrapper` |
| 手动快照 API | 自建线程、复杂调度、非标准执行器 | 高 | 需在正确的时机捕获与恢复，并在 `finally` 中清理 |
| 业务显式传递 | 跨进程、跨消息、跨系统 | 中 | 通过业务字段或协议头携带 Trace ID，仅用于关联，不替代上下文传播 |

### 3. 代码示例：让异步任务接回主链路

```java
@Service
public class OrderService {

    private final AuditRepository auditRepository;
    private final ExecutorService auditExecutor;

    public OrderService(AuditRepository auditRepository, ExecutorService auditExecutor) {
        this.auditRepository = auditRepository;
        this.auditExecutor = auditExecutor;
    }

    /**
     * 支付主流程：@Trace 会为该方法创建 Local Span，
     * @Tag 会把入参和返回值中的字段打到当前 Span 上，便于按订单号检索。
     */
    @Trace
    @Tag(key = "orderId", value = "arg[0]")
    @Tag(key = "payStatus", value = "returnedObj.status")
    public PayResult pay(Long orderId) {
        // 把业务关联字段放进 Correlation 上下文，后续跨线程/跨进程会一并传播
        TraceContext.putCorrelation("biz.orderId", String.valueOf(orderId));

        PayResult result = doPay(orderId);

        // 审计写入放到独立线程池：必须包装 Runnable，否则子线程产生的新 Segment 找不到父级
        auditExecutor.execute(RunnableWrapper.of(() -> {
            // 子线程内仍可读取到 traceId 与 correlation，日志也能带上正确的 TID
            AuditRecord record = new AuditRecord(orderId, result.getStatus(), TraceContext.traceId());
            auditRepository.save(record);
        }));

        return result;
    }

    private PayResult doPay(Long orderId) {
        // 省略支付渠道调用、状态更新等业务逻辑
        return new PayResult("SUCCESS");
    }
}
```

如果是自己实现的 `Callable` / `Supplier`，可以直接用注解：

```java
/**
 * 自定义 Callable：加 @TraceCrossThread 后，
 * 提交到线程池执行时会自动继承提交时刻的 Trace 上下文。
 */
@TraceCrossThread
public class RiskCheckTask implements Callable<RiskResult> {

    private final Long orderId;

    public RiskCheckTask(Long orderId) {
        this.orderId = orderId;
    }

    @Override
    public RiskResult call() {
        // 这里的日志会带有主线程的 traceId；产生的 Span 通过 CrossThread Ref 指回父 Span
        return new RiskResult(orderId, true);
    }
}
```

两个容易忽略的细节：

- **`RunnableWrapper.of` 的包装发生在任务提交时**，捕获的是提交线程当时的上下文；如果在任务真正执行前主线程又开启了新的 Span，子任务不会感知到，这符合异步语义，不要误以为是 Bug。
- **线程池复用不会把上下文“粘”在线程上**，但自定义线程工厂、`InheritableThreadLocal` 或错误的线程本地缓存仍可能造成上下文串号；对日志中 TID 与业务对不上的情况，优先检查是否绕过了包装器。

## 七、可观测闭环：日志、指标、剖析与告警

### 1. 日志关联：让 `traceId` 进日志

Java Agent 的日志工具包提供两种模式：一是在日志 pattern 中使用 `%tid` 输出 Trace ID，二是用 `%sw_ctx` 输出完整上下文 `SW_CTX: [serviceName,instanceName,traceId,traceSegmentId,spanId]`。以 Logback 为例：

```xml
<!-- pom.xml 中引入与 Agent 同版本线的工具包：org.apache.skywalking:apm-toolkit-logback-1.x:9.8.0 -->
<configuration>
    <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
        <encoder class="ch.qos.logback.core.encoder.LayoutWrappingEncoder">
            <!-- 使用 MDC 版本的 Layout：%X{tid} 在 AsyncAppender 下也能正确传递 -->
            <layout class="org.apache.skywalking.apm.toolkit.log.logback.v1.x.mdc.TraceIdMDCPatternLogbackLayout">
                <Pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} [%X{tid}] [%thread] %-5level %logger{36} - %msg%n</Pattern>
            </layout>
        </encoder>
    </appender>

    <root level="INFO">
        <appender-ref ref="CONSOLE"/>
    </root>
</configuration>
```

几个必须知道的边界：

- 版本支持：官方文档写明 Logback 工具包支持 **1.2.x 到 1.6.x，但排除 1.5.13**。1.5.13 的上游回归会破坏 `%tid`、`%sw_ctx` 的注册，升级到 1.5.14 及以上即可；使用 Logback 1.6.x 需要工具包 9.8.0 或更高版本。
- 9.8.0 起，布局类不再向整个 JVM 全局注册转换词；如果你在普通 `<encoder><pattern>` 中使用 `%tid` 或 `%sw_ctx`，需要像下面这样显式声明 `<conversionRule>`：

```xml
<!-- 普通 pattern encoder 中使用的转换词需要显式注册 -->
<conversionRule conversionWord="tid"
                converterClass="org.apache.skywalking.apm.toolkit.log.logback.v1.x.LogbackPatternConverter"/>
<conversionRule conversionWord="sw_ctx"
                converterClass="org.apache.skywalking.apm.toolkit.log.logback.v1.x.LogbackSkyWalkingContextPatternConverter"/>
```

- 如果希望日志直接上报到 OAP，而不是先落到本地再采集，可以接入 `GRPCLogClientAppender`（Logback）或 `GRPCLogClientAppender`（Log4j2）。它会自动为日志附带 Trace ID、Segment ID、Span ID，默认发送格式化后的消息；通过 `plugin.toolkit.log.transmit_formatted=false` 可改为发送原始模板与参数标签。
- Agent 未激活时，`%tid` 输出 `TID: N/A`，`%sw_ctx` 输出 `SW_CTX: N/A`。这不是日志框架问题，而是探针没挂上或工具包未生效。

Log4j2 的对应转换词是 `%traceId` 与 `%sw_ctx`。注意 9.8.0 修复了此前 `apm-toolkit-log4j-2.x` 中 `Log4j2Plugins.dat` 缺失导致 `%traceId` 无法解析的问题，使用 Log4j2 的项目应优先升级到 9.8.0。

### 2. 指标：JVM 与业务 Meter

即使不接入任何业务埋点，Java Agent 默认也会采集 JVM 指标（如内存、GC、线程等），默认采集周期 `jvm.metrics_collect_period=1` 秒，并通过 `meter.report_interval=20` 秒上报一次；`meter.max_meter_size` 默认 500，`jvm.buffer_size` 默认 600。

业务侧需要自定义指标时，可以使用 `apm-toolkit-meter` 提供的 Meter API。要注意指标基数控制：不要把用户 ID、订单号、完整 URL 作为标签值，否则 OAP 的指标序列会爆炸，存储与查询都会恶化。

### 3. 性能剖析：从“慢在哪个服务”到“慢在哪一行代码”

SkyWalking 自带进程内性能剖析（Profiling），由 Agent 以“任务”形式动态下发。Java 侧基于 **AsyncProfiler** 采样，可分析 CPU 周期与 Java 堆分配事件；官方文档说明 Java Agent 已支持跨线程请求的剖析。

追踪剖析任务在创建时要求填写以下参数：

| 参数 | 作用 |
| --- | --- |
| Service | 要对哪个服务下的探针下发任务 |
| Endpoint | 具体端点，例如 `POST:/api/orders` |
| Start Time | 任务开始时间，可立即执行或定时执行 |
| Duration | 任务持续时间 |
| Min Duration Threshold | 只有端点耗时超过该阈值才触发剖析，避免采集大量无效数据 |
| Dump Period | 线程栈采集周期（毫秒） |

剖析是按需启用的重型工具：它会周期性抓取线程栈，虽然 AsyncProfiler 开销较低，也不应长期常驻开启。合理做法是：先由 Trace 定位到慢端点，再创建一个短时间、带最小耗时阈值的剖析任务，拿到方法级耗时后及时结束任务。

### 4. 告警：把指标转成可执行的信号

OAP 的告警由 `config/alarm-settings.yml` 驱动，核心是规则（rules）加钩子（hooks）。规则表达式使用 MQE（Metrics Query Expression），根节点必须是比较或布尔运算，返回 1 表示触发。一个精简示例如下：

```yaml
# config/alarm-settings.yml（节选）
rules:
  # 规则 ID 必须以 _rule 结尾，同一规则内只能使用同一实体层级的指标
  order_service_rt_rule:
    expression: avg(service_resp_time) > 1000   # 平均响应时间超过 1000ms
    period: 5                                   # 统计最近 5 分钟
    silence-period: 5                           # 触发后静默 5 分钟，避免重复轰炸
    recovery-observation-period: 2              # 连续 2 个周期条件为 false 才发恢复通知
    message: 服务 {name} 近 5 分钟平均响应时间超过 1000ms
    tags:
      level: WARNING

hooks:
  webhook:
    default:
      is-default: true
      urls:
        - http://alert-bridge.internal:8080/skywalking/alarm
```

告警抖动和漏报通常来自三个地方：`period` 与 `silence-period` 没配合好；对高基数的端点级指标配了没有 `include-names` 限制的规则；以及 OAP 集群未真正生效导致指标按节点分裂、告警规则只看到部分数据。官方特别提醒：集群模式下要确认各节点已正确注册，否则指标会不准确、告警也可能不触发。

### 5. UI：Horizon 接棒 Booster

SkyWalking 社区已投票决定由 Horizon UI 接替 Booster，Booster 停止维护（包括缺陷与安全修复）。Horizon 主要面向 OAP 11.x，连接 OAP 10.x 时只支持有限能力，且需要开启模板只读模式；`apache/skywalking-ui:latest` 已指向 Horizon，原来跟随 `latest` 的部署升级后会直接切换控制台。存量系统升级前应核对 OAP 版本、仪表盘自定义项与访问入口。

## 八、采样与成本治理：三道闸要分工，不要互相打架

链路数据的成本来自三个乘数：**QPS × 单请求 Span 数 × 存储保留时长**。一条 20 个 Span 的链路，每个 Span 带标签、日志和引用，单条体积并不小；高流量服务如果全量落盘一周，存储会非常可观。SkyWalking 提供了三道位置不同的闸门，作用对象和副作用各不相同。

### 1. 第一道闸：Agent 头采样

- **配置**：`agent.sample_n_per_3_secs=N`，表示每 3 秒最多采样 N 个 **TraceSegment**；未设置或小于等于 0 表示采样限制关闭，即全量采样（默认行为）。
- **决策时机**：Trace 在起点（根 Span）开始时决定是否采样；后续服务继承上游的 `sw8`，不会二次采样。
- **优点**：在探针端直接减少序列化与网络上报，节省带宽与 Agent CPU。
- **代价**：直接丢掉整条 Trace，错误与慢请求也可能被随机丢弃；因为按 Segment 计数，高 QPS 服务上很难同时保证“保留所有异常”。此外，默认采样 100% 的语义经常被误解为“默认不采样”。

### 2. 第二道闸：OAP 服务端采样

- **配置**：`trace-sampling-policy-settings.yml` 中的 `default.rate`（精度 1/10000，10000 表示 100%）与 `default.duration`（慢 Trace 阈值，毫秒，默认 -1 表示不启用）；可为具体服务配置 `services[].rate` 与 `services[].duration`，服务级配置优先于默认值。
- **错误与慢请求兜底**：`agent-analyzer.default.forceSampleErrorSegment` 默认 `true`，采样开启时会强制保留错误状态的 Segment；慢 Segment 由 `duration` 阈值兜底。
- **关键优点**：指标、实例、端点、拓扑的统计精度与全量采样一致，只减少存储中的 Trace 明细。
- **关键边界**：它以 **Segment** 为单位工作，不保证拿到完整 Trace——上游或下游的 Segment 可能被采样掉，链路会出现断点；如果大部分请求都是慢请求或错误，实际保留率会远高于配置的 `rate`，甚至接近 100%。

### 3. 第三道闸：BanyanDB 尾部采样（OAP 11 + BanyanDB 0.11+）

SkyWalking 11.0.0 与 BanyanDB 0.11.0 引入了存储层尾部采样：数据先写入 BanyanDB 的 Hot 阶段，在后台 compaction 重写文件时，采样器看到**整条 Trace** 做一次统一判定；被丢弃的 Trace 不再写入合并后的文件，空间得以回收。Warm/Cold 阶段不会被采样。

按官方博客，核心机制如下：

- **开启方式**：默认关闭。需要在 BanyanDB 数据节点加载采样器插件（使用 `-plugins` 镜像配合 carrier 镜像提供 `.so`），并在 OAP 的 `bydb.yml` 中启用 pipeline；只开 OAP 而不具备插件的数据节点不会生效。
- **决策事件**：`PIPELINE_EVENT_MERGE`（默认，随日常 compaction 执行）与可选的 `PIPELINE_EVENT_FINALIZE`（周期性兜底扫描）。两者都是尽力而为，不保证每条 Trace 在过期前都被评估。
- **保留规则（任一命中即保留）**：端到端时长达到 `durationThresholdMs`；`keepErrors=true` 且 Trace 带错误；命中 `keepTagRules` 中的任意可检索标签；其余 Trace 按 `healthySampleRate` 做基于 Trace ID 哈希的稳定抽样。
- **默认值参考**：原生 Trace group 的 `enabled` 默认 `false`，`mergeGraceSeconds` 默认 `1800`，`durationThresholdMs` 默认 `500`，`keepErrors` 默认 `true`，`healthySampleRate` 默认 `0.1`；Zipkin group 的默认时长阈值为 `1000` 毫秒。
- **重要边界**：它只处理 Hot 阶段；与服务端采样是**相互独立**的两道闸，同时开启会让丢弃率相乘。如果存储能承受宽限期内的全量数据，尾部采样往往能得到更完整的 Trace。

### 4. 三道闸怎么选

| 维度 | Agent 头采样 | OAP 服务端采样 | BanyanDB 尾部采样 |
| --- | --- | --- | --- |
| 作用位置 | 业务 JVM 内，根 Span 创建时 | OAP 分析前 | BanyanDB 数据节点 compaction 时 |
| 决策粒度 | 单个 Segment | 单个 Segment | 完整 Trace |
| 指标与拓扑 | 会受影响（数据未上报） | 不受影响 | 不受影响 |
| 保留错误/慢请求 | 难以精准保证 | 支持错误与慢 Segment，但可能断链 | 整条 Trace 保留错误、慢请求、指定标签 |
| 节省什么 | Agent CPU、序列化、网络、存储 | 存储 | 存储空间（写入后再回收） |
| 主要代价 | 可能丢关键链路 | 链路可能不完整 | 需要支持插件的 BanyanDB，配置与运维复杂 |
| 推荐场景 | 极高流量且链路价值均匀 | 存储受限、能接受半截链路 | 需要完整 Trace 且以 BanyanDB 为存储 |

**落地建议**：默认保持 Agent 全量上报；先用服务端采样控制存储水位，并把错误与慢请求兜底打开；如果使用 BanyanDB 0.11+ 且需要“错误/慢请求整条保留”，再评估尾部采样，同时把服务端采样调低或关闭，避免两道闸叠加。无论选哪种，都要监控实际保留率与采样器状态，而不是只看配置文件。

### 5. 除了采样，还能从哪里降本

1. **控制 Span 数量**：非必要不开可选插件（MyBatis、Spring Transaction、Guava Cache、Sentinel 等会产生大量 Local Span）；合理设置 `agent.span_limit_per_segment`；通过 `agent.ignore_suffix` 过滤健康检查与静态资源。
2. **控制端点基数**：REST 路径参数化，避免 `/orders/123`、`/orders/124` 变成不同 Endpoint；`agent.operation_name_threshold` 只是截断保护，不解决基数问题。
3. **控制标签体积**：严禁把请求体、响应体、SQL 参数、Header 全量写入 Tag；MongoDB 等插件的 `trace_param` 默认关闭，不要随意打开。
4. **控制保留周期**：按业务排障窗口设置存储 TTL，而不是默认永久保留。
5. **控制采集范围**：非核心服务、批处理任务可单独设置服务名与采样策略，不要和在线服务共用一套“全量保留”的预期。

## 九、真实示例：订单服务接入 SkyWalking 9.8.0

### 1. 依赖与配置

业务工程只引入需要的工具包（Agent 本身不打进应用包）：

```xml
<!-- 与 Agent 保持同一版本线：9.8.0 -->
<dependency>
    <groupId>org.apache.skywalking</groupId>
    <artifactId>apm-toolkit-trace</artifactId>
    <version>9.8.0</version>
</dependency>
<dependency>
    <groupId>org.apache.skywalking</groupId>
    <artifactId>apm-toolkit-logback-1.x</artifactId>
    <version>9.8.0</version>
</dependency>
```

Agent 配置要点（`agent/config/agent.config`）：

```ini
# 服务名与实例名：服务名决定 UI 中的 Service，实例名用于区分 Pod/主机
agent.service_name=order-service
agent.instance_name=order-service-pod-7f9c

# OAP 集群入口；生产环境应指向内网负载均衡，不要使用默认的 127.0.0.1:11800
collector.backend_service=oap.internal:11800

# 默认不限制采样，全量上报；存储压力交给 OAP 服务端采样或 BanyanDB 尾部采样
agent.sample_n_per_3_secs=-1

# 忽略健康检查，避免产生无意义链路
agent.ignore_suffix=/health,/metrics

# 后端短暂不可用时不在业务线程无限堆积；保持默认 false 即可
agent.keep_tracing=false

# 控制台日志排查完记得改回 INFO，避免 Agent 自身日志占满磁盘
logging.level=INFO
logging.output=FILE
```

### 2. 在接口层把 Trace ID 回给调用方

```java
@RestController
@RequestMapping("/api/orders")
public class OrderController {

    private final OrderService orderService;

    public OrderController(OrderService orderService) {
        this.orderService = orderService;
    }

    /**
     * 支付接口：响应头回写 X-Trace-Id，
     * 前端或调用方反馈问题时可直接拿该 ID 到 SkyWalking UI 定位整条链路。
     */
    @PostMapping("/{orderId}/pay")
    public ResponseEntity<PayResult> pay(@PathVariable Long orderId) {
        PayResult result = orderService.pay(orderId);
        return ResponseEntity.ok()
                .header("X-Trace-Id", TraceContext.traceId())
                .body(result);
    }
}
```

将 `X-Trace-Id` 作为诊断标识回传是常见做法，但要注意：**只出不进**。不要让客户端传入的 `X-Trace-Id` 或 `sw8` 直接成为服务端上下文的来源；入口网关应剥离外部追踪头，由内部探针生成新的上下文。

### 3. 在 OAP 中配置尾部采样（可选）

如果使用 BanyanDB 0.11+ 且需要按完整 Trace 保留异常请求，可在 OAP 的 `bydb.yml` 中按官方示例配置：

```yaml
storage:
  banyandb:
    trace:
      pipeline:
        # 尾部采样默认关闭，必须显式开启
        enabled: ${SW_STORAGE_BANYANDB_TRACE_PIPELINE_ENABLED:true}
        # 默认只做 MERGE；需要兜底扫描时再加 FINALIZE
        enabledEvents: ${SW_STORAGE_BANYANDB_TRACE_PIPELINE_ENABLED_EVENTS:PIPELINE_EVENT_MERGE,PIPELINE_EVENT_FINALIZE}
        # 宽限期：比该时间更新的 Trace 不会被判定，默认 1800 秒
        mergeGraceSeconds: ${SW_STORAGE_BANYANDB_TRACE_PIPELINE_MERGE_GRACE_SECONDS:1800}
        plugins:
          - name: sw-trace-sampler
            path: ${SW_STORAGE_BANYANDB_TRACE_SAMPLER_SO:sw-trace-sampler.so}
            abiVersion: 1
            config:
              # 端到端超过 1000ms 的 Trace 保留
              durationThresholdMs: ${SW_STORAGE_BANYANDB_TRACE_SAMPLER_DURATION_THRESHOLD_MS:1000}
              # 带错误的 Trace 保留
              keepErrors: ${SW_STORAGE_BANYANDB_TRACE_SAMPLER_KEEP_ERRORS:true}
              # 其余健康 Trace 只保留 5%
              healthySampleRate: ${SW_STORAGE_BANYANDB_TRACE_SAMPLER_HEALTHY_SAMPLE_RATE:0.05}
              # 命中可检索标签的 Trace 也保留，例如数据库类型或队列名
              keepTagRules: ${SW_STORAGE_BANYANDB_TRACE_SAMPLER_KEEP_TAG_RULES:[]}
```

对应的 BanyanDB 数据节点需要运行支持插件的镜像（`-plugins` 配合 carrier 镜像提供采样器 `.so`），否则配置不会生效。开启后可在 UI 的 **BanyanDB → Trace Sampling** 页面确认 **Active Samplers** 大于 0 且 **Plugin Load Failures** 为空。

## 十、常见追问

### 1. 挂了 Agent 却看不到拓扑，先查什么？

按顺序排查：① Agent 启动日志是否报 `backend_service` 连接失败；② `agent.keep_tracing` 是否为默认 `false` 且后端当时不可达；③ `agent.ignore_suffix` 或业务过滤是否把请求全部忽略；④ 是否设置了 `agent.sample_n_per_3_secs` 导致只保留了少量 Segment；⑤ OAP 是否真的组成了集群——`core/gRPCHost` 或 `internalComHost` 配错时，多节点可能注册成同一个节点，指标和拓扑会不准确。

### 2. 为什么指标图正常，但 Trace 列表里查不到？

这是服务端采样（或尾部采样）生效的典型表现：服务端采样只丢 Trace 明细，指标与拓扑仍按全量 Segment 计算。先检查 `trace-sampling-policy-settings.yml` 的 `rate` 与服务的覆盖配置，以及是否启用了 BanyanDB 尾部采样。

### 3. 同一条链路在 UI 上为什么断成几截？

常见原因包括：跨线程没有传递上下文（线程池、`CompletableFuture`、自建线程未包装）；网关或代理过滤了 `sw8`；MQ 生产/消费端没有正确携带与提取消息头；入口设置了 `agent.ignore_suffix`；服务端采样按 Segment 丢弃导致部分 Segment 缺失；或者超过了 `agent.span_limit_per_segment` 触发 `isSizeLimited`。

### 4. `agent.sample_n_per_3_secs` 和服务端 `rate` 有什么区别？

前者在业务 JVM 的根 Span 处按“每 3 秒 N 个 Segment”做头采样，被丢弃的数据不会上报，因此会同时影响指标、拓扑和 Trace；后者在 OAP 分析之后按比例保留 Trace，指标与拓扑不受影响，但可能得到不完整的链路。两者不要同时设置得很低，否则丢弃率会相乘。

### 5. 日志里的 `[TID: N/A]` 是怎么回事？

说明日志框架的 Layout 没有拿到 Agent 上下文。常见原因：Agent 没挂上；使用了普通 pattern 而没有用 SkyWalking 的 Layout 或 `<conversionRule>`；Logback 版本是 1.5.13；工具包版本与 Agent 不匹配。先确认 Agent 启动日志，再确认 `pom.xml` 与 `logback-spring.xml`。

### 6. 为什么不用手工生成 `traceId` 传给下游？

SkyWalking 的 `traceId` 与 Segment、Span、采样状态、父级引用共同构成上下文，手工伪造一个字符串放进日志或 Header，下游无法据此创建合法的 `Ref`，也无法正确延续链路。正确做法是使用 `TraceContext.traceId()` 读取，或通过 `sw8` 协议由探针注入/提取。

### 7. Agent 会影响性能吗？主要开销在哪里？

开销主要来自三部分：字节码增强后的 Span 创建与上下文切换、Span 的序列化与 gRPC 上报、以及开启可选插件后产生的 Local Span 数量。控制手段是：只开必要插件、限制 Span 数量、合理过滤健康检查、不要打开调试级别的 Agent 日志。上线前用真实流量做对比压测，比看任何“性能开销百分比”都可靠。

### 8. 为什么升级到 9.8.0 后 WebFlux 工程报错或日志不生效？

9.8.0 有破坏性调整：`apm-toolkit-webflux` 更名为 `apm-toolkit-webflux-5.x` 与 `apm-toolkit-webflux-6.x`，包名也分别改为 `org.apache.skywalking.apm.toolkit.webflux.v5` 与 `.v6`，以适配 Reactor 3.5+（Spring Boot 3.x/4.x）。此外 9.7.0 的二进制发行包存在 macOS AppleDouble 元数据污染问题，官方已从下载页移除并建议升级到 9.8.0。升级前要同时检查工具包依赖与日志配置。

### 9. SkyWalking 能接 OpenTelemetry 吗？

可以。SkyWalking 11.1.0 的 `receiver-otel` 默认把 OTLP Trace 存为原生 `otlp` 模型（可切回旧 `zipkin` 转换路径），并支持 Zipkin 格式接入；它也能接收 OpenTelemetry Metrics。若团队同时有 OTel 生态，需要明确以哪套探针与协议为主，避免同一条请求被两套探针重复采集。

### 10. UI 用 Booster 还是 Horizon？

新部署直接用 Horizon。Booster 已停止维护，Horizon 主要面向 OAP 11.x；连接 OAP 10.x 需要限制为只读模板模式且部分排障能力受限。升级前核对 OAP 版本，并确认原来自定义的仪表盘在 Horizon 中是否需要重新配置。

## 十一、踩坑清单

| 坑 | 表现 | 正确处理 |
| --- | --- | --- |
| `-javaagent` 写在 `-jar` 之后 | Agent 不生效，日志没有 TID，UI 无数据 | 参数顺序放到 `-jar` 之前，容器检查启动脚本 |
| 只改 Agent 配置不改服务名 | UI 中出现 `Your_ApplicationName` 或服务名混乱 | 每个服务显式设置 `agent.service_name`，实例名保持唯一 |
| 入口未剥离外部 `sw8` | 外部可伪造 Trace ID、污染链路 | 网关清洗追踪头，内部重新生成上下文 |
| 自定义线程池未包装 | 异步任务产生孤立 Trace 或断链 | 使用 `RunnableWrapper` / `SupplierWrapper` / `@TraceCrossThread` |
| 打开过多可选插件 | Span 数量暴涨、CPU 和存储上升 | 按排障需要开启，定期复核 `optional-plugins` |
| 直接把 URL 当 Endpoint | 端点基数爆炸，指标不可聚合 | 路径参数化，用 `agent.operation_name_threshold` 兜底 |
| 同时开 Agent 采样与服务端采样 | 实际保留率远低于预期，错误链路大量丢失 | 只保留一道主闸，另用错误/慢请求规则兜底 |
| OAP 集群未正确配置 | 指标不准、告警不触发、节点显示异常 | 检查 `internalComHost` / `gRPCHost` 与集群节点列表 |
| Logback 1.5.13 或工具包版本不匹配 | `%tid` 无法解析、Layout 启动失败 | 升级 Logback 到 1.5.14+，工具包与 Agent 对齐到 9.8.0 |
| Agent 自身日志占满磁盘 | 应用节点磁盘告警 | `logging.level=INFO`，配置日志轮转与采集 |

## 十二、选择建议与最佳实践

### 1. 什么时候选 SkyWalking

| 需求 | 更适合的选择 | 说明 |
| --- | --- | --- |
| Java 为主、希望无侵入快速获得调用链、拓扑、JVM 指标与告警 | SkyWalking | 开箱即用程度高，OAP 原生提供指标分析和告警 |
| 多语言统一、强调厂商中立、已有 OpenTelemetry Collector 体系 | OpenTelemetry + 后端（Jaeger/Tempo 等） | SkyWalking 也能接收 OTLP，但需评估双栈重复采集 |
| 需要 Service Mesh / eBPF / Kubernetes 统一观测 | SkyWalking 或 OTel 生态 | SkyWalking 提供 Mesh receiver、eBPF 与 K8s 监控，但组件更多，运维成本更高 |
| 需要针对生产请求做方法级性能剖析 | SkyWalking（进程内 Profiling）或独立 profiler | SkyWalking 的剖析是按需任务，不适合长期常驻 |

### 2. 上线前的落地清单

1. **锁定版本组合**：记录 OAP、Java Agent、BanyanDB、Horizon 的版本，核对兼容矩阵；不要把不同大版本混搭上线。
2. **统一命名与资源属性**：服务名、实例名、命名空间、层级规范统一；容器环境把 Pod 名写入 `agent.instance_name`。
3. **探针参数基线化**：`agent.config` 纳入配置管理，禁止各服务随意覆盖；明确 `agent.keep_tracing`、日志级别、Span 上限。
4. **先保证上下文完整**：网关透传 `sw8`，异步任务使用包装器，MQ 生产消费验证链路不断；再谈采样。
5. **采样策略显式化**：默认 Agent 全量，OAP 服务端采样设置容量水位与错误兜底；使用 BanyanDB 尾部采样时要验证插件加载与宽限期。
6. **日志与 Trace 对齐**：统一日志格式带 `tid` 或 `sw_ctx`，排障手册写明“拿到 Trace ID 之后怎么查”。
7. **告警分层**：服务级告警给值班，端点级与实例级告警给对应团队；配置静默期与恢复观察期，避免告警风暴。
8. **容量与演练**：按峰值 QPS 估算 Span 写入量，预留存储与 OAP 节点；至少演练一次 OAP 节点故障与数据恢复流程。

## 十三、总结

SkyWalking 的核心设计可以压缩成一条链：

**字节码探针产生 Span → 同线程聚成 Segment → 跨进程用 `sw8` 接力、跨线程用上下文快照接力 → OAP 按 Segment 算出指标与拓扑 → 存储层按需保留 Trace → UI/日志/告警消费同一套上下文。**

真正需要记住的工程边界只有五条：

1. Segment 是上报、采样和分析的基本单位，不是 Span；
2. 自动插桩只覆盖框架边界，业务关键路径需要显式 `@Trace`；
3. 上下文在网关、线程池、MQ 这三处最容易断；
4. Agent 采样、服务端采样、BanyanDB 尾部采样是三道不同的闸，作用点与代价不同，不要盲目叠加；
5. 指标准不准、Trace 全不全、日志能否关联，取决于是否理解了这三道闸和它们的位置。

把这五条想清楚，SkyWalking 就不再是“启动脚本里加个 `-javaagent`”，而是一套可规划、可治理、可排障的可观测性基础设施。

## 参考

- Apache SkyWalking 官方文档 11.1.0 — Overview、Trace Data Protocol v3、Cross Process Propagation Headers Protocol v3、Cross Process Correlation Headers Protocol v1
- Apache SkyWalking 官方文档 11.1.0 — Backend Storage、Cluster Management、Trace Sampling at server side、Alarm
- Apache SkyWalking Java Agent 9.8.0 官方文档 — Setup Java Agent、Agent Configuration Properties、Optional Plugins、Advanced Features、Application Toolkit Trace / Logback / Log4j2
- Apache SkyWalking Java Agent 9.8.0 发布说明（2026-10-08）与 9.7.0 撤回说明
- Apache SkyWalking 官方博客《SkyWalking 11 与 BanyanDB 0.11：在存储引擎内部实现 Trace 尾部采样》（2026-09-07）
- Apache SkyWalking 官方博客《Horizon UI 1.0 正式发布：SkyWalking 新一代控制台接棒 Booster》（2026-09-10）
- 本博客《Spring Cloud 负载均衡工程实践：Ribbon 七种策略、LoadBalancer 供给链与自定义路由》
- 本博客《OpenFeign 远程调用工程实践：声明式契约、超时重试与连接池边界》

> 核对日期：2026-12-27。以上默认值、配置键与协议字段以 Apache SkyWalking 11.1.0、Java Agent 9.8.0、BanyanDB 0.11.x 的官方文档与发布说明为准；升级到更高版本前，请按实际版本文档重新核对变更。

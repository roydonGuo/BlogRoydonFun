---
title: 消息顺序消费工程实践：单活动消费者、业务键分片与重试乱序
date: 2026-12-03
category: 后端开发
cover: /covers/backend.svg
tags: [java, rabbitmq, kafka, 消息队列, 顺序消费, 幂等, 分布式]
excerpt: "顺序不是 MQ 的一个开关，而是某个作用域内的相对顺序。本文拆开生产、路由、消费、重试四个环节的乱序点，用 RabbitMQ 的单活动消费者与 Kafka 的分区语义给出两条实现路径，并落到业务键分片、按 key 串行与版本号兜底。"
---

# 消息顺序消费工程实践：单活动消费者、业务键分片与重试乱序

<img src="/images/posts/mq-message-ordering-engineering-knowledge-map.png" alt="消息顺序消费工程实践：单活动消费者、业务键分片与重试乱序知识串联图" style="border-radius: 10px;" />

顺序不是 MQ 的一个开关，而是某个作用域内的相对顺序。本文拆开生产、路由、消费、重试四个环节的乱序点，用 RabbitMQ 的单活动消费者与 Kafka 的分区语义给出两条实现路径，并落到业务键分片、按 key 串行与版本号兜底。

## 一、先说结论：顺序是“作用域内的相对顺序”

面试里问“怎么保证消息顺序”，标准答法通常是“单队列单消费者”。这句话不算错，但它只回答了最窄的一格。真实工程里必须先把两件事说清楚：**作用域**和**依赖关系**。

顺序的作用域有三层：

| 作用域 | 含义 | 典型实现成本 |
|---|---|---|
| 全局有序 | 整个主题下所有消息严格按发送顺序处理 | 极高，几乎等于放弃水平扩展 |
| 分区（队列）有序 | 同一个队列/分区内部有序 | 中，是主流方案 |
| 业务键有序 | 同一订单、同一账户、同一用户内部有序 | 低，是绝大多数业务的真实需求 |

严格程度也分两种：

- **严格串行**：前一条处理完，后一条才能开始。适合状态机、账务流水。
- **因果不倒退**：允许并发，但最终状态不能被旧消息覆盖。适合大多数更新型事件。

还有一个判断前提：**消息之间必须存在因果依赖，才值得为顺序付出代价**。用户浏览日志、埋点上报、通知推送这类事件，彼此独立，强行串行只会把吞吐砍到单线程水平。先问一句“这两条消息换顺序会出事吗”，答案是不会，就不要做顺序保证。

三条硬结论，后面所有内容都围绕它们展开：

1. **队列级 FIFO 只在“单队列 + 单活跃消费者 + 无重投递”时成立**，三者缺一，顺序就可能被打破。
2. **跨队列、跨分区没有全局顺序**，任何宣传“全局有序”的方案，本质都是把并发度压到 1。
3. **真正的乱序源头往往不是 MQ，而是生产者重试和消费者线程池**。MQ 只负责自己那一段，其他段要自己兜。

## 二、一条链路上的六个乱序点

把消息从业务代码到业务结果拆成六段，每段的乱序原因都能独立讨论。

```mermaid
flowchart LR
  A["业务线程池<br/>并发发布"] --> B["生产者重试<br/>重发插队"]
  B --> C["Exchange 路由<br/>分散到多队列"]
  C --> D["队列<br/>多消费者竞争"]
  D --> E["消费线程池<br/>并发处理"]
  E --> F["失败重试<br/>后续消息先成功"]
```

| 环节 | 乱序原因 | 是否 MQ 能解决 |
|---|---|---|
| 生产端 | 多个线程/多个 channel 并发发布，谁先拿到连接谁先发 | 不能，需要业务侧收敛 |
| 生产端 | 发送失败重试，重发的消息晚于后续消息到达 | 不能，需要幂等或序号 |
| 路由 | 同一业务实体的消息被路由到不同队列 | 不能，需要固定路由键 |
| 队列 | 多个活跃消费者轮询取消息，处理完成顺序天然交错 | 能，SAC 或每队列一个消费者 |
| 消费端 | 单消费者内部再用线程池并发处理 | 不能，需要按 key 串行 |
| 重试 | 一条消息失败后进入重试/死信，后面的消息先被处理 | 不能，需要按 key 阻塞或版本号兜底 |

这张表的价值在于：**面试问“怎么保证顺序”，答单队列单消费者只能覆盖第四行**。剩下五行才是线上真正出事的地方。

## 三、RabbitMQ：官方承认的边界在哪

RabbitMQ 官方文档对顺序的描述非常克制，值得逐句读。Queues 指南的说法是：

> A queue is an ordered collection of messages providing FIFO semantics. When publishing on a single channel, messages are enqueued in publishing order in every queue they are routed to. When publishing happens on multiple connections or channels, their sequences of messages will be routed concurrently and interleaved.

翻译成工程语言：**“单 channel 发布 → 每个被路由到的队列都按发布顺序入队”**，但多个 channel 之间是并发交错的。也就是说，业务里随手开线程池往同一个交换机发消息，生产端就已经不保序了。

官方同时明确了两种会改变实际投递顺序的情况：

1. **消息优先级**：高优先级消息会先被投递，优先级队列天然不遵守 FIFO。
2. **同一队列有多个活跃消费者**：Broker 仍然按 FIFO 出队，但任何**重投递**都会改变顺序。重投递发生在消费者 `nack` 且要求重新入队（requeue）、或者 channel 关闭时还有未确认消息的时刻。重投递的消息会被打上标记（AMQP 0-9-1 是 `redelivered=true`）。

官方给出的保序方案只有两条，原文列得很清楚：

- **方案一：用 Stream**。Stream 是不可变的追加日志，每条消息在发布时就分配 offset，offset 永不改变；多个消费者可以并发处理同一条流而不影响顺序，配合 stream filtering 把工作切成互不相交的子集。
- **方案二：用队列 + 单活动消费者（Single Active Consumer，SAC）**。同时只有一个消费者收到消息；消费者把消息退回队列时，必须按收到的顺序退回；仲裁队列要设置投递上限（delivery limit），这样消息才会被重新放回**队头**；AMQP 0-9-1 下不要用 `basic.get`；停消费者时优先关闭 channel 而不是 `basic.cancel`。

### 3.1 单活动消费者怎么开

SAC 通过队列参数 `x-single-active-consumer=true` 声明，classic 与 quorum 队列都支持。几个容易被忽略的细节：

- 队列上第一个注册的消费者成为 active，其余消费者处于等待状态；active 挂掉后自动选一个顶上，这是它比 exclusive consumer 更省事的地方。
- **SAC 不能用 policy 开**，只能在声明队列时用队列参数开。官方的理由很直接：policy 是动态的，如果运行中把 SAC 关掉，Broker 会立刻把消息并发发给所有消费者，语义正好反了。
- **SAC 与 exclusive consumer 互斥**，同时使用会报错。
- 对 quorum 队列，如果新注册的消费者优先级更高，队列会停止向当前 active 投递，等所有消息确认后再切换 active。

```java
@Configuration
public class OrderedQueueConfig {

    /**
     * 声明订单事件队列：开启单活动消费者，保证同一队列内只有一条消费通道。
     * x-single-active-consumer 只能在声明时设置，无法通过 policy 动态开启。
     */
    @Bean
    public Queue orderEventQueue() {
        return QueueBuilder.durable("order.event.q0")
                // 同时只有一个消费者激活，故障时自动切换到备用消费者
                .withArgument("x-single-active-consumer", true)
                // 配置死信交换机，避免消费失败的消息无限重回队头堵住整条队列
                .deadLetterExchange("order.event.dlx")
                .deadLetterRoutingKey("order.event.dead")
                .build();
    }
}
```

### 3.2 消费者侧的三个参数

SAC 只是保证“同一时刻一个消费者”，它管不到消费者内部的并发。Spring AMQP 的 `SimpleMessageListenerContainer` 官方说明是：**默认只启动一个消费者**；`concurrentConsumers` 决定固定消费者数量，`maxConcurrentConsumers` 允许根据负载动态扩容。

所以保序场景的配置要同时收紧四处：

```yaml
spring:
  rabbitmq:
    listener:
      simple:
        # 固定单消费者，禁止动态扩容，否则同一队列又变回多消费者竞争
        concurrency: 1
        max-concurrency: 1
        # 预取 1：拿到一条、处理完、确认后再取下一条，避免手里压着一批乱序完成
        prefetch: 1
        # 必须手动确认，自动 ack 会在业务失败时提前删消息，重投递语义就没了
        acknowledge-mode: manual
        # 业务异常不重回队列，交给死信；否则失败消息会在队头反复横跳
        default-requeue-rejected: false
```

`prefetch=1` 是保序与吞吐之间的硬取舍：它把“在途消息”压到 1 条，吞吐直接等于单线程处理能力。真要用，就得配合后面的**业务键分片**，用多队列换并发，而不是用一个队列硬扛。

另外提醒一个高频坑：Spring Boot 默认在**重试关闭**时，监听方法抛异常会让消息被无限重投（`defaultRequeueRejected` 默认允许重新入队）。在保序队列上，这等于把队头堵死——一条坏消息能让整条队列停摆。要么像上面一样设为 `false`，要么开启重试并配合 `RejectAndDontRequeueRecoverer`，让重试耗尽后进死信。

### 3.3 需要并发但又要局部有序：按业务键分片

官方在保序清单的最后给了这条路：如果既要并发、又要**按领域实体**（比如订单 ID）保序，可以用 `x-modulus-hash` 交换机把消息按业务键分散到多个队列，每个队列配一个单活动消费者。（早期版本里更常见的是 `x-consistent-hash` 一致性哈希交换机，两者解决的是同一类问题。）

```text
order.event.exchange (x-modulus-hash, 按 routingKey 取模)
   ├── order.event.q0  ← 单活动消费者 A   （订单号 % 4 == 0）
   ├── order.event.q1  ← 单活动消费者 B   （订单号 % 4 == 1）
   ├── order.event.q2  ← 单活动消费者 C
   └── order.event.q3  ← 单活动消费者 D
```

这样并发度等于队列数，而每个订单的消息永远落在同一个队列、由同一个消费者串行处理。代价是**扩缩容会有迁移抖动**：队列数从 4 改到 8，取模结果整体变化，同一个订单的历史消息和新消息可能落到不同队列。所以分片数要在设计期定死，或者改用一致性哈希降低迁移比例。

## 四、Kafka：分区内有序，别指望分区之间

Kafka 的顺序语义比 RabbitMQ 更“结构化”，官方 Design 文档的原话是：

> Our topic is divided into a set of totally ordered partitions, each of which is consumed by exactly one consumer within each subscribing consumer group at any given time.

两个关键词：**totally ordered partitions**（分区内全序）和 **exactly one consumer**（同一消费者组内，一个分区同一时刻只被一个消费者消费）。这就是“分区有序”的全部底气，也解释了为什么**消费者数量超过分区数没有意义**——多出来的消费者分不到分区，只是空转。

分区选择靠 key。官方对语义分区的描述是：允许用户指定分区键，用哈希决定落到哪个分区；如果 key 选的是 user id，那么这个用户的所有数据都会进同一个分区，消费者因此可以做局部性假设。**所以“同一订单有序”在 Kafka 里等价于“用订单号做 key”**，不需要额外机制。

### 4.1 生产端：重试才是乱序的真凶

很多人以为 Kafka 天然有序，实际上生产端有一个明确的乱序窗口。官方 Producer Configs 原文：

> if this configuration is set to be greater than 1 and `enable.idempotence` is set to false, there is a risk of message reordering after a failed send due to retries

这句话说的是：`max.in.flight.requests.per.connection` 大于 1、幂等关闭、且开启重试时，第一批发送失败重试、第二批却成功了，broker 上第二批就会排在第一批前面。**问题不在 MQ，在“并发在途 + 重试”这个组合**。

官方当前版本的默认值如下（核对日期 2026-12-03，适用于 Kafka 4.x；2.x 老集群的默认值不同，务必自行核对）：

| 配置 | 默认值 | 与顺序的关系 |
|---|---|---|
| `enable.idempotence` | `true` | 开启后保证每条消息在流中只写一份，重试不会产生重复 |
| `acks` | `all` | 幂等要求 `acks=all`，否则会被自动关闭或抛 `ConfigException` |
| `retries` | `2147483647` | 幂等要求 `retries > 0` |
| `max.in.flight.requests.per.connection` | `5` | 幂等要求 ≤ 5；>5 时 broker 只保留 5 个批次，旧批次可能被挤掉 |
| `delivery.timeout.ms` | `120000` | 官方建议用它控制重试总时长，而不是手调 `retries` |

这里有个很容易踩的坑：**只要显式设置了冲突配置而又没显式开启幂等，Kafka 会静默关闭幂等**；如果显式写了 `enable.idempotence=true` 但配置冲突，则直接抛 `ConfigException` 启动失败。前者更危险，因为线上不会有任何报错，只是某天开始出现重复和乱序。

```java
@Configuration
public class OrderedProducerConfig {

    /**
     * 订单事件生产者：显式声明幂等，避免“默认值被冲突配置静默关闭”的坑。
     */
    @Bean
    public ProducerFactory<String, String> orderProducerFactory() {
        Map<String, Object> props = new HashMap<>();
        props.put(ProducerConfig.BOOTSTRAP_SERVERS_CONFIG, "kafka-1:9092,kafka-2:9092");
        props.put(ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG, StringSerializer.class);
        props.put(ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG, StringSerializer.class);
        // 显式开启幂等：重试不会写出重复消息，也不会打乱分区内顺序
        props.put(ProducerConfig.ENABLE_IDEMPOTENCE_CONFIG, true);
        // 幂等要求 acks=all，这里显式写出来，防止被更高优先级的配置覆盖
        props.put(ProducerConfig.ACKS_CONFIG, "all");
        // 在途请求上限不超过 5，超过则 broker 保留的批次不够，幂等失效
        props.put(ProducerConfig.MAX_IN_FLIGHT_REQUESTS_PER_CONNECTION, 5);
        // 用总时长控制重试，而不是无限次重试到业务超时
        props.put(ProducerConfig.DELIVERY_TIMEOUT_MS_CONFIG, 120_000);
        return new DefaultKafkaProducerFactory<>(props);
    }
}
```

生产端还有两个常被忽略的乱序点：

- **业务侧多个线程共用同一个 Producer 实例是安全的**（Producer 线程安全），但“先算后发”的顺序由业务线程决定，谁先调用 `send` 谁先入队，这点和 RabbitMQ 的多 channel 问题同源。
- **跨分区没有顺序**。用 `orderId` 做 key 只保证同一订单有序；如果你想按“创建时间”全局有序，只能单分区，吞吐会被锁死在一个分区上。

### 4.2 消费端：并发与重试都会破坏顺序

消费端有三处要注意：

1. **单分区单消费者是顺序的天然保障**，所以 `concurrency` 不要超过分区数；超过只是空转，还会让 rebalance 更频繁。
2. **不要在监听方法内部再丢线程池**。`@KafkaListener` 里 `executor.submit(...)` 一秒就能把分区内顺序打散，这是线上最常见的自伤。
3. **失败重试会阻塞整个分区**。主流客户端（含 Spring Kafka 的 `DefaultErrorHandler`）在消费异常时会把位点回退到失败消息重新投递，这保住了顺序，但代价是这个分区在重试期间完全停摆，且 `max.poll.interval.ms` 可能被拖爆导致 rebalance。

如果为了不阻塞而选择“跳过失败消息、丢进死信”，那就等于主动放弃顺序：后面的消息先成功，旧消息稍后重放，业务状态可能被回退。**这种情况下必须补版本号兜底**，见第七节。

## 五、分片键怎么选：顺序与并发的唯一杠杆

要同时拿到“有序”和“吞吐”，唯一的杠杆是**把顺序的作用域缩小到业务键**，再用分片把不同业务键铺开。分片键的选择直接决定系统上限。

| 分片键 | 顺序保证 | 倾斜风险 | 适用场景 |
|---|---|---|---|
| 订单号 | 同一订单全序 | 低（订单号通常均匀） | 订单状态机、支付流水 |
| 用户 ID | 同一用户全序 | 中（大 V/大客户会热点） | 账户余额、积分、购物车 |
| 商户 ID | 同一商户全序 | 高（头部商户占大头） | 结算、对账 |
| 商品 ID | 同一商品全序 | 高（爆款商品） | 库存扣减 |
| 全局单键 | 全局全序 | 无（但吞吐=1） | 极少，如序列号生成 |

**倾斜是分片的头号敌人**。选商品 ID 做分片键，一个爆款就能把某一个队列打成积压数十万，其他队列闲着。解决办法不是加大分片数，而是换维度（按 `商品ID + 仓库ID` 组合键）或者对热点键做二次拆分，并在分片逻辑之外加**热点检测**：某个分片的消费延迟显著高于其他分片时告警。

```java
/**
 * 按业务键选择分片：同一 orderId 永远落到同一分片，
 * 保证“单键有序、多键并行”。
 */
public final class ShardRouter {

    private final int shards;

    public ShardRouter(int shards) {
        if (shards <= 0) {
            throw new IllegalArgumentException("分片数必须为正数");
        }
        this.shards = shards;
    }

    /**
     * 计算分片下标。
     * 使用 String.hashCode 而不是随机哈希：它对同一字符串在任意 JVM 上都返回相同值，
     * 是跨实例路由一致的前提；Math.floorMod 负责把负的哈希值收敛到非负区间。
     */
    public int indexOf(String bizKey) {
        return Math.floorMod(bizKey.hashCode(), shards);
    }

    /**
     * 生成队列名。分片数一旦上线就不要再改，
     * 改分片数会让同一业务键的旧消息和新消息落到不同队列，顺序直接断掉。
     */
    public String queueName(String prefix, String bizKey) {
        return prefix + ".q" + indexOf(bizKey);
    }
}
```

`String.hashCode()` 的取值由 JDK 规范固定（`s[0]*31^(n-1) + ...`），跨进程稳定，这是它能用于路由的前提。但它的分布对结构化 ID 不友好：`ORD-0001`、`ORD-0002` 这种连续后缀在取模后往往扎堆。真实项目里建议对业务键加一层扰动（例如先拼上租户前缀，或换成 Murmur3 这类分布更均匀的哈希），上线前用真实样本跑一遍分布直方图。

## 六、单消费者内部还要并发：按 key 串行

有些场景无论如何都要在消费端做并发：一条消息的处理链路里既有几次 RPC，又有数据库写入，单线程跑不动。这时正确的做法不是“把消息丢进公共线程池”，而是**按业务键把任务路由到固定槽位**，同一个键永远进同一个槽位。

```java
/**
 * 按业务键串行、跨业务键并行的执行器。
 * 每个槽位内部是单线程，因此同一 orderId 的任务天然有序；
 * 不同 orderId 落在不同槽位，可以并行。
 */
public class KeyOrderedExecutor implements AutoCloseable {

    private final ExecutorService[] slots;

    public KeyOrderedExecutor(int slots) {
        this.slots = new ExecutorService[slots];
        for (int i = 0; i < slots; i++) {
            // 每个槽位一个单线程池，配合有界队列防止无界堆积
            this.slots[i] = new ThreadPoolExecutor(
                    1, 1, 0L, TimeUnit.MILLISECONDS,
                    new ArrayBlockingQueue<>(2_000),
                    r -> new Thread(r, "order-worker-" + i),
                    new ThreadPoolExecutor.CallerRunsPolicy());
        }
    }

    /**
     * 提交任务。同一个 bizKey 的任务永远进入同一个槽位，
     * 从而在不加锁的前提下保证单键顺序。
     */
    public void execute(String bizKey, Runnable task) {
        int idx = Math.floorMod(bizKey.hashCode(), slots.length);
        slots[idx].execute(task);
    }

    @Override
    public void close() {
        for (ExecutorService slot : slots) {
            slot.shutdown();
        }
    }
}
```

三个配套约束，缺一个就会退化：

1. **ack 必须在任务真正执行完之后**。如果消息一进线程池就 ack，进程崩溃时这些任务全部丢失，重投递也不会再来。
2. **槽位队列必须有界**。无界队列在消费变慢时会把堆撑爆，有界队列至少能把压力反压到 broker（`prefetch` 打满后不再投递）。
3. **槽位数不要超过处理链路的真实并发能力**。槽位只是排队，真正的瓶颈可能是数据库连接池，槽位开 64 而连接池只有 8，最后只是把等待从队列搬到连接池。

还有一个更硬的场景：**失败消息必须阻塞同一个键、但不能阻塞其他键**。做法是把该键的后续消息暂存到一个按 key 索引的等待队列，等失败消息重试成功或进入死信后再放行；超时则整组进死信交人工处理。这比“全局停止消费”精细，也比“跳过继续”安全。

## 七、兜底：顺序保证不了的部分，用版本号收口

即使前面全部做对，仍然有两种情况会乱序：消费者崩溃后的重投递、以及死信消息的人工重放。**任何补偿动作都会让旧消息在新消息之后到达**，这是无法消除的，只能让“旧消息后到”变成无害操作。

最经济的手段是给业务状态加单调版本号（或事件序号），更新时做比较：

```sql
-- 只有新版本大于当前版本才更新，旧消息后到时影响 0 行
UPDATE order_state
   SET status      = #{status},
       version     = #{version},
       updated_at  = NOW(3)
 WHERE order_id    = #{orderId}
   AND version     < #{version};
```

配合三个工程习惯：

- **版本号来源唯一**：来自订单聚合根的自增版本，不能是消息发送时间戳（时钟不可靠）或数据库自增 ID（跨库不单调）。
- **影响行数为 0 要区分原因**：是幂等重复（版本相等）还是乱序（版本更小），前者静默跳过，后者必须打点。
- **状态机不允许回退**：`PAID → CREATED` 这类转移在代码层直接拒绝，比依赖顺序更可靠。

对应的可观测指标至少有四个：

| 指标 | 含义 | 异常含义 |
|---|---|---|
| `stale_update_total` | 因版本落后被丢弃的更新数 | 持续增长说明通道在乱序 |
| `seq_gap_total` | 同一业务键序号跳号次数 | 说明消息丢失或跨分片错投 |
| `key_pending_max` | 单键等待队列的最大长度 | 说明某个键被阻塞堆积 |
| `redelivered_total` | 重投递消息数 | 说明消费端在失败或频繁重连 |

有这四个指标，顺序问题就不再靠“猜”，而是能在监控上直接看到是哪一层坏了。

## 八、方案对照：不同顺序级别该选什么

| 顺序级别 | RabbitMQ 实现 | Kafka 实现 | 吞吐代价 | 适用 |
|---|---|---|---|---|
| 业务键有序（推荐） | `x-modulus-hash` + 多队列 SAC | 业务键做 key + 多分区 | 低 | 订单、账户、库存 |
| 队列/分区有序 | 单队列 + SAC + `prefetch=1` | 单分区 + 单消费者 | 中 | 单实体流水、审计 |
| 全局有序 | 单队列单消费者（或 Stream） | 单分区主题 | 极高 | 序列号、配置变更 |
| 只需因果不倒退 | 多消费者 + 幂等表 | 多消费者 + 版本号 | 很低 | 通知、报表、搜索同步 |

注意最后一行的价值：**如果业务能接受“不倒退”，就不需要做顺序消费**。加个版本号、让旧消息更新 0 行，比把消费链路改成单线程便宜得多。很多团队的顺序改造失败，不是技术做不到，而是把一个本来只需要“最终不倒退”的需求，按“严格串行”去实现了。

## 九、常见追问

### 9.1 加机器能不能解决顺序问题

不能，方向反了。加消费者只提升并发，而并发正是乱序的来源。正确顺序是：**先用业务键分片把顺序作用域缩小，再加机器**；分片数没涨，加机器只会让同一队列的竞争者变多。

### 9.2 Kafka 一个分区能被多个消费者消费吗

普通消费者组不行，官方 Design 文档写明“每个分区在组内同一时刻只被一个消费者消费”。Kafka 4.x 引入的 share group（共享组）允许分区被组内多个消费者共同消费，官方同时说明这种模式下记录是按条获取、按条确认的——**分区内顺序不再由单一消费者串行保证**。需要严格顺序时不要用共享组。

### 9.3 RabbitMQ 单消费者吞吐不够怎么办

三条路，按代价从低到高：一是按业务键分片成 N 个队列、每队列一个 SAC（并发 = N）；二是改用 Stream，让多个消费者并发处理同一条流的不同区段；三是把消费逻辑里的同步 RPC 改成批处理或异步，先解决“单条太慢”这个真问题。多数“吞吐不够”其实是消费逻辑里挂了一个 P99 很高的外部接口。

### 9.4 SAC 故障转移会不会乱序

会。active 消费者崩溃时，它手里未确认的消息会被重投递，而重投递消息可能排在新消息之后。所以 SAC 只解决“同一时刻一个消费者”，不解决“重投递插队”。**故障转移 + 重投递 = 必须有幂等与版本号**，这一点和 Kafka 的 rebalance 完全一样。

### 9.5 用数据库唯一键能不能替代顺序

不能。唯一键解决的是“重复”，不是“顺序”。两条不同的消息（`CREATED` 和 `SHIPPED`）插进同一张表不会冲突，唯一键拦不住先处理后到达的旧消息。唯一键 + 版本号才是完整组合：前者防重，后者防倒退。

### 9.6 延迟消息、优先级队列会破坏顺序吗

会，而且这是设计使然。RabbitMQ 官方明确列出：消息优先级会让高优先级消息先投递；延迟消息（TTL + 死信）本身就是“让消息晚点到”。把延迟消息和业务顺序消息放同一个队列，等于主动制造乱序。正确做法是**按用途拆队列**：即时顺序消息一条链路，延迟/补偿消息另一条链路，各自独立。

## 十、踩坑清单

1. **只把 `concurrency` 设成 1，却忘了 `max-concurrency`**：负载上来后容器自动扩容，队列又变成多消费者。
2. **开了 SAC 但用了 `basic.get` 拉取**：官方保序清单明确不建议，推送与拉取交错，顺序无从谈起。
3. **消费者抛异常走默认重投递**：失败消息重回队头，整条队列被一条坏消息堵死。
4. **把 `prefetch` 设成 50 却要求严格顺序**：手上压着 50 条，完成顺序完全由处理耗时决定。
5. **Kafka 生产端只调了 `max.in.flight`，没开幂等**：重试时仍然可能重排，且不报错。
6. **`@KafkaListener` 里再丢线程池**：分区级顺序当场失效，而且从日志完全看不出来。
7. **分片键用商品 ID**：爆款商品把单个分片打爆，其他分片空闲，扩容也不能缓解。
8. **扩缩容时改了分片数**：同一业务键的历史消息和新消息落到不同队列，顺序断裂且难以回滚。
9. **ack 早于业务提交**：进程崩溃后消息已删、业务未做，重投递也没有了。
10. **以为死信队列是“顺序的兜底”**：死信本质是“稍后重放”，重放必然乱序，只能靠版本号收口。

## 十一、选择建议

按需求从强到弱给一张决策表：

| 你的真实需求 | 建议方案 | 不要做 |
|---|---|---|
| 同一订单状态不能倒退 | 订单号做 key 分区 + 版本号 CAS | 为了顺序把消费改成单线程 |
| 同一账户余额流水严格串行 | 账户 ID 分片 + 每片单消费者 | 用全局锁串行所有账户 |
| 全站事件严格按时间处理 | 单分区/单队列，明确接受吞吐上限 | 假装能水平扩展 |
| 只要最终一致、不要求顺序 | 多消费者 + 幂等 + 版本号 | 上 SAC、上单消费者 |

一句话原则：**顺序保证的粒度，应该等于业务不变量（invariant）的粒度**。订单状态机的不变量在“单个订单”内，就保证单订单有序，别去保证全站有序。

## 十二、最佳实践

- **先定义作用域**：写下“哪两个消息换序会出错”，这句话决定了后面所有设计。
- **顺序键 = 业务聚合根 ID**：订单号、账户 ID、用户 ID，而不是消息 ID 或时间戳。
- **分片数设计期定死**：用配置项管理但不要在线调整，调整等于重洗数据。
- **生产端收敛发布通道**：同一业务实体的消息由单线程/单分区键发出，避免多 channel 交错。
- **消费端并发只按 key 放大**：公共线程池是顺序杀手，槽位线程池才是正解。
- **ack 严格晚于业务提交**：宁可重复，不可丢失；重复由幂等兜住。
- **失败按 key 阻塞，不按全局阻塞**：一个键坏了，其他键继续跑。
- **版本号 + 状态机双保险**：版本号防倒退，状态机防非法转移。
- **把乱序做成指标**：`stale_update_total`、`seq_gap_total` 上监控，比事后翻日志有效得多。
- **明确写下不保证的部分**：文档里写清“只保证单订单有序，跨订单不保证”，能省掉后面无数次扯皮。

## 十三、总结

消息顺序消费的难点不在 MQ，而在边界：

- **RabbitMQ** 靠“单队列 + 单活动消费者 + 单次投递”拿到队列级 FIFO，官方也承认优先级、多消费者、重投递都会改变实际顺序；要并发就按业务键分片，每片一个 SAC。
- **Kafka** 靠“分区内全序 + 组内单消费者”拿到分区级 FIFO，业务键做 key 就能落到单分区；真正的乱序风险在生产端的“在途 + 重试”，所以幂等要显式开、`acks=all` 要显式写。
- **两端共同的兜底**是幂等 + 单调版本号。任何重投递、任何死信重放，都只能靠“旧消息后到时不产生效果”来消化。

把作用域缩小到业务键、把并发放在分片上、把安全网留给版本号，才是能上线、能扩容、也能被面试官追问三层的答案。

## 参考资料

- RabbitMQ 官方文档，Queues（Message ordering / Preserving message order / Priorities）：https://www.rabbitmq.com/docs/queues
- RabbitMQ 官方文档，Consumers（Single Active Consumer、Prefetch、Concurrency Considerations）：https://www.rabbitmq.com/docs/consumers
- Spring AMQP 官方文档，Listener Concurrency（默认单消费者、`concurrentConsumers`、`maxConcurrentConsumers`）：https://docs.spring.io/spring-amqp/reference/amqp/listener-concurrency.html
- Spring Boot 官方文档，AMQP（`defaultRequeueRejected` 与重试耗尽后的处理）：https://docs.spring.io/spring-boot/reference/messaging/amqp.html
- Apache Kafka 官方文档，Design（totally ordered partitions、语义分区、share group）：https://kafka.apache.org/documentation/#semantics
- Apache Kafka 官方文档，Producer Configs（`enable.idempotence`、`acks`、`retries`、`max.in.flight.requests.per.connection`、`delivery.timeout.ms`）：https://kafka.apache.org/documentation/#producerconfigs

> 事实基线：以上官方文档核对日期为 **2026-12-03**。RabbitMQ 相关表述适用于 4.x（`x-single-active-consumer`、Stream 与 `x-modulus-hash` 均为当前文档内容）；Kafka 默认值以 4.x 文档为准，2.x 集群的 `acks` 与 `enable.idempotence` 默认值不同，升级或迁移前请重新核对。Spring AMQP 的配置项名称以所用 Spring Boot 版本的 `RabbitProperties` 文档为准。

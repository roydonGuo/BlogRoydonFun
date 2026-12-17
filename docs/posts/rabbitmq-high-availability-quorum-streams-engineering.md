---
title: RabbitMQ 高可用工程实践：集群元数据、Quorum 仲裁队列与 Stream 日志
date: 2026-12-17
category: 后端开发
cover: /covers/backend.svg
tags: [rabbitmq, 高可用, quorum, raft, stream, 消息队列]
excerpt: "RabbitMQ 的高可用不是“多启几个节点”这么简单：集群只复制元数据，经典队列的数据默认只在一个节点上；镜像队列在 4.0 已被移除，Quorum 仲裁队列用 Raft 多数派接管了复制队列，Stream 用追加日志补上大积压与回放场景。"
---

# RabbitMQ 高可用工程实践：集群元数据、Quorum 仲裁队列与 Stream 日志

<img src="/images/posts/rabbitmq-high-availability-quorum-streams-engineering-knowledge-map.png" alt="RabbitMQ 高可用工程实践：集群元数据、Quorum 仲裁队列与 Stream 日志知识串联图" style="border-radius: 10px;" />

RabbitMQ 的高可用不是“多启几个节点”这么简单：集群只复制元数据，经典队列的数据默认只在一个节点上；镜像队列在 4.0 已被移除，Quorum 仲裁队列用 Raft 多数派接管了复制队列，Stream 用追加日志补上大积压与回放场景。

> 本文基线：RabbitMQ **4.4** 官方文档（Clustering、Quorum Queues、Streams、Clustering and Network Partitions）与 Release Information，Spring AMQP **4.2.1** `QueueBuilder` API；**事实核对日期 2026-12-17**。文中会明确区分 3.x 与 4.x 的行为差异，落地前请对照所用版本的官方文档复核配置项。

## 一、先说结论：高可用要同时回答四个问题

很多团队对 RabbitMQ 高可用的第一反应是“搭三节点集群”，但真到故障演练时才发现，集群起来以后仍可能出事。原因在于 RabbitMQ 的高可用由四个互相独立的问题组成：

1. **元数据在不在**：交换机、绑定、队列定义、用户与 vhost 是否在所有节点可见？集群会复制元数据，所以任一节点都能声明、绑定、路由。
2. **队列数据在不在**：消息本身存在哪个节点？**经典队列默认只驻留在一个节点**，该节点磁盘坏了，这个队列的数据就没了；只有 Quorum 队列和 Stream 是可复制数据结构。
3. **多数派在不在**：复制型队列依赖共识（Raft）。3 个副本容忍 1 个节点故障，5 个容忍 2 个；失去多数派后，副本仍然存在的节点也**不能继续读写**，这是拿可用性换数据一致性。
4. **客户端配合了没有**：Broker 高可用不等于消息不丢。生产端要开 publisher confirms，消费端要手动 ack 加幂等，客户端要配置多节点地址以便自动重连。

**一句话结论：RabbitMQ 4.x 的高可用路线是“奇数节点集群 + Quorum 队列承载关键业务 + Stream 承载大积压/回放 + 客户端确认与幂等”，而不是继续堆镜像队列。**

## 二、完整分类：RabbitMQ 高可用的六个层面

理解各项机制之前，先建立一张完整地图，避免把某一个特性当成全部。

### 1. 按部署形态分类

| 形态 | 说明 | 适用场景 | 主要风险 |
| --- | --- | --- | --- |
| 单机 | 单节点，无集群 | 开发、测试、可丢消息的离线任务 | 节点或磁盘故障直接不可用 |
| 普通集群 | 多节点共享元数据，经典队列数据单点驻留 | 提升吞吐、统一管理、非关键消息 | 队列所在节点故障即不可用 |
| 奇数节点集群（3/5/7） | 配合 Quorum/Stream 形成多数派 | 生产标配 | 偶数节点不增加容错；2 节点无法形成多数派 |
| 多数据中心集群 | 节点跨机房部署 | 机房级容错 | 需要至少 3 个数据中心；RTT 高会放大确认延迟 |
| 独立集群 + Shovel/Federation | 多个集群间做消息转发或联邦 | 跨地域、跨团队隔离 | 配置与运维复杂，不是强一致复制 |

官方集群文档给出结论：**强烈推荐奇数个节点（1、3、5、7）**；4 节点与 3 节点、6 节点与 5 节点在共识可用性上相同；**强烈不推荐两节点集群**，两个节点断连后无法形成多数派。跨数据中心时，至少需要 3 个数据中心（例如 3 节点各放 1 个，或 5 节点按 2/2/1 分布），两个数据中心无法容忍站点级故障。

节点间延迟的经验口径（官方集群指南给出的 p99 RTT）：低于 1 ms 为局域网理想部署；1–10 ms 同区域可用区可正常工作；10–100 ms 跨区域可部署但需承担共识延迟；超过 100 ms 或明显丢包不建议直接组集群，应改用 Shovel 或 Federation。

### 2. 按队列与数据的复制模型分类

这是最容易混淆的一层。RabbitMQ 4.x 中真正存在的队列类型与数据形态如下：

| 类型 | 数据是否复制 | 核心机制 | 现状 |
| --- | --- | --- | --- |
| 经典队列（Classic） | 否 | 数据驻留在单个节点，队列对所有节点可见 | 仍受支持，适合非关键、临时、低延迟场景 |
| 镜像经典队列（Mirrored Classic Queue） | 曾是主从同步复制 | 主副本 + 镜像副本 | **3.9 起弃用，4.0 已移除** |
| Quorum 仲裁队列 | 是 | Raft 多数派、leader/follower、持久化日志 | 复制型队列的默认推荐 |
| Stream 流 | 是 | 追加式日志、按 offset 读取、非破坏性消费 | 大积压、回放、大扇出 |
| Super Stream 分区流 | 是（多分区） | 把逻辑流拆成多个分区流 | 单个 Stream 成为吞吐瓶颈时使用 |

官方明确：自 RabbitMQ 4.0 起经典镜像队列被移除；复制型数据结构只剩 **Quorum Queues 与 Streams**。Quorum 队列适合长生命周期、关键业务、需要 AMQP 队列语义的场景；Stream 适合大扇出、时间回放、高吞吐和大积压。

### 3. 按元数据存储分类

- **Mnesia（旧）**：早期 RabbitMQ 的元数据存储，依赖集群成员间的 Mnesia 表复制，也是旧版分区处理策略存在的历史原因。
- **Khepri（新）**：基于 Raft 的元数据存储。**RabbitMQ 4.3 起只支持 Khepri，Mnesia 已被移除**；元数据复制也走共识，节点启动/重启需要多数派在线（`force_boot` 不再受支持）。

这意味着在 4.3+ 集群里，元数据层、Quorum 队列、Stream 协调器**全部是 Raft / 多数派机制**，运维心智可以统一成一句话：**任何时候都要保证多数派在线**。

### 4. 按网络分区处理方式分类

这是版本差异最大的一块：

- **3.x / 4.2 及更早（Mnesia 时代）**：有 `cluster_partition_handling` 等分区处理策略，常见取值包括 `ignore`、`pause_minority`、`autoheal` 等，用来处理脑裂后各分区的行为。
- **4.3 起**：Mnesia 与分区处理策略一并移除。配置文件里残留的 `cluster_partition_handling` 等键**仍会被接受但不再生效**。分区期间各 Raft 组件按自身规则处理：
  - 多数派一侧继续工作，leader 失联时在多数派一侧重新选主；
  - 少数派一侧无法完成共识，Quorum 队列暂停投递，写操作被拒绝或等待；
  - 分区恢复后，少数派节点作为 follower 从 leader 补齐日志；
  - 如果 Khepri 本身失去多数派，节点重启也无法完成启动。

### 5. 按客户端可靠性配套分类

Broker 高可用只是一半，另一半在客户端：

- **多端点连接**：客户端配置全部节点地址（Spring Boot 的 `spring.rabbitmq.addresses` 支持逗号分隔），节点故障时自动重连到其他节点。
- **发布端确认**：普通 `basicPublish` 是异步的，Broker 收到并不代表落盘或复制。开启 **publisher confirms** 后，Quorum 队列只有在消息复制到多数派成员后才返回确认；生产端必须处理 nack、超时与重发，并保证消费端幂等。
- **消费端手动 ack**：自动 ack 在消息投递后立即删除消息，消费者崩溃会丢消息；手动 ack + 幂等消费才是可靠组合。
- **毒消息与重试上限**：Quorum 队列从 4.0 起默认 `delivery-limit = 20`，超过上限的消息会被丢弃或转入死信交换机，避免一条坏消息无限重投拖垮队列。
- **Single Active Consumer**：需要顺序消费或消费连续性时使用，多个消费者订阅同一队列但同一时刻只有一个活跃实例，实例故障后由组内其他实例接管。

### 6. 按跨集群复制方式分类

- **Shovel**：把源集群的队列消息搬运到目标集群（拉模式插件），适合跨地域单向搬运、灾备接管、清洗转发。
- **Federation**：交换机或队列级别的联邦，按需转发，适合同一逻辑交换机的跨集群互联。
- **两者都不是强一致复制**，不提供 RPO=0 保证，不能替代 Quorum 队列在集群内的多数派复制。

## 三、为什么镜像队列退场

镜像队列曾是 3.x 时代的高可用答案：一个队列有一个主副本和若干镜像副本，主节点故障时提升某个镜像。它能解决一部分节点故障，但工程代价很高：

1. **同步复制与阻塞**：镜像队列依赖主从同步，队列镜像数量越多，发布延迟与确认开销越大。
2. **脑裂与数据丢失**：网络分区时，旧主与镜像可能各自认为自己是主，恢复后需要丢弃一侧数据；在高负载下出问题的概率反而上升。
3. **运维与升级复杂**：镜像同步状态、重新同步、队列迁移都容易踩坑，最终很多团队既不敢扩镜像数量，也不敢缩。
4. **设计上限**：镜像队列在主从架构下仍以单主写入为主，无法像 Raft 一样用清晰的多数派规则解决选主与数据安全。

因此 RabbitMQ 官方在 3.9 弃用经典镜像队列，在 **4.0 正式移除**，把复制队列的统一答案交给 Quorum 队列，把回放与大积压交给 Stream。**新项目不应再设计“镜像集群”方案**；存量的 3.13 集群应规划升级到 4.x + Quorum 队列。

## 四、Quorum 队列：Raft 多数派怎么工作

### 1. 结构与写入路径

每个 Quorum 队列是一个 Raft 复制组，有一个 **leader（primary）** 和若干 **follower（secondary）**，成员数默认由 `rabbit.quorum_cluster_size` 控制（默认 3），也可以用队列参数 `x-quorum-initial-group-size` 指定。官方建议成员数使用奇数，且不超过集群实际节点数；成员不会共享同一个节点。

- 所有状态变更先发往 leader，leader 复制给 follower；
- **发布确认只在消息复制到多数派成员后发出**，并且 Quorum 队列在确认前会落盘；
- 消费者投递也经由 leader，leader 故障时由某个 follower 被选举为新 leader，客户端在选主完成后继续操作；
- 已确认的消息只要承载队列的多数节点没有永久丢失，就不会因少数节点故障而丢失；
- **未确认的消息没有任何安全保证**：没有开 publisher confirms 的发布，不在上述承诺范围内。

官方给出的节点数容错表（集群节点数 / 可容忍故障数）：3→1、5→2、7→3、9→4；2 节点为 0 且不能容忍网络分区。官方同时提示：节点数超过 5 后性能明显下降，**不建议在超过 7 个 RabbitMQ 节点上运行 Quorum 队列**。

```mermaid
sequenceDiagram
    participant P as 生产者
    participant L as Quorum Leader
    participant F1 as Follower 1
    participant F2 as Follower 2
    P->>L: publish（开启 publisher confirms）
    L->>F1: 复制日志并落盘
    L->>F2: 复制日志并落盘
    F1-->>L: 确认（多数派达成）
    L-->>P: basic.ack 发布确认
    Note over L,F2: Leader 故障后，F1/F2 中选出一个新 Leader
```

### 2. 声明与关键参数（4.x）

| 参数/策略 | 作用 | 关键约束 |
| --- | --- | --- |
| `x-queue-type: quorum` | 声明 Quorum 队列 | 必须在声明时指定，**不能用 policy 设置或修改**，队列类型不可动态变更 |
| `x-quorum-initial-group-size` | 初始副本成员数 | 大于 0 且不超过集群节点数，建议奇数；默认 3 |
| `x-delivery-limit` / `delivery-limit` | 毒消息投递上限 | **4.0 起默认 20**；设为 `-1` 可禁用，但官方明确不推荐 |
| `x-dead-letter-exchange` 等 | 超限或拒绝后的死信路由 | 与经典队列一致，需目标队列/交换机存在 |
| `dead-letter-strategy: at-least-once` | 死信投递至少一次 | 默认 `at-most-once`；必须配合 `overflow: reject-publish` 且启用 `stream_queue` feature flag，否则回退到 `at-most-once` |
| `x-queue-leader-locator` | leader 放置策略 | `client-local`（默认）或 `balanced` |

### 3. 毒消息与投递计数

4.x 的 Quorum 队列自带毒消息保护，但 4.3 做了重要语义调整：

- **4.0–4.2**：投递限制基于 `acquired-count`，`basic.nack` 且 `requeue=true` 也会增加计数。
- **4.3 起**：投递限制改为基于 `delivery-count`（真正失败的投递次数）。`basic.nack`（requeue=true）**不再**增加 `delivery-count`；`basic.reject`、消费者崩溃、连接断开、消费者超时等才会增加。官方提醒：如果应用依赖投递限制来死信化毒消息，且使用 `basic.nack` 且 `requeue=true`，应改用 `basic.reject`，否则消息可能无限重投。

### 4. Quorum 队列的限制清单

声明前必须知道这些“不支持”，否则会在线上以 channel error 或声明失败的形式出现：

- 不支持非持久化队列、不支持排他（exclusive）队列、不支持服务端命名队列；
- 消息**始终持久化到磁盘**，与消息的 delivery mode 无关；
- 不支持 channel 级全局 QoS（global prefetch），会返回 channel error，必须用 per-consumer 预取；
- 不支持消费者排他（consumer exclusivity），需要独占语义请改用 Single Active Consumer；
- 不支持 `x-overflow: reject-publish-dlx`，仅支持 `drop-head` 与 `reject-publish`；
- 不支持服务端命名队列与临时队列场景；队列数量超过约 5000 时官方建议重新评估拓扑；
- 不适合超长积压（官方口径 5M+ 消息）和大扇出，应改用 Stream；
- 队列 `TTL` 仅部分支持（重新声明队列时不续租）。

## 五、Stream：追加日志补上积压与回放

Stream 不是“更快的队列”，而是另一种消费模型：

- **追加式日志**：消息顺序写入不可变日志，以 segment（段）存储；支持按 offset、时间戳、`first`/`last`/`next` 指定消费起点；
- **非破坏性消费**：多个消费者可以各自从不同位置读取同一批消息，不互相消费掉，天然适合大扇出与回放；
- **复制**：基于 Raft 的 leader + replicas，同样要求多数派在线；默认副本放置由 `x-initial-cluster-size` 控制；
- **必须显式配置保留策略**：`x-max-age`（如 `7D`）与/或 `x-max-length-bytes`，否则日志会持续增长直到磁盘耗尽；保留按 segment 粒度评估，至少保留一个 segment；
- **声明参数**：`x-queue-type=stream`，同样必须在声明时指定，不能用 policy 设置；
- **限制**：不支持非持久化、exclusive、TTL、消息优先级、消费者优先级、死信交换机、队列长度上限（用 retention 替代）；不支持全局 QoS；AMQP 0.9.1 客户端读取时必须设置 per-consumer prefetch 并使用 ack；
- **Super Stream**：把逻辑流拆成多分区，分摊存储与流量，配合 SAC 只保证分区内有序；官方建议除非单 Stream 确实到瓶颈，否则不要默认使用；
- **数据安全细节**：Stream 的 publisher confirm 也在复制到多数派后返回，但 Stream **不显式 fsync**，节点非受控关机可能丢失该节点上的数据（通常可从其他副本恢复）；需要更强落盘保证时选 Quorum 队列。

官方建议的选型分界很清晰：需要**强数据安全 + 完整 AMQP 队列特性**选 Quorum；需要**大扇出、回放、海量积压、高吞吐**选 Stream。

## 六、Java 落地：Spring AMQP 配置与可靠收发

以下示例基于 Spring Boot 3.x + Spring AMQP 4.x（`QueueBuilder` 的 `quorum()`、`deliveryLimit()`、`singleActiveConsumer()`、`overflow()` 方法在 4.2.1 Javadoc 中均有定义）。示例只做演示，参数需按业务调整。

### 1. 依赖与连接配置

```xml
<!-- pom.xml：Spring AMQP 官方 starter，版本由 Spring Boot 父 POM 管理 -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-amqp</artifactId>
</dependency>
```

```yaml
# application.yml：多节点地址 + 发布确认 + 手动 ack
spring:
  rabbitmq:
    # 配置全部集群节点，单节点故障时客户端自动重连其他节点
    addresses: amqp://mq1.example.internal:5672,amqp://mq2.example.internal:5672,amqp://mq3.example.internal:5672
    username: ${MQ_USER}
    password: ${MQ_PASSWORD}
    virtual-host: /order
    publisher-confirm-type: correlated   # 开启发布确认回调
    publisher-returns: true              # 开启 mandatory 退回回调
    template:
      mandatory: true
    listener:
      simple:
        acknowledge-mode: manual         # 手动 ack，业务处理成功后再确认
        prefetch: 30                     # 每消费者预取上限
```

### 2. 声明 Quorum 队列、交换机与死信

```java
package com.example.order.mq;

import org.springframework.amqp.core.Binding;
import org.springframework.amqp.core.BindingBuilder;
import org.springframework.amqp.core.DirectExchange;
import org.springframework.amqp.core.Queue;
import org.springframework.amqp.core.QueueBuilder;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

/**
 * 订单消息拓扑配置：关键队列使用 Quorum 队列承载高可用语义。
 */
@Configuration
public class OrderMqConfig {

    /** 订单业务交换机 */
    public static final String ORDER_EXCHANGE = "order.exchange";
    /** 订单主队列（Quorum 类型） */
    public static final String ORDER_QUEUE = "order.created.q";
    /** 订单死信交换机 */
    public static final String ORDER_DLX = "order.dlx";
    /** 订单死信队列 */
    public static final String ORDER_DLQ = "order.created.dlq";

    /** 声明业务交换机（持久化、非自动删除） */
    @Bean
    public DirectExchange orderExchange() {
        return new DirectExchange(ORDER_EXCHANGE, true, false);
    }

    /**
     * 声明 Quorum 队列。
     * quorum() 写入 x-queue-type=quorum，必须在队列首次声明时生效，不能靠 policy 修改。
     * deliveryLimit 控制毒消息最多被重新投递的次数，超过后按 dead-letter-exchange 转发。
     */
    @Bean
    public Queue orderQueue() {
        return QueueBuilder.durable(ORDER_QUEUE)
                .quorum()
                .deliveryLimit(5)
                .deadLetterExchange(ORDER_DLX)
                .deadLetterRoutingKey("order.created.dlq")
                .build();
    }

    /** 声明死信交换机与死信队列（普通耐久队列即可） */
    @Bean
    public DirectExchange orderDlx() {
        return new DirectExchange(ORDER_DLX, true, false);
    }

    @Bean
    public Queue orderDlq() {
        return QueueBuilder.durable(ORDER_DLQ).build();
    }

    /** 主队列绑定业务交换机 */
    @Bean
    public Binding orderBinding() {
        return BindingBuilder.bind(orderQueue()).to(orderExchange()).with("order.created");
    }

    /** 死信队列绑定死信交换机 */
    @Bean
    public Binding orderDlqBinding() {
        return BindingBuilder.bind(orderDlq()).to(orderDlx()).with("order.created.dlq");
    }
}
```

### 3. 发布端：确认回调与退回处理

```java
package com.example.order.mq;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.amqp.core.Message;
import org.springframework.amqp.core.ReturnedMessage;
import org.springframework.amqp.rabbit.connection.CorrelationData;
import org.springframework.amqp.rabbit.core.RabbitTemplate;
import org.springframework.stereotype.Component;

/**
 * 订单消息生产者：发送后通过确认回调判断消息是否被 Broker 接管。
 */
@Component
public class OrderMessageProducer {

    private static final Logger log = LoggerFactory.getLogger(OrderMessageProducer.class);

    private final RabbitTemplate rabbitTemplate;

    public OrderMessageProducer(RabbitTemplate rabbitTemplate) {
        this.rabbitTemplate = rabbitTemplate;
        // 发布确认：Broker 对 Quorum 队列的 ack 代表已复制到多数派
        rabbitTemplate.setConfirmCallback((correlationData, ack, cause) -> {
            if (!ack) {
                // 生产环境应在这里落库补偿或进入重试表，而不是只打日志
                log.warn("消息未被 Broker 确认，id={}，原因={}",
                        correlationData == null ? "unknown" : correlationData.getId(), cause);
            }
        });
        // 路由失败退回：交换机存在但没有队列匹配 routingKey
        rabbitTemplate.setReturnsCallback((ReturnedMessage returned) -> {
            Message message = returned.getMessage();
            log.error("消息无法路由，replyCode={}，replyText={}，exchange={}，routingKey={}",
                    returned.getReplyCode(), returned.getReplyText(),
                    returned.getExchange(), returned.getRoutingKey());
        });
    }

    /**
     * 发送订单创建事件。
     *
     * @param orderId 订单号，同时作为消息业务幂等键
     * @param payload 消息体
     */
    public void sendOrderCreated(String orderId, String payload) {
        // CorrelationData 携带业务唯一 ID，便于确认失败后定位与补偿
        CorrelationData correlationData = new CorrelationData(orderId);
        rabbitTemplate.convertAndSend(
                OrderMqConfig.ORDER_EXCHANGE,
                "order.created",
                payload,
                correlationData);
    }
}
```

### 4. 消费端：手动 ack + 幂等 + 拒绝策略

```java
package com.example.order.mq;

import com.rabbitmq.client.Channel;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.amqp.rabbit.annotation.RabbitListener;
import org.springframework.amqp.support.AmqpHeaders;
import org.springframework.messaging.handler.annotation.Header;
import org.springframework.stereotype.Component;

import java.io.IOException;
import java.nio.charset.StandardCharsets;

/**
 * 订单消息消费者：手动 ack，业务失败时 reject 进入重试/死信链路。
 */
@Component
public class OrderMessageConsumer {

    private static final Logger log = LoggerFactory.getLogger(OrderMessageConsumer.class);

    private final OrderIdempotencyService idempotencyService;
    private final OrderService orderService;

    public OrderMessageConsumer(OrderIdempotencyService idempotencyService, OrderService orderService) {
        this.idempotencyService = idempotencyService;
        this.orderService = orderService;
    }

    /**
     * 监听订单创建事件。
     *
     * @param payload       消息体
     * @param deliveryTag   RabbitMQ 投递标签，用于 ack/reject
     * @param channel       当前消费者 channel
     */
    @RabbitListener(queues = OrderMqConfig.ORDER_QUEUE)
    public void onMessage(byte[] payload,
                          @Header(AmqpHeaders.DELIVERY_TAG) long deliveryTag,
                          Channel channel) throws IOException {
        String body = new String(payload, StandardCharsets.UTF_8);
        try {
            // 幂等：重复投递时直接返回，不在业务层重复扣减或重复建单
            if (!idempotencyService.tryMarkProcessed(body)) {
                channel.basicAck(deliveryTag, false);
                return;
            }
            orderService.handleOrderCreated(body);
            // 业务成功后再确认；此时 Broker 才会删除该条未确认消息
            channel.basicAck(deliveryTag, false);
        } catch (BusinessRetryableException e) {
            // 可重试失败：reject 且 requeue=true，由 4.3+ 的 delivery-count 逻辑限制总重投次数
            log.warn("订单消息处理失败，稍后重试，deliveryTag={}", deliveryTag, e);
            channel.basicReject(deliveryTag, true);
        } catch (Exception e) {
            // 不可重试异常：拒绝且不重新入队，命中 Quorum 队列的 delivery-limit 后进入死信
            log.error("订单消息处理异常，转入死信，deliveryTag={}", deliveryTag, e);
            channel.basicReject(deliveryTag, false);
        }
    }
}
```

配套的幂等与业务服务接口如下（省略内部实现，重点是职责划分）：

```java
/** 幂等记录服务：以消息业务键做去重，通常落库唯一约束或 Redis SETNX + 过期 */
public interface OrderIdempotencyService {
    /** 首次处理返回 true；已处理过返回 false */
    boolean tryMarkProcessed(String messageKey);
}

/** 订单业务处理服务 */
public interface OrderService {
    /** 处理订单创建事件，内部应保证自身业务幂等 */
    void handleOrderCreated(String payload);
}

/** 可重试的业务异常标记，用于区分偶发依赖抖动与不可恢复错误 */
public class BusinessRetryableException extends RuntimeException {
    public BusinessRetryableException(String message, Throwable cause) {
        super(message, cause);
    }
}
```

> 注意：上面的 `tryMarkProcessed` 与业务处理要在同一个事务边界内，或采用“业务处理成功后再写幂等成功标记”的顺序；如果先标记成功再执行业务，业务失败重试会被误判为已处理。生产实现建议用业务唯一键做数据库唯一索引兜底。

### 5. 顺序消费场景：Single Active Consumer

```java
/**
 * 顺序消费队列：同一队列多个消费者实例时，同一时刻只有一个活跃消费者。
 * 活跃实例故障后，组内其他实例自动接管并从队列继续消费。
 */
@Bean
public Queue orderSequentialQueue() {
    return QueueBuilder.durable("order.sequential.q")
            .quorum()
            .singleActiveConsumer()
            .build();
}
```

## 七、常见追问

### Q1：三节点集群够不够？能不能只上两个节点？

三节点是配合 Raft 特征的**实际最小可用规模**，可容忍 1 个节点故障；5 节点容忍 2 个。两节点集群官方明确不推荐：两个节点失去连接后无法识别多数派，Quorum 队列、Stream 协调器与 Khepri 元数据都会失去可用性。节点数超过 5 后性能明显下降，官方不建议超过 7 个节点。

### Q2：用了 Quorum 队列，消息就一定不丢吗？

不是。Quorum 队列保证的是**已经被 publisher confirm 确认的消息**在多数派未永久丢失的前提下不丢。没开 confirms 的发布、发布后还没复制到多数派就宕机的消息、消费端自动 ack 后处理失败的消息，都不在这个保证内。数据安全是“Quorum 队列 + publisher confirms + 手动 ack + 幂等消费”共同组成的链路。

### Q3：节点挂了，为什么客户端不立刻恢复？

Quorum 队列在 leader 失联后需要重新选主，期间写操作可能被拒绝或等待，已投递未确认的消息会被重新投递（可能重复）。官方描述这个选主窗口通常是数秒级，具体取决于节点与网络负载。客户端应配置多节点地址、短连接超时、重试与幂等。

### Q4：4.3 之后 `cluster_partition_handling` 配置还有用吗？

没有。4.3 起 Mnesia 与分区处理策略被一并移除，旧配置键仍被接受但**不生效**，应尽早从配置文件中清理。分区恢复依靠 Raft 日志补齐与重新选主。

### Q5：什么时候用 Quorum，什么时候用 Stream？

需要完整 AMQP 队列语义、较强落盘与数据安全、单条消息确认与死信：Quorum。需要多消费者各自读取、历史回放、百万级积压、大扇出、高吞吐：Stream。官方还建议：需要超过约 5000 个 Quorum 队列时重新评估拓扑；5M+ 消息积压和大扇出不要用 Quorum。

### Q6：为什么 Quorum 队列不能用全局 QoS prefetch？

Quorum 队列不支持 channel 级全局 QoS，使用 global QoS 消费会返回 channel error，必须为每个消费者单独设置 prefetch。Spring AMQP 默认就是 per-consumer prefetch，所以通常不需要额外改动；如果手动在 channel 上调用 `basicQos(0, 10, true)`（global=true），就会踩坑。

### Q7：Quorum 队列能做延迟队列吗？

需要区分：消息 TTL 与死信交换机组合在 Quorum 队列上可用，但队列 TTL 只部分支持；如果使用的是死信 + TTL 的延迟方案，要注意 Quorum 队列的语义差异与消息确认边界。4.3+ 官方还为 Quorum 队列提供了基于 `delivery-count` 的延迟重试策略（`x-delayed-retry-type` 等，默认 disabled），延迟消息能力在演进，落地前务必按所用版本文档验证。

## 八、踩坑清单

1. **用 policy 设置 `x-queue-type`**：无效。队列类型只能在声明时由客户端提供，不能通过 policy 设置或修改；已存在的队列也无法改名/改类型，只能重建。
2. **副本成员数大于集群节点数**：`x-quorum-initial-group-size` 必须是不超过集群节点数的正整数；成员不会共享同一节点。
3. **把 Quorum 队列当临时队列用**：不支持非持久化、exclusive、服务端命名队列，高频声明删除还会带来额外开销（队列名会转为 Erlang atom）。
4. **沿用 3.13 的 `x-delivery-limit=-1` 或 `basic.nack` 重试**：4.0 起默认限制 20；4.3 起 `basic.nack` requeue 不增加 `delivery-count`，依赖投递限制死信化毒消息时应改用 `basic.reject`。
5. **在 Quorum 队列上配置 `reject-publish-dlx`**：不支持，只有 `drop-head` 与 `reject-publish`；开启 `at-least-once` 死信还要求 `overflow: reject-publish` 与 `stream_queue` feature flag。
6. **Stream 不配保留策略**：默认会一直追加直到磁盘耗尽；必须配 `x-max-age` 或 `x-max-length-bytes`，并注意保留按 segment 粒度评估。
7. **客户端只配了一个节点地址**：集群高可用但客户端第一次连接就失败，应配置完整节点地址列表并启用自动恢复。
8. **只开了 confirms 但不处理 nack**：确认回调里只打日志等于没做补偿；需要落库重试表、死信或人工介入。
9. **消费者侧没有幂等**：leader 切换、网络抖动、requeue 都会造成重复投递，消费端必须以业务唯一键幂等。
10. **双节点集群或多机房随意组集群**：2 节点无法形成多数派；超过 100 ms RTT 的跨地域部署应改用 Shovel/Federation。
11. **升级时跳版本、混用旧配置**：4.0 移除镜像队列，4.3 移除 Mnesia 与分区策略；升级前对照官方升级路径清理旧配置与旧队列类型。

## 九、选型建议：一张表做决定

| 场景 | 推荐形态 | 理由 |
| --- | --- | --- |
| 订单、支付、库存等关键业务消息 | 3 或 5 节点集群 + Quorum 队列 | Raft 多数派复制、发布确认、死信与毒消息保护 |
| 临时队列、RPC 回复队列、低延迟非关键任务 | 经典队列 | Quorum 的共识开销更高，临时队列也不需要复制 |
| 日志分发、事件回放、多消费组各自读取 | Stream（必要时 Super Stream） | 非破坏性消费、按 offset 重读、大扇出 |
| 百万级积压、削峰填谷 | Stream | 追加日志落盘，内存占用低 |
| 跨地域灾备 | 多集群 + Shovel/Federation | 避免跨地域 Raft 延迟；不追求强一致复制 |
| 旧版镜像集群存量系统 | 升级到 4.x 并迁移到 Quorum 队列 | 镜像队列 4.0 已移除，无后续支持路径 |

## 十、最佳实践

- **集群规模用奇数**：生产 3 节点起步，重要业务考虑 5 节点；避免 2 节点。
- **关键队列统一 Quorum**：客户端声明时显式指定 `x-queue-type=quorum`，并设置合理的 `delivery-limit` 与死信链路。
- **生产端开 confirms + returns + mandatory**：确认失败要有可观测的补偿路径，不能只打日志。
- **消费端手动 ack + 幂等 + 预取上限**：prefetch 不宜过大，避免单实例堆积未确认消息拖慢切换。
- **顺序场景用 Single Active Consumer**：不要在 Quorum 队列上依赖 consumer exclusivity。
- **用 Stream 处理大积压与回放**：显式配置 retention，并监控磁盘与 segment 数量。
- **监控与演练**：关注 `rabbitmq-queues quorum_status`、`rabbitmq-diagnostics check_if_node_is_quorum_critical`、`rabbitmq-diagnostics cluster_status`；定期做 leader 节点重启、少数节点离线、客户端重连演练。
- **升级前先清理旧配置**：删除 `cluster_partition_handling` 等失效配置，确认没有队列仍依赖镜像策略。

## 十一、总结

RabbitMQ 4.x 的高可用可以用三句话收束：

1. **集群复制元数据，不复制经典队列数据**；经典队列仍适合临时与非关键场景，但不要指望它在节点故障时保数据。
2. **复制队列的统一答案是 Quorum 队列**：Raft 多数派、leader 自动切换、确认后落盘、毒消息投递上限；代价是共识开销与若干 AMQP 特性限制。
3. **大积压、回放、大扇出交给 Stream**：追加日志、非破坏性消费、显式 retention；它不显式 fsync，强落盘保证仍选 Quorum。

架构上再把客户端侧补齐——多节点地址、publisher confirms、手动 ack、幂等消费、死信与重试表——才构成完整的“消息不丢、故障能切、重复能扛”的高可用链路。

## 参考

- RabbitMQ 官方文档：Clustering（4.4）
- RabbitMQ 官方文档：Quorum Queues（4.4）
- RabbitMQ 官方文档：Streams（4.4）
- RabbitMQ 官方文档：Clustering and Network Partitions（4.4）
- RabbitMQ Release Information（4.4 / 4.3 / 4.0 支持与版本说明）
- Spring AMQP 4.2.1 API：`org.springframework.amqp.core.QueueBuilder`

> 核对日期：2026-12-17。以上结论以官方文档为准，版本升级或参数变更请以实际部署版本复核。

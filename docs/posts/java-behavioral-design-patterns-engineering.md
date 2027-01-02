---
title: Java 行为型设计模式工程实践：11 种模式的职责边界、协作链与选型
date: 2027-01-02
category: 后端开发
cover: /covers/backend.svg
tags: [Java, 设计模式, 行为型模式, Spring, 架构]
excerpt: "创建型解决对象怎么来，结构型解决对象怎么拼，行为型解决对象之间怎么协作、职责怎么分。GoF 的 11 种行为型模式常被写成同一套类图，却在真实项目里反复被用错：策略写成 if-else 注册表、状态写成字段开关、责任链写成通知列表、观察者拖垮事务。本文从 Java 后端视角逐个拆解 11 种模式的意图、结构、JDK/Spring 落点、代码示例与误用边界，并给出选型表与组合实践。"
---

# Java 行为型设计模式工程实践：11 种模式的职责边界、协作链与选型

<img src="/images/posts/java-behavioral-design-patterns-engineering-knowledge-map.png" alt="Java 行为型设计模式工程实践：11 种模式的职责边界、协作链与选型知识串联图" style="border-radius: 10px;" />

创建型解决对象怎么来，结构型解决对象怎么拼，行为型解决对象之间怎么协作、职责怎么分。GoF 的 11 种行为型模式常被写成同一套类图，却在真实项目里反复被用错：策略写成 if-else 注册表、状态写成字段开关、责任链写成通知列表、观察者拖垮事务。本文从 Java 后端视角逐个拆解 11 种模式的意图、结构、JDK/Spring 落点、代码示例与误用边界，并给出选型表与组合实践。

> 基线说明：选题来自 `框架.md` 的「设计模式 → 行为型模式」条目（原文只列了标题，未展开子项），本文按 GoF 原始分类补齐 11 种行为型模式。模式定义以《Design Patterns: Elements of Reusable Object-Oriented Software》（1994）为准；JDK 行为以 Java 17 为基线，涉及 Java 21 特性时单独标注（JEP 440 Record Patterns、JEP 441 Pattern Matching for switch 均于 JDK 21 定稿）；Spring 行为以 Spring Framework 7.0（2025-11-13 GA，JDK 17 基线，最新维护版 7.0.10 / 2026-10-22）为准。**事实核对日期 2027-01-02**。

## 一、先说结论

1. **行为型模式的主语是"职责"不是"类"**：它回答四个问题——请求交给谁、算法怎么换、状态怎么变、变化怎么通知。
2. **GoF 行为型共 11 种，按实现方式分两类**：类行为型 2 种（模板方法、解释器，靠继承），对象行为型 9 种（其余，靠组合）。工程上优先用对象行为型，因为它能运行时替换。
3. **一半的行为型模式在 Spring 里已经内建**：`FilterChain`、`ApplicationListener`、`HandlerInterceptor`、`JdbcTemplate`、`Comparator`、`RejectedExecutionHandler` 都是现成标本，先看框架怎么用，再决定要不要自己造。
4. **模式名称取决于意图，不取决于代码形状**：都有 `List<Handler>` 字段，遍历后短路的是责任链，全部调用的是观察者，返回新对象的是装饰器。
5. **枚举 + 表驱动比类爆炸更适合业务状态机**：GoF 的状态模式每个状态一个类，适合行为差异大且会持续扩展的领域对象；订单流转用"状态 × 事件 → 目标状态 + 守卫 + 动作"的表更可审计。
6. **最容易被忽略的是边界**：责任链里谁决定继续、观察者同步还是异步、备忘录拷贝多深、访问者新增节点要改几处——这些细节决定模式是解耦还是负债。
7. **行为型模式常被组合使用**：订单履约里通常是"命令入队 → 责任链校验 → 状态流转 → 策略算价 → 观察者发事件 → 备忘录留快照"，拆开看是 6 个模式，合起来才是一条可运维的链路。

**一句话结论：行为型模式不是让你多写几个接口，而是把"会变的那一步"从代码里拔出来，变成可替换、可排序、可观测的协作单元。**

## 二、为什么后端最容易把行为型模式写歪

### 1. 三种模式的分工边界

| 类别 | 回答的问题 | 典型模式 | 变化点 |
| --- | --- | --- | --- |
| 创建型（5 种） | 对象怎么创建、怎么复用 | 单例、工厂、抽象工厂、原型、建造者 | 实例化过程 |
| 结构型（7 种） | 类和对象怎么组合成更大结构 | 代理、适配器、装饰器、桥接、外观、组合、享元 | 对象装配关系 |
| 行为型（11 种） | 对象之间怎么协作、职责怎么分配、算法怎么变 | 本文全部 11 种 | 算法、状态、控制流、通信方向 |

一个判断口诀：**"多一个对象"是创建型，"多包一层"是结构型，"换一种走法"是行为型。**

### 2. 四个高频写歪信号

| 信号 | 表面症状 | 实际错在哪 | 对应正确模式 |
| --- | --- | --- | --- |
| 策略退化为 if-else | `if (type == A) ... else if (type == B) ...` 散落十几个方法 | 没有把算法族抽象出来，也没做集中注册 | 策略 + 注册表 |
| 状态退化为布尔开关 | `if (order.getStatus() == 1 && !order.isPaid())` | 状态与行为耦合在调用方，非法流转靠人记 | 状态机表 / 状态对象 |
| 责任链退化为通知列表 | 每个处理器都执行且互不感知，还叫它"链路" | 混淆了"处理并短路"和"广播通知" | 责任链 vs 观察者 |
| 观察者污染事务 | 发邮件失败导致下单回滚，或回滚了邮件已发出 | 没管同步/异步、没管事务提交时机 | `@TransactionalEventListener` / 事务后副作用 |

## 三、完整分类：11 种行为型模式地图

GoF 按"使用继承还是组合"把行为型分为两类：**类行为型**用继承在编译期分配职责，只有模板方法和解释器两种；**对象行为型**用对象组合在运行期分配职责，共 9 种。

| # | 模式 | 英文 | 类型 | 一句话意图 | 封装的变化 | JDK / Spring 落点 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 责任链 | Chain of Responsibility | 对象 | 让多个对象都有机会处理请求，把发送者和接收者解耦 | 谁来处理、处理顺序 | Servlet `Filter`、Spring Security `FilterChainProxy`、`HandlerInterceptor` |
| 2 | 命令 | Command | 对象 | 把请求封装成对象，从而可参数化、排队、记录、撤销 | 请求的发起与执行时机 | `Runnable` / `Callable` + `Executor`、`FutureTask` |
| 3 | 中介者 | Mediator | 对象 | 用中介对象封装一组对象的交互，把网状依赖变为星形 | 对象间通信路径 | `DispatcherServlet` 协调 `HandlerMapping`/`HandlerAdapter`/`ViewResolver` |
| 4 | 策略 | Strategy | 对象 | 定义一族算法并各自封装，使它们可互换 | 算法实现 | `Comparator`、`RejectedExecutionHandler`、`PlatformTransactionManager` |
| 5 | 状态 | State | 对象 | 状态改变时改变对象行为，像换了类 | 状态相关的行为 | 枚举状态机、Spring 事务 + 乐观锁条件更新 |
| 6 | 模板方法 | Template Method | 类 | 骨架定义在父类，步骤延迟到子类 | 算法骨架中的可变步骤 | `HttpServlet#service`、`AbstractApplicationContext#refresh`、`JdbcTemplate` |
| 7 | 解释器 | Interpreter | 类 | 给定语言定义文法表示和解释器 | 语言文法与求值规则 | `java.util.regex.Pattern`、Spring `SpelExpressionParser` |
| 8 | 迭代器 | Iterator | 对象 | 顺序访问聚合元素而不暴露内部结构 | 遍历方式 | `Collection`/`Iterator`、`Spliterator` |
| 9 | 备忘录 | Memento | 对象 | 不破坏封装地捕获并恢复对象内部状态 | 状态快照与恢复 | 草稿快照、撤销栈、版本表 |
| 10 | 观察者 | Observer | 对象 | 一对多依赖，主题状态变化时自动通知观察者 | 变更通知与订阅者 | Spring `ApplicationEventPublisher`、`@EventListener`、`Flow` API |
| 11 | 访问者 | Visitor | 对象 | 在不改变元素类的前提下对元素结构定义新操作 | 作用于元素的操作集合 | `java.nio.file.FileVisitor`、`ElementVisitor` |

按"解决什么问题"再归一次类，便于选型：

```text
请求沿链传递 / 延后执行：责任链、命令、中介者
算法与状态可替换：      策略、状态、模板方法、解释器
遍历、快照与通知：      迭代器、备忘录、观察者、访问者
```

## 四、逐个拆解：意图、代码、落点与边界

下面每个模式统一按"意图 → 最小结构 → 工程示例 → 框架落点 → 误用边界"展开。示例沿用同一个订单域，方便对照。

### 1. 责任链（Chain of Responsibility）

**意图**：把请求的发送者和多个可能的处理者解耦。请求沿链传递，直到某个处理者接手，或者走完整条链。

**两种常见语义**：

- 必须被处理（pure）：走完链仍无人处理就抛异常，如支付渠道路由、审批流。
- 允许无人处理（impure）：走完链即放行，如一组前置校验、过滤器。

**最小结构**：处理器接口 + 下一个处理者的引用 + 抽象"基类"或显式链对象。

```java
/** 订单提交校验的上下文：链上处理器共享只读入参与累积结果 */
public record SubmitContext(long orderId, long userId, String channel, java.math.BigDecimal amount) {}

/** 责任链处理器：每个节点决定"自己处理完是短路还是继续" */
public interface OrderSubmitHandler {
    /** 返回 true 表示已处理并终止链路，返回 false 表示交给下一个节点 */
    boolean handle(SubmitContext ctx);
}

/** 显式链：把"谁接下一个"从处理器里挪到链对象，便于排序、观测和短路 */
public final class OrderSubmitChain {
    private final java.util.List<OrderSubmitHandler> handlers;

    public OrderSubmitChain(java.util.List<OrderSubmitHandler> handlers) {
        this.handlers = java.util.List.copyOf(handlers);
    }

    /** 依次执行，任一节点返回 true 即短路；走完返回 false 由调用方决定是否放行 */
    public boolean handle(SubmitContext ctx) {
        for (OrderSubmitHandler h : handlers) {
            // 节点抛出业务异常时直接中断，不再继续后续节点
            if (h.handle(ctx)) {
                return true;
            }
        }
        return false;
    }
}

/** 黑名单节点：命中则拒绝并终止，未命中交下一个 */
public class BlacklistHandler implements OrderSubmitHandler {
    private final java.util.Set<Long> blockedUsers;

    public BlacklistHandler(java.util.Set<Long> blockedUsers) {
        this.blockedUsers = blockedUsers;
    }

    @Override
    public boolean handle(SubmitContext ctx) {
        if (blockedUsers.contains(ctx.userId())) {
            throw new IllegalStateException("用户处于风控黑名单，禁止下单: " + ctx.userId());
        }
        return false; // 未命中，继续下一个校验
    }
}
```

**框架落点**：

- Servlet `Filter`：`chain.doFilter(request, response)` 不调用就意味着请求被拦下，后续 Filter 和 Servlet 都不执行——这是责任链最经典的"忘记传棒"坑。
- Spring Security：`FilterChainProxy` 持有多个 `SecurityFilterChain`，按请求匹配顺序选择第一条命中的链，再走内部虚拟过滤器链。
- Spring MVC：`HandlerInterceptor` 的 `preHandle` 返回 `false` 即中断，`afterCompletion` 只对已执行过的拦截器回调。

**误用边界**：

1. **链上顺序必须显式化**：Spring 里用 `@Order` 或显式 `List` 顺序，不要依赖 Bean 扫描顺序。
2. **短路点要可观测**：哪个节点终止了请求、为什么，直接决定线上排障效率；建议在链对象里埋点节点耗时与命中节点。
3. **不要用它做"所有处理器都执行"**：那是观察者（见第 10 节），只是把 `for` 循环硬写成链。
4. **异常是控制流还是失败**：拒绝请求用业务异常没问题，但不要用异常表示"我没处理，交给下一个"。

### 2. 命令（Command）

**意图**：把请求封装成对象，使你可以用不同请求参数化客户端、排队或记录请求，并支持撤销。

**与策略的区别**：策略回答"用哪个算法算"，命令回答"什么时候执行这个动作，且动作可以被记录、重试、撤销"。命令对象通常携带参数、可被存储和重放。

```java
/** 命令接口：统一 execute/undo，便于排队与撤销 */
public interface OrderCommand {
    /** 执行命令，返回业务结果 */
    String execute();
    /** 撤销上一次执行（需要快照或反向操作支持） */
    void undo();
}

/** 取消订单命令：携带参数并封装"取消"这一意图 */
public class CancelOrderCommand implements OrderCommand {
    private final OrderRepository repository;
    private final long orderId;
    private final String reason;
    private String previousStatus; // 撤销时需要恢复的原状态

    public CancelOrderCommand(OrderRepository repository, long orderId, String reason) {
        this.repository = repository;
        this.orderId = orderId;
        this.reason = reason;
    }

    @Override
    public String execute() {
        Order order = repository.findById(orderId).orElseThrow();
        this.previousStatus = order.status().name();      // 执行前留痕，供 undo 使用
        order.cancel(reason);                              // 领域对象自己校验是否允许取消
        repository.save(order);
        return "CANCELED";
    }

    @Override
    public void undo() {
        if (previousStatus == null) {
            throw new IllegalStateException("命令尚未执行，无法撤销");
        }
        Order order = repository.findById(orderId).orElseThrow();
        order.restoreStatus(previousStatus);               // 补偿恢复原状态
        repository.save(order);
    }
}

/** 调用者：把命令放进队列异步执行，实现"发起"与"执行"解耦 */
public class OrderCommandQueue {
    private final java.util.concurrent.ExecutorService executor;
    private final java.util.concurrent.BlockingDeque<OrderCommand> history = new java.util.concurrent.LinkedBlockingDeque<>();

    public OrderCommandQueue(java.util.concurrent.ExecutorService executor) {
        this.executor = executor;
    }

    public java.util.concurrent.CompletableFuture<String> submit(OrderCommand command) {
        history.push(command); // 记录历史，便于审计或批量撤销
        return java.util.concurrent.CompletableFuture.supplyAsync(command::execute, executor);
    }
}
```

**框架落点**：`Runnable` / `Callable` 是最简命令；`ExecutorService#submit` 把命令排队执行；`FutureTask` 同时是命令、结果容器和同步器。Spring 的 `TransactionSynchronization`、`TaskExecutor` 也都扮演调用者或执行者角色。

**误用边界**：

1. **命令不是事件**：命令表达意图、可被拒绝、可被重试；事件表达已发生事实、不可拒绝。用命令去做领域事件广播会导致语义混乱。
2. **撤销不等于回滚**：`undo` 是业务补偿，只有在状态可逆时成立；涉及外部系统（已发券、已扣款）要配合幂等键与对账，不要指望内存里的 `undo`。
3. **命令对象会过期**：排队的命令延迟执行时，入参对应的数据可能已经变化，执行前必须重新校验前置条件。

### 3. 中介者（Mediator）

**意图**：用一个中介对象封装一组对象之间的交互，使对象间不显式互相引用，把网状依赖变成星形。

**最小结构**：一组同事（Colleague）只认识中介者；中介者知道所有同事，负责转发和编排。

```java
/** 履约协作的中介者：库存、优惠、通知三方不再互相注入，只和协调者打交道 */
public interface FulfillmentMediator {
    /** 协调一次订单履约：扣库存、核销优惠、发通知由中介者统一编排 */
    void fulfill(long orderId);
}

public class OrderFulfillmentMediator implements FulfillmentMediator {
    private final InventoryService inventory;
    private final CouponService coupon;
    private final NotifyService notify;

    public OrderFulfillmentMediator(InventoryService inventory, CouponService coupon, NotifyService notify) {
        this.inventory = inventory;
        this.coupon = coupon;
        this.notify = notify;
    }

    @Override
    public void fulfill(long orderId) {
        // 顺序、失败补偿、超时都由中介者集中控制，同事类保持单一职责
        inventory.deduct(orderId);
        try {
            coupon.consume(orderId);
        } catch (RuntimeException ex) {
            inventory.release(orderId); // 优惠核销失败则补偿库存
            throw ex;
        }
        notify.orderFulfilled(orderId);
    }
}
```

**框架落点**：Spring MVC 的 `DispatcherServlet` 是典型中介者——请求不直接找 Controller，而是由它协调 `HandlerMapping`、`HandlerAdapter`、`HandlerExceptionResolver` 与 `ViewResolver`；网关、编排服务、消息代理在分布式层承担同样角色。

**误用边界**：

1. **中介者最容易膨胀成上帝类**：一旦它开始写业务规则而不只是转发编排，就该拆成多个协调器或下沉到领域服务。
2. **进程内中介者解决的是耦合，不解决一致性**：跨服务编排必须落到消息队列、流程引擎或补偿事务上，别把"我有个 Coordinator"当成分布式事务方案。
3. **同事类不应反向依赖具体中介实现**：依赖接口，否则替换不了也测不了。

### 4. 策略（Strategy）

**意图**：定义一族算法，分别封装，使它们可以互相替换，且算法的变化独立于使用它的客户端。

**最小结构**：策略接口 + 多个实现 + 上下文（上下文只持有接口）。

```java
/** 优惠计算上下文 */
public record DiscountContext(long userId, java.math.BigDecimal amount, String couponType) {}

/** 策略接口：只做纯计算，不碰数据库，方便单测与复用 */
public interface DiscountStrategy {
    /** 该策略是否支持当前优惠类型 */
    boolean supports(String couponType);
    /** 计算优惠金额 */
    java.math.BigDecimal apply(DiscountContext ctx);
}

/** 满减策略 */
public class FullReductionStrategy implements DiscountStrategy {
    @Override
    public boolean supports(String couponType) {
        return "FULL_REDUCTION".equals(couponType);
    }

    @Override
    public java.math.BigDecimal apply(DiscountContext ctx) {
        java.math.BigDecimal threshold = new java.math.BigDecimal("100");
        java.math.BigDecimal cut = new java.math.BigDecimal("15");
        // 未达门槛不优惠；优惠金额不能超过订单金额
        if (ctx.amount().compareTo(threshold) < 0) {
            return java.math.BigDecimal.ZERO;
        }
        return cut.min(ctx.amount());
    }
}

/** 优惠类型枚举：策略注册表的遍历来源，避免手写类型字符串 */
public enum CouponType { FULL_REDUCTION, PERCENT, FREE_SHIPPING }

/** 注册表：把"选择哪个策略"从 if-else 收敛到显式路由 */
public class DiscountStrategyRegistry {
    private final java.util.Map<CouponType, DiscountStrategy> byType;

    /** Spring 可直接注入 List<DiscountStrategy>，遍历已知类型调用 supports 建索引 */
    public DiscountStrategyRegistry(java.util.List<DiscountStrategy> strategies) {
        java.util.Map<CouponType, DiscountStrategy> map = new java.util.EnumMap<>(CouponType.class);
        for (CouponType type : CouponType.values()) {
            strategies.stream()
                    .filter(s -> s.supports(type.name()))
                    .findFirst()
                    .ifPresentOrElse(
                            s -> map.put(type, s),
                            () -> { throw new IllegalStateException("缺少优惠策略: " + type); } // 启动即失败，不留到运行期
                    );
        }
        this.byType = java.util.Map.copyOf(map);
    }

    /** 按优惠类型计算，未注册的类型属于启动期就应暴露的配置错误 */
    public java.math.BigDecimal calculate(DiscountContext ctx) {
        DiscountStrategy strategy = byType.get(CouponType.valueOf(ctx.couponType()));
        if (strategy == null) {
            throw new IllegalArgumentException("不支持的优惠类型: " + ctx.couponType());
        }
        return strategy.apply(ctx);
    }
}
```

**框架落点**：

- JDK：`Comparator` 排序策略；`ThreadPoolExecutor` 的 `RejectedExecutionHandler` 内置 `AbortPolicy`（默认，抛 `RejectedExecutionException`）、`CallerRunsPolicy`、`DiscardPolicy`、`DiscardOldestPolicy` 四种策略，可在构造线程池时替换。
- Spring：`PlatformTransactionManager` 不同实现决定事务语义；`Map<String, Strategy>` 注入时键为 Bean 名称，可直接当路由表用。

**误用边界**：

1. **策略要无状态**：策略对象通常被单例复用，把请求上下文放进字段会导致并发串数据。
2. **别把策略做成"每个分支一个类但还在外面 if-else 选"**：选择逻辑要么收敛到注册表，要么交给 Spring 注入的 `Map`。
3. **策略与命令的边界**：有"执行副作用 + 可排队/撤销"就是命令；只是换个算法算结果就是策略。
4. **策略过多且互相组合**：如果需求是"满减 + 折扣 + 包邮"叠加而不是三选一，需要的是组合（装饰器或规则列表），不是策略。

### 5. 状态（State）

**意图**：允许对象在内部状态改变时改变它的行为，对象看起来像换了类。

**GoF 形态 vs 工程形态**：

- 教科书形态：每个状态一个类，实现统一接口，状态对象持有上下文引用负责流转，彻底消除 `switch`。
- 工程主流：状态是有限且可枚举的，用"状态 × 事件 → 目标状态"的转移表 + 守卫条件；每个状态独有的行为差异明显时，再叠加策略或动作函数。

下面给出可上线的表驱动版本，重点是"并发下只有一条合法转移"：

```java
/** 订单状态 */
public enum OrderStatus { CREATED, PAID, SHIPPED, COMPLETED, CANCELED }

/** 订单事件 */
public enum OrderEvent { PAY, SHIP, COMPLETE, CANCEL }

/** 状态机定义：只描述"哪些转移合法"，不承载 IO 与业务规则 */
public final class OrderStateMachine {
    /** key = 当前状态 + 事件，value = 目标状态；表外组合一律非法 */
    private static final java.util.Map<String, OrderStatus> TRANSITIONS = java.util.Map.of(
            key(OrderStatus.CREATED, OrderEvent.PAY), OrderStatus.PAID,
            key(OrderStatus.CREATED, OrderEvent.CANCEL), OrderStatus.CANCELED,
            key(OrderStatus.PAID, OrderEvent.SHIP), OrderStatus.SHIPPED,
            key(OrderStatus.PAID, OrderEvent.CANCEL), OrderStatus.CANCELED, // 已支付可取消退款
            key(OrderStatus.SHIPPED, OrderEvent.COMPLETE), OrderStatus.COMPLETED
    );

    private static String key(OrderStatus status, OrderEvent event) {
        return status.name() + ":" + event.name();
    }

    /** 校验并返回目标状态；非法流转抛出业务异常，调用方不应自行猜测 */
    public static OrderStatus next(OrderStatus current, OrderEvent event) {
        OrderStatus target = TRANSITIONS.get(key(current, event));
        if (target == null) {
            throw new IllegalStateException("非法状态流转: " + current + " + " + event);
        }
        return target;
    }
}
```

对应的持久化更新必须是"条件更新"，否则并发下两个请求都读到 `CREATED` 会各自成功：

```sql
-- 以当前状态做条件更新，影响行数为 0 表示被别人抢先流转，直接抛冲突
UPDATE t_order
   SET status = #{target}, version = version + 1, updated_at = NOW()
 WHERE id = #{orderId}
   AND status = #{expected}
```

**框架落点**：Spring 事务里先 `OrderStateMachine.next(...)` 算目标状态，再执行上面的条件 `UPDATE` 并校验影响行数；复杂流程（多子状态、超时自动流转）再引入流程引擎或状态机库，不要用枚举硬扛。

**误用边界**：

1. **状态不是事件**：状态是名词（已支付），事件是动词（支付成功）；把事件名当状态名会让重放和审计无法做。
2. **非法流转要抛异常并留痕**：静默忽略非法流转会让对账永远对不上。
3. **状态爆炸先拆模型**：一个状态有十几个标志位组合时，问题通常不在模式，而在领域建模。
4. **不要在状态类里写 IO**：状态转移应是纯函数，副作用交给应用服务，便于测试和加事务。

### 6. 模板方法（Template Method）

**意图**：在一个方法中定义算法骨架，把某些步骤延迟到子类；子类可在不改骨架的情况下重定义特定步骤。

**最小结构**：抽象父类的模板方法（`final` 防篡改）调用固定步骤，可变步骤声明为 `abstract` 或空实现的钩子（hook）。

```java
/** 对账任务骨架：加锁、拉数据、比对、输出差异的流程固定，只有比对与通知可变 */
public abstract class AbstractReconciliationJob<T> {
    /** 模板方法：声明为 final，禁止子类改变执行顺序 */
    public final void run() {
        if (!acquireLock()) {          // 固定步骤 1：抢分布式锁，防重复跑
            return;
        }
        try {
            java.util.List<T> local = loadLocal();     // 固定步骤 2
            java.util.List<T> remote = loadRemote();   // 固定步骤 3
            java.util.List<String> diffs = doCompare(local, remote); // 可变步骤
            if (shouldNotify() && !diffs.isEmpty()) {  // 钩子：默认需要通知
                notifyDiff(diffs);
            }
        } finally {
            releaseLock();             // 无论成败都释放锁
        }
    }

    protected abstract java.util.List<T> loadLocal();
    protected abstract java.util.List<T> loadRemote();
    protected abstract java.util.List<String> doCompare(java.util.List<T> local, java.util.List<T> remote);

    /** 钩子方法：子类可覆写以关闭通知，默认开启 */
    protected boolean shouldNotify() { return true; }

    protected void notifyDiff(java.util.List<String> diffs) {
        // 默认实现：打日志 + 发告警
    }

    protected boolean acquireLock() { return true; }
    protected void releaseLock() {}
}
```

**框架落点**：

- Servlet：`jakarta.servlet.http.HttpServlet#service` 按 HTTP 方法分派到 `doGet`/`doPost`/`doPut`，子类只实现自己关心的动词。
- Spring：`AbstractApplicationContext#refresh()` 固定了启动步骤顺序，内部调用 `onRefresh()` 等钩子，子类容器（如 Web 容器）只覆写钩子。
- Spring JDBC：`JdbcTemplate` 把"获取连接、创建语句、执行、处理异常、释放资源"固定下来，变化部分用回调（`RowMapper`/`PreparedStatementSetter`）传入——这是模板方法 + 策略的组合版本，现代 Spring 更推荐这种组合而不是继承。

**误用边界**：

1. **继承是强耦合**：父类一改，所有子类受影响；能用"模板方法 + 回调"时优先组合，如 `JdbcTemplate`。
2. **钩子不要太多**：四五个钩子等于把父类实现细节全暴露出去，抽象泄漏。
3. **模板方法里的固定步骤必须真的固定**：加锁、清理这类步骤一旦被某个子类重写遗漏，故障是全局的。

### 7. 解释器（Interpreter）

**意图**：给定一个语言，定义它的文法表示，并定义一个解释器，该解释器使用该表示来解释语言中的句子。

**最小结构**：抽象表达式（`interpret`）+ 终结符表达式 + 非终结符表达式（与/或/非/大于等组合）。

**现实取舍**：后端很少自造通用语言，常见落点是"规则 DSL"与"表达式引擎"。

```java
/** 表达式节点：解释器模式的核心抽象，每个节点都能对上下文求值 */
public interface Expr {
    boolean eval(RuleContext ctx);
}

/** 终结符：字段比较，如 amount > 500 */
public record CompareExpr(String field, String op, java.math.BigDecimal value) implements Expr {
    @Override
    public boolean eval(RuleContext ctx) {
        java.math.BigDecimal actual = ctx.getDecimal(field);
        return switch (op) {
            case ">" -> actual.compareTo(value) > 0;
            case ">=" -> actual.compareTo(value) >= 0;
            case "<" -> actual.compareTo(value) < 0;
            case "=" -> actual.compareTo(value) == 0;
            default -> throw new IllegalArgumentException("不支持的操作符: " + op);
        };
    }
}

/** 非终结符：与组合，左右子表达式都成立才成立 */
public record AndExpr(Expr left, Expr right) implements Expr {
    @Override
    public boolean eval(RuleContext ctx) {
        return left.eval(ctx) && right.eval(ctx);
    }
}

/** 组合示例：金额 > 500 且渠道 = APP（渠道比较用等值终结符略） */
Expr rule = new AndExpr(
        new CompareExpr("amount", ">", new java.math.BigDecimal("500")),
        new CompareExpr("channelRiskScore", ">=", new java.math.BigDecimal("60"))
);
boolean hit = rule.eval(ctx);
```

**更常见的工程做法**：不手写 AST，直接用 Spring Expression Language：

```java
import org.springframework.expression.ExpressionParser;
import org.springframework.expression.spel.standard.SpelExpressionParser;
import org.springframework.expression.spel.support.SimpleEvaluationContext;

// 解析一次可复用；规则来自运营后台时，必须用 SimpleEvaluationContext 收窄能力
ExpressionParser parser = new SpelExpressionParser();
SimpleEvaluationContext context = SimpleEvaluationContext.forReadOnlyDataBinding().build();
context.setVariable("amount", new java.math.BigDecimal("680"));
context.setVariable("level", "VIP");

Boolean hit = parser.parseExpression("#amount > 500 and #level == 'VIP'")
        .getValue(context, Boolean.class);
```

**框架落点**：`java.util.regex.Pattern` 把正则这份文法编译成自动机再对输入求值，是解释器思想在 JDK 里的代表；Spring 的 `SpelExpressionParser`、模板引擎的表达式部分同理。

**误用边界**：

1. **SpEL 处理不可信输入必须用 `SimpleEvaluationContext`**：默认上下文允许调用任意方法，等于远程执行。Spring Framework 7.0.9（2026-08-20）还收紧了行为——`SimpleEvaluationContext` 默认不再支持表达式编译，确有性能需要时显式调用 `withCompilationSupported()` 打开，并自行承担安全边界。
2. **不要为业务写一门语言**：规则超过"字段比较 + 逻辑组合"就该上规则引擎或专用 DSL，自研解释器的维护成本被严重低估。
3. **规则要版本化 + 灰度 + 可回滚**：解释器只负责求值，规则发布治理是另一半工程。
4. **递归求值注意深度**：嵌套规则要有最大深度与求值超时，防止恶意或错误规则打满栈与 CPU。

### 8. 迭代器（Iterator）

**意图**：提供一种方法顺序访问聚合对象中的各个元素，而不暴露其内部表示。

**最小结构**：聚合对象（`Iterable`）+ 迭代器（`hasNext`/`next`）。

```java
/** 游标分页迭代器：把"上游一次只给一页"的远程集合包装成可 for-each 的序列 */
public class CursorPageIterator<T> implements java.util.Iterator<T> {
    private final java.util.function.Function<String, PageResult<T>> fetcher;
    private java.util.Iterator<T> current = java.util.Collections.emptyIterator();
    private String nextCursor;
    private boolean exhausted;

    public CursorPageIterator(java.util.function.Function<String, PageResult<T>> fetcher, String firstCursor) {
        this.fetcher = fetcher;
        this.nextCursor = firstCursor;
    }

    @Override
    public boolean hasNext() {
        // 当前页还有元素直接返回；否则按游标预取下一页，直到取空或没有游标
        // 说明：PageResult 为上游分页返回结构（items + nextCursor），此处只关注迭代语义
        if (current.hasNext()) {
            return true;
        }
        if (exhausted || nextCursor == null) {
            return false;
        }
        PageResult<T> page = fetcher.apply(nextCursor); // 注意：这里发生一次远程 IO
        current = page.items().iterator();
        nextCursor = page.nextCursor();
        exhausted = page.items().isEmpty() && nextCursor == null;
        return current.hasNext();
    }

    @Override
    public T next() {
        if (!hasNext()) {
            throw new java.util.NoSuchElementException();
        }
        return current.next();
    }
}
```

**框架落点**：

- `Collection` 继承 `Iterable`，`ArrayList` 迭代器用 `modCount` 做 fail-fast：遍历期间结构性修改会抛 `ConcurrentModificationException`。
- `ConcurrentHashMap` 等并发容器的迭代器是弱一致的（weakly consistent）：不抛 CME，但不保证看到遍历开始后的所有更新。
- Java 8 的 `Spliterator` 是可分割迭代器，多出 `tryAdvance`、`trySplit`、`estimateSize`，是并行流的基础。

**误用边界**：

1. **`hasNext()` 里做远程 IO 要谨慎**：调用方无法预期一次 `hasNext()` 的耗时，批量场景应显式分页而不是藏在迭代器里；需要隐藏的话要加超时与重试策略。
2. **遍历中删除元素**：用 `iterator.remove()` 或 `removeIf`，不要在 for-each 里直接 `list.remove`。
3. **迭代器不是流**：需要短路、映射、并行时用 `Stream`/`Spliterator`；需要保证顺序与一次性消费时迭代器更直白。
4. **自定义迭代器要处理资源**：包装 `ResultSet`、游标、文件句柄的迭代器应实现 `close`，并配合 try-with-resources，避免连接泄漏。

### 9. 备忘录（Memento）

**意图**：在不破坏封装的前提下，捕获一个对象的内部状态，并在该对象之外保存这个状态，以便之后恢复。

**最小结构**：原发器（Originator）负责生成和恢复快照；备忘录（Memento）保存状态且对外只暴露必要信息；负责人（Caretaker）保存快照但不窥探内容。

```java
/** 工单草稿的原发器：自身负责生成快照与从快照恢复 */
public class TicketDraft {
    private long ticketId;
    private String title;
    private String content;
    private String assignee;

    /** 备忘录：只读快照，字段对外不可修改；持久化时再序列化到表 */
    public record Snapshot(long ticketId, String title, String content, String assignee, java.time.Instant savedAt) {}

    /** 创建快照：深拷贝不可变值，避免后续修改影响快照 */
    public Snapshot snapshot() {
        return new Snapshot(ticketId, title, content, assignee, java.time.Instant.now());
    }

    /** 从快照恢复：恢复前先校验归属，防止跨工单恢复 */
    public void restore(Snapshot s) {
        if (s.ticketId() != this.ticketId) {
            throw new IllegalArgumentException("快照不属于当前工单");
        }
        this.title = s.title();
        this.content = s.content();
        this.assignee = s.assignee();
    }

    public void update(String title, String content) {
        this.title = title;
        this.content = content;
    }
}

/** 负责人：只保存快照栈，不读取快照内部字段 */
public class DraftHistory {
    private final java.util.Deque<TicketDraft.Snapshot> stack = new java.util.ArrayDeque<>();
    private static final int MAX_SNAPSHOTS = 20; // 防止内存被快照撑爆

    public void save(TicketDraft.Snapshot snapshot) {
        stack.push(snapshot);
        // 超出上限丢弃最旧的一份
        while (stack.size() > MAX_SNAPSHOTS) {
            stack.removeLast();
        }
    }

    public TicketDraft.Snapshot undo() {
        return stack.isEmpty() ? null : stack.pop();
    }
}
```

**框架落点**：数据库版本表、草稿自动保存、审批撤回、低代码编辑器的操作栈都是备忘录；桌面端 `javax.swing.undo.UndoManager` 是现成实现。

**误用边界**：

1. **快照要深拷贝或不可变**：`record` 字段若是可变集合，恢复后仍会被后续修改污染。
2. **快照要有保留策略**：每步操作存全量对象会迅速吃光内存与存储，常见做法是"限制份数 + 增量 + 存表"。
3. **敏感字段要脱敏**：快照可能被运维或日志看到，身份证、手机号、密钥不应原样落库。
4. **与事件溯源别混为一谈**：备忘录存的是"结果状态"，事件溯源存的是"变化过程"；前者实现简单，后者能重放但需要版本治理。

### 10. 观察者（Observer）

**意图**：定义对象间的一种一对多依赖，当一个对象状态改变时，所有依赖它的对象都得到通知并自动更新。

**最小结构**：主题（Subject）维护观察者列表并提供注册/注销/通知；观察者（Observer）实现统一回调。

```java
import org.springframework.context.ApplicationEventPublisher;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

/** 领域事件：用不可变 record 表达"已经发生的事实" */
public record OrderPaidEvent(long orderId, long userId, java.math.BigDecimal amount) {}

@Service
public class OrderPaymentService {
    private final OrderRepository orderRepository;
    private final ApplicationEventPublisher publisher;

    public OrderPaymentService(OrderRepository orderRepository, ApplicationEventPublisher publisher) {
        this.orderRepository = orderRepository;
        this.publisher = publisher;
    }

    @Transactional
    public void pay(long orderId) {
        // 1. 事务内改订单状态
        Order order = orderRepository.findById(orderId).orElseThrow();
        order.markPaid();
        orderRepository.save(order);
        // 2. 发布事件：默认同步同线程执行监听器，监听器异常会回滚本事务
        publisher.publishEvent(new OrderPaidEvent(orderId, order.getUserId(), order.getAmount()));
    }
}
```

```java
import org.springframework.context.event.EventListener;
import org.springframework.scheduling.annotation.Async;
import org.springframework.stereotype.Component;
import org.springframework.transaction.event.TransactionPhase;
import org.springframework.transaction.event.TransactionalEventListener;

@Component
public class OrderPaidListeners {

    /** 事务提交后再发积分：避免事务回滚却已经把积分发了 */
    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    public void grantPoints(OrderPaidEvent event) {
        // 注意：AFTER_COMMIT 阶段默认没有事务，写库需开启新事务（REQUIRES_NEW 或新事务模板）
    }

    /** 异步通知：必须显式 @Async，异步监听器抛出的异常不会传播回发布方 */
    @Async
    @EventListener
    public void sendEmail(OrderPaidEvent event) {
        // 失败要靠重试与补偿兜底，不能指望调用方感知
    }
}
```

**框架落点**：

- Spring：`@EventListener`（Spring 4.2 起，事件可不继承 `ApplicationEvent`）；`@Order` 控制顺序；`@TransactionalEventListener` 默认阶段为 `AFTER_COMMIT`，无事务时默认不执行（`fallbackExecution` 默认 `false`）。
- JDK：`java.util.Observable`/`Observer` 自 Java 9 起已弃用（JDK-8154801），原因是通知顺序无保障、状态变化与通知不是一一对应；替代方案是 `java.util.concurrent.Flow`（JDK 9+，响应式流）或框架事件。

**误用边界**：

1. **同步监听器是双刃剑**：默认同线程执行，慢监听器（发短信、调第三方）会拖长主链路，且异常会回滚发布方事务；副作用应放到 `@TransactionalEventListener` 之后并异步化。
2. **异步监听器静默失败**：异常不回传，必须配 `AsyncUncaughtExceptionHandler`、重试与死信兜底。
3. **别把进程内事件当分布式消息**：多实例部署时事件只在本实例广播，跨服务要用 MQ；即便在单实例，事件也不能保证事务性投递，关键副作用仍需本地消息表/发件箱模式。
4. **事件爆炸与顺序**：一个动作扇出十几个监听器后，链路难排障；事件命名用过去式、载荷带上业务主键与发生时间，并按需 `@Order`。
5. **观察者 vs 发布订阅**：观察者是对象间直接注册回调，发布订阅通过 broker 解耦；前者轻量但耦合在进程内，后者能跨进程但增加了基础设施成本。

### 11. 访问者（Visitor）

**意图**：表示一个作用于某对象结构中的各元素的操作，使你在不改变各元素类的前提下定义作用于这些元素的新操作。

**最小结构**：元素（`accept(Visitor)`）+ 访问者接口（每个元素类型一个 `visitXxx`）。核心机制是**双分派**：第一次分派由元素接受访问者，第二次分派由访问者根据元素具体类型选择重载方法。

```java
/** 报表节点：元素接口，accept 时把自己交给访问者，由访问者决定做什么 */
public interface ReportNode {
    <R> R accept(ReportVisitor<R> visitor);
}

public record ReportRow(java.util.List<ReportCell> cells) implements ReportNode {
    @Override
    public <R> R accept(ReportVisitor<R> visitor) {
        return visitor.visitRow(this);
    }
}

public record ReportCell(String key, String value) implements ReportNode {
    @Override
    public <R> R accept(ReportVisitor<R> visitor) {
        return visitor.visitCell(this);
    }
}

/** 访问者接口：新增一种"操作"只需新增一个实现，不必改元素类 */
public interface ReportVisitor<R> {
    R visitRow(ReportRow row);
    R visitCell(ReportCell cell);
}

/** 具体访问者：把报表导出为 CSV */
public class CsvExportVisitor implements ReportVisitor<String> {
    @Override
    public String visitRow(ReportRow row) {
        return row.cells().stream()
                .map(cell -> visitCell(cell))
                .collect(java.util.stream.Collectors.joining(",")) + "\n";
    }

    @Override
    public String visitCell(ReportCell cell) {
        String v = cell.value() == null ? "" : cell.value();
        // 简单转义：含逗号或引号时用双引号包裹并把引号翻倍
        return (v.contains(",") || v.contains("\""))
                ? "\"" + v.replace("\"", "\"\"") + "\""
                : v;
    }
}
```

**框架落点**：`java.nio.file.FileVisitor` / `SimpleFileVisitor`（遍历文件树时对不同事件回调不同方法）；JDK 编译器 API 的 `javax.lang.model.element.ElementVisitor`（`visitClass`/`visitMethod`/`visitVariable`，典型双分派）。

**现代替代方案**：Java 21 定稿了 sealed class（JDK 17 定稿 JEP 409）+ record patterns + switch 模式匹配，对封闭的节点类型可以用 switch 代替 Visitor 的双分派样板：

```java
/** 封闭节点层级：sealed 限定实现类，编译器可穷尽检查 */
sealed interface Node permits Num, Add {}

record Num(int value) implements Node {}
record Add(Node left, Node right) implements Node {}

static int eval(Node node) {
    // Java 21：record patterns + switch 模式匹配，新增节点类型时编译期即报错
    return switch (node) {
        case Num(int v) -> v;
        case Add(Node l, Node r) -> eval(l) + eval(r);
    };
}
```

**误用边界**：

1. **新增元素类型代价高**：Visitor 的优势是"新增操作容易"，代价是"新增节点类型要改所有 Visitor"；节点类型不稳定时不要用 Visitor，用模式匹配更省事。
2. **双分派难调试**：调用栈里多一层转发，日志与断点要标明是 visitor 重载路径。
3. **不要对普通 DTO 树滥用**：只有"元素结构稳定 + 操作种类多"（如报表、AST、权限校验）才值得。
4. **Visitor 有状态要用一次一实例**：带累加器的 Visitor 不能做成单例，否则并发串结果。

## 五、组合实践：把 6 个模式装进一条订单取消链路

单个模式只是零件。真实后端的价值在于组合：**命令**承接请求，**责任链**做前置校验，**状态**负责合法流转，**备忘录**留回滚快照，**观察者**在事务提交后广播，**模板方法**（`TransactionTemplate`）统一事务边界。

```java
import org.springframework.context.ApplicationEventPublisher;
import org.springframework.stereotype.Service;
import org.springframework.transaction.support.TransactionTemplate;

/** 取消订单的前置校验节点：返回 true 表示拦截并短路链路 */
public interface CancelCheckHandler {
    boolean intercept(long orderId, long operatorId);
}

/** 订单取消应用服务：编排多个行为型模式，本身保持很薄 */
@Service
public class CancelOrderAppService {
    private final java.util.List<CancelCheckHandler> cancelChecks; // 责任链：取消前置校验
    private final OrderRepository orderRepository;
    private final ApplicationEventPublisher publisher;              // 观察者：发布领域事件
    private final TransactionTemplate tx;                           // 模板方法：统一事务边界

    public CancelOrderAppService(java.util.List<CancelCheckHandler> cancelChecks,
                                 OrderRepository orderRepository,
                                 ApplicationEventPublisher publisher,
                                 TransactionTemplate tx) {
        this.cancelChecks = java.util.List.copyOf(cancelChecks);
        this.orderRepository = orderRepository;
        this.publisher = publisher;
        this.tx = tx;
    }

    /** 取消订单：命令在应用层执行，事务模板包住状态转移与快照 */
    public void cancel(long orderId, long operatorId, String reason) {
        // 1. 责任链：任一节点返回 true 立即拦截，不进入事务；全部放行则继续
        for (CancelCheckHandler handler : cancelChecks) {
            if (handler.intercept(orderId, operatorId)) {
                throw new IllegalStateException("取消被前置校验拦截: orderId=" + orderId);
            }
        }
        CancelOrderCommand command = new CancelOrderCommand(orderRepository, orderId, reason);
        tx.executeWithoutResult(status -> {
            Order order = orderRepository.findById(orderId).orElseThrow();
            OrderStatus target = OrderStateMachine.next(order.status(), OrderEvent.CANCEL); // 2. 状态机校验
            OrderSnapshot snapshot = order.snapshot();  // 3. 备忘录：原发器生成不可变快照（同第 9 节 TicketDraft 角色）
            command.execute();                          // 4. 命令执行：改库 + 留痕
            publisher.publishEvent(new OrderCanceledEvent(orderId, operatorId, target.name(), reason)); // 5. 观察者
        });
    }
}
```

要点：

1. **顺序不能乱**：先状态校验再写库，先留快照再改数据，先本地事务成功再发事件。
2. **事务外不做副作用**：取消后的退券、通知、关支付单，全部挂在 `@TransactionalEventListener(AFTER_COMMIT)` 或下游 MQ 上。
3. **模式是手段，边界是目的**：真正保证一致性的不是模式本身，而是状态机条件更新、幂等键与补偿逻辑。

```mermaid
flowchart LR
  A["取消请求"] --> B["责任链校验"]
  B --> C{"状态机<br/>允许取消？"}
  C -->|否| D["抛非法流转"]
  C -->|是| E["备忘录留快照"]
  E --> F["命令执行<br/>改库 + 审计"]
  F --> G["事务提交"]
  G --> H["观察者<br/>事务后广播"]
```

## 六、常见追问

**Q1：策略和状态怎么分？**
策略是"我选一个算法来算"，选择方在外部，状态不会自己决定下一步；状态是"对象内部状态变了，行为跟着变"，且转移由事件驱动、受合法性约束。两者可以叠加：状态机决定"允许取消"，取消时的补偿计算用策略。

**Q2：策略和命令的区别？**
策略无副作用、返回结果；命令有副作用、可排队、可记录、可撤销。`Comparator` 是策略，`Runnable` 放进线程池是命令。

**Q3：责任链和装饰器看起来都是"套一层"，区别？**
装饰器每个包装都执行、都增强同一接口，链必然走完（缓存 → 指标 → 原服务）；责任链由某个节点接手并终止，链可能中途短路，各节点处理的是同一请求的不同校验或路由意图。

**Q4：责任链和观察者都是遍历多个处理器，区别？**
责任链"处理并短路"，关心的是一次生效；观察者"全部通知"，关心的是扇出。把多个校验器写成"每个都调用一遍、谁也不影响谁"的样子，那不是责任链。

**Q5：模板方法和策略什么时候用哪个？**
变化点在"整个流程中的某几个步骤"、且骨架稳定时用模板方法；变化点在"一个可替换算法"、需要运行期替换时用策略。Spring 的 `JdbcTemplate` 证明了更好的答案是组合：骨架用模板方法，变化步骤用回调（策略）。

**Q6：观察者用同步还是异步？**
默认同步同线程，异常会影响发布方；跨第三方、慢副作用用 `@TransactionalEventListener` + `@Async`，同时必须配异常处理与重试。无论哪种，事务内不要做外部调用。

**Q7：为什么 JDK 弃用 `Observable`？**
JDK-8154801（Java 9）给出的理由：事件模型能力有限、通知顺序未定义、状态变化与通知不是一一对应、存在线程安全与顺序问题且无法兼容修复。替代是 `java.util.concurrent.Flow` 或应用事件机制。

**Q8：访问者过时了吗？**
没被淘汰，但适用范围变窄。节点类型封闭且操作很多（报表导出、权限校验、AST 遍历）仍好用；节点类型会扩展时，Java 21 的 sealed + switch 模式匹配更省样板且编译器能穷尽检查。

**Q9：备忘录和事件溯源怎么选？**
只需要"撤销到上一步"用备忘录；需要审计每步变化、可重放投影用事件溯源。二者共同点是都可追溯，但事件溯源要处理事件版本、快照与投影重建，成本高一个量级。

**Q10：这些模式在 Spring 项目里要手写吗？**
多数不用：过滤链、拦截器、事件、事务模板、`Comparator`、线程池拒绝策略都是现成的。手写的场景通常是业务域内的策略路由、状态表、校验链、快照与撤销，按本文示例控制边界即可。

## 七、常见踩坑清单

| 模式 | 高频坑 | 后果 | 处理方式 |
| --- | --- | --- | --- |
| 责任链 | 忘记把请求传给下一个节点 | 后续校验不执行，等于没有 | 链对象统一循环；节点明确"短路返回 true / 继续返回 false" |
| 命令 | 把命令当领域事件广播 | 语义混乱、重试不当 | 命令表意图，事件表事实，分开建模 |
| 中介者 | 中介者里堆满业务规则 | 上帝类、难测试 | 只做编排与转发，规则下沉到领域服务 |
| 策略 | 策略持有请求字段 | 并发下串数据 | 策略无状态，上下文作方法参数传入 |
| 状态 | 先查状态再更新，非原子 | 并发重复流转 | 条件 `UPDATE ... WHERE status = ?`，影响行数校验 |
| 模板方法 | 钩子过多、子类忘调 `super` | 抽象泄漏、偶发漏执行 | 钩子少而明确；能组合就不继承 |
| 解释器 | 用默认 SpEL 求值用户输入 | 任意代码执行 | `SimpleEvaluationContext`；7.0.9 起编译默认关闭 |
| 迭代器 | `hasNext()` 中隐式远程 IO | 慢调用不可控 | 显式分页；迭代器内加超时与重试 |
| 备忘录 | 存全量可变对象、不设上限 | OOM、数据污染 | 不可变快照 + 份数上限 + 落表 |
| 观察者 | 同步监听器调第三方 | 主链路慢、回滚连带失败 | 事务后事件 + 异步 + 重试兜底 |
| 访问者 | 节点类型频繁新增还硬上 Visitor | 改一处动全体 | 节点封闭才用 Visitor，否则用模式匹配 |

## 八、选型表：按变化点选模式

| 你要解决的问题 | 首选模式 | 备选 / 现代替代 | 判断依据 |
| --- | --- | --- | --- |
| 一个请求可能由多个节点之一处理 | 责任链 | 过滤器、拦截器 | 需要短路与顺序 |
| 请求要排队、记录、撤销 | 命令 | `Runnable` + 队列、`CompletableFuture` | 有执行时机与补偿需求 |
| 多个对象互相引用形成网 | 中介者 | 网关、编排服务、消息队列 | 交互路径复杂且会变 |
| 同类算法多种实现、运行期切换 | 策略 | 函数式接口 + `Map` 注册表 | 算法无状态、可互换 |
| 对象行为随状态变化、流转受约束 | 状态 | 状态机表 + 条件更新 | 合法转移有限且要审计 |
| 流程固定、个别步骤可变 | 模板方法 | 模板 + 回调（组合） | 骨架稳定、步骤少 |
| 要解析业务规则表达式 | 解释器 | SpEL / 规则引擎 | 规则会由运营配置 |
| 遍历聚合而不暴露结构 | 迭代器 | `Stream` / `Spliterator` | 需要顺序或分页游标 |
| 需要撤销或草稿快照 | 备忘录 | 版本表、事件溯源 | 状态可逆、快照成本可控 |
| 状态变化要通知多方 | 观察者 | 应用事件、MQ、`Flow` | 扇出、可同步可异步 |
| 结构稳定但操作种类多 | 访问者 | sealed + switch 模式匹配 | 新增操作频繁、新增节点少 |

## 九、最佳实践

1. **先识别变化点，再挑模式**：不要因为"这是策略模式"而抽象；只有当同一段逻辑有第二种变化预期时才引入接口与注册表。
2. **模式服务于可测试性**：纯计算（策略、解释器、状态转移）做成纯函数或不可变对象，可以直接单测；IO 与编排留在应用服务。
3. **能组合就不继承**：模板方法的继承会把父子类绑死，优先"模板 + 回调"；只有确实的流程骨架差异才用抽象类。
4. **边界要有显式契约**：责任链谁短路、观察者同步还是异步、命令是否幂等、快照保留几份，都写进接口注释与监控指标。
5. **并发安全优先于模式优雅**：状态用条件更新，命令按业务主键幂等，观察者异步要重试，备忘录快照不可变。
6. **善用 Spring 内建实现**：`FilterChainProxy`、`@EventListener`、`@TransactionalEventListener`、`JdbcTemplate`、`TransactionTemplate`、`Map<String, T>` 注入，能复用就不自造。
7. **可观测性跟着模式走**：责任链记录命中节点与耗时，状态机记录非法流转，事件记录发布与监听耗时，命令记录执行结果与重试次数。
8. **别用模式掩盖建模问题**：状态爆炸、策略超过十个且互相组合、中介者上千行，往往说明领域边界没划对，先重构模型再谈模式。

## 十、总结

1. 行为型模式共 **11 种**，GoF 按实现方式分：类行为型 2 种（模板方法、解释器），对象行为型 9 种（其余）；工程上优先对象行为型。
2. **意图决定名称**：短路是责任链，扇出是观察者，可替换算法是策略，可排队撤销是命令，状态驱动是状态，骨架固定是模板方法，文法求值是解释器，隐藏遍历是迭代器，快照恢复是备忘录，稳定结构加新操作是访问者。
3. **Spring 已经替你实现了大半**：过滤链、拦截器、应用事件、事务模板、`JdbcTemplate`、`Comparator`、拒绝策略，先复用再自研。
4. **真正的难点在边界**：短路规则、线程与事务边界、幂等与补偿、快照成本、并发条件更新——这些才决定模式是资产还是负债。
5. 组合使用才有工程价值：一条可运维的订单链路，往往是命令 + 责任链 + 状态 + 策略 + 备忘录 + 观察者的各司其职。

**一句话收尾：模式不是分类学，而是把变化点隔离出来、把协作关系写清楚的一种纪律。**

## 参考资料

1. Erich Gamma、Richard Helm、Ralph Johnson、John Vlissides，《Design Patterns: Elements of Reusable Object-Oriented Software》，Addison-Wesley，1994（行为型模式 11 种原始定义与分类）。
2. OpenJDK，JDK-8154801：deprecate Observer and Observable（Java 9 起弃用 `java.util.Observable` / `Observer`）。
3. Java SE 21 API 与 JEP：JEP 440 Record Patterns、JEP 441 Pattern Matching for switch（JDK 21 定稿）；JEP 409 Sealed Classes（JDK 17 定稿）。
4. Spring Framework 7.0 Release Notes 与 7.0 GA 公告（2025-11-13）：JDK 17 基线、Jakarta EE 11 / Servlet 6.1 基线；最新维护版 7.0.10（2026-10-22）。
5. Spring Framework Javadoc：`@EventListener`（4.2 起；同步执行；异步监听器异常不回传）、`@TransactionalEventListener`（默认 `AFTER_COMMIT`，`fallbackExecution` 默认 `false`）。
6. Spring Framework 7.0.9 Release Notes（2026-08-20）：`SimpleEvaluationContext` 默认不再支持表达式编译，需显式 `withCompilationSupported()`。
7. 核对日期：2027-01-02。文中额度（快照份数、上限等）为工程建议值，不是框架默认值。

---
title: Spring Cloud 熔断降级工程实践：状态机、Sentinel 规则与降级边界
date: 2026-11-29
category: 后端开发
cover: /covers/backend.svg
tags: [java, spring-cloud, sentinel, 熔断, 降级, 服务雪崩, 微服务]
excerpt: "熔断是状态机，降级是兜底路径，两者凑齐才叫故障隔离。本文以 Sentinel 1.8 的熔断规则为基线，拆解雪崩的资源因果链、CLOSED/OPEN/HALF_OPEN 的状态语义、慢调用比例与异常比例的参数含义，并给出 Java 后端的规则落地、降级分级和踩坑清单。"
---

# Spring Cloud 熔断降级工程实践：状态机、Sentinel 规则与降级边界

<img src="/images/posts/spring-cloud-circuit-breaker-degradation-engineering-knowledge-map.png" alt="Spring Cloud 熔断降级工程实践：状态机、Sentinel 规则与降级边界知识串联图" style="border-radius: 10px;" />

熔断是状态机，降级是兜底路径，两者凑齐才叫故障隔离。本文以 Sentinel 1.8 的熔断规则为基线，拆解雪崩的资源因果链、CLOSED/OPEN/HALF_OPEN 的状态语义、慢调用比例与异常比例的参数含义，并给出 Java 后端的规则落地、降级分级和踩坑清单。

## 一、先说结论：熔断和降级不是同一件事

面试里最常见的答法是“熔断就是降级的一种”，这个说法把两个不同层次的动作混成了一句口号。拆开看：

- **熔断（Circuit Breaking）**：一个带统计窗口的状态机，决定“这次调用还发不发出去”。它保护的是**调用方自己的线程、连接、内存**，不是去救下游。
- **降级（Fallback / Degradation）**：请求发不出去、或者发出去了但失败了，此时返回什么。它决定的是**响应的替代内容**。

两者是正交的：只有降级没有熔断，就是每次调用都等超时、再 catch 一把返回默认值——请求照样打向已经挂掉的下游，调用方线程照样被超时拖满，这不叫保护，叫“优雅地一起死”。只有熔断没有降级，就是熔断打开后直接把 `BlockException` 抛给用户，可用性并没有提升。

**真正的故障隔离 = 快速失败（熔断）+ 语义正确的替代（降级）+ 有限等待（超时）。** 三者缺一，链路里就还留着一条把线程拖死的路。

本文事实基线：Sentinel 官方文档「熔断降级」「注解埋点支持」两篇（该文档明确针对 **Sentinel 1.8.0 及以上**，1.8.0 对熔断降级做了重构）、Resilience4j 官方 CircuitBreaker 文档、Netflix Hystrix 仓库 README，核对日期 **2026-11-29**。Spring Cloud Alibaba 只描述稳定行为，不绑定具体 BOM 小版本；示例代码基于 Spring Boot 3 + Java 17 语法。

另外提醒一句：本文说的 Sentinel 是阿里的**流量治理组件**，和 Redis 的 Sentinel（哨兵，负责主从故障转移）是两个完全不同的东西，只是重名。

## 二、雪崩的因果链：不是“服务坏了”，是资源被拖住了

服务雪崩经常被描述成“一个服务挂了，调用它的服务也挂了”。这个描述漏掉了最关键的一环：**下游挂掉本身不会传染，被拖住的线程和连接才会传染。**

一条同步调用链上的典型恶化过程：

| 阶段 | 发生了什么 | 观测到的现象 |
| --- | --- | --- |
| 1、下游变慢 | 数据库慢查询、GC、下游自身排队，RT 从 50ms 涨到 3s | 下游 RT 曲线抬头，错误率还不高 |
| 2、调用方线程堆积 | 每次调用都要占住一个 Tomcat 工作线程 3 秒 | 线程池 active 打满，队列开始排队 |
| 3、排队放大延迟 | 排在队尾的请求要等前面 N 个请求，端到端 RT 指数上升 | 网关侧 P99 暴涨，前端开始超时 |
| 4、上游跟着堆 | 上游同样同步等待调用方，线程被同一条链占据 | 整条链路逐级不可用 |
| 5、恢复困难 | 下游恢复了，但积压的请求仍在排队，新请求继续超时 | 服务“看起来永远起不来” |

这条链上有三个放大器：

1. **同步阻塞调用**：调用方线程在等结果，等多久就占多久。
2. **没有超时或超时过长**：默认超时是 0（无限等）的客户端库并不少见，等于把线程永久借给下游。
3. **线程池共享**：一个慢接口和一堆快接口共用同一个 Tomcat 线程池，慢接口能把整个应用拖垮。

所以熔断的定位要摆正：**它是在第 2 阶段之前踩刹车，让调用方不再把新请求投进一个已知不可用的依赖里。** 熔断判断依据不是“下游活没活”，而是“我最近打过去的请求，成功率和耗时是否已经不像话”。

## 三、熔断器状态机：三个状态，四条边

所有主流实现（Sentinel、Resilience4j、Hystrix）都是同一套有限状态机，差别只在半开阶段的探测策略。

```mermaid
stateDiagram-v2
    [*] --> CLOSED
    CLOSED --> OPEN: 统计窗口内达到阈值
    OPEN --> HALF_OPEN: 熔断时长结束
    HALF_OPEN --> CLOSED: 探测请求成功
    HALF_OPEN --> OPEN: 探测失败或仍为慢调用
```

三个状态各自的行为：

| 状态 | 放不放请求 | 干什么 | 何时离开 |
| --- | --- | --- | --- |
| CLOSED（关闭） | 全放 | 正常调用，同时按统计窗口记录成功/失败/慢调用 | 达到阈值 → OPEN |
| OPEN（打开） | 全拒 | 直接抛 `BlockException`（Resilience4j 抛 `CallNotPermittedException`），不再访问下游 | 熔断时长 `timeWindow` 到期 → HALF_OPEN |
| HALF_OPEN（半开） | 只放探测流量 | 用一个（或一批）请求试水，判断下游是否恢复 | 探测成功 → CLOSED；失败 → OPEN，重新计时 |

半开阶段是各家实现差异最大的地方，也是面试的区分点：

- **Sentinel 1.8+**：熔断时长结束后进入 HALF_OPEN，**放行一个探测请求**。慢调用比例策略看这个请求的 RT 是否小于设定的慢调用临界 RT；异常比例/异常数策略看这个请求是否正常完成。成功即关闭熔断，失败立即重新打开。
- **Resilience4j**：HALF_OPEN 状态下放行 `permittedNumberOfCallsInHalfOpenState` 个请求（默认 10），等这批请求都完成后，再按失败率/慢调用率与阈值比较，决定回 CLOSED 还是 OPEN。它还额外提供 `DISABLED`、`FORCED_OPEN`、`METRICS_ONLY` 三个特殊状态，用于运维手动摘除或只观察不熔断。

这个差异有实际后果：Sentinel 的“一个探测请求”恢复更快但更激进，一次偶发超时就会重新熔断；Resilience4j 的“一批探测”判定更稳，但恢复慢一拍。**流量大、下游抖动频繁的场景，一批探测更不容易在 OPEN 和 HALF_OPEN 之间反复横跳。**

## 四、三种熔断策略与全部参数

Sentinel 1.8 起提供三种熔断策略，`DegradeRule` 的字段就这几个，没有更多隐藏开关：

| 字段 | 含义 | 默认值 |
| --- | --- | --- |
| `resource` | 资源名，规则作用对象 | 无（必填） |
| `grade` | 熔断策略：慢调用比例 / 异常比例 / 异常数 | 慢调用比例 |
| `count` | 慢调用比例模式下是**慢调用临界 RT（ms）**；异常比例/异常数模式下是**阈值**（比例 0.0~1.0 或异常个数） | 无 |
| `timeWindow` | 熔断时长，单位**秒** | 无（必填） |
| `minRequestAmount` | 触发熔断的最小请求数，不足该值即使比例超标也不熔断 | 5 |
| `statIntervalMs` | 统计窗口时长，单位**毫秒** | 1000 |
| `slowRatioThreshold` | 慢调用比例阈值，仅慢调用比例模式有效 | 无 |

三种策略的适用面：

| 策略 | 触发条件 | 适合什么下游 | 不适合什么 |
| --- | --- | --- | --- |
| 慢调用比例 | 窗口内请求数 ≥ `minRequestAmount`，且 RT > `count` 的请求占比 > `slowRatioThreshold` | 读接口、查询类依赖，劣化表现为“变慢”而不是报错 | 本身 RT 波动极大的批量接口 |
| 异常比例 | 窗口内请求数 ≥ `minRequestAmount`，且异常占比 > `count`（0.0~1.0） | 下游会明确抛错、返回 5xx 的调用 | 低流量接口（样本太少，比例失真） |
| 异常数 | 窗口内异常个数 > `count` | 低 QPS 但绝不能出错的写接口 | 高 QPS 接口（阈值不好定，容易一有抖动就熔断） |

这里必须纠正一个在中文博客里流传很广的说法：“Sentinel 的规则是 10 秒内失败率超过 50% 就熔断，然后每隔 5 秒重试一次”。这句话把三个独立参数揉成了一个不存在的内置节奏：

- **统计窗口**是 `statIntervalMs`，默认 **1000ms**，不是 10 秒；
- **最小请求数**默认 **5**，请求数不够时比例再高也不熔断；
- **熔断时长**是 `timeWindow`，单位是**秒**，由你显式配置，没有“固定 5 秒”这回事。

所谓“10 秒”“50%”只是控制台里常见的示例值，不是框架默认值。参数写错导致的线上事故，十有八九是把这三个数当成默认值用了。

还有一个容易踩的语义细节：**异常降级只统计业务异常，`BlockException` 本身不计入**。用原生 `SphU.entry` 埋点时，业务异常必须通过 `Tracer.trace(ex)` 记录才会进统计；用 `@SentinelResource` 注解或 Web 适配器时框架自动统计（注解方式自 1.4.0 起支持），但如果你自己 catch 掉了异常没往外抛，统计里就是“成功”。

## 五、落地：规则从哪来，代码怎么写

### 1、代码方式：直接装载规则

```java
import com.alibaba.csp.sentinel.slots.block.degrade.CircuitBreakerStrategy;
import com.alibaba.csp.sentinel.slots.block.degrade.DegradeRule;
import com.alibaba.csp.sentinel.slots.block.degrade.DegradeRuleManager;

import java.util.List;

/**
 * 熔断规则装载器：应用启动时把规则写入 Sentinel 内存。
 * 注意：loadRules 只影响当前进程内存，重启后规则消失，生产环境必须配合配置中心做持久化。
 */
public final class CircuitBreakerRuleInitializer {

    /** 库存查询：读接口，劣化形态是变慢，用慢调用比例 */
    private static final String RES_STOCK = "GET:/api/stock/{skuId}";

    /** 优惠券核销：写接口，劣化形态是报错，用异常比例 */
    private static final String RES_COUPON = "coupon-write-off";

    private CircuitBreakerRuleInitializer() {
    }

    /** 装载全部熔断规则，一般在 CommandLineRunner 或 @PostConstruct 中调用 */
    public static void load() {
        // 规则一：慢调用比例。RT 超过 800ms 记为慢调用；
        // 1 秒窗口内至少 20 个请求，且慢调用占比超过 50% 时熔断 10 秒
        DegradeRule slowRule = new DegradeRule(RES_STOCK)
                .setGrade(CircuitBreakerStrategy.SLOW_REQUEST_RATIO.getType())
                .setCount(800)             // 慢调用临界 RT，单位毫秒
                .setSlowRatioThreshold(0.5) // 慢调用比例阈值
                .setMinRequestAmount(20)    // 样本不足时不判定，避免低峰期误熔断
                .setStatIntervalMs(1000)    // 统计窗口，官方默认 1000ms
                .setTimeWindow(10);         // 熔断时长，单位秒

        // 规则二：异常比例。窗口内异常占比超过 60% 且请求数达到 10 时熔断 30 秒
        DegradeRule errorRatioRule = new DegradeRule(RES_COUPON)
                .setGrade(CircuitBreakerStrategy.ERROR_RATIO.getType())
                .setCount(0.6)            // 比例阈值，取值范围 0.0 ~ 1.0
                .setMinRequestAmount(10)
                .setStatIntervalMs(10000) // 写接口量小，窗口放宽到 10 秒
                .setTimeWindow(30);

        DegradeRuleManager.loadRules(List.of(slowRule, errorRatioRule));
    }
}
```

三个参数值得单独强调：

- `minRequestAmount` 不要设成 2、3。低峰期 3 个请求错 2 个就是 66% 异常率，规则会毫不犹豫地把一个健康的下游熔断。
- `statIntervalMs` 要与接口 QPS 匹配。QPS 是 5 的接口配 1000ms 窗口，永远凑不够样本；QPS 是 5000 的接口配 60 秒窗口，故障要一分钟后才被发现。
- `timeWindow` 太短会导致 OPEN → HALF_OPEN → OPEN 循环，流量被间歇性打向还没恢复的下游；太长则恢复后仍长时间拒绝服务。经验上从 10~30 秒起调，配合下游的实际恢复时间。

### 2、注解方式：`blockHandler` 与 `fallback` 的分工

```java
import com.alibaba.csp.sentinel.annotation.SentinelResource;
import com.alibaba.csp.sentinel.slots.block.BlockException;

@Service
public class StockQueryService {

    /**
     * 查询可售库存。
     * blockHandler 只处理 BlockException（限流、熔断、系统保护触发的拒绝）；
     * fallback 处理业务异常（下游超时、5xx、反序列化失败等）。
     * 两者同时配置时，被熔断只会进入 blockHandler，不会进入 fallback。
     */
    @SentinelResource(
            value = "stock-query",
            blockHandler = "queryBlocked",
            fallback = "queryFallback",
            // 参数校验异常属于调用方问题，不计入熔断统计，也不走降级
            exceptionsToIgnore = IllegalArgumentException.class)
    public StockView query(Long skuId) {
        return stockClient.get(skuId);
    }

    /**
     * 熔断兜底：返回本地缓存里的旧库存，并标记为降级数据，便于前端区分展示。
     * 签名要求：public、返回值一致、参数一致，最后多一个 BlockException。
     */
    public StockView queryBlocked(Long skuId, BlockException ex) {
        StockView cached = localCache.getIfPresent(skuId);
        if (cached != null) {
            return cached.markDegraded(); // 标记降级，避免被误当作实时库存
        }
        return StockView.unknown(skuId);  // 返回“库存未知”，绝不返回 null
    }

    /**
     * 业务异常兜底：同上，但接收的是 Throwable。
     * 这里只做兜底，不要再调用同一个不稳定的下游，否则等于绕过熔断。
     */
    public StockView queryFallback(Long skuId, Throwable t) {
        log.warn("库存查询降级, skuId={}", skuId, t);
        return StockView.unknown(skuId);
    }
}
```

注解方式的几个硬性约束（官方文档明确写了，踩过的人不少）：

1. **不支持 private 方法**，也不支持同类内部自调用——AOP 代理不到。
2. `blockHandler` 必须是 `public`，返回值与原方法一致，参数列表与原方法一致并**在最后多加一个 `BlockException`**；想放到其他类里必须用 `blockHandlerClass` 指定，且方法必须是 `static`。
3. `fallback` 返回值一致，参数一致或**多一个 `Throwable`**；跨类同样要 `fallbackClass` + `static`。
4. 用 Spring AOP 时，需要把 `SentinelResourceAspect` 注册成 Bean，否则注解完全不生效（这是一个“配置漏了但没有任何报错”的典型坑）。
5. `blockHandler`、`fallback`、`defaultFallback` 都不配时，被熔断的 `BlockException` 会**直接抛给上层**，最后往往变成一个 500。

### 3、规则别只活在内存里

`DegradeRuleManager.loadRules()` 写的是进程内存。滚动发布一次，全部规则回到“零规则”状态——熔断能力静默消失，而且没有任何告警。生产环境的正确姿势是**推模式**：控制台改规则 → 写入 Nacos 等配置中心 → 客户端监听变更并刷新本地规则缓存，应用重启后自动拉取。拉模式（客户端定时轮询控制台）只适合本地验证。

## 六、降级的五种形态与业务分级

降级不是“catch 住返回 null”。按替代语义，工程上常见五种形态，代价和风险完全不同：

| 形态 | 做法 | 适用 | 风险 |
| --- | --- | --- | --- |
| 兜底值 | 返回默认值、空集合、静态文案 | 推荐位、排行榜、标签 | 用户看到的是“假数据”，必须能区分 |
| 缓存旧值 | 读本地/Redis 里的上一次快照 | 商品详情、配置、价格展示 | 数据可能过期，金额类要谨慎 |
| 异步补偿 | 先接受请求，落库/入队，后置处理 | 积分、通知、日志、非实时统计 | 最终一致性，需要补偿与对账 |
| 排队削峰 | 进队列等待，而不是立即失败 | 秒杀下单、报表导出 | 队列本身会堆积，需要背压和超时 |
| 快速失败 | 明确返回“服务繁忙”，不伪装成功 | 支付、扣库存、强一致写操作 | 体验下降，但语义正确 |

业务分级比技术选型更重要：

- **强依赖不降级**：下单扣库存、支付、账务记账。这些环节降级等于制造脏数据，正确做法是快速失败 + 事务回滚，让用户重试。
- **弱依赖可降级**：推荐、评价、积分、物流轨迹、优惠券展示。降级后主流程仍可完成。
- **介于两者之间**：价格、库存这类“影响决策”的字段，可以降级为“暂不可用”，但**不能降级为 0 或 null**——前端把 0 元当成真实价格，比报错严重得多。

一条底线：**降级方法里不要再调用同一个不稳定的依赖**。见过最典型的错误写法是 fallback 里“再查一次数据库兜底”，结果是熔断形同虚设，数据库仍在被锤。

## 七、限流、熔断、隔离、超时的分工

这四个词经常被并列成“高可用四件套”，但它们的保护对象和作用位置完全不同：

| 手段 | 作用位置 | 保护谁 | 触发依据 |
| --- | --- | --- | --- |
| 超时 | 每次调用 | 调用方线程 | 单次耗时 |
| 熔断 | 出口（调用下游） | 调用方资源，间接保护下游 | 统计窗口内的失败率/慢调用率 |
| 限流 | 入口（接收请求） | 自己 | QPS、并发线程数 |
| 隔离（舱壁） | 资源池划分 | 不同依赖互不影响 | 池容量 |

几个结论：

- **超时是第一道，熔断是第二道。** 没有合理超时，熔断的慢调用统计永远等不到结果，规则根本触发不了；反过来，超时不能替代熔断，因为它每次都还要真打一次下游。
- **熔断阈值必须大于超时时间。** 如果客户端超时是 3 秒，慢调用临界 RT 却设成 500ms，那所有请求在超时前就已经被判为慢调用，规则会在正常波动下频繁误触发。
- **限流保护自己，熔断保护自己不被下游拖死，隔离保证一个坏依赖不会吃掉全部线程。** Sentinel 的“线程数”流控模式本质上就是一种轻量隔离；Hystrix 的线程池隔离更彻底，但每个依赖一个线程池的上下文切换成本、线程数规划成本都不低，这也是它退场的原因之一。

## 八、踩坑清单

1. **规则不持久化**：只在启动类里 `loadRules`，发布即失忆。
2. **fallback 返回 null**：上游 `Objects.requireNonNull` 或拆箱直接 NPE，故障从“依赖不可用”升级成“调用方崩溃”。
3. **业务校验异常计入熔断**：用户传错参数占比一高，下游明明健康却被熔断。用 `exceptionsToIgnore` 排除。
4. **`minRequestAmount` 太小**：低峰期两三个请求就能触发熔断，监控上表现为“随机抖动”。
5. **熔断粒度太粗**：整个 Controller 用一个资源名，一个冷门接口出问题把整个页面的接口全熔了。资源名应细化到“接口 + 关键下游调用”。
6. **降级逻辑本身很慢**：fallback 里查库、调另一个远程服务，降级变成二次故障。
7. **半开探测遭遇流量洪峰**：刚放行探测就被压垮，直接回到 OPEN，形成长时间不可用。恢复期应配合入口限流，只放小流量。
8. **没有 BlockException 日志**：线上只看到 500，看不到“被熔断”这条关键事实，排查方向全错。

## 九、可观测性：让熔断这件事被看见

熔断是“系统主动降低服务质量”的动作，它必须可观测，否则就是黑箱。最低要求三件事：

**状态变更事件。** Sentinel 支持监听熔断器状态变换，能在 OPEN 的瞬间拿到触发值：

```java
import com.alibaba.csp.sentinel.util.TimeUtil;
import com.alibaba.csp.sentinel.slots.block.degrade.circuitbreaker.EventObserverRegistry;
import com.alibaba.csp.sentinel.slots.block.degrade.CircuitBreaker.State;

// 注册一次即可，通常在应用启动后执行
EventObserverRegistry.getInstance().addStateChangeObserver("cb-metrics",
        (prevState, newState, rule, snapshotValue) -> {
            if (newState == State.OPEN) {
                // snapshotValue 是触发熔断时的实际指标值（慢调用比例或异常比例）
                log.error("熔断打开 resource={} 触发值={} 时间={}",
                        rule.getResource(), snapshotValue, TimeUtil.currentTimeMillis());
                metrics.counter("circuit.open", "resource", rule.getResource()).increment();
            } else {
                log.warn("熔断状态变更 {} -> {} resource={}", prevState, newState, rule.getResource());
            }
        });
```

**指标与告警。** 至少采集四个：被拒绝请求数（block QPS）、熔断打开次数与持续时长、降级命中率、下游 RT 分位数。告警不要只报“错误率高”，要单独报“熔断打开”——它比错误率更早、更准确地说明依赖已经不可用。

**链路追踪串起来。** 把 `resource` 名、降级标记、TraceId 一起打进日志，才能在一条慢链路上直接看出“这一跳是等了 3 秒，还是被熔断立即返回”。

## 十、选型：Sentinel、Resilience4j、Hystrix

| 维度 | Sentinel | Resilience4j | Hystrix |
| --- | --- | --- | --- |
| 维护状态 | 活跃 | 活跃 | **维护模式，最终版本 1.5.18** |
| 能力范围 | 流控、熔断、系统自适应保护、热点参数、授权 | 熔断、限流、重试、舱壁、超时（模块化组合） | 熔断、线程池隔离、降级 |
| 动态规则 | 控制台 + 推/拉模式配置中心 | 配置驱动，需自行接配置中心 | 需自行接 Archaius |
| Spring 集成 | Spring Cloud Alibaba 原生适配 | Spring Cloud CircuitBreaker 官方实现之一 | 已从 Spring Cloud 主线移除 |
| 半开策略 | 放一个探测请求 | 放一批（默认 10 个） | 放一个请求 |

结论很直接：

- 国内 Spring Cloud Alibaba 体系、需要控制台动态改规则、需要热点参数限流，用 **Sentinel**；
- 原生 Spring Cloud（尤其 WebFlux/函数式）、偏好轻量函数组合、需要 Retry/Bulkhead 一起用，用 **Resilience4j**；
- **Hystrix 只做存量维护**。Netflix 官方 README 明确写着“不再积极开发，处于维护模式”，并建议新项目使用 Resilience4j。新项目再用 Hystrix，属于给自己挖迁移债。

## 十一、常见追问

**Q1：熔断和降级到底谁包含谁？**
互不包含。熔断是“发不发请求”的决策，降级是“发不出去时返回什么”。熔断通常需要降级来兜底响应，降级也不一定由熔断触发（超时、异常都能触发降级）。

**Q2：熔断阈值怎么定？**
从历史监控取值，不要拍脑袋：慢调用临界 RT 取下游 P99 的 1.5~2 倍，且**必须小于客户端超时**；异常比例阈值从 50% 起调；`minRequestAmount` 取“统计窗口内正常 QPS 的 10% 左右”，保证低峰期不误判。

**Q3：熔断打开后，那些请求去哪了？**
三条路：快速失败（抛业务异常/返回错误码）、走降级（返回兜底数据）、进队列延迟处理。**写操作只能用第一条**，其余两条会破坏一致性。

**Q4：为什么 Sentinel 半开只放一个请求？**
为了让恢复判定尽可能快、且不给刚恢复的下游增加压力。代价是单点样本，一次偶发超时就会重新熔断。抖动大的依赖可以靠调大 `timeWindow`、或用 Resilience4j 的一批探测来换稳定性。

**Q5：有熔断还需要重试吗？**
需要，但顺序是“熔断判断 → 重试 → 降级”，且只对幂等调用重试。对非幂等写接口重试，等于自己制造重复扣款。

**Q6：熔断能防止数据不一致吗？**
不能。熔断只解决可用性传播问题。写链路被熔断后，事务边界、补偿、对账仍要单独设计——这也是为什么强依赖环节“宁可失败，不要降级”。

## 十二、最佳实践清单

1. 每个出口调用都要有超时，且超时时间 > 熔断慢调用临界 RT。
2. 资源名细化到“接口 + 下游”，不要整包一个名字。
3. 规则推模式持久化，发布前后各校验一次线上规则是否生效。
4. 强依赖不降级，弱依赖必须降级，降级返回语义明确的值（空集合/未知态，而不是 null）。
5. 业务校验异常排除在熔断统计之外。
6. 降级方法自身要快、要无远程调用、要打点。
7. 熔断状态变更必须告警，且与错误率告警分开。
8. 恢复期配合入口限流做小流量探测，别让洪峰直接把刚恢复的下游再压垮。

## 总结

熔断降级这件事，技术实现只有几百行，难的是三处判断：**阈值跟谁对齐**（超时、P99、QPS）、**降级给什么语义**（假数据、旧数据、还是明确的失败）、**哪些业务允许降级**（强一致写操作永远不允许）。把这三件事想清楚，Sentinel 还是 Resilience4j 只是接线问题；想不清楚，规则配得再漂亮，也只是在故障来临时把一个 500 换成了另一个更难排查的 500。

一句话收尾：**熔断是为了让调用方活着，降级是为了让调用方活得体面，而超时是这一切的前提。**

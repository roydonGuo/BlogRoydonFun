---
title: Spring Cloud 负载均衡工程实践：Ribbon 七种策略、LoadBalancer 供给链与自定义路由
date: 2026-12-16
category: 后端开发
cover: /covers/backend.svg
tags: [spring-cloud, loadbalancer, ribbon, 负载均衡, 服务发现]
excerpt: "负载均衡不是把请求平均发出去，而是每调用一次就从实例列表里选一个能用的实例。Ribbon 的七种策略、Spring Cloud LoadBalancer 的 ReactiveLoadBalancer 与 ServiceInstanceListSupplier 供给链、缓存与重试边界、灰度与同区域路由，最终都必须落回同一条调用链路。"
---

# Spring Cloud 负载均衡工程实践：Ribbon 七种策略、LoadBalancer 供给链与自定义路由

<img src="/images/posts/spring-cloud-load-balancer-strategies-engineering-knowledge-map.png" alt="Spring Cloud 负载均衡工程实践：Ribbon 七种策略、LoadBalancer 供给链与自定义路由知识串联图" style="border-radius: 10px;" />

负载均衡不是把请求平均发出去，而是每调用一次就从实例列表里选一个能用的实例。Ribbon 的七种策略、Spring Cloud LoadBalancer 的 ReactiveLoadBalancer 与 ServiceInstanceListSupplier 供给链、缓存与重试边界、灰度与同区域路由，最终都必须落回同一条调用链路。

> 本文基线：Spring Cloud Commons **5.0.x** 官方参考文档（Spring Cloud LoadBalancer 章节与 Common Abstractions 的 Retrying Failed Requests 章节），Ribbon 部分作为历史对照基于 Spring Cloud Netflix **3.1.x** 与 Netflix Ribbon 通用规则说明；**事实核对日期 2026-12-16**。Spring Cloud 2020.0 已移除 Ribbon、Hystrix、Zuul 等模块（Spring Cloud Release Notes），新项目不应再引入 `spring-cloud-starter-netflix-ribbon`。配置项与版本支持请在落地前对照你所在项目的官方文档复核。

## 一、先说结论：客户端负载均衡只做三件事

微服务里的"负载均衡"经常被说得像接入层的事，但 Java 服务内部真正遇到的是另一件事：`http://inventory-service/api/stock` 这个 URL 里根本没有 IP 和端口，它们从哪里来、怎么选、选完怎么发？

以 Spring Cloud LoadBalancer 为例，客户端负载均衡可以拆成三段：

1. **实例从哪来**——`ServiceInstanceListSupplier` 负责提供候选实例列表，通常基于注册中心（Nacos、Eureka、Consul 等）的 `DiscoveryClient`。
2. **选哪一个**——`ReactiveLoadBalancer<ServiceInstance>` 负责根据算法返回一个实例，默认 `RoundRobinLoadBalancer`。
3. **选完怎么发**——`@LoadBalanced` 的 `RestTemplate`、`RestClient`、`WebClient`（或 Feign）负责把服务名替换成选中的 `host:port` 再发出请求，并与重试、生命周期回调协作。

**核心结论：把"供给列表"和"选择算法"分开，才能解释为什么加了缓存、健康检查、同区域偏好之后，实际表现和教科书里的"轮询"不一样。**

服务端负载均衡与客户端负载均衡的差异先摆清楚：

| 维度 | 服务端负载均衡 | 客户端负载均衡 |
| --- | --- | --- |
| 代表组件 | Nginx、LVS、云负载均衡、Spring Cloud Gateway | Ribbon（历史）、Spring Cloud LoadBalancer、Dubbo 内置 LB |
| 决策位置 | 流量先到集中代理，由代理转发 | 调用方进程内直接选择目标实例 |
| 额外网络跳数 | 多一跳（或依赖转发模式） | 无额外跳数 |
| 实例视图 | 代理层看到全部后端 | 每个调用方持有自己的实例缓存，可能短暂不一致 |
| 算法灵活性 | 受代理能力限制 | 可实现业务感知算法（版本、单元、粘性） |
| 运维复杂度 | 集中治理、统一变更 | 需在应用内做缓存、重试、可观测 |

实际系统往往两者叠加：南北向流量走网关或云 LB，东西向服务调用走客户端负载均衡。两边都会重试、都会缓存实例，如果都不设上限，故障时会出现"每层都重试一次"的放大效应。

## 二、完整分类：负载均衡算法的两条轴

理解各框架的策略前，先建立完整坐标系，避免把某一个库的实现当成全貌。

### 1. 按决策位置分类

- **服务端（集中式）负载均衡**：DNS 轮询、四层转发（LVS）、七层代理（Nginx、Envoy、云 LB）、服务网格 Sidecar、API 网关。调用方不需要感知实例列表。
- **客户端（进程内）负载均衡**：Ribbon、Spring Cloud LoadBalancer、Dubbo 的 `LoadBalance` 扩展、gRPC 的客户端 LB 策略。调用方从注册中心或配置拿到实例列表并自行选择。

### 2. 按算法家族分类

| 算法家族 | 典型策略 | 依赖的运行时信息 | 主要风险 |
| --- | --- | --- | --- |
| 无状态轮转 | 轮询、加权轮询、随机、加权随机 | 实例列表与静态权重 | 不感知实例真实负载 |
| 哈希与亲和 | 一致性哈希、IP Hash、参数 Hash | 请求特征 + 实例拓扑 | 热点、扩缩容时重分布 |
| 动态负载 | 最少连接数、加权响应时间、最短响应时间 | 调用方或代理侧统计（连接数、延迟） | 统计滞后、冷启动失真 |
| 可用性感知 | 故障剔除、连续失败熔断、重试切换 | 失败计数、熔断状态 | 误判抖动实例、重试风暴 |
| 拓扑感知 | 同可用区（Zone）优先、同地域、同机架、单元化 | 实例元数据、部署拓扑 | 配置缺失时退化为跨区调用 |
| 会话与状态粘性 | 同实例偏好、Cookie 粘性、子集划分 | 上次选择结果、请求上下文 | 实例摘除时仍被粘住、负载倾斜 |
| 业务语义路由 | 灰度版本、标签路由、Hint 路由、API 版本 | 请求头、实例元数据 | 匹配不到时的回退策略必须明确 |

对照来看：Ribbon 的七种规则覆盖了前五个家族中的经典实现；Spring Cloud LoadBalancer 用"供给链 + 一个 LB 接口"的方式重新组合，把缓存、区域、健康检查、粘性会话、子集、版本路由拆成可插拔的 `ServiceInstanceListSupplier`。

## 三、Ribbon 时代：七种内置策略逐个拆

Ribbon 的核心抽象是 `IRule`，典型方法为 `choose(Object key)` 与 `initWithNiwsConfig(IClientConfig clientConfig)`，通常继承 `AbstractLoadBalancerRule` 或 `ClientConfigEnabledRoundRobinRule`。Spring Cloud Netflix 在 Ribbon 之上提供了 `@RibbonClient`、`ribbon.*` 配置，并默认使用 `ZoneAvoidanceRule`。

内置的七种可用规则如下。注意 `ClientConfigEnabledRoundRobinRule` 和 `PredicateBasedRule` 是抽象基类/复用基类，方便子类兜底回轮询，不计入这七种具体策略。

| 序号 | 规则类 | 策略语义 | 关键依赖 | 适用与风险 |
| --- | --- | --- | --- | --- |
| 1 | `RoundRobinRule` | 线性轮询，按顺序遍历实例列表 | 实例列表顺序 | 实现最简单、无状态；默认的兜底规则 |
| 2 | `RandomRule` | 在可用实例中随机选择 | 随机数 | 无需维护游标；实例少时分布不均匀 |
| 3 | `RetryRule` | 先用内部轮询规则选择，在指定时间内失败可重试换实例 | 内部 `IRule` + 重试窗口 | 只能缓解"选到不可用实例"，不代替业务重试与幂等 |
| 4 | `WeightedResponseTimeRule` | 按平均响应时间分配权重，响应越快权重越大；统计不足时回退轮询 | 实例平均响应时间统计 | 对慢实例友好；依赖调用方本地统计，流量低时样本不足 |
| 5 | `BestAvailableRule` | 跳过处于熔断/故障状态的实例，选择并发请求数最小的实例 | 每个实例的活跃请求数统计 | 适合连接数差异大的场景；统计不全时要注意回退逻辑 |
| 6 | `AvailabilityFilteringRule` | 先过滤连接失败被熔断的实例和高并发实例，再对剩余实例轮询 | 连续连接失败次数、活跃连接数阈值 | 可用性优先；误判会把健康实例暂时摘掉 |
| 7 | `ZoneAvoidanceRule` | 综合评估实例所在 Zone 的健康度与实例可用性，优先过滤问题区域和故障实例 | Zone 级统计 + 实例级统计 | Spring Cloud Netflix Ribbon 默认策略；无 Zone 信息时表现接近轮询 |

### 这七种策略怎么理解得更具体

- **`RoundRobinRule` / `RandomRule`**：不读运行时负载，只是列表上的数学选择。它们假设实例同构、健康，真正解决故障要靠 `ServerList` 刷新与调用方故障剔除。
- **`RetryRule`**：名字容易和 Spring Retry 混淆。它是在 Ribbon 的选实例层面，在 `maxRetryMillis` 窗口内反复 `choose`，而不是重新发送 HTTP 请求。
- **`WeightedResponseTimeRule`**：权重来自调用方自己观测到的响应时间，某个实例刚启动或流量还没打过去时统计不可靠，会先用轮询累积样本。
- **`BestAvailableRule` / `AvailabilityFilteringRule`**：一个侧重并发请求数最小，一个侧重过滤故障与高并发实例。两者都依赖 `LoadBalancerStats` 的统计质量，默认阈值不清楚时不要盲目调参。
- **`ZoneAvoidanceRule`**：结合 Zone 健康状况与实例状态做双重过滤，是"同区域优先 + 故障规避"的集中体现，也解释了为什么多机房部署时 Ribbon 更偏向本区域实例。

### 自定义 IRule（历史写法）

```java
import com.netflix.loadbalancer.IRule;
import com.netflix.loadbalancer.RoundRobinRule;
import org.springframework.context.annotation.Bean;

/**
 * 某个服务的 Ribbon 自定义配置类。
 * 注意：该类不要加 @Configuration，也不要被主应用 @ComponentScan 扫描到，
 * 否则其中的 IRule 会变成全局 Bean，影响其他客户端。
 */
public class InventoryRibbonConfiguration {

    /**
     * 覆盖当前客户端的负载均衡规则。
     * 注入 IRule 类型的 Bean 是 Ribbon 识别的自定义规则方式。
     */
    @Bean
    public IRule inventoryRule() {
        // 更换策略只需要替换为 RandomRule、RetryRule 等实现
        return new RoundRobinRule();
    }
}
```

全局设置则是在被组件扫描到的配置类中声明 `IRule` Bean；也可以不走代码，用属性指定每个客户端的规则类：

```yaml
inventory-service:
  ribbon:
    # 按客户端指定 IRule 实现类，效果等价于在配置类中注入同名规则
    NFLoadBalancerRuleClassName: com.netflix.loadbalancer.RandomRule
```

Ribbon 的这套写法已经退出 Spring Cloud 主线：Spring Cloud 2020.0 的 Release Notes 明确列出了被移除的 `spring-cloud-netflix-ribbon`、Hystrix、Zuul 等模块。维护老项目时理解它有价值，新项目直接使用 Spring Cloud LoadBalancer。

## 四、Spring Cloud LoadBalancer：接口契约与供给链

Spring Cloud LoadBalancer 的抽象比 Ribbon 少而清晰：

- `ReactiveLoadBalancer<ServiceInstance>`：核心选择接口，`choose(Request request)` 返回 `Mono<Response<ServiceInstance>>`。框架默认提供 `RoundRobinLoadBalancer` 与 `RandomLoadBalancer`。
- `ServiceInstanceListSupplier`：实例列表供给接口。通过 `ServiceInstanceListSupplier.builder()` 链式组合缓存、区域偏好、健康检查、权重、粘性会话等能力。
- 集成层：`@LoadBalanced` 配合 `RestTemplate`、`RestClient`（阻塞式，经 `BlockingLoadBalancerClient`）以及 `WebClient`（响应式，经 `ReactorLoadBalancerExchangeFilterFunction`）。

一个最小可用示例：

```java
import org.springframework.cloud.client.loadbalancer.LoadBalanced;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.client.RestClient;

@Configuration
public class LoadBalancedClientConfiguration {

    /**
     * 带 @LoadBalanced 的 RestClient.Builder 会被负载均衡拦截器处理，
     * 请求地址中写服务名（如 http://inventory-service/...）即可自动选实例。
     */
    @Bean
    @LoadBalanced
    public RestClient.Builder loadBalancedRestClientBuilder() {
        return RestClient.builder();
    }
}
```

切换算法或注入自定义能力，通过 `@LoadBalancerClient` / `@LoadBalancerClients` 指定"服务级配置类"：

```java
import org.springframework.cloud.loadbalancer.core.RandomLoadBalancer;
import org.springframework.cloud.loadbalancer.core.ReactorLoadBalancer;
import org.springframework.cloud.loadbalancer.support.LoadBalancerClientFactory;
import org.springframework.context.annotation.Bean;
import org.springframework.core.env.Environment;
import org.springframework.cloud.client.ServiceInstance;

/**
 * 把 inventory-service 切换为随机算法。
 * 作为 @LoadBalancerClient 的 configuration 参数传入时，该类不要加 @Configuration，
 * 也不要放在主应用组件扫描范围内，避免变成所有客户端共享的全局配置。
 */
public class RandomLoadBalancerConfiguration {

    @Bean
    public ReactorLoadBalancer<ServiceInstance> randomLoadBalancer(
            Environment environment,
            LoadBalancerClientFactory loadBalancerClientFactory) {
        // 当前配置所属的服务名由 LoadBalancerClientFactory.PROPERTY_NAME 注入到子上下文环境中
        String name = environment.getProperty(LoadBalancerClientFactory.PROPERTY_NAME);
        return new RandomLoadBalancer(
                loadBalancerClientFactory.getLazyProvider(name, ServiceInstanceListSupplier.class),
                name);
    }
}
```

在启动类或配置类上绑定：

```java
import org.springframework.cloud.loadbalancer.annotation.LoadBalancerClient;

@LoadBalancerClient(name = "inventory-service", configuration = RandomLoadBalancerConfiguration.class)
public class InventoryClientBootstrap {
}
```

每个服务 ID 在 LoadBalancer 内部有独立子上下文，默认首次调用时才初始化。如果不想让第一笔业务请求承担初始化开销，可显式预热：

```yaml
spring:
  cloud:
    loadbalancer:
      eager-load:
        # 启动阶段就初始化这些客户端的负载均衡子上下文
        clients:
          - inventory-service
          - member-service
```

### 完整列举：官方预定义配置值（`spring.cloud.loadbalancer.configurations`）

除了直接写配置类，Spring Cloud LoadBalancer 内置了七个预定义配置值，配置后自动装配对应的 `ServiceInstanceListSupplier`：

| 配置值 | 对应实现 | 解决什么问题 | 使用要点 |
| --- | --- | --- | --- |
| `weighted` | `WeightedServiceInstanceListSupplier` | 按权重分流 | 默认读取实例 `metadata` 中的 `weight` 键，缺省权重为 1；可自定义 `WeightFunction` |
| `zone-preference` | `ZonePreferenceServiceInstanceListSupplier` | 同区域优先 | 使用 `spring.cloud.loadbalancer.zone` 或发现客户端的 zone 元数据；无匹配时退回全部实例 |
| `health-check` | `HealthCheckServiceInstanceListSupplier` | 主动探测实例存活 | 定期访问健康检查路径，默认 `/actuator/health`；提供方需要可用的健康端点 |
| `same-instance-preference` | `SameInstancePreferenceServiceInstanceListSupplier` | 优先复用上次选中的实例 | 适合需要尽量保持实例稳定的调用；实例不可用时再切换 |
| `request-based-sticky-session` | `RequestBasedStickySessionServiceInstanceListSupplier` | 基于 Cookie 的会话粘性 | 读取请求中的 `instanceId` Cookie，默认 Cookie 名 `sc-lb-instance-id`，目前主要支持 `WebClient` 场景 |
| `subset` | `SubsetServiceInstanceListSupplier` | 把大集群切成固定子集 | 通过 `spring.cloud.loadbalancer.subset.size` 控制子集大小，默认 100，避免实例很多时客户端连接数膨胀 |
| `api-version` | `BlockingApiVersionServiceInstanceListSupplier` / `ReactiveApiVersionServiceInstanceListSupplier` | 按 API 版本选实例 | 匹配实例 metadata 的 `API_VERSION` 键，匹配不到时返回空列表，可配置回退到全部实例 |

另外两类能力不通过 `configurations` 值切换，而是需要自定义 supplier 链：

- **Hint 路由**：`HintBasedServiceInstanceListSupplier` 从请求头 `X-SC-LB-Hint`（可由 `spring.cloud.loadbalancer.hint-header-name` 改名）或 `spring.cloud.loadbalancer.hint.default`、`spring.cloud.loadbalancer.hint.<SERVICE_ID>` 读取 hint，与实例 metadata 中的 `hint` 键匹配；没有匹配实例时返回全部实例。
- **缓存**：`CachingServiceInstanceListSupplier` 是供给链上的包装层，不是算法。类路径存在 Caffeine 时使用 Caffeine 实现，否则使用自带的 `DefaultLoadBalancerCache`。

### 缓存必须单独讲清楚

默认基础实现每次选实例都会通过 `DiscoveryClient` 拉取实例列表；生产上应该使用缓存版本：

| 属性 | 默认值 | 含义 |
| --- | --- | --- |
| `spring.cloud.loadbalancer.cache.enabled` | `true` | 是否启用负载均衡缓存 |
| `spring.cloud.loadbalancer.cache.ttl` | `35s` | 条目写入后的过期时间 |
| `spring.cloud.loadbalancer.cache.capacity` | `256` | 缓存初始容量 |
| `spring.cloud.loadbalancer.cache.caffeine.spec` | 无 | 自定义 Caffeine 规格；设置后会覆盖 ttl、capacity 等通用缓存配置 |

两个常见错误：

1. **双重缓存**：如果 `DiscoveryClient` 本身已经缓存实例（例如 `EurekaDiscoveryClient`），再叠加 LoadBalancer 缓存会让摘除实例的生效时间变成两段 TTL 叠加，应禁用其中一层。
2. **缓存放错位置**：在自定义 `ServiceInstanceListSupplier` 链时，`CachingServiceInstanceListSupplier` 必须紧跟在网络获取实例的 supplier 之后、其他过滤 supplier 之前，否则会被过滤结果或权重逻辑干扰。

## 五、工程示例：按区域优先 + 灰度版本的客户端负载均衡

假设订单服务要通过 `@LoadBalanced RestClient` 调用库存服务 `inventory-service`，需求是：

- 正常实例按配置走缓存 + 同区域优先；
- 灰度请求根据 `version` 元数据路由到灰度实例，灰度实例不可用时回退到全量实例；
- 开启有限重试，但只对 GET 等幂等请求生效；
- 采集 Micrometer 指标观察成功、失败、丢弃请求。

### 1. 依赖与基础配置

```xml
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-loadbalancer</artifactId>
</dependency>
<!-- 开启阻塞式重试需要 Spring Retry；不需要重试时可不引入 -->
<dependency>
    <groupId>org.springframework.retry</groupId>
    <artifactId>spring-retry</artifactId>
</dependency>
```

```yaml
spring:
  cloud:
    loadbalancer:
      # 每个客户端的负载均衡配置；default 对全部客户端生效，也可换成具体服务名
      clients:
        default:
          cache:
            enabled: true
            ttl: 10s
          health-check:
            # 主动健康检查的间隔与默认检查路径
            interval: 10s
            path:
              default: /actuator/health
          retry:
            enabled: true
            # 同一个实例上额外重试的次数（不含首次调用）
            max-retries-on-same-service-instance: 0
            # 切换到下一个实例重试的次数
            max-retries-on-next-service-instance: 1
            # 默认只对 GET 等方法重试；打开后 POST 等也会重试，必须确认接口幂等
            retry-on-all-operations: false
            retryable-status-codes:
              - 502
              - 503
              - 504
          # 预定义配置值，这里启用同区域优先
          configurations: zone-preference
      # 全局统计指标；需要类路径存在 MeterRegistry（如 Actuator）
      stats:
        micrometer:
          enabled: true
```

> 提示：`spring.cloud.loadbalancer.configurations` 带有 `spring.cloud.loadbalancer.clients.<clientId>` 前缀时是按客户端生效，直接写在顶层时会对未单独配置的客户端生效。实际项目中建议把它放进 `clients.inventory-service` 下，避免误伤其他服务。

### 2. 自定义灰度过滤 supplier

```java
import org.springframework.cloud.client.ServiceInstance;
import org.springframework.cloud.loadbalancer.core.DelegatingServiceInstanceListSupplier;
import org.springframework.cloud.loadbalancer.core.ServiceInstanceListSupplier;
import reactor.core.publisher.Flux;

import java.util.List;
import java.util.Objects;

/**
 * 按实例 metadata 中的 version 字段过滤实例的供给器。
 * 灰度实例存在时只返回灰度实例，灰度实例不存在或为空时回退到全量实例，
 * 这样低峰期缩容掉灰度实例后不会让调用方直接失败。
 */
public class VersionFilterServiceInstanceListSupplier extends DelegatingServiceInstanceListSupplier {

    /** 目标版本号，例如 canary 或 stable */
    private final String targetVersion;

    public VersionFilterServiceInstanceListSupplier(ServiceInstanceListSupplier delegate, String targetVersion) {
        super(delegate);
        this.targetVersion = targetVersion;
    }

    /**
     * 不带请求上下文时直接透传委托方结果，保持与框架缓存层的接口约定。
     */
    @Override
    public Flux<List<ServiceInstance>> get() {
        return delegate.get();
    }

    /**
     * 带请求上下文时在委托结果上做版本过滤。
     * 注意：过滤必须建立在委托方返回的列表上，不能绕开缓存直接查注册中心。
     */
    @Override
    public Flux<List<ServiceInstance>> get(Request request) {
        return delegate.get(request).map(this::filterByVersion);
    }

    /**
     * 按 metadata 中的 version 字段筛选实例，无匹配时回退到原始列表。
     */
    private List<ServiceInstance> filterByVersion(List<ServiceInstance> instances) {
        List<ServiceInstance> matched = instances.stream()
                .filter(instance -> Objects.equals(
                        targetVersion,
                        instance.getMetadata().get("version")))
                .toList();
        return matched.isEmpty() ? instances : matched;
    }

    @Override
    public String getServiceId() {
        return delegate.getServiceId();
    }
}
```

### 3. 服务级配置类与启动绑定

```java
import org.springframework.cloud.loadbalancer.core.ServiceInstanceListSupplier;
import org.springframework.context.ConfigurableApplicationContext;
import org.springframework.context.annotation.Bean;
import org.springframework.core.env.Environment;

/**
 * inventory-service 的专用负载均衡配置。
 * 该类不要加 @Configuration，也不要放在主应用的组件扫描路径内，
 * 否则会被当成全局配置类，导致其他客户端也使用灰度过滤逻辑。
 */
public class InventoryLoadBalancerConfiguration {

    @Bean
    public ServiceInstanceListSupplier versionAwareSupplier(
            ConfigurableApplicationContext context,
            Environment environment) {
        // 在框架默认供给链之上包一层版本过滤；基础链保留发现客户端与缓存能力
        ServiceInstanceListSupplier base = ServiceInstanceListSupplier.builder()
                .withDiscoveryClient()
                .withCaching()
                .build(context);
        // 灰度目标版本可来自配置项，未配置时默认使用 stable
        String targetVersion = environment.getProperty("inventory.canary.version", "stable");
        return new VersionFilterServiceInstanceListSupplier(base, targetVersion);
    }
}
```

```java
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cloud.loadbalancer.annotation.LoadBalancerClient;

/**
 * 只在 inventory-service 这个客户端上应用自定义 LoadBalancer 配置。
 * 如果需要对多个客户端复用同一配置，可改用 @LoadBalancerClients 或 defaultConfiguration。
 * 启动类本身可以同时挂主配置注解与客户端级负载均衡配置。
 */
@SpringBootApplication
@LoadBalancerClient(name = "inventory-service", configuration = InventoryLoadBalancerConfiguration.class)
public class OrderServiceApplication {
    public static void main(String[] args) {
        org.springframework.boot.SpringApplication.run(OrderServiceApplication.class, args);
    }
}
```

### 4. 业务调用与请求级灰度

```java
import org.springframework.cloud.client.loadbalancer.LoadBalanced;
import org.springframework.context.annotation.Bean;
import org.springframework.http.client.SimpleClientHttpRequestFactory;
import org.springframework.web.client.RestClient;

import java.time.Duration;

/**
 * 订单服务里的库存客户端配置。
 * 超时必须显式设置，否则重试会在一个已经慢死的实例上耗尽线程，
 * 负载均衡器再聪明也无法挽救。
 */
@org.springframework.context.annotation.Configuration
public class InventoryClientConfiguration {

    @Bean
    @LoadBalanced
    public RestClient.Builder inventoryRestClientBuilder() {
        SimpleClientHttpRequestFactory factory = new SimpleClientHttpRequestFactory();
        // 连接超时 + 读取超时，均需小于上游接口的整体超时预算
        factory.setConnectTimeout(Duration.ofMillis(500));
        factory.setReadTimeout(Duration.ofSeconds(2));
        return RestClient.builder().requestFactory(factory);
    }
}
```

调用处只需要写服务名：

```java
// 由上面的 @LoadBalanced Builder 构建，地址里写服务名，不要写死 IP
RestClient client = inventoryRestClientBuilder.build();
StockDTO stock = client.get()
        .uri("http://inventory-service/api/stock/{skuId}", skuId)
        // 灰度请求头可通过自定义 supplier 或 Hint 机制读取
        .header("X-Canary-Version", "canary")
        .retrieve()
        .body(StockDTO.class);
```

> 性能提醒：不要每次调用都 `builder.build()` 一个新的客户端实例，应把最终客户端作为单例 Bean 注入使用。上面的写法只是展示链路关系。

如果不想写自定义 supplier，只是按 hint 做简单路由，可以使用官方 Hints 能力：实例注册时在 metadata 写 `hint=canary`，请求头带 `X-SC-LB-Hint: canary`，再在配置类里 `.withHints()` 接入供给链，并在 `spring.cloud.loadbalancer.hint.default` 配好默认值。它的语义是"匹配不到就返回全部实例"，不会强行把请求打向不存在的版本。

## 六、重试、超时与可观测性：别让故障被放大

### 1. 重试的默认行为

根据 Spring Cloud Commons 官方 Retrying Failed Requests 章节：

- 负载均衡的重试逻辑**默认关闭**。
- 阻塞式客户端（`RestTemplate`、`RestClient`）需要在类路径引入 Spring Retry 才能启用；响应式客户端（`WebClient`）需要显式设置 `spring.cloud.loadbalancer.retry.enabled=true`。
- 只有 `GET` 等幂等操作默认参与重试；设置 `retry-on-all-operations=true` 后 POST 等也会重试，必须确认接口具备幂等性（幂等键、去重表或状态机）。
- 负载均衡重试默认会用一个 `RetryAwareServiceInstanceListSupplier` 包装供给器，尽量选择不同于上次的实例；可通过 `spring.cloud.loadbalancer.retry.avoid-previous-instance=false` 关闭。
- 响应式实现还可以配置退避参数：`backoff.min-backoff`（默认 5ms）、`backoff.max-backoff`（默认长整型最大值毫秒）、`backoff.jitter`（默认 0.5）。
- 默认触发重试的异常是 `IOException`、`TimeoutException` 和 `RetryableStatusCodeException`；可通过 `spring.cloud.loadbalancer.<serviceId>.retry.retryable-exceptions` 或按客户端前缀配置覆盖。

| 属性 | 默认值 | 说明 |
| --- | --- | --- |
| `spring.cloud.loadbalancer.retry.enabled` | 关闭 | 阻塞式依赖 Spring Retry 存在；响应式需显式开启 |
| `max-retries-on-same-service-instance` | 0 | 同一实例额外重试次数，对每个被选中的实例分别计数 |
| `max-retries-on-next-service-instance` | 1 | 切换到新实例后额外重试次数 |
| `retry-on-all-operations` | false | 是否对非 GET 请求也重试 |
| `retryable-status-codes` | 空 | 指定触发重试的 HTTP 状态码集合 |
| `avoid-previous-instance` | true | 重试时尽量避开上一次选中的实例 |

### 2. 超时、重试、熔断三者要一起设预算

假设一次接口总超时预算是 3 秒，下游 `inventory-service` 读取超时 2 秒，又允许切换实例重试 1 次，那么最坏情况下调用耗时接近 4 秒以上，上游早已超时，还占着线程和连接。正确顺序是先定调用方总预算，再把单次超时、同实例重试、跨实例重试放进预算里，最后用熔断和降级兜底。熔断降级的状态机已在《Spring Cloud 熔断降级工程实践》中展开，这里只强调边界：**重试只适合瞬时网络抖动和单实例不可用，不适合下游整体过载。**

### 3. 可观测性：Micrometer 指标

设置 `spring.cloud.loadbalancer.stats.micrometer.enabled=true` 并确保存在 `MeterRegistry`（通常引入 Actuator 即可）后，框架注册的指标包括：

- `loadbalancer.requests.active`：当前活跃请求数（Gauge）
- `loadbalancer.requests.success`：成功请求耗时（Timer）
- `loadbalancer.requests.failed`：失败请求耗时（Timer）
- `loadbalancer.requests.discard`：没有选到可用实例而被丢弃的请求数（Counter）

如果只关心是否选到实例、选到了哪个实例，还可以实现 `LoadBalancerLifecycle` 的 `onStart`、`onStartRequest`、`onComplete`，把服务名、选中实例的 `instanceId`、状态写入日志或链路追踪标签；需要修改发往选中实例的请求时，阻塞式实现 `LoadBalancerRequestTransformer`，响应式实现 `LoadBalancerClientRequestTransformer`。

## 七、常见追问与踩坑

### 1. Ribbon 和 Spring Cloud LoadBalancer 到底什么关系？

Ribbon 是 Netflix 开源组件，Spring Cloud Netflix 在其上做了自动配置，已随 Spring Cloud 2020.0 移除。Spring Cloud LoadBalancer 是 Spring Cloud Commons 自带的实现，接口基于 Reactor，使用 `ReactiveLoadBalancer` + `ServiceInstanceListSupplier`，是当前唯一主推的客户端负载均衡方案。老文章里的 `IRule`、`ribbon.*` 配置不能直接照搬到新版本。

### 2. 为什么自定义配置类会影响所有服务？

`@LoadBalancerClient` 的 `configuration` 类如果同时加了 `@Configuration` 并位于组件扫描路径内，会被主应用上下文加载成全局 Bean，覆盖其他客户端的默认配置。官方文档要求这类配置类要么不加 `@Configuration`，要么放在组件扫描范围之外，只通过 `@LoadBalancerClient` 传入。

### 3. 为什么配了重试却没有重试？

依次检查：

1. 阻塞式客户端是否引入了 Spring Retry；
2. 响应式客户端是否显式设置了 `spring.cloud.loadbalancer.retry.enabled=true`；
3. 请求是不是 GET；
4. 返回码是否在 `retryable-status-codes` 中，或异常是否属于默认可重试异常；
5. 属性前缀是否写错，应放在 `spring.cloud.loadbalancer.retry` 或 `spring.cloud.loadbalancer.clients.<clientId>.retry` 下。

### 4. 为什么实例已经下线，调用方还在一段时间内打到它？

实例从注册中心摘除本身有延迟（如 Nacos 临时实例的心跳与过期窗口），调用方还叠加了 LoadBalancer 缓存（默认 TTL 35 秒，或你自己的配置）。如果发现客户端又有一层缓存，需要按上文避免双重缓存，并权衡缓存 TTL 与注册中心推送延迟。

### 5. 权重配置了为什么不生效？

Spring Cloud LoadBalancer 只有在启用 `weighted` 配置或使用 `WeightedServiceInstanceListSupplier` 时才读取实例 metadata 中的 `weight` 键；Nacos 控制台的实例权重是注册中心侧字段，不同版本的集成是否把它映射进 `ServiceInstance.metadata` 需要在项目中实际打印实例列表确认，不能想当然。

### 6. 多机房部署为什么流量还是跨区？

`zone-preference` 依赖发现客户端提供的 zone 元数据（如 Eureka 的 `eureka.instance.metadata-map.zone`）。如果消费者和提供者的 zone 配置缺失，或者 `spring.cloud.loadbalancer.zone` 没显式指定，supplier 会退回返回全部实例，看起来就像同区优先完全失效。

### 7. 健康检查是不是所有服务都该打开？

不是。如果注册中心本身只返回健康实例（大多数注册中心都是如此），再开 `health-check` 只会让每个调用方额外定时探测提供者，增加连接与调度开销。它更适用于 `SimpleDiscoveryClient` 这类静态列表，或实例很少、希望调用方自己判活的场景。

### 8. 为什么第一次调用特别慢？

每个服务 ID 的 LoadBalancer 子上下文默认在首次调用时惰性初始化，叠加首次建立连接、类加载与客户端初始化。解决办法是配置 `spring.cloud.loadbalancer.eager-load.clients` 在启动阶段预热，而不是把读取超时调得很大。

## 八、选型与最佳实践

1. **先分清哪一层在做负载均衡。** 网关、云 LB、服务端代理已经在做的事，客户端不要重复叠加无界重试。
2. **小集群优先轮询或随机，大集群再考虑动态策略。** 动态策略依赖统计质量，实例少、流量低时往往不如轮询稳定。
3. **必须显式配置超时与重试上限。** 重试只对幂等请求开启，并确保单次超时 × 重试次数不超过上游总预算。
4. **缓存是生产必选项，但只保留一层。** 明确注册中心客户端与 LoadBalancer 谁持有缓存，避免双重 TTL。
5. **区域、版本、灰度这类业务规则，用 metadata + 明确回退策略表达。** 匹配不到实例时回退到全量列表通常比直接报错更符合发布期预期。
6. **可观测性要能看到"选中了哪个实例"。** 开启 Micrometer 指标，并结合 `LoadBalancerLifecycle` 把 `instanceId` 写入日志或链路追踪；否则跨实例故障时无法定位。
7. **客户端 LB 是调用方视角的流量控制，不是服务治理的全部。** 实例摘除、健康检查、熔断、限流、超时预算要作为一套体系设计。

## 九、总结

- 客户端负载均衡的本质是"取实例列表 → 选一个实例 → 用选中实例替换请求地址"，三段都可以替换。
- Ribbon 的七种内置规则：`RoundRobinRule`、`RandomRule`、`RetryRule`、`WeightedResponseTimeRule`、`BestAvailableRule`、`AvailabilityFilteringRule`、`ZoneAvoidanceRule`，它已在 Spring Cloud 2020.0 中移除。
- Spring Cloud LoadBalancer 用 `ReactiveLoadBalancer` 负责选择，用 `ServiceInstanceListSupplier` 链负责供给，官方提供 `weighted`、`zone-preference`、`health-check`、`same-instance-preference`、`request-based-sticky-session`、`subset`、`api-version` 七个预定义配置。
- 缓存、健康检查、重试、指标都是独立维度，任何一个缺失或配错都会表现为"负载均衡不生效"。
- 工程判断标准只有一个：实例摘除后流量是否及时绕开、故障时重试是否可控、出问题时能否从指标和日志里看到流量的真实去向。

## 参考资料

- Spring Cloud Commons Reference — Spring Cloud LoadBalancer：<https://docs.spring.io/spring-cloud-commons/reference/spring-cloud-commons/loadbalancer.html>
- Spring Cloud Commons Reference — Common Abstractions（Retrying Failed Requests）：<https://docs.spring.io/spring-cloud-commons/reference/spring-cloud-commons/common-abstractions.html>
- Spring Cloud 2020.0 Release Notes（Ribbon、Hystrix、Zuul 移除说明）：<https://github.com/spring-cloud/spring-cloud-release/wiki/Spring-Cloud-2020.0-Release-Notes>
- Netflix Ribbon Wiki — Working with load balancers：<https://github.com/Netflix/ribbon/wiki/Working-with-load-balancers>
- Spring Cloud Netflix Ribbon（历史文档）：<https://cloud.spring.io/spring-cloud-netflix/multi/multi_spring-cloud-ribbon.html>

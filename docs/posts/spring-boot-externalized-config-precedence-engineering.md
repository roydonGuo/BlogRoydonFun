---
title: Spring Boot 配置加载与优先级工程实践：属性源叠加、profile 覆盖与松绑定边界
date: 2026-12-08
category: 后端开发
cover: /covers/backend.svg
tags: [java, spring-boot, 配置管理, 外部化配置, profile, 松绑定]
excerpt: "“配置改了不生效”几乎从来不是框架的 bug，而是你改的那一层优先级更低、名字没通过松绑定归一，或者这个属性在更早的阶段就被读走了。本文把 Spring Boot 的属性源拆成一条可推理的栈：15 层来源、config data 的搜索位置、profile 的 last-wins、configtree 的目录树映射，以及 @ConfigurationProperties 与 @Value 的边界。"
---

# Spring Boot 配置加载与优先级工程实践：属性源叠加、profile 覆盖与松绑定边界

<img src="/images/posts/spring-boot-externalized-config-precedence-engineering-knowledge-map.png" alt="Spring Boot 配置加载与优先级工程实践：属性源叠加、profile 覆盖与松绑定边界知识串联图" style="border-radius: 10px;" />

“配置改了不生效”几乎从来不是框架的 bug，而是你改的那一层优先级更低、名字没通过松绑定归一，或者这个属性在更早的阶段就被读走了。本文把 Spring Boot 的属性源拆成一条可推理的栈：15 层来源、config data 的搜索位置、profile 的 last-wins、configtree 的目录树映射，以及 `@ConfigurationProperties` 与 `@Value` 的边界。

## 一、先说结论：配置不是"一份文件"，而是一个有序的 PropertySource 栈

Spring Boot 里没有"全局配置对象"这种东西。所有配置最终都进入 `Environment`，而 `ConfigurableEnvironment` 内部持有一个 `MutablePropertySources`，本质是一个**有序列表**。每次 `environment.getProperty("x")` 都按列表顺序逐个 `PropertySource` 查找，**第一个命中的值直接返回**。

由此推出三条工程规则：

1. **后加入的覆盖先加入的**。官方文档的表述是 "later property sources can override the values defined in earlier ones"，所以顺序靠后的来源优先级更高。
2. **覆盖是单 key 级别的，不是文件级别的**。高优先级文件里只写一个 key，就只有这一个 key 被覆盖，其余仍来自低优先级来源。
3. **名字必须能归一**。同一个逻辑属性在不同来源里可以有 kebab-case、camelCase、下划线、全大写环境变量四种写法，依靠松绑定（relaxed binding）映射到同一处；名字对不上就等于这个 key 不存在，而不是"读取失败"。

理解了这个栈，"配置不生效"的排查就从玄学变成三步定位：**它现在实际来自哪一层？应该来自哪一层？中间少的是什么？**

后面所有细节，都是在回答"这层栈长什么样"和"值从哪一层冒出来"。

本文以 Spring Boot 官方参考文档「Externalized Configuration」章节为事实基线（对应 4.2.x 系列文档，链接为无版本号的 latest），核对日期为 2026-12-08。Spring Boot 3.x 以来这套顺序基本稳定，但**具体版本请以你项目依赖对应的文档为准**；本文不涉及具体小版本的补丁差异。

## 二、完整的 15 层属性源

这一节是全套顺序，按**优先级从低到高**排列，也就是靠后的覆盖靠前的。工程中真正会天天碰到的是 1 到 11，12 到 15 只在测试和 devtools 场景出现，但既然要"完整分类"，就得列全 —— 否则你会以为 `@TestPropertySource` 无效是因为"注解没生效"。

| # | 属性源 | 说明与易踩点 |
|---|---|---|
| 1 | 默认属性 `SpringApplication.setDefaultProperties(...)` | 代码里兜底的最低优先级，适合放"绝对兜底值"，不适合放环境相关值 |
| 2 | `@Configuration` 类上的 `@PropertySource` | **在应用上下文刷新前不会加入 `Environment`**，对 `logging.*`、`spring.main.*` 这类早期属性太晚；且不支持 YAML |
| 3 | Config data（`application.properties` / `application.yml` 及其 profile 变体、`spring.config.import` 引入的文件） | 最常用的那一层，内部还有一套自己的顺序，见第三节 |
| 4 | `RandomValuePropertySource`（仅 `random.*`） | 只提供 `random.int`、`random.uuid` 等随机值，不参与其他 key |
| 5 | OS 环境变量 | 容器部署的主力通道，名字要按规则转换（见第七节） |
| 6 | Java 系统属性（`System.getProperties()`，即 `-Dkey=value`） | 覆盖环境变量，适合本地调试和 JVM 启动参数注入 |
| 7 | `java:comp/env` 下的 JNDI 属性 | 传统应用服务器场景，Spring Boot 内嵌容器基本用不到 |
| 8 | `ServletContext` 初始化参数 | 老式 `web.xml` 时代的 `<context-param>` |
| 9 | `ServletConfig` 初始化参数 | 同上，`<init-param>` |
| 10 | `SPRING_APPLICATION_JSON` 内联 JSON | 值是一段 JSON 字符串，可塞进环境变量或系统属性，适合一次性批量注入 |
| 11 | 命令行参数（`--key=value`） | 生产里最高的常规层级，容器 entrypoint 追加参数时生效 |
| 12 | 测试的 `properties` 属性 | `@SpringBootTest(properties = ...)` 及各切片测试注解 |
| 13 | 测试 `@DynamicPropertySource` | 动态计算的值，常用于容器化依赖的随机端口 |
| 14 | 测试 `@TestPropertySource` | 指定额外配置文件或内联属性 |
| 15 | Devtools 全局设置 | devtools 激活时来自 `$HOME/.config/spring-boot`，只在开发机存在 |

几个必须记牢的推论：

- **命令行参数打得过一切常规配置**。线上出现"文件里明明写的是 200，日志里却是 500"时，先看启动参数和 `JAVA_TOOL_OPTIONS`。
- **`-D` 系统属性高于环境变量**。同一个 key 用两种方式注入时，`-D` 胜。
- **`@PropertySource` 是"半个残废"的高优先级**。它的优先级看上去不低（第 2 层），但它加入 `Environment` 的时机太晚，所以对早期属性实际无效 —— 这是新手最常见的困惑。
- **测试专用来源优先级最高**，所以测试里覆盖配置不需要靠"再造一个 profile"，直接用 `properties` 或 `@DynamicPropertySource` 更直观。

## 三、Config data 内部还有一套顺序

第 3 层不是"一个文件"，而是一组文件按位置、按 profile 依次加载的结果。默认搜索位置（`spring.config.name` 默认为 `application`）如下，**越靠后优先级越高**：

```text
1. classpath:/                 ← jar 内根目录
2. classpath:/config/          ← jar 内 config 包
3. file:./                     ← 进程工作目录
4. file:./config/              ← 工作目录下的 config/
5. file:./config/*/            ← config 下任意一级子目录（仅 file 位置支持通配）
```

三条叠加规则：

1. **同一位置内，profile 特定文件覆盖非特定文件**。`application-prod.yml` 覆盖 `application.yml`。
2. **同一位置同一层级，`.properties` 优先于 YAML**。官方明确建议整个应用只用一种格式；如果非要混用，记住 properties 胜。
3. **`config/*/` 的通配只对 `file:` 位置有效**，子目录按绝对路径字母序处理，`classpath:` 不支持通配。

三个控制加载位置的属性，作用完全不同，混用是灾难：

| 属性 | 语义 | 典型用途 |
|---|---|---|
| `spring.config.name` | 换基础文件名（默认 `application`） | 一个镜像内跑多个应用 |
| `spring.config.location` | **替换**默认搜索位置 | 完全自定义部署目录结构 |
| `spring.config.additional-location` | 在默认位置**之上追加**，优先级更高 | 运维附加一份覆盖配置 |

⚠️ 这三个属性本身参与的是"决定加载哪些文件"的极早期决策，**必须定义为环境属性**（OS 环境变量、系统属性、命令行参数）。把它们写在 `application.yml` 里，逻辑上就是"要读到 A 文件，得先读 A 文件告诉我 A 文件在哪"，Spring Boot 会忽略或直接报错。

## 四、加载时序：为什么 `@PropertySource` 改不动日志配置

优先级表只讲了"谁覆盖谁"，但"什么时候读"同样决定结果。

```text
SpringApplication.run()
  → prepareEnvironment()
      → 创建 Environment
      → EnvironmentPostProcessor 执行
          → ConfigDataEnvironmentPostProcessor 读取 application.* / import 的文件   ← 第 3 层在这里定型
      → environmentPrepared 事件
          → LoggingApplicationListener 初始化日志系统（此时已绑定 logging.*）
  → prepareContext()
      → ConfigurationClassPostProcessor 解析配置类
          → 处理 @PropertySource（第 2 层在这里才加入）
  → refreshContext()
      → 创建 Bean、注入 @Value、绑定 @ConfigurationProperties
```

关键点：**配置文件在 `Environment` 准备阶段就被读完了，而 `@PropertySource` 要等到配置类解析阶段才加入**。所以在 `@PropertySource` 里写 `logging.level.root=DEBUG` 或 `spring.main.banner-mode=off` 是无效的 —— 那时日志系统已经初始化完、`SpringApplication` 的启动行为也已经确定。

这也是"日志级别改不动"的第一嫌疑人排查顺序：先确认改的是不是 `application.*`（第 3 层）、环境变量（第 5 层）或启动参数（第 11 层），再看是不是被 `logback-spring.xml` 里的硬编码值与 `logging.*` 打架。

`@Value` 则相反，它是在 Bean 注入阶段解析占位符，属于"用得比较晚"，所以对运行期 Bean 总是有效（但不会随配置变化自动刷新）。

## 五、profile：覆盖规则与多文档写法

profile 本身不改变优先级层级，它改变的是**加载哪些文件、按什么顺序**。

1. **profile 特定文件总是覆盖非特定文件**，位置与 `application.*` 一致。
2. **多个 profile 同时激活时 last-wins**。激活 `prod,live`，则 `application-live.*` 可以覆盖 `application-prod.*`，因为激活列表靠后的被认为优先级更高。
3. **last-wins 在"位置组"层级生效**。位置之间用逗号分隔时是顺序处理（前面的组先处理、优先级低）；用分号分隔则视为同一层级统一处理，此时 profile 顺序才决定胜负。
4. **默认 profile 是 `default`**，未显式激活任何 profile 时，`application-default.*` 也会被考虑。
5. **profile 组**可以把多个 profile 打成一个名字：`spring.profiles.group.prod=prod-db,prod-mq,prod-ops`，激活 `prod` 即一次性激活组内全部 profile。

不想开一堆文件时，用**多文档**写法。YAML 用 `---` 分隔，properties 用 `#---` 或 `!---` 分隔，并用 `spring.config.activate.on-profile` 做条件激活：

```yaml
# application.yml —— 公共部分
mall:
  order:
    timeout-ms: 800     # 兜底值，各环境可覆盖
---
# 仅在 prod 或 staging（Kubernetes 环境）激活
spring:
  config:
    activate:
      on-profile: "prod | staging"
      on-cloud-platform: kubernetes
mall:
  order:
    timeout-ms: 1500
```

约束要注意两点：**分隔符必须恰好三个连字符、不能有前导空白**；**多文档属性文件与 YAML 都不能通过 `@PropertySource` / `@TestPropertySource` 加载**（这也是上一节说 `@PropertySource` 不适合当主力配置入口的原因之一）。

## 六、`spring.config.import` 与 configtree：把外部文件接进同一个栈

`spring.config.import` 不是"再读一个文件"这么简单，它的优先级语义很特别：

- 被导入的文档被视为**紧跟在声明它的文档下方**的附加文档，因此**被导入的值优先于触发导入的文件**；
- 同一位置无论声明多少次**只导入一次**；
- 以 `/` 或 `file:`、`classpath:` 等前缀开头是**固定位置**，否则**相对于声明导入的那个文件**解析；
- 支持 `optional:` 前缀（不存在也不报错）、`[encoding=utf-8]`、`[.yaml]` 等方括号提示；
- 导入 `my.properties` 时会**连带导入** `my-{profile}.properties`。

```yaml
spring:
  config:
    import:
      - optional:file:./override.yml        # 运维附加覆盖，不存在也照常启动
      - optional:configtree:/etc/config/    # 目录树：文件名 = key，内容 = value
```

**configtree 是容器化部署的关键能力**。Kubernetes 把 ConfigMap / Secret 挂载成目录时，得到的是"一堆文件"，而不是一个 yaml。`configtree:` 把目录结构翻译成属性名：

```text
/etc/config/mall/order/timeout-ms   →  mall.order.timeout-ms
/etc/config/db.password             →  db.password
```

`optional:configtree:/etc/config/*/` 还能把每个直接子目录各当成一棵配置树导入（按字母序），适合多租户或多应用共用一个挂载点。值可以按 `String` 或 `byte[]` 绑定；Docker swarm secret 同理可用于 `/run/secrets/`。

需要区分的是**配置中心**（Nacos、Apollo 等）：它们通过各自的 `PropertySourceLocator` 往 `MutablePropertySources` 里**追加**新的 PropertySource，位置和优先级由实现决定，**不能假设与 config data 同级**。排查"配置中心的值被谁覆盖了"时，最有效的手段是把整个栈打出来看，而不是猜。

## 七、松绑定：一个属性四种写法，但环境变量有专属规则

松绑定让你写 `timeout-ms`、`timeoutMs`、`timeout_ms` 都能绑到同一个字段：

| 写法 | 示例 | 适用场景 |
|---|---|---|
| kebab-case | `mall.order.timeout-ms` | **推荐**，`@ConfigurationProperties` 的 `prefix` 也必须是这个形式 |
| camelCase | `mall.order.timeoutMs` | Java 代码生成、部分脚手架 |
| 下划线 | `mall.order.timeout_ms` | 少见，兼容遗留配置 |
| 全大写环境变量 | `MALL_ORDER_TIMEOUTMS` | 容器环境变量 |

环境变量的转换规则只有三步，但顺序死板：**（1）点换成下划线 →（2）去掉连字符 →（3）全部转大写**。所以：

```text
spring.main.log-startup-info  →  SPRING_MAIN_LOGSTARTUPINFO     （注意 - 被吃掉）
mall.order.timeout-ms         →  MALL_ORDER_TIMEOUTMS          （不是 MALL_ORDER_TIMEOUT-MS！）
```

这解释了最典型的"容器里配置不生效"：`MALL_ORDER_TIMEOUT-MS` 在 shell 里合法，但 Spring 归一后拿到的是 `MALL_ORDER_TIMEOUTMS`，两者对不上，key 就"不存在"。

其余规则：

- **列表按序号绑定**：`my.service[0].other` 对应 `MY_SERVICE_0_OTHER`（序号用下划线包起来）。
- **Map 的 key 会被降噪**：绑定到 `Map<String,String>` 时，`a.b=c` 直接得到 key `a.b`；绑定到 `Map<String,Object>` 时会被拆成嵌套结构，要保留原始 key 必须写 `[a.b]=c`。
- **从环境变量绑 Map 时 key 会被转小写**（值不动）：`MY_PROPS_VALUES_KEY=value` → `{"key"="value"}`。
- **占位符要用规范形式**：`${mall.order.timeout-ms}` 能匹配 kebab、camel 和环境变量三种写法；写成 `${mall.order.timeoutMs}` 就匹配不到 `timeout-ms`。
- **`@Value` 不享受这一层便利**：它只做占位符解析，属性名对不上就取不到值，所以 `@Value` 里的 key 一律按 kebab-case 写。

## 八、`@ConfigurationProperties` 与 `@Value`：能力边界

| 维度 | `@ConfigurationProperties` | `@Value` |
|---|---|---|
| 松绑定 | 支持（四种写法等价） | 不支持，需写规范形式 |
| 复杂类型 | List、Map、嵌套对象、枚举、`Duration`、`DataSize` | 基本只能单个标量，集合要 SpEL 硬拼 |
| 校验 | 配 `@Validated` + Bean Validation 注解 | 不支持 |
| 元数据 | 配 `spring-boot-configuration-processor` 生成提示 | 无 |
| 默认值 | 字段/构造参数默认值 | `${key:default}` |
| 刷新 | 可配合配置中心 + `@RefreshScope` | 同样需要刷新机制 |
| 适用 | 成组配置、有结构、要校验 | 零散单值、SpEL 表达式、快速取一个开关 |

一个可直接落地的绑定类（构造器绑定，字段 `final`，天然不可变）：

```java
import jakarta.validation.constraints.Min;
import jakarta.validation.constraints.NotBlank;
import org.springframework.boot.context.properties.ConfigurationProperties;
import org.springframework.validation.annotation.Validated;

import java.time.Duration;

/**
 * 订单服务配置：前缀必须是 kebab-case，字段名对应 timeout-ms / retry.max-attempts 等属性。
 * 使用构造器绑定，字段全部 final，配置在 Bean 创建完成后不会被业务代码改写。
 */
@Validated
@ConfigurationProperties(prefix = "mall.order")
public record OrderProperties(
        /** 下单接口超时时间，支持 800ms / 2s 这类带单位的写法 */
        Duration timeout,
        /** 最大重试次数，必须为正数 */
        @Min(1) int maxAttempts,
        /** 回调地址，不支持外部注入时保持默认 */
        @NotBlank String callbackUrl,
        /** 嵌套配置：retry.backoff-ms */
        Retry retry
) {
    /**
     * 重试相关配置，嵌套对象同样享受松绑定。
     */
    public record Retry(@Min(0) long backoffMs) {
    }
}
```

注册方式二选一：启动类加 `@ConfigurationPropertiesScan`（推荐，扫包自动注册），或在某个 `@Configuration` 上 `@EnableConfigurationProperties(OrderProperties.class)`；如果你希望它也当普通 Bean 被注入，再补一个 `@ConfigurationProperties` + `@Component` 的组合。

⚠️ 一个容易忽略的事实：**类里写的默认值不会进入 `Environment`**。也就是说 `OrderProperties` 里 `maxAttempts` 的默认值，`@Value("${mall.order.max-attempts}")` 是看不到的，必须在 `@Value` 里再写一次默认值 `${mall.order.max-attempts:3}`。这也是混用两种风格时最容易出现的"两个地方默认值不一致"。

## 九、真实示例：一个订单服务的配置骨架

一个能上生产的组合，通常长这样（顺序即覆盖关系，越往下越强）：

```text
application.yml                      # 公共默认值（进 jar）
application-prod.yml                 # 生产差异（进 jar，由 SPRING_PROFILES_ACTIVE 激活）
file:./config/application-prod.yml   # 镜像外覆盖（运维热修，重启生效）
SPRING_APPLICATION_JSON              # 平台统一下发的批量参数
环境变量 MALL_ORDER_TIMEOUT         # 单点覆盖
--mall.order.max-attempts=5          # 启动参数，最高常规优先级
```

```yaml
# application.yml —— 只放"所有环境都成立"的值
spring:
  application:
    name: mall-order
  config:
    import: optional:configtree:/etc/config/   # K8s 挂载的 Secret 目录

mall:
  order:
    timeout: 800ms          # 默认 800ms，生产会被覆盖
    max-attempts: 3
    callback-url: ${MALL_CALLBACK_URL:http://localhost:8080/callback}   # 占位符 + 默认值
    retry:
      backoff-ms: 200
```

```yaml
# application-prod.yml —— 只写与默认值的差异，保持可 diff
mall:
  order:
    timeout: 1500ms
```

对应的 K8s 片段（注意环境变量名必须按第七节的规则归一）：

```yaml
env:
  - name: SPRING_PROFILES_ACTIVE
    value: prod
  - name: MALL_ORDER_MAXATTEMPTS     # 对应 mall.order.max-attempts，`-` 必须去掉
    value: "5"
volumeMounts:
  - name: app-config
    mountPath: /etc/config           # 与 spring.config.import=configtree:/etc/config/ 对应
    readOnly: true
```

数据流是单向且可推理的：**兜底值在 jar 内 → 环境差异在 profile 文件 → 运维覆盖在 jar 外 → 平台参数在环境变量 → 临时调整在启动参数**。任何一次"某个值不对"，都可以沿这条链从下往上逐层确认，而不需要通读全部配置文件。

## 十、常见追问

**1、`application.yml` 里配 `spring.config.location` 为什么不生效？**

因为它决定的就是"去哪读配置文件"，属于极早期决策，必须通过环境变量、系统属性或命令行参数提供。写进配置文件等于自举。

**2、同一个 key 在 `application.yml` 和 `application-prod.yml` 都写了，为什么 prod 的值生效？**

profile 特定文件覆盖非特定文件，这是位置内的固定规则，与你在哪个文件里写得更靠后无关。

**3、环境变量 `MALL_ORDER_TIMEOUT-MS` 为什么绑不上 `timeout-ms`？**

转换规则会去掉连字符，Spring 侧归一后的名字是 `MALL_ORDER_TIMEOUTMS`。用 `env | grep` 看到的名字和 Spring 认的名字不是一个字符串。

**4、`@PropertySource` 加 `logging.level.root` 为什么没反应？**

它加入 `Environment` 的时机在日志系统初始化之后。要改日志只能走 config data、环境变量、系统属性或命令行参数。

**5、改了配置文件需要重启吗？**

`Environment` 本身不会自动重读文件。文件改动、环境变量变更都需要重启进程；只有接入配置中心并通过 `@RefreshScope`（或等价机制）才能在不重启的情况下刷新，而且刷新范围受限于被代理的 Bean。

**6、配置中心的配置和 `application.yml` 谁赢？**

取决于配置中心实现往 `MutablePropertySources` 里插入的位置，不是由 Spring Boot 核心决定的。不要假设，打印栈来看。

**7、测试里想覆盖一个值，用 profile 还是注解？**

优先 `@SpringBootTest(properties = "mall.order.timeout=100ms")`；需要动态算值（如容器随机端口）用 `@DynamicPropertySource`。这两层优先级都在常规来源之上，比造一个 `application-test.yml` 更直接。

## 十一、踩坑清单

| 现象 | 真实原因 | 修法 |
|---|---|---|
| 改 `application.yml` 无效 | 该 key 被环境变量或启动参数覆盖 | 从上往下（11 → 5 → 3）逐层确认 |
| `@PropertySource` 不生效 | 加入时机太晚，或加载的是 YAML | 改用 config data；`@PropertySource` 只用于 properties |
| 环境变量注入失败 | 名字没按"点→下划线、去连字符、大写"归一 | 用 `MALL_ORDER_TIMEOUTMS` 这类规范形式 |
| `@ConfigurationProperties` 不绑定 | 缺 `@EnableConfigurationProperties` / `@ConfigurationPropertiesScan`，或 prefix 写了驼峰 | 补注册；prefix 改 kebab-case |
| 两个环境的默认值不一致 | 类默认值不进 `Environment`，`@Value` 又写了另一份 | 统一收敛到 `@ConfigurationProperties` |
| jar 外覆盖不生效 | 覆盖文件放错目录，不在 `file:./` 或 `file:./config/` | 放进工作目录或其 `config/` 下 |
| 多文档 YAML 的后半段不生效 | 分隔符前有空格，或写了四个连字符 | 恰好三个 `---`，顶格写 |
| 容器启动直接失败 | `spring.config.import` 指向了不存在的路径 | 加 `optional:` 前缀，或统一设置 `spring.config.on-not-found` |
| 多 profile 覆盖顺序反了 | 位置用逗号分隔，顺序处理导致组内被后续组盖掉 | 需要同层比较时用分号分组 |

## 十二、选择建议：这个配置该放哪一层

| 配置类型 | 推荐层级 | 理由 |
|---|---|---|
| 所有环境都成立的业务默认值 | `application.yml`（jar 内） | 与代码同版本演进，可 review、可回滚 |
| 环境差异（超时、并发、地址） | `application-{profile}.yml` | 差异集中、可 diff，避免一份文件里全是 if |
| 密钥、数据库口令 | 环境变量 / `configtree:` 挂载的 Secret | 不进仓库、不进镜像层，可被平台审计 |
| 平台统一下发的批量参数 | `SPRING_APPLICATION_JSON` | 一次注入多个 key，适合 PaaS 控制台 |
| 运维临时热修（不重建镜像） | `file:./config/` | 优先级高于 jar 内，改完重启即生效 |
| 排障/压测临时覆盖 | 命令行参数 | 最高常规优先级，随进程生命周期消失 |
| 单个开关、SpEL 表达式 | `@Value` | 零散值不必造配置类 |
| 成组、有结构、需校验 | `@ConfigurationProperties` | 类型安全、松绑定、可校验、有 IDE 提示 |

判断标准只有一句话：**这个值的"变更频率"和"变更者"是谁**。跟着代码走的放 jar 内，跟着环境走的放 profile，跟着安全要求走的放 Secret，跟着运维手速走的放外部文件。

## 十三、最佳实践

1. **配置类只做绑定，不做业务决策**。业务代码依赖 `OrderProperties` 这个对象，而不是散落的 `@Value` 字符串，改配置名时只改一处。
2. **一个应用只用一种配置格式**。混用 properties 与 YAML 时 properties 静默胜出，这类"隐形覆盖"极难排查。
3. **profile 文件只写差异**，让 `application-prod.yml` 保持"能一眼看完"的长度；差异之外的重复值只会制造漂移。
4. **密钥永不出现在仓库和镜像**。用环境变量或 `configtree:`，并在日志、异常、健康检查里做脱敏 —— 配置项一旦进入日志就等于泄露。
5. **用 `optional:` 让启动更健壮**。外部覆盖文件缺失应该是常态而不是故障；同时把 `spring.config.on-not-found` 的策略写进部署文档。
6. **给关键配置加校验**。`@Validated` + `@Min` / `@NotBlank` 能在启动阶段就把"超时配成 0"这类错误拦住，比运行期超时排查便宜得多。
7. **接入 `spring-boot-configuration-processor`**，让 IDE 有补全和文档，减少"名字写错但编译通过"的低级故障。
8. **启动时打印生效配置（脱敏）**。至少把 profile、`spring.config.location`、关键超时与开关打出来，一次日志就能省掉半小时猜测。
9. **测试用注解覆盖，别用 profile**。`properties` / `@DynamicPropertySource` 优先级最高、作用域最清晰，不会污染其他用例。
10. **配置变更要有变更记录**。哪一层被改、谁改的、为什么改 —— 配置栈的层级越多，越需要这条审计线。

## 十四、总结

把 Spring Boot 的配置看成一个**有序的 PropertySource 栈**，绝大多数"玄学问题"都会立刻落地成可执行的检查项：

- 15 层属性源决定了覆盖关系，命令行 > 系统属性 > 环境变量 > config data > `@PropertySource` > 默认值；
- config data 内部还有"位置顺序 + profile 特定覆盖非特定 + properties 优先于 YAML"三层规则；
- `@PropertySource` 的坑不在优先级而在**时机**，它对日志和启动参数类属性永远太晚；
- profile 的胜负由**激活顺序**和**位置分组方式**共同决定；
- `spring.config.import` 把外部文件和 `configtree:` 目录树接进同一个栈，这是容器化部署的正门；
- 松绑定负责"一个属性四种写法"，但环境变量的转换规则会吞掉连字符，这是线上最隐蔽的失配来源；
- `@ConfigurationProperties` 负责结构、校验和类型，`@Value` 只适合零散单值。

真正需要记住的不是那张表，而是排查顺序：**先确认它现在来自哪一层，再确认它应该来自哪一层，最后确认两端的 key 是不是同一个字符串**。配置问题几乎都死在这三步里的某一步。

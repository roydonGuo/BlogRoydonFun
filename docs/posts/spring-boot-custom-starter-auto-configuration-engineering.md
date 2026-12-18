---
title: Spring Boot 自定义 Starter 工程实践：模块拆分、自动配置注册与条件装配边界
date: 2026-12-18
category: 后端开发
cover: /covers/backend.svg
tags: [java, spring-boot, starter, 自动配置, 条件装配, 配置属性]
excerpt: "团队里重复粘贴的拦截器、客户端和配置类，最终都该收敛成一个 starter。但 starter 不是把 @Configuration 打进 jar 就完事：它由依赖清单、自动配置模块、imports 清单、配置属性元数据和条件装配共同组成。本文拆清模块边界、注册路径、六类条件注解与测试手段，给出一个可直接照抄的 Java 工程骨架。"
---

# Spring Boot 自定义 Starter 工程实践：模块拆分、自动配置注册与条件装配边界

<img src="/images/posts/spring-boot-custom-starter-auto-configuration-engineering-knowledge-map.png" alt="Spring Boot 自定义 Starter 工程实践：模块拆分、自动配置注册与条件装配边界知识串联图" style="border-radius: 10px;" />

团队里重复粘贴的拦截器、客户端和配置类，最终都该收敛成一个 starter。但 starter 不是把 `@Configuration` 打进 jar 就完事：它由依赖清单、自动配置模块、imports 清单、配置属性元数据和条件装配共同组成。本文拆清模块边界、注册路径、六类条件注解与测试手段，给出一个可直接照抄的 Java 工程骨架。

> 本文基线：Spring Boot 官方参考文档「Creating Your Own Auto-configuration」（4.2.x 系列）与 Spring Boot **4.2.0** API Javadoc（`@AutoConfiguration`、`@EnableConfigurationProperties`）；Spring Boot 3.0 起自动配置注册方式已变更。**事实核对日期 2026-12-18**。模块命名建议以你所依赖版本的官方文档为准，落地前请复核。

## 一、先说结论：starter 卖的是"默认装配方案"，不是"依赖大礼包"

很多团队写 starter 的方式是：新建一个 Maven 模块，塞进几个依赖，写两个 `@Configuration`，完事。这样做的结果是——业务方只要没把包扫描路径对上，配置类就不生效；或者用 `@ComponentScan("com.mall")` 一把梭，把内部实现类、过滤器、模板对象全暴露出去。

Spring Boot 官方对自定义 starter 的定位是：**一个 opinionated（有主见）的默认装配方案**，包含四件事：

1. **依赖清单**：业务方只引一个坐标，就能拿到跑起来所需的全部依赖（starter 模块本身被官方形容为"an empty jar"）。
2. **自动配置模块**：真正承载 `@AutoConfiguration`、`@ConfigurationProperties` 和回调接口的代码模块。
3. **注册清单**：`META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`，告诉 Spring Boot 启动时去哪找你的自动配置类。
4. **条件与退避**：`@ConditionalOnClass`、`@ConditionalOnMissingBean`、`@ConditionalOnProperty` 等条件，保证"类不在时安静退避、用户自定义时让位"。

由此推出三条工程结论：

- **业务方永远有最终决定权**。自动配置类在所有用户 Bean 定义之后才处理，用户的 `@Bean` 一出，`@ConditionalOnMissingBean` 自动退避。
- **starter 不能假设自己运行在什么工程里**。官方明确要求"Do not make assumptions about the project in which your starter is added"，所以不能依赖调用方的包扫描路径，也不能往调用方塞全局副作用。
- **能不写代码就不写代码**。starter 模块里只放 `pom.xml`（和必要的 `module-info`/空目录占位），任何 `@Configuration`、`@Component` 都不该出现在 starter 模块里。

一句话：**starter = 依赖聚合 + 可被发现的自动配置 + 可被覆盖的默认值**。三者分离，才谈得上"可复用"。

## 二、完整分类：一个自定义 starter 由哪些部分组成

先建立一张完整地图，避免把"starter"等同于"一个配置类"。

| 组成 | 所在位置 | 作用 | 缺失后果 |
|---|---|---|---|
| starter 模块 | `xxx-spring-boot-starter` | 空 jar，声明依赖：自动配置模块、核心库、`spring-boot-starter` | 业务方要自己拼依赖与版本 |
| autoconfigure 模块 | `xxx-spring-boot`（旧文档也常写 `xxx-spring-boot-autoconfigure`） | 放 `@AutoConfiguration`、`@ConfigurationProperties`、条件装配、回调接口 | Spring Boot 找不到自动配置 |
| imports 清单 | `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` | 逐行登记自动配置类全限定名 | 类写了也不会被加载 |
| 配置属性类 | 通常在 autoconfigure 模块内 | `@ConfigurationProperties` 绑定专属命名空间的 key | 无类型安全、无 IDE 提示 |
| 条件元数据 | `META-INF/spring-autoconfigure-metadata.properties`（编译期自动生成） | 启动早期按条件快速过滤不匹配的自动配置 | 启动变慢（候选类全量解析） |
| 配置属性元数据 | `META-INF/spring-configuration-metadata.json`（编译期自动生成） | IDE 补全、字段说明 | 业务方只能翻源码猜 key |
| 测试 starter（可选） | `xxx-spring-boot-starter-test` | test scope，提供内存替身等测试期自动配置 | 业务方单测要自己搭桩 |
| 替换映射（可选） | `META-INF/spring/...AutoConfiguration.replacements` | 旧自动配置类迁移到新类 | 升级时 `before`/`after`/`exclude` 引用断裂 |

按"模块怎么拆"再分四类，这是选型时最常被问到的：

| 形态 | 结构 | 适用场景 | 代价 |
|---|---|---|---|
| 单模块 starter | 一个 jar 同时放依赖声明 + 代码 + imports | 自动配置简单、没有可选特性 | 业务方无法"只拿核心库、自己组装" |
| 双模块（推荐） | `xxx-spring-boot`（代码）+ `xxx-spring-boot-starter`（依赖） | 有多个可选依赖、需要发布不同风味 | 多一个模块、一次发布两个坐标 |
| 双模块 + test starter | 再加 `xxx-spring-boot-starter-test` | 自动配置依赖外部中间件，单测需要内存替身 | 维护成本略高 |
| 多风味 starter | 一个 autoconfigure 模块 + 多个 starter（如 `xxx-redis-starter`、`xxx-jdbc-starter`） | 同一能力有多种底层实现 | 需要把公共契约抽到核心库 |

## 三、命名规则：别和官方抢名字

官方文档的规则很直接：

- **模块名不能以 `spring-boot` 开头**，即使 `groupId` 不是 `org.springframework.boot` 也不行——官方可能在未来对同类能力提供官方支持，届时命名会冲突。
- 双模块时：自动配置模块叫 `acme-spring-boot`，starter 叫 `acme-spring-boot-starter`，测试 starter 叫 `acme-spring-boot-starter-test`。
- 单模块时：直接叫 `acme-spring-boot-starter`。
- 配置 key 使用**自己的命名空间**：不要占用 `spring`、`server`、`management` 这些官方前缀，统一用 `acme.*` 这类自有前缀。

> 版本差异提示：早期 2.x/3.x 时代的官方文档与大量教程把自动配置模块写作 `acme-spring-boot-autoconfigure`；当前 4.2.x 文档示例写的是 `acme-spring-boot`。两种命名都只是建议，不改变加载机制，**关键是前缀别撞官方**。

## 四、Maven 工程骨架：两个模块各放什么

以"审计日志"能力为例，设计 `mall-audit-spring-boot`（自动配置）与 `mall-audit-spring-boot-starter`（依赖聚合）两个模块。

```text
mall-audit-spring-boot-starter/          # 聚合父 POM，<packaging>pom</packaging>
├── mall-audit-spring-boot/              # 自动配置模块（真正写代码的地方）
│   ├── pom.xml
│   └── src/main/java/com/mall/audit/autoconfigure/
│   │   ├── AuditAutoConfiguration.java
│   │   └── AuditProperties.java
│   └── src/main/resources/META-INF/spring/
│       └── org.springframework.boot.autoconfigure.AutoConfiguration.imports
└── mall-audit-spring-boot-starter/      # 空 jar，只声明依赖
    └── pom.xml
```

### 1. 自动配置模块的 POM

```xml
<!-- mall-audit-spring-boot/pom.xml 关键片段 -->
<dependencies>
    <!-- 自动配置基础设施：@AutoConfiguration、条件注解都在这里 -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-autoconfigure</artifactId>
    </dependency>

    <!-- 核心库标记为 optional：调用方不引它时，自动配置靠条件安静退避 -->
    <dependency>
        <groupId>com.mall</groupId>
        <artifactId>mall-audit-core</artifactId>
        <optional>true</optional>
    </dependency>

    <!-- 让 IDE 认识配置 key；加 optional 避免传递到业务方 -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-configuration-processor</artifactId>
        <optional>true</optional>
    </dependency>
</dependencies>

<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-compiler-plugin</artifactId>
            <!-- 官方要求 3.12.0 及以上，才能在 annotationProcessorPaths 中声明处理器 -->
            <configuration>
                <annotationProcessorPaths>
                    <!-- 生成 META-INF/spring-autoconfigure-metadata.properties，启动时提前过滤条件 -->
                    <path>
                        <groupId>org.springframework.boot</groupId>
                        <artifactId>spring-boot-autoconfigure-processor</artifactId>
                    </path>
                    <!-- 生成 META-INF/spring-configuration-metadata.json，提供 IDE 提示 -->
                    <path>
                        <groupId>org.springframework.boot</groupId>
                        <artifactId>spring-boot-configuration-processor</artifactId>
                    </path>
                </annotationProcessorPaths>
            </configuration>
        </plugin>
    </plugins>
</build>
```

两个踩坑点：

1. **一旦显式写了 `<annotationProcessorPaths>`，Maven 默认的注解处理器发现就被关闭了**，所以 `spring-boot-configuration-processor` 必须一起列进去，否则只剩自动配置元数据、没有配置属性元数据。
2. **核心库依赖必须 `optional`（或在 Gradle 里用 `compileOnly`/`api` 酌情处理）**。否则业务方只要引了自动配置模块，就被强制拖入核心库，`@ConditionalOnClass` 实际上永远为真，退避逻辑失去意义。

Gradle 侧对应写法：

```gradle
// build.gradle 关键片段：处理器走 annotationProcessor 配置
dependencies {
    annotationProcessor "org.springframework.boot:spring-boot-autoconfigure-processor"
    annotationProcessor "org.springframework.boot:spring-boot-configuration-processor"
}
```

### 2. starter 模块的 POM

```xml
<!-- mall-audit-spring-boot-starter/pom.xml 关键片段：这个模块不写任何 Java 代码 -->
<dependencies>
    <!-- 自动配置模块 -->
    <dependency>
        <groupId>com.mall</groupId>
        <artifactId>mall-audit-spring-boot</artifactId>
        <version>${project.version}</version>
    </dependency>
    <!-- 业务方真正要用的核心库，由 starter 带进来 -->
    <dependency>
        <groupId>com.mall</groupId>
        <artifactId>mall-audit-core</artifactId>
        <version>${project.version}</version>
    </dependency>
    <!-- 官方要求：starter 必须直接或间接依赖 spring-boot-starter -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter</artifactId>
    </dependency>
</dependencies>
```

官方对 starter 模块的三条约束：

- **"The starter is really an empty jar."** 它的唯一职责是提供依赖，不是写代码。
- **不要塞可选依赖**。调用方通常不需要的可选能力不应该被 starter 强制带入。
- **必须直接或间接依赖 `spring-boot-starter`**，这样"只引你一个 starter"的工程也能获得 Spring Boot 的核心能力。

## 五、自动配置如何被找到：imports 清单才是入口

Spring Boot 启动时会检查 jar 内的 `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` 文件，**一行一个自动配置类全限定名**，`#` 开头是注释，非顶级类用 `$` 分隔外部类与嵌套类。

```text
# mall-audit-spring-boot/src/main/resources/META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
com.mall.audit.autoconfigure.AuditAutoConfiguration
```

```mermaid
flowchart TD
    A["应用启动：@EnableAutoConfiguration"] --> B["扫描所有 jar 的 AutoConfiguration.imports"]
    B --> C["读取 spring-autoconfigure-metadata.properties 预过滤"]
    C --> D["解析 @Conditional 条件（类/Bean/属性/资源/Web/SpEL）"]
    D --> E["条件通过：注册自动配置类与 @Bean 定义"]
    D --> F["条件不通过：整类跳过，不报错"]
    E --> G["用户的 @Bean 定义已先注册，@ConditionalOnMissingBean 负责让位"]
```

四条硬性规则，来自官方文档原文：

1. **自动配置类只能通过 imports 清单被加载**。它必须放在专属包空间里，**永远不要成为组件扫描的目标**。
2. **自动配置类内部不要启用 `@ComponentScan`**。需要引入其他配置时用 `@Import` 精确导入，避免把调用方的包扫进来。
3. **旧写法 `spring.factories` 注册自动配置在 Spring Boot 3.0 起已不再生效**。`spring.factories` 仍服务 `EnvironmentPostProcessor` 等其他扩展点，但自动配置只认 imports 清单——网上大量 2.x 教程照抄会"类在、配置不生效"。
4. **类名必须用全限定名**，不要写相对路径或通配符。

`@AutoConfiguration` 注解本身元注解了 `@Configuration(proxyBeanMethods = false)`，也就是说它就是一个标准配置类，只是固定关闭了 Bean 方法代理（避免不必要的 CGLIB 代理开销）。它自 Spring Boot 2.7 引入，官方推荐所有新自动配置都用它，而不是裸 `@Configuration`。

## 六、条件装配：六类注解的完整清单

条件注解决定了"这段自动配置在什么情况下才生效"。官方把可复用条件分为六类，逐项列出：

| 类别 | 注解 | 判定依据 | 关键注意点 |
|---|---|---|---|
| 类条件 | `@ConditionalOnClass`、`@ConditionalOnMissingClass` | 类路径上是否存在指定类 | 作用在 `@Configuration` 类上时用 ASM 读元数据，可安全引用不存在的类；**作用在 `@Bean` 方法上时，JVM 会先加载返回类型**，类不在会直接失败 |
| Bean 条件 | `@ConditionalOnBean`、`@ConditionalOnMissingBean` | 容器中是否已存在指定 Bean（按类型 `value` 或按名称 `name`） | 只按"已处理到的 Bean 定义"判断，**推荐只写在自动配置类上**；`search` 可限定是否向父容器查找 |
| 属性条件 | `@ConditionalOnProperty`、`@ConditionalOnBooleanProperty` | 配置属性是否存在/等于某值 | `@ConditionalOnProperty` 默认"存在且不等于 `false`"即匹配；`havingValue` 指定期望值，`matchIfMissing` 指定缺失时是否匹配；写多个 `name` 时必须全部满足 |
| 资源条件 | `@ConditionalOnResource` | 指定资源是否存在（如 `classpath:/...`、`file:/...`） | 适合做"可选配置文件驱动"的开关 |
| Web 条件 | `@ConditionalOnWebApplication`、`@ConditionalOnNotWebApplication`、`@ConditionalOnWarDeployment`、`@ConditionalOnNotWarDeployment` | 应用是否为 Web 应用、是否为 WAR 部署 | `@ConditionalOnWebApplication` 可用 `type` 区分 `SERVLET` / `REACTIVE`；WAR 条件对内嵌容器启动的应用不匹配 |
| SpEL 条件 | `@ConditionalOnExpression` | SpEL 表达式结果 | **表达式里引用 Bean 会让该 Bean 极早初始化**，可能错过配置绑定等后处理，能不用就不用 |

几个必须记牢的细节：

- **`@ConditionalOnClass` 用在 `@Bean` 方法上的陷阱**：官方文档专门给了写法——把条件放到独立的静态内部 `@Configuration` 类上，让整个类被条件隔离，而不是写在返回该类型的方法上。后文示例会这样写。
- **组合注解里必须用 `name`**：如果把 `@ConditionalOnClass` 作为元注解封装成自己的组合注解，`value` 属性不再生效，只能写类名字符串。
- **`@ConditionalOnMissingBean` 的评估顺序**：自动配置类保证在用户自定义 Bean 之后加载，所以用户声明自己的 `AuditRecorder` 后，自动配置的同类型 Bean 自动消失。但反过来，把 `@ConditionalOnMissingBean` 写在用户自己的 `@Configuration` 或 `@Component` 上没有任何意义。
- **`@Bean` 方法返回类型要尽量具体**：条件只能依赖方法签名里能看到的类型信息；返回接口会让按实现类判断的条件失效。
- **类级条件只阻止 Bean 注册**：`@ConditionalOnBean` / `@ConditionalOnMissingBean` 写在类上时，不匹配的 `@Configuration` 类仍会被创建，只是不注册为 Bean 实例。

## 七、配置属性：绑定、元数据与校验

### 1. 配置类写法

```java
package com.mall.audit.autoconfigure;

import java.time.Duration;
import java.util.ArrayList;
import java.util.List;

import org.springframework.boot.context.properties.ConfigurationProperties;

/**
 * 审计组件配置属性，统一以 mall.audit 为前缀。
 * 字段 Javadoc 会被 configuration-processor 提取为 IDE 提示说明。
 */
@ConfigurationProperties(prefix = "mall.audit")
public class AuditProperties {

    /**
     * Whether to enable audit logging.
     */
    private boolean enabled = true;

    /**
     * 需要排除的 URL 模式，支持 Ant 风格。
     */
    private List<String> excludePatterns = new ArrayList<>();

    /**
     * 单条审计事件写入超时时间，未指定后缀时单位为毫秒。
     */
    private Duration writeTimeout = Duration.ofMillis(500);

    /**
     * 一次请求最多采样的审计事件条数。
     */
    private int maxEventsPerRequest = 20;

    // getter / setter 省略，真实工程需补齐，Spring Boot 通过 setter 绑定
}
```

官方对元数据文案的约定（IDE 里显示的效果取决于它）：

- 描述不要以 "The" / "A" 开头；布尔字段用 "Whether" 或 "Enable" 开头；集合字段用 "Comma-separated list" 开头。
- 时长优先用 `Duration` 而不是 `long`，并在描述里写明默认单位。
- 不要在描述里写死默认值，除非默认值只能在运行时确定。
- 用 record 承载属性时，字段说明写在类级 Javadoc 的 `@param` 标签里。

### 2. 让属性生效的两种方式

- **在自动配置类上 `@EnableConfigurationProperties(AuditProperties.class)`**：最常用，属性类不用加 `@Component`，也不会被组件扫描误注册。
- **`@ConfigurationPropertiesScan`**：适合属性类较多的场景，但要注意**它本身不能出现在自动配置类里做无差别扫描**，会扫到不该扫的包；一般只在业务应用中用。

### 3. 校验

属性类可以加 `@Validated` 与 Jakarta Bean Validation 注解（`@Min`、`@NotBlank` 等）。这能在启动阶段就把"超时配成 0"挡住，而不是等运行期超时才发现。需要 `spring-boot-starter-validation` 提供校验实现，自动配置模块中该依赖同样应是 optional，且校验失败本身会让应用启动失败，属于预期内的 fail-fast。

### 4. 检查生成结果

编译后打开 `target/classes/META-INF/spring-configuration-metadata.json`，确认每个 `mall.audit.*` 的 `type`、`defaultValue`、`description` 都在。**没有这份元数据，业务方就只能翻源码猜 key**，这是 starter 体验好坏的分水岭。

## 八、完整示例：审计日志 Starter 的自动配置类

```java
package com.mall.audit.autoconfigure;

import jakarta.servlet.Filter;
import org.springframework.boot.autoconfigure.AutoConfiguration;
import org.springframework.boot.autoconfigure.condition.ConditionalOnClass;
import org.springframework.boot.autoconfigure.condition.ConditionalOnMissingBean;
import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty;
import org.springframework.boot.autoconfigure.condition.ConditionalOnWebApplication;
import org.springframework.boot.context.properties.EnableConfigurationProperties;
import org.springframework.boot.web.servlet.FilterRegistrationBean;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.core.Ordered;

/**
 * 审计日志自动配置。
 * 生效条件：类路径存在 AuditRecorder（核心库）、且 mall.audit.enabled 未显式关闭。
 */
@AutoConfiguration
@ConditionalOnClass(name = "com.mall.audit.core.AuditRecorder")
@ConditionalOnProperty(prefix = "mall.audit", name = "enabled", havingValue = "true", matchIfMissing = true)
@EnableConfigurationProperties(AuditProperties.class)
public class AuditAutoConfiguration {

    /**
     * 默认审计记录器：用户自己声明了 AuditRecorder 时自动退避。
     */
    @Bean
    @ConditionalOnMissingBean
    public AuditRecorder auditRecorder(AuditProperties properties) {
        return new DefaultAuditRecorder(properties);
    }

    /**
     * Web 场景的过滤器注册，用静态内部类隔离，避免 Servlet API 缺失时类加载失败。
     */
    @Configuration(proxyBeanMethods = false)
    @ConditionalOnWebApplication(type = ConditionalOnWebApplication.Type.SERVLET)
    @ConditionalOnClass(name = "jakarta.servlet.Filter")
    static class AuditWebConfiguration {

        @Bean
        @ConditionalOnMissingBean(name = "auditFilterRegistration")
        public FilterRegistrationBean<AuditFilter> auditFilterRegistration(AuditRecorder recorder,
                AuditProperties properties) {
            FilterRegistrationBean<AuditFilter> registration =
                    new FilterRegistrationBean<>(new AuditFilter(recorder, properties));
            // 放在过滤链靠后位置，尽量记录到已解析的请求上下文
            registration.setOrder(Ordered.LOWEST_PRECEDENCE - 10);
            registration.addUrlPatterns("/*");
            registration.setName("auditFilterRegistration");
            return registration;
        }
    }
}
```

配套的过滤器与记录器接口（位于核心库 `mall-audit-core`，此处只示意结构）：

```java
package com.mall.audit.core;

/**
 * 审计记录器契约：由自动配置提供默认实现，业务方也可自行实现并覆盖。
 */
public interface AuditRecorder {

    /**
     * 记录一次审计事件。
     *
     * @param event 审计事件内容
     */
    void record(AuditEvent event);
}
```

```java
package com.mall.audit.autoconfigure;

import java.io.IOException;

import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import org.springframework.web.filter.OncePerRequestFilter;

/**
 * 审计过滤器：仅示意结构，真实实现需对请求体缓存、脱敏与异常兜底。
 */
public class AuditFilter extends OncePerRequestFilter {

    private final AuditRecorder recorder;
    private final AuditProperties properties;

    public AuditFilter(AuditRecorder recorder, AuditProperties properties) {
        this.recorder = recorder;
        this.properties = properties;
    }

    @Override
    protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response,
            FilterChain filterChain) throws ServletException, IOException {
        long start = System.nanoTime();
        try {
            filterChain.doFilter(request, response);
        } finally {
            // 审计写入失败不能影响主流程，这里按业务要求选择吞掉并告警
            recorder.record(new AuditEvent(request.getMethod(), request.getRequestURI(),
                    response.getStatus(), System.nanoTime() - start));
        }
    }
}
```

业务方接入只需要三步：

```xml
<!-- 业务方 pom.xml：只引 starter 一个坐标 -->
<dependency>
    <groupId>com.mall</groupId>
    <artifactId>mall-audit-spring-boot-starter</artifactId>
    <version>1.0.0</version>
</dependency>
```

```yaml
# 业务方 application.yml：覆盖 starter 的默认值
mall:
  audit:
    enabled: true
    exclude-patterns:
      - /actuator/**
    write-timeout: 800ms
    max-events-per-request: 50
```

```java
// 业务方自定义：声明同类型 Bean 即可整体替换 starter 的默认实现
@Configuration
public class AuditOverrideConfiguration {

    @Bean
    public AuditRecorder auditRecorder() {
        return event -> log.info("audit event: {}", event);
    }
}
```

注意第三段代码不需要任何额外条件注解——自动配置里的 `@ConditionalOnMissingBean` 负责让位。

## 九、排序、覆盖与演进

### 1. 自动配置之间的顺序

有些自动配置必须排在别人之后或之前，例如 Web 相关配置常需要排在 `WebMvcAutoConfiguration` 之后。可选手段有三类：

| 手段 | 写法 | 适用场景 |
|---|---|---|
| `@AutoConfiguration` 属性 | `@AutoConfiguration(after = WebMvcAutoConfiguration.class)`，另有 `before`、`beforeName`、`afterName` | 直接依赖目标类的编译期类型 |
| 专用注解 | `@AutoConfigureBefore`、`@AutoConfigureAfter` | 与 `@AutoConfiguration` 属性等价，老代码写法 |
| 全局次序 | `@AutoConfigureOrder(Ordered.HIGHEST_PRECEDENCE)` | 两个互不认识的自动配置之间约定先后 |

两个容易误解的点：

- **`before` / `after` 只影响 Bean 定义的注册顺序，不影响 Bean 的实例化顺序**。实例化顺序仍由依赖关系和 `@DependsOn` 决定。
- **组合注解场景用 `afterName` / `beforeName`**。`after`/`before` 的 `Class` 值是靠 ASM 读字节码才做到"类不在也不报错"的，写成组合注解后就失效了，只能写类名字符串。

### 2. 业务方怎么关掉不想要的自动配置

- 启动类注解：`@SpringBootApplication(exclude = AuditAutoConfiguration.class)`。
- 配置项：`spring.autoconfigure.exclude=com.mall.audit.autoconfigure.AuditAutoConfiguration`。
- 用属性总开关：`mall.audit.enabled=false` —— **对自定义 starter 来说，最友好的方式反而是提供一个显式开关**，不用让业务方去 `exclude` 你的类名。

### 3. 迁移与替换

如果你要改自动配置类的包名，或废弃旧类给出替代类，新建 `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.replacements`，一行一个"旧类=新类"映射，例如：

```text
com.mall.audit.autoconfigure.AuditAutoConfiguration=com.mall.audit.autoconfigure.core.AuditAutoConfiguration
```

同时 imports 清单里**只保留替换后的新类**。这样老应用里残留的 `exclude`、`before/after` 引用仍能被解析，避免升级直接启动失败。

### 4. 版本对齐

starter 本身不带 Spring Boot 版本管理职责。业务方只引 starter 时，依赖传递可能解析出与主工程不一致的 Spring Boot 版本。常见做法：

- 由业务方导入 Spring Boot BOM（`spring-boot-dependencies`）统一版本；
- 或在 starter 的 POM 里仅声明依赖、不指定 Spring Boot 相关版本，交给使用方的 BOM 管理；
- 发布时在 README 标注"已针对 Spring Boot x.y 验证"，并在 CI 里跑多版本兼容矩阵。

## 十、测试自定义 starter：ApplicationContextRunner

自动配置受用户配置、类路径、条件求值多重因素影响，直接把整个应用启动起来测既慢又不精确。Spring Boot 提供的 `ApplicationContextRunner` 专门解决这个问题，**每个测试只构造一个最小的、条件明确的上下文**。

```java
package com.mall.audit.autoconfigure;

import org.junit.jupiter.api.Test;
import org.springframework.boot.autoconfigure.AutoConfigurations;
import org.springframework.boot.test.context.FilteredClassLoader;
import org.springframework.boot.test.context.runner.ApplicationContextRunner;

import static org.assertj.core.api.Assertions.assertThat;

/**
 * 自动配置测试示意：不启动完整应用，只验证条件装配结果。
 */
class AuditAutoConfigurationTest {

    // 固定装配 AuditAutoConfiguration，后续每个用例在其上叠加条件
    private final ApplicationContextRunner runner = new ApplicationContextRunner()
            .withConfiguration(AutoConfigurations.of(AuditAutoConfiguration.class));

    @Test
    void 默认装配记录器() {
        runner.run(context -> assertThat(context).hasSingleBean(AuditRecorder.class));
    }

    @Test
    void 属性关闭时整体退避() {
        runner.withPropertyValues("mall.audit.enabled=false")
              .run(context -> assertThat(context).doesNotHaveBean(AuditRecorder.class));
    }

    @Test
    void 核心库缺失时安静跳过() {
        // FilteredClassLoader 在测试期隐藏指定类，模拟"C 类依赖未引入"的真实场景
        runner.withClassLoader(new FilteredClassLoader("com.mall.audit.core"))
              .run(context -> assertThat(context).doesNotHaveBean(AuditRecorder.class));
    }

    @Test
    void 用户自定义Bean优先() {
        runner.withUserConfiguration(AuditOverrideConfiguration.class)
              .run(context -> assertThat(context).hasSingleBean(AuditRecorder.class));
    }
}
```

三个补充：

- **Web 相关条件用 `WebApplicationContextRunner` 或 `ReactiveWebApplicationContextRunner`**，分别模拟 Servlet 与 Reactive 上下文，这样 `@ConditionalOnWebApplication(type = SERVLET)` 才会命中。
- **测试依赖**：`spring-boot-starter-test` 已含 JUnit 5、AssertJ、`ApplicationContextRunner` 等；测试代码放在 autoconfigure 模块的 `src/test/java`，属性类与自动配置类同包，便于覆盖包级逻辑。
- **`ApplicationContextRunner` 不支持在原生镜像（native image）测试中运行**——这是官方明确说明的限制，原生镜像场景改用集成测试。

## 十一、常见追问

**Q1：starter 和我自己写一个 `@Configuration` 然后让业务方 `@Import` 进来，有什么本质区别？**

自动发现与零配置。`@Import` 要求业务方知道你的类名、手动写进配置、还要处理顺序和条件；starter 通过 imports 清单自动发现，业务方只加一个依赖坐标，开关、覆盖、排除都有标准手段。

**Q2：为什么我的自动配置类根本没被加载？排查顺序是什么？**

1. 看 jar 里有没有 `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`，内容是否为**全限定类名**、有没有手误写成相对名；
2. 看自动配置类是否在 `com.xxx` 这类包下被组件扫描顺带扫到了——被扫描到会绕过条件评估时机，行为不可控，应避免；
3. 看是不是还停留在 `spring.factories` 的旧写法（Boot 3.0 起自动配置不再从那里加载）；
4. 打开 `--debug` 查看条件评估报告（CONDITIONS EVALUATION REPORT），每个条件"matched / did not match"及原因一目了然；
5. 检查调用方是否 `exclude` 了你的类，或属性开关是否为 `false`。

**Q3：我写了 `@ConditionalOnMissingBean`，为什么没退避？**

三种常见原因：

- 注解写在了**业务方自己的配置类**上，而不是自动配置类上——评估时机在用户 Bean 之前，永远"没看到"；
- `@Bean` 方法返回的是接口，而业务方按实现类声明 Bean，类型判断对不上——返回类型尽量写具体；
- 自动配置类与用户配置类被同一轮扫描顺序打乱（例如自动配置类被业务方 `@ComponentScan` 扫到）——自动配置类必须只由 imports 清单加载。

**Q4：starter 里能放 `@Component` 和 `@ComponentScan` 吗？**

不能。官方要求自动配置类不得开启组件扫描，需要额外组件用 `@Import` 精确引入，或者直接在配置类里用 `@Bean` 方法声明。`@ComponentScan` 会把调用方或第三方包里的类扫进来，轻则重复注册，重则覆盖业务方 Bean。

**Q5：单模块还是双模块？**

看有没有"可选依赖"和"多种风味"。只有一个核心库、没有可选特性 → 单模块 starter 足够；核心库存在多个可选集成（如 Redis、JDBC 两种实现）→ 双模块，让业务方按需挑 starter，核心契约模块只发布一份。

**Q6：为什么不建议 starter 以 `spring-boot-` 开头，key 不能用 `spring.*`？**

官方可能未来对同类能力提供官方 starter，命名撞车后无法共存；`spring.*`、`server.*`、`management.*` 等命名空间由官方维护，官方调整时不会考虑你的兼容性，自行占用会带来升级风险。

**Q7：自动配置类还需要再标 `@Configuration` 吗？**

不需要。`@AutoConfiguration` 已元注解 `@Configuration(proxyBeanMethods = false)`，再标一次是冗余；而且重复标注可能让人误以为它走组件扫描路径。

**Q8：一个 starter 可以同时服务 Servlet 和 Reactive 应用吗？**

可以，但必须把所有依赖 Web 类型的分支拆成独立的静态内部配置类，用 `@ConditionalOnWebApplication(type = ...)` 隔离，并且 `@ConditionalOnClass` 要用 `name` 字符串形式，确保在缺少 Servlet API 的 Reactive 工程中这个类不会被提前加载。

**Q9：自定义 starter 怎么升级到 Spring Boot 4？**

两个必查项：一是确认自动配置只通过 imports 清单注册（不要再有 `spring.factories` 里的 `EnableAutoConfiguration` 条目）；二是核对模块命名与依赖坐标是否与目标版本官方文档一致。本文代码基于 4.2.0 文档与 Javadoc 核对，核心注解包名未变。

**Q10：自动配置为什么比业务代码启动还慢？**

很可能是没有 `spring-boot-autoconfigure-processor` 生成的 `spring-autoconfigure-metadata.properties`，导致 Spring Boot 必须逐个解析所有候选自动配置类的条件注解才能排除。加上处理器后，不匹配的类在元数据阶段就被过滤掉。

## 十二、踩坑清单

| 现象 | 真实原因 | 修法 |
|---|---|---|
| 引了依赖但配置类不生效 | imports 清单缺失、写错类名，或仍是 `spring.factories` 旧写法 | 补 `META-INF/spring/...AutoConfiguration.imports`，全限定名逐行写 |
| 业务方自定义 Bean 没生效 | 自动配置类被组件扫描、`@ConditionalOnMissingBean` 写错位置 | 自动配置类移出扫描范围；条件只写在自动配置类 |
| 没有核心库也启动了自动配置 | autoconfigure 模块的核心库依赖没标 optional | 该依赖加 `<optional>true</optional>`，条件用 `@ConditionalOnClass(name=...)` |
| 非 Web 工程启动报 `NoClassDefFoundError` | `@ConditionalOnClass` 写在 `@Bean` 方法上，返回类型提前加载 | 拆到独立的静态内部 `@Configuration` 类，类级隔离 |
| IDE 没有 `mall.audit.*` 补全 | 没配 `spring-boot-configuration-processor`，或显式 `annotationProcessorPaths` 时漏列 | 处理器加入编译路径；核对 `spring-configuration-metadata.json` |
| 配置项不生效但没报错 | 属性类没注册（缺 `@EnableConfigurationProperties`），或 prefix 写成驼峰 | 补注册；prefix 统一 kebab-case |
| starter 模块里写了配置类 | 模块职责混乱 | 配置类全部移入 autoconfigure 模块，starter 只留 POM |
| 启动耗时明显变长 | 缺 `spring-autoconfigure-metadata.properties` | 加 `spring-boot-autoconfigure-processor`（compiler plugin 3.12.0+） |
| 改名后老工程启动失败 | `exclude`、`before/after` 仍引用旧类名 | 配 `AutoConfiguration.replacements` 映射，imports 只留新类 |
| Web 配置把 Reactive 工程搞挂 | 未按 Web 类型隔离，或 `@ConditionalOnClass` 用了 `value` 引用了 Servlet 类 | 内部类隔离 + `name` 字符串 + `@ConditionalOnWebApplication(type=...)` |

## 十三、选择建议与最佳实践

| 场景 | 推荐做法 |
|---|---|
| 能力简单、无可选依赖 | 单模块 `xxx-spring-boot-starter`，内部直接放自动配置类与 imports |
| 有可选底层实现或多个风味 | 双模块：`xxx-spring-boot`（autoconfigure）+ 多个 `xxx-*-starter` |
| 自动配置依赖外部中间件 | 追加 `xxx-spring-boot-starter-test`，提供内存替身自动配置 |
| 只有一个 Bean 要注册 | 仍按 starter 规范：`@AutoConfiguration` + `@ConditionalOnMissingBean` + imports，别只写 `@Component` |
| 需要全局开关 | 给一个自有命名空间下的布尔属性 + `@ConditionalOnProperty(matchIfMissing = true)` |
| 需要覆盖默认实现 | 只依赖 `@ConditionalOnMissingBean`，不要做任何"强制覆盖" |

最佳实践清单：

1. **starter 只放依赖，代码放 autoconfigure 模块**。这是官方原文级别的约束，也是最容易被违反的一条。
2. **每个对外 Bean 默认加 `@ConditionalOnMissingBean`**。让业务方有随时接管的能力，starter 只提供合理默认值。
3. **每个自动配置类默认加 `@ConditionalOnClass`**。核心库不在时安静退避，不抛 `ClassNotFoundException`。
4. **自动配置类放进专属包，绝不参与组件扫描**，类内不写 `@ComponentScan`，需要导入用 `@Import`。
5. **配置 key 用自有前缀**，字段写 Javadoc，生成并检查配置属性元数据。
6. **Web/Reactive/Servlet 分支用静态内部类隔离**，`@ConditionalOnClass` 一律用 `name` 字符串形式。
7. **只加真正必要的依赖**，可选依赖标记 `optional`，starter 不塞可选依赖。
8. **写 `ApplicationContextRunner` 测试**，至少覆盖：默认装配、属性关闭、类缺失、用户覆盖四种场景。
9. **排序依赖用 `afterName` / `beforeName`**，避免与其他 starter 产生编译期强耦合。
10. **版本对齐交给调用方的 BOM**，README 标注已验证的 Spring Boot 版本范围。

## 十四、总结

把自定义 starter 拆成四层来理解，所有细节就都有归属：

- **依赖层**：starter 是空 jar，只做依赖聚合，必须直接或间接依赖 `spring-boot-starter`，不塞可选依赖。
- **发现层**：自动配置类只能通过 `AutoConfiguration.imports` 清单加载；`spring.factories` 的自动配置注册在 Boot 3.0 起已失效；`@AutoConfiguration` 自带 `@Configuration(proxyBeanMethods = false)`。
- **条件层**：类、Bean、属性、资源、Web、SpEL 六类条件构成完整工具箱；类条件要防提前加载，Bean 条件只写在自动配置类上，排序只影响 Bean 定义注册顺序。
- **契约层**：自有命名空间的 `@ConfigurationProperties` + 元数据 + 校验 + 显式开关 + 替换映射，构成对业务方稳定、可覆盖、可演进的接口面。

真正需要记住的判断只有一句：**starter 的价值不在于替你写了多少配置，而在于它默认生效、随时可关、能被你自己的 Bean 无缝替换**。做到这三点，才是一个合格的 Spring Boot starter。

参考：

- [Spring Boot Reference：Creating Your Own Auto-configuration](https://docs.spring.io/spring-boot/reference/features/developing-auto-configuration.html)
- [Spring Boot 4.2.0 API：`@AutoConfiguration`](https://docs.spring.io/spring-boot/4.2/api/java/org/springframework/boot/autoconfigure/AutoConfiguration.html)
- [Spring Boot 4.2.0 API：`@EnableConfigurationProperties`](https://docs.spring.io/spring-boot/4.2/api/java/org/springframework/boot/context/properties/EnableConfigurationProperties.html)
- [Spring Boot 3.0 Migration Guide](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-3.0-Migration-Guide)

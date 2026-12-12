---
title: Spring Boot 过滤器、拦截器与监听器工程实践：归属契约、执行顺序与注册边界
date: 2026-12-12
category: 后端开发
cover: /covers/backend.svg
tags: [java, spring-boot, spring-mvc, servlet, filter, interceptor, listener]
excerpt: "过滤器、拦截器、监听器经常被放在同一张面试题里对比，但它们根本不是同一个抽象层的三个选项：一个属于 Servlet 规范、一个属于 Spring MVC、一个属于容器事件。把这层归属搞清楚，执行顺序、能不能改 request、能不能拿到 handler、@Order 为什么失效、异步请求为什么丢了 MDC，全都能推出来。"
---

# Spring Boot 过滤器、拦截器与监听器工程实践：归属契约、执行顺序与注册边界

<img src="/images/posts/spring-boot-filter-interceptor-listener-engineering-knowledge-map.png" alt="Spring Boot 过滤器、拦截器与监听器工程实践：归属契约、执行顺序与注册边界知识串联图" style="border-radius: 10px;" />

过滤器、拦截器、监听器经常被放在同一张面试题里对比，但它们根本不是同一个抽象层的三个选项：一个属于 Servlet 规范、一个属于 Spring MVC、一个属于容器事件。把这层归属搞清楚，执行顺序、能不能改 request、能不能拿到 handler、`@Order` 为什么失效、异步请求为什么丢了 MDC，全都能推出来。

## 一、先说结论：三个组件分属三套契约

工程里最常见的错误不是"用错了 API"，而是**把三个组件当成可以互相替代的东西**。想给所有请求加 traceId，写成拦截器就会发现静态资源、上传、错误页全都漏了；想在拦截器里给 body 做解密，就会发现 body 已经被读走了；想在 `ServletContextListener` 里注入一个 Service，就会遇到 `NullPointerException` 或者启动顺序错乱。

先把三者的户口本对清楚：

| 维度 | Filter（过滤器） | Interceptor（拦截器） | Listener（监听器） |
|---|---|---|---|
| 归属规范 | Jakarta Servlet 规范（`jakarta.servlet.Filter`） | Spring MVC（`org.springframework.web.servlet.HandlerInterceptor`） | Jakarta Servlet 规范（`jakarta.servlet.*Listener`） |
| 作用对象 | 所有经过容器的请求，包括静态资源、Servlet、错误页 | 被 `HandlerMapping` 解析出来的 handler，通常就是 Controller 方法 | 应用、请求、会话的**生命周期事件**，不是请求处理链 |
| 触发时机 | `DispatcherServlet` 之前（以及之后返回时） | `DispatcherServlet` 内部，handler 执行前后 | 事件发生时，可能是启动期、请求边界、会话过期 |
| 能否替换 request/response | **能**，可以把包装对象传给 `chain.doFilter` | 不能，只能读和往 attribute 里塞东西 | 不能，监听器不参与请求处理 |
| 能否拿到 handler | 不能，此时 handler 还没解析 | **能**，`preHandle` 第三个参数就是 handler | 不能 |
| 谁来排序 | 容器按注册顺序，Boot 用 `@Order` / `Ordered` / `FilterRegistrationBean#setOrder` | Spring 用 `InterceptorRegistration#order`（默认 0），由 `OrderComparator` 排序 | 一般不排序，按事件语义各司其职 |
| 能否注入 Spring Bean | 能，但**初始化极早**，需谨慎（见 8.2） | 能，本身就是容器里的 Bean | 能，但 `ServletContextListener` 回调时间点太早 |
| 中断请求的方式 | 不调用 `chain.doFilter` 即可 | `preHandle` 返回 `false` | 没有中断能力 |

一句话记法：**Filter 管"进出容器的所有流量"，Interceptor 管"某个 Controller 方法的前后"，Listener 管"某个事件发生了"**。三者不是替代关系，是三层不同粒度的钩子。

本文以 Spring Boot 4.2.0、Spring Framework 7.1.0、Jakarta Servlet 6.1（Tomcat 11.0.x / Jetty 12.1.x）为事实基线，官方文档核对日期为 **2026-12-12**。Spring Boot 3.x 与 4.x 在这三个组件的核心契约上一致，差异主要在注册注解与包路径（见 6.4），跨大版本升级前请以项目对应版本文档复核。

## 二、一次请求的完整执行顺序

顺序不是背出来的，是"谁在谁的调用栈里"决定的。Filter 在 `DispatcherServlet` 外层，Interceptor 在 `DispatcherServlet` 内部，Listener 只响应事件。

```mermaid
sequenceDiagram
    participant C as 客户端
    participant F as Filter 链
    participant D as DispatcherServlet
    participant I as Interceptor 链
    participant H as Controller
    C->>F: HTTP 请求
    F->>F: doFilter 前置逻辑（可替换 request/response）
    F->>D: chain.doFilter 放行
    D->>I: preHandle（顺序执行）
    I-->>D: 返回 true 才继续
    D->>H: HandlerAdapter 调用 handler
    H-->>D: 响应体已写入 / 返回 ModelAndView
    D->>I: postHandle（逆序执行）
    Note over D,I: 视图渲染
    D->>I: afterCompletion（逆序执行，异常也会走到）
    D-->>F: 返回
    F->>F: doFilter 后置逻辑（finally 清理）
    F-->>C: HTTP 响应
```

把这张图里容易出错的四个点单独挑出来：

1. **Filter 的后置逻辑在 `chain.doFilter` 返回之后**，也就是说它在 `afterCompletion` 之后执行。想在"响应写完那一刻"打点，Filter 才是最后一道。
2. **`postHandle` 在 handler 返回后、视图渲染前**。REST 接口用 `@ResponseBody` 时，响应体往往在 `HandlerAdapter` 里就写完了，此时改 `ModelAndView` 没意义，改响应头要趁早 —— 见 4.3 的异步部分还有更狠的坑。
3. **`afterCompletion` 严格逆序**，而且只有 `preHandle` 返回过 `true` 的拦截器才会被回调（源码里靠 `interceptorIndex` 记录，见 4.2）。
4. **Listener 的 `requestInitialized` / `requestDestroyed` 包住整条 Filter 链**，但 `ServletContextListener` 的回调发生在应用启动/关闭期，跟请求无关。

## 三、Filter：Servlet 规范的最外层，五个 DispatcherType

Filter 的能力边界由 Servlet 规范定义，不是 Spring 定义的。理解这一点，就能解释"为什么我的 Filter 在 `/error` 里没执行"。

### 3.1 五个 DispatcherType 决定"哪些分派会进 Filter"

`jakarta.servlet.DispatcherType` 一共五个值，它决定容器的这次分派要不要走你的 Filter：

| DispatcherType | 触发场景 | 工程含义 |
|---|---|---|
| `REQUEST` | 浏览器/客户端直接发起的那次请求 | 默认场景，绝大多数 Filter 只配这个 |
| `FORWARD` | `RequestDispatcher.forward()` 服务端转发 | Spring MVC 的 `forward:` 视图、JSP 转发 |
| `INCLUDE` | `RequestDispatcher.include()` 包含 | 页面片段包含，现代 REST 项目少用 |
| `ASYNC` | 异步请求完成后容器做的第二次分派 | `Callable`、`DeferredResult`、WebFlux 之外的 MVC 异步接口 |
| `ERROR` | 容器处理错误页（`sendError` / 抛异常后） | `/error` 端点、自定义 ErrorPage |

两个官方明确的结论，直接决定你的配置：

> Note that the default `FilterRegistrationBean` does not include the `ERROR` dispatcher type.

也就是说，**用 `FilterRegistrationBean` 注册的 Filter 默认不会进 `ERROR` 分派**。想让全局异常页也带上 traceId 或耗时统计，必须显式加：

```java
@Bean
public FilterRegistrationBean<TraceIdFilter> traceIdFilter() {
    FilterRegistrationBean<TraceIdFilter> bean = new FilterRegistrationBean<>(new TraceIdFilter());
    // 显式放开全部五种分派：REQUEST 首次进入、ASYNC 异步二次分派、ERROR 错误页
    bean.setDispatcherTypes(EnumSet.allOf(DispatcherType.class));
    bean.setOrder(Ordered.HIGHEST_PRECEDENCE + 10);
    return bean;
}
```

而**作为 Spring Bean 自动注册的 Filter 默认映射到 `/*`**，这条来自 Spring Boot 官方文档：

> Filters map to `/*`.

### 3.2 Filter 的两个硬能力：替换对象、覆盖全部流量

Filter 之所以不可替代，只因为两件事：

**第一，它能替换 `request` / `response` 对象。** 这就是"在 Controller 之前把 body 读出来做验签"、"给响应统一加密"、"包装成可重复读取的请求"这些需求的唯一正确落点：

```java
public class BodyCachingFilter extends OncePerRequestFilter {

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain chain) throws ServletException, IOException {
        // 原始流只能读一次，包装成可缓存对象后向下传递，下游才能再次读到 body
        ContentCachingRequestWrapper wrapped = new ContentCachingRequestWrapper(request);
        try {
            chain.doFilter(wrapped, response);
        } finally {
            // 请求结束后才能拿到完整 body，此时适合做审计落库
            byte[] body = wrapped.getContentAsByteArray();
            audit(request.getRequestURI(), body.length);
        }
    }
}
```

注意这里是**把包装对象传给 `chain.doFilter`**。如果只 `new` 了一下又继续传原始 `request`，下游读到的还是原始流，包装等于白做 —— 这是新手最常踩的一个坑。

**第二，它覆盖的流量比 Interceptor 大。** 静态资源、`/actuator/**`、上传下载、`/error`、非 Spring MVC 的 Servlet 映射，全都经过 Filter。所以"全站 traceId"、"全站访问日志"、"全站 CORS"这类需求必须以 Filter 为落点，写成 Interceptor 就天然漏一半流量。

反过来说，Filter 拿不到 handler，所以**所有依赖"我要知道是哪个方法"的逻辑都不该写在 Filter 里**。Spring 官方在 `HandlerInterceptor` 的 Javadoc 里给过明确的分工建议：

> As a basic guideline, fine-grained handler-related preprocessing tasks are candidates for HandlerInterceptor implementations... On the other hand, a Filter is well-suited for request content and view content handling, like multipart forms and GZIP compression.

同一段 Javadoc 还有一条安全提醒值得抄进代码评审清单：

> Interceptors are not ideally suited as a security layer due to the potential for a mismatch with annotated controller path matching.

**鉴权不要只靠拦截器的 `addPathPatterns`。** URL 模式与实际 `@RequestMapping` 之间存在匹配差异（路径变量、后缀匹配、编码差异），生产项目应该交给 Spring Security 的 Filter 链，或者至少在 Filter 层做一次兜底校验。

### 3.3 OncePerRequestFilter 到底保证了什么

`OncePerRequestFilter` 是 Spring 提供的 Filter 基类，几乎每个自定义 Filter 都该继承它。但它保证的东西经常被误读，官方 Javadoc 原文是：

> Filter base class that aims to guarantee a single execution per request dispatch, on any servlet container.

关键词是 **per request dispatch**（每次分派），不是 per request（每个请求）。一个 `REQUEST` 分派 + 一个 `ASYNC` 分派，在容器看来是两次分派，可能跑在两个线程上，你的 Filter 可能被执行两次。

它的实现方式是把"已过滤"标记塞进 request attribute，属性名是：

> The default implementation takes the configured name of the concrete filter instance and appends `.FILTERED`.

三个开关必须记住默认值：

| 方法 | 默认返回值 | 效果 |
|---|---|---|
| `shouldNotFilter(request)` | `false` | 默认对所有请求都过滤，返回 `true` 表示跳过 |
| `shouldNotFilterAsyncDispatch()` | `true` | **默认跳过 ASYNC 分派**，异步接口第二次分派不会再进 Filter |
| `shouldNotFilterErrorDispatch()` | `true` | **默认跳过 ERROR 分派**，错误页不会进 Filter |

这解释了一个高频现象：**异步接口里 traceId 和 MDC 丢了**。因为默认配置下 ASYNC 分派根本不进 Filter，而新线程的 MDC 是空的。修法是显式声明"我需要参与每一次分派"：

```java
@Override
protected boolean shouldNotFilterAsyncDispatch() {
    // 返回 false：ASYNC 分派也要进入，用于在新线程里重新绑定 MDC / ThreadLocal
    return false;
}
```

判断当前处于哪种分派，用基类给的两个静态方法：`isAsyncDispatch(request)` 区分首次请求和异步回流，`isAsyncStarted(request)` 判断请求是否已进入异步模式。

## 四、Interceptor：Spring MVC 的 handler 级钩子

Interceptor 的价值在于它**知道自己在处理哪个方法**。`preHandle` 的第三个参数就是 handler，类型通常是 `HandlerMethod`，能拿到方法、类、注解、参数 —— 这些是 Filter 永远拿不到的信息。

### 4.1 三个方法的契约

| 方法 | 调用时机 | 返回值/参数语义 |
|---|---|---|
| `preHandle` | `HandlerMapping` 已确定 handler，`HandlerAdapter` 尚未调用 | 返回 `true` 放行；返回 `false` 表示"响应我已经写完了"，`DispatcherServlet` 直接返回不调用 handler |
| `postHandle` | handler 执行成功之后、视图渲染之前 | 可往 `ModelAndView` 塞模型；REST 场景通常没用（响应已写） |
| `afterCompletion` | 视图渲染完成后，**任何结果都会调用**（成功、异常） | 适合做资源清理、耗时统计；`ex` 参数不含已被异常解析器处理掉的异常 |

三条来自 Javadoc 的精确表述，建议直接记住：

1. `preHandle` 返回 `false` 时，"DispatcherServlet assumes that this interceptor has already dealt with the response itself" —— **你必须自己写响应**，否则客户端拿到的是 200 空响应。
2. `postHandle` "getting applied in inverse order of the execution chain"，逆序。
3. `afterCompletion` "Will only be called if this interceptor's preHandle method has successfully completed and returned true!"，并且同样逆序，"so the first interceptor will be the last to be invoked"。

### 4.2 短路与逆序：afterCompletion 到底什么时候被调用

这是面试和线上事故都爱考的点。看 Spring 7.1 的实际源码（`HandlerExecutionChain`）比背结论可靠：

```java
boolean applyPreHandle(HttpServletRequest request, HttpServletResponse response) throws Exception {
    for (int i = 0; i < this.interceptorList.size(); i++) {
        HandlerInterceptor interceptor = this.interceptorList.get(i);
        if (!interceptor.preHandle(request, response, this.handler)) {
            // 短路：立刻对"已经放行过"的拦截器回调 afterCompletion，异常参数为 null
            triggerAfterCompletion(request, response, null);
            return false;
        }
        this.interceptorIndex = i; // 只有返回 true 才推进游标
    }
    return true;
}
```

`interceptorIndex` 是理解全部行为的钥匙：

- 它记录"最后一个 `preHandle` 返回 `true` 的拦截器下标"。
- `triggerAfterCompletion` 从 `interceptorIndex` 往回遍历到 0，所以**没通过 `preHandle` 的拦截器不会收到 `afterCompletion`**。
- `applyPostHandle` 从末尾往前遍历，所以**所有拦截器都会被调用 `postHandle`**（包括 `preHandle` 返回 `false` 之前那些？不，短路时根本走不到 `applyPostHandle`）。
- `triggerAfterCompletion` 内部对每个 `afterCompletion` 包了 `try/catch (Throwable)`，**只打 error 日志，不往外抛**。

最后这条极其重要：**在 `afterCompletion` 里写清理逻辑，抛异常会被静默吞掉**。ThreadLocal 没清干净、连接没关掉，日志里只有一行不起眼的 error，很容易被忽略。

### 4.3 异步请求：三件套与"消失的 afterCompletion"

Spring MVC 的异步不是"多开个线程"这么简单，它改变了整个回调契约。`AsyncHandlerInterceptor` 的 Javadoc 说得很清楚：

> When a handler starts an asynchronous request, the DispatcherServlet exits without invoking postHandle and afterCompletion... `afterConcurrentHandlingStarted` is invoked instead.

完整行为可以归纳成一张表：

| 阶段 | 同步请求 | 异步请求（`Callable` / `DeferredResult`） |
|---|---|---|
| 首次 `REQUEST` 分派 | `preHandle` → handler → `postHandle` → `afterCompletion` | `preHandle` → handler 启动异步 → `afterConcurrentHandlingStarted`（替代 `postHandle`/`afterCompletion`）→ 主线程释放 |
| 异步完成后的 `ASYNC` 分派 | 不存在 | `preHandle` → `postHandle` → `afterCompletion` **再走一遍** |
| 超时 / 网络错误 | 不存在 | 容器**不做分派**，`postHandle` 与 `afterCompletion` 都不会被调用 |

两个工程结论：

1. **异步接口的拦截器会被调用两次 `preHandle`**。如果 `preHandle` 里有"扣减配额"、"记录访问次数"这类有副作用的逻辑，必须用 `isAsyncDispatch(request)` 过滤掉第二次。
2. **超时/断连场景没有任何回调**。要统计这类请求，得在 `preHandle` 里向 `WebAsyncManager` 注册 `CallableProcessingInterceptor` / `DeferredResultProcessingInterceptor`。官方给出的做法就是："register to track an asynchronous request through the `registerCallbackInterceptor` and `registerDeferredResultInterceptor` methods on `WebAsyncManager`"，并且建议"in `preHandle` regardless of whether async request processing will start"。

## 五、Listener：九种官方监听器全清单

Servlet 规范的监听器是**事件回调**，不是请求钩子。面试常问"监听器有哪几种"，完整答案是按事件源分三类、共九个接口（外加一个异步专用的 `AsyncListener`）：

| 事件源 | 接口 | 触发事件 | 典型用途 |
|---|---|---|---|
| 应用上下文 | `ServletContextListener` | 上下文初始化、销毁 | 启动预热、关闭时释放资源、打印启动横幅 |
| 应用上下文 | `ServletContextAttributeListener` | `ServletContext` attribute 增删改 | 极少用，动态注册场景 |
| 请求 | `ServletRequestListener` | 请求进入、离开应用作用域 | 请求级 MDC 绑定、请求计数 |
| 请求 | `ServletRequestAttributeListener` | request attribute 增删改 | 调试用，生产少用（性能敏感） |
| 会话 | `HttpSessionListener` | 会话创建、销毁 | 在线人数、会话总量指标、过期清理 |
| 会话 | `HttpSessionAttributeListener` | session attribute 增删改 | 登录态变更审计 |
| 会话 | `HttpSessionIdListener` | 会话 ID 变更（`changeSessionId()`） | 防会话固定攻击后的追踪 |
| 会话 | `HttpSessionBindingListener` | 对象被绑定/解绑到会话 | **由被绑定的对象自己实现**，不是全局监听器 |
| 会话 | `HttpSessionActivationListener` | 会话钝化（passivate）/ 活化（activate） | 集群会话复制、序列化前后处理 |
| 异步 | `AsyncListener` | 异步开始/完成/超时/出错 | 通过 `AsyncContext#addListener` 注册，**不走容器注册** |

三个容易答错的地方：

1. **`HttpSessionBindingListener` 与 `HttpSessionAttributeListener` 不是一回事**。前者由"被放进 session 的那个对象"实现，只有它自己被绑定/解绑时收到通知；后者是全局监听器，任何 attribute 变化都通知。
2. **`AsyncListener` 不算"容器注册的监听器"**。它挂在 `AsyncContext` 上，生命周期跟随一次异步请求，不能通过 `ServletListenerRegistrationBean` 注册。
3. **`HttpSessionListener#sessionDestroyed` 分不清"主动登出"还是"超时过期"**。要区分只能自己往 session 里放标记，或者干脆不用它做业务逻辑。

## 六、注册方式：Boot 里一共有五种写法

同一件事有多种注册方式，是"配置不生效"类问题的主要来源。按"控制力从弱到强"排一下。

### 6.1 Filter 作为 Bean 自动注册

```java
@Component
@Order(Ordered.HIGHEST_PRECEDENCE + 10) // 排序写在 Filter 类上，不是 @Bean 方法上
public class TraceIdFilter extends OncePerRequestFilter { /* ... */ }
```

官方规则：

> Any Servlet, Filter, or servlet `*Listener` instance that is a Spring bean is registered with the embedded container.

默认 URL 映射是 `/*`，默认 order 是 `Ordered.LOWEST_PRECEDENCE`（不写 `@Order` 时的容器行为），所以**不排序时执行顺序基本不可预期**。

这里有个反直觉的坑，官方专门用一句话警告：

> **You cannot configure the order of a Filter by annotating its bean method with `@Order`.**

`@Bean @Order` 组合是无效的 —— `@Order` 作用在类上才被识别。改不动 Filter 类（比如第三方库的 Filter）时，只能退回 `FilterRegistrationBean#setOrder` 或 `@FilterRegistration(order = ...)`。

### 6.2 FilterRegistrationBean：完全控制

需要指定 URL pattern、dispatcher type、init 参数、顺序时，用它：

```java
@Bean
public FilterRegistrationBean<ApiSignFilter> apiSignFilter() {
    FilterRegistrationBean<ApiSignFilter> bean = new FilterRegistrationBean<>(new ApiSignFilter());
    bean.addUrlPatterns("/api/*");                                  // 只拦业务接口
    bean.setOrder(OrderedFilter.REQUEST_WRAPPER_FILTER_MAX_ORDER);  // 包装 request 的过滤器不应晚于 0
    bean.setDispatcherTypes(EnumSet.of(DispatcherType.REQUEST, DispatcherType.ASYNC, DispatcherType.ERROR));
    bean.setAsyncSupported(true);                                   // 异步接口必须显式打开
    return bean;
}
```

排序上有一条官方约束必须遵守：

> Filters that wrap the servlet request should be ordered less than or equal to `REQUEST_WRAPPER_FILTER_MAX_ORDER`.

即包装类 Filter 的 order 应 ≤ `0`（`OrderedFilter.REQUEST_WRAPPER_FILTER_MAX_ORDER` 的值就是 `0`）。配套的另一条警告：

> Avoid configuring a filter that reads the request body at `Ordered.HIGHEST_PRECEDENCE`, since it might go against the character encoding configuration of your application.

**读 body 的 Filter 不要抢到最前面**，否则字符编码还没设置，读出来就是乱码。这类 Filter 应该排在 `CharacterEncodingFilter` 之后、业务 Filter 之前。

### 6.3 @WebFilter + @ServletComponentScan

```java
@WebFilter(urlPatterns = "/legacy/*", dispatcherTypes = DispatcherType.REQUEST)
public class LegacyCompatFilter implements Filter { /* ... */ }

@SpringBootApplication
@ServletComponentScan("com.example.web.filter") // 只对嵌入式容器有效
public class Application { /* ... */ }
```

官方限定条件很明确："`@ServletComponentScan` has no effect in a standalone container"。打成 WAR 部署到外部 Tomcat 时，靠容器自身的发现机制，不需要也不应该加这个注解。

### 6.4 @FilterRegistration / @ServletRegistration（4.x 新写法）

Spring Boot 4 提供了注解注册的替代方案，官方表述是：

> If you prefer annotations over `ServletRegistrationBean` and `FilterRegistrationBean`, you can also use `@ServletRegistration` and `@FilterRegistration` as an alternative.

```java
@FilterRegistration(urlPatterns = "/api/*", order = 20) // 注解里直接给 order，避免 @Order 失效的坑
public class ApiSignFilter extends OncePerRequestFilter { /* ... */ }
```

如果你的项目还在 Spring Boot 3.x，这套注解不存在，请用 `FilterRegistrationBean` 或 `@WebFilter`。

### 6.5 Listener 的注册

两种方式，能力对等：

```java
// 方式一：作为 Bean 自动注册（推荐，能享受依赖注入）
@Component
public class SessionMetricsListener implements HttpSessionListener { /* ... */ }

// 方式二：需要设顺序/禁用时用注册 Bean
@Bean
public ServletListenerRegistrationBean<SessionMetricsListener> sessionMetricsListener() {
    ServletListenerRegistrationBean<SessionMetricsListener> bean =
            new ServletListenerRegistrationBean<>(new SessionMetricsListener());
    bean.setOrder(10);
    return bean;
}
```

想确认实际注册情况，把 Web 相关日志打到 debug：

> To see the order of every `Filter` in your application, enable debug level logging for the `web` logging group (`logging.level.web=debug`).

启动日志会打印每个 Filter 的 order 与 URL patterns —— 排查"顺序不对"时，这比翻源码快得多。

### 6.6 拦截器的注册与排序

拦截器必须注册到 `HandlerMapping` 上，标准写法是实现 `WebMvcConfigurer`：

```java
@Configuration(proxyBeanMethods = false)
public class WebMvcConfig implements WebMvcConfigurer {

    private final AuthInterceptor authInterceptor;
    private final CostInterceptor costInterceptor;

    public WebMvcConfig(AuthInterceptor authInterceptor, CostInterceptor costInterceptor) {
        this.authInterceptor = authInterceptor;
        this.costInterceptor = costInterceptor;
    }

    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        registry.addInterceptor(authInterceptor)
                .addPathPatterns("/api/**")
                .excludePathPatterns("/api/public/**", "/api/health") // 白名单显式写出
                .order(10);                                           // 数字小的先执行
        registry.addInterceptor(costInterceptor)
                .addPathPatterns("/api/**")
                .order(20);                                           // 耗时统计放在鉴权之后
    }
}
```

排序依据不是注册顺序，而是 `order` 值：`InterceptorRegistration#order` 的默认值是 `0`，"Specify an order position to be used. Default is 0."。Spring 7.1 的 `InterceptorRegistry#getInterceptors()` 里用 `OrderComparator` 排序：

```java
protected List<Object> getInterceptors() {
    return this.registrations.stream()
            .sorted(INTERCEPTOR_ORDER_COMPARATOR)   // 按 order 升序，相等时保持注册顺序（稳定排序）
            .map(InterceptorRegistration::getInterceptor)
            .toList();
}
```

推论：**不写 `order` 时全部是 0，顺序退化为注册顺序**；一旦其中一个写了 `20`，它就会排到所有默认 0 的拦截器之后，哪怕它先注册。团队里混着写和不写，顺序就会变成玄学 —— 建议全部显式写出。

顺带一个 7.0 之后的新能力：`includeHttpMethods` / `excludeHttpMethods`（Javadoc 标注 "Since: 7.0"），可以按 HTTP 方法过滤，不必再在 `preHandle` 里手写 `if (GET.equals(...))`。更早的版本只能自己判断。

## 七、真实示例：traceId、耗时、鉴权、会话统计

把上面所有知识点落成一个能跑的组合。场景：多租户 SaaS 的 API 网关层，需要全站 traceId、接口耗时、登录态校验、在线会话统计。

### 7.1 TraceIdFilter：全站请求标识（Filter，最早）

```java
/**
 * 全站 traceId 过滤器。
 * 放在 Filter 层而不是拦截器的原因：静态资源、/error、非 MVC 的 Servlet 也要有 traceId。
 */
@Component
@Order(Ordered.HIGHEST_PRECEDENCE + 10) // 抢在业务过滤器之前，但晚于字符编码/请求包装类
public class TraceIdFilter extends OncePerRequestFilter {

    private static final String TRACE_HEADER = "X-Trace-Id";
    private static final String MDC_KEY = "traceId";

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain chain) throws ServletException, IOException {
        // 上游网关通常已经生成 traceId，透传比重建更有价值
        String traceId = request.getHeader(TRACE_HEADER);
        if (traceId == null || traceId.isBlank()) {
            traceId = UUID.randomUUID().toString().replace("-", "").substring(0, 16);
        }
        MDC.put(MDC_KEY, traceId);
        response.setHeader(TRACE_HEADER, traceId); // 回写给调用方，便于对账
        try {
            chain.doFilter(request, response);
        } finally {
            // 必须清理：容器线程池会复用线程，不清理等于污染下一个请求的日志
            MDC.remove(MDC_KEY);
        }
    }

    @Override
    protected boolean shouldNotFilterAsyncDispatch() {
        // 异步分派发生在另一个线程，MDC 是空的，必须让它进来重新绑定
        return false;
    }
}
```

### 7.2 AuthInterceptor：登录态与租户上下文（Interceptor，能拿到 handler）

```java
/**
 * 鉴权拦截器：校验 token、绑定租户上下文。
 * 只处理 HandlerMethod（Controller 方法），静态资源等直接放行。
 */
@Component
public class AuthInterceptor implements HandlerInterceptor {

    private static final String TENANT_ATTR = "tenantId";
    private final TokenService tokenService;

    public AuthInterceptor(TokenService tokenService) {
        this.tokenService = tokenService;
    }

    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler)
            throws Exception {
        // 静态资源会走到 ResourceHttpRequestHandler，不是 HandlerMethod，直接放行
        if (!(handler instanceof HandlerMethod handlerMethod)) {
            return true;
        }
        // 异步二次分派（ASYNC）会再进一次 preHandle，避免重复扣减配额/重复写审计
        if (DispatcherType.ASYNC.equals(request.getDispatcherType())) {
            return true;
        }

        String token = request.getHeader("Authorization");
        Claims claims = tokenService.parse(token);
        if (claims == null) {
            // 返回 false 前必须自己写响应，DispatcherServlet 不会补一个 401
            response.setStatus(HttpServletResponse.SC_UNAUTHORIZED);
            response.setContentType(MediaType.APPLICATION_JSON_VALUE);
            response.setCharacterEncoding(StandardCharsets.UTF_8.name());
            response.getWriter().write("{\"code\":401,\"message\":\"token invalid\"}");
            return false;
        }
        // 注解级权限：方法上有没有 @RequireRole，比 URL 模式匹配可靠
        RequireRole requireRole = handlerMethod.getMethodAnnotation(RequireRole.class);
        if (requireRole != null && !claims.hasAnyRole(requireRole.value())) {
            response.setStatus(HttpServletResponse.SC_FORBIDDEN);
            response.setContentType(MediaType.APPLICATION_JSON_VALUE);
            response.getWriter().write("{\"code\":403,\"message\":\"forbidden\"}");
            return false;
        }

        TenantContext.set(claims.tenantId()); // ThreadLocal，必须在 afterCompletion 里清理
        request.setAttribute(TENANT_ATTR, claims.tenantId());
        return true;
    }

    @Override
    public void afterCompletion(HttpServletRequest request, HttpServletResponse response,
                                Object handler, Exception ex) {
        // 注意：此方法抛异常会被 Spring 吞掉（仅打 error 日志），清理逻辑要自己兜住
        TenantContext.clear();
    }
}
```

### 7.3 CostInterceptor：耗时统计（Interceptor，逆序收尾）

```java
/**
 * 接口耗时统计拦截器。
 * preHandle 记开始时间，afterCompletion 结算；afterCompletion 一定在响应写完之后执行。
 */
@Component
public class CostInterceptor implements HandlerInterceptor {

    private static final String START_ATTR = CostInterceptor.class.getName() + ".START";

    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) {
        if (DispatcherType.ASYNC.equals(request.getDispatcherType())) {
            return true; // 异步二次分派不重置计时，否则统计的是"回流耗时"而不是"总耗时"
        }
        request.setAttribute(START_ATTR, System.nanoTime());
        return true;
    }

    @Override
    public void afterCompletion(HttpServletRequest request, HttpServletResponse response,
                                Object handler, Exception ex) {
        Object start = request.getAttribute(START_ATTR);
        if (!(start instanceof Long startNanos)) {
            return;
        }
        long costMs = (System.nanoTime() - startNanos) / 1_000_000;
        String uri = request.getMethod() + " " + request.getRequestURI();
        // 慢接口与异常接口分开打标，便于后续聚合与告警
        Metrics.timer("http.server.cost", "uri", uri, "status", String.valueOf(response.getStatus()))
                .record(costMs, TimeUnit.MILLISECONDS);
        if (costMs > 1000) {
            log.warn("slow request: {} {}ms", uri, costMs);
        }
    }
}
```

### 7.4 会话与启动监听器

```java
/**
 * 在线会话统计监听器。
 * HttpSessionListener 由容器在会话创建/销毁时回调，适合做规模指标，不适合写业务事务。
 */
@Component
public class SessionMetricsListener implements HttpSessionListener {

    @Override
    public void sessionCreated(HttpSessionEvent event) {
        Metrics.counter("http.session.created").increment();
    }

    @Override
    public void sessionDestroyed(HttpSessionEvent event) {
        // 注意：销毁既可能是主动登出，也可能是超时，监听器本身分不清
        Metrics.counter("http.session.destroyed").increment();
    }
}
```

至于 `ServletContextListener`，官方对 Filter 的早期初始化警告同样适用于它 —— 上下文初始化阶段很多 Bean 还不存在。更稳的替代方案是 `ApplicationListener<ApplicationReadyEvent>` 或 `CommandLineRunner`，它们在容器完全就绪后执行：

```java
@Component
public class WarmUpRunner implements ApplicationRunner {

    private final DictCache dictCache;

    public WarmUpRunner(DictCache dictCache) {
        this.dictCache = dictCache;
    }

    @Override
    public void run(ApplicationArguments args) {
        // 容器已就绪、Bean 都可用，这里预热缓存的失败不会影响启动期容器状态
        dictCache.warmUp();
    }
}
```

## 八、常见追问

### 8.1 拦截器能不能读 request body

不能，而且不是"API 没提供"的问题，是"流只能读一次"的物理约束。`HttpServletRequest#getInputStream` 读完就到底了，`@RequestBody` 再读会拿到空内容。

正确做法只有一条：**在 Filter 层把请求包装成可缓存对象**（`ContentCachingRequestWrapper` 或自研 wrapper），把包装对象传给 `chain.doFilter`，拦截器/业务代码再从包装对象里读。这也是"为什么验签、加解密、审计这类需求必须写在 Filter"的根本原因。

### 8.2 Filter 里 `@Autowired` 为什么会是 null

Spring Boot 官方明确警告：

> Take care when registering `Filter` beans since they are initialized very early in the application lifecycle. If you need to register a `Filter` that interacts with other beans, consider using a `DelegatingFilterProxyRegistrationBean` instead.

两种情形要分开看：

- **通过 `@WebFilter` + `@ServletComponentScan` 注册的 Filter 不是 Spring Bean**，容器 `new` 出来的，`@Autowired` 一定为 null。这种 Filter 必须改用 `DelegatingFilterProxy` 或直接改成 Bean 注册。
- **通过 Bean 注册但启动报循环依赖/提前初始化**：Filter 在容器初始化早期就要就绪，它依赖的 Bean 会被强行提前实例化，可能跳过 AOP 代理。用 `DelegatingFilterProxyRegistrationBean` 延迟到首次请求再取 Bean，就能避开。

### 8.3 `preHandle` 返回 false 之后还要做什么

必须自己写响应。Javadoc 的原话是 `DispatcherServlet` 假设"this interceptor has already dealt with the response itself"，它不会帮你补状态码。

另外两个细节：
- 返回 `false` 时，**前面已经放行过的拦截器会收到 `afterCompletion`（`ex` 为 null）**，后面的不会。所以清理逻辑要保证"没拿到 `preHandle` 机会的拦截器也不需要清理"。
- 如果你的鉴权用 `HttpServletResponse#sendError(401)`，它会触发 `ERROR` 分派；此时前面那个没配置 `ERROR` 的 Filter 不会执行，日志里会少一段——这属于预期行为，不是 bug。

### 8.4 拦截器抛异常能走 `@ControllerAdvice` 吗？Filter 呢

这是两者最本质的差别之一。

- **拦截器抛异常：能。** `DispatcherServlet` 把 `preHandle`/`postHandle`/handler 抛出的异常统一收进 `dispatchException`，再交给 `HandlerExceptionResolver` 链处理，`@RestControllerAdvice` 的 `ExceptionHandlerExceptionResolver` 就在这条链上。所以拦截器里可以直接 `throw new BusinessException(...)`。
- **Filter 抛异常：不能。** Filter 在 `DispatcherServlet` 之前执行，异常直接抛给容器，走的是 `sendError` + `/error` 端点，由 `BasicErrorController` 兜底。要让 Filter 的异常格式与业务统一，只能自己 try-catch 后手写响应。

推论：**需要统一异常格式的逻辑，优先写在拦截器或业务层**；写在 Filter 里就得自己实现一套错误响应协议。

### 8.5 为什么 Filter 在 `/error` 里没执行

三个可能，按概率排序：

1. 用 `FilterRegistrationBean` 注册且没设 `dispatcherTypes` —— 官方文档说默认不含 `ERROR`。
2. 继承 `OncePerRequestFilter` 且没重写 `shouldNotFilterErrorDispatch()` —— 默认返回 `true`，跳过错误分派。
3. 用 `@WebFilter` 但没在 `dispatcherTypes` 里写 `ERROR`。

三处都需要显式声明，任意一处漏掉都不生效。

### 8.6 异步接口的 traceId / ThreadLocal 为什么丢了

因为异步处理的线程不是容器线程：

- Filter 默认不参与 `ASYNC` 分派（`shouldNotFilterAsyncDispatch()` 默认 `true`），新线程没有 MDC。
- 拦截器在异步完成后会有第二次 `preHandle`（`DispatcherType.ASYNC`），但 `preHandle` 里塞进 ThreadLocal 的值，随主线程结束就没了。
- `afterConcurrentHandlingStarted` 才是主线程退出前的最后回调，适合做 ThreadLocal 清理 —— Javadoc 说它的典型用途就是"clean up thread-local variables"。

实践建议：**跨线程的上下文不要放 ThreadLocal，放 request attribute 或显式传参**；一定要用 ThreadLocal 的（如 `TenantContext`），就在异步任务的包装层里重新 set 一次。

## 九、踩坑清单

| 坑 | 现象 | 根因 | 解法 |
|---|---|---|---|
| `@Bean @Order` 给 Filter 排序 | 顺序完全没变 | `@Order` 只在类上生效 | 改为类上加 `@Order`，或用 `FilterRegistrationBean#setOrder` |
| 包装了 request 却没传下去 | 下游仍读不到 body | `chain.doFilter(request, ...)` 传的是原始对象 | 传包装对象 |
| `preHandle` 返回 `false` 但没写响应 | 客户端收到 200 空响应 | `DispatcherServlet` 不补响应 | 手动 `setStatus` + 写 JSON |
| 在 `afterCompletion` 里抛异常 | 清理失败但没人发现 | Spring 捕获 `Throwable` 只打日志 | 内部 try-catch，自己记录并告警 |
| 拦截器统计访问次数 | 异步接口数量翻倍 | 异步有两次 `preHandle` | 判断 `DispatcherType.ASYNC` |
| Filter 读 body 排到最前 | 中文乱码 | 抢在字符编码 Filter 之前 | 排到 `HIGHEST_PRECEDENCE + n`，n > 0 |
| `@WebFilter` 里注入 Bean | `NullPointerException` | 该 Filter 不是 Spring Bean | 改 Bean 注册或 `DelegatingFilterProxy` |
| `ServletContextListener` 里用业务 Bean | 启动期 `NPE` 或循环依赖 | 回调早于大多数 Bean 初始化 | 改用 `ApplicationRunner` / `ApplicationReadyEvent` |
| `shouldNotFilterErrorDispatch` 忘了重写 | 错误页没有 traceId | 默认 `true` 跳过错误分派 | 显式返回 `false` |
| 拦截器 `addPathPatterns` 当权限边界 | 某些路径绕过鉴权 | URL 模式与注解映射存在差异 | 交给 Spring Security，或 Filter 兜底 |

## 十、选择建议：需求 → 组件

| 需求 | 首选组件 | 理由 |
|---|---|---|
| 全站 traceId、访问日志、耗时 | Filter | 覆盖静态资源、`/error`、非 MVC Servlet |
| 请求/响应体加解密、验签、压缩 | Filter | 只有 Filter 能替换 request/response 对象 |
| CORS、字符编码 | Filter（或 Spring 现成 Filter） | 属于内容处理，官方建议放 Filter |
| 登录态校验、权限注解 | Interceptor（配合 Spring Security 更佳） | 能拿到 `HandlerMethod` 与其注解 |
| 接口级限流、幂等键校验 | Interceptor | 需要方法维度的 key 与注解 |
| 业务耗时、慢接口打点 | Interceptor | `afterCompletion` 在响应完成后触发 |
| 应用启动预热、关闭释放 | `ApplicationRunner` / `ApplicationReadyEvent` | 比 `ServletContextListener` 更安全 |
| 在线会话数、会话过期统计 | `HttpSessionListener` | 容器事件，无侵入 |
| 请求级资源绑定/释放 | `ServletRequestListener` | 与请求作用域严格对齐 |
| 需要统一异常格式 | Interceptor 或业务层 | Filter 不走 `HandlerExceptionResolver` |

选择的核心逻辑：**问三个问题** —— 需要改 request/response 吗？需要知道是哪个方法吗？是不是跟请求无关的生命周期事件？三问分别指向 Filter、Interceptor、Listener。

## 十一、最佳实践

- **所有顺序都显式写出来**。Filter 用 `@Order` 或 `setOrder`，Interceptor 用 `order(n)`。默认值会让顺序退化成注册顺序，跨模块时完全不可控。
- **给顺序留出语义区间**：包装类 Filter ≤ 0，编码/安全类 −1000 ~ 0，业务类 0 ~ 1000，监控类 > 1000。
- **Filter 只做与流量有关的事**，一旦发现需要判断"当前是哪个 Controller"，就该换 Interceptor。
- **Interceptor 只做与 handler 有关的事**，别指望它兜住全部流量。
- **Listener 不写业务事务**，容器事件里长事务会阻塞启动或会话回收。
- **清理逻辑一律放在 `finally` 或 `afterCompletion`，且自带 try-catch**。`afterCompletion` 的异常会被吞，`doFilter` 之后的代码在异常时不会执行。
- **异步接口单独回归**：traceId、ThreadLocal、配额计数、耗时统计，这四项在异步下都要重新验证一遍。
- **用 `logging.level.web=debug` 核对真实顺序**，别靠猜。
- **鉴权不要只依赖拦截器路径匹配**，Spring 官方明确不推荐用拦截器做安全层。
- **把 `DispatcherType` 当作显式契约**：哪些分派要进来，写在配置里，别依赖默认值。

## 十二、总结

三个组件的对比，本质是三句话：

- **Filter 属于 Servlet 规范，活在 `DispatcherServlet` 之外**。它能替换 request/response、能覆盖全部流量，代价是拿不到 handler，也进不了 Spring 的异常处理链。`OncePerRequestFilter` 只保证"每次分派一次"，ASYNC 与 ERROR 需要显式打开。
- **Interceptor 属于 Spring MVC，活在 handler 前后**。`preHandle` 决定放行与否、`postHandle` 与 `afterCompletion` 逆序执行，且只有 `preHandle` 返回 `true` 的那部分拦截器会收到 `afterCompletion`；异步请求下会出现"两次 `preHandle`、超时无回调"。
- **Listener 属于容器事件**，九个接口按应用/请求/会话三类划分，`AsyncListener` 例外（挂在 `AsyncContext` 上）。它适合统计与生命周期管理，不适合拦截请求。

再往上抽象一层：**这三者解决的都是"横切关注点放在哪一层"的问题**。层选错了，代码能跑，但会在异步、错误页、静态资源、并发这几个角落持续漏。把归属、顺序、注册方式三件事定死，剩下的都是填空。

## 参考资料

- Spring Boot 官方文档，Servlet Web Applications（Filter/Servlet/Listener 注册、`FilterRegistrationBean`、`@FilterRegistration`、Filter 排序与 `@Order` 限制、`logging.level.web`）：https://docs.spring.io/spring-boot/reference/web/servlet.html
- Spring Boot 官方文档，System Requirements（4.2.0 要求 Java 17+、Spring Framework 7.1.0+、Servlet 6.1）：https://docs.spring.io/spring-boot/system-requirements.html
- Spring Framework 7.1 API，`HandlerInterceptor`（`preHandle` / `postHandle` / `afterCompletion` 契约与逆序语义）：https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/servlet/HandlerInterceptor.html
- Spring Framework 7.1 API，`AsyncHandlerInterceptor`（`afterConcurrentHandlingStarted`、ASYNC 分派与超时无回调）：https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/servlet/AsyncHandlerInterceptor.html
- Spring Framework 7.1 API，`InterceptorRegistration`（`order` 默认值 0、`includeHttpMethods` 自 7.0 起）：https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/servlet/config/annotation/InterceptorRegistration.html
- Spring Framework 7.1 API，`OncePerRequestFilter`（per dispatch 语义、`.FILTERED` attribute、`shouldNotFilter*` 默认值）：https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/filter/OncePerRequestFilter.html
- Spring Framework 源码，`HandlerExecutionChain`（`interceptorIndex`、短路时 `triggerAfterCompletion`、`afterCompletion` 异常被吞）：https://github.com/spring-projects/spring-framework/blob/main/spring-webmvc/src/main/java/org/springframework/web/servlet/HandlerExecutionChain.java
- Spring Framework 源码，`DispatcherServlet#doDispatch`（`dispatchException` → `processHandlerException`）：https://github.com/spring-projects/spring-framework/blob/main/spring-webmvc/src/main/java/org/springframework/web/servlet/DispatcherServlet.java
- Jakarta Servlet 6.1 API，`jakarta.servlet` 与 `jakarta.servlet.http` 包（九个监听器接口、`Filter`、`AsyncListener`）：https://jakarta.ee/specifications/servlet/6.1/apidocs/jakarta.servlet/jakarta/servlet/package-summary
- Jakarta Servlet 6.1 API，`DispatcherType`（REQUEST / FORWARD / INCLUDE / ASYNC / ERROR）：https://jakarta.ee/specifications/servlet/6.1/apidocs/jakarta.servlet/jakarta/servlet/DispatcherType
- Spring Boot 4.1 API 常量表，`OrderedFilter.REQUEST_WRAPPER_FILTER_MAX_ORDER = 0`：https://javadoc.io/static/org.springframework.boot/spring-boot-servlet/4.1.0/constant-values.html

> 事实基线：以上官方文档与源码核对日期为 **2026-12-12**。版本适用范围：Spring Boot 4.2.0、Spring Framework 7.1.x、Jakarta Servlet 6.1（Tomcat 11 / Jetty 12.1）。Spring Boot 3.x 使用 `javax`→`jakarta` 已迁移的 Servlet 5.0/6.0 与 Spring Framework 6.x，`FilterRegistrationBean`、`HandlerInterceptor`、九个监听器接口的核心契约一致，但 `@FilterRegistration` / `@ServletRegistration` 注解与 `includeHttpMethods` 等方法不可用；升级前请以项目依赖版本的文档为准。

---
title: 原型模式工程实践：Cloneable 契约、深浅拷贝、原型注册表与 Spring 原型作用域
date: 2026-12-05
category: 后端开发
cover: /covers/backend.svg
tags: [java, 设计模式, 原型模式, 深浅拷贝, Cloneable, Spring]
excerpt: "原型模式看起来只是“复制一个对象”，真正的坑全在复制语义上：Object.clone 是浅拷贝、不走构造器、final 字段无法替换、继承链上每层都要参与。本文从 Javadoc 契约讲起，串起深拷贝的三条路线、原型注册表的基线污染问题，以及 Spring prototype 作用域里“单例只注入一次”的经典陷阱。"
---

# 原型模式工程实践：Cloneable 契约、深浅拷贝、原型注册表与 Spring 原型作用域

<img src="/images/posts/java-prototype-pattern-engineering-knowledge-map.png" alt="原型模式工程实践：Cloneable 契约、深浅拷贝、原型注册表与 Spring 原型作用域知识串联图" style="border-radius: 10px;" />

原型模式看起来只是“复制一个对象”，真正的坑全在复制语义上：`Object.clone` 是浅拷贝、不走构造器、`final` 字段无法替换、继承链上每层都要参与。本文从 Javadoc 契约讲起，串起深拷贝的三条路线、原型注册表的基线污染问题，以及 Spring prototype 作用域里“单例只注入一次”的经典陷阱。

## 先说结论：原型模式省的是“构造”，代价是“复制语义”

GoF 在 1994 年的定义是：**用原型实例指定创建对象的种类，并且通过拷贝这些原型创建新的对象**（Specify the kinds of objects to create using a prototypical instance, and create new objects by copying this prototype）。

这句话的重点不是“能复制”，而是**创建的种类由实例决定，而不是由类决定**。普通写法是 `new ProductSku(...)`，类型在编译期钉死；原型写法是 `prototype.clone()`，类型由手里那份原型决定，调用方不必知道具体类，也不必知道构造参数从哪来。

所以原型模式真正适用的场景只有两类：

1. **构造过程昂贵或参数难以重建**：对象要查库、算缓存、跑规则才能拼出来，重新 `new` 一遍不值得，复制一份再改几个字段更划算；
2. **创建的种类在运行时才确定**：模板、基线配置、规则包这类东西，配置里存的是“哪一份原型”，代码里只有 `Prototype` 接口。

反之，如果一个对象由几个不可变字段构成，用拷贝构造器或静态工厂就够了，**硬上 `Cloneable` 只会引入一套看不见的复制语义**。

本文以 Java SE 17 `java.lang.Object#clone` 的 Javadoc、`java.lang.Cloneable` 的接口定义、Spring Framework 参考文档《Bean Scopes》为事实基线，核对日期 **2026-12-05**。文中 Spring 相关内容只描述长期稳定的作用域行为，不绑定具体小版本。

## 一、四个角色与一条被忽略的第五个角色

经典结构是三个角色，但工程里真正落地时会出现第四个：

| 角色 | 职责 | 工程边界 |
| --- | --- | --- |
| Prototype（抽象原型） | 声明拷贝自己的能力 | 只声明 `copy()` 或 `clone()`，不关心深浅 |
| ConcretePrototype（具体原型） | 实现拷贝，处理自身字段的深浅 | 必须知道哪些字段是可变引用 |
| Client（客户端） | 通过原型接口拿到新对象 | 不出现具体类名，不传构造参数 |
| PrototypeRegistry（原型注册表） | 按 key 保存一批待复制的原型 | 存进去的必须是稳定基线，不能被外部改 |

第四个角色 GoF 原文是提到的：客户端可以把若干个原型放进一个注册表，用名字取用。它看着像“可选优化”，实际上是**原型模式上生产的前提**——没有注册表，原型就得在业务代码里 `new` 出来再复制，那不如直接 `new`。

第五个角色常被忽略：**字段里那些“不该被复制”的东西**。创建人、创建时间、主键、版本号、审计流水、缓存句柄，这些在复制时必须重置或剔除。原型模式的复杂度，八成来自“哪些字段要重置”这个业务判断，而不是拷贝代码本身。

## 二、Cloneable 契约：一个空接口 + 一条运行时检查

Java 里最容易被误解的一对搭档就是 `Cloneable` 和 `clone()`。Javadoc 里写得很明确，但几乎没人从头读完：

- `Object.clone()` 的修饰符是 **`protected`**，并且声明 `throws CloneNotSupportedException`；
- 如果对象的类**没有实现 `Cloneable`**，调用就抛 `CloneNotSupportedException`；
- **所有数组都被视为实现了 `Cloneable`**，且 `T[]` 的 `clone()` 返回类型是 `T[]`；
- 实现语义是：创建该类的新实例，并把所有字段**“如同赋值一样”**填入新实例的内容，**字段所指向的对象本身不被拷贝**，因此这是 **shallow copy（浅拷贝）**，不是 deep copy；
- 惯例要求：通过 `super.clone()` 获得返回值，并且返回的对象应当**独立于**原对象；为此通常需要把内部可变结构的引用替换成副本。

关键点在最后一条：**“独立于原对象”不是方法自动保证的，是调用者必须自己补上的义务**。Javadoc 只说“应当”，编译器不管，运行时也不管。

而 `Cloneable` 接口本身是一个**不含任何方法的标记接口**（marker interface）。它不声明 `clone()`，也不约束返回值类型。于是这套契约的实际形态是：

```java
// Cloneable 只是给 JVM 看的标记：告诉 Object.clone "这个类允许被逐字段复制"
public interface Cloneable {
    // 空接口，没有任何方法声明
}
```

这带来两个直接后果：

1. **编译器完全不校验拷贝语义**。你实现了 `Cloneable` 却写出一个共享内部集合的 `clone()`，代码照样编译通过，问题留到线上“改了一个对象的字段，另一个对象也变了”。
2. **`clone()` 的可见性需要手动提升**。`Object.clone()` 是 `protected`，不覆写成 `public` 的话，包外的调用方根本调不到。

`Effective Java`（第 3 版，Item 13）对这套设计的评价很直接：`Cloneable` 是历史遗留的缺陷设计，它改变了 `Object.clone()` 的行为却不声明方法；实践上**优先用拷贝构造器或拷贝工厂**，覆盖 `clone()` 要非常谨慎。

### 为什么不能用 `instanceof` 判断“能不能复制”

因为 `Cloneable` 会被子类继承。父类实现了 `Cloneable`，所有子类（哪怕自己没写一个字的拷贝逻辑）在运行时都是 `instanceof Cloneable`。如果你的父类暴露了 `public clone()`，子类的调用方拿到的是一个**只复制了父类字段引用、子类新增字段全靠浅拷贝**的对象，而且没有任何编译期或运行期提示。

这就是所谓的**继承链腐化**：拷贝逻辑写在父类，子类字段后来才加，没人记得去改 `clone()`，bug 在几个月后才以“数据串了”的形式出现。**防御手段只有一个：把 `clone()` 标记为 `final` 或干脆不提供，让每个具体类自己实现拷贝**。

## 三、浅拷贝的字段地图：哪些字段其实不用管

写深拷贝之前先做一件事：**把字段按“复制后是否需要独立”分类**。绝大多数所谓的“深拷贝 bug”，都是把不可变对象也当成可变对象去拷贝，白付性能代价。

| 字段类型 | 浅拷贝后是否共享 | 需要额外处理吗 |
| --- | --- | --- |
| 基本类型（`int`/`long`/`boolean`…） | 值复制，天然独立 | 不需要 |
| `String`、包装类型（`Integer`…）、`BigDecimal`、`LocalDate`/`LocalDateTime`、`Duration` | 引用共享，但对象不可变 | 不需要 |
| `java.util.Date`、`StringBuilder` | 引用共享且可变 | 必须新建副本 |
| 数组 `T[]` | 数组对象是新的，**元素引用共享** | 元素可变时必须逐个复制 |
| 集合 `List/Set/Map` | 容器新引用，**元素引用共享** | 元素可变时必须逐个复制 |
| 可变 POJO（如 `Sku`、`Address`） | 整棵子树共享 | 必须递归复制 |
| `static` 字段 | 不属于实例，`clone` 不涉及 | 不需要，但也意味着**静态状态不受原型保护** |

这里有两个最常被写错的判断：

**第一个：`String` 和 `BigDecimal` 不用深拷贝。** 它们是不可变对象，共享引用不会带来任何可见性风险。网上大量“深拷贝工具类”把 `String` 也 `new String(...)` 一遍，纯属浪费。

**第二个：数组和集合的“新建”不等于“深拷贝”。** `new ArrayList<>(list)` 只新建了外层容器，里面的元素还是同一批对象。真正决定深浅的是**元素类型是否可变**，而不是容器有没有被 `new`。

```java
/** 商品模板：演示哪些字段需要真正复制，哪些只是引用共享 */
public class ProductTemplate implements Cloneable {

    /** 模板编号，复制时由业务重新生成，不参与拷贝语义 */
    private String templateCode;
    /** 展示名，String 不可变，浅拷贝安全 */
    private String displayName;
    /** 售价，BigDecimal 不可变，浅拷贝安全 */
    private BigDecimal price;
    /** 上架时间，Date 可变，必须新建副本 */
    private Date onlineAt;
    /** SKU 列表，元素可变，必须逐个复制 */
    private List<Sku> skus;

    @Override
    public ProductTemplate clone() {
        try {
            // 1. super.clone() 完成字段的逐字段赋值（全部是引用复制）
            ProductTemplate copy = (ProductTemplate) super.clone();
            // 2. 逐个替换可变引用的字段，让副本真正独立
            copy.onlineAt = this.onlineAt == null ? null : new Date(this.onlineAt.getTime());
            copy.skus = this.skus == null ? List.of() : this.skus.stream()
                    .map(Sku::copy)          // 元素级复制，Sku 自己实现 copy()
                    .collect(Collectors.toList());
            // 3. 业务上必须重置的字段：主键、编码、审计信息
            copy.templateCode = null;
            return copy;
        } catch (CloneNotSupportedException e) {
            // 实现了 Cloneable 就不会走到这里；转成运行时异常避免污染调用方签名
            throw new IllegalStateException("ProductTemplate 未实现 Cloneable", e);
        }
    }
}
```

注意第 2 步：**`super.clone()` 之后逐字段“修正”，而不是“重写整个对象”**。只修正可变引用，才有资格叫深拷贝；只 `super.clone()` 就 `return`，那就是标准的事故写法。

## 四、深拷贝的三条路线：手写、拷贝构造器、序列化

Java 没有语言级的深拷贝，只有三种被广泛使用的实现路线。

### 1、手写 `clone()` 逐层复制

优点：**最快、最可控**，能精确决定每个字段怎么处理；缺点：字段一多就冗长，新增字段容易漏，且受 `Cloneable` 那套契约约束。

最致命的限制是 **`final` 字段**。`final` 引用只能在声明处、构造器或初始化块里赋值，`clone()` 方法体内**无法给 `final` 字段重新赋值**。也就是说：

```java
/** 用 final 持有内部集合时，clone 里改不了这个引用 */
public class RuleSet implements Cloneable {
    /** final 引用：clone() 无法把它替换成新集合，只能共享 */
    private final List<Rule> rules;

    public RuleSet(List<Rule> rules) {
        // 构造器里做保护性拷贝，从源头保证不可变
        this.rules = List.copyOf(rules);
    }

    @Override
    public RuleSet clone() {
        try {
            // 这里无法写 this.rules = ...，只能依赖构造器已经做过的不可变处理
            return (RuleSet) super.clone();
        } catch (CloneNotSupportedException e) {
            throw new IllegalStateException(e);
        }
    }
}
```

这段代码恰好说明了一件事：**如果字段在构造阶段就被做成不可变（`List.copyOf`、防御性拷贝），浅拷贝反而是正确且高效的**。深拷贝是给“确实需要独立可变状态”的对象准备的。

### 2、拷贝构造器 / 拷贝工厂

```java
/** 拷贝构造器：不依赖 Cloneable，也不走 clone 魔术 */
public class Sku {
    private String skuCode;
    private List<String> tags;

    /** 正常构造 */
    public Sku(String skuCode, List<String> tags) {
        this.skuCode = skuCode;
        // 入参防御性拷贝，避免外部持有内部集合
        this.tags = new ArrayList<>(tags);
    }

    /** 拷贝构造器：显式声明复制语义，可处理 final 字段，可做校验 */
    public Sku(Sku other) {
        this.skuCode = other.skuCode;                 // String 不可变，直接共享
        this.tags = new ArrayList<>(other.tags);      // 集合新建，元素是 String，无需再深挖
    }

    /** 拷贝工厂：需要重命名或加默认值时比构造器更好用 */
    public static Sku copyOf(Sku other) {
        return new Sku(other);
    }
}
```

拷贝构造器的三个优势值得单独说：

- **不受 `final` 限制**：字段可以在构造器里正常初始化，深拷贝没有障碍；
- **可以校验和补默认值**：复制过程中顺手重置主键、校验不变量，不需要额外步骤；
- **对调用方零门槛**：不需要实现任何接口，也不需要在继承链上层层 `super.clone()`。

代价是：它**要求调用方知道具体类型**（`new Sku(other)`），而这恰好和原型模式“种类在运行时决定”的目标冲突。所以工程上的常见组合是：**接口层暴露 `copy()`（原型模式），实现层内部用拷贝构造器完成真正复制**。

```java
/** 原型接口：调用方只依赖这个，不关心具体实现怎么复制 */
public interface Prototype<T> {
    /** 返回一个与原对象独立的新实例 */
    T copy();
}

/** 具体原型：把复制细节委托给拷贝构造器 */
public class Coupon implements Prototype<Coupon> {
    private final String couponCode;
    private final List<String> scopeItems;

    public Coupon(String couponCode, List<String> scopeItems) {
        this.couponCode = couponCode;
        this.scopeItems = List.copyOf(scopeItems);
    }

    private Coupon(Coupon other, String newCode) {
        this.couponCode = newCode;
        this.scopeItems = List.copyOf(other.scopeItems);
    }

    @Override
    public Coupon copy() {
        // 复制时重置券码，其余不可变字段直接复用
        return new Coupon(this, null);
    }
}
```

### 3、序列化深拷贝

思路是把对象写进字节流再读出来，天然得到一份完全独立的图。Java 原生序列化与 JSON 序列化都算这条路线。

| 维度 | Java 原生序列化 | JSON 序列化 |
| --- | --- | --- |
| 前提 | 全链路类型实现 `Serializable` | 字段可被序列化框架识别 |
| 类型还原 | 保留运行时类型 | **多态对象容易丢具体类型** |
| `transient` 字段 | 丢失 | 通常丢失或需额外配置 |
| 泛型 | 保留 | **类型擦除，`List<T>` 元素类型可能退化** |
| 性能 | 差，产生大量临时对象与 GC 压力 | 比原生略好，仍然远慢于手写 |
| 循环引用 | 支持（引用保持） | 多数框架直接栈溢出或截断 |

结论很干脆：**序列化深拷贝只适合“低频、结构复杂、字段经常变”的场景**，比如运营后台的模板复制、一次性数据迁移。放到高频链路（下单、报价、鉴权）里，它会把 CPU 和 GC 一起拖下水。

还有一个隐藏成本：**序列化不经过构造器**。字段校验、集合初始化、注册回调全被跳过。克隆出来的对象可能是“合法字节流、非法业务对象”。

## 五、克隆绕过构造器的四个工程后果

`Object.clone()` 创建实例的方式是**分配内存 + 逐字段赋值**，不执行任何构造器。这一点在 javadoc 的实现说明里体现得很清楚（“creates a new instance … initializes all its fields with exactly the contents of the corresponding fields”）。后果有四个：

### 1、不变量校验被跳过

构造器里写的 `Objects.requireNonNull`、金额非负、状态机初始态、集合非空，克隆时统统不执行。原型本身合法，副本未必——只要字段在复制后被业务改成非法组合。

### 2、初始化副作用缺失

在构造器里注册监听器、建立索引、申请资源、写审计日志的类，克隆出来的实例是个“空壳”：字段都在，副作用一个没有。这类对象一旦进业务链路，表现为“看着对、就是不工作”。

### 3、`final` 字段无法替换

前面已经提过：`clone()` 里不能给 `final` 字段重新赋值。于是任何“用 `final` 保证不可变”的设计，都和 `clone()` 式深拷贝互相排斥。

### 4、继承链必须层层参与

`super.clone()` 的语义是“调用父类的复制逻辑”。只要链上某一层没实现 `Cloneable`，`super.clone()` 就在那一层抛 `CloneNotSupportedException`；只要某一层覆写了 `clone()` 却忘了 `super.clone()`，上层字段就全部丢失。

**这三件事叠加起来，就是“能跑的原型模式”和“能维护的原型模式”的分界线**：要么把复制语义收敛到一个具体的、`final` 的、字段封闭的类里；要么干脆放弃 `Cloneable`，走拷贝构造器 + 原型接口。

## 六、原型注册表：基线污染是最大的坑

注册表把“可复制的原型”集中管理，典型结构是 `key -> Prototype`：

```java
/** 原型注册表：集中管理可复制的基线模板 */
@Component
public class TemplateRegistry {

    /** key 为业务模板编码，value 为冻结后的基线原型 */
    private final Map<String, ProductTemplate> templates = new ConcurrentHashMap<>();

    /** 注册模板：存入前深拷贝一份作为基线，避免调用方后续修改污染注册表 */
    public void register(String key, ProductTemplate template) {
        templates.put(key, template.clone());
    }

    /** 按原型创建新对象：每次返回独立副本，调用方随便改 */
    public ProductTemplate create(String key) {
        ProductTemplate baseline = templates.get(key);
        if (baseline == null) {
            // 明确失败，不要静默返回空模板
            throw new IllegalArgumentException("模板不存在：" + key);
        }
        return baseline.clone();
    }
}
```

两个关键约束：

1. **注册时也要拷贝**。如果直接 `templates.put(key, template)`，调用方还持有同一个引用，之后随便改一个字段，整批副本全部错——这就是**基线污染**，线上表现是“昨天还好好的模板今天全变了”。
2. **取出时必须拷贝**。`create()` 直接把基线返回给调用方，等于把注册表内部状态暴露出去，改动会穿透到下一个使用者。

注册表的存放位置也有讲究：

- **进程内 + 配置驱动**：模板从配置或数据库加载，启动时构建，适合数量少（几十份）、变更低频的场景；
- **进程内 + 定时刷新**：模板由运营平台维护，本地缓存按版本号刷新，刷新时**整体替换**而不是原地改，避免刷新期间读到半成品；
- **不要放进 Spring 单例的可变字段**：单例 Bean 本身是共享的，注册表里的原型再被外部持有，就等于把一个全局可变状态藏了两层。

## 七、真实场景：商品模板复制与规则基线复制

### 场景一：跨店复制商品

运营最常见的需求：把一个店铺的商品模板复制到另一个店铺。业务规则是——**SKU 结构、价格、图片全部照搬，主键、编码、店铺归属、创建人全部重置**。

```java
/** 商品复制服务：演示原型模式在真实业务中的字段重置边界 */
@Service
public class ProductCopyService {

    private final TemplateRegistry registry;
    private final SkuRepository skuRepository;

    public ProductCopyService(TemplateRegistry registry, SkuRepository skuRepository) {
        this.registry = registry;
        this.skuRepository = skuRepository;
    }

    /** 把源模板复制到目标店铺，返回新模板编码 */
    public String copyToShop(String sourceTemplateCode, Long targetShopId, String operator) {
        // 1. 从注册表取独立副本，后续修改不会影响基线
        ProductTemplate copy = registry.create(sourceTemplateCode);
        // 2. 重置身份类字段：这些字段复制过来一定是错的
        copy.setTemplateCode(null);
        copy.setShopId(targetShopId);
        copy.setCreatedBy(operator);
        copy.setCreatedAt(LocalDateTime.now());
        copy.setVersion(0);
        // 3. 子对象也要重置身份，否则主键冲突直接插入失败
        copy.getSkus().forEach(sku -> {
            sku.setId(null);
            sku.setTemplateCode(null);
        });
        // 4. 一次落库，失败整体回滚
        return skuRepository.saveTemplateWithSkus(copy);
    }
}
```

这段代码里没有一行“复制对象”的复杂逻辑，因为复杂度已经被 `clone()` 和注册表吃掉了。**这就是原型模式在业务代码里的价值：把“怎么复制”关进实现类，业务只负责“复制后改什么”**。

### 场景二：规则基线按版本复制

风控规则、审批流、报表口径这类配置，通常需要“基于当前版本改一版”。原型模式的用法是：**把生效版本作为原型，复制出一份草稿，改完再发布**。

```java
/** 规则集服务：基于生效版本复制草稿，避免直接改线上配置 */
@Service
public class RuleSetService {

    /** 基于指定版本复制一份草稿，草稿与源版本完全独立 */
    public RuleSetDraft forkDraft(Long ruleSetId, String operator) {
        RuleSet current = loadById(ruleSetId);
        // 深拷贝：规则项是可变对象，必须逐个复制，否则草稿改动会穿透到生效版本
        RuleSet copy = current.clone();
        copy.setStatus(RuleStatus.DRAFT);
        copy.setVersion(current.getVersion() + 1);
        copy.setCreatedBy(operator);
        // 引用关系保留：草稿仍指向同一业务对象，只是配置内容独立
        return RuleSetDraft.from(copy);
    }

    private RuleSet loadById(Long ruleSetId) {
        // 省略查库逻辑，重点在复制后的状态隔离
        throw new UnsupportedOperationException("示例省略");
    }
}
```

注意“**引用关系保留、配置内容独立**”这个区分：草稿和源版本共享业务对象 ID 是对的，共享规则列表是错的。**深拷贝的边界不是“全部复制”，而是“该独立的部分独立”**。

## 八、Spring 原型作用域：`prototype` 不是“原型模式”

这是最容易混为一谈的一处。Spring 的 `prototype` 作用域和 GoF 的原型模式**解决的不是同一个问题**：

- GoF 原型模式：**通过复制现有实例**创建新对象；
- Spring `prototype`：**每次请求都新建实例**，新建方式是调用构造器（或工厂方法），不是复制。

Spring 参考文档的表述是：prototype 作用域“每次对该 Bean 的请求都会创建一个新的 Bean 实例”，请求包括“被注入到另一个 Bean 中”或“通过容器 `getBean()` 获取”。同时文档明确：**容器不管理 prototype Bean 的完整生命周期**——实例化、配置、装配之后交给客户端就不再记录；初始化回调会执行，但**销毁回调不会执行**，资源释放要由客户端自己负责。

### 陷阱一：单例持有原型，只注入一次

文档里专门有一节讲这件事：单例 Bean 依赖 prototype Bean 时，依赖**在单例实例化时解析一次**，之后这个单例永远只用那一个 prototype 实例。

```java
/** 错误示例：单例里注入原型，拿到的始终是同一个实例 */
@Service
public class ReportJob {

    /** 构造器注入的原型对象，只在这一刻创建一次，之后被复用 */
    private final ReportContext context;

    public ReportJob(ReportContext context) {
        this.context = context;
    }

    public void run(String reportId) {
        // 期望每次都是新的上下文，实际是同一个对象，多线程下互相覆盖
        context.reset(reportId);
        doGenerate(context);
    }

    private void doGenerate(ReportContext context) {
        // 省略生成逻辑
    }
}
```

正确的写法是用 `ObjectProvider` 或方法注入，在**每次需要时**向容器要一个新实例：

```java
/** 正确示例：用 ObjectProvider 每次取新实例 */
@Service
public class ReportJob {

    /** 持有的是"工厂"，不是实例本身 */
    private final ObjectProvider<ReportContext> contextProvider;

    public ReportJob(ObjectProvider<ReportContext> contextProvider) {
        this.contextProvider = contextProvider;
    }

    public void run(String reportId) {
        // 每次调用都向容器申请一个新原型实例
        ReportContext context = contextProvider.getObject();
        context.reset(reportId);
        doGenerate(context);
    }

    private void doGenerate(ReportContext context) {
        // 省略生成逻辑
    }
}
```

Spring 文档给出的替代方案是方法注入（`@Lookup`），本质也是“每次调用时向容器要实例”。**要点是：注入的必须是“能造实例的东西”，不能是实例本身。**

### 陷阱二：prototype 不是免费的

`prototype` 意味着每次注入、每次 `getBean` 都走一遍完整的创建流程：反射、依赖解析、初始化回调、AOP 代理判断。把它用在无状态服务上，等于给每个请求加一份对象创建开销，还失去了单例的缓存收益。

文档的建议是明确的：**有状态 Bean 用 prototype，无状态 Bean 用 singleton**。DAO、Service、工具类属于无状态，不该配 prototype。

### 陷阱三：销毁回调不执行

prototype Bean 里如果持有连接池、文件句柄、`ThreadLocal` 清理逻辑，`@PreDestroy` 不会被调用。文档给的方案是用自定义 `BeanPostProcessor` 持有需要清理的实例引用。实践中最省事的做法是：**不让 prototype Bean 持有需要显式释放的资源**，资源交给单例管理，原型的职责只是承载一次会话的状态。

## 九、常见追问

**Q1：`Cloneable` 为什么不声明 `clone()`？**

历史设计遗留。它只承担“允许逐字段复制”的标记作用，具体复制逻辑由 `Object.clone()` 实现，所以编译器无法校验你的 `clone()` 是否真的返回独立对象。这也是 `Effective Java` 建议优先使用拷贝构造器的原因。

**Q2：`arr.clone()` 是深拷贝吗？**

不是。数组的 `clone()` 会新建数组对象并复制元素引用，元素本身不复制。`int[]`/`byte[]` 这类基本类型数组看起来像深拷贝，只是因为元素是值类型。

**Q3：`new ArrayList<>(list)` 是深拷贝吗？**

不是。容器是新的，元素引用共享。判断标准永远是**元素类型是否可变**，不是容器有没有 `new`。

**Q4：`Spring BeanUtils.copyProperties` 能做深拷贝吗？**

不能。Spring 与 Apache Commons 的同名工具方法都是**逐属性赋值**，本质是浅拷贝，集合字段仍然共享。而且两者参数顺序相反（Spring 是 `(source, target)`，Commons 是 `(dest, orig)`），混用导致的“对象复制反了”是高频事故。要用就只用在“同类型 DTO 转换、字段全是不可变值”的场景。

**Q5：`record` 需要实现原型模式吗？**

不需要。`record` 的字段是 `final` 的，组件类型不可变时整个对象不可变，复制一个引用和复制一个对象在语义上没有区别。需要“改一个字段得到新对象”时，写一个 `with` 风格的方法返回新 `record` 即可。

**Q6：深拷贝一定会更快吗？**

不一定。手写深拷贝在“字段少、层级浅”时比重新构造快；在“层级深、集合大”时，逐层复制反而比一次数据库查询 + 装配更贵。**判断标准是：复制成本 vs 重建成本，而不是“深拷贝更安全”**。

## 十、踩坑清单

1. **只 `super.clone()` 就返回**：集合、数组、可变 POJO 全部共享，改一个副本等于改全部副本。
2. **忘了重置主键与编码**：复制出来的对象插入时报唯一键冲突，或者覆盖掉源数据。
3. **`clone()` 写在父类且非 `final`**：子类新增字段静默浅拷贝，问题延后几个月才暴露。
4. **注册表存引用而非副本**：一次误改污染全部基线，回滚都找不到源头。
5. **用序列化做高频深拷贝**：CPU 与 GC 双杀，接口 P99 直接翻倍。
6. **JSON 深拷贝丢多态**：`List<PayChannel>` 还原成父类型，运行时 `ClassCastException`。
7. **单例里注入 prototype**：以为每次都是新对象，实际是共享的可变状态，并发下数据串号。
8. **prototype Bean 持有连接/句柄**：销毁回调不执行，连接泄漏。
9. **把 `Cloneable` 当能力检查**：`instanceof Cloneable` 对子类同样为真，检查通过不代表拷贝正确。
10. **复制后没做不变量校验**：原型合法、副本非法，脏数据从复制入口流入下游。

## 十一、选择建议

| 场景 | 建议方案 | 理由 |
| --- | --- | --- |
| 字段少、类型固定、无继承 | 拷贝构造器 / 拷贝工厂 | 语义显式，不受 `final` 与继承链约束 |
| 创建种类运行时决定、需按 key 取 | 原型接口 + 原型注册表 | 调用方不依赖具体类，复制逻辑收敛 |
| 对象层级深、结构经常变、调用低频 | 序列化深拷贝 | 实现成本最低，性能可接受 |
| 对象本身不可变（`record`、`List.copyOf`） | 直接共享引用 | 不需要任何拷贝 |
| 需要“每请求一个状态容器” | Spring `prototype` + `ObjectProvider` | 容器负责创建，注意销毁与注入陷阱 |
| 高频链路（下单、报价、鉴权） | 手写深拷贝，只复制可变字段 | 可控、可测、无反射与序列化开销 |

三条实践原则，可以直接写进团队规范：

- **接口暴露 `copy()`，实现用拷贝构造器**：拿到原型模式的解耦收益，避开 `Cloneable` 的契约陷阱。
- **复制入口做字段重置清单**：主键、编码、归属、审计、状态、版本，逐项显式处理，不靠“记得”。
- **复制后校验一次不变量**：`copy()` 返回前跑一遍与构造器相同的校验，把非法副本挡在入口。

## 十二、总结

原型模式的全部难点，都在“复制”这两个字的语义上：

- **契约上**，`Cloneable` 是空标记接口，`Object.clone()` 是 `protected` 的浅拷贝，`final` 字段无法替换，继承链上每层都要参与；
- **实现上**，深拷贝只有三条路：手写、拷贝构造器、序列化。低频复杂结构可以序列化，高频链路必须手写，接口层则用拷贝构造器兜住语义；
- **落地上**，注册表要“存副本、取副本”，Spring 的 `prototype` 要“注入工厂而非实例”，复制之后要有一份明确的字段重置清单。

一句话收口：**原型模式省下的是构造成本，付出的是复制语义的确定性**。把“哪些字段必须独立、哪些必须重置”写清楚，它才是一个能上生产的创建型模式，而不是一段埋着共享引用的 `clone()`。

## 参考资料

- GoF《Design Patterns: Elements of Reusable Object-Oriented Software》，1994，Prototype 章节
- Java SE 17 API 文档：`java.lang.Object#clone`、`java.lang.Cloneable`、`java.lang.CloneNotSupportedException`：https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html
- Joshua Bloch《Effective Java》第 3 版，Item 13「Override clone judiciously」、Item 50「Make defensive copies when needed」
- Spring Framework 参考文档《Bean Scopes》，含 Prototype Scope 与 Singleton Beans with Prototype-bean Dependencies：https://docs.spring.io/spring-framework/reference/core/beans/factory-scopes.html
- refactoring.guru，Prototype 模式的结构、适用性与模式关系：https://refactoring.guru/design-patterns/prototype

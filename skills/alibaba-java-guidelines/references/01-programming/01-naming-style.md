# 一、编程规约（一）命名风格

| 条号 | 等级 | 约束与检查方法 | 页码 |
| --- | --- | --- | --- |
| [1](#第-1-条) | 强制 | 标识符的首尾都不能用 `_` 或 `$`。 | 1 |
| [2](#第-2-条) | 强制 | 标识符使用英文，禁止中文和拼音夹英文，也避免纯拼音。通行的地名、品牌名等专有名称可按惯用拼法保留。 | 1 |
| [3](#第-3-条) | 强制 | 检查所有语言的代码和注释，去除种族歧视和侮辱性用语。 | 1 |
| [4](#第-4-条) | 强制 | 类名用 UpperCamelCase，保留 DO、PO、DTO、BO、VO、UID 等约定缩写，如 `HttpOrderDTO`。 | 1 |
| [5](#第-5-条) | 强制 | 方法、参数、成员变量和局部变量都用 lowerCamelCase。 | 1 |
| [6](#第-6-条) | 强制 | 常量名用大写单词和下划线，写清业务对象和含义，如 `MAX_BATCH_ORDER_COUNT`。 | 1 |
| [7](#第-7-条) | 强制 | 抽象类以 `Abstract` 或 `Base` 开头，异常类以 `Exception` 结尾。测试类以被测类名开头、以 `Test` 结尾。 | 1 |
| [8](#第-8-条) | 强制 | 数组的方括号紧跟元素类型，如 `byte[] payload`，方法参数也遵循此写法。 | 1 |
| [9](#第-9-条) | 强制 | POJO 的布尔字段名去掉 `is` 前缀。检查[数据库列到 Java 属性的映射](../05-mysql/04-orm.md)，例如 `is_archived` 映射到 `archived`。 | 1 |
| [10](#第-10-条) | 强制 | 包名的每一段使用一个有明确含义的小写英文单词，采用单数形式。类名可以按含义用复数。 | 1 |
| [11](#第-11-条) | 强制 | 子类字段避免与父类字段重名。同一方法的不同代码块避免复用局部变量名。除存取方法外，参数也避免与实例字段同名。 | 1 |
| [12](#第-12-条) | 强制 | 不随意截断英文单词或生造缩写，避免读者无法还原原意。 | 2 |
| [13](#第-13-条) | 推荐 | 自定义名称优先用完整单词组合，直接表达用途。 | 2 |
| [14](#第-14-条) | 推荐 | 变量与常量名把表明类型的名词放在末尾，如 `retryQueue`、`MAX_RETRY_COUNT`。 | 2 |
| [15](#第-15-条) | 推荐 | 模块、接口、类或方法采用了设计模式时，在名称中体现该模式，如 `InvoiceFactory`。 | 2 |
| [16](#第-16-条) | 推荐 | 省略接口成员的隐式修饰符并提供有效的 Javadoc。接口尽量不声明常量，确有需要时仅保留与其方法相关的应用级基础常量。确认默认实现适合所有实现类。 | 2 |
| [17（1）](#第-17-条) | 强制 | 在面向服务的 Service 和 DAO 边界，用接口对外提供服务，内部实现类以 `Impl` 结尾。 | 3 |
| [17（2）](#第-17-条) | 推荐 | 表示能力的接口用相应的形容词命名，可选以 `able` 结尾的词，如 `Exportable`。 | 3 |
| [18](#第-18-条) | 参考 | 枚举类型可加 `Enum` 后缀，枚举值用大写单词和下划线。 | 3 |
| [19](#第-19-条) | 参考 | Service、DAO 方法用 `get` 取单项、`list` 加复数取多项、`count` 统计、`save` 或 `insert` 新增、`remove` 或 `delete` 删除、`update` 修改。表对应的数据对象用表名加 `DO`，传输对象用业务名加 `DTO`，展示对象可用页面名加 `VO`。POJO 是包含 DO、DTO、BO、VO 的统称，避免用作具体类名后缀。 | 3 |

**实践提示** 第 9 条针对字段名。审查 `isArchived()` 时先区分方法和字段，并核对序列化结果与现有调用方，防止修改内部名称时破坏外部协议。

## 手册原文

> 下文转排自[《Java 开发手册（黄山版）》1.7.1](https://github.com/alibaba/p3c/blob/6c59c8c36ecd8722c712d5685b8c3822c1c8b030/Java%E5%BC%80%E5%8F%91%E6%89%8B%E5%86%8C%28%E9%BB%84%E5%B1%B1%E7%89%88%29.pdf)（[Apache-2.0](../../LICENSE-p3c.txt)）。上方速查表和实践提示由本技能整理。

### 第 1 条

**【强制】** 所有编程相关的命名均不能以下划线或美元符号开始，也不能以下划线或美元符号结束。

**反例：** `_name / __name / $Object / name_ / name$ / Object$`

### 第 2 条

**【强制】** 所有编程相关的命名严禁使用拼音与英文混合的方式，更不允许直接使用中文的方式。

**说明：** 正确的英文拼写和语法可以让阅读者易于理解，避免歧义。注意，即使纯拼音命名方式也要避免采用。

**正例：** `ali / alibaba / taobao / kaikeba / aliyun / youku / hangzhou` 等国际通用的名称，可视同英文。

**反例：** `DaZhePromotion`【打折】/ `getPingfenByName()`【评分】 / `String fw`【福娃】/ `int 变量名 = 3`

### 第 3 条

**【强制】** 代码和注释中都要避免使用任何人类语言中的种族歧视性或侮辱性词语。

**正例：** `blockList / allowList / secondary`

**反例：** `blackList / whiteList / slave / SB / WTF`

### 第 4 条

**【强制】** 类名使用 UpperCamelCase 风格，以下情形例外：DO / PO / DTO / BO / VO / UID 等。

**正例：** `ForceCode / UserDO / HtmlDTO / XmlService / TcpUdpDeal / TaPromotion`

**反例：** `forcecode / UserDo / HTMLDto / XMLService / TCPUDPDeal / TAPromotion`

### 第 5 条

**【强制】** 方法名、参数名、成员变量、局部变量都统一使用 lowerCamelCase 风格。

**正例：** `localValue / getHttpMessage() / inputUserId`

### 第 6 条

**【强制】** 常量命名应该全部大写，单词间用下划线隔开，力求语义表达完整清楚，不要嫌名字长。

**正例：** `MAX_STOCK_COUNT / CACHE_EXPIRED_TIME`

**反例：** `MAX_COUNT / EXPIRED_TIME`

### 第 7 条

**【强制】** 抽象类命名使用 Abstract 或 Base 开头；异常类命名使用 Exception 结尾，测试类命名以它要测试的类的名称开始，以 Test 结尾。

### 第 8 条

**【强制】** 类型与中括号紧挨相连来定义数组。

**正例：** 定义整形数组 `int[] arrayDemo`。

**反例：** 在 main 参数中，使用 `String args[]` 来定义。

### 第 9 条

**【强制】** POJO 类中的任何布尔类型的变量，都不要加 is 前缀，否则部分框架解析会引起序列化错误。

**说明：** 本文 MySQL 规约中的建表约定第 1 条，表达是与否的变量采用 `is_xxx` 的命名方式，所以需要在`<resultMap>`设置从 `is_xxx` 到 `xxx` 的映射关系。

**反例：** 定义为布尔类型 `Boolean isDeleted` 的字段，它的 getter 方法也是 `isDeleted()`，部分框架在反向解析时，“误以为”对应的字段名称是 deleted，导致字段获取不到，得到意料之外的结果或抛出异常。

### 第 10 条

**【强制】** 包名统一使用小写，点分隔符之间有且仅有一个自然语义的英语单词。包名统一使用单数形式，但是类名如果有复数含义，类名可以使用复数形式。

**正例：** 应用工具类包名为 `com.alibaba.ei.kunlun.aap.util`；类名为 `MessageUtils`（此规则参考 spring 的框架结构）。

### 第 11 条

**【强制】** 避免在子父类的成员变量之间、或者不同代码块的局部变量之间采用完全相同的命名，使可理解性降低。

**说明：** 子类、父类成员变量名相同，即使是 public 也是能够通过编译，而局部变量在同一方法内的不同代码块中同名也是合法的，但是要避免使用。对于非 setter / getter 的参数名称也要避免与成员变量名称相同。

**反例：**

```java
public class ConfusingName {
    protected int stock;
    protected String alibaba;
    // 非 setter/getter 的参数名称，不允许与本类成员变量同名
    public void access(String alibaba) {
        if (condition) {
            final int money = 666;
            // ...
        }
        for (int i = 0; i < 10; i++) {
            // 在同一方法体中，不允许与其它代码块中的 money 命名相同
            final int money = 15978;
            // ...
        }
    }
}
class Son extends ConfusingName {
    // 不允许与父类的成员变量名称相同
    private int stock;
}
```

### 第 12 条

**【强制】** 杜绝完全不规范的英文缩写，避免望文不知义。

**反例：** `AbstractClass`“缩写”成 `AbsClass`；`condition`“缩写”成 `condi`；`Function`“缩写”成 `Fu`，此类随意缩写严重降低了代码的可阅读性。

### 第 13 条

**【推荐】** 为了达到代码自解释的目标，任何自定义编程元素在命名时，使用完整的单词组合来表达。

**正例：** 在 JDK 中，对某个对象引用的 volatile 字段进行原子更新的类名为 AtomicReferenceFieldUpdater。

**反例：** 常见的方法内变量为 `int a;` 的定义方式。

### 第 14 条

**【推荐】** 在常量与变量命名时，表示类型的名词放在词尾，以提升辨识度。

**正例：** `startTime / workQueue / nameList / TERMINATED_THREAD_COUNT`

**反例：** `startedAt / QueueOfWork / listName / COUNT_TERMINATED_THREAD`

### 第 15 条

**【推荐】** 如果模块、接口、类、方法使用了设计模式，在命名时要体现出具体模式。

**说明：** 将设计模式体现在名字中，有利于阅读者快速理解架构设计思想。

**正例：**

```java
public class OrderFactory;
public class LoginProxy;
public class ResourceObserver;
```

### 第 16 条

**【推荐】** 接口类中的方法和属性不要加任何修饰符号（public 也不要加），保持代码的简洁性，并加上有效的 Javadoc 注释。尽量不要在接口里定义常量，如果一定要定义，最好确定该常量与接口的方法相关，并且是整个应用的基础常量。

**正例：** 接口方法签名 `void commit();`

接口基础常量 `String COMPANY = "alibaba";`

**反例：** 接口方法定义 `public abstract void commit();`

**说明：** JDK8 中接口允许有默认实现，那么这个 default 方法，是对所有实现类都有价值的默认实现。

### 第 17 条

接口和实现类的命名有两套规则：

1）**【强制】** 对于 Service 和 DAO 类，基于 SOA 的理念，暴露出来的服务一定是接口，内部的实现类用 Impl 的后缀与接口区别。

**正例：** `CacheServiceImpl` 实现 `CacheService` 接口。

2）**【推荐】** 如果是形容能力的接口名称，取对应的形容词为接口名（通常是 –able 结尾的形容词）。

**正例：** `AbstractTranslator` 实现 `Translatable`。

### 第 18 条

**【参考】** 枚举类名带上 Enum 后缀，枚举成员名称需要全大写，单词间用下划线隔开。

**说明：** 枚举其实就是特殊的常量类，且构造方法被默认强制是私有。

**正例：** 枚举名字为 `ProcessStatusEnum` 的成员名称：`SUCCESS / UNKNOWN_REASON`

### 第 19 条

**【参考】** 各层命名规约：

A）Service / DAO 层方法命名规约：

1）获取单个对象的方法用 get 做前缀。

2）获取多个对象的方法用 list 做前缀，复数结尾，如：listObjects

3）获取统计值的方法用 count 做前缀。

4）插入的方法用 save / insert 做前缀。

5）删除的方法用 remove / delete 做前缀。

6）修改的方法用 update 做前缀。

B）领域模型命名规约：

1）数据对象：xxxDO，xxx 即为数据表名。

2）数据传输对象：xxxDTO，xxx 为业务领域相关的名称。

3）展示对象：xxxVO，xxx 一般为网页名称。

4）POJO 是 DO / DTO / BO / VO 的统称，禁止命名成 xxxPOJO。

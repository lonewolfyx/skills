# 一、编程规约（二）常量定义

| 条号 | 等级 | 约束与检查方法 | 页码 |
| --- | --- | --- | --- |
| [1](#第-1-条) | 强制 | 预先定义有业务含义的字面量，禁止直接散写魔法值。检查读写两端是否共用同一个缓存键前缀、状态码或换算常量。 | 3 |
| [2](#第-2-条) | 强制 | 给 `long` 或 `Long` 赋长整数字面量时用大写 `L`，如 `30L`，避免小写字母与数字 1 混淆。 | 3 |
| [3](#第-3-条) | 强制 | 浮点字面量按类型使用大写后缀，`double` 用 `D`，`float` 用 `F`。 | 3 |
| [4](#第-4-条) | 推荐 | 按功能分组管理常量，避免把无关领域的值堆进同一个类。 | 3 |
| [5](#第-5-条) | 推荐 | 按实际复用范围选择定义位置。跨应用常量放在二方库，应用内共用常量放在一方库，子工程或包内共用常量放在对应范围的 `constant` 包。仅类内使用的常量声明为 `private static final`。 | 3 |
| [6](#第-6-条) | 推荐 | 取值限定在固定集合时优先用枚举。各取值关联的编码、描述等属性可以随枚举值一起定义。 | 4 |

## 手册原文

> 下文转排自[《Java 开发手册（黄山版）》1.7.1](https://github.com/alibaba/p3c/blob/6c59c8c36ecd8722c712d5685b8c3822c1c8b030/Java%E5%BC%80%E5%8F%91%E6%89%8B%E5%86%8C%28%E9%BB%84%E5%B1%B1%E7%89%88%29.pdf)（[Apache-2.0](../../LICENSE-p3c.txt)）。上方速查表由本技能整理。

### 第 1 条

**【强制】** 不允许任何魔法值（即未经预先定义的常量）直接出现在代码中。

**反例：**

```java
//  开发者 A 定义了缓存的 key。
String key = "Id#taobao_" + tradeId;
cache.put(key, value);
// 开发者 B 使用缓存时直接复制少了下划线，即 key 是"Id#taobao" + tradeId，导致出现故障。
String key = "Id#taobao" + tradeId;
cache.get(key);
```

### 第 2 条

**【强制】** long 或 Long 赋值时，数值后使用大写 L，不能是小写 l，小写容易跟数字混淆，造成误解。

**说明：** `public static final Long NUM = 2l;` 写的是数字的 21，还是 Long 型的 2？

### 第 3 条

**【强制】** 浮点数类型的数值后缀统一为大写的 D 或 F。

**正例：**

```java
public static final double HEIGHT = 175.5D;
public static final float WEIGHT = 150.3F;
```

### 第 4 条

**【推荐】** 不要使用一个常量类维护所有常量，要按常量功能进行归类，分开维护。

**说明：** 大而全的常量类，杂乱无章，使用查找功能才能定位到要修改的常量，不利于理解，也不利于维护。

**正例：** 缓存相关常量放在类 CacheConsts 下；系统配置相关常量放在类 SystemConfigConsts 下。

### 第 5 条

**【推荐】** 常量的复用层次有五层：跨应用共享常量、应用内共享常量、子工程内共享常量、包内共享常量、类内共享常量。

1）跨应用共享常量：放置在二方库中，通常是 client.jar 中的 constant 目录下。

2）应用内共享常量：放置在一方库中，通常是子模块中的 constant 目录下。

**反例：** 易懂常量也要统一定义成应用内共享常量，两个程序员在两个类中分别定义了表示“是”的常量：

类 A 中：`public static final String YES = "yes";`

类 B 中：`public static final String YES = "y";`

`A.YES.equals(B.YES)`，预期是 true，但实际返回为 false，导致线上问题。

3）子工程内部共享常量：即在当前子工程的 constant 目录下。

4）包内共享常量：即在当前包下单独的 constant 目录下。

5）类内共享常量：直接在类内部 `private static final` 定义。

### 第 6 条

**【推荐】** 如果变量值仅在一个固定范围内变化用 enum 类型来定义。

**说明：** 如果存在名称之外的延伸属性应使用 enum 类型，下面正例中的数字就是延伸信息，表示一年中的第几个季节。

**正例：**

```java
public enum SeasonEnum {
    SPRING(1), SUMMER(2), AUTUMN(3), WINTER(4);
    private int seq;
    SeasonEnum(int seq) {
        this.seq = seq;
    }
    public int getSeq() {
        return seq;
    }
}
```

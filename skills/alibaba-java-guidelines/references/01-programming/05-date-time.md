# 一、编程规约（五）日期时间

| 条号 | 等级 | 约束与检查方法 | 页码 |
| --- | --- | --- | --- |
| [1](#第-1-条) | 强制 | 日期格式中表示日历年份用小写 `y`，如 `yyyy-MM-dd`。大写 `Y` 表示周所属年份，跨年时可能不同。 | 9 |
| [2](#第-2-条) | 强制 | 核对格式字母的大小写。月份用 `M`，分钟用 `m`，24 小时制用 `H`，12 小时制用 `h`。 | 9 |
| [3](#第-3-条) | 强制 | 取当前毫秒时间戳直接调用 `System.currentTimeMillis()`，避免为此构造 `Date`。 | 10 |
| [4](#第-4-条) | 强制 | 禁用 `java.sql.Date`、`java.sql.Time` 和 `java.sql.Timestamp`。 | 10 |
| [5](#第-5-条) | 强制 | 不把日历年固定折算为 365 天。对 `LocalDate` 实例调用 `date.lengthOfYear()` 获取所在年份的天数，按年推算时可用 `date.plusYears(1)`。 | 10 |
| [6](#第-6-条) | 推荐 | 明确 2 月 29 日在下一非闰年的对应日期，验证到期日和周年日的处理。 | 10 |
| [7](#第-7-条) | 推荐 | 月份优先用枚举或常量。使用数字时留意旧版 `Date` 和 `Calendar` 的月份从 0 到 11。 | 10 |

**实践提示** 测试年末和年初、闰日以及下一周年。先区分合同约定的“有效一年”和“有效 365 天”，再决定用年还是天计算。共享格式化器还需检查[一（七）第 5 条](07-concurrency.md)。

## 手册原文

> 下文转排自[《Java 开发手册（黄山版）》1.7.1](https://github.com/alibaba/p3c/blob/6c59c8c36ecd8722c712d5685b8c3822c1c8b030/Java%E5%BC%80%E5%8F%91%E6%89%8B%E5%86%8C%28%E9%BB%84%E5%B1%B1%E7%89%88%29.pdf)（[Apache-2.0](../../LICENSE-p3c.txt)）。上方速查表和实践提示由本技能整理。

### 第 1 条

**【强制】** 日期格式化时，传入 pattern 中表示年份统一使用小写的 y。

**说明：** 日期格式化时，`yyyy` 表示当天所在的年，而大写的 `YYYY` 代表是 week in which year（JDK7 之后引入的概念），意思是当天所在的周属于的年份，一周从周日开始，周六结束，只要本周跨年，返回的 `YYYY` 就是下一年。

**正例：** 表示日期和时间的格式如下所示：

```java
new SimpleDateFormat("yyyy-MM-dd HH:mm:ss")
```

**反例：** 某程序员因使用 `YYYY/MM/dd` 进行日期格式化，`2017/12/31` 执行结果为 `2018/12/31`，造成线上故障。

### 第 2 条

**【强制】** 在日期格式中分清楚大写的 M 和小写的 m，大写的 H 和小写的 h 分别指代的意义。

**说明：** 日期格式中的这两对字母表意如下：

1）表示月份是大写的 M

2）表示分钟则是小写的 m

3）24 小时制的是大写的 H

4）12 小时制的则是小写的 h

### 第 3 条

**【强制】** 获取当前毫秒数：`System.currentTimeMillis()`；而不是 `new Date().getTime()`。

**说明：** 获取纳秒级时间，则使用 System.nanoTime 的方式。在 JDK8 中，针对统计时间等场景，推荐使用 Instant 类。

### 第 4 条

**【强制】** 不允许在程序任何地方中使用：1）java.sql.Date  2）java.sql.Time  3）java.sql.Timestamp。

**说明：** 第 1 个不记录时间，getHours() 抛出异常；第 2 个不记录日期，getYear() 抛出异常；第 3 个在构造方法 `super((time / 1000) * 1000)`，在 Timestamp 属性 fastTime 和 nanos 分别存储秒和纳秒信息。

**反例：** `java.util.Date.after(Date)` 进行时间比较时，当入参是 `java.sql.Timestamp` 时，会触发 JDK BUG（JDK9 已修复），可能导致比较时的意外结果。

### 第 5 条

**【强制】** 禁止在程序中写死一年为 365 天，避免在公历闰年时出现日期转换错误或程序逻辑错误。

**正例：**

```java
// 获取今年的天数
int daysOfThisYear = LocalDate.now().lengthOfYear();
// 获取指定某年的天数
LocalDate.of(2011, 1, 1).lengthOfYear();
```

**反例：**

```java
// 第一种情况：在闰年 366 天时，出现数组越界异常
int[] dayArray = new int[365];
// 第二种情况：一年有效期的会员制，2020 年 1 月 26 日注册，硬编码 365 返回的却是 2021 年 1 月 25 日
Calendar calendar = Calendar.getInstance();
calendar.set(2020, 1, 26);
calendar.add(Calendar.DATE, 365);
```

### 第 6 条

**【推荐】** 避免公历闰年 2 月问题。闰年的 2 月份有 29 天，一年后的那一天不可能是 2 月 29 日。

### 第 7 条

**【推荐】** 使用枚举值来指代月份。如果使用数字，注意 Date，Calendar 等日期相关类的月份 month 取值范围从 0 到 11 之间。

**说明：** 参考 JDK 原生注释，Month value is 0-based. e.g., 0 for January.

**正例：** Calendar.JANUARY，Calendar.FEBRUARY，Calendar.MARCH 等来指代相应月份来进行传参或比较。

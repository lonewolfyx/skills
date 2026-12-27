# 五、MySQL 数据库（四）ORM 映射

| 条号 | 等级 | 约束与检查方法 | 页码 |
| --- | --- | --- | --- |
| [1](#第-1-条) | 强制 | 明确列出所需字段，禁用 `SELECT *`。统计行数的 `COUNT(*)` 适用[五（三）第 1 条](03-sql.md)。 | 35 |
| [2](#第-2-条) | 强制 | 将以 `is_` 开头的布尔列显式映射为不含 `is` 前缀的 POJO 属性，如 `<result column="is_archived" property="archived"/>`。 | 35 |
| [3](#第-3-条) | 强制 | 在 XML 映射中为每张表定义 `resultMap`，即使列名与属性名一致，也不用 `resultClass` 代替。 | 35 |
| [4](#第-4-条) | 强制 | 用 MyBatis 的 `#{value}` 或 iBATIS 的 `#value#` 绑定值参数，禁止通过 `${value}` 拼接参数。 | 35 |
| [5](#第-5-条) | 强制 | iBATIS 分页避免用 `queryForList(statementName, start, size)` 在内存截取结果，把分页条件放进 SQL。 | 35 |
| [6](#第-6-条) | 强制 | 明确返回模型及其字段类型，禁止直接用 `HashMap` 或 `Hashtable` 输出查询结果。 | 36 |
| [7](#第-7-条) | 强制 | 更新记录时同步将 `update_time` 设为当前时间。 | 36 |
| [8](#第-8-条) | 推荐 | 按业务操作限定更新字段，避免通用接口将传入对象的所有属性写回而覆盖未改动的值。 | 36 |
| [9](#第-9-条) | 参考 | 按需使用 `@Transactional`。核对事务开销、回滚范围以及缓存、搜索索引、消息和统计数据的补偿方式。 | 36 |
| [10](#第-10-条) | 参考 | 维护 iBATIS 条件时，`<isEqual>` 比较属性与 `compareValue`，`<isNotEmpty>` 排除空值和空串，`<isNotNull>` 仅排除 `null`。 | 36 |

**实践提示** [MyBatis 参数绑定](https://mybatis.org/mybatis-3/sqlmap-xml.html)适用于值。遇到 `ORDER BY ${sort}`，把请求中的排序选项映射到预先写好的列名和方向分支，拒绝未知选项。改成 `ORDER BY #{sort}` 不能实现动态选列。

## 手册原文

> 下文转排自[《Java 开发手册（黄山版）》1.7.1](https://github.com/alibaba/p3c/blob/6c59c8c36ecd8722c712d5685b8c3822c1c8b030/Java%E5%BC%80%E5%8F%91%E6%89%8B%E5%86%8C%28%E9%BB%84%E5%B1%B1%E7%89%88%29.pdf)（[Apache-2.0](../../LICENSE-p3c.txt)）。上方速查表和实践提示由本技能整理。

### 第 1 条

**【强制】** 在表查询中，一律不要使用 `*` 作为查询的字段列表，需要哪些字段必须明确写明。

**说明：**

1）增加查询分析器解析成本。

2）增减字段容易与 resultMap 配置不一致。

3）无用字段增加网络消耗，尤其是 text 类型的字段。

### 第 2 条

**【强制】** POJO 类的布尔属性不能加 is，而数据库字段必须加 is_，要求在 resultMap 中进行字段与属性之间的映射。

**说明：** 参见定义 POJO 类以及数据库字段定义规定，在 sql.xml 增加映射，是必须的。

### 第 3 条

**【强制】** 不要用 resultClass 当返回参数，即使所有类属性名与数据库字段一一对应，也需要定义`<resultMap>`；反过来，每一个表也必然有一个`<resultMap>`与之对应。

**说明：** 配置映射关系，使字段与 DO 类解耦，方便维护。

### 第 4 条

**【强制】** sql.xml 配置参数使用：`#{}`，`#param#` 不要使用 `${}` 此种方式容易出现 SQL 注入。

### 第 5 条

**【强制】** iBATIS 自带的 queryForList(String statementName，int start，int size) 不推荐使用。

**说明：** 其实现方式是在数据库取到 statementName 对应的 SQL 语句的所有记录，再通过 subList 取 start，size 的子集合，线上因为这个原因曾经出现过 OOM。

**正例：**

```java
Map<String, Object> map = new HashMap<>(16);
map.put("start", start);
map.put("size", size);
```

### 第 6 条

**【强制】** 不允许直接拿 HashMap 与 Hashtable 作为查询结果集的输出。

**反例：** 某同学为避免写一个`<resultMap>xxx</resultMap>`，直接使用 Hashtable 来接收数据库返回结果，结果出现日常是把 bigint 转成 Long 值，而线上由于数据库版本不一样，解析成 BigInteger，导致线上问题。

### 第 7 条

**【强制】** 更新数据表记录时，必须同时更新记录对应的 update_time 字段值为当前时间。

### 第 8 条

**【推荐】** 不要写一个大而全的数据更新接口。传入为 POJO 类，不管是不是自己的目标更新字段，都进行 `update table set c1 = value1 , c2 = value2 , c3 = value3`；这是不对的。执行 SQL 时，不要更新无改动的字段，一是易出错；二是效率低；三是增加 binlog 存储。

### 第 9 条

**【参考】** @Transactional 事务不要滥用。事务会影响数据库的 QPS，另外使用事务的地方需要考虑各方面的回滚方案，包括缓存回滚、搜索引擎回滚、消息补偿、统计修正等。

### 第 10 条

**【参考】** `<isEqual>`中的 compareValue 是与属性值对比的常量，一般是数字，表示相等时带上此条件；`<isNotEmpty>`表示不为空且不为 null 时执行；`<isNotNull>`表示不为 null 值时执行。

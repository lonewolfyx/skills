---
name: alibaba-java-guidelines
description: 依据阿里巴巴《Java 开发手册（黄山版）》编写、重构或审查 Java 代码及相关 API、MyBatis 和 MySQL 变更，解释 P3C 规约并给出修复建议。
---

# 阿里巴巴 Java 开发规范（黄山版）

[技能入口](SKILL.md)以[黄山版 1.7.1（2022-02-03）](https://github.com/alibaba/p3c/blob/6c59c8c36ecd8722c712d5685b8c3822c1c8b030/Java%E5%BC%80%E5%8F%91%E6%89%8B%E5%86%8C%28%E9%BB%84%E5%B1%B1%E7%89%88%29.pdf)为依据。正文按原目录逐条列出。目录和规则表中的数字对应印刷起始页，查阅 PDF 时加 3 即为阅读器页码。

## 文档结构

每份章节文档分为两部分：

1. 速查表：逐条列出等级、检查方法和页码，条号可点击跳转到下文原文。部分章节附有 **实践提示**，是落地建议。
2. `## 手册原文`：每条规约在 `### 第 N 条` 下列出原文，包括规约本身及其 **说明：**、**正例：**、**反例：**，代码和表格按原书转排。同一规约中带有独立等级的分项保留在父条目内。应用分层图见 [01-layers.jpg](references/06-project-structure/01-layers.jpg)。

附录同样补齐了原书的版本历史、专有名词解释，以及错误码表的中文描述和说明列。转排的手册原文遵循 Apache-2.0，见 [LICENSE-p3c.txt](LICENSE-p3c.txt)。

## 使用方式

1. 明确任务范围。审查时只读变更及必要的上下文，开发或重构时只修改相关部分，查询规范时直接解释适用条件并举例。
2. 先看项目使用的 JDK、框架、数据库及现有约定。沿调用链核对实际行为，例如从表字段、映射、Java 属性一路检查到序列化后的 JSON。
3. 按目录查阅相关章节。先看速查表；需要原文措辞、说明中的理由或正反例来编写修复方案、说明问题时，再跳到 `## 手册原文` 下对应的 `### 第 N 条`。用户要求完整审查时按原书顺序检查，并注明因缺少上下文无法判断的部分。**【强制】** 为手册要求，**【推荐】** 表示优先采用，**【参考】** 用于辅助判断。**实践提示** 是落地建议。规范等级与故障严重程度分别判断。
4. 保持用户指定的行为和已发布接口兼容。若项目约束或运行时特性与手册有差异，说明冲突和可行的兼容方案。避免无关改名、全局格式化、引入依赖或迁移数据。

## 黄山版目录

- **一、编程规约** · 1
    - [（一）命名风格](references/01-programming/01-naming-style.md) · 1
    - [（二）常量定义](references/01-programming/02-constants.md) · 3
    - [（三）代码格式](references/01-programming/03-formatting.md) · 4
    - [（四）OOP 规约](references/01-programming/04-oop.md) · 6
    - [（五）日期时间](references/01-programming/05-date-time.md) · 9
    - [（六）集合处理](references/01-programming/06-collections.md) · 10
    - [（七）并发处理](references/01-programming/07-concurrency.md) · 14
    - [（八）控制语句](references/01-programming/08-control-flow.md) · 17
    - [（九）注释规约](references/01-programming/09-comments.md) · 20
    - [（十）前后端规约](references/01-programming/10-web-api.md) · 21
    - [（十一）其他](references/01-programming/11-other.md) · 23
- **二、异常日志** · 24
    - [（一）错误码](references/02-exceptions-and-logging/01-error-codes.md) · 24
    - [（二）异常处理](references/02-exceptions-and-logging/02-exception-handling.md) · 25
    - [（三）日志规约](references/02-exceptions-and-logging/03-logging.md) · 26
- **[三、单元测试](references/03-unit-testing.md)** · 29
- **[四、安全规约](references/04-security.md)** · 31
- **五、MySQL 数据库** · 32
    - [（一）建表规约](references/05-mysql/01-table-design.md) · 32
    - [（二）索引规约](references/05-mysql/02-indexes.md) · 33
    - [（三）SQL 语句](references/05-mysql/03-sql.md) · 34
    - [（四）ORM 映射](references/05-mysql/04-orm.md) · 35
- **六、工程结构** · 37
    - [（一）应用分层](references/06-project-structure/01-layers.md) · 37
    - [（二）二方库依赖](references/06-project-structure/02-internal-libraries.md) · 38
    - [（三）服务器](references/06-project-structure/03-servers.md) · 39
- **[七、设计规约](references/07-design.md)** · 40
- **[附 1　版本历史](references/08-appendices/01-version-history.md)** · 42
- **[附 2　专有名词解释](references/08-appendices/02-glossary.md)** · 44
- **[附 3　错误码列表](references/08-appendices/03-error-codes.md)** · 45

## 交付方式

- **审查** 按实际影响排序，列出位置、触发条件、后果、条款等级和最小修复建议。原因从代码上看不出时，附上该条手册的说明或反例。引用格式如 `一（七）第 6 条【强制】`。同一条内等级不同的分项应精确到项，如 `一（四）第 13 条第 3 项【推荐】`。证据不全时说明待核实项。无明确问题时交代已检查的范围。
- **开发与重构** 说明修改内容及实际验证结果。优先复用已有测试，覆盖相关边界，如重复键、异常回滚或 JSON 往返。列出未验证的部分。
- **规范查询** 解释条目适用范围，区分规范偏差和运行时错误。需要说明依据时，引用 `## 手册原文` 中的说明或正反例。查找错误码时先核对附 3。仅在存在解释分歧或需核对版面时回查 PDF，不猜测编号。

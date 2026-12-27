---
name: alibaba-java-guidelines
description: Apply the Alibaba Java Development Handbook (阿里巴巴《Java 开发手册》黄山版, P3C) when writing, refactoring, or reviewing Java code and related API, MyBatis, or MySQL changes. Use it to explain rules, check compliance, or fix violations.
---

# Alibaba Java Guidelines (黄山版)

Use the [Huangshan edition, v1.7.1, 2022-02-03](https://github.com/alibaba/p3c/blob/6c59c8c36ecd8722c712d5685b8c3822c1c8b030/Java%E5%BC%80%E5%8F%91%E6%89%8B%E5%86%8C%28%E9%BB%84%E5%B1%B1%E7%89%88%29.pdf). Each Chinese reference follows the handbook's original rule order. The numbers below and in the tables are printed page numbers. Add 3 for the PDF viewer. [中文使用说明](SKILL_ZH.md)

## Reference layout

Each section file has two parts:

1. A summary table of every rule with its level, check method and page. Rule numbers link to the full text below. Some sections add **实践提示** with implementation advice.
2. `## 手册原文` — the handbook text of every rule under `### 第 N 条`: the rule, then its **说明：**, **正例：** and **反例：** with code and tables, transcribed as printed. Sub-items that carry their own level stay inside the parent rule. The application-layering diagram is [01-layers.jpg](references/06-project-structure/01-layers.jpg).

The appendices also carry the original version history, glossary definitions and the error-code table with its 中文描述 and 说明 columns. Transcribed handbook text is Apache-2.0; see [LICENSE-p3c.txt](LICENSE-p3c.txt).

## Workflow

1. Identify the requested scope and mode. For a review, inspect the diff or snippet and necessary callers without editing. For implementation, change only the relevant paths. For a rule question, answer with the applicable rule and a small example.
2. Determine the JDK, framework, database and project conventions that affect this change. Follow the data or failure path across layers when needed. A Java field alone does not establish the JSON representation or database mapping.
3. Read just the relevant sections below. Start from the summary table, then open the matching `### 第 N 条` under `## 手册原文` when you need the exact wording, the reasoning in 说明, or a 正例 / 反例 to shape a fix or justify a finding. For a full handbook review, follow the chapter order and identify any sections that cannot be evaluated from the available evidence. Apply **【强制】** as handbook requirements, **【推荐】** as recommendations and **【参考】** as contextual guidance. **实践提示** gives implementation advice. Keep these levels separate from actual impact.
4. Preserve the user's requirements and published contracts. When a local constraint or newer runtime conflicts with the handbook, explain the specific difference and offer a compatible change. Avoid unrelated formatting, renames, migrations and new dependencies.

## Handbook contents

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

## Output

- **Review** — Lead with concrete findings ordered by impact. Give the location, trigger, consequence, relevant section and level, then a minimal fix. Add the handbook's own 说明 or 反例 for that rule when the reason is not obvious from the code. Cite the rule as printed, e.g. `一（七）第 6 条【强制】`. For mixed levels, include the subitem, e.g. `一（四）第 13 条第 3 项【推荐】`. If evidence is incomplete, identify the missing check. If no issues are found, say what was reviewed.
- **Implementation** — Summarize the changes and the checks actually run. Exercise the affected boundary with the project's tests where available, such as duplicate keys, a failed transaction or a JSON round trip. Mention remaining gaps.
- **Rule lookup** — Cite the relevant section and distinguish a handbook deviation from a runtime bug. Quote 说明 / 正例 / 反例 from `## 手册原文` when the rationale matters. Use Appendix 3 to look up codes. Consult the linked edition only for a disputed interpretation or page layout. Never guess a rule number or error code.

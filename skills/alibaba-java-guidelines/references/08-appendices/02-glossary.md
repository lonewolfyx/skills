# 附 2　专有名词解释

本表按手册第 44 页的编号解释术语。处理既有项目时，先确认项目内同名对象的职责。

| 序号 | 术语 | 在手册中的含义 |
| --- | --- | --- |
| 1 | POJO | 主要包含访问器和 `toString()` 的简单 Java 对象，手册将 DO、DTO、BO、VO 归入此类。 |
| 2 | DO | 数据对象，与表结构对应，由 DAO 向上层传递。 |
| 3 | PO | 持久化对象，与表对应，本文中职责接近 DO。 |
| 4 | DTO | 传输对象，承载 Service 或 Manager 向外提供的数据。 |
| 5 | BO | 业务对象，表达由业务层处理或封装的业务信息。 |
| 6 | Query | 查询条件对象。手册建议超过两个条件时使用专门的查询模型，避免以 `Map` 传参。 |
| 7 | VO | 展示对象，通常由 Web 层传给渲染层。 |
| 8 | CAS | 比较并交换。以原子操作比较目标位置与期望值，匹配才写入新值。 |
| 9 | GAV | Maven 的 `groupId`、`artifactId` 与 `version` 三项坐标。 |
| 10 | OOP | 面向对象编程，本手册相关条款约束类、对象及其协作方式。 |
| 11 | AQS | `AbstractQueuedSynchronizer`，以等待队列支撑同步器实现，常见于锁、信号量及倒计时器。 |
| 12 | ORM | 对象与关系数据之间的映射。手册的映射示例主要针对 iBATIS 和 MyBatis。 |
| 13 | NPE | `NullPointerException`，常见于解引用空对象或拆箱空包装值。 |
| 14 | OOM | `OutOfMemoryError`，JVM 无法满足内存分配需求。 |
| 15 | GMT | 格林尼治平时。手册在前后端时间格式中使用的时间基准，与协调世界时 UTC 的定义有别。 |
| 16 | 一方库 | 本工程各子模块之间复用的内部库。 |
| 17 | 二方库 | 组织内发布到共享仓库、供其他应用依赖的库。 |
| 18 | 三方库 | 来自本组织之外的开源依赖。 |

## 手册原文

> 下文转排自[《Java 开发手册（黄山版）》1.7.1](https://github.com/alibaba/p3c/blob/6c59c8c36ecd8722c712d5685b8c3822c1c8b030/Java%E5%BC%80%E5%8F%91%E6%89%8B%E5%86%8C%28%E9%BB%84%E5%B1%B1%E7%89%88%29.pdf)（[Apache-2.0](../../LICENSE-p3c.txt)）。上方释义由本技能整理。

1. **POJO（Plain Ordinary Java Object）**：在本规约中，POJO 专指只有 setter / getter / toString 的简单类，包括 DO / DTO / BO / VO 等。

2. **DO（Data Object）**：阿里巴巴专指数据库表一一对应的 POJO 类。 此对象与数据库表结构一一对应，通过 DAO 层向上传输数据源对象。

3. **PO（Persistent Object）**：也指数据库表一一对应的 POJO 类。 此对象与数据库表结构一一对应，通过 DAO 层向上传输数据源对象。

4. **DTO（Data Transfer Object）**：数据传输对象，Service 或 Manager 向外传输的对象。

5. **BO（Business Object）**：业务对象，可以由 Service 层输出的封装业务逻辑的对象。

6. **Query**：数据查询对象，各层接收上层的查询请求。注意超过 2 个参数的查询封装，禁止使用 Map 类来传输。

7. **VO（View Object）**：显示层对象，通常是 Web 向模板渲染引擎层传输的对象。

8. **CAS（Compare And Swap）**：解决多线程并行情况下使用锁造成性能损耗的一种机制，这是硬件实现的原子操作。CAS 操作包含三个操作数：内存位置、预期原值和新值。如果内存位置的值与预期原值相匹配，那么处理器会自动将该位置值更新为新值。否则，处理器不做任何操作。

9. **GAV（GroupId、ArtifactId、Version）**：Maven 坐标，是用来唯一标识 jar 包。

10. **OOP（Object Oriented Programming）**：本文泛指类、对象的编程处理方式。

11. **AQS（AbstractQueuedSynchronizer）**：利用先进先出队列实现的底层同步工具类，它是很多上层同步实现类的基础，比如： ReentrantLock、CountDownLatch、 Semaphore 等，它们通过继承 AQS 实现其模版方法，然后将 AQS 子类作为同步组件的内部类，通常命名为 Sync。

12. **ORM（Object Relation Mapping）**：对象关系映射，对象领域模型与底层数据之间的转换，本文泛指 iBATIS，mybatis 等框架。

13. **NPE（java.lang.NullPointerException）**：空指针异常。

14. **OOM（Out Of Memory）**：源于 java.lang.OutOfMemoryError，当 JVM 没有足够的内存来为对象分配空间并且垃圾回收器也无法回收空间时，系统出现的严重状况。

15. **GMT（Greenwich Mean Time）**：指位于英国伦敦郊区的皇家格林尼治天文台的标准时间，因为本初子午线被定义在通过那里的经线。地球每天的自转是有些不规则的，而且正在缓慢减速，现在的标准时间是协调世界时（UTC），它由原子钟提供。

16. **一方库**：本工程内部子项目模块依赖的库（jar 包）。

17. **二方库**：公司内部发布到中央仓库，可供公司内部其它应用依赖的库（jar 包）。

18. **三方库**：公司之外的开源库（jar 包）。

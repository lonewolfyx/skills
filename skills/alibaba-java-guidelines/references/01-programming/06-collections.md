# 一、编程规约（六）集合处理

| 条号 | 等级 | 约束与检查方法 | 页码 |
| --- | --- | --- | --- |
| [1](#第-1-条) | 强制 | 覆写 `equals` 时同步覆写 `hashCode`。自定义对象用作 `Set` 元素或 `Map` 键时检查两者，相等对象必须具有相同的哈希值。 | 10 |
| [2](#第-2-条) | 强制 | 判断集合或映射是否没有元素时用 `isEmpty()`，避免以 `size() == 0` 判空。 | 10 |
| [3](#第-3-条) | 强制 | 调用 `Collectors.toMap` 时显式传入合并函数，明确遇到重复键时如何处理两个值。 | 10 |
| [4](#第-4-条) | 强制 | 收集到 `Map` 前处理可能为 `null` 的映射值。即使指定了合并函数，`Collectors.toMap` 也可能因空值抛出 `NullPointerException`。 | 11 |
| [5](#第-5-条) | 强制 | 用 `List` 接收 `ArrayList.subList` 返回的视图，禁止强转为 `ArrayList`。 | 11 |
| [6](#第-6-条) | 强制 | 禁止向 `Map` 的 `keySet()`、`values()`、`entrySet()` 视图添加元素，新增映射时操作原 `Map`。 | 11 |
| [7](#第-7-条) | 强制 | 不增删 `Collections.emptyList()`、`Collections.singletonList()` 等不可变列表的内容。 | 11 |
| [8](#第-8-条) | 强制 | 绕过 `subList` 直接增删父列表会使旧视图失效。需要独立增删时，在修改父列表前用 `new ArrayList<>(view)` 复制。 | 11 |
| [9](#第-9-条) | 强制 | 集合转数组用带数组参数的 `toArray`，传入与元素类型相符的零长数组，例如 `orders.toArray(new Order[0])`。 | 11 |
| [10](#第-10-条) | 强制 | 调用 `addAll` 前检查输入的集合引用，确保其不为 `null`。 | 12 |
| [11](#第-11-条) | 强制 | `Arrays.asList` 返回固定长度的列表，禁止增删或清空。原数组和列表共享存储，替换元素会互相影响。 | 12 |
| [12](#第-12-条) | 强制 | 按 PECS 选择通配符。用 `? extends T` 读取，避免向其中添加元素。用 `? super T` 写入，不能把取出的元素直接当作 `T`。 | 12 |
| [13](#第-13-条) | 强制 | 从原始类型集合接收数据时，在按目标类型使用元素前用 `instanceof` 核验类型，防止隐式强转失败。 | 12 |
| [14](#第-14-条) | 强制 | 增强 `for` 遍历时不直接增删原集合。边遍历边删除用支持删除的迭代器及其 `remove()`。并发访问时用同一把锁保护迭代和修改。 | 12 |
| [15](#第-15-条) | 强制 | JDK 7 及以上检查 `Comparator` 的比较结果。交换参数后符号相反，大小关系可传递，比较为零的两个对象与任意第三者比较时符号一致。 | 13 |
| [16](#第-16-条) | 推荐 | JDK 7 起创建泛型集合时可用 `<>` 推断类型，避免重复声明类型参数。 | 13 |
| [17](#第-17-条) | 推荐 | 初始化集合时指定容量。为 `HashMap` 估算容量时按预计元素数除以负载因子再加一，减少扩容。 | 13 |
| [18](#第-18-条) | 推荐 | 同时遍历键和值时用 `entrySet()`，JDK 8 起也可用 `Map.forEach`，避免按键逐次回查。 | 13 |
| [19](#第-19-条) | 推荐 | 核对具体实现的空值限制。`Hashtable`、`ConcurrentHashMap` 不接受空键或空值，`HashMap` 两者均可。按自然顺序排序的 `TreeMap` 可用空值，不能用空键。 | 13 |
| [20](#第-20-条) | 参考 | 区分按比较规则排序和保持遍历顺序两种需求。不要依赖 `HashMap` 恰好呈现的顺序。 | 14 |
| [21](#第-21-条) | 参考 | 批量去重或频繁判断元素是否存在时考虑 `Set`，避免循环中反复调用 `List.contains`。 | 14 |

**实践提示** 按商品合计数量可用 `Collectors.toMap(Line::sku, Line::quantity, Integer::sum)`。若重复 SKU 代表数据错误，应明确报错，避免静默覆盖。分别测试重复键和数量缺失的路径。

## 手册原文

> 下文转排自[《Java 开发手册（黄山版）》1.7.1](https://github.com/alibaba/p3c/blob/6c59c8c36ecd8722c712d5685b8c3822c1c8b030/Java%E5%BC%80%E5%8F%91%E6%89%8B%E5%86%8C%28%E9%BB%84%E5%B1%B1%E7%89%88%29.pdf)（[Apache-2.0](../../LICENSE-p3c.txt)）。上方速查表和实践提示由本技能整理。

### 第 1 条

**【强制】** 关于 hashCode 和 equals 的处理，遵循如下规则：

1）只要覆写 equals，就必须覆写 hashCode。

2）因为 Set 存储的是不重复的对象，依据 hashCode 和 equals 进行判断，所以 Set 存储的对象必须覆写这两种方法。

3）如果自定义对象作为 Map 的键，那么必须覆写 hashCode 和 equals。

**说明：** String 因为覆写了 hashCode 和 equals 方法，所以可以愉快地将 String 对象作为 key 来使用。

### 第 2 条

**【强制】** 判断所有集合内部的元素是否为空，使用 `isEmpty()` 方法，而不是 `size() == 0` 的方式。

**说明：** 在某些集合中，前者的时间复杂度为 O(1)，而且可读性更好。

**正例：**

```java
Map<String, Object> map = new HashMap<>(16);
if (map.isEmpty()) {
    System.out.println("no element in this map.");
}
```

### 第 3 条

**【强制】** 在使用 java.util.stream.Collectors 类的 toMap() 方法转为 Map 集合时，一定要使用参数类型为 BinaryOperator，参数名为 mergeFunction 的方法，否则当出现相同 key 时会抛出 IllegalStateException 异常。

**说明：** 参数 mergeFunction 的作用是当出现 key 重复时，自定义对 value 的处理策略。

**正例：**

```java
List<Pair<String, Double>> pairArrayList = new ArrayList<>(3);
pairArrayList.add(new Pair<>("version", 12.10));
pairArrayList.add(new Pair<>("version", 12.19));
pairArrayList.add(new Pair<>("version", 6.28));

// 生成的 map 集合中只有一个键值对：{version=6.28}
Map<String, Double> map = pairArrayList.stream()
    .collect(Collectors.toMap(Pair::getKey, Pair::getValue, (v1, v2) -> v2));
```

**反例：**

```java
String[] departments = new String[]{"RDC", "RDC", "KKB"};
// 抛出 IllegalStateException 异常
Map<Integer, String> map = Arrays.stream(departments)
    .collect(Collectors.toMap(String::hashCode, str -> str));
```

### 第 4 条

**【强制】** 在使用 java.util.stream.Collectors 类的 toMap() 方法转为 Map 集合时，一定要注意当 value 为 null 时会抛 NPE 异常。

**说明：** 在 java.util.HashMap 的 merge 方法里会进行如下的判断：

```java
if (value == null || remappingFunction == null)
    throw new NullPointerException();
```

**反例：**

```java
List<Pair<String, Double>> pairArrayList = new ArrayList<>(2);
pairArrayList.add(new Pair<>("version1", 8.3));
pairArrayList.add(new Pair<>("version2", null));

// 抛出 NullPointerException 异常
Map<String, Double> map = pairArrayList.stream()
    .collect(Collectors.toMap(Pair::getKey, Pair::getValue, (v1, v2) -> v2));
```

### 第 5 条

**【强制】** ArrayList 的 subList 结果不可强转成 ArrayList，否则会抛出 ClassCastException 异常：`java.util.RandomAccessSubList cannot be cast to java.util.ArrayList`。

**说明：** subList() 返回的是 ArrayList 的内部类 SubList，并不是 ArrayList 本身，而是 ArrayList 的一个视图，对于 SubList 的所有操作最终会反映到原列表上。

### 第 6 条

**【强制】** 使用 Map 的方法 keySet() / values() / entrySet() 返回集合对象时，不可以对其进行添加元素操作，否则会抛出 UnsupportedOperationException 异常。

### 第 7 条

**【强制】** Collections 类返回的对象，如：`emptyList()` / `singletonList()` 等都是 immutable list，不可对其进行添加或者删除元素的操作。

**反例：** 如果查询无结果，返回 `Collections.emptyList()` 空集合对象，调用方一旦在返回的集合中进行了添加元素的操作，就会触发 UnsupportedOperationException 异常。

### 第 8 条

**【强制】** 在 subList 场景中，高度注意对父集合元素的增加或删除，均会导致子列表的遍历、增加、删除产生 ConcurrentModificationException 异常。

**说明：** 抽查表明，90% 的程序员对此知识点都有错误的认知。

### 第 9 条

**【强制】** 使用集合转数组的方法，必须使用集合的 `toArray(T[] array)`，传入的是类型完全一致、长度为 0 的空数组。

**反例：** 直接使用 toArray 无参方法存在问题，此方法返回值只能是 Object[]类，若强转其它类型数组将出现 ClassCastException 错误。

**正例：**

```java
List<String> list = new ArrayList<>(2);
list.add("guan");
list.add("bao");
String[] array = list.toArray(new String[0]);
```

**说明：** 使用 toArray 带参方法，数组空间大小的 length：

1）等于 0，动态创建与 size 相同的数组，性能最好。

2）大于 0 但小于 size，重新创建大小等于 size 的数组，增加 GC 负担。

3）等于 size，在高并发情况下，数组创建完成之后，size 正在变大的情况下，负面影响与 2 相同。

4）大于 size，空间浪费，且在 size 处插入 null 值，存在 NPE 隐患。

### 第 10 条

**【强制】** 使用 Collection 接口任何实现类的 addAll() 方法时，要对输入的集合参数进行 NPE 判断。

**说明：** 在 `ArrayList#addAll` 方法的第一行代码即 `Object[] a = c.toArray()`；其中 c 为输入集合参数，如果为 null，则直接抛出异常。

### 第 11 条

**【强制】** 使用工具类 `Arrays.asList()` 把数组转换成集合时，不能使用其修改集合相关的方法，它的 add / remove / clear 方法会抛出 UnsupportedOperationException 异常。

**说明：** asList 的返回对象是一个 Arrays 内部类，并没有实现集合的修改方法。Arrays.asList 体现的是适配器模式，只是转换接口，后台的数据仍是数组。

```java
String[] str = new String[]{ "yang", "guan", "bao" };
List list = Arrays.asList(str);
```

第一种情况：`list.add("yangguanbao");` 运行时异常。

第二种情况：`str[0] = "change";` list 中的元素也会随之修改，反之亦然。

### 第 12 条

**【强制】** 泛型通配符`<? extends T>`来接收返回的数据，此写法的泛型集合不能使用 add 方法，而`<? super T>`不能使用 get 方法，两者在接口调用赋值的场景中容易出错。

**说明：** 扩展说一下 PECS(Producer Extends Consumer Super) 原则，即频繁往外读取内容的，适合用`<? extends T>`，经常往里插入的，适合用`<? super T>`

### 第 13 条

**【强制】** 在无泛型限制定义的集合赋值给泛型限制的集合时，在使用集合元素时，需要进行 instanceof 判断，避免抛出 ClassCastException 异常。

**说明：** 毕竟泛型是在 JDK5 后才出现，考虑到向前兼容，编译器是允许非泛型集合与泛型集合互相赋值。

**反例：**

```java
List<String> generics = null;
List notGenerics = new ArrayList(10);
notGenerics.add(new Object());
notGenerics.add(new Integer(1));
generics = notGenerics;
// 此处抛出 ClassCastException 异常
String string = generics.get(0);
```

### 第 14 条

**【强制】** 不要在 foreach 循环里进行元素的 remove / add 操作。remove 元素请使用 iterator 方式，如果并发操作，需要对 iterator 对象加锁。

**正例：**

```java
List<String> list = new ArrayList<>();
list.add("1");
list.add("2");
Iterator<String> iterator = list.iterator();
while (iterator.hasNext()) {
    String item = iterator.next();
    if (删除元素的条件) {
        iterator.remove();
    }
}
```

**反例：**

```java
for (String item : list) {
    if ("1".equals(item)) {
        list.remove(item);
    }
}
```

**说明：** 反例中的执行结果肯定会出乎大家的意料，那么试一下把“1”换成“2”会是同样的结果吗？

### 第 15 条

**【强制】** 在 JDK7 版本及以上，Comparator 实现类要满足如下三个条件，不然 Arrays.sort，Collections.sort 会抛 IllegalArgumentException 异常。

**说明：** 三个条件如下

1）x，y 的比较结果和 y，x 的比较结果相反。

2）`x > y`，`y > z`，则 `x > z`。

3）`x = y`，则 x，z 比较结果和 y，z 比较结果相同。

**反例：** 下例中没有处理相等的情况，交换两个对象判断结果并不互反，不符合第一个条件，在实际使用中可能会出现异常。

```java
new Comparator<Student>() {
    @Override
    public int compare(Student o1, Student o2) {
        return o1.getId() > o2.getId() ? 1 : -1;
    }
};
```

### 第 16 条

**【推荐】** 泛型集合使用时，在 JDK7 及以上，使用 diamond 语法或全省略。

**说明：** 菱形泛型，即 diamond，直接使用`<>`来指代前边已经指定的类型。

**正例：**

```java
// diamond 方式，即<>
HashMap<String, String> userCache = new HashMap<>(16);
// 全省略方式
ArrayList<User> users = new ArrayList(10);
```

### 第 17 条

**【推荐】** 集合初始化时，指定集合初始值大小。

**说明：** HashMap 使用构造方法 `HashMap(int initialCapacity)` 进行初始化时，如果暂时无法确定集合大小，那么指定默认值（16）即可。

**正例：** `initialCapacity = (需要存储的元素个数 / 负载因子) + 1`。注意负载因子（即 loaderfactor）默认为 0.75，如果暂时无法确定初始值大小，请设置为 16（即默认值）。

**反例：** HashMap 需要放置 1024 个元素，由于没有设置容量初始大小，随着元素增加而被迫不断扩容，resize() 方法总共会调用 8 次，反复重建哈希表和数据迁移。当放置的集合元素个数达千万级时会影响程序性能。

### 第 18 条

**【推荐】** 使用 entrySet 遍历 Map 类集合 KV，而不是 keySet 方式进行遍历。

**说明：** keySet 其实是遍历了 2 次，一次是转为 Iterator 对象，另一次是从 hashMap 中取出 key 所对应的 value。而 entrySet 只是遍历了一次就把 key 和 value 都放到了 entry 中，效率更高。如果是 JDK8，使用 Map.forEach 方法。

**正例：** values() 返回的是 V 值集合，是一个 list 集合对象；keySet() 返回的是 K 值集合，是一个 Set 集合对象；entrySet() 返回的是 K-V 值组合的 Set 集合。

### 第 19 条

**【推荐】** 高度注意 Map 类集合 K / V 能不能存储 null 值的情况，如下表格：

| 集合类 | Key | Value | Super | 说明 |
| --- | --- | --- | --- | --- |
| Hashtable | 不允许为 null | 不允许为 null | Dictionary | 线程安全 |
| TreeMap | 不允许为 null | 允许为 null | AbstractMap | 线程不安全 |
| ConcurrentHashMap | 不允许为 null | 不允许为 null | AbstractMap | 锁分段技术（JDK8:CAS） |
| HashMap | 允许为 null | 允许为 null | AbstractMap | 线程不安全 |

**反例：** 由于 HashMap 的干扰，很多人认为 ConcurrentHashMap 是可以置入 null 值，而事实上，存储 null 值时会抛出 NPE 异常。

### 第 20 条

**【参考】** 合理利用好集合的有序性（sort）和稳定性（order），避免集合的无序性（unsort）和不稳定性（unorder）带来的负面影响。

**说明：** 有序性是指遍历的结果是按某种比较规则依次排列的，稳定性指集合每次遍历的元素次序是一定的。如：ArrayList 是 order / unsort；HashMap 是 unorder / unsort；TreeSet 是 order / sort。

### 第 21 条

**【参考】** 利用 Set 元素唯一的特性，可以快速对一个集合进行去重操作，避免使用 List 的 contains() 进行遍历去重或者判断包含操作。

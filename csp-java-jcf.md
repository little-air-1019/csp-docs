# Java Collections Framework 講義

## Intro：什麼是 Java Collections Framework

在實際專案開發中，大約有 80% 的時間都在處理「一堆資料」：一堆客戶、一堆訂單、一堆交易紀錄。Java Collections Framework（JCF）就是 Java 提供給我們處理這些「一堆東西」的標準工具箱。

今天的課程分成三大部分：

*   **Part 1 — Array（陣列）**：最基礎的資料容器，了解它的限制才知道為什麼需要 Collection。
*   **Part 2 — Collection 體系**：List、Set、Queue，處理「一堆元素」的主力工具。
*   **Part 3 — Map 體系**：Key-Value 結構，查表、快取、統計的好幫手。

---

## Part 1：Array 陣列深度解析與限制

### 1.1 為什麼要先講 Array？

在進入 Collection 之前，我們先快速複習 Array。不是因為 Array 有多複雜，而是要讓你們理解：**Array 的限制，就是 Collection 存在的理由**。

### 1.2 Array 基本操作

#### 宣告與初始化

```java
// 方式一：靜態初始化（宣告時就給值）
int[] scores = {85, 92, 78, 95, 88};
 
// 方式二：動態初始化（先決定大小，之後再給值）
String[] names = new String[3];
names[0] = "Alice";
names[1] = "Bob";
names[2] = "Charlie";
```

#### 存取元素與陣列長度

用 index 取值，index 從 0 開始。注意 Array 的長度是 `.length` 屬性（不是 `.length()` 方法），這是 Array 和 String 的差異。

```java
System.out.println(scores[0]);       // 85
System.out.println(scores.length);   // 5
```

#### 遍歷陣列

```java
// 傳統 for 迴圈
for (int i = 0; i < scores.length; i++) {
    System.out.println("Index " + i + ": " + scores[i]);
}
 
// 增強 for 迴圈（for-each）— 只是讀取時推薦
for (int score : scores) {
    System.out.println("分數：" + score);
}
```

### 1.3 Arrays 工具類

Java 提供了 `java.util.Arrays` 工具類，裡面有很多好用的靜態方法：

| 方法                            | 說明                   | 範例              |
| :------------------------------ | :--------------------- | :---------------- |
| `Arrays.toString(arr)`          | 印出陣列內容           | `[3, 1, 4, 1, 5]` |
| `Arrays.sort(arr)`              | 排序                   | `[1, 1, 3, 4, 5]` |
| `Arrays.binarySearch(arr, key)` | 二分搜尋（必須先排序） | 回傳 index        |
| `Arrays.fill(arr, val)`         | 填充陣列               | 全部填 0          |
| `Arrays.copyOf(arr, len)`       | 複製陣列               | 可部分複製        |
| `Arrays.equals(a, b)`           | 比較陣列內容           | 比較內容而非位址  |

> **💡 小提醒**
> 直接 `System.out.println(arr)` 會印出記憶體位址（如 `[I@6d06d69c`），要用 `Arrays.toString()` 才能看到內容。

### 1.4 Array 的致命限制

Array 最大的問題是「**固定長度**」。一旦建立後，大小就無法更改。如果要加入新元素，就必須手動建立新陣列、複製舊資料、加入新元素、然後重新指向。這在實務上根本不可行。

除了固定長度之外，Array 還有其他限制：沒有內建的 `add()`、`remove()`、`contains()` 方法；想知道某元素是否存在就要自己寫迴圈；想刪除中間的元素就要自己處理後面元素的位移。

**重要結論：每次要加元素，就要手動建新陣列、複製、替換——這就是為什麼 Java 提供了 Collection Framework，幫我們把這些髒活都封裝好了。**

---

## Part 2：Collection 體系

### 2.1 架構總覽

#### 集合架構圖

整個 JCF 的繼承體系如下：

```text
                     Iterable<E>          ← 介面
                         │ (繼承)
                   Collection<E>          ← 介面
                  ╱      │      ╲ (繼承)
            List<E>   Set<E>   Queue<E>   ← 介面
              │        │         │
        ┌─────┴───┐  ┌─┴──┐     │        (實作)
   ArrayList  LinkedList  HashSet TreeSet  LinkedList
 
   ★ 注意：Map<K,V> 是獨立的，不屬於 Collection 體系！
```

#### 介面與實作

*   **介面 = 契約（合約）**：定義「要做什麼」，不管「怎麼做」。例如 `Iterable<E>` 介面只定義了一個方法 `iterator()`，意思是「任何實作 Iterable 的類別，都保證能被遍歷」。當 `Collection<E>` 繼承 `Iterable<E>`，就等於說：「所有 Collection 都繼承了這個保證」。
*   **實作 = 履行合約的具體方式**：`ArrayList` 實作 `List` 介面，就是在告訴 Java：「我 ArrayList 會履行 List 的所有合約，我會提供具體的實作方式。」`ArrayList` 選擇用「陣列」來實作這些方法，`LinkedList` 選擇用「鏈結串列」來實作，它們都履行了同一份合約，但具體做法不同，效能特性也不同。

### 2.2 迭代器（Iterator）

#### 三個核心方法

| 方法                | 說明                         |
| :------------------ | :--------------------------- |
| `boolean hasNext()` | 還有沒有下一個元素？         |
| `E next()`          | 取得下一個元素（並移動游標） |
| `void remove()`     | 移除剛剛 `next()` 回傳的元素 |

#### 為什麼所有 Collection 都可以用 for-each？

答案在繼承體系裡。`Iterable<E>` 介面定義了 `iterator()` 方法，Collection 繼承了 Iterable，所以所有 Collection 都保證能提供一個 Iterator。而 for-each 語法的條件就是：物件必須實作 Iterable 介面。編譯器會把 for-each 轉換成 Iterator 的用法：

```java
// for-each 寫法
for (String item : list) { System.out.println(item); }
 
// 編譯器實際轉換成：
Iterator<String> it = list.iterator();
while (it.hasNext()) {
    String item = it.next();
    System.out.println(item);
}
```

> **💡 實務注意**
> 遍歷 Collection 時要刪除元素，用 `Iterator.remove()` 或 `removeIf()`，絕對不要在 for-each 中直接呼叫 `list.remove()`，否則會拋 `ConcurrentModificationException`。

### 2.3 Collection 排序

#### Collections.sort()

Java 內建的類別（String、Integer、Date 等）已經實作了 `Comparable`，所以可以直接排序。但「自訂類別」怎麼辦？Java 怎麼知道 Employee 該怎麼排？按姓名？按薪水？按年資？這時候你就需要告訴 Java「怎麼比較」，有兩種方式。

#### Comparable：類別內建的自然排序

在類別裡面實作 `compareTo()` 方法，定義「預設怎麼排」。一個類別只能有一種自然排序。

```java
class Employee implements Comparable<Employee> {
    @Override
    public int compareTo(Employee other) {
        return Double.compare(this.salary, other.salary); // 按薪資升序
    }
}
// compareTo 回傳值：負數 = this 在前；零 = 相等；正數 = this 在後
```

#### Comparator：外部定義的客製排序

在排序時才提供比較邏輯，可以有很多種不同的排序方式，不需要修改類別。在現代 Java (8+) 開發中，最常用的方式是 Comparator + Lambda。

```java
// 按名字排序
employees.sort(Comparator.comparing(Employee::getName));
 
// 降序
employees.sort(Comparator.comparing(Employee::getSalary).reversed());
 
// 多欄位排序：先按部門，再按薪資降序
employees.sort(
    Comparator.comparing(Employee::getDepartment)
              .thenComparing(Employee::getSalary, Comparator.reverseOrder())
);
```

| 面向         | Comparable         | Comparator            |
| :----------- | :----------------- | :-------------------- |
| **位置**     | 類別內部實作       | 外部定義              |
| **數量**     | 一個類別只能有一種 | 可以有多種            |
| **方法**     | `compareTo(T o)`   | `compare(T o1, T o2)` |
| **適用**     | 定義「預設」排序   | 定義「客製」排序      |
| **修改類別** | 需要               | 不需要                |

### 2.4 進入實作之前的重要觀念

#### 觀念一：Autoboxing / Unboxing（自動裝箱拆箱）

Collection 只能存「物件」，不能存「基本型別」。因此 `List<int>` 會編譯錯誤，必須使用包裝類別 `List<Integer>`。Java 會自動在基本型別和包裝類別之間轉換：

```java
List<Integer> numbers = new ArrayList<>();
numbers.add(1);                  // Auto Boxing: int → Integer
int first = numbers.get(0);      // Auto Unboxing: Integer → int
```

對照表：`int` ↔ `Integer`、`long` ↔ `Long`、`double` ↔ `Double`、`boolean` ↔ `Boolean`、`char` ↔ `Character`。

> **💡 陷阱警告**
> `null` 的 unboxing 會爆 `NullPointerException`！另外 `Integer` 比較要用 `equals()`，因為 `Integer` 只快取 -128 ~ 127 的值，超過這個範圍用 `==` 比較會得到 `false`。

#### 觀念二：Diamond 語法與 var

Java 7+ 的 Diamond 語法讓右邊的泛型可以省略，編譯器會自動推斷。Java 10+ 的 `var` 關鍵字則讓編譯器推斷整個型別（只能用在區域變數）。

```java
// Java 7 之前：冗長
List<String> old = new ArrayList<String>();
 
// Java 7+ Diamond 語法（推薦）
List<String> list = new ArrayList<>();
 
// Java 10+ var
var list = new ArrayList<String>();
```

### 2.5 List 介面核心特性

List 是最常用的 Collection，核心特性有三個：**有序**（元素按加入順序排列）、**可重複**（同一個元素可以加入多次）、**有索引**（可以用 index 存取，像 Array）。

#### 詳解多型宣告：拆解 List<String> list = new ArrayList<>()

這行程式碼是 Java 最經典的寫法，也是多型的經典應用。左邊 `List<String>` 是「宣告型別」，意思是「我只關心它是一個 List」；右邊 `new ArrayList<>()` 是「實際型別」，是真正在記憶體中存在的東西。編譯時期型別是 List，執行時期型別是 ArrayList。

#### 推薦宣告用介面的三大好處

1.  **彈性**：如果之後想換成 LinkedList，只要改一個地方，下面的程式碼都不用動。
2.  **解耦**：方法參數用介面，呼叫端可以傳任何實作。
3.  **程式碼意圖更清楚**：「我只需要一個 List，不在乎具體是哪種」。

#### ArrayList：連續記憶體結構、效能與最佳實務

ArrayList 底層就是一個 `Object[]` 陣列，預設初始容量是 10，當元素超過容量時自動擴容為原來的 1.5 倍，幫你解決了 Array 手動擴容的問題。

| 操作            | 時間複雜度 | 說明                |
| :-------------- | :--------- | :------------------ |
| `get(index)`    | O(1)       | 直接算位址，超快    |
| `add(element)`  | O(1)*      | 加到尾端，均攤 O(1) |
| `add(index, e)` | O(n)       | 要移動後面的元素    |
| `remove(index)` | O(n)       | 要移動後面的元素    |
| `contains(o)`   | O(n)       | 要從頭找到尾        |

**結論：ArrayList 適合「頻繁讀取、較少增刪」的場景。**

> **💡 實務小技巧**
> 如果要加入大量元素，先指定容量可以避免多次擴容：`new ArrayList<>(10000)`

#### LinkedList：雙向鏈結串列特性

LinkedList 是「雙向鏈結串列」，每個節點都有指向前一個和後一個節點的參考。同時實作了 List 和 Deque（雙端佇列），所以除了 List 的方法外，還有 `addFirst`/`addLast`/`removeFirst`/`removeLast` 等特有方法。

#### ArrayList vs. LinkedList

| 操作             | ArrayList       | LinkedList    |
| :--------------- | :-------------- | :------------ |
| `get(index)`     | **O(1) ← 大勝** | O(n)          |
| `add`（尾端）    | O(1)*           | O(1)          |
| `add`（頭端）    | O(n)            | **O(1) ← 勝** |
| `remove`（頭尾） | O(n)            | **O(1) ← 勝** |
| `remove`（中間） | O(n)            | O(n)          |

**實務建議：99% 的情況用 ArrayList 就對了。只有「頻繁在頭尾增刪」的場景才考慮 LinkedList。現代 CPU 的快取機制讓連續記憶體存取（ArrayList）更有優勢。**

### 2.6 Set 介面

#### Set 的核心特性：唯一性

Set 的核心特性是：**元素不可重複（唯一性）**、**沒有索引**（不能用 `get(index)`）。當加入已存在的元素時，`add()` 會回傳 `false`。

#### 實務應用：一行去重

```java
List<String> listWithDuplicates = Arrays.asList("Java", "Python", "Java", "JavaScript", "Python");
Set<String> unique = new HashSet<>(listWithDuplicates);  // 一行去重！
```

#### 簡介 Set（HashSet、LinkedHashSet、TreeSet）

| 實作類          | 特性         | 底層結構              | 查找效能 |
| :-------------- | :----------- | :-------------------- | :------- |
| `HashSet`       | 不保證順序   | Hash Table            | O(1)     |
| `LinkedHashSet` | 維持插入順序 | Hash Table + 鏈結串列 | O(1)     |
| `TreeSet`       | 元素自動排序 | 紅黑樹                | O(log n) |

#### Set 如何比較相同性：核心工具 hashCode 與 equals

`hashCode` 是每個 Java 物件都有的方法（繼承自 Object），回傳一個 int 整數代表物件的「快速辨識碼」。預設的 `equals()` 和 `==` 一樣，比較記憶體位址；許多類別（如 String、Integer）會覆寫 `equals()` 改成比較內容值。

#### HashSet 判斷重複的兩步驟

1.  **步驟 1**：先比較 `hashCode()`。hashCode 不同 → 一定不重複，直接放入。hashCode 相同 → 可能重複，進入步驟 2。
2.  **步驟 2**：再比較 `equals()`。equals 回傳 true → 確定重複，不放入。equals 回傳 false → 不重複（只是 hashCode 碰巧相同），放入。

#### Demo：Student 覆寫範例

當自訂類別放入 HashSet 時，如果沒有覆寫 equals 和 hashCode，兩個學號姓名都相同的 Student 物件會被視為不同元素。正確做法是覆寫這兩個方法，用「我們關心的欄位」來判斷相同性：

```java
class StudentCorrect {
    private String id;
    private String name;
 
    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        if (o == null || getClass() != o.getClass()) return false;
        StudentCorrect that = (StudentCorrect) o;
        return Objects.equals(id, that.id);  // 用學號判斷
    }
 
    @Override
    public int hashCode() {
        return Objects.hash(id);  // 用學號計算 hashCode
    }
}
```

> **💡 重要規則**
> 如果 equals 回傳 true，hashCode 必須相同。所以 equals 比較哪些欄位，hashCode 就用哪些欄位計算。IDE（IntelliJ、Eclipse）都可以自動產生。

#### TreeSet 排序需求

TreeSet 的元素必須可比較（實作 `Comparable` 或提供 `Comparator`），底層是紅黑樹，查找、插入、刪除都是 O(log n)。

#### Set 實作類抉擇指南

*   只要去重、不在乎順序 → **HashSet**（最快）。
*   需要維持插入順序 → **LinkedHashSet**。
*   需要排序 → **TreeSet**。

### 2.7 Queue 介面

#### Queue 的核心概念：FIFO

Queue 是先進先出（FIFO）的資料結構，就像排隊一樣：先排的人先處理。

#### 操作方法對照（拋異常 vs. 回傳特殊值）

| 操作 | 會拋異常                       | 回傳特殊值（推薦）        |
| :--- | :----------------------------- | :------------------------ |
| 加入 | `add(e)` → 失敗拋 exception    | `offer(e)` → 失敗回 false |
| 取出 | `remove()` → 空時拋 exception  | `poll()` → 空時回 null    |
| 查看 | `element()` → 空時拋 exception | `peek()` → 空時回 null    |

#### Queue 的三大實務應用場景

1.  **訊息佇列 / 任務佇列**：印表機工作排程、客服系統來電排隊、非同步任務處理。
2.  **BFS（廣度優先搜尋）**：社群網站的「你可能認識的人」、地圖導航的最短路徑、網路爬蟲。
3.  **生產者-消費者模式**：廚師（生產者）做漢堡放到出餐檯（Queue），外送員（消費者）從出餐檯拿漢堡去送。實際應用：日誌系統、訂單處理。注意：實際多執行緒環境要用 `BlockingQueue`。

#### 應用範例：生產者-消費者模式

```java
Queue<String> orderQueue = new LinkedList<>();
 
// 生產者：使用者下單
orderQueue.offer("訂單001：漢堡");
orderQueue.offer("訂單002：薯條");
orderQueue.offer("訂單003：可樂");
 
// 消費者：系統處理訂單
while (!orderQueue.isEmpty()) {
    String order = orderQueue.poll();
    System.out.println("處理中：" + order);
}
```

---

## Part 3：Map 體系

### 3.1 Map 不繼承 Collection！

Collection 存放的是「單一元素」，Map 存放的是「鍵值對」（Key-Value pair）。它們是平行的兩個體系。雖然 Map 不是 Collection，但它是 JCF 的一部分，而且是最常用的資料結構之一。

### 3.2 核心觀念：鍵值對與 Entry

Map 中的每一組資料都是一個 Key-Value 配對，在 Java 中用 `Map.Entry<K, V>` 介面來表示。Entry 提供 `getKey()` 和 `getValue()` 方法，讓你可以同時取得鍵和值。

### 3.3 Map 基本操作：新增與查詢

```java
Map<String, Integer> scores = new HashMap<>();
 
// 新增：put
scores.put("Alice", 85);
scores.put("Bob", 92);
 
// 查詢：get（key 不存在回傳 null）
Integer aliceScore = scores.get("Alice");       // 85
Integer unknown = scores.get("Unknown");         // null
 
// 查詢：getOrDefault（推薦，key 不存在時回傳預設值）
int score = scores.getOrDefault("Unknown", 0);  // 0
```

### 3.4 Map 介面：功能清單

| 方法                                   | 說明                           |
| :------------------------------------- | :----------------------------- |
| `put(K key, V value)`                  | 新增或更新，回傳舊值           |
| `putIfAbsent(K key, V value)`          | 只在 key 不存在時加入          |
| `get(K key)`                           | 取得 value，key 不存在回 null  |
| `getOrDefault(K key, V def)`           | 取得 value，key 不存在回預設值 |
| `containsKey(K key)`                   | 是否包含該 key                 |
| `containsValue(V value)`               | 是否包含該 value               |
| `remove(K key)`                        | 移除該 key 的鍵值對            |
| `size()` / `isEmpty()`                 | 大小 / 是否為空                |
| `keySet()` / `values()` / `entrySet()` | 取得所有 key / value / Entry   |
| `merge(K, V, BiFunction)`              | 合併操作（如計數器）           |
| `computeIfAbsent(K, Function)`         | key 不存在時才計算並放入       |

### 3.5 Map 的遍歷

#### 1. 遍歷 keySet（只需要 key 時）

```java
for (String name : scores.keySet()) {
    System.out.println(name + ": " + scores.get(name));
}
```

#### 2. 遍歷 entrySet（推薦！同時需要 key 和 value）

```java
for (Map.Entry<String, Integer> entry : scores.entrySet()) {
    System.out.println(entry.getKey() + ": " + entry.getValue());
}
```

#### 3. forEach + Lambda（Java 8+，最簡潔）

```java
scores.forEach((name, score) -> {
    System.out.println(name + ": " + score);
});
```

#### 4. 遍歷 values（只需要 value 時）

```java
for (Integer score : scores.values()) {
    System.out.println(score);
}
```

> **💡 效能比較**
> 需要 key 和 value → `entrySet()`（最快，只遍歷一次）。不推薦用 `keySet` 遍歷後再 `get()`，因為多了一次查找。

### 3.6 Map 支援泛型的寫法以規範 Key 與 Value 的型別

收集物件時，由於事先不知道被收集物件的型態，實作都用 Object 來參考被收集的物件，取物件也是用 Object，所以執行期間被收集的物件會失去型態資訊。因此使用泛型以保留型態資訊，解決了型別安全和轉型麻煩的問題。

```java
// 沒有泛型：取出來是 Object，需要強制轉型
Map map = new HashMap();
map.put("age", 25);
int age = (Integer) map.get("age");  // 要轉型，不安全
 
// 有泛型：編譯器幫你檢查型別，不需轉型
Map<String, Integer> typedMap = new HashMap<>();
typedMap.put("age", 25);
int age = typedMap.get("age");  // 自動拆箱，型別安全
```

### 3.7 Map 的架構圖與種類

Map 有三種主要實作：

| 實作類          | 特性           | 允許 null key  | 效能     |
| :-------------- | :------------- | :------------- | :------- |
| `HashMap`       | 不保證順序     | 是（只能一個） | O(1)     |
| `LinkedHashMap` | 保留插入順序   | 是             | O(1)     |
| `TreeMap`       | Key 的自然排序 | 否             | O(log n) |

#### LinkedHashMap vs. TreeMap

兩者都有「順序性」，但順序的含義不同。`LinkedHashMap` 保留的是「插入順序」，你先放進去的就先出來；`TreeMap` 維持的是「Key 的自然排序」（或自訂 Comparator），元素會按 Key 的大小排列。

### 3.8 Map 的實務應用四大場景

#### 場景一：統計次數

如詞頻統計，這是 Map 最常見的用法之一。

```java
String[] words = {"apple", "banana", "apple", "cherry", "banana", "apple"};
Map<String, Integer> wordCount = new HashMap<>();
for (String word : words) {
    wordCount.merge(word, 1, Integer::sum);
}
// {apple=3, banana=2, cherry=1}
```

#### 場景二：分組（Group By）

如按部門分組員工。

```java
Map<String, List<Employee>> byDept = new HashMap<>();
for (Employee emp : employees) {
    byDept.computeIfAbsent(emp.getDepartment(), k -> new ArrayList<>()).add(emp);
}
```

#### 場景三：快取（Cache）

用 `computeIfAbsent` 實現簡單的快取機制，Lambda 只在 cache 沒有資料時才執行。

```java
String userData = cache.computeIfAbsent(userId, id -> {
    System.out.println("從資料庫載入 " + id + " 的資料...");
    return "User Data for " + id;
});
```

#### 場景四：反向查找（建立反向索引）

將原本的 ID→Name Map 反轉為 Name→ID Map。

```java
Map<String, String> nameToId = new HashMap<>();
for (Map.Entry<String, String> entry : idToName.entrySet()) {
    nameToId.put(entry.getValue(), entry.getKey());
}
```

---

## 總結：Collection 選擇指南

```text
需要存放一堆元素嗎？
│
├─ 需要 key-value 結構嗎？
│   ├─ 是 → Map
│   │       ├─ 需要排序 → TreeMap
│   │       ├─ 需要維持插入順序 → LinkedHashMap
│   │       └─ 其他 → HashMap（預設選擇）
│   │
│   └─ 否 → Collection
│           ├─ 允許重複嗎？
│           │   ├─ 是 → List
│           │   │       ├─ 頻繁在頭尾增刪 → LinkedList
│           │   │       └─ 其他 → ArrayList（預設選擇）
│           │   └─ 否 → Set
│           │           ├─ 需要排序 → TreeSet
│           │           ├─ 需要維持插入順序 → LinkedHashSet
│           │           └─ 其他 → HashSet（預設選擇）
│           └─ 需要 FIFO 嗎？
│                   └─ 是 → Queue（用 LinkedList 實作）
```

### 重點回顧

1.  **Array 的限制催生了 Collection Framework**。
2.  **宣告用介面，建立用實作**：`List<String> list = new ArrayList<>()` 是多型的應用。
3.  **Auto Boxing**：Collection 只能存物件，基本型別會自動轉換。
4.  **equals/hashCode**：自訂類別放入 `HashSet` 或當 `HashMap` 的 key 時必須覆寫。
5.  **Collection 能被遍歷**：因為繼承了 `Iterable` 介面。
6.  **遍歷時刪除**：用 `Iterator.remove()` 或 `removeIf()`。
7.  **排序**：`Comparable` 定義預設排序，`Comparator` 定義客製排序（推薦用 Lambda）。
8.  **Map 遍歷**：需要 key 和 value 時用 `entrySet()`。
9.  **泛型**：保留型態資訊，確保型別安全。

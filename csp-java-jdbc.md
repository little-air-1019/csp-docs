# JDBC 講義

## 什麼是 JDBC？

JDBC（Java Database Connectivity）是 Java 用於連接和操作資料庫的標準 API。我們可以把它想像成一個翻譯官，負責將你的 Java 程式和各種不同的資料庫（如 Oracle、MySQL、PostgreSQL）串接起來。

這個標準 API 主要分為兩個部分。第一部分是應用程式開發者介面（Application Developer Interface），也就是我們這些一般開發者會直接使用的部分，主要包含在 java.sql 和 javax.sql 這兩個套件中。第二部分是驅動程式開發者介面（Driver Developer Interface），這是由各家資料庫廠商負責實作的部分，他們會依照 JDBC 的規範開發出對應的驅動程式（Driver）。

這裡有個值得思考的問題：這兩種 API 的關係是不是符合多型的設計原則？沒錯！我們不必知道 Oracle、MySQL、PostgreSQL、MSSQL 等資料庫到底是怎麼實作這些 SQL 指令的，只要他們的 Driver 遵守 JDBC 的規範，我們在操作上就可以用相同的寫法來操作不同的資料庫。這就是多型的威力，讓我們能夠透過統一的介面操作不同的實作。

## 從 JAR 到 Maven：現代化的依賴管理

在開始實作 JDBC 之前，我們需要先理解 Java 專案是如何管理外部程式碼的。

### 什麼是 JAR？

JAR 的全名是 Java Archive File，它就像是一個壓縮包，類似大家熟悉的 ZIP 或 RAR 檔案格式，但專門用來包裝 Java 程式。當我們開發了一些可以重複使用的程式碼時，就會把它們打包成 JAR 檔，這樣在其他專案中就能方便地引入使用。

舉例來說，假設你寫了一個很好用的日期處理工具類別，你可以把它打包成 DateUtils.jar，之後在任何需要處理日期的專案中都可以直接引入這個 JAR 檔來使用，而不需要重新寫一次相同的程式碼。

### 為什麼需要 Maven？

Java 是一個開源生態系非常豐富的語言，同樣的功能可能有成千上萬種第三方 JAR 檔可供選擇。例如，處理 JSON 資料就有 Jackson、Gson、FastJSON 等多種選擇。這些第三方 JAR 檔來自各種組織，像是 Oracle、IBM、Microsoft 等大廠，也有許多開源社群專案。

如果每次都要手動下載 JAR 檔、放到專案中、管理版本更新，這會是一場噩夢。更糟的是，很多 JAR 檔本身還會依賴其他 JAR 檔，形成一個複雜的依賴關係網。這時候 Maven 就派上用場了。

Maven 是一個專案管理工具，它最重要的功能之一就是依賴管理。你只需要在 pom.xml 檔案中宣告你需要什麼套件，Maven 就會自動幫你下載該套件以及它所依賴的所有其他套件。這就像是在網路購物時，你只需要下單主要商品，店家會自動幫你準備所有必要的配件一樣。

### 使用 Maven 引入 JDBC Driver

現在讓我們來看看如何使用 Maven 引入資料庫的 JDBC Driver。以 Oracle 資料庫為例，我們需要在專案的 pom.xml 檔案中加入以下依賴：

```xml
<dependencies>
    <!-- Oracle JDBC Driver -->
    <dependency>
        <groupId>com.oracle.database.jdbc</groupId>
        <artifactId>ojdbc8</artifactId>
        <version>21.5.0.0</version>
    </dependency>
</dependencies>
```

這段設定告訴 Maven 三個重要資訊：groupId 表示這個套件屬於哪個組織或專案群組，artifactId 是具體的套件名稱，version 則是你要使用的版本號。Maven 會根據這些資訊到中央儲存庫（Maven Central Repository）下載對應的 JAR 檔。

如果你使用的是 MySQL 資料庫，則改成：

```xml
<dependency>
    <groupId>mysql</groupId>
    <artifactId>mysql-connector-java</artifactId>
    <version>8.0.33</version>
</dependency>
```

### 什麼是 Driver？

Driver（驅動程式）是資料庫廠商按照 JDBC 規範實作的程式碼，它就像是一個轉接器，負責將標準的 JDBC 指令轉換成該資料庫能夠理解的格式。每個資料庫廠商都會提供自己的 Driver，這也是為什麼我們需要根據使用的資料庫選擇對應的依賴套件。

在 JDBC 4.0 之後，只要你的專案中有正確的 Driver（透過 Maven 引入），當你建立資料庫連線時，系統會自動載入需要的 Driver，你不需要再手動寫 `Class.forName("oracle.jdbc.driver.OracleDriver")` 這樣的程式碼了。這是因為 Driver 的 JAR 檔中有特殊的設定檔，讓 Java 能夠自動偵測和載入。

## JDBC 操作流程

使用 JDBC 操作資料庫可以簡單歸納成四個步驟：取得連線、寫入 SQL 指令、執行 SQL 指令、釋放資源。讓我們一步步來看這些操作。

## 取得資料庫連線

建立資料庫連線是操作資料庫的第一步，就像你要打電話給朋友，首先要建立通話連線一樣。

### 連接資料庫的基本語法

要取得資料庫連線，我們使用 DriverManager 的 getConnection 方法：

```java
Connection conn = DriverManager.getConnection(url, username, password);
```

這個方法需要三個參數。第一個是 url（連線字串），它定義了連接資料庫的協定、資料庫類型、以及資料庫的位址資訊。第二個是 username（資料庫帳號），第三個是 password（資料庫密碼）。

以 Oracle 資料庫為例，url 的格式如下：

```java
String url = "jdbc:oracle:thin:@localhost:1521:ORCL";
```

讓我們拆解這個連線字串：jdbc 是協定名稱，表示使用 JDBC 協定；oracle 是子協定，表示這是 Oracle 資料庫；thin 是 Oracle 提供的一種輕量級驅動類型；localhost 是資料庫伺服器的位址（這裡表示本機）；1521 是 Oracle 預設的埠號；ORCL 是資料庫的服務名稱。

如果是 MySQL 資料庫，url 的格式會是：

```java
String url = "jdbc:mysql://localhost:3306/mydatabase";
```

其中 3306 是 MySQL 的預設埠號，mydatabase 是要連接的資料庫名稱。

### 實際範例

讓我們看一個完整的連線範例：

```java
// 定義連線資訊
String url = "jdbc:oracle:thin:@localhost:1521:ORCL";
String username = "STUDENT";
String password = "student123";

// 建立連線
Connection conn = DriverManager.getConnection(url, username, password);
```

值得注意的是，從 JDBC 4.0 開始，只要 Driver 的 JAR 檔在 classpath 中（使用 Maven 引入後就會在），系統會自動載入 Driver，所以我們不需要再寫 `Class.forName()` 這樣的程式碼了。

## 寫入 SQL 指令

當我們建立好資料庫連線後，下一步就是準備要執行的 SQL 指令。JDBC 提供了三種不同的介面來處理 SQL 指令，分別適用於不同的情境。

### Statement：最基礎但不建議使用

Statement 是最基礎的 SQL 指令處理物件，它的使用方式是直接將完整的 SQL 字串傳入。建立方式如下：

```java
Statement stmt = conn.createStatement();
String sql = "SELECT * FROM MEMBER WHERE ID = '" + id + "' AND PWD = '" + pwd + "'";
ResultSet rs = stmt.executeQuery(sql);
```

但這種寫法有兩個嚴重的問題。第一，每次執行都要重新組合字串，效能較差。第二，也是更嚴重的問題，它完全無法防止 SQL Injection 攻擊。

什麼是 SQL Injection 呢？讓我們看一個例子。假設有個登入功能，使用者輸入帳號和密碼：

```java
String id = "admin";
String pwd = "123456";
String sql = "SELECT * FROM MEMBER WHERE ID = '" + id + "' AND PWD = '" + pwd + "'";
// 結果：SELECT * FROM MEMBER WHERE ID = 'admin' AND PWD = '123456'
```

這看起來沒問題，但如果使用者在密碼欄位輸入 `' OR '1'='1`，會發生什麼事？

```java
String id = "admin";
String pwd = "' OR '1'='1";
String sql = "SELECT * FROM MEMBER WHERE ID = '" + id + "' AND PWD = '" + pwd + "'";
// 結果：SELECT * FROM MEMBER WHERE ID = 'admin' AND PWD = '' OR '1'='1'
```

這個 SQL 語句會變成：先檢查 ID 是否為 admin 且密碼為空，或者 1=1（永遠為真）。因為有 OR 的存在，這個條件永遠成立，攻擊者就能在不知道密碼的情況下登入系統！這就是 SQL Injection 攻擊的基本原理。

因此，在實務上我們幾乎不使用 Statement，而是使用更安全的 PreparedStatement。

### PreparedStatement：最常用且安全的選擇

PreparedStatement 繼承自 Statement，但它提供了更好的效能和安全性。它的核心概念是使用參數化查詢，也就是先定義 SQL 的結構，把會變動的部分用問號（?）代替，之後再把實際的值填入。

建立 PreparedStatement 的語法如下：

```java
String sql = "SELECT * FROM MEMBER WHERE ID = ? AND PWD = ?";
PreparedStatement pstmt = conn.prepareStatement(sql);
```

接著我們使用 setter 方法來設定參數值，參數的索引從 1 開始計算：

```java
pstmt.setString(1, "admin");      // 設定第一個問號的值
pstmt.setString(2, "123456");     // 設定第二個問號的值
```

為什麼 PreparedStatement 能防止 SQL Injection？因為它會把我們設定的值當作純粹的資料來處理，而不是當作 SQL 指令的一部分。即使使用者輸入 `' OR '1'='1`，系統也只會把它當成一個普通的字串來比對，而不會把它解析成 SQL 語法的一部分。

除了安全性，PreparedStatement 還有效能上的優勢。資料庫會預先編譯 SQL 語句的結構，當你多次執行相同結構但參數不同的查詢時，資料庫不需要重新解析和編譯，只需要代入不同的參數值即可，這在處理大量重複查詢時能顯著提升效能。

### CallableStatement：用於呼叫預儲程序

CallableStatement 用於呼叫資料庫中預先定義好的 Stored Procedure（預儲程序）。預儲程序是一段儲存在資料庫中的 SQL 程式碼，就像是資料庫內建的函式一樣。

建立語法如下：

```java
String sql = "{call GetMemberInfo(?)}";
CallableStatement cstmt = conn.prepareCall(sql);
cstmt.setInt(1, memberId);
```

預儲程序的優點是執行效率高，因為它已經在資料庫中預先編譯好了。缺點是彈性較差，如果需要修改邏輯，必須到資料庫中修改預儲程序的定義。在現代應用開發中，我們通常更傾向於把商業邏輯寫在應用程式層，而不是資料庫層，所以 CallableStatement 的使用頻率遠低於 PreparedStatement。

### 三種方式的比較總結

Statement 適用於完全靜態的 SQL，但因為安全性問題，實務上幾乎不使用。PreparedStatement 是最常用的選擇，它提供了參數化查詢的能力，既安全又高效，適合處理動態 SQL。CallableStatement 用於呼叫資料庫中的預儲程序，在需要極致效能且邏輯固定的場景下使用。

在實際開發中，百分之九十以上的情況我們都會選擇 PreparedStatement。

## 執行 SQL 指令

當我們準備好 SQL 指令後，就可以執行它了。根據 SQL 指令的類型不同，我們使用不同的執行方法。

### executeQuery：用於查詢資料

executeQuery 方法用於執行 SELECT 查詢語句（DQL，Data Query Language），它會回傳一個 ResultSet 物件，這個物件包含了查詢結果的所有資料列。

```java
String sql = "SELECT * FROM CARS WHERE MANUFACTURER = ?";
PreparedStatement pstmt = conn.prepareStatement(sql);
pstmt.setString(1, "Toyota");
ResultSet rs = pstmt.executeQuery();
```

### executeUpdate：用於更新資料

executeUpdate 方法用於執行資料修改語句，包括 INSERT、UPDATE、DELETE（統稱為 DML，Data Manipulation Language），以及 CREATE、ALTER、DROP 等資料定義語句（DDL，Data Definition Language）。它會回傳一個整數，代表受影響的資料列數。

```java
// INSERT 範例
String sql = "INSERT INTO CARS (MANUFACTURER, TYPE, PRICE) VALUES (?, ?, ?)";
PreparedStatement pstmt = conn.prepareStatement(sql);
pstmt.setString(1, "Toyota");
pstmt.setString(2, "Camry");
pstmt.setDouble(3, 800000);
int rowsInserted = pstmt.executeUpdate();  // 回傳插入的筆數

// UPDATE 範例
String sql = "UPDATE CARS SET PRICE = ? WHERE TYPE = ?";
PreparedStatement pstmt = conn.prepareStatement(sql);
pstmt.setDouble(1, 850000);
pstmt.setString(2, "Camry");
int rowsUpdated = pstmt.executeUpdate();  // 回傳更新的筆數

// DELETE 範例
String sql = "DELETE FROM CARS WHERE TYPE = ?";
PreparedStatement pstmt = conn.prepareStatement(sql);
pstmt.setString(1, "Camry");
int rowsDeleted = pstmt.executeUpdate();  // 回傳刪除的筆數
```

### 處理查詢結果：使用 ResultSet

當我們執行 executeQuery 後，會得到一個 ResultSet 物件。這個物件的運作方式類似於 Iterator，但有一些特別之處。

ResultSet 內部有一個游標（cursor），初始位置在第一筆資料之前。我們使用 next() 方法來移動游標，這個方法會同時完成兩件事：檢查是否還有下一筆資料（類似 hasNext()），以及移動到下一筆資料（類似 next()）。如果還有資料，next() 回傳 true；如果沒有了，回傳 false。

從 ResultSet 取得資料的方式有兩種，一種是用欄位名稱，另一種是用欄位的索引位置（從 1 開始）：

```java
while (rs.next()) {
    // 使用欄位名稱取值（推薦）
    String manufacturer = rs.getString("MANUFACTURER");
    String type = rs.getString("TYPE");
    double price = rs.getDouble("PRICE");
    
    // 或使用索引位置取值
    String manufacturer = rs.getString(1);
    String type = rs.getString(2);
    double price = rs.getDouble(3);
    
    System.out.println(manufacturer + " " + type + " $" + price);
}
```

雖然 ResultSet 提供了 getInt()、getDouble()、getDate() 等各種型別的取值方法，但在實務上，許多開發者習慣統一使用 getString() 來取得資料，之後再根據需要進行型別轉換。這樣做的好處是程式碼比較一致，也避免了型別不匹配的問題。

值得注意的是，ResultSet 物件並不是把所有查詢結果都一次載入記憶體，而是建立了與資料庫之間的連結。當游標移動到某一筆資料時，才會透過這個連結去取得該筆資料的內容。這種設計可以有效處理大量資料的查詢，不會因為一次查詢上萬筆資料就耗盡記憶體。

## 資源關閉

使用完資料庫連線後，一定要記得關閉資源。這就像你借了圖書館的書，用完一定要歸還，不然其他人就無法使用。資料庫連線是有限的資源，如果不關閉，會導致連線耗盡，其他程式就無法連接資料庫了。

### Try-with-resources：現代且推薦的寫法

從 JDK 1.7 開始，Java 提供了 try-with-resources 語法，它可以自動關閉實作了 AutoCloseable 介面的資源。幸運的是，Connection、Statement、PreparedStatement 和 ResultSet 都實作了這個介面，所以我們可以這樣寫：

```java
String url = "jdbc:oracle:thin:@localhost:1521:ORCL";
String username = "STUDENT";
String password = "student123";

// 在 try 的括號中宣告需要自動關閉的資源
try (Connection conn = DriverManager.getConnection(url, username, password);
     PreparedStatement pstmt = conn.prepareStatement("SELECT * FROM CARS WHERE MANUFACTURER = ?")) {
    
    pstmt.setString(1, "Toyota");
    
    try (ResultSet rs = pstmt.executeQuery()) {
        while (rs.next()) {
            String manufacturer = rs.getString("MANUFACTURER");
            String type = rs.getString("TYPE");
            System.out.println(manufacturer + " - " + type);
        }
    }
    
} catch (SQLException e) {
    e.printStackTrace();
}
// 離開 try 區塊時,所有資源會自動按照建立的相反順序關閉
```

使用 try-with-resources 的好處是程式碼簡潔，而且不用擔心忘記關閉資源。系統會自動在 try 區塊結束時，按照資源建立的相反順序（先關 ResultSet、再關 PreparedStatement、最後關 Connection）依序關閉所有資源，即使發生例外也一樣。

### Try-catch-finally：傳統的寫法

在 try-with-resources 出現之前，我們需要手動在 finally 區塊中關閉資源：

```java
Connection conn = null;
PreparedStatement pstmt = null;
ResultSet rs = null;

try {
    conn = DriverManager.getConnection(url, username, password);
    pstmt = conn.prepareStatement("SELECT * FROM CARS WHERE MANUFACTURER = ?");
    pstmt.setString(1, "Toyota");
    rs = pstmt.executeQuery();
    
    while (rs.next()) {
        String manufacturer = rs.getString("MANUFACTURER");
        String type = rs.getString("TYPE");
        System.out.println(manufacturer + " - " + type);
    }
    
} catch (SQLException e) {
    e.printStackTrace();
    
} finally {
    // 依序關閉資源：由小到大（rs -> pstmt -> conn）
    // 每次關閉前都要先檢查是否為 null
    try {
        if (rs != null) {
            rs.close();
        }
    } catch (SQLException e) {
        e.printStackTrace();
    }
    
    try {
        if (pstmt != null) {
            pstmt.close();
        }
    } catch (SQLException e) {
        e.printStackTrace();
    }
    
    try {
        if (conn != null) {
            conn.close();
        }
    } catch (SQLException e) {
        e.printStackTrace();
    }
}
```

這種寫法很冗長，而且容易出錯。如果忘記檢查 null 或忘記關閉某個資源，就可能造成資源洩漏。因此，現在我們都強烈建議使用 try-with-resources 語法。

## 重要語法整理

讓我們整理一下 JDBC 操作中最重要的語法，方便你日後查閱。

**建立連線**
```java
Connection conn = DriverManager.getConnection(url, username, password);
```

**建立 PreparedStatement（推薦使用）**
```java
PreparedStatement pstmt = conn.prepareStatement(sql);
```

**設定參數（索引從 1 開始）**
```java
pstmt.setString(1, "value");   // 設定字串
pstmt.setInt(1, 100);          // 設定整數
pstmt.setDouble(1, 99.99);     // 設定浮點數
pstmt.setDate(1, date);        // 設定日期
```

**執行查詢（SELECT）**
```java
ResultSet rs = pstmt.executeQuery();
```

**執行更新（INSERT、UPDATE、DELETE）**
```java
int rows = pstmt.executeUpdate();
```

**讀取查詢結果**
```java
while (rs.next()) {
    String value = rs.getString("columnName");  // 使用欄位名稱
    String value = rs.getString(1);             // 使用欄位索引
}
```

**Try-with-resources 完整範例**
```java
try (Connection conn = DriverManager.getConnection(url, username, password);
     PreparedStatement pstmt = conn.prepareStatement(sql);
     ResultSet rs = pstmt.executeQuery()) {
    
    while (rs.next()) {
        // 處理資料
    }
} catch (SQLException e) {
    e.printStackTrace();
}
```

## 練習題

透過實作練習來熟悉 JDBC 的操作。

### 練習一：QueryByPK.java

建立一個類別 QueryByPK.java，完成以下任務。使用 PreparedStatement 從 STUDENT.CARS 資料表中查詢製造商為 Toyota、型號為 R8 的車款。資料表的欄位包括：製造商（MANUFACTURER）、型號（TYPE）、售價（PRICE）、底價（MIN_PRICE）。將查詢結果的所有欄位包裝成一個 Map 物件，然後使用 StringBuilder 將 Map 的值串接起來，最後依照以下格式印出：

```
製造商：Toyota，型號：R8，售價：$200.0，底價：$100.0
```

這個練習的重點是學習如何使用 PreparedStatement 進行精確查詢，以及如何將查詢結果組織成結構化的資料。

### 練習二：QueryByManufacturer.java

建立一個類別 QueryByManufacturer.java，完成以下任務。使用 PreparedStatement 從 STUDENT.CARS 資料表中查詢製造商為 Toyota 的所有車輛。將查詢出的所有欄位包裝成 List<Map> 結構，也就是一個列表，每個元素是一個 Map，代表一筆車輛資料。對於每一筆資料，使用 StringBuilder 串接資訊，並計算售價高於底價的金額，然後依照以下格式印出每一筆資料：

```
製造商：？？？，型號：？？？，售價：？？？，底價：？？？，售價高於底價：？？？
```

預期的輸出結果如下：

```
製造商：Toyota，型號：A1，售價：500，底價：350，售價高於底價：150
製造商：Toyota，型號：B3，售價：650，底價：500，售價高於底價：150
製造商：Toyota，型號：R8，售價：200，底價：100，售價高於底價：100
製造商：Toyota，型號：R9，售價：1500，底價：1000，售價高於底價：500
```

這個練習的重點是學習如何處理多筆查詢結果，以及如何在取得資料後進行簡單的計算和格式化輸出。

## JNDI 簡介

在結束 JDBC 的學習之前，讓我們簡單認識一下 JNDI（Java Naming and Directory Interface）。你現在不需要深入了解它的實作細節，只要知道它的存在和用途就可以了，因為在接下來的 Spring Boot 課程中，框架會幫我們處理好大部分的細節。

JNDI 是 Java 提供的一個 API，主要用於存取命名和目錄服務。在 Web 應用程式的環境中，我們通常不會將資料庫連線資訊（如帳號、密碼、URL）直接寫在程式碼中，這樣做有兩個問題：第一是安全性問題，如果程式碼外洩，資料庫的帳號密碼也會跟著外洩；第二是彈性問題，當你需要更換資料庫或修改連線資訊時，就必須修改程式碼並重新編譯部署。

JNDI 提供了一個解決方案。我們可以在應用伺服器（如 Tomcat、WebLogic）中預先設定好資料庫連線的資訊，建立一個 DataSource 物件，並給它一個名稱。程式在需要連線時，只要透過這個名稱向 JNDI 請求連線即可，完全不需要知道實際的資料庫位址、帳號、密碼等資訊。

舉個生活化的例子，這就像是你在公司內部打分機找同事。你只需要知道同事的分機號碼（JNDI 名稱），不需要知道他的手機號碼、辦公室實際位置等細節（資料庫連線資訊）。如果同事換了辦公室或手機，只要分機號碼不變，你還是可以透過原本的方式找到他。

在現代的 Spring Boot 開發中，框架提供了更優雅的方式來管理資料庫連線，例如使用 application.properties 或 application.yml 設定檔，搭配 Spring 的依賴注入機制。所以你現在不需要擔心 JNDI 的具體實作，只要記住它的核心概念：將連線資訊與程式碼分離，提高安全性和彈性。等到未來接觸 Spring Boot 時，你會發現這些概念都是相通的。

## 資料庫交易（Transaction）

在前面的章節中，我們學會了如何對資料庫進行單一操作，像是新增一筆資料、查詢資料、或更新某個欄位的值。但在真實的商業應用中,很多時候我們需要執行一連串相關的操作，而這些操作必須被視為一個整體，要嘛全部成功，要嘛全部失敗，不能只完成一半。這就是資料庫交易的核心概念。

### 什麼是交易？

交易（Transaction）是一組資料庫操作的集合，這些操作被視為一個不可分割的單位。讓我們用一個生活化的例子來理解：假設你要從你的銀行帳戶匯款 5000 元給朋友，這個看似簡單的動作，在資料庫層面其實包含了至少兩個步驟。

第一步是從你的帳戶扣除 5000 元，第二步是在朋友的帳戶增加 5000 元。這兩個步驟必須被視為一個交易，也就是說，要嘛兩個步驟都成功完成，要嘛都不執行。想像一下如果沒有交易的保護會發生什麼事：系統執行完第一步，從你的帳戶扣了 5000 元，但就在這時候伺服器突然當機了，第二步還沒執行。更糟的是，因為 JDBC 預設是自動提交模式，第一步的扣款操作已經被確認寫入資料庫了，無法撤銷。結果就是你的錢不見了，但朋友也沒收到，這 5000 元就憑空消失了！這種情況是絕對不能接受的。

這裡我們可以用購物車結帳來比喻這兩種模式的差異。自動提交模式就像是每拿一個商品去櫃檯，店員就立刻刷一次卡扣一次錢，這樣非常麻煩而且容易出錯。如果你拿了五件商品，前三件已經扣款成功，但發現第四件缺貨，前面三件的錢已經扣了，想要全部退貨就很麻煩。而手動交易控制模式則像是把所有商品放進購物車，最後一次推到櫃檯說「我要買這些」，店員才開始結帳。如果中途發現錢不夠或某件商品缺貨，你可以直接整車推回去，你的錢包完全沒有任何變動。

交易的概念就是為了防止這種半途而廢的情況發生。當我們將這兩個步驟包裝成一個交易後，系統會確保：如果任何一個步驟出問題，所有已經執行的步驟都會被撤銷，兩個帳戶都會回到交易開始前的狀態，就像什麼事都沒發生過一樣。只有當所有步驟都成功執行後，這些改變才會真正被儲存到資料庫中。

### 交易的四大特性：ACID

為了確保資料的一致性和可靠性，資料庫交易必須滿足四個重要特性，我們用它們的英文首字母縮寫稱為 ACID。讓我們一個一個來理解這些特性。

第一個特性是原子性（Atomicity），這是交易最核心的特性。原子性的意思是，一個交易中的所有操作要嘛全部完成，要嘛全部不完成，不會有中間狀態。就像原子是物質不可再分割的最小單位一樣（雖然現代物理學告訴我們原子其實還可以再分割，但在化學反應中，原子確實是最小單位），交易也是資料庫操作中不可分割的最小單位。回到剛才匯款的例子，原子性保證了你不會出現「錢被扣了但對方沒收到」的情況。

第二個特性是一致性（Consistency），它確保資料庫從一個一致的狀態轉換到另一個一致的狀態。什麼是一致的狀態？簡單來說，就是所有的資料都符合預先定義的規則和約束條件。比如說，在匯款的例子中，所有帳戶的總金額應該保持不變，這就是一個一致性規則。如果你的帳戶扣了 5000 元，朋友的帳戶就必須增加 5000 元，總金額維持不變。如果因為某些原因無法維持這個規則，整個交易就會被撤銷。

第三個特性是隔離性（Isolation），它處理的是多個交易同時執行時的問題。在真實的系統中，可能有成千上萬個用戶同時在進行各種操作，這些操作會形成不同的交易同時執行。隔離性確保每個交易在執行過程中，看起來就像是整個資料庫只有它一個交易在執行一樣，不會受到其他交易的干擾。舉例來說，當你在查詢帳戶餘額時，另一個人正在轉帳給你，隔離性確保你要嘛看到轉帳前的餘額，要嘛看到轉帳後的餘額，不會看到一個中間的、不一致的狀態。這個特性會根據不同的隔離等級有不同的實作方式，這涉及到資料庫如何處理並發存取的問題，是一個很深入的主題。

第四個特性是持久性（Durability），它確保一旦交易被確認完成（我們稱為「提交」），這些改變就會永久保存在資料庫中，即使系統發生故障也不會丟失。比如說，當你看到「轉帳成功」的訊息後，即使下一秒銀行的伺服器就斷電了，你的這筆交易記錄也不會消失，等系統恢復後，你的朋友依然會看到那 5000 元已經在他的帳戶裡了。

### JDBC 中的交易控制

理解了交易的概念和特性後，讓我們來看看如何在 JDBC 中實際控制交易。這裡有一個很重要的觀念需要先釐清：JDBC 的 Connection 物件預設是自動提交模式，也就是 autoCommit 的值是 true。這代表什麼意思呢？當你執行任何一個 executeUpdate 方法時，無論是 INSERT、UPDATE 還是 DELETE，JDBC 驅動程式會立刻發送 COMMIT 指令給資料庫，讓這個操作立即生效。

這種預設行為對於單一操作來說很方便，但當我們需要將多個操作組成一個交易時就會造成問題。回到匯款的例子，如果我們使用預設的自動提交模式，執行完扣款的 UPDATE 語句後，這個扣款操作就已經被確認寫入資料庫了。假設在執行入帳的 UPDATE 語句時發生了錯誤，比如網路中斷或系統當機，因為扣款操作已經被提交了，我們無法撤銷它，錢就這樣憑空消失了。這就是為什麼我們需要手動控制交易。

控制交易主要使用 Connection 物件的三個方法。第一個是 setAutoCommit(false)，這個方法用來關閉自動提交模式，讓我們可以手動控制何時提交交易。第二個是 commit()，當所有操作都成功執行後，我們呼叫這個方法來提交交易，讓所有的改變真正寫入資料庫。第三個是 rollback()，如果在執行過程中發生任何錯誤，我們呼叫這個方法來回滾交易，撤銷所有已經執行的操作，讓資料庫回到交易開始前的狀態。

讓我們看一個完整的匯款範例來理解這些方法如何使用：

```java
Connection conn = null;

try {
    // 建立資料庫連線
    conn = DriverManager.getConnection(url, username, password);
    
    // 關閉自動提交，開始手動控制交易
    // 從這一刻起，所有的 SQL 操作都不會立即生效
    conn.setAutoCommit(false);
    
    // 第一步：從 A 帳戶扣款 5000 元
    // 這個 UPDATE 會被執行，但不會立即 COMMIT
    String deductSql = "UPDATE ACCOUNT SET BALANCE = BALANCE - ? WHERE ACCOUNT_ID = ?";
    try (PreparedStatement deductStmt = conn.prepareStatement(deductSql)) {
        deductStmt.setDouble(1, 5000);
        deductStmt.setString(2, "A20021017");
        deductStmt.executeUpdate();
    }
    
    // 這裡可能發生各種問題：網路中斷、系統錯誤等等
    // 如果發生錯誤，會跳到 catch 區塊執行 rollback
    
    // 第二步：在 B 帳戶增加 5000 元
    // 同樣地，這個 UPDATE 也不會立即生效
    String addSql = "UPDATE ACCOUNT SET BALANCE = BALANCE + ? WHERE ACCOUNT_ID = ?";
    try (PreparedStatement addStmt = conn.prepareStatement(addSql)) {
        addStmt.setDouble(1, 5000);
        addStmt.setString(2, "B20030225");
        addStmt.executeUpdate();
    }
    
    // 所有操作都成功，一次性提交所有變更
    // 只有這一刻，扣款和入帳才真正被寫入資料庫
    conn.commit();
    System.out.println("轉帳成功！");
    
} catch (SQLException e) {
    // 發生錯誤時，回滾所有操作
    // 無論前面執行了幾個 SQL，全部撤銷
    if (conn != null) {
        try {
            conn.rollback();
            System.out.println("轉帳失敗，已回滾所有操作");
        } catch (SQLException ex) {
            ex.printStackTrace();
        }
    }
    e.printStackTrace();
    
} finally {
    // 關閉連線前，記得恢復自動提交模式
    // 因為這個連線物件可能會被連線池回收後給其他程式使用
    if (conn != null) {
        try {
            conn.setAutoCommit(true);
            conn.close();
        } catch (SQLException e) {
            e.printStackTrace();
        }
    }
}
```

讓我們仔細理解這段程式碼的運作流程，以及一個常見的疑問：當我們執行了 SQL 語句但還沒 commit 時，這些操作到底發生了什麼事？資料是暫存在 Java 程式裡嗎？

答案是：不是。這是一個很常見的誤解。當你執行 executeUpdate 或 executeQuery 時，這些 SQL 指令已經被發送到資料庫伺服器了，並不是暫存在你的 Java 程式碼裡。資料庫會將這些變更記錄在它內部的 Undo Log（回滾日誌）和記憶體緩衝區中。此時，這些變更對目前這個 Connection 是可見的，也就是說，如果你在同一個交易中再次查詢 A 帳戶的餘額，你會看到已經扣款後的餘額。但是，這些變更對其他連線是不可見的，其他人查詢 A 帳戶時，看到的還是扣款前的餘額。這就是隔離性在發揮作用。

只有當你呼叫 commit() 時，資料庫才會將這些變更真正「落盤」，寫入永久儲存區，並且對所有連線公開。如果你呼叫 rollback()，或是連線異常中斷，資料庫會利用剛才記錄的 Undo Log 將資料還原到交易開始前的狀態。

這裡還有一個值得思考的問題：如果我們在一個交易中執行了一連串的操作，比如先 INSERT 一筆資料，再 DELETE 一筆資料，最後才 COMMIT，資料庫會如何處理這些操作呢？它會不會聰明到發現「先加一再減一，結果等於沒變」，就直接跳過這些操作？

答案是不會。資料庫會依照你發送 SQL 的順序，逐筆執行每一個操作。當你執行 INSERT 時，資料庫會在內部記錄一筆新增，並可能鎖定相關的資源。接著執行 DELETE 時，資料庫再記錄一筆刪除。最後呼叫 COMMIT 時，資料庫會將上述一連串的變更記錄一次性轉為永久生效。

為什麼要這樣做呢？因為這樣才能確保原子性。想像一下，如果資料庫真的會做「最佳化」，先不執行 INSERT 而是等到最後看整體效果，那麼在執行過程中如果有其他交易需要查詢這筆資料，就會產生不一致的狀態。而且，如果在執行到一半時發生錯誤，你只要一個 rollback()，前面的新增和刪除都會像沒發生過一樣，不會留下殘缺的資料。這種按順序執行並保持可回滾的設計，才是確保資料完整性的關鍵。

### 為什麼交易這麼重要？

你可能會想，既然 JDBC 預設就是自動提交，為什麼還要學習手動控制交易呢？原因很簡單：在真實的商業應用中，絕大多數有意義的操作都不是單一的 SQL 語句就能完成的。除了匯款這個例子，還有很多情境需要交易的保護。

比如說，在電商系統中，當用戶下訂單時，需要同時執行好幾個操作：扣減商品庫存、建立訂單記錄、扣除用戶帳戶餘額、產生出貨單等等。這些操作必須全部成功才算是一筆完整的訂單，如果只完成了一部分，就會造成資料不一致的問題。想像一下，如果庫存已經扣了，但訂單記錄卻因為系統錯誤沒有建立成功，商品就這樣憑空消失了，這會造成庫存管理的混亂。

再比如，在醫療系統中，醫生開立處方時，需要同時更新病患的病歷記錄、藥品庫存、醫療費用等多個資料表。如果沒有交易的保護，可能會出現「藥品已經扣庫存了，但處方記錄卻沒有建立」這種嚴重的資料不一致問題，這在醫療環境中可能造成嚴重的後果。

交易的概念是資料庫系統最重要的特性之一，它讓我們能夠在複雜的商業邏輯中，確保資料的一致性和可靠性。當你未來進入 Spring Boot 的學習時，你會發現框架提供了更簡潔的方式來管理交易，例如使用 @Transactional 註解，你只需要在方法上加上這個註解，Spring 就會自動幫你處理 setAutoCommit(false)、commit() 和 rollback() 這些細節。但其底層的原理和我們這裡學習的 JDBC 交易控制是完全一樣的。理解了這些基礎概念，你就能更深刻地理解為什麼我們需要這些機制，以及如何正確地使用它們。即使未來使用了高階的框架，當遇到交易相關的問題時，你也能夠追根究底，知道問題出在哪個環節。

---

## 練習
### 1. ACCOUNT 資料表建立語句

```sql
-- 建立帳戶資料表
create table ACCOUNT (
    ACCOUNT_ID varchar2(20) primary key,
    ACCOUNT_NAME varchar2(100) not null,
    BALANCE number(15, 2) default 0 not null,
    ACCOUNT_TYPE varchar2(20) not null,
    STATUS varchar2(20) default 'ACTIVE' not null,
    CREATED_DATE date default sysdate not null,
    LAST_UPDATED date default sysdate not null,
    constraint chk_balance check (BALANCE >= 0),
    constraint chk_account_type check (ACCOUNT_TYPE in ('SAVINGS', 'CHECKING', 'CREDIT')),
    constraint chk_status check (STATUS in ('ACTIVE', 'SUSPENDED', 'CLOSED'))
);

-- 插入測試資料
insert into ACCOUNT (ACCOUNT_ID, ACCOUNT_NAME, BALANCE, ACCOUNT_TYPE, STATUS) 
values ('A20021017', '朴珍', 10000.00, 'SAVINGS', 'ACTIVE');

insert into ACCOUNT (ACCOUNT_ID, ACCOUNT_NAME, BALANCE, ACCOUNT_TYPE, STATUS) 
values ('B20030225', '吳海嫄', 5000.00, 'CHECKING', 'ACTIVE');

insert into ACCOUNT (ACCOUNT_ID, ACCOUNT_NAME, BALANCE, ACCOUNT_TYPE, STATUS) 
values ('C20040126', '薛侖娥', 15000.00, 'SAVINGS', 'ACTIVE');

insert into ACCOUNT (ACCOUNT_ID, ACCOUNT_NAME, BALANCE, ACCOUNT_TYPE, STATUS) 
values ('D20041228', '裴真率', 3000.00, 'CHECKING', 'ACTIVE');

insert into ACCOUNT (ACCOUNT_ID, ACCOUNT_NAME, BALANCE, ACCOUNT_TYPE, STATUS) 
values ('E20050413', '金智友', 8000.00, 'SAVINGS', 'SUSPENDED');

insert into ACCOUNT (ACCOUNT_ID, ACCOUNT_NAME, BALANCE, ACCOUNT_TYPE, STATUS) 
values ('F20060526', '張圭珍', 9000.00, 'SAVINGS', 'CLOSED');

commit;
```

### 2. 交易練習題

#### 練習題一：基本轉帳交易

##### 題目描述
建立一個類別 `TransferMoney.java`，實作帳戶間的轉帳功能。完成以下需求：

1. 從帳戶 A20021017（朴珍）轉帳 3000 元到帳戶 B20030225（吳海嫄）
2. 使用交易控制，確保轉帳的原子性
3. 轉帳前先檢查來源帳戶餘額是否足夠，如果不足則拋出例外並回滾
4. 轉帳前檢查來源帳戶和目標帳戶的狀態是否都是 'ACTIVE'，如果不是則拋出例外並回滾
5. 轉帳成功後更新兩個帳戶的 LAST_UPDATED 欄位為當前時間
6. 印出轉帳結果：成功則顯示兩個帳戶轉帳後的餘額，失敗則顯示失敗原因

##### 參考答案

```java
import java.sql.*;

public class TransferMoney {
    
    private static final String URL = "jdbc:oracle:thin:@localhost:1521:ORCL";
    private static final String USERNAME = "STUDENT";
    private static final String PASSWORD = "student123";
    
    public static void main(String[] args) {
        String fromAccountId = "A20021017";
        String toAccountId = "B20030225";
        double amount = 3000.00;
        
        transferMoney(fromAccountId, toAccountId, amount);
    }
    
    public static void transferMoney(String fromAccountId, String toAccountId, double amount) {
        Connection conn = null;
        
        try {
            // 建立連線
            conn = DriverManager.getConnection(URL, USERNAME, PASSWORD);
            
            // 關閉自動提交
            conn.setAutoCommit(false);
            
            // 檢查來源帳戶狀態和餘額
            String checkSql = "select BALANCE, STATUS, ACCOUNT_NAME from ACCOUNT where ACCOUNT_ID = ?";
            double fromBalance = 0;
            String fromName = "";
            String toName = "";
            
            try (PreparedStatement checkStmt = conn.prepareStatement(checkSql)) {
                // 檢查來源帳戶
                checkStmt.setString(1, fromAccountId);
                try (ResultSet rs = checkStmt.executeQuery()) {
                    if (rs.next()) {
                        fromBalance = rs.getDouble("BALANCE");
                        String status = rs.getString("STATUS");
                        fromName = rs.getString("ACCOUNT_NAME");
                        
                        if (!"ACTIVE".equals(status)) {
                            throw new SQLException("來源帳戶狀態不是 ACTIVE，無法轉帳");
                        }
                        
                        if (fromBalance < amount) {
                            throw new SQLException("來源帳戶餘額不足，目前餘額：" + fromBalance + "，轉帳金額：" + amount);
                        }
                    } else {
                        throw new SQLException("找不到來源帳戶：" + fromAccountId);
                    }
                }
                
                // 檢查目標帳戶
                checkStmt.setString(1, toAccountId);
                try (ResultSet rs = checkStmt.executeQuery()) {
                    if (rs.next()) {
                        String status = rs.getString("STATUS");
                        toName = rs.getString("ACCOUNT_NAME");
                        
                        if (!"ACTIVE".equals(status)) {
                            throw new SQLException("目標帳戶狀態不是 ACTIVE，無法轉帳");
                        }
                    } else {
                        throw new SQLException("找不到目標帳戶：" + toAccountId);
                    }
                }
            }
            
            // 執行轉帳：扣款
            String deductSql = "update ACCOUNT set BALANCE = BALANCE - ?, LAST_UPDATED = sysdate where ACCOUNT_ID = ?";
            try (PreparedStatement deductStmt = conn.prepareStatement(deductSql)) {
                deductStmt.setDouble(1, amount);
                deductStmt.setString(2, fromAccountId);
                deductStmt.executeUpdate();
            }
            
            // 執行轉帳：入帳
            String addSql = "update ACCOUNT set BALANCE = BALANCE + ?, LAST_UPDATED = sysdate where ACCOUNT_ID = ?";
            try (PreparedStatement addStmt = conn.prepareStatement(addSql)) {
                addStmt.setDouble(1, amount);
                addStmt.setString(2, toAccountId);
                addStmt.executeUpdate();
            }
            
            // 提交交易
            conn.commit();
            
            // 查詢並顯示轉帳後的餘額
            String querySql = "select BALANCE from ACCOUNT where ACCOUNT_ID = ?";
            try (PreparedStatement queryStmt = conn.prepareStatement(querySql)) {
                queryStmt.setString(1, fromAccountId);
                try (ResultSet rs = queryStmt.executeQuery()) {
                    if (rs.next()) {
                        System.out.println("轉帳成功！");
                        System.out.println(fromName + "（" + fromAccountId + "）轉帳後餘額：$" + rs.getDouble("BALANCE"));
                    }
                }
                
                queryStmt.setString(1, toAccountId);
                try (ResultSet rs = queryStmt.executeQuery()) {
                    if (rs.next()) {
                        System.out.println(toName + "（" + toAccountId + "）轉帳後餘額：$" + rs.getDouble("BALANCE"));
                    }
                }
            }
            
        } catch (SQLException e) {
            // 發生錯誤時回滾
            System.out.println("轉帳失敗：" + e.getMessage());
            if (conn != null) {
                try {
                    conn.rollback();
                    System.out.println("已回滾所有操作");
                } catch (SQLException ex) {
                    ex.printStackTrace();
                }
            }
            
        } finally {
            // 恢復自動提交並關閉連線
            if (conn != null) {
                try {
                    conn.setAutoCommit(true);
                    conn.close();
                } catch (SQLException e) {
                    e.printStackTrace();
                }
            }
        }
    }
}
```

---

#### 練習題二：批次轉帳交易

##### 題目描述
建立一個類別 `BatchTransfer.java`，實作批次轉帳功能。完成以下需求：

1. 帳戶 C20040126（薛侖娥）要同時轉帳給多個人：
   - 轉帳 2000 元給 A20021017（朴珍）
   - 轉帳 3000 元給 B20030225（吳海嫄）
   - 轉帳 1500 元給 D20041228（裴真率）
2. 使用交易控制，確保所有轉帳要嘛全部成功，要嘛全部失敗
3. 轉帳前檢查來源帳戶（C20040126）的總餘額是否足夠支付所有轉帳（2000 + 3000 + 1500 = 6500）
4. 轉帳前檢查所有相關帳戶的狀態都是 'ACTIVE'
5. 建立一個轉帳記錄列表，使用 List 或陣列儲存每筆轉帳的資訊（目標帳戶、金額）
6. 使用迴圈批次執行所有轉帳操作
7. 所有轉帳完成後更新所有帳戶的 LAST_UPDATED 欄位
8. 印出轉帳結果：成功則顯示每筆轉帳的明細和最終餘額，失敗則顯示失敗原因

##### 參考答案

```java
import java.sql.*;
import java.util.ArrayList;
import java.util.List;

public class BatchTransfer {
    
    private static final String URL = "jdbc:oracle:thin:@localhost:1521:ORCL";
    private static final String USERNAME = "STUDENT";
    private static final String PASSWORD = "student123";
    
    // 轉帳記錄的內部類別
    static class TransferRecord {
        String toAccountId;
        double amount;
        
        TransferRecord(String toAccountId, double amount) {
            this.toAccountId = toAccountId;
            this.amount = amount;
        }
    }
    
    public static void main(String[] args) {
        String fromAccountId = "C20040126";
        
        // 建立轉帳列表
        List<TransferRecord> transfers = new ArrayList<>();
        transfers.add(new TransferRecord("A20021017", 2000.00));
        transfers.add(new TransferRecord("B20030225", 3000.00));
        transfers.add(new TransferRecord("D20041228", 1500.00));
        
        batchTransfer(fromAccountId, transfers);
    }
    
    public static void batchTransfer(String fromAccountId, List<TransferRecord> transfers) {
        Connection conn = null;
        
        try {
            // 建立連線
            conn = DriverManager.getConnection(URL, USERNAME, PASSWORD);
            
            // 關閉自動提交
            conn.setAutoCommit(false);
            
            // 計算總轉帳金額
            double totalAmount = 0;
            for (TransferRecord record : transfers) {
                totalAmount += record.amount;
            }
            
            // 檢查來源帳戶狀態和餘額
            String checkSql = "select BALANCE, STATUS, ACCOUNT_NAME from ACCOUNT where ACCOUNT_ID = ?";
            double fromBalance = 0;
            String fromName = "";
            
            try (PreparedStatement checkStmt = conn.prepareStatement(checkSql)) {
                // 檢查來源帳戶
                checkStmt.setString(1, fromAccountId);
                try (ResultSet rs = checkStmt.executeQuery()) {
                    if (rs.next()) {
                        fromBalance = rs.getDouble("BALANCE");
                        String status = rs.getString("STATUS");
                        fromName = rs.getString("ACCOUNT_NAME");
                        
                        if (!"ACTIVE".equals(status)) {
                            throw new SQLException("來源帳戶狀態不是 ACTIVE，無法轉帳");
                        }
                        
                        if (fromBalance < totalAmount) {
                            throw new SQLException("來源帳戶餘額不足，目前餘額：" + fromBalance + 
                                                 "，總轉帳金額：" + totalAmount);
                        }
                    } else {
                        throw new SQLException("找不到來源帳戶：" + fromAccountId);
                    }
                }
                
                // 檢查所有目標帳戶
                for (TransferRecord record : transfers) {
                    checkStmt.setString(1, record.toAccountId);
                    try (ResultSet rs = checkStmt.executeQuery()) {
                        if (rs.next()) {
                            String status = rs.getString("STATUS");
                            
                            if (!"ACTIVE".equals(status)) {
                                throw new SQLException("目標帳戶 " + record.toAccountId + 
                                                     " 狀態不是 ACTIVE，無法轉帳");
                            }
                        } else {
                            throw new SQLException("找不到目標帳戶：" + record.toAccountId);
                        }
                    }
                }
            }
            
            // 執行來源帳戶扣款
            String deductSql = "update ACCOUNT set BALANCE = BALANCE - ?, LAST_UPDATED = sysdate where ACCOUNT_ID = ?";
            try (PreparedStatement deductStmt = conn.prepareStatement(deductSql)) {
                deductStmt.setDouble(1, totalAmount);
                deductStmt.setString(2, fromAccountId);
                deductStmt.executeUpdate();
            }
            
            // 批次執行所有目標帳戶入帳
            String addSql = "update ACCOUNT set BALANCE = BALANCE + ?, LAST_UPDATED = sysdate where ACCOUNT_ID = ?";
            try (PreparedStatement addStmt = conn.prepareStatement(addSql)) {
                for (TransferRecord record : transfers) {
                    addStmt.setDouble(1, record.amount);
                    addStmt.setString(2, record.toAccountId);
                    addStmt.executeUpdate();
                }
            }
            
            // 提交交易
            conn.commit();
            
            // 顯示轉帳結果
            System.out.println("批次轉帳成功！");
            System.out.println("================================");
            System.out.println("來源帳戶：" + fromName + "（" + fromAccountId + "）");
            System.out.println("轉帳明細：");
            
            String querySql = "select ACCOUNT_NAME, BALANCE from ACCOUNT where ACCOUNT_ID = ?";
            try (PreparedStatement queryStmt = conn.prepareStatement(querySql)) {
                for (TransferRecord record : transfers) {
                    queryStmt.setString(1, record.toAccountId);
                    try (ResultSet rs = queryStmt.executeQuery()) {
                        if (rs.next()) {
                            System.out.println("  → " + rs.getString("ACCOUNT_NAME") + 
                                             "（" + record.toAccountId + "）：$" + record.amount +
                                             "，轉帳後餘額：$" + rs.getDouble("BALANCE"));
                        }
                    }
                }
                
                // 顯示來源帳戶最終餘額
                queryStmt.setString(1, fromAccountId);
                try (ResultSet rs = queryStmt.executeQuery()) {
                    if (rs.next()) {
                        System.out.println("--------------------------------");
                        System.out.println("總轉帳金額：$" + totalAmount);
                        System.out.println(fromName + " 最終餘額：$" + rs.getDouble("BALANCE"));
                    }
                }
            }
            
        } catch (SQLException e) {
            // 發生錯誤時回滾
            System.out.println("批次轉帳失敗：" + e.getMessage());
            if (conn != null) {
                try {
                    conn.rollback();
                    System.out.println("已回滾所有操作");
                } catch (SQLException ex) {
                    ex.printStackTrace();
                }
            }
            
        } finally {
            // 恢復自動提交並關閉連線
            if (conn != null) {
                try {
                    conn.setAutoCommit(true);
                    conn.close();
                } catch (SQLException e) {
                    e.printStackTrace();
                }
            }
        }
    }
}
```

##### 預期輸出結果

```
批次轉帳成功！
================================
來源帳戶：薛侖娥（C20040126）
轉帳明細：
  → 朴珍（A20021017）：$2000.0，轉帳後餘額：$12000.0
  → 吳海嫄（B20030225）：$3000.0，轉帳後餘額：$8000.0
  → 裴真率（D20041228）：$1500.0，轉帳後餘額：$4500.0
--------------------------------
總轉帳金額：$6500.0
薛侖娥 最終餘額：$8500.0
```

---

這兩個練習題涵蓋了交易控制的核心概念：

**練習題一**著重於：
- 基本的交易控制流程（setAutoCommit、commit、rollback）
- 業務邏輯驗證（餘額檢查、狀態檢查）
- 錯誤處理和回滾機制

**練習題二**著重於：
- 批次操作的交易管理
- 複雜業務邏輯（多筆轉帳）
- 使用資料結構組織轉帳資訊
- 迴圈中的 SQL 執行
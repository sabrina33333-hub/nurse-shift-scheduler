# 護理師排班系統（Nurse Shift Scheduler）

用 Java + Spring Boot 寫的病房護理師自動排班網頁系統。
在網頁上維護護理師名單，選好年份、月份和病房，系統會用回溯法（backtracking）排出一整個月的白班、小夜、大夜班表，並可下載成 Excel。

> 開發規格、排班鐵則和後續規劃請看 [說明.md](說明.md)。

---

## 主要功能

| 功能 | 說明 |
|------|------|
| 護理師名單 | 列出在職護理師（編號、姓名、年資、是否資深） |
| 新增護理師 | 填姓名、年資，勾選是否為資深人員 |
| 刪除護理師 | 軟刪除：把 `active` 設為 `false`，資料仍留在資料庫 |
| 自動排班 | 輸入年份、月份、病房名稱，產出整月班表並存進資料庫 |
| 班表檢視 | 以表格顯示每位護理師每天的班別（`D` / `E` / `N` / `OFF`） |
| 下載 Excel | 匯出 `.xlsx` 班表：標題（病房、月份、民國年）、日期、星期、假日列、每人每日班別 |

## 排班規則（目前 `solve()` 已實作）

| 規則 | 內容 |
|------|------|
| 人力需求 | 每天白班 `D` 3 人、小夜 `E` 2 人、大夜 `N` 1 人 |
| R5 | 每個班別至少 1 位資深護理師 |
| 一天一班 | 同一位護理師同一天只排一個班 |
| R1 / R2 | 前一天上大夜或小夜，隔天不能排白班 |
| R4 | 連續上班最多 6 天 |
| 排班前檢查 | 在職護理師至少 7 人、資深人員至少 4 人，不足時排班失敗並出現錯誤頁 |

R3（OFF 前後不夾單天班）、R8（白班、小夜不接大夜）、預排公休等規則已寫在舊版 `makeShift()`，尚未搬進 `solve()`。詳見 [說明.md](說明.md)。

## 技術架構

| 項目 | 使用技術 |
|------|----------|
| 語言 | Java 17 |
| 框架 | Spring Boot 3.2.5（Spring Web、Spring Data JPA、Actuator） |
| 畫面 | Thymeleaf |
| 資料庫 | MySQL（Hibernate 自動建表 `ddl-auto=update`） |
| Excel 匯出 | Apache POI `poi-ooxml` 5.2.3 |
| 建置工具 | Maven |

架構分層：`Controller`（接收網頁請求）→ `Service`（排班邏輯）→ `Repository`（JPA 存取資料庫）→ `Entity`（資料表）。

## 執行方式

### 1. 事前準備

- JDK 17 以上
- Maven 3.9 以上
- MySQL 8，並先建立資料庫：

```sql
CREATE DATABASE shiftdb CHARACTER SET utf8mb4;
```

### 2. 設定資料庫連線

複製範例設定檔，填入自己的 MySQL 帳號密碼（`application.properties` 已列在 `.gitignore`，不會上傳到 GitHub）：

```bash
cp src/main/resources/application.properties.example src/main/resources/application.properties
```

```properties
spring.datasource.url=jdbc:mysql://127.0.0.1:3306/shiftdb
spring.datasource.username=root
spring.datasource.password=你的密碼
```

### 3. 啟動

```bash
mvn spring-boot:run
```

或先打包再執行：

```bash
mvn package
java -jar target/shiftSystem-1.0-SNAPSHOT.jar
```

### 4. 使用流程

1. 開啟 <http://localhost:8080/members/add>，新增至少 7 位護理師（其中至少 4 位勾選「資深」）
2. 到 <http://localhost:8080/shift> 輸入年份、月份、病房名稱，按「產出班表」
3. 在結果頁查看班表，點「下載 Excel」取得 `.xlsx` 檔

## 網址一覽

| 方法 | 路徑 | 功能 |
|------|------|------|
| GET | `/` | 首頁 |
| GET | `/members` | 護理師列表 |
| GET / POST | `/members/add` | 新增護理師 |
| POST | `/members/delete/{id}` | 刪除（停用）護理師 |
| GET | `/shift` | 排班設定表單 |
| POST | `/shift/generate` | 產出班表 |
| GET | `/shift/download?id=班表編號` | 下載 Excel 班表 |

## 專案結構

```
src/main/java/shiftSystem/
├── Main.java                  # Spring Boot 啟動點
├── ShiftType.java             # 班別 enum（DAY / EVENING / NIGHT / NONE / FUNCTION_AM / FUNCTION_PM）
├── DayOffStatus.java          # 請假審核狀態 enum
├── ExcelExporter.java         # Excel 匯出（空白班表、實際班表）
├── controller/
│   ├── HomeController.java    # 首頁
│   ├── MemberController.java  # 護理師新增、列表、刪除
│   └── ShiftController.java   # 產出班表、下載 Excel
├── service/
│   ├── ShiftService.java      # 排班前檢查、呼叫排班、存檔、匯出
│   └── ShiftScheduler.java    # 排班演算法（solve() 回溯法）
├── entity/                    # JPA 資料表：Member、Shift、ShiftItem、Schedule；DayOff（尚未串接）
├── repository/                # MemberRepository、ShiftRepository、ScheduleRepository
├── dto/                       # ScheduleResult、MemberSchedule（給畫面用的資料）
└── util/
    └── ShiftCodeResolver.java # 查某人某天的班別代號

src/main/resources/
├── application.properties.example
└── templates/                 # Thymeleaf 畫面：index、members/、shift/
```

## 執行畫面

以下畫面是用 10 位示範護理師、排 2027 年 1 月「東區」病房的實際執行結果。

**護理師列表**

![護理師列表](docs/screenshots/02-members.png)

**新增護理師**

![新增護理師](docs/screenshots/03-member-add.png)

**排班設定**

![排班設定](docs/screenshots/04-shift-form.png)

**產出的班表**

![產出的班表](docs/screenshots/05-shift-result.png)

**下載的 Excel 班表**（檔案內有整月 31 天，截圖只截到前 20 天）

![Excel 班表](docs/screenshots/06-excel-export.png)

**首頁**

![首頁](docs/screenshots/01-home.png)

## 目前限制與後續規劃

- `solve()` 依名單順序嘗試，班別容易集中在同一批人（例如同一人整月都是白班），之後可加入公平性排序
- 預排公休欄位目前標為 `@Transient`，沒有存進資料庫，也還沒納入 `solve()`
- 請假申請（`DayOff`）、積假、代班媒合、抽籤功能仍在規劃中
- 尚無登入功能（`Member` 已有密碼欄位）

完整待辦清單請見 [說明.md](說明.md)。

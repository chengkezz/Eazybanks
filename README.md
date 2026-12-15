# EazyBank Backend：Spring Security 練習專案

這是一個用 **Spring Boot + Spring Security** 實作的銀行後端練習專案，示範以下內容：

- 自訂 `SecurityFilterChain`，設定哪些 API 需要登入、哪些公開
- 用 `UserDetailsService` 從 MySQL 讀取使用者帳密
- 用 `DelegatingPasswordEncoder` 處理多種密碼格式（`{bcrypt}`、`{noop}`）
- 用 `CompromisedPasswordChecker` 檢查密碼是否曾經外洩
- 提供會員註冊 API，密碼雜湊後才存進資料庫

## 技術

| 項目 | 版本 |
|---|---|
| Java | 17 |
| Spring Boot | 4.2.0 |
| Spring Security | 7.2.0 |
| Spring Data JPA / Hibernate | 7.4 |
| MySQL | 8 以上（用 Docker 執行） |
| Lombok | 1.18 |
| 建置工具 | Maven（內含 Maven Wrapper） |

## 專案結構

```
src/main/java/org/evanke/security
├── EazyBankBackendApplication.java      # 程式進入點
├── config
│   ├── ProjectSecurityConfig.java       # SecurityFilterChain、PasswordEncoder、外洩密碼檢查
│   └── EazyBankUserDetailService.java   # 用 email 從 customer 表載入使用者
├── controller                           # REST API
├── model
│   └── Customer.java                    # customer 表的 JPA Entity
└── repository
    └── CustomerRepository.java          # findByEmail 查詢

src/main/resources
├── application.properties               # 資料庫連線與 log 設定
└── sql/script.sql                       # 建表與測試資料
```

## API

| 方法 | 路徑 | 需要登入 | 說明 |
|---|---|---|---|
| GET | `/myAccount` | ✅ | 帳戶資料 |
| GET | `/myBalance` | ✅ | 餘額資料 |
| GET | `/myCards` | ✅ | 信用卡資料 |
| GET | `/myLoans` | ✅ | 貸款資料 |
| GET | `/notices` | ❌ | 公告 |
| GET | `/contact` | ❌ | 聯絡我們 |
| POST | `/register` | ❌ | 註冊新使用者 |

`/my*` 系列目前只回傳固定字串，還沒有接資料庫。不符合上面任何一條規則的路徑，Spring Security 會一律拒絕（403）。

## 認證流程

1. 使用者用 **表單登入**（`/login`）或 **HTTP Basic** 送出帳密
2. `EazyBankUserDetailService` 用帳號（email）到 `customer` 表找使用者，找不到就丟出 `UsernameNotFoundException`
3. `DelegatingPasswordEncoder` 看密碼前綴（`{bcrypt}`、`{noop}`），交給對應的 encoder 比對
4. `HaveIBeenPwnedRestApiPasswordChecker` 檢查密碼是否在外洩清單裡，有的話就拒絕登入
5. 驗證成功後，`customer.role` 會成為使用者的權限（authority）

> **外洩密碼檢查需要連網**：程式會把密碼 SHA-1 雜湊的前 5 個字元送到 `api.pwnedpasswords.com` 比對（k-anonymity），不會傳出完整密碼。

## 本機執行

### 1. 用 Docker 啟動 MySQL

```bash
docker run -p 3306:3306 --name springsecurity -e MYSQL_ROOT_PASSWORD=root -e MYSQL_DATABASE=eazybank -d mysql
```

如果本機已經有 MySQL 佔用 3306，可以改成 `-p 3307:3306`，再把環境變數 `DATABASE_PORT` 設成 `3307`。

### 2. 建立資料表與測試資料

在 MySQL 執行 [`src/main/resources/sql/script.sql`](src/main/resources/sql/script.sql)。目前程式只會用到 `customer` 表；`users` 和 `authorities` 是搭配 `JdbcUserDetailsManager` 的舊版設定，在 `ProjectSecurityConfig` 裡已經註解掉。

### 3. 啟動程式

```bash
./mvnw spring-boot:run
```

程式預設跑在 `http://localhost:8080`。

### 環境變數

`application.properties` 裡的設定都可以用環境變數覆蓋，括號內是預設值：

| 環境變數 | 預設值 |
|---|---|
| `DATABASE_HOST` | `localhost` |
| `DATABASE_PORT` | `3306` |
| `DATABASE_NAME` | `eazybank` |
| `DATABASE_USERNAME` | `root` |
| `DATABASE_PASSWORD` | `root` |
| `SPRING_SECURITY_LOG_LEVEL` | `TRACE` |
| `JPA_SHOW_SQL` | `true` |

## 測試帳號

`script.sql` 會建立以下帳號：

| 帳號（email） | 密碼 | 權限 |
|---|---|---|
| `happy@example.com` | `EazyBytes@12345` | `read` |
| `admin@example.com` | `EazyBytes@54321` | `admin` |

## 使用範例

註冊新使用者：

```bash
curl -X POST http://localhost:8080/register \
  -H "Content-Type: application/json" \
  -d '{"email":"john@example.com","pwd":"MyStr0ng!Passw0rd","role":"read"}'
```

用 HTTP Basic 呼叫需要登入的 API：

```bash
curl -u happy@example.com:EazyBytes@12345 http://localhost:8080/myAccount
```

Postman 的請求範例放在 [`postman/`](postman/) 資料夾。

## 注意事項

這是學習用的專案，以下設定**不適合直接用在正式環境**：

- **CSRF 保護已關閉**（`csrf.disable()`），方便用 Postman 測試 `POST /register`
- 資料庫帳密預設是 `root / root`
- Security log 等級預設是 `TRACE`，會印出大量訊息
- `script.sql` 裡有 `{noop}` 明文密碼的測試帳號

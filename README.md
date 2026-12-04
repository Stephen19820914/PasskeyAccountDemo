# PasskeyAccountDemo — 帳號密碼註冊同時綁定生物識別（Passkey）

這是一個 ASP.NET Core 8 範例：使用者用帳號密碼建立帳號時，**同一個步驟就綁定生物識別（Passkey）**，兩者一起寫進資料庫。註冊完成後，就能用 Windows Hello、Touch ID / Face ID 或 Android 指紋登入，不用再輸入密碼。

使用技術：
- **ASP.NET Core 8**（Minimal API、Cookie 驗證、Session）
- **[Fido2.AspNet 4.0.0](https://github.com/passwordless-lib/fido2-net-lib)**：伺服器端的 WebAuthn 驗證
- **EF Core + SQLite**（可以輕鬆換成 SQL Server）
- 原生 JavaScript 前端（不使用框架）

---

## 快速開始

```bash
dotnet dev-certs https --trust
dotnet run
```

用 Chrome、Edge、Safari 或 Firefox 開啟 **https://localhost:5001**。第一次執行時會自動建立 SQLite 資料庫檔 `app.db`。

1. 輸入帳號和密碼，按「下一步」。
2. 按「驗證生物識別並建立帳號」，瀏覽器會跳出指紋、臉部或 Windows Hello 驗證。
3. 驗證通過後，帳號建立完成並自動登入。
4. 之後按「用生物識別登入」即可，不用輸入帳號密碼。

---

## 專案結構

```
PasskeyAccountDemo/
├── PasskeyAccountDemo.csproj
├── Program.cs              # 所有 API 端點
├── Data/AppDbContext.cs    # EF Core 資料模型與 DbContext
├── appsettings.json        # 連線字串與 FIDO2 設定
├── schema.sql              # SQL Server 建表語法（參考用）
└── wwwroot/
    ├── index.html
    └── app.js              # 前端 WebAuthn 邏輯
```

---

## 註冊流程

```
瀏覽器                                    伺服器
  │  POST /api/signup/options  {帳號, 密碼}
  │ ───────────────────────────────────▶  檢查帳號、雜湊密碼，
  │                                       暫存在 Session
  │  ◀───────────────────────────────────  回傳 WebAuthn 建立選項（challenge）
  │                                       （此時尚未寫入資料庫）
  │
  │  navigator.credentials.create()   ← 跳出生物識別
  │
  │  POST /api/signup/verify   {attestation}
  │ ───────────────────────────────────▶  驗證通過後，User 和 PasskeyCredential
  │                                       在同一次 SaveChanges 寫入
  │                                       （同一個交易）
  │  ◀───────────────────────────────────  登入完成（發出 Cookie）
```

使用者取消或生物識別失敗時，**帳號不會被建立**，所以不會出現「有密碼但沒綁生物識別」的半成品帳號。

生物特徵資料（指紋、臉部）**永遠不會離開裝置**。伺服器只存公鑰，私鑰留在裝置的安全硬體或平台的 Passkey 管理工具裡。

---

## API 端點

| 方法 | 路徑 | 說明 |
|---|---|---|
| POST | `/api/signup/options` | 檢查帳號密碼，回傳 Passkey 建立選項 |
| POST | `/api/signup/verify` | 驗證生物識別，帳號和 Passkey 一起寫入 |
| POST | `/api/login/password` | 用帳號密碼登入 |
| POST | `/api/login/passkey/options` | 取得生物識別登入的 challenge |
| POST | `/api/login/passkey/verify` | 驗證簽章並登入 |
| POST | `/api/passkeys/options` | （需登入）取得加綁裝置的選項 |
| POST | `/api/passkeys/verify` | （需登入）儲存新裝置的 Passkey |
| GET  | `/api/me` | 目前使用者與已綁定的裝置 |
| POST | `/api/logout` | 登出 |

---

## 資料表結構

**Users**

| 欄位 | 型別 | 說明 |
|---|---|---|
| Id | int | 主鍵 |
| Username | string(64) | 唯一 |
| PasswordHash | string | 用 ASP.NET Core `PasswordHasher` 產生的 PBKDF2 雜湊，不存明碼 |
| UserHandle | byte[] | WebAuthn 的 `user.id`：隨機 32 bytes，不含個資 |
| CreatedAt | DateTime | |

**Passkeys**（一個帳號可以有多筆，每台裝置或每個 Passkey 管理工具一筆）

| 欄位 | 型別 | 說明 |
|---|---|---|
| Id | int | 主鍵 |
| UserId | int | 外鍵 → Users（連動刪除） |
| CredentialId | byte[] | 唯一 |
| PublicKey | byte[] | COSE 格式的公鑰 |
| SignCount | uint | 簽章計數器 |
| DeviceName | string(100) | 例如「Windows」、「iPhone / iPad」 |
| CreatedAt / LastUsedAt | DateTime | |

SQL Server 版本的建表語法請見 `schema.sql`。

---

## 登入方式

- **生物識別（Passkey）**：免輸入帳號，瀏覽器會列出這台裝置上可用的 Passkey。
- **帳號密碼**：給沒有生物識別的裝置，或還沒綁定的新裝置使用。

在新裝置上用密碼登入後，按「在這台裝置加綁生物識別」就能新增一把 Passkey。每台綁定的裝置在 `Passkeys` 資料表裡各有一筆記錄。

---

## 瀏覽器相容性

所有主流瀏覽器都實作同一套 WebAuthn 標準，所以程式碼完全一樣。差別在於 **Passkey 存在哪裡**：

| 瀏覽器 | 生物識別方式 | Passkey 存放位置 |
|---|---|---|
| Chrome | Windows Hello / Touch ID / Android 指紋 | Google 密碼管理工具 |
| Edge | Windows Hello / Touch ID | Microsoft 密碼管理工具（Edge 142 以上） |
| Safari | Touch ID / Face ID | iCloud 鑰匙圈 |
| Firefox | 作業系統提供（Windows Hello / Touch ID） | 作業系統／平台 |

注意事項：
- **Passkey 不會跨生態系同步**。在 Chrome 建立的 Passkey，Edge 或 Safari 不一定看得到。這時用密碼登入一次，再加綁新的瀏覽器或裝置即可。
- **iOS 上所有瀏覽器底層都是 WebKit**，所以跳出的一律是系統的 Face ID / Touch ID 視窗。
- **iCloud 鑰匙圈的 Passkey 簽章計數器永遠是 0**。Fido2 函式庫會接受這種情況，請不要自己另外加「計數器必須遞增」的檢查。
- **App 內建瀏覽器**（LINE、Facebook、Instagram）常常不支援 WebAuthn。建議偵測到時提示使用者「用預設瀏覽器開啟」。

### Safari 的使用者手勢限制

Safari 要求 `navigator.credentials.create()` / `get()` 必須在使用者點擊時直接呼叫。舊版 Safari 如果先 `await fetch(...)` 再呼叫，會被拒絕。為了相容，`app.js` 做了這些處理：

- **預先取得選項**：頁面載入時就先取得生物識別登入的選項；登入後畫面出現時，先取得加綁裝置的選項。
- **註冊拆成兩步**（下一步 → 驗證生物識別），因為註冊選項要先有帳號密碼才能產生。
- **定期更新**：每 4 分鐘、以及分頁從背景切回來時，重新取得選項（伺服器端 Session 閒置 5 分鐘會失效）。
- **busy 旗標**：生物識別或驗證進行中時，不會更換 challenge，避免驗證失敗。

### 開放用手機掃 QR Code 登入

`Program.cs` 設定了 `AuthenticatorAttachment = AuthenticatorAttachment.Platform`，限定只能用這台裝置內建的生物識別。把這行拿掉，瀏覽器就會多出「使用手機或平板」的選項：使用者掃 QR Code，用自己手機的指紋驗證。沒有生物識別的電腦和 Linux 都能因此使用。

---

## 設定

`appsettings.json`：

```json
{
  "ConnectionStrings": {
    "Default": "Data Source=app.db"
  },
  "Fido2": {
    "ServerDomain": "localhost",
    "Origins": [ "https://localhost:5001" ]
  }
}
```

- `ServerDomain`（Relying Party ID）必須等於網站的網域，例如 `example.com`。
- `Origins` 必須和瀏覽器上的網址完全一致，例如 `https://example.com`。
- WebAuthn **一定要用 HTTPS**（只有 `localhost` 例外）。

### 改用 SQL Server

1. 在 `.csproj` 中把 `Microsoft.EntityFrameworkCore.Sqlite` 換成 `Microsoft.EntityFrameworkCore.SqlServer`。
2. 在 `Program.cs` 中把 `UseSqlite(...)` 改成 `UseSqlServer(...)`。
3. 修改 `ConnectionStrings:Default`。

---

## Fido2.AspNet 4.0 的注意事項

4.0 版把 API 從「依序傳多個參數」改成「傳一個參數物件」。如果出現「方法 'RequestNewCredential' 沒有任何多載使用 5 個引數」，代表你用了 3.x 的寫法搭配 4.0 的套件。

```csharp
fido2.RequestNewCredential(new RequestNewCredentialParams { User = ..., ExcludeCredentials = ..., AuthenticatorSelection = ... });
await fido2.MakeNewCredentialAsync(new MakeNewCredentialParams { AttestationResponse = ..., OriginalOptions = ..., IsCredentialIdUniqueToUserCallback = ... }, ct);
fido2.GetAssertionOptions(new GetAssertionOptionsParams { AllowedCredentials = ..., UserVerification = ... });
await fido2.MakeAssertionAsync(new MakeAssertionParams { AssertionResponse = ..., OriginalOptions = ..., StoredPublicKey = ..., StoredSignatureCounter = ..., IsUserHandleOwnerOfCredentialIdCallback = ... }, ct);
```

範例中用到的其他 4.0 差異：
- 驗證失敗時直接**丟出** `Fido2VerificationException`，不再回傳帶有錯誤訊息的結果。
- 註冊成功回傳 `RegisteredPublicKeyCredential`（`Id`、`PublicKey`、`SignCount`）。
- `AuthenticatorAssertionRawResponse.Id` 改成**字串**，查資料庫時請用 `RawId`（`byte[]`）。
- 前端必須送出 `clientExtensionResults` 和 `response.transports`。

另外，EF Core 無法轉換 LINQ 查詢裡的區域函式呼叫。像目前使用者 ID 這類值，要先存成變數再放進查詢：

```csharp
var userId = UserId(me);
var user = await db.Users.FirstAsync(u => u.Id == userId);
```

---

## 上線前檢查

- 把 `EnsureCreated()` 換成 **EF Core Migrations**。
- 把 `Fido2:ServerDomain` 和 `Fido2:Origins` 改成正式網域。
- 多台伺服器時，Session 改用**分散式快取**（Redis 或 SQL Server）。
- 密碼登入加上**失敗次數鎖定或頻率限制**。
- 保留密碼（或 Email 驗證等其他救援方式），讓使用者在裝置遺失或更換時能找回帳號。
- 至少在 Chrome、Edge、iPhone Safari、Android Chrome 各測試一次。







##
#




# PasskeyAccountDemo — Username/Password Sign-up with Biometric (Passkey) Binding

An ASP.NET Core 8 sample showing how to create an account with a username and password **and bind a biometric credential (passkey) in the same step**, storing both in a database. After sign-up, users can sign in with Windows Hello, Touch ID / Face ID, or an Android fingerprint instead of typing a password.

Built with:
- **ASP.NET Core 8** (Minimal APIs, cookie authentication, session)
- **[Fido2.AspNet 4.0.0](https://github.com/passwordless-lib/fido2-net-lib)** for WebAuthn server-side verification
- **EF Core + SQLite** (easily switched to SQL Server)
- Vanilla JavaScript front end (no framework)

---

## Quick Start

```bash
dotnet dev-certs https --trust
dotnet run
```

Open **https://localhost:5001** in Chrome, Edge, Safari, or Firefox. The SQLite database file `app.db` is created automatically on first run.

1. Enter a username and password, then click **Next**.
2. Click **Verify biometrics and create account** — the browser prompts for fingerprint / face / Windows Hello.
3. Once verified, the account is created and you are signed in.
4. Next time, click **Sign in with biometrics** — no username or password needed.

---

## Project Structure

```
PasskeyAccountDemo/
├── PasskeyAccountDemo.csproj
├── Program.cs              # All API endpoints
├── Data/AppDbContext.cs    # EF Core entities and DbContext
├── appsettings.json        # Connection string and FIDO2 settings
├── schema.sql              # Reference SQL Server schema
└── wwwroot/
    ├── index.html
    └── app.js              # WebAuthn client logic
```

---

## How Sign-up Works

```
Browser                                   Server
  │  POST /api/signup/options  {username, password}
  │ ───────────────────────────────────▶  Validate username, hash password,
  │                                       store pending sign-up in session
  │  ◀───────────────────────────────────  WebAuthn creation options (challenge)
  │                                       (nothing written to the DB yet)
  │
  │  navigator.credentials.create()   ← biometric prompt
  │
  │  POST /api/signup/verify   {attestation}
  │ ───────────────────────────────────▶  Verify attestation, then insert
  │                                       User + PasskeyCredential in ONE
  │                                       SaveChanges (single transaction)
  │  ◀───────────────────────────────────  Signed in (auth cookie)
```

If the user cancels or the biometric check fails, **no account is created** — you never end up with a password-only account that was supposed to have a passkey.

Biometric data (fingerprints, face scans) **never leaves the device**. The server only stores a public key; the private key stays in the device's secure hardware or the platform's passkey manager.

---

## API Endpoints

| Method | Path | Description |
|---|---|---|
| POST | `/api/signup/options` | Validate username/password, return passkey creation options |
| POST | `/api/signup/verify` | Verify biometric, save user + passkey together |
| POST | `/api/login/password` | Sign in with username and password |
| POST | `/api/login/passkey/options` | Get a challenge for passkey sign-in |
| POST | `/api/login/passkey/verify` | Verify signature and sign in |
| POST | `/api/passkeys/options` | *(signed in)* Options to bind another device |
| POST | `/api/passkeys/verify` | *(signed in)* Save the new device's passkey |
| GET  | `/api/me` | Current user and bound devices |
| POST | `/api/logout` | Sign out |

---

## Database Schema

**Users**

| Column | Type | Notes |
|---|---|---|
| Id | int | Primary key |
| Username | string(64) | Unique |
| PasswordHash | string | PBKDF2 hash via ASP.NET Core `PasswordHasher` — never plain text |
| UserHandle | byte[] | WebAuthn `user.id`: 32 random bytes, contains no personal data |
| CreatedAt | DateTime | |

**Passkeys** (one user can have many — one per device / passkey provider)

| Column | Type | Notes |
|---|---|---|
| Id | int | Primary key |
| UserId | int | FK → Users (cascade delete) |
| CredentialId | byte[] | Unique |
| PublicKey | byte[] | COSE-encoded public key |
| SignCount | uint | Signature counter |
| DeviceName | string(100) | e.g. "Windows", "iPhone / iPad" |
| CreatedAt / LastUsedAt | DateTime | |

See `schema.sql` for the equivalent SQL Server DDL.

---

## Sign-in Options

- **Biometric (passkey)** — usernameless. The browser lists passkeys available on the device.
- **Username + password** — fallback for devices without biometrics, or a new device that hasn't been bound yet.

After signing in with a password on a new device, click **Bind biometrics on this device** to add a passkey for it. Each bound device appears as a separate row in the `Passkeys` table.

---

## Browser Compatibility

The code is the same for every browser — all modern browsers implement the WebAuthn standard. Differences are in **where passkeys are stored**:

| Browser | Biometric prompt | Passkeys stored in |
|---|---|---|
| Chrome | Windows Hello / Touch ID / Android fingerprint | Google Password Manager |
| Edge | Windows Hello / Touch ID | Microsoft Password Manager (Edge 142+) |
| Safari | Touch ID / Face ID | iCloud Keychain |
| Firefox | OS-provided (Windows Hello / Touch ID) | OS / platform |

Notes:
- **Passkeys do not sync across ecosystems.** A passkey created in Chrome may not be visible in Edge or Safari. The user signs in with their password once, then binds the new browser/device.
- **On iOS, every browser uses WebKit**, so the biometric prompt is always the system Face ID / Touch ID sheet.
- **iCloud Keychain passkeys always report a sign count of 0.** The Fido2 library accepts this; do not add your own "counter must increase" check.
- **In-app browsers** (LINE, Facebook, Instagram) often do not support WebAuthn. Consider detecting them and asking the user to open the page in their default browser.

### Safari user-gesture requirement

Safari requires `navigator.credentials.create()` / `get()` to be called directly from a user click. Older versions reject the call if you `await fetch(...)` first. To stay compatible, `app.js`:

- **Prefetches** passkey sign-in options on page load and add-device options when the signed-in view appears.
- **Splits sign-up into two steps** (Next → Verify biometrics), because sign-up options depend on the username and password.
- **Refreshes** prefetched options every 4 minutes and when the tab becomes visible again (the server-side session expires after 5 minutes idle).
- Uses a `busy` flag so a challenge is never replaced while a biometric prompt or verification is in progress.

### Allowing phone-based sign-in (QR code)

`Program.cs` sets `AuthenticatorAttachment = AuthenticatorAttachment.Platform`, which limits passkeys to the current device's built-in biometrics. Remove that line to let browsers offer **"Use a phone or tablet"** — the user scans a QR code and verifies with their phone's fingerprint. This helps on desktops without biometrics and on Linux.

---

## Configuration

`appsettings.json`:

```json
{
  "ConnectionStrings": {
    "Default": "Data Source=app.db"
  },
  "Fido2": {
    "ServerDomain": "localhost",
    "Origins": [ "https://localhost:5001" ]
  }
}
```

- `ServerDomain` (the Relying Party ID) must match your site's domain, e.g. `example.com`.
- `Origins` must exactly match the URL in the browser, e.g. `https://example.com`.
- WebAuthn **requires HTTPS** (`localhost` is the only exception).

### Switching to SQL Server

1. In the `.csproj`, replace `Microsoft.EntityFrameworkCore.Sqlite` with `Microsoft.EntityFrameworkCore.SqlServer`.
2. In `Program.cs`, change `UseSqlite(...)` to `UseSqlServer(...)`.
3. Update `ConnectionStrings:Default`.

---

## Notes on Fido2.AspNet 4.0

Version 4.0 changed the API from positional arguments to parameter objects. If you see *"No overload for method 'RequestNewCredential' takes 5 arguments"*, you are mixing 3.x-style calls with the 4.0 package.

```csharp
fido2.RequestNewCredential(new RequestNewCredentialParams { User = ..., ExcludeCredentials = ..., AuthenticatorSelection = ... });
await fido2.MakeNewCredentialAsync(new MakeNewCredentialParams { AttestationResponse = ..., OriginalOptions = ..., IsCredentialIdUniqueToUserCallback = ... }, ct);
fido2.GetAssertionOptions(new GetAssertionOptionsParams { AllowedCredentials = ..., UserVerification = ... });
await fido2.MakeAssertionAsync(new MakeAssertionParams { AssertionResponse = ..., OriginalOptions = ..., StoredPublicKey = ..., StoredSignatureCounter = ..., IsUserHandleOwnerOfCredentialIdCallback = ... }, ct);
```

Other 4.0 differences used in this sample:
- Verification failures **throw** `Fido2VerificationException` instead of returning a result with an error message.
- Registration returns `RegisteredPublicKeyCredential` (`Id`, `PublicKey`, `SignCount`).
- `AuthenticatorAssertionRawResponse.Id` is now a **string**; use `RawId` (`byte[]`) for database lookups.
- The client must send `clientExtensionResults` and `response.transports`.

Also note: EF Core cannot translate local function calls inside LINQ queries. Compute values such as the current user ID into a variable first:

```csharp
var userId = UserId(me);
var user = await db.Users.FirstAsync(u => u.Id == userId);
```

---

## Before Going to Production

- Replace `EnsureCreated()` with **EF Core Migrations**.
- Set `Fido2:ServerDomain` and `Fido2:Origins` to your production domain.
- With multiple servers, move session storage to a **distributed cache** (Redis or SQL Server).
- Add **lockout / rate limiting** for password sign-in.
- Keep the password (or another recovery method such as email verification) for account recovery when a device is lost or replaced.
- Test on at least Chrome, Edge, iPhone Safari, and Android Chrome.

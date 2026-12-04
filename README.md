# PasskeyAccountDemo for .Net / C# — 帳號密碼註冊時同步綁定生物識別

## 執行
```bash
dotnet dev-certs https --trust
dotnet run
```
用 Chrome 開 https://localhost:5001，資料庫檔 `app.db` 會自動建立。

## 註冊流程（帳號＋生物識別一起寫入 DB）
```
① POST /api/signup/options  {username, password}
     伺服器：檢查帳號、雜湊密碼 → 暫存 Session（尚未寫 DB）
② navigator.credentials.create()   ← Chrome 要求指紋/臉部/Windows Hello
③ POST /api/signup/verify   {attestation}
     伺服器：驗證生物識別 → Users + Passkeys 同一次 SaveChanges（同一交易）寫入
```
生物識別取消或失敗時，帳號不會被建立，不會留下沒有綁定的帳號。

## 登入
- 生物識別：免輸入帳號，Chrome 列出本機 Passkey
- 帳號密碼：在沒有生物識別的裝置上用

## 資料表
- `Users`：Username、PasswordHash、UserHandle
- `Passkeys`：CredentialId、PublicKey、SignCount、DeviceName（一個帳號可綁多台裝置）

SQL Server 版本見 `schema.sql`。要換成 SQL Server：
1. csproj 改用 `Microsoft.EntityFrameworkCore.SqlServer`
2. Program.cs 改 `UseSqlServer(...)`
3. 修改 `ConnectionStrings:Default`

## 上線前
- `EnsureCreated()` 改成 EF Core Migrations
- 改 `Fido2:ServerDomain` / `Fido2:Origins` 為正式網域
- 多台伺服器時，Session 改用 Redis 或 SQL 分散式快取
- 密碼登入加上失敗次數鎖定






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

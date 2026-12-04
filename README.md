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












PasskeyAccountDemo for .Net / C#  — Username/Password Sign-up with Biometric (Passkey) Binding

An ASP.NET Core 8 sample showing how to create an account with a username and password and bind a biometric credential (passkey) in the same step, storing both in a database. After sign-up, users can sign in with Windows Hello, Touch ID / Face ID, or an Android fingerprint instead of typing a password.

Built with:

ASP.NET Core 8 (Minimal APIs, cookie authentication, session)
Fido2.AspNet 4.0.0 for WebAuthn server-side verification
EF Core + SQLite (easily switched to SQL Server)
Vanilla JavaScript front end (no framework)

Sign-in Options
Biometric (passkey) — usernameless. The browser lists passkeys available on the device.
Username + password — fallback for devices without biometrics, or a new device that hasn't been bound yet.

After signing in with a password on a new device, click Bind biometrics on this device to add a passkey for it. Each bound device appears as a separate row in the Passkeys table.

Browser Compatibility

The code is the same for every browser — all modern browsers implement the WebAuthn standard. Differences are in where passkeys are stored:

Browser	Biometric prompt	Passkeys stored in
Chrome	Windows Hello / Touch ID / Android fingerprint	Google Password Manager
Edge	Windows Hello / Touch ID	Microsoft Password Manager (Edge 142+)
Safari	Touch ID / Face ID	iCloud Keychain
Firefox	OS-provided (Windows Hello / Touch ID)	OS / platform

Notes:

Passkeys do not sync across ecosystems. A passkey created in Chrome may not be visible in Edge or Safari. The user signs in with their password once, then binds the new browser/device.
On iOS, every browser uses WebKit, so the biometric prompt is always the system Face ID / Touch ID sheet.
iCloud Keychain passkeys always report a sign count of 0. The Fido2 library accepts this; do not add your own "counter must increase" check.
In-app browsers (LINE, Facebook, Instagram) often do not support WebAuthn. Consider detecting them and asking the user to open the page in their default browser.
Safari user-gesture requirement

Safari requires navigator.credentials.create() / get() to be called directly from a user click. Older versions reject the call if you await fetch(...) first. To stay compatible, app.js:

Prefetches passkey sign-in options on page load and add-device options when the signed-in view appears.
Splits sign-up into two steps (Next → Verify biometrics), because sign-up options depend on the username and password.
Refreshes prefetched options every 4 minutes and when the tab becomes visible again (the server-side session expires after 5 minutes idle).
Uses a busy flag so a challenge is never replaced while a biometric prompt or verification is in progress.
Allowing phone-based sign-in (QR code)

Program.cs sets AuthenticatorAttachment = AuthenticatorAttachment.Platform, which limits passkeys to the current device's built-in biometrics. Remove that line to let browsers offer "Use a phone or tablet" — the user scans a QR code and verifies with their phone's fingerprint. This helps on desktops without biometrics and on Linux.

Before Going to Production
Replace EnsureCreated() with EF Core Migrations.
Set Fido2:ServerDomain and Fido2:Origins to your production domain.
With multiple servers, move session storage to a distributed cache (Redis or SQL Server).
Add lockout / rate limiting for password sign-in.
Keep the password (or another recovery method such as email verification) for account recovery when a device is lost or replaced.
Test on at least Chrome, Edge, iPhone Safari, and Android Chrome.

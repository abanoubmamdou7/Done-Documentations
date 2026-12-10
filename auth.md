# Authentication, Sessions & Refresh Tokens — API Contract

> **Source of truth:** the DoneBuddy NestJS API (`Doneshops/donebuddy-nest`), production `https://done.gloryfitclub.com`.
> Last updated **2026-12-10**. Replaces the older "FCM Token Integration" page.
>
> Production runs with **`ACCESS_TOKEN_TTL=1h`** (access tokens expire after one hour) and
> **`SOCKET_REQUIRE_AUTH=true`** (the socket needs the access token). Socket contract: [socket.md](./socket.md).
> 2FA endpoints: [auth-2fa-totp.md](./auth-2fa-totp.md).

## 📋 Table of Contents

1. [Tokens at a glance](#1-tokens-at-a-glance)
2. [Login / 2FA verify / Signup responses](#2-login--2fa-verify--signup-responses)
3. [POST /api/auth/refresh](#3-post-apiauthrefresh)
4. [Error contract](#4-error-contract)
5. [Logout & session revocation](#5-logout--session-revocation)
6. [Change password](#6-change-password)
7. [Delete account](#7-delete-account)
8. [FCM token ownership](#8-fcm-token-ownership)
9. [Client checklist](#9-client-checklist)

---

## 1. Tokens at a glance

| | Access token | Refresh token |
|---|---|---|
| Field in responses | `data.token` | `data.refreshToken` |
| Format | JWT `{ id, role, sid, iat, exp }` | opaque random string (server stores only its hash) |
| Sent as | `Authorization: Bearer <token>` on every API call; `auth: { token }` on the socket | body of `POST /api/auth/refresh` only |
| Lifetime | **1 hour** (`accessTokenExpiresAt`) | **60 days sliding** from the last refresh (`refreshTokenExpiresAt`), never more than **180 days** after login |
| Rotation | new one on every refresh | **every refresh returns a new one and the old one stops working at once** |
| Storage | memory / secure storage | **Keychain / Keystore** (shown once) |

`sessionId` (= the JWT `sid`) identifies the device session; it stays the same across refreshes.

---

## 2. Login / 2FA verify / Signup responses

All of them return the same token fields inside `data`:

```json
{
  "token": "<access JWT>",
  "refreshToken": "<opaque>",
  "accessTokenExpiresAt": "2026-12-09T13:00:00.000Z",
  "refreshTokenExpiresAt": "2027-02-07T12:00:00.000Z",
  "sessionId": "<uuid>"
}
```

### POST /api/auth/login

Request (send the device fields: they identify the session and protect refresh):

```json
{
  "emailOrUsername": "jane",
  "password": "…",
  "deviceId": "ios-<stable uuid>",
  "deviceName": "iPhone 15",
  "platform": "ios",
  "fcmToken": "<optional>"
}
```

**2FA enabled (every production account):** no tokens yet:

```json
{ "message": "2FA required. Use the tempToken to complete login via /api/auth/2fa/verify",
  "data": { "requires2fa": true, "tempToken": "<5-minute JWT>" } }
```

**2FA not enabled yet** (`mustEnable2fa: true` → the app must run the 2FA setup before other endpoints work):

```json
{
  "message": "Login successful",
  "data": {
    "token": "…", "mustEnable2fa": true,
    "profile": { "id": "<uuid>", "displayName": "Jane", "role": "USER", "phone": "…", "avatarUrl": null, "customizedPreference": false },
    "user": { "id": "<uuid>", "email": "jane@example.com", "username": "jane" },
    "refreshToken": "…", "accessTokenExpiresAt": "…", "refreshTokenExpiresAt": "…", "sessionId": "…"
  }
}
```

### POST /api/auth/2fa/verify

```json
{ "tempToken": "<from login>", "totpCode": "123456" }
```
or `{ "tempToken": "…", "backupCode": "ABCD-1234" }`.

```json
{
  "message": "2FA verified. Login successful",
  "data": {
    "token": "…",
    "profile": { "id": "…", "displayName": "…", "role": "USER", "phone": "…", "avatarUrl": null, "customizedPreference": true },
    "user": { "id": "…", "email": "…", "username": "…" },
    "refreshToken": "…", "accessTokenExpiresAt": "…", "refreshTokenExpiresAt": "…", "sessionId": "…"
  }
}
```

The device fields given at `/login` are kept in the `tempToken` and used for the session (they win over the ones sent
to `/2fa/verify`). `/2fa/verify` also accepts them, for clients that did not send them at login. Header
`X-Backup-Codes-Remaining` appears when a backup code was used and 2 or fewer remain.

### Signup

`POST /api/auth/signup/user/step3` (`"Account created successfully"`) and `POST /api/auth/signup/seller`
(`"Seller signed up successfully"`) return the same `data` as login without 2FA (`mustEnable2fa: true`).

### Device fields (every endpoint that creates a session)

`/login`, `/2fa/verify`, `/signup/user/step3`, `/signup/seller` accept, all optional:

```json
{ "deviceId": "ios-<stable uuid>", "deviceName": "iPhone 15", "platform": "ios", "fcmToken": "…" }
```

or the headers `X-Device-Id`, `X-Platform`, `X-Device-Name` (the body wins). Send the same `deviceId` on every one of
them and on every refresh. Refresh never fails because a `deviceId` is missing; the `deviceId` only matters when a
refresh is **retried** (section 3: recovery / theft detection). A session created without one gets it from the first
refresh that sends it.

---

## 3. POST /api/auth/refresh

**No `Authorization` header.** Only the refresh token in the body (works even when the access token has expired).

```http
POST /api/auth/refresh
Content-Type: application/json

{ "refreshToken": "<stored refresh token>", "deviceId": "ios-<same stable uuid as login>", "platform": "ios", "fcmToken": "<optional>" }
```

`200`:

```json
{
  "message": "Token refreshed successfully",
  "data": {
    "token": "<new access JWT>",
    "refreshToken": "<NEW refresh token>",
    "accessTokenExpiresAt": "…",
    "refreshTokenExpiresAt": "…",
    "sessionId": "<same as before>"
  }
}
```

**Rotation:** every successful refresh invalidates the refresh token you sent. Replace **both** stored tokens
atomically before using them.

**Same device:** always send the same `deviceId`. A normal refresh does not compare the device at all; only a
**retry** of a token that was already rotated is checked. Then the `deviceId` decides (a changed User-Agent, e.g. a
Flutter/Dart update, does not matter). Only a session that has no `deviceId` falls back to comparing the User-Agent.

**Lost response (network drop) — recovery:** if the refresh succeeded on the server but the response never arrived,
retry with the token you still have, from the same device, within **120 seconds**. As long as the token the server
issued in the lost response was never used, the server rotates again and returns a fresh pair (`200`). After
120 seconds, or from another device, the old token counts as stolen: the whole session is revoked (`SESSION_REVOKED`).

**Parallel refresh:** do not run two refreshes at once (single-flight / mutex). If it still happens and the replacement
was already used, the second gets `401 REFRESH_TOKEN_ROTATED`: re-read the stored refresh token; if it changed,
retry once with it, otherwise go to login.

Rate limit: 10 refreshes per refresh token per minute (`429` with `retryAfter` seconds).

### Refresh errors

| Status | `code` | Meaning | Client action |
|---|---|---|---|
| 401 | `REFRESH_TOKEN_INVALID` | unknown / malformed token | login |
| 401 | `REFRESH_TOKEN_EXPIRED` | idle > 60 days or session older than 180 days | login |
| 401 | `REFRESH_TOKEN_ROTATED` | already used by a parallel refresh | re-read stored token, retry once, else login |
| 401 | `SESSION_REVOKED` | logged out / password changed / reuse detected | login |
| 401 | `ACCOUNT_NOT_FOUND` | account deleted | login |
| 403 | `ACCOUNT_INACTIVE` / `ACCOUNT_DEACTIVATED` / `ACCOUNT_BLOCKED` | account disabled by admin | show message, login |
| 422 | — | `refreshToken` missing | bug in the app |
| 429 | — | too many refreshes | wait `retryAfter` |

---

## 4. Error contract

Every error has the same body; auth errors add a stable `code`. `message` is translated with the `language: ar` header —
**switch on `code`, never on `message`.**

```json
{ "message": "Authorization is required", "status_code": 401, "code": "AUTH_TOKEN_MISSING" }
```

Token errors are checked by the route guard **before any business logic or database write**: a request that fails
with `ACCESS_TOKEN_EXPIRED` changed nothing and can be retried safely after the refresh.

### Access token (any protected endpoint)

| Status | `code` | Meaning | Client action |
|---|---|---|---|
| 401 | `AUTH_TOKEN_MISSING` | no `Authorization` header | login |
| 401 | `ACCESS_TOKEN_INVALID` | malformed token / bad signature | login |
| 401 | `ACCESS_TOKEN_EXPIRED` | token expired (also tokens issued before expiry was enabled) | **refresh once, retry the request** |
| 401 | `SESSION_REVOKED` | logout, logout-all, password change / reset, 2FA change, reuse detected | login |
| 401 | `ACCOUNT_NOT_FOUND` | account deleted | login |
| 403 | `FORBIDDEN` | wrong role for this endpoint | show error (not a logout) |
| 403 | `ACCOUNT_INACTIVE` / `ACCOUNT_DEACTIVATED` / `ACCOUNT_BLOCKED` | account disabled by admin | show message, login |
| 403 | `TWO_FA_SETUP_REQUIRED` | 2FA not enabled yet | open 2FA setup |

### Password and 2FA errors (not session problems)

| Endpoint | Status | `code` |
|---|---|---|
| `POST /api/auth/change-password` wrong current password | **400** | `INCORRECT_CURRENT_PASSWORD` |
| `DELETE /api/auth/account` wrong password | **400** | `INCORRECT_PASSWORD` |
| `POST /api/auth/2fa/verify` wrong code | 400 | `INVALID_TOTP_CODE` |
| `POST /api/auth/2fa/verify` wrong backup code | 400 | `INVALID_BACKUP_CODE` |
| `POST /api/auth/2fa/verify` tempToken expired (> 5 min) | 401 | `TWO_FA_SESSION_EXPIRED` → login again |
| `POST /api/auth/2fa/enable` wrong code | 400 | `INVALID_TOTP_CODE` |

A wrong password is never a 401, so the app can treat every 401 as a session problem. There is **no "disable 2FA"
endpoint** in the current API.

Other shapes: `422` validation (`errors` per field), `429` rate limit (`retryAfter`).

---

## 5. Logout & session revocation

| Endpoint | Effect |
|---|---|
| `POST /api/auth/logout` `{ "fcmToken": "<this device, optional>" }` | **This device only:** revokes its session → its access token (`401 SESSION_REVOKED`), refresh token and open socket die at once; removes the given FCM token, or (none given) the FCM token linked to this session at login / refresh. Other devices keep their sessions and push. **Accepts an expired access token** (signature and live session still checked), so no refresh is needed before logout. |
| `POST /api/auth/logout-all` | **All devices:** every session revoked, every access/refresh token dead, sockets closed, all FCM tokens removed. |
| `GET /api/auth/sessions` | list of active device sessions (`current: true` marks this one) |
| `DELETE /api/auth/sessions/:id` | log out one device by its `sessionId` (+ its linked FCM token); works for the current one too |

No FCM token on the device (Firebase unavailable)? Call logout without `fcmToken`: only this device's session and
its linked token are removed. (Only very old tokens without a session id still remove the push tokens of all devices.)
If the session is already revoked, logout returns `401 SESSION_REVOKED`: clear tokens locally anyway.

Other revocations:
- **Password change:** every other device is logged out; this device gets a new `data.token` (see 6).
- **Password reset (forgot password):** all devices logged out.
- **Enabling 2FA (`POST /api/auth/2fa/enable`):** other devices are logged out. **This device keeps its access and
  refresh tokens** (no new tokens are returned; the response has the backup codes).
- **Delete account:** all sessions revoked (see 7).

---

## 6. Change password

```http
POST /api/auth/change-password
Authorization: Bearer <token>

{ "currentPassword": "…", "newPassword": "…" }
```

`200`:

```json
{ "success": true, "message": "Password changed successfully",
  "data": { "token": "<new access JWT>", "accessTokenExpiresAt": "…", "sessionId": "<same>" } }
```

Replace the stored access token with `data.token` (the previous one stops working). The refresh token is unchanged.
Errors: `400 INCORRECT_CURRENT_PASSWORD`, `400` "New password must be different from current password", `422` validation.

---

## 7. Delete account

```http
DELETE /api/auth/account
Authorization: Bearer <token>        (2FA must be enabled)

{ "password": "<current password>" }
```

| Status | Body |
|---|---|
| **200** | `{ "message": "Account deleted successfully" }` |
| 400 | `{ "message": "Incorrect password", "status_code": 400, "code": "INCORRECT_PASSWORD" }` |
| 422 | `{ "message": "Validation Error", "status_code": 422, "errors": { "password": "Password is required to confirm account deletion" } }` |
| 401 / 403 | token / account errors (section 4) |
| 404 | `User not found` |

Effect: all sessions and refresh tokens revoked, open sockets closed (`auth_error SESSION_REVOKED`), account and profile
deleted, **all FCM tokens deleted** (no more push), any old token → `401 ACCOUNT_NOT_FOUND`.
After `200`: clear tokens, close the socket, go to login (no need to call unregister-token).

---

## 8. FCM token ownership

```http
POST   /api/notifications/register-token     { "fcmToken": "…", "deviceId": "…", "platform": "ios|android" }
DELETE /api/notifications/unregister-token   { "fcmToken": "…" }     → 404 if not registered to this account
```

- An FCM token belongs to **one account at a time**. Registering a token that another account had **moves** it to the
  new account (it is never shared).
- User A logs out, user B logs in on the same phone: A's logout removes the token; B's login/registration takes it.
  A no longer receives anything on that phone.
- Late requests: A's late unregister after B registered does nothing (it only deletes A's rows). A's late register
  after logout is refused (`401 SESSION_REVOKED`, A's session is gone).
- The `fcmToken` sent at login is linked to that session; revoking the session removes it.
- Push on/off for the whole account: `GET/PATCH /api/profile/settings` ([profiles.md](./profiles.md#11-profile-settings-notifications)).
  Turning push off keeps the tokens registered.

---

## 9. Client checklist

1. Store `refreshToken` in Keychain / Keystore; keep `token` + `accessTokenExpiresAt`.
2. Send the same `deviceId` on login and every refresh.
3. On `401 ACCESS_TOKEN_EXPIRED`: one refresh (mutex), replace both tokens, retry the original request once.
4. On a refresh network error: retry the refresh with the same token within 120 s.
5. On `SESSION_REVOKED`, `REFRESH_TOKEN_EXPIRED`, `REFRESH_TOKEN_INVALID`, `AUTH_TOKEN_MISSING`, `ACCESS_TOKEN_INVALID`,
   `ACCOUNT_NOT_FOUND`: clear tokens, close the socket, go to login.
6. After every refresh: reconnect the socket with the new token ([socket.md](./socket.md)).
7. Logout: `POST /api/auth/logout { fcmToken? }` (an expired access token is fine), then clear tokens whatever the result.
8. Send `deviceId` / `platform` (body or `X-Device-*` headers) on login, signup step 3, seller signup and 2FA verify.

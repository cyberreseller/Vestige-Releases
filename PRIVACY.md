# Privacy & Data Handling Guide

Vestige Personal 0.30.0 is designed so that **your email analysis and account list stay on your Windows PC**. Vestige has no backend server, no telemetry, no analytics, and no cloud sync.

---

## 1. What Data Vestige Reads

### Offline MBOX Mode (Zero Network Access)
- Reads headers incrementally from user-selected `.mbox` files on a local internal drive.
- Message bodies and attachments are skipped and never stored or transmitted.
- Makes **zero** outbound network requests.

### Optional Gmail Mode (Only If You Explicitly Sign In)
- Requests Google's `gmail.readonly` scope because Gmail's API requires it for search queries. On Google's consent screen this appears as read-only permission to view messages and settings. Vestige **cannot** send, modify, label, or delete mail.
- Requests **metadata only** (`format=METADATA`): message labels and **11 headers**:
  1. `From`
  2. `Subject`
  3. `Date`
  4. `Message-ID` (kept in RAM only to open a message in Gmail; never saved to disk)
  5. `List-Unsubscribe`
  6. `List-Unsubscribe-Post`
  7. `DKIM-Signature`
  8. `Authentication-Results`
  9. `Auto-Submitted`
  10. `List-ID`
  11. `Precedence`
- Message bodies and attachments are never requested.
- When repeat-scan caching is enabled, Vestige reads your Gmail profile email address (hashed locally with SHA-256 to isolate per-mailbox cache files) and Gmail `historyId` to refresh changes faster.

---

## 2. What Leaves Your PC (and When)

| Action | Network Contact | What the Remote Party Sees |
| --- | --- | --- |
| Offline MBOX scan & vault management | **None** | Nothing |
| Optional Gmail sign-in & scan | Google OAuth (`accounts.google.com`, `oauth2.googleapis.com`) & Gmail API (`gmail.googleapis.com`) | Your Google OAuth sign-in and metadata API requests |
| Confirmed RFC 8058 one-click unsubscribe | **Directly** to the displayed sender HTTPS endpoint (`POST List-Unsubscribe=One-Click`) | Your IP address and the list-specific unsubscribe URL/token from the email header |
| Clicking external help / Gmail / browser unsubscribe links | Opens in your default Windows browser | Your default browser handles cookies, history, and network requests |

---

## 3. Complete Local Storage Inventory

All local application data is stored under:

```text
%LOCALAPPDATA%\Vestige\Personal-Rust\
```

| Path | Created When | Encryption | Contents & Retention |
| --- | --- | --- | --- |
| `vault.bin` | You click **Save on this PC** and set a passphrase | `VSTG\x02` (16-byte salt + PBKDF2-HMAC-SHA256 600k + DPAPI `CurrentUser`) | Confirmed account labels & user-entered paths (max 256 KiB). **Never** stores subjects, dates, or OAuth tokens. |
| `ui-prefs.json` | You change language or light/dark theme | Plain non-sensitive JSON (max 512 bytes) | Stores only `"lang"` (`"en"` / `"uk"`) and `"theme"` (`"light"` / `"dark"`). Contains zero account, email, or credential data. |
| `google-client.bin` | You import a custom Google Desktop JSON | Windows DPAPI `CurrentUser` | Custom OAuth desktop client configuration (never silently falls back to legacy 0.28 `Personal\google-client.bin`). |
| `google-refresh.bin` | You choose **Remember on this PC** for Gmail sign-in | Windows DPAPI `CurrentUser` | OAuth refresh token for automatic re-authentication. |
| `gmail-scan.bin` | Legacy single-file scan metadata (if present) | Windows DPAPI `CurrentUser` | Encrypted repeat-scan state. |
| `gmail-cache\<sha256>.bin` | You enable **Save results for faster scans** during Gmail scan | Windows DPAPI `CurrentUser` | Encrypted per-mailbox scan clues & history ID (up to 16 mailboxes Г— 4 MiB). No raw subjects or bodies. |
| `gmail-deep\<sha256>.bin` | You enable **Save encrypted progress on this PC** in Exhaustive Gmail mode | Windows DPAPI `CurrentUser` | Encrypted resumable scan checkpoint (up to 16 mailboxes Г— 16 MiB). |
| `unsubscribe-history.v1.dpapi` | You confirm one-click unsubscribe actions | Windows DPAPI `CurrentUser` | Local record of accepted unsubscribe requests per mailbox (HMAC-keyed). |
| `web-<pid>\` | Every app launch | Temporary InPrivate WebView2 data | Automatically deleted on exit; stale folders from abrupt termination are swept on next startup. |
| `app.lock` | Every app launch | Empty single-instance lock file | Prevents concurrent writes to the same profile. |

> **Shared PC warning:** DPAPI `CurrentUser` files (everything except `vault.bin`, which additionally requires your passphrase) can be decrypted by other programs running under the same unlocked Windows user account. On a shared computer, use **No, just this scan** and keep scan caching disabled.

---

## 4. How to Delete Local Data & Revoke Access

1. **In Vestige UI:**
   - **Vault:** Click the bottom-left vault status button в†’ **Delete saved copy** в†’ **Delete permanently**.
   - **Gmail sign-in:** Open **Settings в†’ Gmail в†’ Disconnect Gmail** (deletes local refresh token and clears RAM session).
   - **Gmail scan cache / progress:** Open **Settings в†’ Gmail в†’ Delete saved scan**.
   - **Custom Google JSON:** Open **Settings в†’ Gmail в†’ Manage Google setup в†’ Forget setup**.
   - **Unsubscribe history:** Open **Settings в†’ Vault & history в†’ Clear unsubscribe history** (clears history for the last scanned mailbox without resubscribing you).
2. **Revoke Google Account permission (recommended when disconnecting Gmail):**
   - Local disconnect deletes tokens on this PC; to also revoke Google's server-side authorization grant, visit **Google Account в†’ Security в†’ Your connections to third-party apps & services** (`https://myaccount.google.com/connections`) and remove access for the app.
3. **Full local wipe:**
   - Close Vestige completely and delete the entire `%LOCALAPPDATA%\Vestige\Personal-Rust\` folder.
   - Note: Deleting Vestige data does not delete your original `.mbox` export files, Windows File Explorer recent-file history, or any real online accounts.
---

## 5. Google API Services User Data Policy (Limited Use)

Vestige Personal's use and transfer to any other app of information received from Google APIs will adhere to the [Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy), including the Limited Use requirements.

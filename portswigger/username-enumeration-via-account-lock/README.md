# 🔒 Username Enumeration via Account Lock

**PortSwigger** · Authentication · Practitioner
**Tool:** Burp Suite · **Date:** Dec 13, 2026 · **Status:** solved

> **TL;DR**
> - User: `al`
> - Password: `iloveyou`
> - Method: list repeated 5x + brute force with a 61s delay
>
> ⚠️ **Rotating credentials:** user and password change on every instance.

**Keywords:** `account lockout` · `username enumeration` · `brute force` · `Burp Resource pool`

---

## 🎯 Problem

- Real account + repeated wrong passwords: 1-minute lock
- Lock message: `You have made too many incorrect login attempts...`
- Nonexistent user: only `Invalid username or password.`
- **Signal:** if it locks, it exists

```text
candidate × 5 attempts
├─ lock message → account exists
└─ generic error → no signal
```

---

## 1. User

- Candidate list, each name 5x
- 1 attempt per name: no difference in the responses
- Result: `al` returned the lock message ✅

---

## 2. Password

### First attempt

- Brute force with no delay
- Result: all HTTP 200
- Working hypothesis at the time: during the lock, later attempts weren't being tested

### Method used

- Burp Intruder + Resource pool
- Delay: `61,000 ms` between requests
- Why: test each password outside the lock window
- Result: `iloveyou` ✅
- Manual login: lab solved

> **Downside:** 99 candidates × 61s = up to ~1h40 of waiting.

---

## 🔍 Later check

- Delay: unnecessary
- Official solution's method: Sniper with no delay + Grep - Extract on the error message
- Correct password: response with neither error message
- 1-minute wait: only at the end, before the manual login

```text
generic error → wrong password
lock message  → wrong password
no message    → correct password
```

---

## ⚠️ Error

- I only looked at the status: all 200
- I didn't compare the response bodies
- A hypothesis testable in 1 minute became 61s per request

---

## 🛡️ Fix

- Same response for real and nonexistent accounts
- Rate limit / CAPTCHA with no specific lock message
- MFA

---

## References

- [Lab — PortSwigger](https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-account-lock)
- [Authentication — PortSwigger](https://portswigger.net/web-security/authentication)
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)

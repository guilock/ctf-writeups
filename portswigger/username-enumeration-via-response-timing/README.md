# ⏱️ Username Enumeration via Response Timing

**PortSwigger** · Authentication · Apprentice
**Tool:** Burp Suite · **Date:** Dec 13, 2026 · **Status:** solved

> **TL;DR**
> - User: `alpha`
> - Password: `klaster`
> - Method: ~800-character password + response-time comparison
>
> ⚠️ **Rotating credentials:** user and password change on every instance.

**Keywords:** `timing side channel` · `username enumeration` · `X-Forwarded-For` · `Burp Intruder Pitchfork`

---

## 🎯 Problem

- Nonexistent user: rejected right away, no hash check
- Real user: hash check runs
- Long password: slow check
- **Signal:** seconds vs. milliseconds

```text
candidate + ~800-character password
├─ slow response → account exists
└─ fast response → no signal
```

- IP block after repeated failures
- Lab bypass: the server trusts `X-Forwarded-For`
- Header changed on every attempt: each request looks like a new IP

---

## 1. User

- Login captured in Burp Proxy → Intruder
- Attack: **Pitchfork**

```http
POST /login HTTP/2
Host: <instance>.web-security-academy.net
X-Forwarded-For: §1§
Content-Type: application/x-www-form-urlencoded

username=§user§&password=aaaa…(~800 characters)
```

| Position | Payload | Setting |
|---|---|---|
| `X-Forwarded-For` | Numbers | 1–100 |
| `username` | Simple list | 100 candidates |
| `password` | fixed | ~800 repeated characters |

- Sort: *Response completed*
- Result: `alpha` alone at the top, in the seconds range ✅

---

## 2. Password

- `username=alpha` fixed
- Password payload: the lab's 99 candidates
- Pitchfork with `X-Forwarded-For` varying
- Signal: status **302** among the 200s
- Result: `klaster` ✅
- Manual login: lab solved

---

## ⚠️ Errors

- **Header:** `X-Forward-For`, missing the "ed" → server ignored it → real IP blocked → every response became the block page
- **Expired instance:** new credentials on every instance; enumeration on one instance and brute force on another = the whole list against a user that doesn't exist there
- **Target ≠ Host:** attack sent to the wrong instance
- **Pitchfork:** stops at the shortest list; 101 passwords × 100 numbers = 100 requests
- **Sorting:** ascending status hides the 302 at the end of the table

---

## 🛡️ Fix

- Dummy hash for nonexistent users too: constant time
- `X-Forwarded-For` only behind a trusted reverse proxy
- Rate limit per account, not just per IP
- CAPTCHA after repeated failures · MFA

---

## References

- [Lab — PortSwigger](https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-response-timing)
- [Authentication — PortSwigger](https://portswigger.net/web-security/authentication)
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)

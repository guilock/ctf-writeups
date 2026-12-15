# 🐾 Petshop Pro — Hacker101 CTF

**Hacker101 (HackerOne)** · Easy · Web · **Flags:** 3/3
**Tools:** Burp Suite · gobuster · Hydra · ffuf · **Date:** Dec 11, 2026

> **TL;DR**
> 1. Client-set price, no validation → flag 1
> 2. Admin login with a different error per user + weak password → flag 2
> 3. Product name with no HTML escaping → stored XSS → flag 3
>
> ⚠️ **Flags are per instance:** values redacted.

**Keywords:** `price manipulation` · `username enumeration` · `brute force` · `stored XSS`

---

## 🎯 Flag 1 — Price

- Checkout: `POST /checkout`, `cart` array with each item's name and price
- **Problem:** price set by the client
- Burp Repeater: one item's price changed to a negative value
- Result: negative total, flag in the response ✅

> **Fix:** price looked up in the database by product ID; total ≤ 0 rejected.

---

## 🎯 Flag 2 — Admin login

### Surface

```bash
gobuster dir -u https://<instance>.ctf.hacker101.com/ -w /usr/share/dirb/wordlists/small.txt -t 50
```

- Result: admin login page, no link to it in the store

### Enumeration

- Nonexistent user: `Invalid username`
- Real user, wrong password: `Invalid password`
- **Signal:** different messages give away the valid user

### ⚠️ Error: false positive in Hydra

- Hydra with a SecLists name list: "user found" in seconds
- Manual test: false positive; reran with fewer threads
- **Cause:** thread = simultaneous attempt. Under load, the instance answers **503** (9787 bytes) instead of the normal error (**200**, 378 bytes)
- Hydra filters by failure text: a 503 response without the text = marked as success

### ffuf

```bash
ffuf -w /usr/share/seclists/Usernames/Names/names.txt -u https://<instance>/login -X POST -d "username=FUZZ&password=anypassword" -H "Content-Type: application/x-www-form-urlencoded" -fr "Invalid username" -t 10
```

- User: `kimmie` ✅ (confirmed manually)

```bash
ffuf -w /usr/share/wordlists/rockyou.txt -u https://<instance>/login -X POST -d "username=kimmie&password=FUZZ" -H "Content-Type: application/x-www-form-urlencoded" -t 10 -fs 378 -fc 503
```

- Password: `kelly` ✅
- Manual login: flag 2 in the admin panel

> **Downside:** every filtered 503 = a password never tested. No result in the fast run means rerunning with 5–10 threads.
>
> **Fix:** single generic error, rate limit/lockout, MFA, strong password.

---

## 🎯 Flag 3 — Stored XSS

- Logged in as admin: product editing unlocked
- Item name changed to:

```html
<script>alert(1)</script>
```

- Home page: script executed
- Cart: flag in the item name ✅
- **Impact:** payload stored on the server, executed for every visitor

> **Fix:** HTML escaping on output + session cookie with `HttpOnly`.

---

## ⚠️ Dead ends

- **IDOR:** swapping identifiers in the URL — no result
- **Reflected XSS in the `name` field of `cart`:** only 200s and 500s, no useful reflection; the 500s were the instance under load
- **`/checkout` in the browser:** 405 — the endpoint only accepts POST

---

## What this changed in how I work

- Map before fuzzing: unique marker first, payload later
- 500/503: check status + size before concluding it's a filter
- Tool finding: confirm manually
- High thread count against a weak target: false positives + coverage holes
- Price, permission and identity: never set by the client

---

## References

- [XSS — PortSwigger](https://portswigger.net/web-security/cross-site-scripting)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
- [SecLists](https://github.com/danielmiessler/SecLists)

![ctf-writeups — CTF writeups · Hacker101 and bug bounty](banner-ctf-writeups.png)

# 📝 CTF Writeups

Case notes from authorized labs and CTFs: the problem I faced, what I checked, what I did, and what the evidence showed. Records of my own work — not tutorials.

🚩 Flags redacted · 🧪 Lab/CTF environments only

---

## Hacker101 CTF

### [🐾 Petshop Pro](hacker101/petshop-pro/) — Easy · 3/3 flags

`price manipulation` · `username enumeration` · `stored XSS`

> Client-set price, admin login with a different error per user, and a product name with no HTML escaping.

---

## PortSwigger Academy

### [⏱️ Username enumeration via response timing](portswigger/username-enumeration-via-response-timing/) — Authentication · Apprentice

`timing side channel` · `X-Forwarded-For` · `Burp Intruder Pitchfork`

> A ~800-character password separates the valid user by response time; the candidate list hands over the password.

### [🔒 Username enumeration via account lock](portswigger/username-enumeration-via-account-lock/) — Authentication · Practitioner

`account lockout` · `username enumeration` · `Burp Resource pool`

> Only a real account locks. I solved it with a 61s delay between requests; later check: the delay was unnecessary, the signal was in the response body.

---

## Format

- **TL;DR:** result and method in a few lines
- **Problem / Signal:** the flaw and what gives it away
- **Steps:** commands and settings used
- **Error:** what got in the way, with the cause
- **Fix:** server-side correction
- Emoji only in titles and key points

---

> ⚠️ Testing only in labs/CTFs, with authorization.

---

See more on [my profile](https://github.com/guilock) · [network-labs](https://github.com/guilock/network-labs) · [TryHackMe](https://tryhackme.com/p/ahorsewhithnoname)

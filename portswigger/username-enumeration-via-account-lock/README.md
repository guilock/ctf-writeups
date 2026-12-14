# 🔒 Username Enumeration via Account Lock

**PortSwigger** · Authentication · Practitioner  
**Ferramenta:** Burp Suite · **Data:** 13/12/2026 · **Status:** concluído

> **TL;DR**
> - Usuário: `al`
> - Senha: `iloveyou`
> - Método: lista repetida 5x + brute force com delay de 61s
>
> ⚠️ **Credenciais rotativas:** usuário e senha mudam a cada instância.

**Keywords:** `account lockout` · `username enumeration` · `brute force` · `Burp Resource pool`

---

## 🎯 Problema

- Conta real + senhas erradas seguidas: trava de 1 min
- Mensagem da trava: `You have made too many incorrect login attempts...`
- Usuário inexistente: só `Invalid username or password.`
- **Sinal:** quem trava, existe

```text
candidato × 5 tentativas
├─ mensagem de trava → conta existe
└─ erro genérico     → nenhum sinal
```

---

## 1. Usuário

- Lista de candidatos, cada nome 5x
- 1 tentativa por nome: sem diferença nas respostas
- Resultado: `al` retornou a mensagem de trava ✅

---

## 2. Senha

### Primeira tentativa

- Brute force sem delay
- Resultado: tudo HTTP 200
- Hipótese na hora: durante a trava, as tentativas seguintes não eram testadas

### Método usado

- Burp Intruder + Resource pool
- Delay: `61.000 ms` entre requisições
- Motivo: testar cada senha fora da janela de trava
- Resultado: `iloveyou` ✅
- Login manual: lab concluído

> **Contra:** 99 candidatas × 61s = até ~1h40 de espera.

---

## 🔍 Checagem posterior

- Delay: desnecessário
- Método da solução oficial: Sniper sem delay + Grep - Extract na mensagem de erro
- Senha certa: resposta sem nenhuma das duas mensagens de erro
- Espera de 1 min: só no fim, antes do login manual

```text
erro genérico     → senha errada
mensagem de trava → senha errada
nenhuma mensagem  → senha certa
```

---

## ⚠️ Erro

- Olhei só o status: tudo 200
- Faltou comparar o corpo das respostas
- Hipótese testável em 1 min virou 61s por requisição

---

## 🛡️ Correção

- Mesma resposta para conta real e inexistente
- Rate limit / CAPTCHA sem mensagem específica de trava
- MFA

---

## Referências

- [Lab — PortSwigger](https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-account-lock)
- [Authentication — PortSwigger](https://portswigger.net/web-security/authentication)
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)

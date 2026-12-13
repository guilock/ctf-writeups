# ⏱️ Username Enumeration via Response Timing

**PortSwigger Academy** · Authentication — Password-based login · Nível: Apprentice
🛠️ Burp Suite (Proxy + Intruder) · 📅 13/12/2026

---

> **TL;DR**
> A resposta de login é idêntica para "usuário não existe" e "senha errada" — mas o **tempo** de resposta não é.
> Enviei uma senha de ~800 caracteres para cada usuário da lista: o válido demora **segundos** (o servidor roda o hash), os demais respondem em **milissegundos**.
> Com o usuário descoberto, brute force na lista de senhas até o **302**. Credencial final: `alpha` / `klaster` ✅
>
> ⚠️ **Credenciais rotativas:** cada instância do lab **sorteia um usuário e uma senha novos** da lista de candidatos. Os valores deste writeup foram os da minha instância — **não adianta copiar e colar**; na tua instância serão outros. O que se aproveita é o **método**.

---

## 🧠 O conceito

- ❌ Usuário **inexistente** → servidor rejeita na hora, sem verificar hash
- ✅ Usuário **existente** → servidor executa a verificação do hash — e senha longa = verificação lenta
- 🔁 O lab bloqueia o IP após algumas falhas (30 min), **mas** confia no header `X-Forwarded-For` → variar o header = cada tentativa parece um IP novo

**Palavras-chave:** `timing side channel` · `username enumeration` · `IP block bypass` · `X-Forwarded-For` · `Burp Intruder Pitchfork`

---

## 🎯 Resolução

### Passo 1 — Enumerar o usuário

Requisição de login capturada no Proxy → Intruder, ataque **Pitchfork**:

```http
POST /login HTTP/2
Host: <instancia>.web-security-academy.net
X-Forwarded-For: §1§
Content-Type: application/x-www-form-urlencoded

username=§user§&password=aaaa…(~800 caracteres)
```

| Posição | Payload | Configuração |
|---|---|---|
| `X-Forwarded-For` | Numbers | Sequencial, 1–100 |
| `username` | Simple list | 100 usuários candidatos do lab |
| `password` | — (fixo) | ~800 caracteres repetidos |

📊 **Resultado** (ordenando por *Response completed*):

- `alpha` → **3.969 ms** 🏆
- Todos os outros → **300–570 ms**

### Passo 2 — Brute force da senha

- Mesmo ataque, agora com `username=alpha` **fixo**
- Payload na senha: Simple list com as 99 candidatas do lab
- 🔎 Procurar o **status 302** no meio dos 200 → senha certa: **`klaster`**
- Login no navegador → **lab resolvido** ✅

---

## 🛡️ Correção no servidor

- ⏱️ **Tempo constante:** rodar uma verificação de hash fictícia (*dummy hash*) também para usuários inexistentes
- 🚫 **Não confiar em `X-Forwarded-For`** sem proxy reverso confiável; rate limit e lockout devem considerar a **conta**, não só o IP
- 🔐 CAPTCHA após poucas falhas · senhas fortes · MFA

---

## ⚠️ Erros que travaram o processo

- **`X-Forward-For` sem o "ed"** → servidor ignorou o header → IP real bloqueado → todas as respostas viraram a página de bloqueio (nenhum sinal de timing). *Diagnóstico: lendo a requisição crua.*
- **Instância expirada** → cada instância nova **sorteia outras credenciais**. Enumerei numa instância e brute-forceei noutra: lista inteira contra um usuário inexistente ali.
- **Target ≠ Host** no Intruder → ataque enviado para a instância errada, com a montagem certa.
- **Pitchfork para na menor lista** → 101 senhas × 100 números = 100 requisições; o excedente nunca é testado.
- **Ordenar por status crescente** → o 302 afunda para o fim da tabela e sai da tela.

---

## 📚 Lições

- Status, corpo e tamanho iguais? Compare o **tempo** — side channel também é vazamento
- Antes de culpar a técnica, leia a **requisição crua**: header, Target, posições, contagem
- Valide cada etapa **na mesma instância** e pelo **texto da resposta**, não só pelo status

---

## 🔗 Referências

- [PortSwigger — Lab: Username enumeration via response timing](https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-response-timing)
- [PortSwigger — Authentication](https://portswigger.net/web-security/authentication)
- [OWASP — Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)

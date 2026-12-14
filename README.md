![ctf-writeups — Writeups de CTF · Hacker101 e bug bounty](banner-ctf-writeups.png)

# 📝 CTF Writeups

Writeups dos desafios que resolvo estudando segurança ofensiva — com o raciocínio completo, **incluindo os becos sem saída**, que é onde mais se aprende.

🚩 Valores de flag sempre **redigidos** · 🧪 Tudo em ambiente de laboratório/CTF, com autorização

---

## 🕵️ Hacker101 CTF

### [🐾 Petshop Pro](hacker101/petshop-pro/) — Easy · 🏁 3/3 flags

💲 Manipulação de preço · 🔑 Enumeração de usuário + brute force · 💉 XSS armazenado

> Loja virtual com três falhas encadeadas: o preço viaja na requisição, o login de admin vaza se o usuário existe, e o nome do produto aceita HTML sem escapar.

---

## ⏱️ PortSwigger Academy

### [Username enumeration via response timing](portswigger/username-enumeration-via-response-timing/) — Authentication · Apprentice

⏱️ Side channel de tempo · 🔁 Bypass de bloqueio de IP via `X-Forwarded-For` · 🎯 Brute force com Burp Intruder

> A resposta de login é idêntica pra usuário inexistente e senha errada — o **tempo** de resposta, não. Senha de ~800 caracteres entrega o usuário válido; a lista de candidatas entrega a senha.

### [🔒 Username enumeration via account lock](portswigger/username-enumeration-via-account-lock/) — Authentication · Practitioner

🔒 Lockout como oráculo de enumeração · ⏳ Brute force espaçado com Burp Resource pool · 🔎 Sinal no corpo da resposta, não no status

> Só conta real trava depois de várias senhas erradas — a própria defesa entrega o usuário válido. Resolvi espaçando as requisições em 61s; depois verifiquei que o delay nem era necessário: a senha certa é a única resposta sem mensagem de erro.

---

## 📋 Formato dos writeups

Cada writeup segue a mesma estrutura, pensada pra leitura rápida:

- ⚡ **TL;DR** — o desafio inteiro em poucas linhas
- 🧠 **Conceito** — a vulnerabilidade, em tópicos
- 🎯 **Resolução** — passo a passo, com comandos e requisições
- 🛡️ **Correção no servidor** — como o problema se resolve de verdade
- ⚠️ **Erros e becos sem saída** — o que não funcionou, e por quê
- 📚 **Lições aprendidas** — o que fica pra próxima

---

> ⚠️ Todos os testes foram feitos em ambientes de laboratório/CTF, com autorização. Nada aqui deve ser aplicado a sistemas sem permissão explícita.

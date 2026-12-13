# 🐾 Petshop Pro — Hacker101 CTF

**Hacker101 CTF (HackerOne)** · Dificuldade: Easy · Categoria: Web · 🏁 Flags: 3/3
🛠️ Burp Suite · gobuster · Hydra · ffuf · SecLists · rockyou · 📅 11/12/2026

---

> **TL;DR**
> Três vulnerabilidades encadeadas numa loja virtual:
> 1. 💲 O **preço do item viaja na requisição** e o servidor confia nele → flag 1
> 2. 🔑 O login de admin **vaza se o usuário existe** + senha fraca → flag 2
> 3. 💉 O **nome do produto aceita HTML/JS** sem escapar → XSS armazenado → flag 3

---

## 🧩 O desafio

- Loja de fotos de pets (kitten, puppy) com carrinho e checkout
- Cada instância roda em `https://<hash>.ctf.hacker101.com/`
- Flags no formato `^FLAG^...$FLAG$`, **geradas por instância** — valores redigidos aqui

---

## 🔍 Primeira olhada

- Naveguei pela loja, montei um carrinho e capturei o fluxo no **Burp Suite**
- O checkout é um `POST /checkout` com um array `cart` no corpo — itens com **nome e preço**
- Código-fonte das páginas: nada escondido

---

## 🎯 Flag 1 — Manipulação de preço

**O problema:** o preço de cada item **vem do cliente**. Numa loja real, quem define o preço é o servidor, consultando o banco pelo ID do produto.

**A exploração:**

- No Burp Repeater, alterei o preço de um item para um valor **negativo**
- Reenviei o checkout → total negativo → **flag na resposta** ✅

> 🛡️ **Correção:** buscar o preço no banco a partir do ID, ignorar qualquer preço vindo do cliente e rejeitar totais ≤ 0.

---

## 🎯 Flag 2 — Enumeração de usuário + brute force

### Descobrindo a superfície

Se há checkout e produtos editáveis, há administração. Enumeração de diretórios com **gobuster**:

```bash
gobuster dir -u https://<instancia>.ctf.hacker101.com/ -w /usr/share/dirb/wordlists/small.txt -t 50
```

→ Página de **login de admin**, não linkada em lugar nenhum da loja.

### O vazamento

Teste decisivo: comparar o erro de um usuário inexistente com o de uma senha errada.

- Usuário inexistente → **"Invalid username"**
- Usuário válido, senha errada → **"Invalid password"**

A aplicação **conta quando o usuário existe** → dá pra enumerar usuário e senha em passos separados. Nomes de função/loja (`admin`, `puppy`, `kitten`) falharam — hipótese: nome de pessoa.

### ⚠️ Falsos positivos (a parte que mais ensinou)

**Hydra** com a lista de nomes do SecLists "achou" um usuário em segundos — **falso positivo** no teste manual. De novo com menos threads, outro falso positivo.

**Causa:** thread = tentativa **simultânea**, não por segundo. Sob carga, a instância (fraca e compartilhada) engasga e responde **503** (tamanho 9787) em vez do erro normal (200, tamanho 378). Como a resposta 503 **não contém** o texto de falha, o Hydra — que só filtra por texto (`F=`/`S=`) — marca como sucesso.

**Troca para o ffuf**, que filtra por status e tamanho:

```bash
ffuf -w /usr/share/seclists/Usernames/Names/names.txt -u https://<instancia>/login -X POST -d "username=FUZZ&password=senhaqualquer" -H "Content-Type: application/x-www-form-urlencoded" -fr "Invalid username" -t 10
```

→ Usuário válido, confirmado na mão: **`kimmie`**

### A senha

Com os tamanhos mapeados (erro = 378 · sobrecarga = 503), o ffuf resolve:

```bash
ffuf -w /usr/share/wordlists/rockyou.txt -u https://<instancia>/login -X POST -d "username=kimmie&password=FUZZ" -H "Content-Type: application/x-www-form-urlencoded" -t 10 -fs 378 -fc 503
```

→ Senha: **`kelly`** · login confirmado na mão → **flag 2** no painel admin ✅

> ⚠️ Filtrar o 503 não é o mesmo que testar: cada 503 é uma senha **nunca verificada**. Se a rodada rápida não achasse nada, o certo seria rerodar devagar (5–10 threads) pra conclusão ser confiável.
>
> 🛡️ **Correção:** erro genérico único ("credenciais inválidas"), rate limiting/lockout, MFA e senha forte.

---

## 🎯 Flag 3 — XSS armazenado

Logado como admin, dá pra editar os produtos. Alterei o **nome do item** para:

```html
<script>alert(1)</script>
```

- Página principal → o script **executou** (pop-up `1`): o nome é exibido **sem escapar o HTML**
- Carrinho ("3 items in cart") → **flag** no nome do item ✅

**Por que é grave:** é XSS **armazenado** — o payload fica salvo no servidor e dispara para **todo visitante**, não só pra quem clica num link. Num e-commerce real: roubo de sessão (sem `HttpOnly`), ações como a vítima, captura de digitação, formulário falso de login sobre a página legítima.

> 🛡️ **Correção:** escapar a saída sempre (dado é texto, nunca código) + cookie de sessão com `HttpOnly`.

---

## 🚧 Becos sem saída

- **IDOR** — trocar identificadores na URL (`/id/<número>`): sem resultado
- **XSS refletido no campo `name` do `cart`** — Sniper no Intruder com lista do wfuzz: só 200 e 500, sem reflexão útil. Os 500 eram a instância engasgando, **não** um filtro anti-XSS
- **`/checkout` direto no navegador** → **405 Method Not Allowed**: o endpoint só aceita POST — o caminho é capturar a requisição legítima no Burp e modificar a partir dela

---

## 📚 Lições aprendidas

- 🗺️ **Mapear antes de fuzzar** — marcador único pra achar onde o input reflete; payload só depois, montado pro contexto
- 🔍 **500/503 nem sempre é filtro** — pode ser só a instância engasgando. Diagnosticar a resposta (status + tamanho) antes de concluir
- ✋ **Confirmar todo achado na mão** — a ferramenta marca "sucesso" pela regra que você deu a ela; quem valida é você
- 🧵 **Thread = simultaneidade** — velocidade bruta contra alvo fraco gera falso positivo e buraco de cobertura
- 🧰 **Ferramenta certa por etapa** — ffuf pra enumerar e filtrar · Hydra pra credencial em alvo estável · Burp Repeater pra manipular requisição capturada
- 🚫 **Preço, permissão e identidade nunca vêm do cliente** — se o servidor confia, é vulnerabilidade de lógica esperando acontecer

---

## 🔗 Referências

- [PortSwigger Web Security Academy — XSS](https://portswigger.net/web-security/cross-site-scripting)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
- [SecLists](https://github.com/danielmiessler/SecLists)

# Petshop Pro — Hacker101 CTF

| Campo | Valor |
|---|---|
| Plataforma | Hacker101 CTF (HackerOne) |
| Dificuldade | Easy |
| Categoria | Web |
| Flags | 3 (3 pontos cada) |
| Data | 11/12/2026 |
| Ferramentas | Burp Suite, gobuster, Hydra, ffuf, SecLists, rockyou |

## TL;DR

Três vulnerabilidades encadeadas numa lojinha virtual: o **preço do item viaja no corpo da requisição** e o servidor confia nele (flag 1); a tela de login de admin, escondida mas enumerável, **vaza se o usuário existe** e a senha é fraca (flag 2); e, logado como admin, o **nome do produto aceita HTML/JS sem escapar**, gerando XSS armazenado (flag 3).

## O desafio

Uma loja de fotos de pets (kitten, puppy) com carrinho e checkout. Cada instância roda em `https://<hash>.ctf.hacker101.com/`. As flags seguem o formato `^FLAG^...$FLAG$` e são geradas por instância — por isso os valores estão redigidos aqui.

## Primeira olhada

Naveguei pela loja, adicionei itens ao carrinho e capturei o fluxo no Burp Suite. O checkout é um `POST /checkout` com um array `cart` no corpo, contendo os itens com nome e preço. Também testei o código-fonte das páginas em busca de algo escondido — nada.

## Becos sem saída

- **IDOR**: tentei trocar identificadores na URL (`/id/<número>`) — sem resultado.
- **XSS refletido no campo `name` do `cart`**: rodei um Sniper Attack no Intruder com a lista de XSS do wfuzz. Só voltaram 200 e 500, sem reflexão útil. Os 500 eram o servidor engasgando com caracteres especiais, não um filtro anti-XSS. Lição: antes de fuzzar payload, mapear onde o input reflete com um marcador único.
- Abrir `/checkout` direto no navegador retorna **405 Method Not Allowed** — o endpoint só aceita POST. O caminho é capturar a requisição legítima no Burp e modificar a partir dela.

## Flag 1 — Manipulação de preço (client-side price tampering)

Relendo o array `cart` com calma, caiu a ficha: **o preço de cada item vem do cliente**. Numa loja de verdade, quem define o preço é o servidor, consultando o banco pelo ID do produto. Aqui, o navegador manda o valor e o servidor aceita sem conferir.

No Burp Repeater, alterei o preço do item para um valor **negativo** e reenviei o checkout. Total negativo → a flag apareceu na resposta.

**Correção no servidor:** buscar o preço no banco a partir do ID do produto, ignorar qualquer preço vindo do cliente e rejeitar totais ≤ 0.

## Flag 2 — Enumeração de usuário + força bruta de senha

### Descobrindo a superfície

Se existe checkout e produtos editáveis, deve existir administração. Enumerei diretórios com gobuster:

```bash
gobuster dir -u https://<instancia>.ctf.hacker101.com/ -w /usr/share/dirb/wordlists/small.txt -t 50
```

Resultado: uma página de **login de admin** que não é linkada em lugar nenhum da loja.

### O vazamento

Testei `admin/admin` — nada. Aí fiz o teste que define a estratégia: logar com um usuário obviamente inexistente e comparar o erro. A aplicação responde **"Invalid username"** para usuário que não existe e **"Invalid password"** para senha errada. Ou seja, ela conta quando o usuário existe — dá para enumerar usuário e senha em passos separados.

Testei na mão nomes de função e da loja (`admin`, `administrator`, `puppy`, `kitten`) — nenhum válido. Hipótese: o usuário é nome de pessoa.

### Falsos positivos (a parte que mais ensinou)

Rodei o Hydra com a lista de nomes do SecLists (instalado durante a sessão):

```bash
hydra -L /usr/share/seclists/Usernames/Names/names.txt -p senhaqualquer <instancia> https-post-form "/login:username=^USER^&password=^PASS^:F=Invalid username" -t 64 -f
```

Ele "achou" um usuário em segundos — falso positivo no teste manual. De novo com `-t 16`, outro falso positivo. Thread é tentativa **simultânea**, não segundos: com muitas requisições ao mesmo tempo, a instância (fraca e compartilhada) engasga e responde algo que não contém "Invalid username" — e o Hydra, cuja regra é "se não tem o texto de falha, é sucesso", marca vitória.

Troquei para o ffuf, que filtra melhor:

```bash
ffuf -w /usr/share/seclists/Usernames/Names/names.txt -u https://<instancia>/login -X POST -d "username=FUZZ&password=senhaqualquer" -H "Content-Type: application/x-www-form-urlencoded" -fr "Invalid username" -t 10
```

Usuário válido encontrado e confirmado na mão: **kimmie**.

### A senha

Primeira tentativa com Hydra + rockyou: falso positivo de novo ("manutd", ~371 tentativas em 3 minutos ≈ 2/s). Diagnóstico com ffuf revelou a causa raiz: sob carga, a instância retorna **503** (tamanho 9787), enquanto o erro normal é **200 com tamanho 378**. Como a resposta 503 não contém "Invalid password", o Hydra a marca como sucesso — e o Hydra não filtra por status nem tamanho, só por texto (`F=`/`S=`).

Com os números mapeados, o ffuf resolve:

```bash
ffuf -w /usr/share/wordlists/rockyou.txt -u https://<instancia>/login -X POST -d "username=kimmie&password=FUZZ" -H "Content-Type: application/x-www-form-urlencoded" -t 10 -fs 378 -fc 503
```

Senha encontrada: **kelly**. Login confirmado na mão → flag 2 no painel admin.

Detalhe importante: filtrar 503 não é o mesmo que testar — cada 503 é uma senha que nunca foi verificada. Se a rodada rápida terminasse sem achar nada, o certo seria rerodar devagar (5–10 threads) para a conclusão ser confiável.

**Correção no servidor:** mensagem de erro genérica única ("credenciais inválidas"), rate limiting/lockout, MFA e senha forte.

## Flag 3 — XSS armazenado

Logado como admin, dá para editar os produtos. Alterei o **nome do item (dog)** para um payload de alerta:

```html
<script>alert(1)</script>
```

Ao voltar para a página principal, o script executou (pop-up com `1`) — o nome é exibido sem escapar o HTML. E ao abrir o carrinho ("3 items in cart"), a flag apareceu no nome do item.

É XSS **armazenado**: o payload fica salvo no servidor e dispara para todo visitante que abrir a página — bem pior que o refletido, que exige convencer a vítima a clicar num link. Num e-commerce real, isso permitiria roubar sessão (se o cookie não tiver `HttpOnly`), agir como a vítima, capturar o que ela digita ou sobrepor um formulário falso de login na página legítima.

**Correção no servidor:** escapar a saída sempre (dado é texto, nunca código) e cookie de sessão com `HttpOnly`.

## Lições aprendidas

- **Mapear antes de fuzzar**: marcador único para achar onde o input reflete; payload só depois, montado para o contexto.
- **500/503 nem sempre é filtro** — pode ser só a instância engasgando. Diagnosticar a resposta (status + tamanho) antes de concluir qualquer coisa.
- **Confirmar todo achado na mão.** Ferramenta marca "sucesso" pela regra que você deu a ela; quem valida é você.
- **Thread = simultaneidade.** Velocidade bruta contra alvo fraco gera falso positivo e buraco de cobertura.
- **Ferramenta certa para cada etapa**: ffuf para enumerar e filtrar resposta, Hydra para brute force de credencial em alvo estável, Burp Repeater para manipular requisição capturada.
- **Preço, permissão e identidade nunca vêm do cliente.** Se o servidor confia, é vulnerabilidade de lógica esperando acontecer.

## Referências

- [PortSwigger Web Security Academy — XSS](https://portswigger.net/web-security/cross-site-scripting)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
- [SecLists](https://github.com/danielmiessler/SecLists)

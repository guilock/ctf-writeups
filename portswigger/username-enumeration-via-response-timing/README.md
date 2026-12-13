# Username Enumeration via Response Timing — PortSwigger Academy

| Campo | Valor |
|---|---|
| Plataforma | PortSwigger Web Security Academy |
| Categoria | Authentication — Password-based login |
| Dificuldade | Apprentice |
| Data | 13/12/2026 |
| Ferramentas | Burp Suite (Proxy, Intruder) |

## TL;DR

A resposta de login é idêntica para usuário inexistente e senha errada — mesmo status, mesmo corpo. O canal de vazamento é o **tempo de resposta**: a verificação do hash só roda quando o usuário existe, e uma senha enviada bem longa amplifica esse custo. Com o Burp Intruder (Pitchfork), enumerei o usuário válido pelo tempo de resposta, contornando o bloqueio de IP com o header `X-Forwarded-For`, e depois brute-forceei a senha da lista de candidatas até o redirect 302.

## O lab

Aplicação com login (`POST /login`, campos `username`/`password`) e conta de teste conhecida (`wiener:peter`). O lab fornece duas listas candidatas: 100 usuários e 99 senhas. Uma das combinações é a conta alvo. Após algumas tentativas falhas, a aplicação bloqueia o IP por 30 minutos (*"You have made too many incorrect login attempts"*).

## Conceito

- Usuário **inexistente** → o servidor rejeita sem verificar hash: resposta rápida.
- Usuário **existente** → o servidor executa a verificação do hash sobre a senha enviada. Senhas longas aumentam o tempo dessa operação.
- Enviando uma senha fixa de ~1000 caracteres para todos os usuários, o válido responde em **segundos**; os demais, em ~300–500 ms.
- O bloqueio é por IP, mas o servidor aceita o header `X-Forwarded-For` como IP de origem. Variando o header a cada requisição, o contador nunca acumula no mesmo "IP".

## Solução

### 1. Enumerar o usuário (Intruder, Pitchfork)

Requisição capturada no Proxy e enviada ao Intruder, com o header adicionado manualmente:

```http
POST /login HTTP/2
Host: <instancia>.web-security-academy.net
X-Forwarded-For: §1§
Content-Type: application/x-www-form-urlencoded

username=§user§&password=aaaa…(1000 caracteres)
```

- Posição 1 (`X-Forwarded-For`): payload **Numbers**, sequencial 1–100.
- Posição 2 (`username`): payload **Simple list**, lista de usuários do lab.
- Senha fixa: 1000 caracteres repetidos (o conteúdo é irrelevante; só o tamanho importa).

Resultados ordenados pela coluna **Response completed**: um único usuário destoa — `alpha`, com **3.969 ms** contra 300–570 ms de todos os outros.

### 2. Brute force da senha

Mesmo ataque, com `username=alpha` fixo e a posição de payload na **senha** (Simple list, 99 candidatas). A senha correta é a única resposta com **status 302** (redirect pós-login); todas as erradas retornam 200 com a mesma página de erro.

- Credencial encontrada: `alpha` / `klaster`
- Login pelo navegador → lab resolvido.

## Correção no servidor

- **Tempo de resposta constante**: executar uma verificação de hash fictícia (*dummy hash*) também para usuários inexistentes, eliminando o canal de timing.
- **Não confiar em `X-Forwarded-For`** sem um proxy reverso confiável na frente; rate limiting e lockout devem considerar a **conta**, não só o IP.
- Mensagem de erro genérica (já era o caso aqui — o vazamento era só o tempo), CAPTCHA após poucas falhas e senhas fortes/MFA.

## Erros de processo (diagnóstico)

- **`X-Forward-For` (grafia errada)**: o servidor ignorou o header, o IP real atingiu o bloqueio e todas as respostas passaram a ser a página de bloqueio — tamanho uniforme e nenhum sinal de timing. Identificado lendo a requisição crua enviada pelo Intruder.
- **Instância expirada**: o lab expira com o tempo e cada nova instância **sorteia outras credenciais**. Reaproveitar o usuário confirmado numa instância anterior leva a brute-forçar a lista inteira contra um usuário inexistente na instância atual. Enumeração e brute force precisam rodar na mesma instância.
- **Target ≠ Host**: um ataque foi configurado com o campo *Target* apontando para outra instância, diferente do Host da requisição — o Intruder atacou a instância errada com a montagem correta.
- **Pitchfork para na menor lista**: 101 senhas × 100 números = 100 requisições; o item excedente nunca é testado. Conferir o *Request count* antes de rodar.
- **Ordenação por status crescente** empurra um eventual 302 para o fim da tabela, fora da tela.

## Lições aprendidas

- Quando status, corpo e tamanho são iguais, compare **tempo** — side channels contam como vazamento.
- Ler a requisição crua antes de culpar a técnica: header, Target, posições e contagem de requisições.
- Validar cada etapa na mesma instância e com a resposta real (texto da página), não só com o código de status.

## Referências

- [PortSwigger — Lab: Username enumeration via response timing](https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-response-timing)
- [PortSwigger — Authentication](https://portswigger.net/web-security/authentication)
- [OWASP — Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)

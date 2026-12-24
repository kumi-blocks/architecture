# 16. Segurança do token: rotação, audiência por recurso, DPoP e MFA nos escopos de dinheiro

- **Status:** Aceito em 2026-12-24 (proposto em 2026-12-17, KUM-121). Implementado no Kagi, na `kumi-auth` e nos produtos; o que falta está em "Pendências"
- **Data:** 2026-12-17
- **Depende de:** `02`, `03` (D5, D7, D8, D10, D11), `05` (itens 7, 8 e 9), `06` (o Kagi é o fork), `14` (`/v1/keys`)
- **Código:** `kumi-blocks/kagi` e `kumi-blocks/libs/kumi-auth`, branch `kum-121-token-security`
- **Ajustado por:** `40` (`auth_time` mantido no refresh e MFA recente) e `32`, mudança de 2026-12-18 (o tenant pode desligar o segundo fator; ver a nota em D4).
- **Emenda (2026-12-22, ADR 42):** `AUTH_DPOP_ORIGINS` lista todas as origens por onde o serviço é chamado, e não só as públicas. O Mado assina a prova para o endereço que ele chama, então a lista leva também o de `MADO_UPSTREAM_<SERVIÇO>_URL` quando ele é interno. Vale para o Kura, o Nagare, o Kiroku, o Kanri e a `/v1` do Kagi. O Kanri só tem a interna.

## Contexto

O `03` decidiu DPoP nos escopos de dinheiro, nas duas pontas, e a `aud` restrita ao `resource` pedido. O `05` (item 7) decidiu que o usuário federado só move dinheiro com MFA comprovado em `acr`/`amr`. O `06` e o `14` deixaram pendentes a rotação do anel do id token e a `aud` por recurso. O que o código mostra hoje:

1. **`aud` ignora o `resource`.** O Casdoor põe o `resource` (RFC 8707) na `aud`, e o `kumi.ApplyTokenRule` sobrescreve a `aud` com a lista derivada dos escopos. Um app com `kura:*` e `nagare:*` recebe um token que vale nos dois produtos, peça ele um recurso ou não.
2. **DPoP é opcional no emissor e ignorado no produto.** O fork valida a prova no endpoint de token e regrava o access token com `cnf.jkt` quando o cliente manda o header `DPoP`. Sem o header, emite `kura:transactions:write` como token portador. A `kumi-auth` não lê `cnf`: um token vinculado, roubado, passa como `Bearer`.
3. **Não existe `amr`.** Nenhum token do fork diz como o usuário se autenticou. A organização de cada tenant exige TOTP de todo usuário, federado ou não (`MfaItems: app Required`), mas o "lembrar MFA" do Casdoor pula o segundo fator, e nada no token permite ao produto saber disso.
4. **A rotação do anel do access token pode derrubar tokens válidos.** O worker pré-publica a versão nova no lugar da `PreviousKeyId`. Se uma versão nova aparece logo depois de uma ativação (por `POST /v1/keys/rotate`, ou o operador adicionando um arquivo no provedor local), a pré-publicação tira do JWKS a chave que assinou até segundos antes. Os tokens dela ainda valem por até 5 min e 30 s e passam a responder 401.
5. **O anel do id token não tem pré-publicação.** O fork assina com a versão mais nova assim que ela existe. O BFF que ainda tem o JWKS antigo em cache recusa o id token até buscar de novo. Nenhum worker gira esse anel.
6. **A prova DPoP do fork aceita RS*, PS* e ES384/512** e uma janela de 300 s.
7. **Outra sessão (KUM-119) expõe o `amr` na `kumi-auth`** (`Claims.AuthMethods`, `HasMFA`) para a montagem dos produtos. Este ADR usa os mesmos nomes e o mesmo trecho de código, para que os dois branches se juntem sem conflito.

## Decisão

### D1. Lista única das permissões de dinheiro

**Escolhido:** a `kumi-auth` declara a lista (`auth.MoneyPermissions`: `kura:transactions:write` e `kura:holds:write`; estornos usam `kura:transactions:write`; o Nagare não move dinheiro). O verificador do produto e a regra de emissão do Kagi leem a mesma lista. Um produto pode somar permissões próprias com `auth.WithMoneyPermissions` na `RoutePolicy`.

| Opção | Contra |
|---|---|
| **Lista na `kumi-auth` (escolhida)** | A lib conhece nomes de escopo de produto; um escopo novo de dinheiro pede versão nova da lib |
| Marca no catálogo do Kagi e no OpenAPI do produto (`x-kumi-moves-money`) | Duas listas que divergem em silêncio: o emissor exige DPoP e o produto não, ou o contrário |
| Só no emissor (o produto confia no `cnf`) | Perde a segunda trava do `03` (D5, D6): um bug no emissor vira dinheiro sem prova de posse |

**Atacando:** "a lib passa a saber de Kura". Sabe de dois nomes, que são exatamente o que precisa ser igual nas duas pontas. O catálogo do Kagi tem um teste que falha se um nome da lista sair do catálogo.

### D2. `aud` presa ao `resource` (RFC 8707)

**Escolhido:**

- O identificador de recurso é `urn:kumi:<audiência>` (`urn:kumi:kura`, `urn:kumi:nagare`). A audiência é a mesma de `KUMI_SCOPE_AUDIENCES` e do `AUTH_AUDIENCE` do produto.
- Com `resource`, o token sai com `aud` igual a essa única audiência e só com os escopos cujo prefixo leva a ela. Recurso desconhecido, malformado ou sem nenhum escopo do cliente responde `invalid_target`.
- Sem `resource`, nada muda: a `aud` sai dos escopos concedidos.
- No `refresh_token`, um `resource` pedido quando a concessão original não tinha nenhum restringe só aquele access token (RFC 8707 §2.2). A família do refresh continua sem recurso, então o BFF do console pode pedir um token por produto com o mesmo refresh token. Com recurso na concessão original, continua valendo a regra do upstream (tem de ser o mesmo).

| Opção | Contra |
|---|---|
| **`urn:kumi:<aud>` (escolhida)** | Não é o endereço do serviço, como a RFC sugere (mas aceita qualquer URI absoluta) |
| URL pública do produto (`https://api.<domínio>/kura`) | Muda por instalação e no BYOC depende do gateway do cliente; o Kagi teria de conhecer os endereços públicos |
| `resource` obrigatório em todo pedido | Quebra o pedido sem recurso dos apps de administração (`kagi:*` + `hashira:*`) sem ganho: o risco de token com várias `aud` em escrita já é coberto pelo DPoP (o `htu` amarra a URL) |

**Atacando:** "sem `resource`, um token de leitura com `aud` `kura` e `nagare` ainda vale nos dois". Vale, e é o caso aceito no `03` (D8): só leitura, 5 min, e o SDK pede por recurso. Escrita de dinheiro exige DPoP, cujo `htu` amarra o produto.

### D3. DPoP (RFC 9449)

**Emissão (Kagi):**

- O fork aceita só ES256 na prova (era a lista inteira do upstream). A descoberta OIDC anuncia só ES256.
- Depois de emitir, o fork confere o access token final: se ele tem uma permissão de dinheiro e não tem `cnf.jkt`, a emissão é recusada com `invalid_request` e o token gravado é apagado. A conferência roda depois da vinculação, sobre o token que sai, então vale para `client_credentials`, `authorization_code` e `refresh_token` sem mudar cada grant.

**Verificação (`kumi-auth`):**

- `Verifier.VerifyRequest(r)` substitui o `VerifyAuthorization` no middleware. Ele lê o esquema do `Authorization`:
  - token com `cnf.jkt` exige o esquema `DPoP` e um header `DPoP` só (RFC 9449 §7.1); com `Bearer`, 401;
  - token sem `cnf` com o esquema `DPoP`, 401.
- A prova: `typ` `dpop+jwt`, `alg` ES256, `jwk` pública no cabeçalho (sem parte privada), assinatura válida por ela, thumbprint (RFC 7638) igual ao `cnf.jkt`, `htm` igual ao método, `htu` igual à URL da requisição sem query e fragmento, `ath` igual ao hash do token, `iat` a no máximo 60 s do relógio do produto (`AUTH_DPOP_WINDOW`, teto de 5 min) e `jti` presente.
- **`htu`:** o caminho é sempre o da requisição. A origem é comparada com `AUTH_DPOP_ORIGINS` (lista das origens por onde o serviço é chamado: a pública, por exemplo `https://api.kumi.example`, e a interna que o Mado usa). Sem a variável, a origem tem de ter o host da requisição (`Host`), em `http` ou `https`. A borda não corta o prefixo (`05`, item 3), então o caminho que o cliente assina é o que o produto vê.
- **Replay:** `jti` guardado por `(jkt, jti)` em memória por réplica, em duas gerações que giram a cada janela. A memória é limitada pelo tráfego da janela e não há varredura. Prova repetida dentro da janela responde 401.
- **Nonce:** não usado agora, nem no Kagi nem nos produtos.
- **Rotas de dinheiro:** uma rota cuja permissão está em `MoneyPermissions` exige token vinculado. Sem `cnf`, 401 com `WWW-Authenticate: DPoP error="invalid_token", algs="ES256"`.
- **gRPC:** o interceptor recusa token vinculado e permissão de dinheiro, porque o `htu` só tem sentido em HTTP. Nenhum produto move dinheiro por gRPC hoje.

| Opção para o replay | Contra |
|---|---|
| **Memória por réplica, duas gerações (escolhida)** | A mesma prova passa em outra réplica dentro de 60 s; aceito no `03` (D5), a idempotência do Kura neutraliza a repetição da escrita |
| Valkey compartilhado | Uma ida à rede por requisição de dinheiro, e o produto passa a depender do Valkey para escrever |
| Mapa com varredura por tempo | Mesmo resultado com custo de varrer; duas gerações apagam tudo de uma vez |

| Opção para o nonce | Contra |
|---|---|
| **Sem nonce (escolhida)** | Uma prova gerada adiantada vale por até 60 s |
| Nonce do servidor com estado | Uma ida a mais (401 `use_dpop_nonce`) e estado compartilhado entre réplicas |
| Nonce sem estado (HMAC do intervalo) | Uma ida a mais por cliente por intervalo e uma chave a mais para girar |

**Atacando:** "sem nonce, quem tem acesso momentâneo à chave do cliente gera provas para o futuro". Só por 60 s, para um método e uma URL, e com a chave do cliente na mão o atacante já assina provas novas de qualquer jeito. O nonce entra (sem estado, HMAC) se um cliente exigir FAPI 2.0. "E o `iat` de 60 s com relógio torto?" A folga do token é de 30 s e o NTP é requisito (`03`, D11); um cliente com relógio desviado recebe 401 claro (`invalid_dpop_proof`). "Por que aceitar só ES256 na prova?" A lista curta fecha confusão de algoritmo e o SDK gera ES256; RSA não traz nada aqui.

### D4. MFA nos escopos de dinheiro

> **Ajuste do `32` (2026-12-18):** o segundo fator é o padrão, e o `tenant-admin` pode desligá-lo para as pessoas do tenant. O Kagi assina essa escolha no token (`kumi_mfa: optional`), e só com ela a `kumi-auth` aceita dinheiro de uma pessoa sem `mfa` no `amr`. A falta do `amr` sozinha não basta. O tenant da plataforma não pode desligar, `fresh_mfa` não é dispensado (ADR 40) e o DPoP é obrigatório em qualquer caso.

**Escolhido:**

- **O emissor grava `amr` (RFC 8176) em todo token de usuário:** `pwd` (senha) ou `fed` (IdP federado) como primeiro fator, e `otp` e `mfa` quando o segundo fator (TOTP ou código de recuperação) foi verificado **nesta** autenticação. O `amr` fica na sessão do login, para que a reentrada silenciosa (sessão já aberta) e o `refresh_token` carreguem o mesmo valor. Token de app (M2M) não tem `amr`.
- **MFA lembrado não conta:** o login que pulou o segundo fator pelo cookie de "lembrar" sai sem `mfa`.
- **O segundo fator do federado é o TOTP do Kagi**, não o `amr` do IdP do cliente. A organização já exige TOTP de todo usuário, federado ou não.
- **Emissor:** token de usuário sem `mfa` sai **sem** as permissões de dinheiro (o `scope` da resposta mostra o que foi concedido). O usuário continua entrando no console para ler.
- **Produto:** rota de dinheiro com token que tem `amr` sem `mfa` responde 401 com `WWW-Authenticate: DPoP error="insufficient_user_authentication"` (RFC 9470). Token sem `amr` é de app e segue só a regra do DPoP.

| Opção para o federado | Contra |
|---|---|
| **TOTP do Kagi para todos (escolhida)** | Quem já fez MFA no IdP do cliente faz de novo no Kagi |
| Confiar no `amr` do id token do IdP do cliente | Cada IdP usa um valor (Entra manda `mfa` até para dispositivo lembrado, Google não manda `amr`); o Kagi teria de ler e guardar o id token do provedor, e um IdP comprometido (`03`, D10) diria `mfa` à vontade |
| Confiar por IdP, com uma marca ligada pelo admin do tenant | Mais uma configuração por tenant que decide a segurança do dinheiro; fica para quando um cliente pedir |

| Opção para o token sem MFA | Contra |
|---|---|
| **Tirar os escopos de dinheiro (escolhida)** | O cliente só descobre pelo `scope` da resposta ou pelo 401 no produto |
| Recusar o token inteiro | O usuário que lembrou o MFA não entra nem para ler |

**Atacando:** "token sem `amr` passa como app: um bug que tire o `amr` do token de usuário abre a rota". A emissão grava `amr` em todo token de usuário pela função que monta as claims (teste no `kumi/`), e a trava do emissor (tirar o escopo) é independente da do produto. "O DPoP é recusado e o MFA vira corte de escopo: por que tratar diferente?" Faltar DPoP é erro de quem programou o cliente e precisa aparecer; faltar MFA é estado da sessão do usuário, que pode ler sem ele. "E o código de recuperação?" Conta como segundo fator: o usuário o recebeu ao cadastrar o TOTP e cada código vale uma vez.

### D5. Rotação das chaves sem derrubar tokens válidos

**Anel do access token** (worker do Kagi, sobre o cert do Casdoor):

- A pré-publicação de uma versão nova espera a chave anterior aposentar: só acontece depois de `ativação da atual + KAGI_KEYS_RETIRE_AFTER` (padrão 10 min: TTL de 5 min mais a folga máxima de 5 min do produto). Antes disso a versão nova fica esperando e o JWKS continua com a atual e a anterior.
- O resto não muda: pré-publicação, ativação depois de `KAGI_KEYS_ACTIVATION_DELAY` (15 min), versão antiga publicada até a próxima pré-publicação. Como a ativação espera 15 min e a aposentadoria 10 min, toda chave que assinou fica publicada por mais de `TTL + folga`.

**Anel do id token** (sem estado, pela data de criação das versões):

- Assina a versão mais nova criada há mais de `KAGI_KEYS_ACTIVATION_DELAY`; se todas são mais novas que isso (primeira subida), a mais antiga.
- O `jwks_uri` publica a que assina, as mais novas (pendentes) e a anterior à que assina.
- O worker de rotação também gira esse anel no mesmo intervalo (`KAGI_KEYS_ROTATION_INTERVAL`), pela data da versão mais nova. Com o provedor local, o operador adiciona o arquivo e a regra acima faz o resto.

| Opção para o id token | Contra |
|---|---|
| **Sem estado, pela data de criação (escolhida)** | Depende do relógio do provedor de chaves (Vault, KMS, `mtime` no local) |
| O mesmo cert com dois espaços do access token | O Casdoor tem um cert por aplicação, e o id token não passa pelo cert desde o `06`; seria mais um objeto e mais estado |
| Assinar com a mais nova na hora (como hoje) | O BFF com JWKS em cache recusa o id token até buscar de novo |

**Produto:** nada novo. O `kid` desconhecido já dispara uma busca (no máximo uma a cada 30 s) e `kagi.key.rotated.v1` faz `Refresh`, que só troca o cache quando a busca termina.

**Atacando:** "10 min de espera atrasa a rotação de emergência". A rotação de emergência (tirar o `kid` comprometido do JWKS na hora, `03` D7) é outro caminho, que derruba de propósito os tokens daquela chave, e continua pendente (`14`, pendência 1). A rotação normal não tem pressa.

### D6. Prova de ponta a ponta

O e2e do Kagi (`kagi/e2e`, tag `integration`, Postgres, Redpanda e Mailpit por Testcontainers, o binário do fork como subprocesso) passa a cobrir:

1. **Login e MFA pelas rotas que as telas chamam:** o usuário entra com senha e não recebe código sem o segundo fator (`RequiredMfa`); cadastra o TOTP (`/api/mfa/setup/*`); entra de novo e recebe `NextMfa`; um código TOTP errado não dá código de autorização; o código certo dá.
2. **Token de usuário:** troca do código com PKCE, prova DPoP e `resource=urn:kumi:kura`: o token tem `aud` `["kura"]`, `amr` com `mfa`, `cnf.jkt` e a permissão de dinheiro.
3. **Produto:** a `kumi-auth` monta uma rota de dinheiro e aceita esse token com a prova certa; recusa o mesmo token sem prova, com `Bearer`, com a prova repetida e com a prova de outra URL.
4. **M2M:** pedido de `kura:transactions:write` sem DPoP recebe `invalid_request`; com DPoP sai vinculado. Recurso desconhecido recebe `invalid_target`, e o recurso restringe a `aud` e os escopos.
5. **Rotação:** o operador adiciona uma versão nova nos dois anéis do provedor local; o access token e o id token emitidos antes continuam válidos depois da troca, e os novos saem com o `kid` novo. Uma terceira versão adicionada logo depois não assina antes de a primeira se aposentar, e o refresh (com DPoP) mantém o `amr` e sai com o id token da chave nova.

Os testes de unidade cobrem o resto: a regra do `kumi/` (recurso, MFA, dinheiro sem `cnf`), a escolha da versão do id token, a espera da aposentadoria no worker, e na `kumi-auth` cada recusa da prova e a conformance.

## O que cada produto liga (depois do merge do Kanri)

A ligação nos produtos fica para depois do KUM-53/119, que mexe na mesma montagem. Cada produto (Kura e Nagare) precisa:

1. **Subir a `kumi-auth`** para a versão deste branch. O `NewMiddleware` passa a chamar `VerifyRequest` sozinho e a `RoutePolicy` já marca as permissões de `MoneyPermissions`: nenhuma linha de código muda no produto que usa o middleware.
2. **Configurar `AUTH_DPOP_ORIGINS`** com a origem pública (no SaaS, o host da borda; no BYOC, o do gateway do cliente) e a interna que o Mado usa. Sem ela, vale o `Host` da requisição. `AUTH_DPOP_WINDOW` só se precisar mudar os 60 s.
3. **Borda:** repassar o header `DPoP` sem mexer e não reescrever o caminho (já é o `05`).
4. **Contrato (OpenAPI):** anunciar o esquema `DPoP` nas operações de dinheiro e documentar o 401 `insufficient_user_authentication`.
5. **Kura:** nada além disso; a idempotência (ADR-0007) já cobre a prova repetida em outra réplica.
6. **Nagare:** não tem rota de dinheiro hoje; só o item 1.
7. **SDK e clientes:** chave ES256 por cliente, header `DPoP` no endpoint de token e em cada chamada, `resource=urn:kumi:<produto>`, e o BFF do console guardando a chave DPoP do lado do servidor.

## Consequências

- Divergência do upstream nesta rodada (o resto é arquivo nosso, `object/kumi_*.go`, `controllers/kumi_*.go`, `kumi/`):
  - `object/token_dpop.go`: uma linha (algoritmo da prova);
  - `object/token_oauth.go`: duas chamadas (`resource` e conferência final);
  - `object/token_jwt.go`: o campo `amr` nas claims e a opção que o carrega;
  - `object/token_oauth_util.go`: o `amr` no código e no refresh, e o `resource` no refresh;
  - `controllers/auth.go`: o segundo fator marcado na verificação e o `amr` passado ao código.
- A `kumi-auth` ganha `VerifyRequest`, a prova DPoP com cache de replay, `MoneyPermissions` e o `amr` (o mesmo código do KUM-119).
- Um cliente que hoje pede `kura:transactions:write` sem DPoP passa a receber erro. Não há cliente em produção.
- Os testes do Kura que chamam `transactions:write` com token portador quebram ao subir a `kumi-auth`: passam a usar token com `cnf` e prova DPoP.
- O login por WebAuthn (passkey) sai com `amr` sem `mfa` e, portanto, sem os escopos de dinheiro; só o TOTP e o código de recuperação marcam o segundo fator nesta rodada.

## Pendências

1. Rotação de emergência (tirar o `kid` comprometido na hora), do `03` D7 e do `14`.
2. Rotação manual do anel do id token pela `/v1` (hoje só pelo intervalo ou pelo arquivo no provedor local).
3. Nonce DPoP sem estado, se um cliente exigir FAPI 2.0.
4. ~~Confiar no MFA do IdP do cliente por provedor.~~ Decidido no `34`: vale sempre o TOTP do Kagi.
5. Exigir MFA recente (`auth_time`) para dinheiro, além de MFA na sessão de até 8 h. O `40` criou a marca `fresh_mfa` para contrato, planos e licenças; o dinheiro continua com o MFA da sessão.
6. O SDK, que ainda não existe. A ligação nos produtos está feita.
7. ~~Teste das telas no navegador.~~ Feito no e2e do Mado.
8. ~~`authtest` do `kumi-testkit` sem suporte a `cnf`.~~ Feito (`SetBoundToken`).
9. Contar o WebAuthn como segundo fator (`hwk`/`mfa`), se o console passar a oferecê-lo.
10. ~~Conferir as rotas `/api/mfa/setup/*` do upstream.~~ Elas não são mais servidas (ADR 30).

# 24: Mado, o console web da Kumi

- **Status:** Aceito em 2026-12-17 (KUM-129)
- **Data:** 2026-12-17
- **Base:** o artifact "Kumi: console Mado (desenho aprovado em 17/12/2026)" do KUM-54 e a tabela de decisões dele. ADRs 01, 02, 03, 04, 05 (item 8), 06, 09, 10, 13, 14, 16, 19, 20, 21, 22 e 23.
- **Número:** o 23 é o Kiroku (KUM-128, ainda em branch). Este é o próximo livre.
- **Ajustado por:** `30` (o login é uma tela do console), `32` (as marcas de step-up vêm do contrato), `40` (o Kanri responde o desafio do RFC 9470, e `KANRI-0003` sai) e `42` (convite do primeiro admin por email).

## Contexto

Não existe console. O admin do cliente gerencia equipe, apps, login, ledger e webhooks chamando a API na mão, e o operador da Kumi gerencia tenants, planos e licenças do mesmo jeito. O ADR 05 (item 8) já decidiu que o console tem BFF e que o token nunca fica no navegador. O desenho do KUM-54 detalhou o resto.

O que o desenho já decidiu e este ADR só registra:

| Tema | Decisão |
|---|---|
| Forma | SPA React 19 + Vite + TypeScript, servida pelo próprio BFF em Go no padrão dos serviços (`kumi-runtime`, `kumi-auth`) |
| Token | o BFF faz o login OIDC com o Kagi (code + PKCE S256, `state`, `nonce`), guarda refresh token e chave DPoP ES256 cifrados no Postgres e pede um token por produto (`resource=urn:kumi:<produto>`); o navegador só tem o cookie `__Host-mado` |
| Proxy | o BFF repassa só as operações que os OpenAPI gerados declaram; endpoints próprios só em `/bff/*` |
| Áreas | duas áreas na mesma URL, escolhidas pelo `tid` da sessão. O operador da Kumi nunca vê dado de cliente, nem com aprovação dele, e não há personificação |
| MFA | o MFA do login vale a sessão de até 8 h; step-up só quando a sessão entrou sem ele (MFA lembrado) |
| Menu | contratado ∩ instalado ∩ escopos. Produto não contratado não aparece |
| Entrada | um host só, `console.<domínio>`, com `/t/<tenant>` |
| Idioma | inglês por padrão, com i18n desde a primeira tela |
| Sessão | absoluta de 8 h e ociosa de 30 min (ADR 03, D1); o Mado não guarda dado de negócio, só sessões |
| CSRF | cookie `__Host-` com `SameSite=Lax`, header `X-Mado-CSRF` lido de `/bff/me` em toda chamada que não é GET, checagem de `Origin`; CSP `default-src 'self'`, `frame-ancestors 'none'`; sem CORS |
| BYOC | Mado ligado por padrão em qualquer combinação de produtos, desligável no values. Sem área de operação da Kumi; o admin do cliente tem a seção Instalação (licença, chaves do Kagi só leitura, admins). Rotação de chave continua automática |
| Cliente gerado | `openapi-typescript` (só tipos) e `openapi-fetch` com base `/api/<serviço>`; o CI regenera os tipos e falha se a SPA não compila |

O que o código mostra hoje (lido nesta sessão), e que o desenho não sabia ou deixou para a implementação:

- **App de console no Kagi.** O provisionamento cria um app por tenant com `client_id` `<tid>.console` (não `<tid>-console`; esse é o nome interno no Casdoor), com as `redirect_uris` de `KAGI_CONSOLE_REDIRECT_URIS` e um **segredo aleatório gerado pelo Kagi que ninguém recebe** (`kagi/kagi/identity/command/tenants.go`, `ensureApps`). O BFF multi-tenant não tem como se autenticar com ele.
- **O Kagi já aceita `private_key_jwt`** por `jwks_uri` (`object/oauth_dcr.go`, `setPrivateKeyJwtCredential`), anuncia `none`, `client_secret_*` e `private_key_jwt` no discovery, e já tem: `amr` no access token (`object/token_jwt.go`), `resource` no authorize e no token, DPoP no endpoint de token, `/api/login/oauth/revoke`, `PUT /v1/tenants/{tenant_id}` e logout RP-initiated com `post_logout_redirect_uri` validado contra as `redirect_uris` do app.
- **Não há assinador de prova DPoP de cliente** em código de produção; só o verificador (`kumi-auth`, `auth.NewProofVerifier`) e um helper de teste (`kumi-testkit/go/authtest/dpop.go`).
- **`kumi-keys` já tem cifra por envelope** (`keys.Cipher`, `EnvelopeCipher`, chaves de dados embrulhadas por uma KEK), com os provedores `vault` (Transit, `/datakey`), `local` (diretório com a KEK) e `aws`.
- **`kumi-auth` já lê a política de rotas do OpenAPI** (`NewRoutePolicyFromOpenAPI`: padrão `"METHOD /path"` → permissão) e já tem `MoneyPermissions` (`kura:transactions:write`, `kura:holds:write`).
- **Kanri:** `GET /kanri/v1/tenant` existe (status, plano e `products` com `usage_blocked` por produto). Suspender, reativar, pedir e aprovar encerramento existem, com `amr` `mfa` e segundo operador. `GET /v1/tenant/usage` e a medição de uso **não existem**.
- **`kagi/web`:** yarn 1, React 19, Vite 5, Tailwind 3, componentes no estilo shadcn (`new-york`), i18next 23, `react-router-dom` 6, Cypress. O build é servido do disco, não por `go:embed`.
- **Charts:** não há chart de serviço nenhum no workspace (só o chart herdado do Casdoor no Kagi) nem chart guarda-chuva do BYOC.
- **e2e do Kagi:** Go, `testcontainers-go`, `chromedp/headless-shell` (`kagi/kagi/e2e/login_pages_integration_test.go`), atrás da tag `integration`.

## Decisões

### 1. Repositório e layout

- Repositório novo `kumi-blocks/mado`, como `kanri` e `nagare`: git próprio, módulo `github.com/kumi-blocks/mado`, libs por `replace ../libs/...`.
- Layout do Kanri e do Nagare:

```
mado/
  cmd/platform-mado/          main: openapi | healthcheck | migrate | bootstrap.Run
  internal/console/
    domain/                   Session, Area, Capabilities, Operation, erros MADO-*
    command/                  login, callback, refresh, step-up, logout
    query/                    me (capacidades)
    adapters/
      postgres/               sessões e logins pendentes
      kagi/                   cliente OIDC (discovery, token, revoke, logout)
      contract/               fonte do contratado: kanri | file
      upstream/               cliente HTTP dos produtos com DPoP
    httpapi/                  /bff/* (huma)
    proxy/                    /api/<serviço>/* (net/http)
  internal/platform/{bootstrap,httpkit,migrate,webui}
  migrations/mado/            goose, embutidas
  contracts/                  cópia dos OpenAPI dos produtos (seção 3)
  api/openapi/mado.v1.yaml    contrato do /bff, gerado do código
  web/                        SPA (bun)
  deploy/chart/               chart do Mado (seção 10)
  config/{dev,local}.env
  tests/integration/          Postgres e Kagi em Testcontainers, e2e com chromedp
  Makefile, Dockerfile, .github/workflows/
```

- Bootstrap pela `kumi-runtime` com `RUN_MODE=all` por padrão: `api` serve `/bff`, `/api` e a SPA; `worker` só roda a limpeza de sessões vencidas. Uma imagem, um binário.
- `/bff/*` usa huma, como os serviços, e gera `api/openapi/mado.v1.yaml` com o teste `TestCommittedSpec`; a SPA gera os tipos do `/bff` desse arquivo também. `/api/*` é um `http.Handler` comum, porque não é uma API própria.
- **Ataque:** um monorepo `mado` com dois mundos (Go e Node) complica o CI. Aceito: o desenho já quis uma imagem só, e separar a SPA em outro repositório faria o contrato `/bff` e as telas mudarem em PRs diferentes.

### 2. Autenticação do BFF no Kagi: `private_key_jwt` com uma chave do Mado

O BFF atende todos os tenants e precisa se autenticar como `<tid>.console` de cada um.

| Opção | Contra | Veredito |
|---|---|---|
| Ler o segredo gerado de cada tenant | O Kagi não o expõe, e expor seria um segredo por tenant circulando | Rejeitada |
| Cliente público (`none`) só com PKCE e DPoP | O BFF é um cliente confidencial de verdade; abrir mão da autenticação do cliente deixa o código de autorização valer para qualquer um que o intercepte e tenha um verificador | Rejeitada |
| Um segredo único para todos os apps de console (como `PlatformAdminSecret`) | Segredo compartilhado em variável de ambiente nos dois lados; vazar um vale para todos os tenants | Rejeitada |
| **`private_key_jwt` (RFC 7523): o app de console de todo tenant confia no `jwks_uri` do Mado; o Mado assina o `client_assertion` com uma chave ES256 pela porta `kumi-keys` (`Signer`)** | Uma mudança pequena no Kagi; o Kagi precisa alcançar o `jwks_uri` | **Escolhida** |

- O Mado publica `GET /bff/jwks` com as versões do anel `mado-client` (`KEYS_SIGNING_RING`). Rotação pelo `Rotate` da `kumi-keys`, com pré-publicação como no ADR 16 (D5).
- No SaaS a chave fica no Transit, não exportável. No BYOC, no provedor que a seção 5 escolher.
- **Dependência do Kagi:** `BuildConsoleApp` passa a criar o app com `tokenEndpointAuthMethod=private_key_jwt` e o `jwks_uri` de `KAGI_CONSOLE_JWKS_URI`, e reaplica isso nos tenants que já existem. Não é implementada neste card. Até lá, o BFF só funciona contra um Kagi de teste em que o próprio teste configura o app do tenant.

### 3. Como o proxy conhece as operações

| Opção | Contra | Veredito |
|---|---|---|
| Buscar o OpenAPI de cada serviço na subida | O BFF depende de os serviços estarem no ar para subir; a SPA e o BFF podem ver contratos diferentes | Rejeitada |
| Um repositório de contratos compartilhado | Mais um repositório e mais um passo em todo PR de produto | Rejeitada |
| **Cópia dos YAML gerados em `mado/contracts/`, embutida no binário por `go:embed` e usada para gerar os tipos da SPA** | A cópia pode ficar para trás | **Escolhida** |

- `make contracts` copia `kagi/kagi/api/openapi/kagi.v1.yaml`, `kanri/api/openapi/kanri.v1.yaml`, `kura/api/openapi/kura.v1.yaml`, `nagare/api/openapi/nagare.v1.yaml` e `kiroku/api/openapi/kiroku.v1.yaml`. Um job do CI compara a cópia com o `develop` de cada produto e falha quando diverge: atualizar o contrato é um PR no Mado, que regenera os tipos e mostra o que quebrou.
- Na subida, para cada serviço instalado, o BFF lê o contrato com `auth.NewRoutePolicyFromOpenAPI` (operação → permissão) e monta um `http.ServeMux` com os padrões `"METHOD /caminho"`. Uma chamada a `/api/<serviço>/<caminho>` que não casa com nenhuma operação responde 404 no BFF e não sai para o produto.
- A operação é de dinheiro quando a permissão dela está em `auth.MoneyPermissions`. A fonte é a mesma que o produto usa.
- **Versões:** o contrato da cópia pode ser mais novo do que o serviço instalado. O 404 ou 405 do produto chega à tela como "não disponível nesta versão". Não há tabela de versão mínima.
- **Cabeçalhos:** só passam `Content-Type`, `Accept`, `Accept-Language`, `Idempotency-Key`, `If-Match` e `traceparent`. O BFF põe `Authorization: DPoP` e `DPoP`. Na volta, tira `Set-Cookie` e `WWW-Authenticate`. Corpo de até 1 MiB na ida; a volta é repassada em streaming (exportações).
- **Destino:** a origem pública de cada produto, por `MADO_UPSTREAM_<SERVIÇO>_URL`, para o `htu` da prova bater com `AUTH_DPOP_ORIGINS` (ADR 16, D3). Serviço sem URL configurada é "não instalado".

### 4. Sessão no Postgres

Banco próprio do Mado (`DATABASE_URL`), goose e pgx como nos serviços. Não há RLS: a tabela não guarda dado de negócio, e toda leitura é pela chave da sessão, nunca por tenant.

```sql
create table sessions (
    id_hash        bytea primary key,          -- SHA-256 do id do cookie (256 bits aleatórios)
    tenant_id      uuid        not null,
    area           text        not null check (area in ('tenant', 'platform')),
    subject        text        not null,
    display_name   text        not null,
    amr            text[]      not null,
    csrf_token     text        not null,
    dpop_jkt       text        not null,
    dpop_key       bytea       not null,       -- PKCS#8, cifrada
    refresh_token  bytea       not null,       -- cifrado
    id_token       bytea       not null,       -- cifrado; vira id_token_hint no logout
    created_at     timestamptz not null,
    last_seen_at   timestamptz not null,
    expires_at     timestamptz not null        -- created_at + 8 h
);

create table session_tokens (
    session_id_hash bytea       not null references sessions on delete cascade,
    resource        text        not null,      -- urn:kumi:<produto>
    access_token    bytea       not null,      -- cifrado
    scopes          text[]      not null,
    expires_at      timestamptz not null,
    primary key (session_id_hash, resource)
);

create table pending_logins (
    state_hash     bytea primary key,
    code_verifier  bytea       not null,       -- cifrado
    nonce          text        not null,
    tenant_id      uuid        not null,
    return_to      text        not null,       -- caminho relativo, validado
    step_up_of     bytea,                      -- sessão que pediu o step-up
    created_at     timestamptz not null        -- vale 5 min
);
```

- O cookie leva só o id. O banco guarda o hash, então uma cópia do banco não abre sessão nenhuma.
- **O refresh é rotativo e de uso único.** Duas abas ou duas réplicas renovando juntas queimariam a família inteira. Por isso a renovação é feita com `select … for update` na linha da sessão, relendo os tokens depois do lock: quem chega depois usa o token que o primeiro gravou.
- Ociosa de 30 min por `last_seen_at`, gravado no máximo uma vez por minuto. O laço `worker` apaga sessões e logins vencidos a cada 5 min.
- O step-up e a troca de tenant criam uma sessão nova com um id novo e apagam a anterior. O id nunca sobrevive a uma mudança de privilégio.
- O `pending_logins` fica no banco, e não num cookie cifrado, para não precisar de uma segunda chave e porque o login é raro. O cookie `__Host-mado-login` (5 min) leva só o `state`.
- O rascunho do formulário durante o step-up fica no `sessionStorage` do navegador, nunca no servidor.
- Perder o banco só obriga todos a entrar de novo. Não há backup.

### 5. A KEK: `kumi-keys` nos dois cenários

Todas as colunas marcadas como cifradas usam `keys.EnvelopeCipher` com `KEYS_CIPHER_KEY=mado-sessions` e o `id_hash` da sessão mais o nome da coluna como AAD (uma coluna não pode ser copiada para outra sessão). Não há recifragem na leitura: uma sessão vive no máximo 8 h, então depois de uma rotação da KEK as sessões antigas expiram sozinhas.

| Cenário | Provedor | De onde vem a KEK |
|---|---|---|
| SaaS | `KEYS_PROVIDER=vault` | Transit, chave `mado-sessions` não exportável; o Mado só pede chaves de dados |
| BYOC, padrão | `KEYS_PROVIDER=local` | `KEYS_LOCAL_DIR` montado de um Secret que o chart gera na primeira instalação e mantém nos upgrades (`lookup`) |
| BYOC com cofre | `KEYS_PROVIDER=vault` | o Vault ou OpenBao do cliente |

- `aws` não é oferecido: só infra self-hosted.
- **Ataque:** no BYOC padrão a KEK fica no etcd do cliente. Aceito: o dono do cluster é o dono dos dados, e quem lê os Secrets já lê o banco. O que a cifra protege é o backup e a cópia do banco, não o cluster.

### 6. Login, renovação e logout

- **Entrada.** `/t/<tid>` com o `tid` em UUID, que é o que o link de convite carrega. A tela inicial pede o tenant e lembra o último num cookie `mado_last_tenant` (só o UUID). Um apelido legível (`/t/acme`) precisaria de um campo único no Kanri e de uma consulta sem login, que permite enumerar tenants; fica para depois.
- **Login.** `GET /bff/login?tenant=<tid>&return_to=…` → authorize do Kagi com `client_id=<tid>.console`, PKCE S256, `state`, `nonce`, `scope=openid profile`. `/bff/callback` troca o código com `client_assertion` (seção 2) e prova DPoP com a chave nova da sessão, verifica o id token pelo `jwks_uri` do Kagi (`iss`, `aud`, `nonce`, `tid` igual ao do login), cria a sessão e responde 302 com o cookie.
- **Área.** `tid` igual a `MADO_PLATFORM_TENANT_ID` é a área de operação; qualquer outro é a do cliente. Sem a variável (BYOC), a área de operação não existe.
- **Token por produto.** Na primeira chamada a um produto, e quando o token dele vence, o BFF usa o refresh com `resource=urn:kumi:<produto>` e a prova da sessão (ADR 16, D2) e guarda o access token em `session_tokens`. Refresh recusado encerra a sessão: desativar o usuário no Kagi derruba o console em até 5 min.
- **Prova DPoP.** Toda chamada leva prova (ADR 16, D3), com `htm`, `htu` (origem pública do produto mais o caminho do contrato) e `ath`. O assinador entra na `kumi-auth`, ao lado do verificador (`auth.ProofSigner`), promovendo o helper do `kumi-testkit`. É uma mudança numa lib compartilhada, não no Kagi nem no Kanri.
- **Logout.** `POST /bff/logout`: revoga o refresh (`/api/login/oauth/revoke`), apaga a sessão e o cookie e responde com a URL do logout do Kagi (`id_token_hint`, `post_logout_redirect_uri=https://console.<domínio>/`, `client_id`, `state`), que a SPA segue. O Kagi valida a URL de retorno contra as `redirect_uris` do app, então `KAGI_CONSOLE_REDIRECT_URIS` passa a listar também a raiz do console. É configuração, não código.

### 7. Step-up de MFA

- **Antes de enviar.** Uma operação de dinheiro (`MoneyPermissions` da `kumi-auth`) ou do ciclo de vida do tenant (`kanri:tenants:lifecycle`: suspender, reativar, pedir e aprovar encerramento) com sessão sem `mfa` no `amr` não sai do BFF: 401 `application/problem+json` com `code: MADO-0001` (`step_up_required`) e a URL de `/bff/login?step_up=1&return_to=…`. A SPA guarda o rascunho e a `Idempotency-Key`, mostra a confirmação do desenho e segue a URL.
- **Depois de enviar.** Uma resposta 401 de qualquer produto com `insufficient_user_authentication` (RFC 9470) vira a mesma resposta `MADO-0001`.
- **Por que o ciclo de vida estava na lista de antes** (não vale mais desde a ADR 40, em que o Kanri responde pelo RFC 9470). O Kanri recusava sem MFA com o próprio `403 KANRI-0003`, não com o 401 do RFC 9470, então a regra de depois não o pegava. A permissão entrou na lista do BFF em vez de o BFF traduzir um código de produto.
- O step-up pede `prompt=login`. O MFA vale o resto da sessão de até 8 h, contadas do primeiro login.
- **Dependência a verificar no Kagi:** com `prompt=login`, o cookie de "lembrar MFA" não pode pular o segundo fator, senão o step-up volta sem `mfa` e repete. Fica coberto no e2e; se falhar, é uma mudança no Kagi registrada como dependência.

### 8. Capacidades e `/bff/me`

- **Contratado.** Uma porta, dois adaptadores escolhidos por `MADO_CONTRACT_SOURCE`, como o `TENANCY_FEED` da `kumi-tenancy`:
  - `kanri` (SaaS): `GET /kanri/v1/tenant` com o token da sessão (`kanri:self:read`), guardado por 60 s por sessão;
  - `file` (BYOC): o `tenants.json` (`registry.ReadFile`, mesmo `TENANCY_FEED_FILE`) e a licença (`kumi-license`, `Checker`), que também alimentam a seção Instalação.
- **Instalado.** Os serviços com `MADO_UPSTREAM_<SERVIÇO>_URL`. O Nagare entra com qualquer produto (ADR 13); o Kiroku quando instalado e contratado.
- **Pode.** Os `scopes` concedidos em cada `session_tokens`, cruzados com a permissão de cada operação do contrato.
- `/bff/me` responde o tenant, a área, o usuário (`sub`, nome), se há MFA, o `csrf_token`, os produtos (`contracted`, `installed`, `usage_blocked`) e a lista de `operationId` permitidos. A SPA decide menu e botões por `operationId`, que é o mesmo nome dos tipos gerados. Uma seção some sem nenhuma operação de leitura; com leitura e sem escrita, os botões aparecem desabilitados com o escopo que falta.
- **Teste do menu pelo contrato** (critério do card): um teste de tabela no `query` com os três contratos (só Kura, só Nagare, os dois) e um teste da SPA com os três `/bff/me`.

### 9. SPA

- `web/` com bun e as versões mais recentes de tudo, por decisão do dono do produto, em vez de copiar as do `kagi/web`: React 19, Vite 8, Tailwind 4, i18next 27, Vitest 5. Os componentes vêm da CLI do shadcn (`shadcn add`, base Radix, preset Nova), não copiados do `kagi/web`; o console e as telas de login deixam de trocar componentes.
- TanStack Router (rotas tipadas, `/t/$tenant/...`) e TanStack Query (cache e cursor), react-hook-form com zod.
- Lint com oxlint, com as regras que usam tipos (`oxlint-tsgolint`), e formatação com oxfmt, no lugar de ESLint e Prettier.
- TypeScript 7 no typecheck. O gerador de tipos (`openapi-typescript`) ainda usa a API JS do TypeScript, que o 7 não expõe, então o TypeScript 6 fica instalado só para ele.
- Tipos: `openapi-typescript` gera `web/src/api/<serviço>.d.ts` de `contracts/` e `api/openapi/mado.v1.yaml`; `openapi-fetch` com base `/api/<serviço>` e `/bff`. Os arquivos gerados são commitados, e o CI regenera e falha com diferença ou com erro de compilação.
- Uma pasta de telas por área e produto (`routes/org`, `routes/ledger`, `routes/events`, `routes/ops`, `routes/install`, `routes/audit`). Textos em `web/src/locales/en/*.json` desde a primeira tela.
- CSP: `script-src` fica em `'self'` (herdado de `default-src`); `style-src` aceita `'unsafe-inline'`, porque o Sonner e o Radix (por `react-remove-scroll`) injetam `<style>`. Estilo inline não executa código; a regra que importa contra XSS é a de script.
- Erros `problem+json` traduzidos pelo `code`, com o `trace_id` e botão de copiar.
- Build em `web/dist`, embutido por `go:embed` em `internal/platform/webui`, com `index.html` para rotas desconhecidas e cache longo para `/assets/*`.
- Testes de unidade com Vitest e Testing Library.

### 10. Testes e CI

- **Go:** testes de unidade com Kagi falso (`httptest`) e integração com Postgres pelo `kumi-testkit` (`pgtest`).
- **e2e:** em Go, com `testcontainers-go` e `chromedp/headless-shell`, como o `kagi/kagi/e2e`, e não Playwright como o desenho sugeriu: o padrão de e2e de navegador do workspace já é esse, e fica um harness só, sem um runner Node no CI. O teste (`make e2e`, job `e2e` do CI) compila o Kagi do código do `develop` (`KAGI_DIR`) em vez de usar uma imagem, porque precisa das telas de login construídas e de configurar o app do tenant direto no banco do Kagi. Sobe Postgres, Redpanda e o navegador em contêineres, provisiona um tenant, entra com senha e TOTP cadastrado na hora nas telas do Kagi, gerencia equipe e apps no Kagi real, faz o step-up com segundo fator, lança uma transação no Kura, cria uma assinatura no Nagare e sai pelo logout do Kagi. Kura, Nagare e o contrato do Kanri são dublês no próprio teste, que conferem os tokens do Kagi real (audiência, DPoP, escopo e `amr`); os binários reais deles entram num passo seguinte. O fluxo do operador (criar, suspender e encerrar tenant com dois operadores) fica coberto pelos testes de integração e do SPA, não pelo e2e. Fecha também a pendência do ADR 16 (telas de login no navegador).
- **CI** (`.github/workflows/ci.yml`): o `go-ci.yml` reutilizável do `tools` com `integration-targets`; um job `web` (bun, oxfmt, oxlint, typecheck, Vitest, tipos regenerados sem diferença); um job `contracts` (cópia igual ao `develop` de cada produto).

### 11. Borda e chart

- **Borda.** `console.<domínio>` vai inteiro para o Mado (`/`, `/t/*`, `/bff/*`, `/api/*`, `/assets/*`), pela Gateway API no SaaS (ADR 01) e pelo gateway do cliente no BYOC.
- **Chart.** `mado/deploy/chart`, o primeiro chart de serviço do workspace: Deployment (réplicas sem estado), Service, HTTPRoute opcional, Secret da KEK (BYOC), ConfigMap com as URLs dos produtos e a fonte do contrato, montagem da licença e do `tenants.json` quando `contract.source=file`, Job de migração.
- **Adiado no KUM-129, e feito depois** em `kumi-helm/charts/platform-mado`. O chart não foi feito neste card, por decisão do dono do produto.
- **BYOC.** O chart guarda-chuva ainda não existe em nenhum repositório. Quando existir, o Mado entra como dependência com `mado.enabled: true` por padrão. Criar o chart guarda-chuva não é escopo deste card.

### 12. O que o Mado não faz

- Não guarda dado de negócio, nem cache de ledger, nem preferências de tela (essas ficam no `localStorage`).
- Não personifica usuário, nem dá ao operador da Kumi caminho para dado de cliente: a área vem do `tid` e o produto já recusa o token errado (ADR 03, D8; ADR 42).
- Não muda nenhum serviço: é mais um cliente da `/v1`.

### 13. Ajustes do primeiro uso (aceito em 2026-12-17)

O primeiro uso local, com todos os serviços reais, levantou doze pontos. Os que são só defeito de tela (o botão "continuar no último tenant" que estoura a largura, as listas que só mostram o item criado depois do F5) não pedem decisão. Os outros têm alternativas e ficam decididos aqui.

**Restrição de todos:** o Mado não muda nenhum serviço (seção 12). O que só o Kagi, o Kanri, o Kura ou o Kiroku resolvem de verdade vira dependência, e o Mado faz o melhor possível até lá sem código que precise ser desfeito depois.

#### 13.1 Nome da pessoa no console

O app de console do Kagi lista só `Properties.scopes` nos `TokenFields`: o ID token e o `/api/userinfo` saem sem nome e sem email, e o `name` que sobra é o ID da pessoa.

| Opção | Complexidade | Cobre quem | Contra |
|---|---|---|---|
| A. O SPA lê `GET /v1/users/{sub}` pelo proxy | baixa (um hook) | quem tem `kagi:users:read` (o `tenant-admin`) | o operador e o auditor seguem vendo o ID |
| B. O BFF lê o mesmo endpoint no login e guarda na sessão | média | os mesmos de A | mais código no login, mesma limitação de escopo |
| C. O Kagi põe `DisplayName` e `Email` nos `TokenFields` do app de console | nenhuma no Mado | todos | mudança no Kagi |

**Decisão:** C como dependência, que é a fonte certa: o Mado já lê `displayName` e passa a ler `email` quando vierem. Até lá, A, porque o hook é o mesmo da auditoria (13.7) e não some quando C chegar: continua servindo para mostrar outras pessoas. B é descartada: tem a limitação de A com mais código.

#### 13.2 Nome do tenant

| Opção | Contra |
|---|---|
| A. O BFF tira o `name` do `GET /kanri/v1/tenant` que já lê para o contrato e devolve `tenant_name` no `/bff/me` | no BYOC (`MADO_CONTRACT_SOURCE=file`) o registro não tem nome |
| B. O SPA chama o Kanri de novo | segunda chamada para o mesmo dado; precisa de `kanri:tenant:read` exposto como operação |
| C. Nome da organização no Kagi | o nome do contrato é do Kanri (ADR 13); seria a segunda fonte |

**Decisão:** A. Sem nome (BYOC), o console mostra o ID; na área da plataforma, "Kumi".

#### 13.3 Atraso da projeção do Kura

A consulta do Kura lê uma projeção assíncrona: logo depois de criar, a lista ainda não tem o item e o detalhe responde 404.

| Opção | Complexidade | Contra |
|---|---|---|
| A. O SPA põe o item criado (a resposta do `POST`) no cache da lista e do detalhe, reconsulta a lista depois de um intervalo e repete o detalhe enquanto der 404 por alguns segundos | baixa | se a projeção atrasar mais que o intervalo, a reconsulta tira o item até a próxima |
| B. Consultar em laço até o item aparecer | média | mais requisições, e o laço precisa de limite e de tela de espera |
| C. Leitura com consistência forte (ler o que acabou de escrever) | nenhuma no Mado | o Kura não oferece |

**Decisão:** A. A resposta do `POST` já é o recurso completo; o cache só antecipa o que a projeção vai mostrar. C entra como dependência possível do Kura, sem card agora: o atraso medido no uso local foi abaixo de um segundo.

#### 13.4 Profiles

Os profiles são um catálogo fixo do Kagi (`identity/adapters/catalog/scopes.yaml`), sem API para criar. O Kagi também aceita dar `platform-operator` a alguém de um tenant de cliente: o token ganha escopos do Kanri, que só não servem porque o Kanri e o Mado conferem o tenant da plataforma.

- **Criar profiles** fica fora do console: é mudança no Kagi. Acesso sob medida para uma pessoa já existe com os escopos extras.
- **Seleção:** um multi-select (a pessoa pode ter mais de um profile) no lugar das caixas de marcar, com a descrição de cada um.
- **Filtro:** fora da área da plataforma, o console não oferece `platform-operator`. Esconder na tela não é a proteção: o Kagi recusar esse profile fora do tenant da plataforma entra como dependência.

#### 13.5 Entrar pela página do tenant, com email e senha

Cada tenant tem a sua página no console, `/t/<id>`: quem abre o link sem sessão vai direto para a tela de login do Kagi daquele tenant, que já aceita email e senha. Não é preciso descobrir o tenant pelo email: o endereço já diz qual é.

**Decisão:** `/t/<id>` é a entrada oficial de cada cliente. O operador copia o link na tela do tenant e ao criar a primeira pessoa (13.6); a raiz do console, com o campo de ID e o último tenant lembrado, fica só para quem chega sem o link. Descartado: guardar email e tenant no Mado, que passaria a ter cadastro de pessoa (seção 12). Um endereço por nome (`/t/acme`) depende de o Kanri ter um identificador legível do tenant; fica para depois, sem card.

#### 13.6 Pessoas de clientes criadas pelo operador

O operador que cria tenants e dá planos também cria as pessoas de um tenant: uma tela "Pessoas de clientes" no menu de operação, em que ele escolhe o tenant e cria a pessoa. É usual em SaaS B2B: o suporte faz o cadastro inicial e destrava o cliente que perdeu o único admin.

**O que pesa contra:** a ADR 03 (D8) não dá ao operador caminho para dado de cliente. Quem cria uma pessoa com senha conhecida pode entrar como ela e ver os dados do tenant. O Kagi não tem convite por email nem senha que expira no primeiro acesso.

| Opção | Complexidade | Contra |
|---|---|---|
| A. O BFF orquestra: `POST /v1/tenants/{id}/admin-apps` com o token do operador, `client_credentials` desse app, `POST /v1/users` no tenant e `DELETE /v1/apps/{id}` no fim | média | quatro chamadas sem transação; o segredo do app passa pelo BFF; o operador sabe a senha inicial |
| B. O Kagi cria a pessoa de um tenant numa chamada da plataforma, por convite | nenhuma no Mado | mudança no Kagi |
| C. Continuar por script | nenhuma | não é produto |

**Decisão:** A, com estes limites (substituída pelo ADR 29; a rota `admin-apps` foi removida do Kagi em 2026-12-22):

- Só cria, não lista nem muda as pessoas do tenant: ler a equipe do cliente é dado de cliente.
- Profiles possíveis: `tenant-admin` e `auditor`. Nunca `platform-operator`.
- Pede o segundo fator, como o ciclo de vida do tenant (seção 7).
- A senha inicial é gerada pelo console e mostrada uma vez, junto com o link `/t/<id>`. O operador não a escolhe.
- O app temporário é apagado no fim. O segredo dele fica só na memória da requisição, e uma nova tentativa recomeça do zero.
- O Kagi registra a criação na trilha dele, com o operador como autor.

B entra como dependência (convite por email, ou senha inicial que expira no primeiro acesso) e substitui A quando existir: só então o operador deixa de saber a senha. Continua faltando registrar a chave do console no tenant novo (`private_key_jwt`, seção 2): sem isso o cliente não entra no console, e isso segue com o Kagi.

#### 13.7 Autor e ação na auditoria

As entradas do Kiroku têm `actor.label`, que os produtos não preenchem; a tela mostra o ID. A ação aparece como o código (`plan.created`).

**Decisões:**

- **Autor:** a entrada deve levar o nome de quem agiu, gravado pelo produto que publica o evento. É o lugar certo, porque a trilha precisa valer mesmo depois que a pessoa for apagada. Fica como dependência dos produtos e do Kiroku.
- **Até lá:** a tela resolve o ID pelo mesmo hook de 13.1, com cache, para quem pode ler pessoas. Mostra só o nome; sem permissão, fica o ID.
- **Ação:** traduzida no i18n do console por código (`plan.created` → "Plano criado"). Um código sem tradução aparece como veio, para uma ação nova de um produto não sumir da tela.

#### 13.8 Fuso horário do ledger

| Opção | Contra |
|---|---|
| A. Select com busca sobre a lista IANA do navegador (`Intl.supportedValuesOf("timeZone")`), com o fuso do navegador já escolhido | lista longa, por isso a busca |
| B. Lista curta fixa (fusos do Brasil) | trava quem opera em outro país |
| C. Texto livre | é o que existe; o erro só aparece no Kura |

**Decisão:** A. O valor sai no formato que o Kura espera (`America/Sao_Paulo`).

### 14. O que ficou aberto depois da seção 13 (aceito em 2026-12-18)

Os pontos que dependiam de outros módulos foram decididos nas ADRs 26 a 29 e entram em três fases. Cada fase fecha com testes e commit local, e a próxima começa depois do uso local da anterior.

| Fase | O que entra | ADR | Repositórios |
|---|---|---|---|
| 1, segurança | Escopos e profiles só da plataforma recusados em tenant de cliente; só se concede o que se tem; login com a mesma mensagem para pessoa inexistente e senha errada; `409` para username repetido | 26 (parte B), 28 | kagi, mado |
| 1, segurança | O app de console de cada tenant confia no Mado sozinho (`KAGI_CONSOLE_JWKS_URI` e reconciliação); some o passo manual de `federated_credentials` | 29 (ponto C) | kagi, mado |
| 1, segurança | `name` nos tokens do console; produtores preenchem `actor_label`; nome do operador sai dos `details` assinados | 27 (fase 1) | kagi, libs, kanri, nagare, kiroku, mado |
| 2, onboarding | Senha temporária com troca obrigatória e prazo; API de onboarding da plataforma no lugar do app temporário; tela de convites | 29 (pontos A e B) | kagi, kagi/web, mado |
| 2, onboarding | Apelido do tenant (`/t/acme`) no Kagi, com alias e resolução pública | 28 (ponto A) | kagi, mado |
| 3, autonomia do cliente | Profiles do tenant, com tela no console | 26 (parte A) | kagi, mado |
| 3, autonomia do cliente | Projeção de diretório no Kiroku (`kagi.actor.*`) | 27 (fase 2) | libs, kagi, kiroku |
| 3, autonomia do cliente | "Encontre sua organização" por email | 28 (ponto B) | kagi, kagi/web, mado |

Fica fora, em card próprio: convite por email (29), renomear e apagar pessoa no Kagi (27), descoberta por domínio verificado (28) e o locale `pt` do console.

## Dependências fora do Mado

| Dependência | Situação no código | O que o Mado faz até lá |
|---|---|---|
| `amr` no access token do Kagi (ADR 16) | existe (`object/token_jwt.go`) | usa; o e2e confere |
| `PUT /v1/tenants/{id}` no Kagi | existe (`applyTenantState`) | nada a fazer |
| Logout do Kagi com retorno | existe; falta só a raiz do console em `KAGI_CONSOLE_REDIRECT_URIS` | configura no chart e no e2e |
| `private_key_jwt` no app de console (seção 2) | existe a partir da ADR 29 (`KAGI_CONSOLE_JWKS_URI`, aplicado no provisionamento e reconciliado na subida) | o e2e sobe o Kagi com a variável; nenhum passo manual |
| `prompt=login` ignora o MFA lembrado (seção 7) | existe; o e2e pede o código de novo no step-up | nada |
| Medição de uso no Kanri (`GET /v1/tenant/usage`) | **não existe** | a tela mostra plano, limites e `usage_blocked`, sem uso |
| OpenAPI do Kiroku | existe (`kiroku/api/openapi/kiroku.v1.yaml`) | copiado para `contracts/`; Auditoria no console |
| Step-up do Kanri pelo RFC 9470 | existe a partir da ADR 40 (`fresh_mfa`); `KANRI-0003` saiu | traduz o desafio do Kanri em `MADO-0001`, com o `max_age` |
| Leitura do pedido de encerramento em aberto no Kanri | **não existe** | quem pede vê o prazo na resposta; o outro operador vê sempre "Aprovar encerramento", e o Kanri recusa com `KANRI-0004` quando não há pedido |
| Chart do Mado (seção 11) | existe (`kumi-helm/charts/platform-mado`), usado pelo `kumi-gitops` | nada |
| Nome no token do app de console (13.1) | existe a partir da ADR 27 (claim `name`); o email fica fora (ADR 27, Respostas) | usa o nome do token; busca pelo proxy só o nome de outras pessoas |
| Recusar `platform-operator` fora do tenant da plataforma (13.4) | existe a partir da ADR 26 (`KAGI-0010`); o `GET /v1/scopes` já não lista esses itens para clientes | mostra o que o Kagi lista; um profile antigo que a pessoa ainda tem aparece para poder ser tirado |
| Convite, ou senha inicial que expira, ao criar pessoa pela plataforma (13.6) | existe a partir da ADR 42: convite por email, confirmado por um segundo operador | pede o convite ao Kagi; nenhuma senha passa pelo console |
| Nome do autor (`actor.label`) nos eventos de auditoria (13.7) | preenchido a partir da ADR 27 por Kagi, Kanri, Nagare e Kiroku com o claim `name`; o Kura ganha pelo join | usa o label; resolve pelo Kagi só quando falta |
| `POST /v1/users` com username repetido responder 409, não 500 (13.6) | existe a partir da fase 1 (ADR 24, seção 14) | mostra o detalhe do Kagi |
| Chart guarda-chuva do BYOC | **não existe** | o chart do Mado entra como dependência quando existir |

## Ataque à escolha

- **"O proxy genérico deixa passar o que não devia."** Só passa operação declarada, com permissão do contrato e escopo do token, e o produto continua sendo o dono da autorização (ADR 02). O BFF não amplia nada: no pior caso, repassa uma chamada que o produto recusa.
- **"Um XSS no console move dinheiro."** O XSS tem a sessão, presa a CSRF e ao step-up, e não tem token nem chave. A CSP estrita e o React sem `dangerouslySetInnerHTML` reduzem a superfície. É o motivo do BFF (ADR 05, item 8).
- **"`private_key_jwt` é mais complexo do que um segredo."** É uma chave que nunca sai do Transit no SaaS, e o Kagi já suporta. Um segredo compartilhado entre todos os tenants seria a primeira credencial da plataforma que vale para todo cliente.
- **"Copiar os contratos cria divergência."** A divergência existe de qualquer jeito, entre a versão do console e a do serviço instalado. Com a cópia ela é visível num job do CI e num PR, em vez de aparecer em produção.

## Consequências

- Um repositório novo (`mado`), o primeiro com Go e Node juntos, e o primeiro chart de serviço.
- A `kumi-auth` ganha o assinador de prova DPoP.
- O Kagi precisa de uma mudança pequena (`private_key_jwt` no app de console) antes de o console funcionar fora de teste.
- O operador da Kumi passa a operar pelo console; a API continua sendo o caminho para automação.

## Para depois

- Chart do Mado e a borda `console.<domínio>` (seção 11), adiados no KUM-129.
- Apelido legível do tenant na URL (`/t/acme`).
- Tela de uso, quando o Kanri medir.
- Português ligado nas traduções.
- Emissão de licença assinada pela tela, quando o Kanri tiver `POST /v1/licenses`.

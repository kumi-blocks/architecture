# 12: Nagare, piloto da API gerada do código, com rate limit e licença

- **Status:** Aceito em 2026-12-24 (proposto em 2026-12-17, KUM-116). Implementado. Pendente: o `/readyz` informativo da licença, que o `kumi-runtime` ainda não permite, e os headers de taxa no contrato do Nagare, que o Kura e o Mamori já declaram
- **Data:** 2026-12-17
- **Base:** ADR 10 (documentação de API code-first com huma), ADR 04 (rate limit e licença), ADR 02 (ordem fixa no produto), decisões do `05`
- **Completa:** o ADR 10 no que ele deixou para o piloto (D4: o Nagare migra antes do Kura)
- **Corrige:** o passo 6 do plano de migração do ADR 10 (`servers` com o prefixo do produto)

## Contexto

O ADR 10 decidiu o caminho: huma, `ExportSpec()`, snapshot commitado com teste de drift, erros do catálogo `kumi-core/errs` por rota com `kumi-openapi/apierr`, Swagger UI do `kumi-openapi/apidocs`. O ADR 04 decidiu rate limit no produto, depois do token, e licença verificada na partida e a cada hora. As libs `kumi-ratelimit` e `kumi-license` existem, mas nenhum produto as usa.

O Nagare (11 operações, 4 códigos `NAGARE-*`) hoje:

- tem o contrato escrito à mão (`api/openapi/nagare-webhooks.v1.yaml`) e o cliente gerado pelo oapi-codegen (`api/gen/go`), que só serve de tipo;
- tem o catálogo em `api/errors.yaml`, gerado pelo `errgen` em `api/gen/go/errcodes`;
- monta a `RoutePolicy` de um mapa escrito à mão (`httpkit.RoutePermissions`), sem ler o spec;
- valida o corpo à mão (`httpkit.DecodeBody`, `CheckLength`, `CheckOneOf`);
- tem uma rota fora do contrato, `GET /nagare/v1/ping`, sem token.

Ao migrar apareceram pontos que o ADR 10 não fechou. Este ADR registra cada um.

## Decisões

### 1. O prefixo do produto fica no caminho, não em `servers`

O passo 6 do ADR 10 manda `servers: https://api.kumi.dev/nagare`, mas as rotas do produto já são `/nagare/v1/...` (decisão 3 do `05`: a borda não corta o prefixo). Juntos, dariam `https://api.kumi.dev/nagare/nagare/v1/...`, uma URL que não existe.

| Opção | Spec | O que o binário registra | Custo | Veredito |
|---|---|---|---|---|
| **A. Prefixo no caminho** (escolhida) | `paths: /nagare/v1/...`, `servers: https://api.kumi.dev` | o mesmo caminho do spec | a regra do `check.sh` do repo de docs muda (abaixo) | **Escolhida** |
| B. Prefixo em `servers` com `humago.NewWithPrefix` | `paths: /v1/...`, `servers: .../nagare` | `/nagare/v1/...` | a chave `r.Pattern` (`GET /nagare/v1/...`) deixa de bater com o spec (`GET /v1/...`): a `RoutePolicy` do `kumi-auth` e o `Recorder` do `apierr` precisariam de uma opção de prefixo | Rejeitada |
| B'. Igual a B, com `http.StripPrefix("/nagare")` antes do mux | `paths: /v1/...` | `/v1/...` atrás do strip | o `instance` do problem perde o prefixo (`/v1/subscriptions` em vez do caminho pedido) e o mux interno deixa de ver o caminho real | Rejeitada |
| C. Como diz o ADR 10 | `paths: /nagare/v1/...`, `servers: .../nagare` | `/nagare/v1/...` | o "Try it out" e o playground do Mintlify chamam uma URL dobrada | Rejeitada |

**O que muda fora do Nagare:** o `check.sh` do `tools/examples/api-docs` deixa de exigir que o `servers[].url` termine com o `route_prefix`. Passa a exigir que, para cada servidor e cada caminho, o caminho do servidor somado ao da operação comece com o `route_prefix` uma vez só. O exemplo (`servers: .../exemplo`, `paths: /v1/...`) e o Nagare (`servers: https://api.kumi.dev`, `paths: /nagare/v1/...`) passam; a URL dobrada da opção C reprova.

### 2. Tipos, nomes de schema e pacotes

- Os tipos de entrada e saída ficam em `internal/webhooks/httpapi`, com o nome dos schemas de hoje (`Subscription`, `SubscriptionWithSecret`, `Delivery`, `DeliveryDetail`…), para o `oasdiff` mostrar só o que mudou de fato.
- Os pacotes `internal/webhooks/contract` e `internal/platform/contractkit` saem: o mapeamento do domínio para a resposta vai para o próprio `httpapi`.
- O snapshot passa a `api/openapi/nagare.v1.yaml` (o padrão `<serviço>.v1.yaml` do ADR 10). O nome antigo some.
- O `operationId` continua o de hoje (`listEventTypes`, `createSubscription`…). O huma não o capitaliza.
- Os textos da descrição geral (entrega, assinatura, retentativas, segredos) vão para `info.description` no código, iguais aos de hoje.
- O webhook de saída (`webhooks.event`, o POST que o Nagare faz no cliente) continua documentado: é declarado no código, em `OpenAPI().Webhooks`.

### 3. Validação: o schema valida, o handler só faz o que o schema não diz

A validação manual (`DecodeBody`, `CheckLength`, `CheckOneOf`, `ReadPathID`, `CheckQueryValues`) sai. O huma valida pelo schema antes do handler: tamanho, padrão, enum, `format: uuid`, `additionalProperties: false`.

No handler ficam só as regras que o schema não expressa:

- `PATCH` com ao menos um campo;
- `since` antes de `until` no replay;
- o filtro de tipo de evento que não casa com nenhum tipo (`NAGARE-0002`), que depende do catálogo.

**Mudanças de comportamento aceitas** (não há cliente em produção):

| Antes | Agora | Por quê |
|---|---|---|
| `errors[].field` = `url` | `body.url`, `path.subscription_id`, `query.limit` | é o local que o huma informa; diz de onde veio o campo. O formato do campo não está no schema, então não é quebra de contrato |
| `?cursor=` vazio: 400 | vazio é o mesmo que ausente | o huma não distingue os dois sem ler a query crua; não vale o código |
| erro de validação do huma: 422 | 400 `KUMI-0001` | o `apierr` mapeia 422 para `KUMI-0001`, cujo status é 400: o mesmo de hoje |

### 4. Erros: catálogo em Go e a cadeia do Nagare

- `internal/errcodes` define `NAGARE-0001` a `NAGARE-0004` com `errs.Define`. Os códigos, nomes, status e títulos são os do `api/errors.yaml`.
- **Cadeia (todas as rotas):** a `DefaultChain()` do `apierr` mais `KUMI-0003` (`module_not_contracted`). O `kumi-tenancy` responde 403 `KUMI-0003` quando o tenant não contratou o Nagare, e a `DefaultChain()` não o inclui. O Nagare passa `apierr.WithChain`. **Para a lib:** pôr `KUMI-0003` na `DefaultChain()` junto com a migração do Kura (KUM-117), que regrava o snapshot dos dois e do exemplo de uma vez.
- **Por rota:** `KUMI-0005` nas rotas com id no caminho; `KUMI-0011` nas listas; `NAGARE-0001` e `NAGARE-0002` na criação e na alteração; `NAGARE-0003` na criação; `NAGARE-0004` no retry; `KUMI-0017` na criação (seção 5).
- **`KUMI-0016` (`usage_limit_reached`) não entra.** O Nagare não tem operação medida (ADR 04, seção 4) e o `tenancy.Tenant` ainda não tem `usage_blocked`.

### 5. Licença: o que ela bloqueia no Nagare

O ADR 04 diz que, vencida, a licença recusa "a criação de ledger, de app e de webhook" e a migração de upgrade, e nunca o caminho do dinheiro.

| Operação | Com licença vencida | Por quê |
|---|---|---|
| `POST /subscriptions` (criar webhook) | **403 `KUMI-0017`** | é a criação administrativa que o ADR 04 nomeia |
| `PATCH`, `DELETE` da assinatura | segue | mexe no que já existe; recusar deixaria o cliente sem desligar um endpoint |
| rotação de segredo | segue | recusar seria punir com risco de segurança |
| retry e replay de entregas | segue | recupera entregas de eventos do caminho do dinheiro |
| leituras | segue | — |
| entrega dos eventos (workers) | segue | é o caminho do dinheiro do lado do cliente |
| `platform-nagare migrate up` | **recusa** | é o upgrade (`RequireActive` antes de migrar) |

**Como a rota e o spec ficam juntos:** uma função do `httpapi` faz as duas coisas na mesma operação: declara `KUMI-0017` com `apierr.Declare` e põe o `checker.RequireActive` como middleware huma da operação. Não há como uma rota bloquear sem documentar, nem documentar sem bloquear. O bloqueio roda depois do token, do escopo e do tenant (o middleware do huma roda dentro do `authMux`): quem não tem token recebe 401, não descobre o estado da licença.

**Na partida, em todo modo de execução** (api, worker, all): licença ausente, inválida ou de outro produto derruba o processo (`license.NewChecker`). Licença vencida sobe. A releitura de hora em hora (`LICENSE_CHECK_EVERY`) roda como `app.NewPollingLoop`, no lado da API ou do worker conforme o modo. A métrica `kumi.license.days_remaining` é registrada.

**Chaves confiáveis em desenvolvimento.** O `trusted_keys.json` do `kumi-license` está vazio até a chave do Kanri existir, então nenhum binário sobe com licença. Opções:

| Opção | Risco | Veredito |
|---|---|---|
| Modo "sem licença" por variável | É o segundo modo que o `05` (decisão 6) proíbe; o cliente BYOC liga a variável | Rejeitada |
| Arquivo de chaves extra por variável em todo binário | A chave vem do chart, e o cliente troca (o ADR 04 rejeita) | Rejeitada |
| **Build tag `kumi_dev`** no `kumi-license`: só um binário compilado com a tag aceita chaves extras de `LICENSE_DEV_TRUSTED_KEYS_FILE` | A imagem de release é compilada sem a tag e ignora a variável; quem tem o fonte já pode trocar o binário (ADR 04, "Relógio") | **Escolhida** |

`license.LoadTrustedKeys()` passa a ser a entrada dos produtos: as chaves embutidas e, só com a tag, as do arquivo. `make run` compila com `-tags kumi_dev`; o `Dockerfile` não.

**O que fica de fora:** o `/readyz` informativo da licença. O `kumi-runtime` só tem checagem que deixa o pod não pronto, e o ADR 04 diz que a licença vencendo não pode fazer isso. Ficam o log e a métrica. O provisionamento de schema de tenant novo também não consulta a licença: segue o Hashira, que é a decisão comercial.

### 6. Rate limit no Nagare

- `auth.NewMiddleware(..., auth.WithRateLimit(ratelimit.NewMiddleware(...)))`: o passo 4 da ordem do ADR 02, depois do token, do escopo e do tenant. Chave `tid:nagare`.
- Adaptador por `RATELIMIT_BACKEND` (`memory` padrão, `valkey` no SaaS, ADR 04). Falha do Valkey é falha aberta.
- **De onde vem a taxa:** o `tenancy.Tenant` ainda não tem `rate` (trabalho do `kumi-tenancy` em outra sessão). Até lá, a política é a padrão da configuração (`RATELIMIT_DEFAULT_RPS`, `RATELIMIT_DEFAULT_BURST`, `ratelimit.NewStaticPolicy`). Sem taxa configurada, não há limite, como no BYOC sem `rate` do ADR 04. Quando o `Tenant` tiver `rate`, a troca é só o `PolicyFunc` no bootstrap.
- Vale para todas as operações do spec. A página de docs e as rotas desconhecidas não passam pelo limite (só verificam o token).
- `KUMI-0012` já está na cadeia. **Para a lib:** o `apierr` não documenta os headers `Retry-After`, `RateLimit` e `RateLimit-Policy` da resposta 429; o spec antigo documentava. Fica para o `apierr` (nota para o KUM-117), sem bloquear o piloto.

### 7. Swagger UI e rotas fora do spec

- Montado em `/nagare/v1/docs` pelo `apidocs`, com o spec do `ExportSpec()`.
- `API_DOCS_MODE`: `protected` por padrão (D3 do ADR 10), `public` para BYOC que queira, `off`. O `protected` só verifica o token (`Verifier.VerifyAuthorization`); as rotas de docs não estão no spec, então não passam pela `RoutePolicy`.
- Rota desconhecida sob `/nagare/v1/` continua exigindo token antes do 404 (não dá para listar rotas sem credencial), agora pelo mesmo verificador das docs.
- O `GET /nagare/v1/ping` sai: era a única rota fora do contrato, sem token, e ninguém a usa. A saúde é o `/healthz` e o `/readyz` do servidor de admin.

### 8. Gates

| Gate | Onde | Quando |
|---|---|---|
| Drift: `TestCommittedSpecIsWhatTheCodeServes` (`-update` regrava) | `internal/webhooks/httpapi` | `go test -short` |
| Política de rota sai do spec: `TestRoutePolicyComesFromTheGeneratedSpec`, com os 11 padrões e os 4 escopos de hoje | idem | `go test -short` |
| Superfície CQRS: GET é `query`, o resto `write` | idem | `go test -short` |
| Contrato de erros: todo código do catálogo do Nagare é declarado por alguma rota (`FindUndocumented`) | `internal/webhooks/httpapi` | `go test -short` |
| Contrato de erros: o `apierr.Recorder` em volta do router reprova a rota que responde um código que não declara (`FindUndeclared`), com os caminhos de erro de cada rota exercitados | `tests/integration` | testes de integração |
| Licença: criação recusada com licença vencida e o resto segue | unitário (gate) e integração (rotas) | os dois |
| Licença: sem licença ou sem chave não sobe, vencida sobe, `migrate up` recusa vencida | unitário (`bootstrap`) | `go test -short` |
| Rate limit: 429 `KUMI-0012` com headers, por tenant, depois do escopo | unitário e integração, os dois com o adaptador em memória; o adaptador Valkey é testado no `kumi-ratelimit` | os dois |
| Lint (vacuum) e quebra (oasdiff) sobre o snapshot | `make api-lint`, `make api-breaking` (`kumi-apitools`); no CI, `.github/workflows/openapi.yml` chama o `openapi-publish.yml` com `route-prefix: /nagare` | local e CI |
| Equivalência (passo 7 do ADR 10): `oasdiff breaking` do YAML escrito à mão contra o gerado | uma vez, na migração | resultado abaixo |

Resultado da equivalência, com o oasdiff fixado no `kumi-apitools`: 6 erros e avisos de `allOf`, todos aceitos.

- 4 erros são `additionalProperties: false` nos corpos de entrada. Os handlers escritos à mão já recusavam campo desconhecido; o spec agora diz isso.
- 2 erros são `minLength: 1` no `url` do POST e do PATCH. Uma URL vazia já era recusada pelo handler.
- Os avisos de `allOf` vêm das respostas de erro, que agora são o `Problem` do `apierr` em vez da composição escrita à mão. O corpo é o mesmo.
- Os schemas pequenos (`Id`, `EventTypeFilter`, `WebhookURL`, `SubscriptionStatus`, `DeliveryStatus`) passam a ser inline. Muda o documento, não o fio.
- O `minProperties: 1` do corpo do PATCH some do spec, porque o huma não o gera a partir de struct. O handler continua recusando o corpo vazio (decisão 3).

### 9. O que sai do repositório

`api/gen` inteiro (cliente, `errcodes`, config do oapi-codegen), `api/errors.yaml`, o YAML escrito à mão, `httpkit/auth.go` (mapa de escopos), a validação manual do `httpkit`, `contract` e `contractkit`. No `Dockerfile`, a cópia de `api/gen/go`; no `release.yml`, o prefixo de tag `api/gen/go`. O Nagare não tem `api/proto` (só o Kura tinha). O `Makefile` continua incluindo o `kumi-apitools` só para `api-lint` e `api-breaking`.

## Ataque à escolha

1. **"Com o prefixo no caminho, o spec do Kura e do Nagare não parecem o exemplo."** O exemplo não tem prefixo de produto. O produto que serve sob prefixo próprio (decisão 3 do `05`) tem o prefixo no contrato, e a regra nova do `check.sh` aceita os dois formatos.
2. **"Trocar `errors[].field` quebra cliente."** Não há cliente em produção, e o formato do campo não está no schema. Quem decide pelo `code` continua certo.
3. **"A build tag abre um buraco."** Só o binário compilado com a tag lê o arquivo extra; a imagem não tem a tag. Quem compila o próprio binário já passa por cima de qualquer checagem local (ADR 04 aceita: o contrato garante).
4. **"Rate limit com política padrão para todos os tenants é injusto."** É o mesmo número para todos até o registro do tenant ter `rate`. Sem configuração, não limita. Não há um segundo caminho no código: muda só a função que lê a política.
5. **"A licença vencida devia barrar mais operações."** O ADR 04 nomeia a criação. Barrar rotação ou desligamento de endpoint aumentaria risco para o cliente, não protegeria a Kumi.
6. **"A cadeia do Nagare diverge da `DefaultChain()`."** Diverge num código (`KUMI-0003`), escrito como ajuste da lib para fazer junto com o Kura, para não regravar o snapshot do exemplo e do Kura duas vezes.

## Para o card do Kura (KUM-117)

- Usar a mesma forma: prefixo no caminho, `servers: https://api.kumi.dev`.
- `KUMI-0003` na `DefaultChain()` do `apierr` (regravar os snapshots do Kura, do Nagare e do exemplo juntos).
- Documentar os headers do 429 no `apierr`.
- `Idempotent-Replayed` e `Retry-After` como campos `header:` na saída; o Nagare não tinha nenhum dos dois.
- Licença: criação de ledger com o mesmo helper que declara e bloqueia; `migrate up` com `RequireActive`.
- `/readyz` informativo: precisa de um tipo de checagem informativa no `kumi-runtime`.
- Validação de `format: uuid` e de `additionalProperties: false` vem do huma; o local do erro muda para `body.<campo>`.

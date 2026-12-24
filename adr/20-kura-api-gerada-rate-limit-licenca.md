# 20: Kura, API gerada do código, com rate limit e licença

- **Status:** Aceito em 2026-12-24 (proposto em 2026-12-17, KUM-117). Implementado. Pendente: a medição de latência sob carga
- **Data:** 2026-12-17
- **Base:** ADR 10 (documentação de API code-first com huma), ADR 12 (piloto no Nagare), ADR 04 (rate limit e licença), ADR 02 (ordem fixa no produto), ADR 16 (DPoP e MFA nos escopos de dinheiro)
- **Completa:** o ADR 12 na seção "Para o card do Kura"
- **Ajustado por:** `21` (o Hashira sai), `32` (escopo próprio para o estorno; o tenant pode desligar o segundo fator, e o DPoP continua obrigatório) e `42` (`callers` e `tenant` em cada escopo; a taxa vem do contrato).

> **Atualização (2026-12-22):** toda escrita que recebe `Idempotency-Key` guarda e repete a resposta, com a regra das rotas de dinheiro, na mesma transação da escrita (`internal/idempotency`). Fora do dinheiro a chave é opcional, porque o que é único (nome, código, documento, `alias`, `external_id`) já barra a segunda criação. Voltam ao contrato dessas rotas o `Idempotent-Replayed`, o `KUMI-0008` e o `KUMI-0009`. De titular só o id fica guardado: a repetição devolve o titular como está agora, para nome e documento existirem num lugar só. O worker `holds` apaga as chaves vencidas. O `409` `KUMI-0006`, que tinha três sentidos, fica só para concorrência; valor único já usado é `KURA-0025` e leitura atrás de `min_version` é `KURA-0026`.

## Contexto

O ADR 12 fez o piloto no Nagare (11 operações) e deixou ajustes de lib e decisões para o Kura. O Kura antes desta mudança:

- 46 operações em duas superfícies (`write` e `query`, `KURA_API_SURFACES`), cinco módulos (`catalog`, `holders`, `fees`, `ledger`, `projection`);
- contrato escrito à mão (`api/openapi/kura-ledger.v1.yaml`, 3,8 mil linhas, com exemplos por operação), servidor gerado pelo oapi-codegen (`api/gen/go`, `ServerInterface`), protos que ninguém consome (`api/proto`) e o catálogo `api/errors.yaml` gerado em `api/gen/go/errcodes`;
- política de escopo num mapa escrito à mão e validação manual do corpo (`DecodeBody`, `CheckLength`, `CheckPattern`);
- uma rota fora do contrato, `GET /kura/v1/ping`, sem token;
- o `go.mod` dependia de `github.com/kumi-blocks/kura/api/gen/go`, que só resolvia por `replace` local;
- rate limit e licença ainda não existiam no Kura.

O card pede o mesmo resultado do piloto, com uma spec gerada equivalente à atual ou com cada diferença explicada aqui.

## Decisões

O que o piloto decidiu vale igual no Kura: prefixo do produto no caminho, `servers: https://api.kumi.dev`, snapshot commitado com teste de drift, política de rota lida do spec gerado, `API_DOCS_MODE`, `kumi_dev` para as chaves de licença em desenvolvimento, rate limit com chave `tid:kura` e política padrão da configuração. Abaixo, só o que é diferente ou novo.

### 1. Tipos num pacote compartilhado, não por `httpapi`

| Opção | Contra | Veredito |
|---|---|---|
| Tipos dentro de cada `httpapi`, como no Nagare | `Account`, `Transaction` e `Route` aparecem em respostas de três módulos e nos eventos da projeção; cópias divergem e o huma registraria dois schemas com o mesmo nome | Rejeitada |
| **`internal/apitypes`**, um pacote só, com os nomes do contrato antigo (`LedgerId`, `ExternalId`, opcionais como ponteiro) | Um pacote grande; nenhum módulo é dono dele | **Escolhida** |

Os pacotes `contract` (domínio → corpo) e `contractkit` ficam, agora sobre `apitypes`; no Nagare eles saíram porque não havia evento compartilhado. Os enums têm `Schema()` (o huma os põe inline), `Metadata` e `AccountsByParam` dizem seus limites no `Schema()`, `Date` é um dia (`format: date`) em JSON e em parâmetro.

As leituras da projeção respondem os bytes guardados no read model, como antes. `apitypes.Stored[T]` é esses bytes, documentado como `$ref` de `T`, e as listas cruas documentam o schema de lista do contrato (`LedgerList`, `AccountList`…). Os 26 GETs apontam para os mesmos schemas que antes.

### 2. Uma operação é um valor, e os textos vieram do contrato antigo

Cada módulo declara suas operações em `internal/<módulo>/httpapi/operations.go` como `httpkit.Operation{ID, Method, Path, Tags, Scope, Status, Summary, Description, Response, Errors, IdempotencyKey}`. Um `httpkit.Register` só monta a operação: escopo, superfície pelo método, `apierr.Declare` dos erros, exemplos, middlewares, span e log de falha 5xx. Os arquivos foram gerados uma vez a partir do YAML antigo, então summary, description, operationId, parâmetros e os códigos de `x-kumi-error-codes` são os mesmos. Os exemplos de requisição e resposta ficam em `httpkit/examples.yaml`, embutido, por `operationId`.

O `info.description` também é o antigo (`httpkit/description.md`), com três acréscimos: o parágrafo do DPoP e do MFA (ADR 16), o local dos campos nos erros e `query.<parameter>` no erro de filtro vazio.

### 3. Duas superfícies, um spec

`bootstrap.ExportSpec()` registra as operações dos cinco módulos com casos de uso nulos e devolve o documento das duas superfícies. Cada processo registra só os módulos da sua superfície (`ListWriteRoutes`, `ListQueryRoutes`), mas monta a política de escopo do spec inteiro. Uma operação da outra superfície cai no 404 genérico, que pede token antes, como já acontecia. O `ExportSpec` fica no `bootstrap` (o único pacote que importa todos os módulos), com o subcomando `core-kura openapi` e os testes de contrato.

### 4. O que o contrato antigo garantia e continua garantido

| Regra | Como fica |
|---|---|
| `Idempotency-Key` obrigatório nas escritas de dinheiro responde `400 KUMI-0007`, não um erro de validação genérico | middleware da operação (`IdempotencyKey: true`), antes de o huma ler a requisição |
| Filtro de query vazio (`?holder_id=`) é `400 KUMI-0001` com `KUMI-0010`, nunca "sem filtro" | middleware da API inteira, com o campo `query.<nome>` |
| `409` de leitura atrás de `min_version` traz `Retry-After: 1` | `httpkit.ToRetryable` nas leituras e um hook que documenta o cabeçalho no `409` dos GETs |
| `Idempotent-Replayed: true` no replay | campo `header:` `*bool` nas saídas do `ledger` (só ele faz replay); ausente quando não é replay. Um hook tira o `null` do schema do cabeçalho |
| `minProperties: 1` nos PATCH | `TransformSchema` nos tipos de requisição (o Nagare perdeu isso; o Kura não) |
| `putFeePackage` responde `200` ou `201` | `Status` dinâmico na saída e o `201` documentado com o mesmo schema |
| Cabeçalhos `RateLimit`, `RateLimit-Policy` e `Retry-After` documentados | opção nova `apierr.WithRateLimitHeaders()` (ajuste de lib pedido pelo ADR 12) |
| Regras que o schema não expressa (fuso IANA, valor positivo que cabe em int64, CPF/CNPJ, regras de `route_code` com `legs`/`amount`/`accounts`, chaves de `accounts`) | no handler, com `httpkit.FieldErrors` e o campo nomeado pelo local |

### 5. Licença: só a criação de ledger

O ADR 04 nomeia "a criação de ledger, de app e de webhook" e o upgrade. No Kura:

| Operação | Licença vencida | Por quê |
|---|---|---|
| `POST /kura/v1/ledgers` | **403 `KUMI-0017`** | é a criação administrativa que o ADR 04 nomeia para o Kura |
| lançamentos, holds, estornos, agendamentos, simulação de tarifa | segue | é o caminho do dinheiro |
| contas, holders | segue | abrir conta para um cliente novo do cliente é o onboarding dele, parte do caminho do dinheiro |
| ativos, rotas, pacotes de tarifa, limite de cheque especial | segue | configuram um ledger que já existe; desligar uma rota ou corrigir uma tarifa pode ser a resposta a um incidente |
| leituras | segue | — |
| `core-kura migrate up` | **recusa** | é o upgrade (`RequireUpgradeLicense`) |

`createLedgerOperation.WithLicense(gate)` declara `KUMI-0017` e põe o bloqueio como middleware da mesma operação, como no piloto. O processo não sobe sem licença válida para `kura`, em todo modo de execução; vencida, sobe. Para os testes que sobem o processo inteiro, `bootstrap.Run` aceita `WithLicenseVerifier`.

### 6. Rate limit

Igual ao piloto: `auth.WithRateLimit` como passo 4 do ADR 02, chave `tid:kura`, `RATELIMIT_BACKEND` `memory` ou `valkey` com falha aberta, política padrão da configuração até o registro do tenant ter `rate`. Vale para as 46 operações; docs e rotas desconhecidas só verificam o token.

### 7. DPoP e MFA nas rotas de dinheiro (ADR 16)

O ADR 16 ("O que cada produto liga") pede ao produto a origem pública das provas e o anúncio no contrato.

| Opção para o contrato | Contra | Veredito |
|---|---|---|
| Manter `bearerAuth` e só descrever o DPoP no texto | O spec diria que `Bearer` serve, e a lib recusa `Bearer` nessas rotas; o SDK gerado mandaria o header errado | Rejeitada |
| `bearerAuth` e `dpopAuth` juntos no mesmo requisito | Em OpenAPI isso é "os dois ao mesmo tempo", que não existe | Rejeitada |
| Marca própria (`x-kumi-moves-money`) | É a segunda lista que o ADR 16 (D1) rejeitou | Rejeitada |
| **Esquema próprio `dpopAuth` (`type: http`, `scheme: DPoP`, registrado pela RFC 9449) nas operações cujo escopo está em `auth.MoneyPermissions`** | A política de rota passa a ler dois esquemas | **Escolhida** |

- **Uma lista só:** o `httpkit.Build` escolhe o esquema por `auth.IsMoneyPermission(op.Scope)`, então a lista continua sendo a da `kumi-auth`. As 7 operações são `createTransaction`, `reverseTransaction`, `createScheduledTransaction`, `cancelScheduledTransaction`, `createHold`, `cancelHold` e `commitHold`.
- **Política:** `auth.NewRoutePolicyFromOpenAPI(spec, "bearerAuth", "dpopAuth")`. A lib passa a aceitar esquemas extras, de forma variádica (o Nagare não muda), e continua exigindo um escopo só, num esquema só, por operação.
- **401:** nas 7 operações, o 401 documenta `WWW-Authenticate` com os três desafios que a lib responde: `DPoP error="invalid_token"` (token não vinculado ou enviado como `Bearer`), `DPoP error="invalid_dpop_proof"` (prova ausente, de outro método, URL ou origem, ou repetida) e `DPoP error="insufficient_user_authentication"` (RFC 9470, token de pessoa sem `mfa` no `amr`). O código continua `KUMI-0002`.
- **Origem:** o router passa `auth.WithProofVerifier(auth.NewProofVerifier(cfg.Auth.ReadProofConfig()))`, então `AUTH_DPOP_ORIGINS` e `AUTH_DPOP_WINDOW` valem. Antes o middleware usava a configuração padrão e as variáveis eram ignoradas. Sem `AUTH_DPOP_ORIGINS` vale o `Host`, o que serve no `local` (o cliente chama o Kura direto). Atrás da borda, o valor é a origem pública, que muda por instalação: fica no chart, não no `config/dev.env`.
- **Prova repetida em outra réplica:** a idempotência já cobre, como diz o ADR 16 (item 5).

### 8. O que sai

`api/gen` (servidor e cliente Go, `errcodes`, Java), `api/proto`, `api/errors.yaml`, o YAML escrito à mão, o mapa de escopos e a validação manual do `httpkit`, a rota `GET /kura/v1/ping` (os testes esperam o 404 genérico; a saúde é `/healthz` e `/readyz` do admin). No `Dockerfile`, a cópia de `api/gen/go`; no `release.yml`, o prefixo `api/gen/go` e o `setup-buf`. O `go.mod` não tem mais `kura/api/gen/go` nem o `oapi-codegen` direto; o `kin-openapi` fica, só no teste de conformidade. O `kumi-hashira-client` continua (KUM-126).

### 9. Ajustes de lib

No `kumi-openapi/apierr`: `KUMI-0003` na `DefaultChain()` (o Nagare já passava a cadeia com ele, então seu snapshot não muda; o do exemplo `service-go` foi regravado), `WithRateLimitHeaders()`, o trace id da requisição nos erros do huma, e o campo obrigatório ausente passa a ser nomeado por ele mesmo (`body.name`), não pelo objeto que o contém (`body`). No `kumi-testkit/authtest`: tokens ligados a DPoP (`SetBoundToken`), porque o ADR 16 exige DPoP nos escopos de dinheiro e os testes do Kura tinham quebrado com isso. Na `kumi-auth`: `NewRoutePolicyFromOpenAPI` aceita esquemas extras (decisão 7).

### 10. Gates

| Gate | Onde |
|---|---|
| Drift: `TestCommittedSpecIsWhatTheCodeServes` (`make openapi` regrava) | `internal/platform/bootstrap`, `go test -short` |
| Política de rota sai do spec, com os 46 padrões e os 19 escopos de antes | idem |
| Superfície: GET é `query`, o resto `write` (`make api-lint`) | idem |
| Só `POST /kura/v1/ledgers` declara `KUMI-0017` | idem |
| Todo código do catálogo é declarado por alguma rota (`FindUndocumented`) | idem |
| Licença: sem licença ou de outro produto não sobe, vencida sobe, `migrate up` recusa vencida | `bootstrap`, `go test -short` |
| Rate limit: 429 `KUMI-0012` com cabeçalhos, por tenant, depois do escopo | `httpkit` (unitário) e `tests/integration` |
| Licença vencida: `POST /ledgers` é 403 `KUMI-0017`; lançamento e conta seguem; renovada, volta | `tests/integration` |
| `dpopAuth` em exatamente as operações de `auth.MoneyPermissions` (7), com `WWW-Authenticate` no 401 | `bootstrap`, `go test -short` |
| Rota de dinheiro: `Bearer`, token vinculado sem prova e prova de outra origem são 401; token de pessoa sem `mfa` é 401 `insufficient_user_authentication`; com `mfa`, ou de app, passa; a prova assinada para a origem de `AUTH_DPOP_ORIGINS` vale com o `Host` interno | `tests/integration` |
| Toda rota exercitada nos testes de integração só responde códigos que declara (`apierr.Recorder` em volta de cada router) | `tests/integration` |
| Conformidade: cada operação responde, em sucesso e em erro, o que o snapshot documenta (status, corpo, cabeçalhos), com o `kin-openapi` | `tests/integration` |
| Lint (`vacuum`, nota 100) e quebra (`oasdiff`) do snapshot; no CI, `openapi.yml` com `route-prefix: /kura` | local e CI |

## Equivalência

`oasdiff breaking` do YAML antigo contra o gerado, com o oasdiff fixado no `kumi-apitools`: **36 erros e 1715 avisos**, todos aceitos.

- **29 erros, `additionalProperties` de `true` para `false`** nos corpos e objetos de requisição (16 corpos, 13 objetos aninhados como `legs/items` e `fees/items`). O servidor antigo já recusava campo desconhecido ("is not a known field"); o spec agora diz isso.
- **7 erros, `api-security-removed`:** as operações de dinheiro trocam `bearerAuth` por `dpopAuth` (decisão 7). O ADR 16 já recusava `Bearer` nelas.
- **1715 avisos de `allOf`** nas respostas de erro: são o `Problem` do `apierr` (o `allOf` com o enum de códigos da operação) no lugar das respostas compartilhadas escritas à mão. O oasdiff compara ramo a ramo; o corpo é o mesmo.

O `oasdiff changelog` mostra ainda, sem quebra:

- 32 schemas pequenos (`Id`, `Amount`, `AssetCode`, enums…) passam a ser inline. Muda o documento, não o fio.
- Cabeçalhos documentados que o servidor nunca enviava saem: `Retry-After` nas escritas (só as leituras o mandavam) e `Idempotent-Replayed` em `putFeePackage`, `updateRoute` e `setOverdraftLimit`, que não fazem replay.
- Pela mesma razão saem `409` e `422` de idempotência (`KUMI-0008`, `KUMI-0009`) de oito escritas do catálogo, de holders e de fees: elas aceitam `Idempotency-Key`, mas só o `ledger` guarda e repete respostas.
- `accounts` nas respostas de agendamento ganha `maxProperties: 100`, o mesmo limite da requisição.

## Mudanças no contrato público

1. **Local do campo nos erros:** `errors[].field` passa a dizer onde está o campo: `body.legs[0].amount`, `query.limit`, `path.account_id`, `header.Idempotency-Key`. O `code` não muda.
2. **Mensagens de validação:** as regras que o schema cobre respondem com a mensagem do huma ("unexpected property", "expected value to be one of …"). Status e códigos (`400 KUMI-0001` com `KUMI-0010` por campo) são os mesmos. O `asset` num lançamento por rota é recusado como campo desconhecido, em `body.asset`, sem a mensagem "comes from the route template"; para `legs` com rota a mensagem continua.
3. **`KURA-0013`** (valor que não cabe em 64 bits) nomeia o campo com o local.
4. **Cursor:** os filtros que entram no cursor usam a forma canônica (UUID minúsculo, horário RFC 3339 com nanos). Um cursor emitido antes com um UUID em maiúsculas deixaria de valer; não há cliente em produção.
5. **Escopos de dinheiro** exigem token DPoP e, para pessoa, MFA (ADR 16). As 7 operações trocam `bearerAuth` por `dpopAuth` e documentam o `WWW-Authenticate` do 401. O `oasdiff` marca essa troca como 7 quebras (`api-security-removed`): é o comportamento que o ADR 16 já impôs no fio, agora escrito.
6. **`GET /kura/v1/ping`** deixa de existir.
7. **Corpo das leituras da projeção:** mesmo JSON, agora compactado e com `\n` no fim (encoder do huma).

Nada disso quebra cliente que decida pelo `code`, que é o que o contrato promete.

## Ataque à escolha

1. **"Gerar `operations.go` do YAML antigo é contrabandear o contrato escrito à mão."** Foi uma vez, na migração. Daqui em diante a fonte é o Go; o YAML antigo saiu do repositório. Ganhou-se textos e exemplos idênticos, que é o que torna a equivalência verificável.
2. **"Um `apitypes` compartilhado volta a ser o pacote gerado com outro nome."** Ele é escrito em Go e é a fonte do schema; não há gerador nem `replace`. O que ele não é: dono de regra. As regras ficam nos handlers e no domínio.
3. **"A licença vencida devia barrar contas, ativos e rotas."** Barrar contas para quem já é cliente para o onboarding dos clientes dele, que é o caminho do dinheiro. Barrar rotas e tarifas impede responder a um incidente. O ADR 04 nomeia a criação de ledger; ficar nela é o que menos fere o cliente e ainda impede crescer sem renovar.
4. **"Exemplos num YAML embutido podem divergir do schema."** O vacuum valida os exemplos contra o schema no snapshot, e `TestEveryDocumentedExampleBelongsToAnOperation` reprova exemplo de operação que não existe.
5. **"Mudar o campo dos erros quebra cliente."** Não há cliente em produção, o formato do campo não está no schema, e o mesmo foi feito no Nagare.
6. **"Remover os 409/422 de idempotência do catálogo esconde um comportamento."** O servidor nunca os respondia nessas rotas; o `apierr.Recorder` reprova qualquer rota que responda um código que não declara, então, se um dia responderem, o teste pega.
7. **"A primeira publicação vai acusar quebra."** O `openapi-publish` compara com a versão publicada e vai ver os 29 `additionalProperties` e as 7 trocas de esquema de segurança. A release que publica este contrato pode usar a regra de minor enquanto 0.x, ou `allow-breaking` uma vez; o comportamento no fio não mudou.

## Para depois

- **KUM-126 (isolamento), feito no `21`:** o `kumi-hashira-client` seguia no Kura. O que facilita: a API não lê mais o tenant por conta própria; ele chega só pelo `tenancy.Resolver` que o `bootstrap` passa ao router (`APIRouterConfig.Resolver`), e os handlers não sabem de onde ele veio. Trocar o Hashira por outra origem, ou mudar o isolamento, é trocar o resolver e os stores, sem tocar no contrato nem nos handlers.
- A regra "`at` no futuro" das leituras: está no contrato (`400` `KUMI-0001`), mas o código ainda não a aplica.
- Erros de `limit` e `cursor` vindos de `page.ParseRequest` ainda usam o nome da lib de página, sem o local `query.`.
- O deploy do Kura passa a precisar do segredo da licença montado (`LICENSE_FILE`), como o Nagare.
- O chart do Kura precisa definir `AUTH_DPOP_ORIGINS` com a origem pública da borda; sem ela, se a borda reescrever o `Host`, toda prova DPoP é recusada.

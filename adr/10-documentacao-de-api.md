# 10: Documentação de API

- **Status:** Aceito em 2026-12-17 (decisões D1 a D5 no fim)
- **Data:** 2026-12-17
- **Nota (2026-12-19):** a publicação no repo de docs segue a ADR 38. Os Apps de CI, docs, GitOps e release viraram um GitHub App só da organização, com os secrets de org `KUMI_APP_ID` e `KUMI_APP_PRIVATE_KEY`; onde este texto cita `KUMI_RELEASE_APP_*` ou `KUMI_DOCS_APP`, vale esse App.
- **Base:** ADR-0009 (contrato no serviço, `kumi-apitools`), ADR-0019 (docs públicas no Mintlify), ADR-0028 (release), ADR 08 (eventos: JSON Schema e AsyncAPI a partir do schema da API)
- **Revê:**
  - ADR-0009 na fonte do contrato: o OpenAPI passa a ser **gerado do código** (code-first), não escrito à mão;
  - ADR-0019 no modo de juntar os contratos: os serviços empurram, em vez de o repo de docs buscar.
- **Restrição:** nenhum SaaS externo além do Mintlify, já aprovado
- **Revisto pelo ADR 38 em 2026-12-19:** seção 7 (workflow, repo `kumi-blocks/kumi-api-docs`, versionamento), D1 e "publicação só no release". A publicação passa a ser no push para a `develop`.

## Contexto

Hoje o Kura e o Nagare são design-first:

- o contrato é um YAML escrito à mão (`api/openapi/*.v1.yaml`);
- o oapi-codegen gera tipos e servidor (`api/gen/go`);
- o `errgen` gera o catálogo de erros (`api/gen/go/errcodes`) a partir de `api/errors.yaml`;
- o `kumi-apitools` gera clientes Java (`api/gen/java`);
- o `contract.go` lê a spec embutida para rota, escopo e `x-kumi-surface`;
- o `kumi-auth` monta a `RoutePolicy` do contrato (`NewRoutePolicyFromOpenAPI`).

O `kumi-api-docs` antigo monta o produto buscando cada bloco na tag, com docsgen e uma página por operação.

O que falta:

1. o contrato sair do código, com o código como única fonte;
2. cada rota declarar seus códigos de erro no OpenAPI;
3. uma doc unificada que cada serviço alimenta, com gate de drift, lint, quebra e changelog;
4. Swagger UI por serviço, na rota dele (`/kura/v1/docs`), servido pelo binário e sem CDN.

**Achado que pesa contra o design-first atual:** a spec que o oapi-codegen embute (`GetSpec()`) não é o contrato. Ele capitaliza o `operationId` (`listAccounts` vira `ListAccounts`) e remove `required: false`. O gate de drift deste ADR, rodado contra o Kura, acusou a diferença. Ou seja, o binário já não serve o que está commitado.

### Opções avaliadas para Go

| Opção | Fonte do contrato | OpenAPI | Validação | Spec no binário | Fato e fonte |
|---|---|---|---|---|---|
| **huma v2** (escolhida) | tipos Go (structs com tags) | 3.1 (3.0 por `Downgrade()`) | do próprio schema, antes do handler; campo desconhecido rejeitado (`additionalProperties: false` por padrão) | `api.OpenAPI().YAML()` | código lido em `huma/v2@v2.41.0`: `registry.go` (`AllowAdditionalPropertiesByDefault`), `api.go` (`/docs` carrega Scalar/Stoplight do unpkg, por isso desligamos), `Operation.Security`, `Metadata`, `Extensions`, `OnAddOperation`, `NewErrorWithContext` substituível. [repo](https://github.com/danielgtaylor/huma) |
| swaggo/swag | comentários no código | só Swagger 2.0 | nenhuma | arquivo gerado por CLI | comentário e código divergem sem erro de compilação; 2.0 não tem `oneOf`/3.1. [README](https://github.com/swaggo/swag) |
| Fuego | tipos Go | 3 | por tags | sim | modelo parecido com o huma, comunidade e API menores; erros sem gancho equivalente ao `NewErrorWithContext`. [repo](https://github.com/go-fuego/fuego) |
| ogen (design-first) | YAML | 3.0; 3.1 não declarado | gerada | `SpecJSON` | o Kura usa 3.1. [repo](https://github.com/ogen-go/ogen) |
| oapi-codegen (atual, design-first) | YAML | 3.0 e 3.1 | nenhuma no servidor gerado | `GetSpec()`, que **difere** do YAML | issue de 3.1 aberta (#2567). [repo](https://github.com/oapi-codegen/oapi-codegen) |

O design-first só ganharia por "revisar o contrato antes do código". O code-first com snapshot commitado (seção 3) mantém essa revisão: o diff do YAML aparece no PR. Não há motivo forte para ficar no design-first.

**Lerian (referência):** `docs.lerian.studio` roda no Mintlify. O repo do Midaz deixou de ser público (404), então **não deu para confirmar** se ainda usam swaggo nem se têm gate de drift. O clone local (v1.8) serve um YAML escrito à mão com `gofiber/swagger` em `/v1/swagger/*`. Fontes: [docs.lerian.studio](https://docs.lerian.studio), `~/projects/professional/midaz/common/net/http/doc.go`.

## Decisão

### 1. Go: code-first com huma

- A API é declarada com `huma.Register`, com tipos de entrada e saída.
- O roteador é o `net/http.ServeMux` (`humago`). O huma registra `"MÉTODO /prefixo/path"`, o mesmo formato de `r.Pattern`.
- `NewConfig()` desliga `DocsPath`, `OpenAPIPath` e `SchemasPath` do huma; a UI vem do `kumi-openapi/apidocs` (seção 8).
- Cada operação leva:
  - `Security: [{bearerAuth: [<um escopo>]}]`;
  - `Extensions["x-kumi-surface"]` (`query` ou `write`) para o Envoy.
- O serviço expõe `ExportSpec() ([]byte, error)`: monta a API num mux descartável e devolve `OpenAPI().YAML()`. O mesmo `ExportSpec()` alimenta:
  - o subcomando `<binário> openapi`, que o CI usa;
  - a `RoutePolicy` do `kumi-auth`;
  - o Swagger UI.

**Como o `NewRoutePolicyFromOpenAPI` passa a ler o spec gerado:**

```go
spec, err := httpapi.ExportSpec()
policy, err := auth.NewRoutePolicyFromOpenAPI(spec, "bearerAuth")
```

Nada muda no `kumi-auth`:

- ele já aceita YAML e exige um escopo por operação;
- a chave `"MÉTODO /path"` bate com o `r.Pattern` que o humago registra;
- o `authMux` do exemplo (envolve cada `HandleFunc` com `authenticate`) é o mesmo papel do `contractMux` de hoje.

Exemplo completo: `kumi-blocks/tools/examples/service-go`.

### 2. Java: code-first com springdoc

- springdoc-openapi 3.3.0 (Spring Boot 4; a linha 2.x é para Boot 3), OpenAPI 3.1, chaves ordenadas.
- Escopo por `@Operation(security = @SecurityRequirement(name = "bearerAuth", scopes = "..."))`.
- A UI vem do webjar, sem CDN: `/v1/docs/ui`, com o documento em `/v1/docs/openapi`.
- O openapi-generator **deixa** de gerar servidor. Clientes Java, quando houver consumidor, são gerados do spec publicado.

Exemplo completo: `kumi-blocks/tools/examples/service-java`. Verificado com `mvn test`.

Diferença conhecida: o springdoc não marca `required` nem `additionalProperties: false` sozinho. O serviço Java precisa de `@Schema(requiredMode = REQUIRED)` ou de um `OpenApiCustomizer`.

### 3. Gate de drift: snapshot commitado

- O serviço commita `api/openapi/<serviço>.v1.yaml`, gerado.
- Um teste do serviço falha se o código servir outra coisa:
  - Go: `TestCommittedSpecIsWhatTheCodeServes`, com `-update` para regravar;
  - Java: `ContractTest`, com `-Dopenapi.update=true`.
- O workflow repete o gate:
  - roda o `export-command` (`go run ./cmd/<svc> openapi`, ou o teste Java com `-Dopenapi.export`);
  - compara a saída com o snapshot, de forma semântica (`yq sort_keys`).
- O publicado é a saída do código, não o arquivo do repo.

Assim, a revisão do contrato continua no PR, como no design-first, mas não existe mais um YAML que o código possa contradizer.

### 4. Códigos de erro no OpenAPI de cada rota

**Catálogo:** fica onde já está, `kumi-core/go/errs` (`errs.Define(code, name, status, grpc, title)`), com RFC 9457 `application/problem+json`. Os produtos definem os próprios códigos em Go (`internal/errcodes`, com `errs.Define`), no lugar do `errors.yaml` mais o errgen.

**Módulo novo `kumi-openapi`** (`github.com/kumi-blocks/libs/kumi-openapi/go`), uma lib só com dois pacotes: `apidocs` (seção 8) e `apierr`. O `apierr` não define código nem corpo de erro: usa os `errs.Definition` do `kumi-core` e do serviço e serializa o `errs.Problem`. O catálogo continua único no `kumi-core/errs`, sem mexer nele:

| Peça | Efeito |
|---|---|
| `Install(api, catalog)` | todo erro do huma sai em problem+json com `code`; registra o schema `Problem`, com `trace_id` (D5); grava o catálogo em `x-kumi-errors` |
| `Declare(op, ErrInsufficientFunds, ...)` | os erros próprios da operação; código fora do catálogo dá panic no registro |
| Cadeia comum | entra sozinha em toda rota: `KUMI-0001` (validação), 401 (`KUMI-0002`, `KUMI-0013`), 403 (`KUMI-0004`), 429 (`KUMI-0012`), 500 e 503 (`DefaultChain()`, todos do `kumi-core/errs`) |
| No spec, por status | `allOf[Problem, {code: enum}]`, um exemplo por código; `x-kumi-error-codes` ordenado na operação; sem a resposta `default` do huma |
| Erro sem código | o status vira o código genérico; 5xx sem `detail`; erros de validação viram `errors[]` com `KUMI-0010` |

**Teste de contrato:**

- **Recorder:** `apierr.NewRecorder()` envolve o handler nos testes de integração e registra os códigos respondidos por `r.Pattern`.
- **`FindUndeclared(spec)`:** falha se uma rota respondeu um código que não declara.
- **`FindUndocumented(spec, catalog...)`:** falha se um código do catálogo do serviço não é declarado por nenhuma rota.

**Java:**
- `@RestControllerAdvice` com `ProblemDetail` e o catálogo em `enum`;
- `@DeclaredErrors` por operação;
- um `OperationCustomizer` do springdoc gera o mesmo formato (`allOf`, `enum`, exemplos, `x-kumi-error-codes`, `x-kumi-errors`);
- o mesmo teste, com `BEST_MATCHING_PATTERN`.

**Na doc unificada:** o `build-nav.sh` gera:
- `services/<svc>/errors.mdx`: tabela rota → códigos e o catálogo do serviço;
- `erros.mdx`: o catálogo completo, com os serviços que usam cada código.

O `check.sh` do repo de docs reprova:
- código citado em rota e ausente de `x-kumi-errors`;
- o mesmo código com status ou título diferente entre serviços.

### 4.1. Classe de auditoria da operação (ADR 23)

Uma operação de leitura que devolve dado sensível (titular, saldo, extrato, a própria trilha) leva `x-kumi-audit: sensitive`. A `kumi-auth` lê a marca junto com o escopo, ao montar a `RoutePolicy`, e um valor diferente de `sensitive` reprova o contrato. Sem a marca, a leitura é comum. O produto tem um teste que reprova uma rota com dado de titular sem a marca.

### 5. Lint: vacuum

Vacuum, com o `config/vacuum.yaml` do `kumi-apitools`, que é compatível com Spectral. Já está fixado com sha256 (v0.43.0) e não precisa de Node. O Spectral e o Redocly CLI pediriam Node no CI de todo serviço.

### 6. Breaking: oasdiff

O oasdiff (v1.44.0, já fixado) roda contra a versão **publicada** em `services/<serviço>/openapi.yaml`.

- Quebra reprova, a menos que haja `allow-breaking: true` (major, ou minor em 0.x, ADR-0028).
- O `oasdiff changelog -f markdown` vira a entrada do changelog.

Fontes: [breaking changes](https://github.com/oasdiff/oasdiff/blob/main/docs/BREAKING-CHANGES.md), [formatos](https://github.com/oasdiff/oasdiff/blob/main/docs/OUTPUT-FORMATS.md).

### 7. Repo unificado `kumi-blocks/api-docs`: o serviço empurra

O esqueleto está em `tools/examples/api-docs`. Por serviço, em `services/<serviço>/`:

- `openapi.yaml`;
- `service.yaml` (título, `route_prefix`, versão, commit);
- `changelog.mdx` (uma `<Update>` por versão, a mais nova primeiro);
- `errors.mdx`, gerado;
- `guides/*.mdx`, opcional.

O `docs.json` é gerado: o `docs.base.json` mais uma aba por serviço com Guias, Referência (grupo `openapi`: o Mintlify gera uma página por operação) e "Mudanças e erros".

O `check.sh` do repo confere:

- se a navegação e as páginas de erro estão em dia;
- se os arquivos obrigatórios existem;
- o vacuum;
- se `servers[].url` termina com o `route_prefix`;
- os erros (seção 4);
- se algum `operationId` se repete entre serviços.

Também rodam `mint validate` e `broken-links`.

**Workflow** (`tools/.github/workflows/openapi-publish.yml`, `workflow_call`):

- em todo PR do serviço (para a `develop` e para a `main`), só export, gate de drift, lint e oasdiff. Nada é publicado no PR nem na `develop`;
- **a publicação só acontece no merge para a branch de release.** A branch de release é a `main` da `release-pipeline.yml` (ADR-0028): o PR `develop` → `main` com título `Release X.Y.Z`. No merge dele, o workflow repete as conferências e abre o PR `docs: <serviço> <X.Y.Z>` no repo de docs, com a versão tirada do título;
- o template recusa publicar em qualquer outro evento: o job de publicação só roda em `pull_request` `closed`, com merge, na `release-branch` (padrão `main`). O serviço não tem como pedir publicação num PR comum.

A autenticação é pelo GitHub App de release (`KUMI_RELEASE_APP_*`, D1), instalado também no repo de docs com `contents` e `pull-requests` de escrita; o token é pedido só para o repo de docs. O token vive só em variável de ambiente do processo (`GIT_CONFIG_*`, `GH_TOKEN`), nunca em arquivo nem no `.git/config`.

O PR de docs entra sozinho quando o CI do repo de docs fica verde (`auto-merge` ligado por padrão, D2).

**Versionamento:**

- a publicada é a da última release;
- o histórico fica no changelog e no git;
- `/v2` é outro contrato e outra aba.

### 8. Swagger UI na rota do serviço

**Go:** pacote `apidocs` do `kumi-openapi` (`github.com/kumi-blocks/libs/kumi-openapi/go/apidocs`).

- `swagger-ui-dist` 5.36.0 via `go:embed`, baixado por script com o `sha512` do npm conferido. Nenhum CDN em runtime.
- CSP `default-src 'none'`, sem script inline; validador externo desligado.
- URLs relativas: funciona sob o prefixo do produto (`/kura/v1/docs`), que a borda não corta.
- "Try it out" desligado por padrão.

**Java:** o webjar do springdoc. A página dele tem script inline, então a CSP precisa de `'unsafe-inline'` em `script-src`.

| Cenário | Padrão | Por quê |
|---|---|---|
| SaaS | `protected`: exige token (D3) | A documentação pública é a unificada, no portal; a página do serviço é para quem já tem acesso à API |
| BYOC | pública na rede do cliente | A borda é do cliente; `API_DOCS_MODE=off` ou `protected` esconde |
| Serviço sem rota na borda | `off` | Nada para mostrar fora do cluster |
| `protected` | middleware que só verifica o token (`Verifier.VerifyAuthorization`) | Para quem chama com bearer (CLI, curl). As rotas de docs não estão no spec, então a `RoutePolicy` responderia 403. Para pessoas, o caminho é o portal |

## Plano de migração do Kura e do Nagare (não executado)

O Kura tem 46 operações e 91 schemas; o Nagare tem 11 e 24. O Nagare vai primeiro, para validar o caminho (D4).

### Passos por serviço

1. **Catálogo em Go:** `internal/errcodes` com `errs.Define`, a partir do `api/errors.yaml` (24 códigos no Kura, 4 no Nagare). Os imports de `api/gen/go/errcodes` (4 no Kura, 1 no Nagare) passam a apontar para ele.
2. **Tipos:** os tipos do `ledgerrest` (43 imports no Kura) e do `webhooksrest` (3 no Nagare) viram structs de entrada e saída do huma em `internal/<domínio>/httpapi`. Os nomes dos schemas são mantidos (o huma usa o nome do tipo), para o oasdiff mostrar só o que mudou de fato.
3. **Handlers:** passam de `ServerInterface` para `huma.Register`, com `apierr.Declare` e os mesmos escopos de hoje. O `x-kumi-surface` vira `Extensions`. O teste `TestContractSurfacesFollowTheMethod` lê o `ExportSpec()`.
4. **Comportamentos a preservar:**
   - `DisallowUnknownFields` vira `additionalProperties: false` (padrão do huma);
   - `Idempotent-Replayed` e `Retry-After` viram campos `header:` na saída;
   - problem+json com `code` vem do `apierr.Install`.
5. **Roteador:** o `contract.go` e o `contractMux` saem. O `httpkit.NewRouter` usa o `authMux` mais `auth.NewRoutePolicyFromOpenAPI(ExportSpec())`.
6. **`servers`:** passa a `https://api.kumi.dev/kura` no Kura e `https://api.kumi.dev/nagare` no Nagare (o `check.sh` do repo de docs reprova sem o prefixo). As rotas já são `/kura/v1/...` e `/nagare/v1/...`, e os escopos `kura:*` e `nagare:*`.
7. **Equivalência:** antes de apagar o YAML antigo, rodar `oasdiff breaking` do YAML atual contra o `ExportSpec()`. A migração só termina sem quebra, ou com cada diferença aceita por escrito.
8. **Snapshot e testes:** commitar o snapshot; criar os testes de drift, de política e o Recorder nos testes de integração; ligar o workflow `openapi-publish`.
9. **Swagger UI:** montar o `kumi-openapi/apidocs` em `/v1/docs`, com `API_DOCS_MODE`.

### Destino das pastas `api/`

| Pasta | Destino | Motivo |
|---|---|---|
| `api/openapi/*.v1.yaml` | fica, mas **gerado** (snapshot do `ExportSpec()`) | revisão no PR e gate de drift |
| `api/gen/go` (incluindo `errcodes`) | sai | tipos e handlers passam ao huma; o catálogo passa a `internal/errcodes` |
| `api/errors.yaml` | sai | o catálogo é Go (`errs.Define`); o spec carrega `x-kumi-errors` |
| `api/gen/java` | sai | nenhum consumidor Java hoje; um cliente Java, se for preciso, é gerado do spec publicado |
| `api/proto` (só Kura) | sai | ver abaixo |

**Quem importa `kura/api/gen/go` ou `nagare/api/gen/go` como cliente:** ninguém. Um grep em `nagare`, `libs`, `kagi` e `tools` voltou vazio. O substituto é o spec publicado no repo de docs; clientes são gerados dele quando aparecer um consumidor.

**Protos.** Decisão do usuário: os serviços não geram nem guardam `.proto`.

- **O que existe:** só `kura/api/proto/kumi/kura/ledger/v1/ledger.proto`, que gera `ledger.pb.go` e `ledger_grpc.pb.go`.
- **Quem usa:**
  - nenhum código de `internal/` ou `cmd/` do Kura importa o pacote gerado;
  - `grpc` aparece só como dependência indireta no `go.mod`;
  - nenhum outro repo importa.
- **ADR 08:** os eventos usam JSON Schema e AsyncAPI a partir do componente OpenAPI. O C4 (Protobuf com Buf) foi rejeitado, então o proto também não serve para eventos.
- **O que sai do Kura:**
  - `api/proto`;
  - os `.pb.go` gerados;
  - a dependência indireta de grpc, depois do `go mod tidy`.
- **O que sai do `kumi-apitools`**, quando nenhum serviço usar mais:
  - o `API_PROTO_DIR` em `mk/api.mk` (`buf lint`, `buf format`);
  - o bloco do `generate-go.sh` (`buf generate`) e o do `breaking.sh` (`buf breaking`);
  - `config/buf.yaml`;
  - `PROTOC_GEN_GO*` em `versions.mk`.
- **Futuro:** se um dia houver gRPC ou eventos em protobuf, os `.proto` ficam num repositório único (`kumi-blocks/protos`), versionado e consumido pelos serviços.

### O que muda no `kumi-apitools`

Depois da migração, Kura e Nagare não usam mais `api-generate`, `api-generate-java`, `api-check-gen` nem o `errgen`. Ficam:

- `api-lint` (vacuum sobre o snapshot);
- `api-breaking` (oasdiff contra a última tag);
- `vacuum` e `oasdiff`, que o workflow instala.

O `errgen`, a geração Java e o proto podem ser removidos numa release do `kumi-apitools` quando nenhum serviço os chamar.

## Consequências

- **Kura e Nagare:** a migração é trabalho de várias PRs e depende do passo 7 (equivalência) para não quebrar clientes.
- **Nenhum App novo:** o App de release (D1) precisa ser instalado no repo de docs, com `contents` e `pull-requests` de escrita. Os serviços já têm os secrets `KUMI_RELEASE_APP_*` pela esteira de release.
- **Docs só na release:** o que está na `develop` não aparece no portal até a próxima release. O gate de drift e o oasdiff continuam em todo PR.
- **`KUMI-0016` e `KUMI-0017`:** ainda não estão no `kumi-core` do `develop`; estão no trabalho do `kumi-ratelimit` e do `kumi-license`. Quando entrarem no `errs`, as duas definições entram no `DefaultChain()` do `apierr`; até lá, o serviço que já os responde passa `WithChain`.
- **Java:** o catálogo comum (`KUMI-*`) vive em Go, e as libs Java foram removidas. O primeiro produto Java precisa de um jeito de receber esse catálogo.
- **Actions desligado na org:** nada roda até ligar. Foi provado localmente:
  - `scripts/openapi/test.sh` (drift, lint, breaking, publish, páginas de erro e os casos de reprovação);
  - testes do `kumi-openapi` (`apidocs` 95,3%, `apierr` 96,1%), com golangci-lint limpo;
  - exemplo Go: testes de contrato, `check.sh` sem drift e lint ok;
  - exemplo Java: `mvn test` e `check.sh` sem drift e lint ok;
  - `mint validate` e `broken-links` no esqueleto;
  - a página do Swagger UI no navegador, sob `/kura`, sem erro de CSP e sem requisição externa;
  - actionlint e shellcheck.

## Decisões aprovadas

- **D1. App de publicação:** reusar o GitHub App de release (`KUMI_RELEASE_APP_*`), com permissão no repo de docs. Não há `KUMI_DOCS_APP`.
- **D2. Merge do PR de docs:** entra sozinho com o CI do repo de docs verde (`auto-merge` ligado por padrão), como no ADR-0028.
- **D3. Swagger UI no SaaS:** o de cada serviço exige token (`protected`). A documentação pública é a unificada, no portal.
- **D4. Ordem da migração:** o Nagare migra para o huma antes do Kura.
- **D5. `trace_id`:** entra agora no `Problem` documentado (o `errs.Problem` já tem o campo).
- **Publicação só no release:** a doc só é publicada no merge do PR de release na `main`. PRs e `develop` só rodam lint, oasdiff e o gate de drift.

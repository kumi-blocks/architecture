# 26: Profiles do tenant no Kagi e profiles só da plataforma

- **Status:** Aceito em 2026-12-18 (KUM-129), com as respostas no fim
- **Data:** 2026-12-18
- **Base:** ADRs 03, 14, 21 e 24 (seção 13.4); achados do uso local do console (ADR 24, seção 13).
- **Ajusta:** `24` seção 13.4 e a tabela de dependências.
- **Emenda (2026-12-22, ADR 42):** `kagi:tenants:write` virou `kagi:tenants:apply` (o Kanri aplica o estado) e `kagi:domains:release` (um operador libera um domínio), e `kagi:tenants:onboard` virou `kagi:tenants:invite`. A checagem da concessão olha também quem pode usar o escopo (regras 7 a 10 do `42`).
- **Conjunto:** as ADRs 26 a 29 respondem juntas aos pontos que ficaram abertos depois da seção 13 da ADR 24.

## Contexto

Dois pontos do primeiro uso do console (ADR 24, seção 13.4):

- **A.** "Eu não consigo criar profiles." Os profiles são um catálogo fixo embutido no binário.
- **B.** Num tenant de cliente, o console deixa dar `platform-operator`. O Mado só esconde na tela; o Kagi aceita.

### O que o código faz hoje (lido)

- `kagi/kagi/identity/adapters/catalog/scopes.yaml` + `catalog.go`: módulos (com `block`) e escopos, e três profiles (`tenant-admin`, `platform-operator`, `auditor`). Sem marca de "só plataforma"; a restrição está só no texto da descrição ("platform operators only").
- `kagi/kagi/identity/domain/catalog.go`: `Catalog` com `ValidateScopes`, `ValidateProfiles`, `FindProfile`, `ComputeEffectiveScopes(profiles, scopes)` (união dos escopos dos profiles com os avulsos) e `ListAudiences`. `NewCatalog` exige `tenant-admin`.
- `kagi/kagi/identity/command/users.go`: `CreateUser` e `UpdateUserAccess` chamam `validateAccess(catalog, profiles, scopes)`, que só confere se o nome existe no catálogo. Nenhuma checagem de tenant: **um tenant de cliente pode receber `platform-operator` e os escopos `kanri:*`, `kagi:tenants:write`, `kagi:keys:*`**. Quem segura hoje é o Kanri (confere tenant da plataforma) e os comandos de chave/tenant do Kagi (`keys.go:31`, `tenants.go:187`, `apps.go:110` comparam com `Settings.PlatformTenantID`).
- `kagi/kagi/identity/command/apps.go`: `CreateApp` e `ReplaceAppScopes` validam só contra o catálogo; o mesmo buraco vale para apps M2M.
- `kagi/kagi/identity/adapters/casdoor/users.go`: o usuário guarda `kumi_profiles` (nomes) e `kumi_scopes` (os escopos **efetivos**, já calculados) como propriedades no Casdoor; o token lê `Properties.kumi_scopes` (`apps.go:79`). Ou seja, o efetivo é materializado na escrita, não calculado na emissão.
- `kagi/kagi/identity/command/tenants.go`, `ReconcileProfiles`: na subida, percorre todos os tenants provisionados, recalcula o efetivo de cada usuário pelo catálogo e grava `user.scopes_recomputed` (ator `kagi`, canal `worker`) quando muda. É o mecanismo que já propaga mudança de profile.
- `kagi/kagi/identity/domain/tenant.go` + migração `00003_kanri_tenants.sql`: o Kagi guarda `tenants.products text[]` e `version` vindos do Kanri (`PUT /v1/tenants/{id}`, `ApplyTenantState`, audita `tenant.products_updated`). Os nomes de produto são os mesmos dos `block` do catálogo (`kura`, `nagare`, `kiroku`; `kanri/internal/commercial/domain/plan.go`, `IncludedProducts = nagare, kiroku`). **Hoje `products` não é usado para nada além de ser guardado.** O tenant da plataforma e um Kagi sem Kanri ficam com `products = []` e `version = 0` (`ProvisionTenant.ensureRegistered`).
- `kagi/kagi/kumi/claims.go`: na emissão, o token cruza `scope` pedido com `kumi_scopes` concedido e monta `aud` pelos blocos; não olha produto contratado nem tenant da plataforma. O gate de produto contratado fica em cada produto (`KUMI-0003 module_not_contracted`, ADR 25 seção 3).
- Dados do Kagi: Postgres próprio (goose, `kagi/kagi/migrations/identity`), `audit_log` com RLS por `kumi.tenant_id` e `FORCE`, `tenants` sem RLS (dado de plataforma). Identidade fica no Casdoor. ADR 14 já preferiu "tabela do Kagi" a patch no upstream.
- Auditoria: `Deps.finish` grava `audit_log` e, na mesma transação, o fato `kagi.audit.recorded.v1` no outbox (`adapters/postgres/events.go`, `writeAuditFact`), que o Kiroku consome. `target_type` tem CHECK na tabela do Kagi (migração 00002); no Kiroku é texto livre.
- HTTP: `httpapi/identities.go`, `registerCatalog` expõe `GET /v1/scopes` (qualquer token de tenant usável) direto do `Catalog`; cada operação declara um escopo; erros em `errcodes/errcodes.go` (último `KAGI-0009`).
- Mado (`.wt/kum-129/mado`): `web/src/routes/org/AccessPicker.tsx` filtra `platform-operator` fora da área da plataforma; `internal/console/domain/people.go` fixa `ClientProfiles = tenant-admin, auditor` para "Pessoas de clientes" (ADR 24, 13.6). O proxy só conhece operações do `contracts/kagi.v1.yaml` copiado (`make contracts`, ADR 24 seção 3).
- ADR 24, tabela de dependências: "Recusar `platform-operator` fora do tenant da plataforma (13.4) — **não existe**". ADR 03 D8: nenhuma credencial de plataforma age em tenant de cliente, e vice-versa.

### Forças

- B é **segurança** (defesa em profundidade e higiene de token: um token de cliente não deve carregar `kanri:*`). A é **produto**.
- Cada módulo vendido sozinho: o Kagi precisa funcionar sem Kanri (sem lista de produtos confiável).
- Convenções: catálogo é YAML embutido; regra no `domain`, orquestração no `command`, porta no `domain/ports.go`, adaptador Postgres em `adapters/postgres`, erro novo em `errcodes`.

---

## Parte B: profiles e escopos só da plataforma

### Opção B1: marca no catálogo por escopo, regra no domínio, aplicada em toda concessão

`scopes.yaml` ganha `platform_only: true` no escopo. O profile é "só plataforma" se tiver algum escopo só plataforma (derivado, não declarado; `NewCatalog` não precisa de regra extra, e não há como as duas marcas divergirem). `domain.Catalog` ganha `CheckGrantable(scopes []string, platform bool) error`, e um helper que expande profiles. Os comandos que concedem (`CreateUser`, `UpdateUserAccess`, `CreateApp`, `ReplaceAppScopes`, e o futuro CRUD de profiles) passam `tenantID == Settings.PlatformTenantID`. `ComputeEffectiveScopes` num tenant de cliente descarta escopos só plataforma, e o `ReconcileProfiles` limpa quem já tem.

| Dimensão | Avaliação |
|---|---|
| Complexidade | Baixa |
| Custo | ~1 dia no Kagi, 1 erro novo, sem migração |
| Escalabilidade | Nenhum custo em tempo de execução |
| Familiaridade | Mesmo padrão de `ValidateScopes` e das checagens de `PlatformTenantID` que já existem |

**Prós:** a marca está no fato verdadeiro (o escopo); vale para usuário e app; um profile novo com escopo de plataforma fica marcado sozinho; o `GET /v1/scopes` pode expor `platform_only` para a SPA filtrar sem nome fixo.
**Contras:** a regra precisa ser chamada em cada comando que concede (quatro hoje); esquecer num comando novo reabre o buraco (mitigado por teste de tabela no `command`).

### Opção B2: marca só no profile (`platform_only: true` em `platform-operator`)

| Dimensão | Avaliação |
|---|---|
| Complexidade | Baixa |
| Custo | Menor que B1 |
| Escalabilidade | Igual |
| Familiaridade | Igual |

**Prós:** mínima.
**Contras:** não fecha o buraco: os mesmos escopos `kanri:*` continuam concedíveis como escopos avulsos ou em app M2M. Rejeitada.

### Opção B3: filtrar na emissão do token (`kumi/claims.go`)

**Prós:** um ponto só, pega qualquer caminho de concessão.
**Contras:** o pacote `kumi` não conhece o tenant da plataforma nem o catálogo (precisaria de env nova); a concessão continua aceita e aparece no console como se valesse; erro silencioso. Serve como terceira camada no futuro, não como a regra. Rejeitada como principal.

### Decisão B: **B1**

- Erro novo `KAGI-0010 scope_platform_only`, 403, "Scope or profile only for the platform tenant" (403 e não 400: a requisição é válida, o tenant é que não pode; mesmo raciocínio do `KUMI-0003`). Declarado nas operações de usuário, app e profile.
- Comando, não handler: o handler não sabe do tenant da plataforma; o `command` já tem `Settings.PlatformTenantID` e é onde estão as outras checagens de plataforma.
- `GET /v1/scopes` passa a devolver `platform_only` por escopo e por profile e, para quem não é do tenant da plataforma, **omite** os itens só plataforma (o tenant do cliente não precisa nem saber deles). O tenant da plataforma vê tudo.
- Dados existentes: o `ReconcileProfiles` da subida passa a calcular o efetivo com a regra do tenant, então quem tem `platform-operator` num tenant de cliente perde os escopos no próximo deploy (fica o nome no `kumi_profiles`, sem efeito; o console mostra e permite tirar). Auditado como `user.scopes_recomputed`, que já existe.

---

## Parte A: profiles definidos pelo tenant

### Opção A1: tabela `profiles` no Postgres do Kagi, por tenant, com RLS; sistema continua no YAML

- Profiles de sistema (YAML) e profiles do tenant (tabela) convivem; nome de sistema é reservado.
- O efetivo continua materializado no usuário (como hoje). Mudar um profile do tenant recalcula os usuários do tenant que o têm.

| Dimensão | Avaliação |
|---|---|
| Complexidade | Média |
| Custo | Migração, porta, adaptador, 4 comandos, 1 query, 5 rotas, recálculo com retentativa; tela no Mado. Ordem de 1,5 a 2 semanas somando Kagi e Mado |
| Escalabilidade | Recálculo é O(usuários do tenant) via `ListUsers` do Casdoor; tenants de console têm dezenas a centenas de pessoas, aceitável |
| Familiaridade | Mesmo padrão de `audit_log` (RLS) e de `ReconcileProfiles` |

**Prós:** dado do Kagi no banco do Kagi (ADR 14, ADR 07); isolamento por RLS igual aos produtos; não mexe no upstream; o token continua igual (lê `kumi_scopes`), então nada muda em `kumi/claims.go` nem nos produtos.
**Contras:** o recálculo escreve no Casdoor fora da transação do Postgres: precisa de um marcador de pendência e retentativa para não ficar usuário com efetivo velho.

### Opção A2: usar `Role`/`Permission` do Casdoor por organização

**Prós:** a entidade já existe no upstream, com tela no `web-old`.
**Contras:** o modelo do Casdoor (casbin, permissão por recurso/ação) não é o catálogo de escopos da Kumi; precisaria de tradução nos dois sentidos e de o token ler roles, ou seja, patch no fluxo de emissão do upstream, que a ADR 06/14 evita. Mais acoplamento ao fork. Rejeitada.

### Opção A3: só o catálogo (YAML), com profiles novos entregues pela Kumi

**Prós:** custo zero; o que existe.
**Contras:** não atende o pedido; todo cliente vê os mesmos profiles; a ADR 24 já diz que "acesso sob medida existe com os escopos avulsos", mas isso não escala para equipes. Fica como "não fazer agora" se o usuário preferir.

### Opção A4: avaliar profiles na emissão do token (sem materializar)

**Prós:** mudança de profile vale no próximo token, sem recálculo.
**Contras:** a emissão é do Casdoor; exigiria ler a tabela do Kagi dentro do fluxo de token do upstream (patch grande, latência na emissão, Kagi e Casdoor acoplados no caminho quente). Contraria o desenho atual em que `kumi_scopes` é materializado. Rejeitada.

### Decisão A: **A1**

#### Modelo

```
domain.Profile { Name, Description, Scopes []string, System bool, PlatformOnly bool (derivado), Version int64, CreatedAt, UpdatedAt }
```

- Nome: `^[a-z][a-z0-9-]{1,62}$`, único por tenant, e nunca um nome de sistema (`409 Conflict`). Prefixo não é necessário: a reserva basta e o nome fica legível.
- Escopos: pelo menos um, todos do catálogo (`KAGI-0003`), nenhum só plataforma fora do tenant da plataforma (`KAGI-0010`), e todos de produto contratado quando o Kagi conhece os produtos (abaixo).
- Profiles de sistema não se editam nem apagam pela API (são do binário).
- Limite de 50 profiles por tenant (configurável em `Settings`), para o recálculo e a tela terem teto.

#### Relação com os profiles de sistema e o cálculo do efetivo

`Catalog.ComputeEffectiveScopes` hoje só conhece o YAML. Passa a receber o conjunto de profiles do tenant:

- `domain.ProfileSet` (novo, no `domain`): os de sistema do `Catalog` mais os do tenant, com `Find`, `Validate(names)` e `ComputeEffectiveScopes(profiles, scopes, platform bool)`. O `Catalog` continua sendo a fonte dos escopos e dos de sistema; o `ProfileSet` é montado por comando a partir de `Catalog` + `ProfileRepository.ListProfiles(ctx)`.
- `validateAccess` em `command/users.go` passa a usar o `ProfileSet` do tenant. `ReconcileProfiles.reconcileTenant` também (lê os profiles do tenant antes dos usuários).

#### Produtos contratados

- Regra: um escopo é concedível num tenant de cliente se o `block` dele está em `tenant.Products`, ou é `kagi` ou `kanri` (o plano de controle, sempre presente; `kanri:*` restante já é só plataforma, sobra `kanri:tenant:read`).
- **Só quando o Kagi conhece os produtos:** `tenant.Version > 0` (estado veio do Kanri). Kagi sem Kanri (vendido sozinho, ou BYOC sem registro) e o tenant da plataforma não filtram por produto; só pelo catálogo. Sem isso, um Kagi vendido sozinho recusaria todos os escopos de produto.
- **Escopo da regra nesta fase:** só na escrita de profile do tenant. É higiene, não segurança: o gate de produto contratado continua em cada produto (`KUMI-0003`). Se o tenant perde um produto, o profile não é reescrito; a tela marca os escopos de produto não contratado, e o produto já recusa. Aplicar a mesma regra a escopos avulsos de usuário e app fica como pergunta aberta (muda comportamento de hoje).
- Erro: reutilizar o código do gate dos produtos (`KUMI-0003 module_not_contracted`, 403) se ele estiver na `kumi-core` `errs`; senão `KAGI-0011 module_not_contracted`. Preferir o mesmo código que o ADR 25 usou no Nagare, para a SPA tratar igual.

#### Mudança de profile e o recálculo

O efetivo é materializado no Casdoor, fora da transação do Kagi. Padrão escolhido, o mesmo do Kanri com a identidade (`DesiredVersion`/`AppliedVersion` em `kanri/internal/tenants/domain/tenant.go`):

1. `UpdateProfile`/`DeleteProfile` gravam o profile com `version + 1` e `recompute_pending_since = now()`, o `audit_log` (`profile.updated`) e o fato, numa transação (`Deps.finish`).
2. Depois do commit, o comando tenta o recálculo dos usuários do tenant que têm o profile (`ListUsers`, filtro por nome, `UpdateUserAccess` só quando o efetivo muda, cada um auditado como `user.scopes_recomputed`, que já existe). Se terminar, limpa `recompute_pending_since`. Se falhar, a resposta é 200 com o profile salvo e `recompute_pending: true`; não é erro do cliente.
3. Um laço periódico do Kagi (mesmo processo do `ReconcileProfiles`, que hoje só roda na subida) pega os profiles com `recompute_pending_since` e tenta de novo. O `ReconcileProfiles` da subida continua cobrindo tudo.

Revogação: hoje `UpdateUserAccess` não revoga tokens; o token vive até 5 min (ADR 03) e o refresh relê `kumi_scopes`. Manter igual para profile (consistência). Revogar quem perdeu escopo é pergunta aberta.

Apagar profile em uso: **recusar com 409** dizendo quantas pessoas o têm. A alternativa (remover dos usuários em cascata) tira acesso de várias pessoas num clique, sem tela de confirmação nenhuma no Kagi. Renomear não existe: o nome é a chave guardada no `kumi_profiles` do Casdoor.

Apps M2M: continuam guardando escopos, não profiles (como hoje, ADR 14). Sem mudança.

#### Escalada de privilégio

Hoje quem tem `kagi:users:write` concede qualquer escopo do catálogo, inclusive os que não tem. `kagi:profiles:write` herda o mesmo modelo. Uma regra "só concede o que você tem" seria mais segura, mas muda o comportamento de usuário e app também; fica como pergunta aberta, com recomendação de fazer junto, num card próprio.

### API (Kagi)

| Operação | Rota | Escopo | Erros |
|---|---|---|---|
| `listProfiles` | `GET /v1/profiles` | `kagi:profiles:read` | `InvalidCursor` |
| `getProfile` | `GET /v1/profiles/{name}` | `kagi:profiles:read` | `NotFound` |
| `createProfile` | `POST /v1/profiles` | `kagi:profiles:write` | `ScopeNotInCatalog`, `ScopePlatformOnly`, `ModuleNotContracted`, `Conflict` |
| `replaceProfile` | `PUT /v1/profiles/{name}` (descrição e escopos) | `kagi:profiles:write` | os mesmos + `NotFound`; profile de sistema responde `409` |
| `deleteProfile` | `DELETE /v1/profiles/{name}` | `kagi:profiles:write` | `NotFound`, `Conflict` (em uso ou de sistema) |

- Corpo de resposta: `name`, `description`, `scopes`, `kind` (`system` ou `custom`), `platform_only`, `users_count` (só no `get`, para a tela avisar antes de apagar), `recompute_pending`, `created_at`, `updated_at`.
- `GET /v1/profiles` devolve **os de sistema concedíveis no tenant + os do tenant**: num tenant de cliente, sem `platform-operator`. É a lista que o picker usa (ponto B do usuário).
- `GET /v1/scopes` continua (catálogo de escopos e profiles de sistema), com `platform_only` e o filtro da parte B. Opcional: `contracted` por módulo quando o Kagi conhece os produtos, para o picker de escopos.
- Escopos novos no `scopes.yaml`: `kagi:profiles:read` ("Read the profiles of the tenant") e `kagi:profiles:write` ("Create, change and delete the profiles of the tenant"). Entram no `tenant-admin`; o `ReconcileProfiles` da subida entrega aos usuários. Apps de admin M2M já criados não ganham sozinhos (mesma nota da ADR 14).
- Como `kagi:users:read` hoje lê profiles via `GET /v1/scopes` sem escopo, `GET /v1/profiles` também poderia aceitar `kagi:users:write` para o picker. Mais simples: o picker chama `GET /v1/profiles` e o `tenant-admin` tem `kagi:profiles:read`. Quem só tem `kagi:users:write` sem `profiles:read` não existe em profile de sistema.

### Auditoria

- `domain/audit.go`: `TargetProfile TargetType = "profile"`; ações `profile.created`, `profile.updated`, `profile.deleted`. Recálculo usa o `user.scopes_recomputed` que existe, com ator `kagi`/`worker` quando vem do laço e com o ator da requisição quando é síncrono (dá para ligar a causa ao autor).
- Migração altera o CHECK de `audit_log.target_type` para incluir `profile` (mesmo padrão da `00002`). O fato `kagi.audit.recorded.v1` vai ao Kiroku sem mudança de contrato (`target_type` é texto livre lá). Mado: tradução das três ações no i18n da Auditoria (ADR 24, 13.7).

---

## Trade-off

- B1 é barato, fecha um buraco de segurança real e independe de A. Deve ir primeiro, sozinho, num PR pequeno.
- A1 custa mais (tabela, recálculo com retentativa, tela), mas é a única opção que não acopla o Kagi ao modelo de roles do Casdoor nem mexe no caminho de emissão do token. O custo extra real é o recálculo fora de transação; o padrão desejado/aplicado já usado pelo Kanri resolve sem inventar nada.
- O filtro por produto é só na escrita de profile e só quando o Kagi conhece os produtos: protege o "vendido sozinho" e não duplica o gate que é dos produtos.

## Consequências

- Mais fácil: o cliente monta "Financeiro leitura", "Suporte" etc. sem pedir à Kumi; o picker do console lista só o que cabe no tenant; `platform-operator` deixa de ser concedível fora da plataforma no servidor; o filtro na SPA vira cosmético.
- Mais difícil: o efetivo pode ficar alguns segundos/minutos velho depois de mudar um profile (pendência com retentativa); mais uma tabela com RLS no Kagi; o contrato do Kagi cresce e o Mado precisa de `make contracts`.
- Rever: regra de produto também para escopos avulsos e apps; regra anti-escalada; revogar tokens quando um profile perde escopo; o `ClientProfiles` fixo do Mado (13.6) pode ler `GET /v1/profiles` do tenant alvo pelo app temporário, mas isso lê dado do cliente (ADR 03 D8) e não vale o custo agora: o Kagi já recusa o que não cabe.

## Plano de implementação por repositório

### architecture

- Este ADR. ADR 24: atualizar 13.4 e a linha da tabela de dependências ("Recusar `platform-operator`... — existe a partir da ADR 26").

### kagi (`kagi/kagi`)

PR 1 (parte B, tamanho S):
- `identity/adapters/catalog/scopes.yaml`: `platform_only: true` em `kagi:tenants:write`, `kagi:keys:read`, `kagi:keys:write`, `kanri:tenants:*`, `kanri:registry:write`, `kanri:licenses:read`, `kanri:plans:*` (não em `kanri:tenant:read`).
- `identity/adapters/catalog/catalog.go`: ler o campo.
- `identity/domain/catalog.go`: `ScopeEntry.PlatformOnly`, `Profile.PlatformOnly` derivado em `NewCatalog`, `CheckGrantable(scopes, platform)`, `ComputeEffectiveScopes(..., platform)`; `ListProfiles(platform)`/`ListModules(platform)` filtrando.
- `identity/errcodes/errcodes.go`: `ScopePlatformOnly = KAGI-0010` (403) e na `ListCatalog`.
- `identity/command/users.go` (`validateAccess` com `platform`), `command/apps.go` (`CreateApp`, `ReplaceAppScopes`), `command/tenants.go` (`ReconcileProfiles` com a regra por tenant). Um helper `d.isPlatform(tenantID)` em `deps.go`.
- `identity/httpapi/identities.go`: `toScopeCatalog` com `platform_only` e filtro pelo tenant do chamador; declarar `ScopePlatformOnly` nas rotas.
- Testes: `domain/domain_test.go`, `command/users_test.go`, `command/apps_test.go` (o repo já tem esses arquivos; o CLAUDE.md do Kagi pede não criar testes sem pedido, então só se o usuário quiser).
- Regenerar `kagi/kagi/api/openapi/kagi.v1.yaml`.

PR 2 (parte A, tamanho M/L):
- `migrations/identity/00004_tenant_profiles.sql`: tabela `profiles (tenant_id uuid, name text, description text, scopes text[], version bigint, recompute_pending_since timestamptz, created_at, updated_at, PRIMARY KEY (tenant_id, name))`, `ENABLE`/`FORCE ROW LEVEL SECURITY` e a política `kumi.tenant_id` (igual a `audit_log`); índice parcial em `recompute_pending_since IS NOT NULL` para o laço (o laço lê entre tenants: decidir se roda por tenant via `ListProvisionedTenants`, como o `ReconcileProfiles`, o que mantém RLS e dispensa papel com `BYPASSRLS` — recomendado). CHECK do `audit_log.target_type` com `profile`.
- `identity/domain/profile.go` (novo): `Profile` do tenant, validação de nome, `ProfileSet`, regra de produto (`Tenant.AllowsBlock(block)` em `tenant.go`, com a exceção de `version == 0`).
- `identity/domain/ports.go`: `ProfileRepository { ListProfiles, FindProfile, LockProfile, SaveProfile, DeleteProfile, ListPendingProfiles }`.
- `identity/adapters/postgres/profiles.go` (novo), no mesmo estilo de `tenants.go`.
- `identity/command/profiles.go` (novo): `CreateProfile`, `ReplaceProfile`, `DeleteProfile`, `RecomputeProfileUsers` (usado pelos dois primeiros e pelo laço). `command/deps.go`: `Profiles domain.ProfileRepository`.
- `identity/command/users.go` e `tenants.go`: usar `ProfileSet` no lugar do `Catalog` para validar e calcular.
- `identity/query/queries.go`: `ListProfiles`, `GetProfile` (com `users_count`).
- `identity/domain/audit.go`: `TargetProfile`, três ações.
- `identity/httpapi/profiles.go` (novo, como `settings.go`): as cinco rotas; `api.go`: `UseCases` e `registerProfiles()`.
- `scopes.yaml`: `kagi:profiles:read/write` no módulo `kagi` e no `tenant-admin`.
- Laço periódico: onde hoje roda o `ReconcileProfiles` da subida (`kagi/kagi/platform/bootstrap`), um ticker que chama `RecomputeProfileUsers` para os pendentes.
- Regenerar o OpenAPI.

### mado (`.wt/kum-129/mado`)

- `make contracts` para trazer o `kagi.v1.yaml` novo; regenerar `web/src/api/schema/kagi.d.ts`.
- `web/src/routes/org/queries.ts`: `profilesQuery` em `GET /api/kagi/v1/profiles`.
- `web/src/routes/org/AccessPicker.tsx`: `ProfilePicker` lê `profilesQuery` (já filtrado pelo Kagi) e mostra descrição e `kind`; remove a constante `platformProfile` e o filtro por área. Mantém o profile que a pessoa já tem, mesmo fora da lista, para poder tirar.
- Tela nova "Profiles" em `web/src/routes/org/` (`ProfilesPage.tsx`, `ProfilePage.tsx`): lista (sistema somente leitura, custom editável), criar/editar com o `ScopePicker` existente (escondendo escopos de módulo não contratado via `/bff/me`), apagar com o aviso de `users_count`. Menu por `operationId` (`listProfiles`, `createProfile`...), como a ADR 24 seção 8.
- `internal/console/domain/people.go`: `ClientProfiles` fica (o Kagi é a proteção); comentário/ADR apontando que o Kagi recusa `platform-operator`.
- i18n: ações `profile.*` na Auditoria; textos da tela.
- Sem mudança no BFF além do contrato (o proxy é genérico).

### kanri, kura, nagare, kiroku, libs

- Nenhuma mudança obrigatória. `libs`: só se o código `module_not_contracted` ainda não estiver na `kumi-core/go/errs` e o usuário quiser o mesmo código no Kagi.

## Tamanho

- Parte B: **S** (Kagi ~1 dia; Mado só remove o filtro depois).
- Parte A: **M/L** (Kagi ~1 semana com migração, recálculo e testes; Mado ~3 a 4 dias com tela e picker).

## Perguntas abertas (só o usuário responde)

1. Profiles do tenant valem a complexidade agora, ou basta B + escopos avulsos (opção A3) até um cliente pedir?
2. Apagar profile em uso: recusar (recomendado) ou remover dos usuários em cascata?
3. Profile que perde escopo: revogar na hora os tokens de quem o tem, ou esperar os 5 min do token (como `UpdateUserAccess` faz hoje)?
4. A regra de produto contratado deve valer também para escopos avulsos de usuário e para apps M2M (muda o comportamento atual)?
5. Regra anti-escalada ("só concede escopo que o autor tem") para profiles, usuários e apps: fazer junto ou em card próprio?
6. Limite de profiles por tenant: 50 serve, ou deve vir do plano (Kanri `resource_limits`)?
7. O tenant da plataforma pode criar profiles próprios com escopos só plataforma (ex.: "operador só leitura")? Recomendação: sim, a regra já permite.

## Respostas (2026-12-18)

- **Profiles do tenant (parte A):** entram, na fase 3. A parte B entra na fase 1.
- **Apagar profile em uso:** recusa com `409`, dizendo quantas pessoas o têm.
- **Profile que perde escopo:** sem revogação imediata; vale o prazo de 5 min do token, como no `UpdateUserAccess` de hoje.
- **Produto contratado:** só na escrita de profile do tenant nesta fase; escopos avulsos de pessoa e de app ficam como estão.
- **Regra contra escalada:** entra junto, na fase 1, para profiles, pessoas e apps: só se concede escopo que o autor da requisição tem. O tenant da plataforma segue a mesma regra.
- **Limite:** 50 profiles por tenant, em `Settings` da instalação.
- **Tenant da plataforma:** pode criar profiles com escopos só da plataforma (por exemplo, operador só leitura).

### Ajuste da implementação (fase 1)

- **Regra contra escalada:** vale para os escopos `kagi:*` e para os só da plataforma, não para os escopos de produto. Na forma literal, nenhum admin de cliente daria escopos de `kura`, `nagare` ou `kiroku`, porque o `tenant-admin` não os tem; a criação de apps de produto pelo admin pararia. Fechar a regra para os produtos depende de decidir se o `tenant-admin` passa a ter os escopos dos produtos contratados (`KAGI-0011 scope_not_held`).
- **De onde vem o que o autor tem:** do Kagi (escopos efetivos da pessoa, escopos do app), não do token: o token enviado ao Kagi só leva escopos `kagi:*`. Só conta o que é novo; manter um escopo que o alvo já tem não é conceder.
- **Onboarding pela plataforma (ADR 29):** a regra não compara o que o operador tem no tenant da plataforma, porque ele concede em outro tenant; vale só a checagem de catálogo do tenant de destino. A rota pede `kagi:tenants:onboard`, que é só da plataforma, e o segundo fator. O app de admin que a plataforma criava em outro tenant (`admin-apps`) foi removido em 2026-12-22.
- **Login:** as mensagens de conta bloqueada e de conta desativada ainda dizem que a conta existe; o login por código não mudou, porque o console só aceita senha.
- **Apps M2M antigos:** ganham o claim `name` (nome do app) quando forem alterados; não há reconciliação para eles.


### Escopos de produto do `tenant-admin` (2026-12-18)

- **Decisão do dono do produto:** o `tenant-admin` tem todos os escopos dos produtos (`kura:*`, `nagare:*`, `kiroku:audit:*`), inclusive os de dinheiro, e o `kanri:tenant:read`. Ele usa só o que o cliente contratou, porque cada produto recusa o que não foi contratado (`KUMI-0003`). Quem quer um admin sem acesso a dinheiro cria um profile próprio. É o modelo do grupo admin da Lerian.
- **Fica de fora:** `kiroku:exports:write` e `kiroku:settings:write` continuam concedidos escopo a escopo (ADR 25). O `auditor` ganha só o `kanri:tenant:read`.
- **Por que o `kanri:tenant:read`:** o console lê o contrato do tenant com o token da pessoa. Sem ele, a pessoa entra e não vê produto nenhum.
- **Achado junto:** no Kagi, um refresh pedido para um produto em que a pessoa não tem escopo rotacionava o refresh token antes de recusar e apagava o novo. Com isso, a sessão do console acabava. A recusa agora vem antes da rotação.
- **Próximo passo, não feito:** como o `tenant-admin` passa a ter os escopos de produto, a regra contra escalada pode valer também para eles (`KAGI-0011`).

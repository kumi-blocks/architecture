# 27: Quem é a pessoa, no token e na trilha de auditoria

- **Status:** Aceito em 2026-12-18 (KUM-129), com as respostas no fim
- **Data:** 2026-12-18
- **Base:** ADRs 03, 08, 13, 15, 16, 23, 24 (seções 13.1 e 13.7) e 25; achados do uso local do console (ADR 24, seção 13).
- **Ajusta:** `23` (onde fica o nome do operador) e `24` seções 13.1 e 13.7.
- **Emenda (2026-12-24):** a seção "Projeção de diretório: o que mudou ao implementar", no fim, vale sobre o texto original: o esquecimento deixa uma marca em vez de apagar a linha, os nomes entram com a trilha desligada e o consumo tem grupo próprio.
- **Conjunto:** as ADRs 26 a 29 respondem juntas aos pontos que ficaram abertos depois da seção 13 da ADR 24.

## Contexto

Dois pontos do primeiro uso do console (ADR 24, 13.1 e 13.7) têm a mesma raiz: nenhum token e nenhum evento diz **o nome** de quem age. O console mostra "Signed in" e a trilha mostra UUIDs.

### O que o código mostra (lido nesta sessão, `develop` de cada repo)

**Kagi: como o token é montado**

- `kagi/kagi/identity/adapters/casdoor/apps.go` (`AddApp`, `applyApp`): todo app do Kagi é `TokenFormat: "JWT-Custom"`. O app de console (`<tid>.console`) recebe `TokenFields = ["Properties.kumi_scopes"]` só no `AddApp`; `applyApp` (usado no add **e** no update) reescreve `TokenAttributes` com o `tid` estático (e `kumi_scopes` nos apps M2M).
- `kagi/object/token_jwt.go`, `getClaimsCustom`: com `JWT-Custom` o token sai com `iss, sub, aud, exp, nbf, iat, jti, tokenType, scope, nonce, azp, act, cnf, amr` mais o que estiver em `TokenFields` (campo `DisplayName` vira o claim `displayName`, `Email` vira `email`) e em `TokenAttributes` (nome do claim livre, valor estático ou "Existing Field" do usuário).
- **Os mesmos `TokenFields`/`TokenAttributes` valem para o ID token, o access token e o refresh token** (`generateJwtTokenWithOptions`): o `resource=urn:kumi:<svc>` só troca o `aud`. Não existe hoje "claim só do ID token".
- `kagi/object/user.go`, `GetUserInfo`: o `/api/userinfo` usa `TokenFields` como lista branca (`DisplayName` → `name`, `Email` → `email`, `Name` → `preferred_username`) e devolve também os `TokenAttributes` como claims extras.
- `kagi/object/kumi_assurance.go`, `readKumiSubject`: `sub` de pessoa é o `user.Id` (UUID); de app é o `client_id` (ADR 25).
- `kagi/kagi/identity/command/tenants.go`, `ensureApps`/`ensureApp`: cria o app de console e o app admin só se não existem; **não atualiza** um app existente. Já há um reconciliador de subida (`ReconcileProfiles`, chamado em `platform/bootstrap/start.go`), que é o padrão para reconciliar apps também.
- Kagi não tem API para renomear nem apagar pessoa (`identity/httpapi/identities.go`: criar, listar, ler, acesso, unlock, disable, reset de MFA). `domain.User` tem `Username`, `DisplayName`, `Email`.

**libs**

- `libs/kumi-auth/go/auth/verifier.go`: `Claims.Name` já existe, lido do claim `name` ("optional display name of the subject, for the audit trail; it may be personal data"). Ninguém o emite hoje.
- `libs/kumi-auth/go/auth/actor.go`: `ReadEventActor`/`BuildEventActor` devolvem `cloudevent.Actor{ID, Type}` (sem label).
- `libs/kumi-events/go/cloudevent/actor.go`: `Actor{ID, Type}`; os headers `ce_actorid`/`ce_actortype` vão em todo fato, inclusive os de domínio entregues pelo Nagare.
- `libs/kumi-events/go/auditfact/auditfact.go`: `Fact.ActorLabel` ("the only personal field and can be erased") e `Operator{ID, Name, Role, Reason, MFA, ApprovedBy}`.

**Produtores**

- Kagi (`identity/adapters/postgres/events.go`, `toAuditFact`): não preenche `ActorLabel`.
- Kanri (`internal/platform/audit/audit.go`, `buildOperator`; `httpkit.go` lê `claims.Name`): preenche `Operator.Name` com `claims.Name`, que hoje chega **vazio** porque o token do console não tem `name`. Não preenche `ActorLabel`.
- Nagare (`internal/webhooks/adapters/postgres/audit.go`): não preenche `ActorLabel`.
- Kura: não publica fato de auditoria; os fatos de domínio levam só `ce_actorid`/`ce_actortype` (ADR 23 seção 3).
- Acessos (`kumi.access.v1`, `libs/kumi-auth/go/accessaudit/recorder.go`): levam `sub` e `client_id`, sem nome.

**Kiroku**

- `migrations/kiroku/00001_kiroku.sql`: `actor_labels (tenant_id, actor_id, label ≤ 320, updated_at)`, mutável, com RLS por tenant, fora da cadeia.
- `internal/audit/command/ingest_fact.go`: `Actor.Label = fact.ActorLabel` só para fatos de auditoria; fatos de domínio e acessos não têm label.
- `internal/audit/command/record_entry.go`: grava o label em `actor_labels` (upsert, último vence) quando vem.
- `internal/audit/adapters/postgres/entries.go`: toda leitura faz `LEFT JOIN actor_labels` por `(tenant_id, actor_id)`. **O label é uma projeção por ator, não um valor por entrada**: basta um label do ator chegar uma vez para todas as entradas dele (mudança, acesso, fato do Kura) aparecerem com nome.
- `internal/audit/domain/archive.go`, `ToArchiveLine`: o arquivo com object lock (COMPLIANCE, até 10 anos) **não leva o label**. A API, a exportação (`command/exports.go`) e o stream `kiroku.entry.recorded.v1` levam.
- `ingest_fact.go`: o bloco `operator` (com `name`) vai para `details`, que **entra no hash** (`record_hash`) e no arquivo imutável. Hoje o nome do operador, quando vier, não pode ser apagado.
- `internal/audit/eventsapi/ingester.go`: tópicos fixos em `DefaultTopics` (`kagi.audit.v1`, `kanri.audit.v1`, `nagare.audit.v1`, tópicos do Kura).
- Kiroku não conhece o tenant de plataforma (nenhuma referência a `platform tenant`).

**Mado (branch `kum-129-mado`)**

- `internal/console/adapters/kagi/client.go`: nome da sessão = `cmp.Or(claims.DisplayName, claims.Name, claims.PreferredUsername)`; guardado em `sessions.display_name`.
- `web/src/lib/people.ts`: hook que lê `GET /v1/users/{id}` quando a sessão tem `kagi:users:read`.

### Forças

- **Módulo vendido sozinho.** Kiroku tem de funcionar alimentado por qualquer produtor e sem Kagi; Kura e Nagare sem Kiroku.
- **LGPD.** Nome e e-mail são dados pessoais. A cadeia do Kiroku é imutável e o arquivo tem object lock: o que entra no hash ou no arquivo não se apaga. O titular pode pedir eliminação (art. 18, VI) — com a exceção de guarda para cumprimento de obrigação legal e exercício de direitos (art. 16), que cobre a trilha, mas **não obriga a guardar o nome em claro**: o identificador pseudônimo (`actor_id`) basta para a prova; o nome é conveniência de leitura.
- **Minimização.** Access tokens vão a todos os produtos; os fatos de domínio vão ao Nagare e daí ao webhook do cliente. Dado pessoal ali se espalha.
- **Pedido do usuário:** "o evento deve levar as principais informações do usuário" e a tela deve mostrar o nome.
- **Convenção:** o Kiroku já decidiu (ADR 23 seção 6) que o label vive fora do hash, em tabela mutável. A decisão aqui é **de onde vem o label**, não onde ele mora.

---

## Ponto A: nome (e e-mail) da pessoa no console

### Opção A1: `TokenFields` do app de console com `DisplayName` e `Email`

| Dimensão | Avaliação |
|---|---|
| Complexidade | Baixa: uma linha no `AddApp` e um reconciliador para os apps existentes |
| Custo | Nome e e-mail em **todo** access token de todo produto (mesmos campos para ID e access token); claims fora do padrão OIDC (`displayName`) |
| Escalabilidade | Indiferente |
| Familiaridade | Alta (é o mecanismo do Casdoor) |

**Prós:** zero código no fork; `/api/userinfo` passa a responder `name` e `email` com os escopos `profile email`.
**Contras:** e-mail em todo access token, contra a minimização e contra o ADR 23 ("nunca e-mail" do operador); claim `displayName` em vez do `name` que a `kumi-auth` já lê, então o Kanri continuaria sem nome.

### Opção A2: `TokenAttribute` `name` ← `DisplayName` em todos os tokens do console; `email` só no ID token e no userinfo (mudança pequena no `kumi/` do fork)

| Dimensão | Avaliação |
|---|---|
| Complexidade | Média-baixa: atributo no `applyApp`, reconciliador de apps na subida, um filtro no fork para campos "só do ID token" |
| Custo | Nome (não e-mail) nos access tokens do console: vivem no BFF e nos produtos, 5 min, presos por DPoP; nenhum produto registra o claim |
| Escalabilidade | Indiferente |
| Familiaridade | Alta: mesmo padrão do `tid` estático em `TokenAttributes` |

**Prós:** claim padrão OIDC (`name`) que a `kumi-auth` (`Claims.Name`), o Kanri (`Operator.Name`) e o Mado já leem; e-mail só onde é sobre a pessoa (ID token, userinfo), no espírito do comentário que já existe em `generateJwtTokenWithOptions` ("the ID token is about the user"); o nome no access token habilita o ponto B pelo produto.
**Contras:** mexe no fork (`kumi/`), pequeno e testável; nome renomeado só aparece no próximo token (≤ 5 min no access, na próxima sessão no console).

### Opção A3: manter a leitura no Mado (`GET /v1/users/{sub}` pelo proxy) e criar `GET /v1/users/me` no Kagi

| Dimensão | Avaliação |
|---|---|
| Complexidade | Média: rota nova no Kagi, escopo implícito "eu mesmo", chamada no login do BFF |
| Custo | Uma chamada a mais por login; não ajuda a auditoria (ponto B) |
| Escalabilidade | Indiferente |
| Familiaridade | Alta |

**Prós:** nada pessoal em token nenhum.
**Contras:** reinventa o `/api/userinfo` do OIDC; o Kanri continua sem `name` para o operador.

### Análise e recomendação do ponto A

A2. O OIDC já tem o lugar certo para "quem é a pessoa" (ID token e userinfo), e a `kumi-auth` já tem o lugar certo para o nome nos produtos (`Claims.Name`, previsto no ADR 23 seção 3 e usado pelo Kanri). A1 resolve o console mas põe e-mail em todo access token. A3 resolve só o console. Se o dono do produto decidir que o console não precisa de e-mail (pergunta 2), A2 fica sem mudança no fork: só o `TokenAttribute` `name`.

---

## Ponto B: o autor na trilha de auditoria

O label já mora no lugar certo (`actor_labels`, fora do hash, apagável). O que falta é **quem o alimenta**.

### Opção B1: o produtor preenche `actor_label` com o claim `name` do token

Kagi, Kanri e Nagare passam `claims.Name` (via `kumi-auth`) em `auditfact.Fact.ActorLabel`. Depende de A2.

| Dimensão | Avaliação |
|---|---|
| Complexidade | Baixa: um helper na `kumi-auth` e uma linha em cada produtor |
| Custo | Nenhuma infraestrutura nova |
| Escalabilidade | Indiferente |
| Familiaridade | Alta: é o contrato que o ADR 23 desenhou |

**Prós:** é literalmente "o evento leva a informação do usuário"; funciona com qualquer IdP que emita `name` (Kiroku sem Kagi); sem chamada síncrona.
**Contras:**
- Só fatos de **auditoria** levam label. Quem só mexe no Kura (fatos de domínio) ou só lê (acessos) fica sem nome até fazer alguma ação auditada no Kagi, Kanri ou Nagare. Pôr o nome nos fatos de domínio (`ce_actorlabel`) levaria dado pessoal ao Kafka, ao Nagare e ao webhook do cliente: recusado.
- Nome "como estava no token": renomear só corrige quando a pessoa age de novo.
- **Não há gatilho de eliminação**: o Kiroku não sabe quando o titular foi apagado; o próximo fato do mesmo ator recria o label.

### Opção B2: o Kiroku enriquece na ingestão perguntando ao Kagi

| Dimensão | Avaliação |
|---|---|
| Complexidade | Média-alta: cliente HTTP, cache, falha e retry na ingestão |
| Custo | O Kiroku precisa de uma credencial que lê pessoas de **todo** tenant: a primeira credencial de produto com alcance de plataforma sobre dado de cliente (contra o ADR 03, D8) |
| Escalabilidade | Uma chamada por ator novo; Kagi fora do ar atrasa a trilha |
| Familiaridade | Média |

**Prós:** cobre todo tipo de entrada.
**Contras:** acoplamento síncrono Kiroku → Kagi; Kiroku sem Kagi precisa de outra porta; a credencial global é o pior custo. **Descartada.**

### Opção B3: projeção de pessoas no Kiroku, alimentada por fatos de diretório do IdP

O Kagi publica, pelo outbox, `kagi.actor.labeled.v1` (pessoa ou app criado/renomeado) e `kagi.actor.forgotten.v1` (titular apagado) num tópico compactado `kagi.actor.v1`, com chave `(tenant, actor_id)`. O contrato fica na `kumi-events` (pacote novo, como o `auditfact`), então qualquer IdP ou produtor publica `<produto>.actor.*.v1`. O Kiroku consome e faz upsert/delete em `actor_labels`.

| Dimensão | Avaliação |
|---|---|
| Complexidade | Média: contrato novo na lib, emissão no Kagi (criação, backfill na subida, e eliminação quando existir), consumidor no Kiroku |
| Custo | Um tópico compactado; uma linha por pessoa/app no Kiroku |
| Escalabilidade | Linear no número de pessoas; fora do caminho quente |
| Familiaridade | Alta: outbox, relay e consumidor com inbox são o padrão (ADR 08, 15) |

**Prós:**
- Cobre **todas** as entradas (mudança, acesso, Kura), porque o join é por ator.
- Fonte da verdade é o IdP: renomear corrige o passado na leitura; apagar o titular apaga o label (Kiroku) e o tombstone apaga do Kafka. A cadeia e o arquivo não mudam.
- Nada pessoal em fato de domínio nem no Nagare (classe `audit`, nunca pública).
- Kiroku sem Kagi: sem fato de diretório, o label vem de B1 (se o produtor mandar) ou fica o ID. Kagi sem Kiroku: o tópico existe e ninguém lê.

**Contras:** mais peças que B1; o Kagi precisa de backfill para pessoas que já existem; eliminação depende de o Kagi ganhar a ação de apagar pessoa (hoje não existe).

### Opção B4: resolver na leitura, no console (hoje)

Fica como **degradação**, não como solução: só funciona para quem tem `kagi:users:read`, não vale para exportação nem para o stream ao cliente, e esbarra no operador da Kumi (pessoa de outro tenant).

### Análise e recomendação do ponto B

**B3 como fonte principal, B1 como fallback**, com uma regra de precedência:

- O label vindo do diretório (B3) sempre vence; o label vindo de um fato de auditoria (B1) só grava se o ator ainda não tem label de diretório. Assim um nome antigo dentro de um token não sobrescreve a renomeação, e um produtor de terceiros sem diretório ainda consegue dar nome.
- B1 entrega o que o usuário pediu ("o evento leva") e funciona com qualquer IdP; B3 entrega o que B1 não consegue: cobertura das entradas do Kura e dos acessos, renomeação e **eliminação**.
- Label = **nome de exibição**, não e-mail (minimização; o `actor_id` já identifica de forma única e estável). Ver pergunta 1.

**Operador da Kumi na trilha do cliente.** Hoje o nome do operador vai em `details.operator.name`, que entra no hash e no arquivo com object lock: um ex-funcionário não pode ser apagado. Recomendação: o Kiroku passa a tirar `operator.name` de `details` antes do hash e a usá-lo como label (apagável), mantendo `id`, `role`, `reason`, `mfa` e `approved_by` no hash. A projeção B3 não resolve o operador sozinha, porque ele é pessoa do tenant de plataforma e `actor_labels` tem RLS pelo tenant da trilha; o label vindo do fato do Kanri (B1) é o caminho natural para ele. Isso ajusta o ADR 23 (tabela "Operador da Kumi"): pergunta 3.

### Privacidade e eliminação (resumo)

| Onde o nome fica | Apagável? | Como |
|---|---|---|
| `actor_labels` (Kiroku) | Sim | `kagi.actor.forgotten.v1` → a linha fica sem nome (emenda) |
| Tópico `kagi.actor.v1` | Sim | a compactação tira o nome em cerca de um dia; o tombstone é só da remoção do tenant (emenda) |
| `kagi.audit.v1`/`kanri.audit.v1` (retenção 7 dias, `auditfact.BuildTopicConfig`) | Expira sozinho em 7 dias | retenção do tópico |
| Access token | Expira em 5 min | — |
| Sessão do Mado (`sessions.display_name`) | Expira em 8 h | — |
| Cadeia e arquivo do Kiroku | **Não leva nome** (depois da mudança do operador) | — |
| Exportações já baixadas e stream `kiroku.entry.recorded.v1` entregue ao cliente | Fora do nosso alcance | o cliente é o controlador da cópia dele; documentar |

## Decisão (proposta)

1. **Ponto A:** o app de console de cada tenant emite o claim `name` (nome de exibição) em todos os tokens; `email` só no ID token e no `/api/userinfo`. O Mado lê o nome do ID token e deixa o hook de `GET /v1/users/{id}` só para mostrar **outras** pessoas.
2. **Ponto B:** o label do autor vem de dois lugares, com precedência: (a) fatos de diretório do IdP (`<produto>.actor.labeled.v1` / `.forgotten.v1`, contrato na `kumi-events`), consumidos pelo Kiroku numa projeção; (b) `actor_label` dos fatos de auditoria, preenchido pelo produtor a partir do claim `name`. O diretório vence.
3. O label é o nome de exibição; e-mail não vai para a trilha.
4. O nome do operador da Kumi sai do hash: vira label apagável.
5. A cadeia, o arquivo e os fatos de domínio continuam sem dado pessoal de autor.

## Trade-off Analysis

- **B1 sozinho vs B1+B3.** B1 é barato e atende ao pedido literal, mas deixa sem nome justamente o maior volume (Kura e acessos) e não tem eliminação. B3 custa um contrato e um consumidor, mas é o único desenho em que apagar o titular apaga o nome de todo lugar que guardamos por mais que dias. A diferença de custo é de um card médio; a de risco (LGPD sem caminho de eliminação) é estrutural.
- **Nome no access token.** O custo é pequeno (token curto, preso a DPoP, só no BFF e nos produtos) e é o que dá o nome ao Kanri e ao fallback B1. E-mail fica de fora porque nenhum produto precisa dele para decidir nada.
- **Mudar o ADR 23 no operador.** Quebra a expectativa "o operador aparece com nome dentro do registro assinado", mas o nome não era prova (o `id` é), e um nome no hash é dado pessoal que nunca sai.

## Consequências

- **Mais fácil:** o console mostra o nome de todos (inclusive operadores sem `kagi:users:read`); a trilha mostra nome em toda entrada de qualquer produto, também na exportação e no stream; existe um caminho de eliminação de titular.
- **Mais difícil:** o Kagi passa a ter mais um tipo de fato para manter (criação, backfill, e futuramente renomear e apagar); o Kiroku ganha um consumidor e uma regra de precedência.
- **Revisitar:** quando o Kagi ganhar renomear e apagar pessoa (hoje não existem), emitir os fatos ali; quando houver IdP de terceiros alimentando o Kiroku no BYOC, documentar o contrato `actor.*` como público para integradores.

## Plano de implementação por repositório

### libs

- `kumi-events/go/actorfact/` (novo, irmão de `auditfact/`; ler `auditfact.go` e copiar o estilo: `BuildTopic`, `BuildType`, `BuildTopicConfig`, `BuildMessage`, `ErrInvalidFact`):
  - tipos `<produto>.actor.labeled.v1` e `<produto>.actor.forgotten.v1`, tópico `<produto>.actor.v1`, **compactado** (`cleanup.policy=compact`), `catalog.ClassAudit` (nunca público, nunca no Nagare);
  - payload `labeled`: `actor_id`, `actor_type` (`user`|`app`), `label` (≤ 320), `occurred_at`; `forgotten`: `actor_id`, `occurred_at`. Chave da mensagem: `actor_id` (o tenant já vai no envelope).
- `kumi-auth/go/auth/actor.go`: `ReadActorLabel(ctx) string` (devolve `claims.Name` para `user`; vazio para `app` e `system`). Não mexer em `cloudevent.Actor`: o label nunca vai em header.
- Testes de tabela no estilo de `auditfact_test.go`.

### kagi

- `kagi/identity/adapters/casdoor/apps.go`, `applyApp`: no app de console, acrescentar `JwtItem{Name: "name", Category: "Existing Field", Value: "DisplayName", Type: "String"}` em `TokenAttributes`. Nos apps M2M, `JwtItem{Name: "name", Category: staticValue, Value: app.DisplayName}` (nome do app como label do ator `app`). Se o e-mail entrar (pergunta 2): `TokenFields` do console com `Email` **e** o filtro do item seguinte.
- Fork `kumi/` + `object/token_jwt.go`: lista de campos "só do ID token" (`Email`), retirados de access e refresh token em `getClaimsCustom`; teste no `kumi/` como o do `amr`.
- `kagi/identity/command/tenants.go`: `ReconcileConsoleApps` (irmão de `ReconcileProfiles`, mesmo `reconcilePageSize`), chamado em `platform/bootstrap/start.go`, que roda `UpdateApp` nos apps existentes para gravar os atributos novos. Alternativa: `ensureApp` atualizar quando existe.
- `kagi/identity/adapters/postgres/events.go`:
  - `toAuditFact` preenche `ActorLabel` (novo campo `Label` em `domain.Actor`, vindo de `auth.ReadActorLabel` na borda HTTP);
  - `writeActorLabeled` / `writeActorForgotten` no outbox, na mesma transação de `user.created` e `app.created` (e de renomear/apagar quando existirem).
- Backfill: comando de subida `PublishActorLabels` que percorre pessoas e apps de cada tenant e publica `labeled` (idempotente: o tópico é compactado e o Kiroku faz upsert). Ligado por flag ou rodado uma vez.
- `catalog`/AsyncAPI do Kagi: declarar o tópico `kagi.actor.v1`. e2e: criar pessoa → fato no Redpanda.

### kiroku

- Migração `migrations/kiroku/00002_actor_label_source.sql`: `actor_labels` ganha `source text NOT NULL DEFAULT 'fact' CHECK (source IN ('directory','fact'))` e `source_at timestamptz` (ordem pelo tempo do fato, não da ingestão).
- `internal/audit/command/project_actor_label.go` (novo; ler `ingest_fact.go` e `update_settings.go` para o padrão de use case): `labeled` → upsert com `source='directory'` se `source_at` for mais novo; `forgotten` → delete.
- `internal/audit/adapters/postgres/entries.go`: `saveActorLabel` com `WHERE actor_labels.source <> 'directory'` para o caminho `fact`; novas queries `saveDirectoryLabel` e `deleteActorLabel`; `domain/ports.go` com os métodos.
- `internal/audit/eventsapi/`: handler para `*.actor.*.v1`, tópicos configuráveis (`KIROKU_DIRECTORY_TOPICS`, padrão `kagi.actor.v1`), no mesmo worker `ingest` com roteamento por tipo, ou worker `directory` em `KIROKU_WORKERS`.
- `ingest_fact.go`, `buildAuditDraft`: `Actor.Label = cmp.Or(fact.ActorLabel, fact.Operator.Name)`; tirar `name` do bloco `operator` em `details` (só entradas novas; as antigas seguem verificáveis porque o hash é sobre o `details` gravado).
- `httpapi/api.go`: documentar que `actor.label` é o nome de exibição atual, apagável.

### kanri

- `internal/platform/audit/audit.go`: preencher `fact.ActorLabel = e.Actor.Name`; manter `Operator.Name` por compatibilidade até o Kiroku novo estar no ar (o Kiroku o tira do hash).

### nagare

- `internal/webhooks/adapters/postgres/audit.go`: `ActorLabel` a partir de `auth.ReadActorLabel(ctx)`.

### kura

- Nada. Os fatos de domínio continuam sem nome; as entradas do Kura ganham nome pelo join com a projeção.

### mado (`kum-129-mado`)

- `internal/console/adapters/kagi/client.go`: já lê `name`; trocar a ordem para `cmp.Or(claims.Name, claims.DisplayName, claims.PreferredUsername)` não é preciso se o claim vier só como `name`. Pedir `profile` (e `email`, se aprovado) no `scope` do login.
- `web/src/lib/people.ts`: deixa de ser usado para a própria pessoa; na Auditoria, mostrar `actor.label` quando vier e cair no hook só quando faltar.
- ADR 24: atualizar 13.1, 13.7 e a tabela de dependências apontando para este ADR.

### architecture

- Este ADR e um ajuste no ADR 23 (tabela "Operador da Kumi" e seção 6 "E-mail do ator": label = nome de exibição, fontes e precedência).

## Tamanho aproximado

| Repo | Tamanho |
|---|---|
| libs (`actorfact`, `ReadActorLabel`) | S |
| kagi (atributo `name`, reconciliador de apps, fatos de diretório, backfill, opcional filtro de e-mail no fork) | M |
| kiroku (migração, projeção, precedência, operador fora do hash) | M |
| kanri, nagare | S cada |
| mado | S |
| **Total** | **M/L** (dá para fatiar: fase 1 = ponto A + B1, S/M; fase 2 = B3 + operador fora do hash, M) |

## Action Items

1. [ ] Dono do produto responde às perguntas abaixo.
2. [ ] libs: `actorfact` e `ReadActorLabel` (PR primeiro; os outros dependem).
3. [ ] Kagi: `name` no console e nos apps M2M, reconciliador de apps, `ActorLabel` nos fatos de auditoria.
4. [ ] Kanri e Nagare: `ActorLabel`.
5. [ ] Mado: lê `name` do ID token; Auditoria usa `actor.label`.
6. [ ] Kiroku: projeção de diretório, precedência e operador fora do hash.
7. [ ] Kagi: fatos `actor.labeled/forgotten` e backfill.
8. [ ] Card no Kagi: renomear e apagar pessoa (eliminação LGPD), emitindo os fatos.

## Perguntas que só o dono do produto responde

1. **O que é "as principais informações do usuário" na trilha?** A proposta é só o nome de exibição (o `actor_id` já identifica). E-mail na trilha facilita a leitura por auditor externo, mas é contato pessoal e aumenta o que a exportação e o stream levam para fora.
2. **O console precisa do e-mail da própria pessoa?** Se não, o ponto A não mexe no fork (só o atributo `name`).
3. **O nome do operador da Kumi pode sair do registro assinado** (ficar só `id`, papel, motivo, MFA e aprovador no hash, com o nome como label apagável)? Isso muda o ADR 23.
4. **Fase única ou duas fases?** Fase 1 (A + B1) resolve a tela já; fase 2 (B3) traz Kura/acessos com nome e eliminação. Ou começar direto por B3.
5. **Renomear e apagar pessoa no Kagi** entram no roadmap agora (necessários para eliminação de titular de ponta a ponta) ou ficam como card futuro?
6. **Apps (M2M) com nome na trilha:** usar o nome de exibição do app como label do ator `app`? Não é dado pessoal, mas é um claim a mais nos tokens de app.

## Respostas (2026-12-18)

- **O que vai para a trilha:** só o nome de exibição; o e-mail não vai.
- **E-mail no console:** não é necessário agora; o fork do Kagi não muda para isso, só o `name` entra nos tokens do console.
- **Nome do operador da Kumi:** sai dos `details` assinados e vai para o label apagável. A ADR 23 é ajustada junto. Substituída em 2026-12-24: na trilha de um cliente, o nome não aparece (última parte deste ADR).
- **Fases:** a parte A e o preenchimento de `actor_label` pelos produtores entram na fase 1; a projeção de diretório no Kiroku entra na fase 3.
- **Renomear e apagar pessoa no Kagi:** ficam como dependência em card próprio; sem eles a eliminação de titular não fecha de ponta a ponta.
- **Ator `app`:** o label é o nome do app.

## Projeção de diretório: o que mudou ao implementar (2026-12-24)

O contrato está no `actorfact`, da `kumi-events`, com casos em `conformance/actor.yaml`, e o Kiroku já o consome.

| Ponto | Texto original | Como ficou | Por quê |
|---|---|---|---|
| Esquecimento no Kiroku | Apagar a linha de `actor_labels` | A linha fica sem nome, com `source = forgotten`, para sempre | Um fato atrasado (tópico de 7 dias, DLQ de 30) traria o nome de volta. Só o `actor_id` fica, e ele já está na cadeia |
| Ordem | O fato mais novo vence | Vale entre dois nomes. O esquecimento vence sempre, mesmo com horário anterior | Dois relógios diferentes não podem desfazer um pedido do titular. Um `actor_id` esquecido não volta a ser usado |
| Esquecimento no Kafka | Tombstone | Um registro com valor e sem nome. A compactação tira os nomes anteriores (`max.compaction.lag.ms` de um dia) | Quem reler o tópico do começo esquece de novo, inclusive depois de restaurar um backup |
| Tombstone | — | Só na remoção do tenant inteiro (ADR 44), um por chave, direto pelo producer | O outbox não guarda valor nulo. Repetir não muda nada |
| Trilha desligada | Não tratado | Os nomes entram sempre, e param quando a remoção do tenant fecha a entrada | O tópico é lido uma vez. Quem ligasse a trilha depois ficaria sem o nome de quem já existia. O nome já está no tópico compactado de qualquer forma |
| Consumo | Mesmo worker, por tipo | Grupo próprio, `kiroku-directory`, no worker `ingest` | Um nome com erro não segura uma entrada, e dá para reler só os nomes |
| Stream `kiroku.entry.v1` | Levava o nome do fato | Lê o nome de `actor_labels` ao gravar | Um fato atrasado mandaria ao cliente um nome já esquecido |

Alternativas recusadas para a trilha desligada: reler o tópico quando o cliente liga (um segundo caminho de leitura, por tenant) e o Kagi republicar a cada ligação (o Kagi passaria a depender da chave do Kiroku).

**O que o esquecimento não alcança:**

- O arquivo mensal com lock não leva o nome do ator, então não precisa mudar. A exceção são entradas gravadas antes da fase 1, que podem ter `details.operator.name`; não há nenhuma em produção.
- O `data_hash` da entrada é o SHA-256 do fato como chegou, com o nome. Não revela o nome, mas permite confirmar um palpite a quem tiver todos os outros campos do fato.
- O que já saiu com nome: exportações prontas (7 dias no bucket), `kiroku.entry.v1` (até 7 dias no outbox e 7 no tópico), os fatos de auditoria (7 dias no tópico, 30 na DLQ) e as cópias do cliente.

## O operador da Kumi na trilha de um cliente (2026-12-24)

Decisão do dono do produto, que substitui a resposta de 2026-12-18: **o cliente vê "Operador da Kumi" e o id, nunca o nome.** O nome gravado na trilha de um cliente não tinha como ser esquecido: o esquecimento sai no tenant da plataforma, e o RLS não alcança os outros. O ADR 41 pede que o cliente veja o ato, e o id basta para ele citar o caso à Kumi.

| Onde | Como ficou |
|---|---|
| Kanri e Kagi | Não mandam `actor_label` quando um operador age sobre um cliente. Na trilha da plataforma, o nome continua |
| Kiroku | Ignora o nome de todo fato com o bloco `operator`, mesmo que o produtor o mande. Protege contra fato atrasado, DLQ e produtor antigo |
| Trilha da plataforma | O nome vem do diretório (`kagi.actor.v1`), como o de qualquer pessoa, então pode ser esquecido |
| Nomes já gravados | A migração `00006` do Kiroku os apaga de `actor_labels`. As entradas e o hash não mudam |
| Mado | Escreve "Kumi operator" e o id a partir de `details.operator.role`, e não procura a pessoa no Kagi |
| Exportação e `kiroku.entry.v1` | Levam o id e `details.operator.role`, sem nome |

A regra fica no Kiroku, e não só nos produtores, porque é ele que guarda o nome. Alternativa recusada: mandar o esquecimento do operador para cada tenant em que ele agiu. Exigiria saber em quais tenants ele agiu e deixaria o nome visível até lá.

**O que não é alcançado:** exportações prontas e eventos já entregues antes da mudança, pelos mesmos prazos da seção anterior, e as entradas de antes da fase 1 com `details.operator.name`, que não existem em produção.

## O Kagi publica os nomes (2026-12-24)

| Ponto | Como ficou | Por quê |
|---|---|---|
| O que já foi publicado | Tabela `actor_names` no schema do Kagi, uma linha por ator, com o nome ou a marca de esquecido | Diz o que falta publicar sem ler o Kafka, e guarda as chaves que a remoção do tenant precisa marcar com tombstone (ADR 44) |
| Transação | O nome entra no outbox na transação do registro de auditoria, não na do motor de identidade, que é outra | O motor grava fora do `UnitOfWork`. O worker `actor-names` publica o que faltar se o processo cair entre as duas |
| Carga inicial | O mesmo worker: até 200 nomes a cada 5 segundos, uma passada por hora depois de terminar | Não cria rajada na subida, e reiniciar não publica de novo |
| Nome em branco ou igual ao e-mail | Não é publicado | O label nunca é o e-mail |
| Esquecimento | Só quando a pessoa é apagada: convite ou cadastro cancelado. Sumir do motor não basta | O esquecimento é definitivo, e uma leitura incompleta apagaria nomes válidos |
| Apps | Têm nome e nunca são esquecidos | Não são dado pessoal, e a trilha continua precisando do nome depois que o app é apagado |

**Falta:** renomear e apagar uma pessoa a pedido dela (rotas do Kagi, em card próprio) e o envio dos tombstones na remoção do tenant (ADR 44, entrega 3).

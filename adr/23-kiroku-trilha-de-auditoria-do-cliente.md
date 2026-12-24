# 23: Kiroku, a trilha de auditoria do cliente

- **Status:** Aceito em 2026-12-17 (desenho aprovado no KUM-127; implementação no KUM-128)
- **Data:** 2026-12-17
- **Base:** o artifact "Kumi: auditoria geral (proposta de arquitetura)" e a tabela de decisões dele. ADRs 02, 04, 07, 08, 10, 13, 15, 16, 21 e 22.
- **Ajusta:** `08` seção 1 (uma quarta classe de mensagem, `audit`), `08` seção 9 (o caminho do acesso), `10` (marca `x-kumi-audit` na operação).
- **Ajustado por:** `27` (o nome do operador sai dos `details` assinados e da trilha do cliente; o label é o nome de exibição, com fontes e precedência); `41` (o cliente liga e desliga o Kiroku, que começa desligado em tenant novo; o `audit_log` do Kagi fica; atos de operador em duas trilhas); `42` (o que o registro de acesso leva, e a DLQ do que não pode ser gravado, seção 4).
- **Número:** o artifact chamava este ADR de 17. O 17 nunca foi usado, mas os ADRs seguintes já foram escritos depois dele; o número é o próximo livre depois do 22.
- **Emenda (2026-12-22, ADR 42):** o `client.ip` do registro de acesso e o `client_ip` do fato de auditoria são o mesmo valor, lido pela `kumi-auth` atrás dos proxies de `AUTH_TRUSTED_PROXIES` (ADR 01). O serviço o pega de `auth.ReadClientIP`. No login do console, o IP continua vindo da asserção do Mado (ADR 30).

## Contexto

O cliente não tem um lugar único para ver quem fez o quê em todos os produtos, com prova de que nada foi alterado. O desenho aprovado no KUM-127 cria o **Kiroku** (記録, registro): um serviço que consome os eventos de domínio pelo Redpanda e os registros de acesso pelo OTel Collector, grava uma trilha por tenant encadeada por hash, assina um checkpoint por dia, arquiva por mês em object storage e serve uma API com filtros, `/verify` e exportação. Os produtos não sabem que ele existe.

O que o desenho já decidiu e este ADR só registra:

| Tema | Decisão |
|---|---|
| Modelo interno | sem CQRS nem event sourcing: a tabela encadeada é a que se consulta; código em `command` e `query`; réplica de leitura do Postgres se a consulta pesar |
| Entrada de mudança | fatos de domínio pelo outbox (ADR 08), com `ce_actorid` e `ce_actortype` (ADR 15) |
| Fatos que não são de domínio | classe nova `audit`, pelo mesmo outbox, nunca ao Nagare |
| Entrada de acesso | registro OTLP marcado `kumi.audit=access` → Collector → `kumi.access.v1` → Kiroku |
| Leituras com sucesso | decididas no produto: classe da rota (`x-kumi-audit: sensitive`) × política do tenant (`sensitive`, `all`, `none`) vinda de `kiroku.settings.v1`; padrão `sensitive` |
| Cadeia | por tenant e por tipo (mudança e acesso), `tenant_seq`, `prev_hash`, `record_hash` |
| Conteúdo | antes e depois dos campos não pessoais, só o nome dos campos pessoais que mudaram, SHA-256 do payload |
| Operador da Kumi | na trilha do tenant, com papel, identificador, motivo e MFA no registro assinado; sem o nome, que só a trilha da plataforma mostra (ADR 27); nunca e-mail nem telefone |
| Retenção | mudanças e negações: 13 meses no Postgres e 5 anos em arquivo; leituras com sucesso: 90 dias, sem arquivo; configurável por tenant |
| Comercial | incluído com qualquer produto; no SaaS, o cliente liga e desliga (ADR 41); no BYOC opcional |
| Trilha na infra do cliente (SaaS) | `kiroku.entry.v1` pelo Nagare, ou pull da API |
| `audit_log` do Kagi e do Kanri | passo 1 fato no outbox, passo 2 o console lê do Kiroku. A tabela do Kanri saiu; a do Kagi fica (ADR 41, seção 6) |

O que o desenho não cobriu e precisou de decisão está nas seções abaixo, cada uma com as opções e o ataque à escolha.

## Decisões

### 1. Serviço e repositório

- Repositório `kiroku`, Go, no layout do Nagare: `cmd/platform-kiroku`, `internal/audit/{domain,command,query,adapters,httpapi,eventsapi}`, `internal/platform/{bootstrap,httpkit,migrate}`, `migrations/kiroku`. Bootstrap pela `kumi-runtime` (`RUN_MODE=api|worker|all`). Os laços do worker são escolhidos por `KIROKU_WORKERS` (`ingest`, `access`, `relay`, `checkpoint`, `archive`, `export`, `retention`).
- Produto `kiroku` no registro de tenants: a API admite só tenants ativos com o produto (o `Gate` do ADR 13). A ingestão tira o tenant do envelope (`tenancy.IDResolver`, ADR 21), porque um evento escrito antes de uma suspensão também entra na trilha.
- O Kanri põe `kiroku` em todo tenant com algum produto, como já faz com o `nagare` (incluído, ADR 09 seção 4.2). No BYOC, o `tenants.json` lista `kiroku` quando o cliente o instala.

### 2. A classe `audit` e o fato `<produto>.audit.recorded.v1`

`kumi-events` ganha `catalog.ClassAudit` e o pacote `auditfact`, com o contrato único do fato de auditoria: `id`, `action`, `target_type`, `target_id`, `result`, `error_code`, `actor_label`, `client_ip`, `channel`, `reason`, `version`, `details`, `operator` (`id`, `role`, `reason`, `mfa`, `approved_by`; `name` só em produtores antigos, ADR 27) e `occurred_at`. O ator vai nos headers `ce_actorid` e `ce_actortype`, como em qualquer fato.

| Opção | Contra | Veredito |
|---|---|---|
| **Um tipo por produto, `<produto>.audit.recorded.v1`, no tópico `<produto>.audit.v1`, com a ação no payload** | o tipo não diz a ação; um consumidor que queira só uma ação filtra pelo payload | **Escolhida**: o Kagi já tem 28 ações e o Kanri 9; um tipo por ação seriam dezenas de tipos internos, cada um com schema, só para o Kiroku ler |
| Um tipo por ação (`kagi.audit.user_created.v1`…) | catálogo e AsyncAPI crescem a cada ação nova, sem consumidor que precise disso | Rejeitada |
| Tópico único `kumi.audit.v1` para todos os produtos | quebra a ACL por prefixo do ADR 08 seção 8 (cada produto só produz em `<produto>.*`) | Rejeitada |

Quem publica: o Kagi (as ações do `audit_log`, inclusive as que falharam, na transação própria do `recordFailure`), o Kanri (ações de operador sobre um tenant, na trilha **daquele** tenant) e o Nagare (assinatura criada, alterada, apagada, segredo rotacionado, recover, redeliver, retry, replay e desativação). O Kura não publica fatos `audit`: todas as mudanças dele já são fatos de domínio.

### 3. O ator nos eventos

`kumi-auth` ganha `ReadEventActor(ctx)` e `BuildEventActor(ctx, sistema)`: o ator vem dos claims verificados (`app` quando `sub` é vazio ou igual ao `client_id`, senão `user`) — o token de app do Kagi tem `sub = client_id` (ADR 25) e, sem claims, é o sistema (`system`, com o nome do job). O Kura troca `BuildTraceHeaders(ctx)` por `BuildHeaders(ctx, BuildEventActor(ctx, "kura"))` em todo ponto que grava no outbox; holds vencidos, agendamentos e fechamento saem com ator `system`.

`Claims` ganha `Name` (claim `name`) e `TokenID` (`jti`). O `Name` é o nome de exibição do ator: `ReadActorLabel(ctx)` o devolve, e o produtor o põe em `actor_label` do fato de auditoria, nunca em header nem em fato de domínio (ADR 27).

### 4. O caminho do acesso

**Onde a marca é decidida.** O desenho pôs a marca e a leitura da política na `kumi-runtime`. Ela fica na **`kumi-auth`**: é a `kumi-auth` que monta a `RoutePolicy` do OpenAPI (onde a classe `x-kumi-audit` mora), que conhece o resultado de token, escopo, tenant e rate limit, e que já tem os leitores por difusão em Kafka (revogação, rotação). A `kumi-runtime` não depende de Kafka e não vê a decisão de acesso.

- `RoutePolicy` passa a guardar, por rota, o `operationId` e a classe `x-kumi-audit` (só `sensitive` é aceito; outro valor reprova o contrato).
- `auth.WithAccessAudit(recorder)` faz o middleware relatar cada requisição autenticada depois da resposta (status final, inclusive o 403 do `Gate` e o 429), e o 403 de escopo. O 401 de token inválido não entra na trilha do cliente: sem token verificado não há tenant. Ele continua no log de operação.
- Pacote `kumi-auth/accessaudit`: `ShouldRecord` decide; o `Recorder` grava **um** registro `slog` com `kumi.audit=access` e os atributos `kumi.access.id` (UUIDv7, a chave de dedup), `kumi.product`, `tid`, `sub`, `client_id`, `jti`, `route` (o `operationId`), `http.method`, `http.route` (o padrão da rota, quando a requisição casou com uma), `url.path` (o caminho pedido, limpo e limitado a 1024 bytes), `http.status`, `error.code`, `client.ip` (o endereço de quem chama, lido atrás dos proxies confiáveis, ADR 01) e `kumi.access.sensitive`. O trace vai pela ponte OTel do `slog`.

| Requisição | Marcada? |
|---|---|
| 403 (escopo, tenant) ou 429 | sempre |
| escrita com sucesso | não: o fato de domínio já a registra |
| leitura com sucesso, rota `sensitive` | política `sensitive` ou `all` |
| leitura com sucesso, rota comum | só política `all` |
| outro 4xx ou 5xx | não |
| 401 sem token verificado | não (sem tenant) |

**Fonte da política.** `AUDIT_ACCESS_READS`: `kiroku` (lê `kiroku.settings.v1` por difusão, padrão `AUDIT_DEFAULT_READS=sensitive` para tenant sem registro), `off`, `sensitive` ou `all` (valor fixo, para o BYOC sem Kiroku). O padrão da variável é `off`: um produto sem configuração não manda leitura a ninguém. O chart do SaaS liga `kiroku`.

**Do Collector ao Kiroku.** O desenho previa o Collector convertendo o registro num CloudEvent `kumi.access.recorded.v1`. Não há processador no Collector contrib que escreva headers `ce_*` por registro no Kafka.

| Opção | Contra | Veredito |
|---|---|---|
| **O Collector exporta os registros marcados em `otlp_json` para `kumi.access.v1`; o Kiroku decodifica o OTLP** | o tópico não é CloudEvent; o Kiroku tem um consumidor próprio para ele | **Escolhida**: nenhuma peça nova no Collector, só um pipeline com `filter` e o exporter `kafka` do contrib |
| Processador próprio no Collector que monta o CloudEvent | um build próprio do Collector para manter e entregar a todo BYOC | Rejeitada |
| O produto publica o acesso direto no Kafka | traz o Kafka para o caminho de leitura e perde a fila em disco do Collector; o `08` já rejeitou | Rejeitada |

O consumidor de acesso usa o grupo `kiroku-access`, o mesmo `inbox` (dedup por `kumi.access.id`) e a mesma cadeia. O que nunca vai poder ser gravado, como um registro ilegível, sem `tid` ou sem id, vai para a DLQ do grupo (`kiroku-access.dlq`), conta em `kumi.events.dead_letters` e pode ser reprocessado. De uma mensagem com vários acessos, só o ruim vai. Uma falha passageira do banco espera e tenta de novo, sem avançar a posição. A configuração de referência do pipeline fica em `kiroku/deploy/otel-collector/access-pipeline.yaml`.

### 5. Política de leituras: dono, formato e trilha

- Tabela `settings` no Kiroku, por tenant: `access_reads` (`sensitive` padrão), `stream_kinds` (o opt-in do `kiroku.entry.v1`, vazio por padrão), `change_hot_days` (395), `access_hot_days` (90), `archive_years` (5) e `version`.
- `PUT /kiroku/v1/settings` (`kiroku:settings:write`) grava, publica pelo outbox `kiroku.settings.updated.v1` (classe controle, tópico compactado `kiroku.settings.v1`, chave `<tid>:<tid>`, payload `{tenant_id, access_reads, version}`) e grava uma entrada de mudança `kiroku.settings.updated` na cadeia do tenant, com o antes e o depois.
- Retenção tem piso: `change_hot_days` ≥ 30, `access_hot_days` entre 1 e 395, `archive_years` entre 1 e 10. O cliente encurta a trilha quente, mas não a apaga.

### 6. Armazenamento, RLS e só acréscimo

Schema `<base>_kiroku` (`DATABASE_SCHEMA`, padrão `kiroku`), um para todos os tenants, RLS com `NULLIF` e `FORCE` em toda tabela com `tenant_id` (ADR 07 e 21). Três papéis, como o Kura e o Nagare:

| Papel | Usa | Pode |
|---|---|---|
| aplicação (`DATABASE_URL`) | API e ingestão | `SELECT` e `INSERT` nas entradas; nunca `UPDATE`, `DELETE` nem `TRUNCATE` |
| jobs (`KIROKU_JOBS_DATABASE_URL`) | checkpoint, arquivo, exportação, relay, um tenant por transação | o mesmo; o `migrate` recusa superusuário, `BYPASSRLS` ou herdeiro do dono |
| manutenção (`KIROKU_MAINTENANCE_DATABASE_URL`, o dono) | partições e expurgo | criar partições e apagar o que venceu |

- `entries` é particionada por mês em `recorded_at`, compartilhada entre tenants. Um trigger recusa qualquer `UPDATE` e `TRUNCATE`, e recusa `DELETE` a menos que a transação tenha `kiroku.purge = on`, o que só a função de expurgo do papel dono faz. A aplicação e os jobs não têm o privilégio (`REVOKE`).
- **Retenção por tenant em partições compartilhadas.** Com prazos por tenant, não dá para só derrubar a partição do mês.

| Opção | Contra | Veredito |
|---|---|---|
| **Partição mensal compartilhada; expurgo apaga as linhas vencidas de cada tenant (só as já arquivadas, nas mudanças); a partição vazia e antiga é derrubada** | `DELETE` em vez de `DROP` para tenants com prazo menor que o maior | **Escolhida**: o prazo padrão é igual para quase todos, então a maioria das partições vence inteira |
| Partição por tenant e mês | partições × tenants, o que o `07` e o `08` recusaram | Rejeitada |
| Prazo único por instalação | contraria a decisão "configurável por tenant" | Rejeitada |

- **Label do ator.** O desenho guarda o `actor_label` fora do hash para poder apagá-lo. Com a tabela só de acréscimo, ele não fica na linha da entrada: vai para `actor_labels (tenant_id, actor_id, label)`, mutável, juntado na leitura. Esquecer uma pessoa apaga o nome e deixa a linha como marca (ADR 27, emenda de 2026-12-24); a entrada e a cadeia não mudam.
- **O que é o label (ADR 27).** O nome de exibição do ator, nunca o e-mail: de uma pessoa, o claim `name`; de um app, o nome do app. Fontes, em ordem de precedência: (1) a projeção de diretório do IdP (`<produto>.actor.labeled.v1`, fase 3), que sempre vence; (2) o `actor_label` do fato de auditoria, preenchido pelo produtor a partir do token; (3) num fato de produtor antigo, o `operator.name`. O Kiroku tira `name` do bloco `operator` antes do hash e o usa como label; `id`, `role`, `reason`, `mfa` e `approved_by` seguem no hash.

### 7. A cadeia

- Uma cabeça por `(tenant_id, chain)` em `chain_heads`, com `last_seq` e `last_hash`, travada com `FOR UPDATE` na transação da ingestão: a ordem do `tenant_seq` é a ordem de commit, sem buraco, como o `seq` do Nagare (ADR 18).
- `record_hash = SHA-256("kiroku.v1\n" ‖ prev_hash ‖ "\n" ‖ JSON canônico ‖ "\n" ‖ data_hash)`, em hex. O JSON canônico tem as chaves em ordem e os campos `tenant_id`, `chain`, `seq`, `event_id`, `source`, `kind`, `action`, `target_type`, `target_id`, `actor_id`, `actor_type`, `result`, `error_code`, `client_ip`, `trace_id`, `occurred_at` (RFC 3339 com nanossegundos, UTC), `recorded_at` e `details`. O `prev_hash` da primeira entrada é 64 zeros.
- `data_hash` é o SHA-256 dos bytes do payload como chegaram. Para o acesso, dos atributos do registro OTLP em JSON canônico.
- **Verificar** é recalcular cada hash e conferir cada elo de um intervalo; o resultado diz o primeiro `seq` quebrado e o motivo (`hash_mismatch`, `broken_link`, `gap`) e o checkpoint mais próximo que cobre o intervalo.

### 8. O que a entrada guarda de um fato de domínio

Os payloads dos produtos são o recurso inteiro (ADR 08). O Kiroku guarda em `details.changes`:

- dos campos **não pessoais**, o antes e o depois;
- dos campos **pessoais**, só o nome do campo que mudou.

Para saber o "antes" sem copiar o payload, o Kiroku mantém `target_states (tenant_id, target_type, target_id)`, mutável e fora da cadeia, com o último valor dos campos não pessoais e, dos pessoais, só um HMAC-SHA256 de cada campo com um sal aleatório da própria linha.

| Opção | Contra | Veredito |
|---|---|---|
| **Estado do alvo com valores não pessoais e HMAC dos pessoais** | uma tabela a mais; quem lê o banco e o sal pode testar valores de pouca entropia (data de nascimento) | **Escolhida**: o mesmo acesso já lê o dado no banco do produto; apagar o titular é apagar a linha |
| Produto manda a lista de campos mudados num header | todo comando de todo produto precisa calcular o diff | Rejeitada |
| Guardar só o hash do payload, sem diff | contraria a decisão de conteúdo | Rejeitada |

A classificação dos campos fica no Kiroku, por agregado (`internal/audit/domain/fields.go`): agregados conhecidos do Kura com os campos pessoais listados; **agregado desconhecido trata todo campo como pessoal** (falha fechada: só nomes, nunca valores).

### 9. Checkpoint assinado

- Um checkpoint por dia (00:00 UTC) por tenant e cadeia que andou desde o anterior: `{tenant_id, chain, seq, record_hash, at}` em JSON canônico, assinado pela porta `kumi-keys`, anel `kiroku-checkpoint`.
- **ES256, não Ed25519.** O desenho dizia Ed25519. A porta `kumi-keys` só tem ES256, e o ADR 22 já pesou isso para a licença: um segundo algoritmo no verificador sem ganho real. O cliente verifica com qualquer biblioteca JOSE.
- Servido em `GET /kiroku/v1/checkpoints` e com as chaves públicas em `GET /kiroku/v1/checkpoints/keys` (JWK Set); publicado em `kiroku.checkpoint.signed.v1` (fato de domínio público, tópico `kiroku.checkpoint.v1`).
- Sem porta de chaves configurada, o laço de checkpoint não sobe e o `/readyz` do worker avisa; a cadeia e o `/verify` funcionam sem ele.

### 10. Arquivo mensal, expurgo e exportação

- Object storage compatível com S3 pela biblioteca `minio-go` (Apache 2.0, sem conta, MinIO no teste). O bucket precisa de object lock; o Kiroku grava em modo `COMPLIANCE` com retenção `archive_years`.
- **Arquivo:** depois que um mês fecha, por tenant, a cadeia de mudança vira `<tenant>/change/<aaaa-mm>.ndjson.gz` e `<tenant>/change/<aaaa-mm>.manifest.json` (primeiro e último `seq` e hash, SHA-256 do arquivo, contagem, checkpoints do mês). A linha em `archives` só é gravada depois dos dois objetos.
- **Expurgo:** mudanças mais velhas que `change_hot_days` **e** arquivadas; acessos mais velhos que `access_hot_days`, sem arquivo. Uma mudança sem arquivo nunca é apagada: sem object storage, a trilha fica toda no Postgres e o worker avisa.
- A cadeia continua depois do expurgo: o `prev_hash` da primeira entrada quente é o `last_hash` do manifesto do mês anterior, e o `/verify` aponta o manifesto quando o intervalo começa antes da parte quente.
- **Exportação:** `POST /kiroku/v1/exports` com o formato (`csv` ou `ndjson`) e os filtros de `GET /entries`; o laço `export` grava o arquivo em `exports/<tenant>/<id>`, e `GET /exports/{id}` e `GET /exports/{id}/content` devolvem o estado e o arquivo. O arquivo vence em 7 dias.

### 11. API e escopos

| Rota | Escopo |
|---|---|
| `GET /kiroku/v1/entries` (`from`, `to`, `source`, `kind`, `actor`, `action`, `target_type`, `target_id`, `result`, cursor) | `kiroku:audit:read` |
| `GET /kiroku/v1/entries/{entry_id}` | `kiroku:audit:read` |
| `GET /kiroku/v1/entries/{entry_id}/verify`, `POST /kiroku/v1/verify` | `kiroku:audit:verify` |
| `GET /kiroku/v1/checkpoints`, `GET /kiroku/v1/checkpoints/keys` | `kiroku:audit:verify` |
| `POST /kiroku/v1/exports` | `kiroku:exports:write` |
| `GET /kiroku/v1/exports/{export_id}`, `.../content` | `kiroku:audit:read` |
| `GET /kiroku/v1/settings` / `PUT` | `kiroku:audit:read` / `kiroku:settings:write` |

- Spec gerada com huma e `kumi-openapi`, snapshot commitado e teste de drift (ADR 10, 12, 20). As rotas de entradas são `x-kumi-audit: sensitive`: o próprio Kiroku audita quem lê a trilha.
- O Kagi ganha os escopos no catálogo, a audiência `kiroku` e o papel `auditor` com `kiroku:audit:read` e `kiroku:audit:verify`.
  - **Atualização (ADR 25):** o `tenant-admin` também recebe `kiroku:audit:read` e `kiroku:audit:verify`.

### 12. `kiroku.entry.v1` para o SIEM

Tipo `kiroku.entry.recorded.v1`, fato de domínio **público**, no tópico `kiroku.entry.v1`, escrito pelo outbox na transação da ingestão quando o tenant pôs o `kind` da entrada em `stream_kinds`. O payload é a entrada como `GET /entries/{id}` a devolve. O Nagare ganha os dois tipos públicos do Kiroku no catálogo, e o cliente assina como qualquer evento (webhook ou pull com cursor).

### 13. Destino do `audit_log` do Kagi e do Kanri

> **Ajuste do `41` (seção 6):** o passo 3 do Kagi não acontece. O `audit_log` e o `GET /v1/audit` ficam, porque o cliente pode desligar o Kiroku e ainda precisa ver quem mexeu no acesso.

- **Kanri:** passos 1 e 3 juntos. Nada lê o `audit_log` do Kanri (não há rota), então a tabela sai na mesma mudança em que o fato passa a ser publicado. Cada ação de operador sobre um tenant vira um fato `kanri.audit.recorded.v1` com `tenant_id` do tenant alvo e o bloco `operator` (papel `kumi_operator`, `sub`, motivo, MFA e, no encerramento, quem aprovou); o nome do claim `name` vai em `actor_label` só no fato da trilha da plataforma (ADR 27). Ação sem tenant alvo (planos) vai para a trilha do tenant de plataforma.
- **Kagi:** passos 1 e 2 agora. O fato sai na mesma transação do `INSERT` no `audit_log` (ou na transação própria da falha); `GET /v1/audit` responde com `Deprecation: true` e `Link: </kiroku/v1/entries?source=kagi>; rel="successor-version"`. O passo 3 (migração que remove a tabela, o trigger, a rota) fica para quando a tela Auditoria do Mado ler do Kiroku: até lá o console ainda pode ler a rota antiga.

### 14. Sozinho no BYOC

O mesmo binário com `TENANCY_FEED=file`, um tenant, sem Kanri, sem Nagare e com qualquer emissor OIDC que a `kumi-auth` aceite. Sem object storage, sem arquivo e sem expurgo de mudanças; sem porta de chaves, sem checkpoint. O Kura sem Kiroku: `AUDIT_ACCESS_READS=off`, nenhum código a mais roda.

## Ataque à escolha

1. **"Um registro OTLP não é CloudEvent; o Kiroku tem dois formatos de entrada."** Tem, e os dois chegam ao mesmo `Normalize`. O formato do acesso é o OTLP, um padrão aberto que todo SIEM lê; o custo é um decodificador de 100 linhas contra um build próprio do Collector em cada BYOC.
2. **"O `target_states` é mutável; isso não fura o só acréscimo?"** A cadeia é só acréscimo; o `target_states` é um cache para calcular o próximo diff. Se ele sumir, o próximo fato do alvo sai sem "antes" (`details.changes` vazio, `details.baseline=true`), e a verificação continua valendo.
3. **"O `FOR UPDATE` na cabeça serializa a ingestão do tenant."** Serializa por tenant e por cadeia, e é o que dá ordem sem buraco; leituras não seguram as mudanças porque têm cadeia própria. Um tenant com milhares de mudanças por segundo seria o sinal para cadeias por agregado, não para abrir mão da ordem.
4. **"`DELETE` numa tabela de auditoria."** Só o papel dono, só por função, só do que venceu e, nas mudanças, só do que já está no arquivo com object lock. O `REVOKE` e o trigger seguram a aplicação e os jobs.
5. **"A política de leitura padrão `off` no produto deixa o SaaS sem leituras se o chart esquecer."** O chart do SaaS liga `kiroku`, e o teste do produto prova o caminho; `off` como padrão evita que um BYOC sem Kiroku mande dado de leitura para onde não pediu.
6. **"Ator `system` com o nome do job em vez de um id."** É o que o ADR 08 previu (`system`); o nome do job basta para dizer "foi o vencimento do hold".

## Consequências

- **libs:** `kumi-events` com `ClassAudit` e `auditfact`; `kumi-auth` com `ReadEventActor`, `Claims.Name` e `TokenID`, a classe de auditoria na `RoutePolicy`, `WithAccessAudit` e o pacote `accessaudit`.
- **Kura:** ator em todo fato; `x-kumi-audit: sensitive` nas leituras de titular, saldo e extrato, e um teste que reprova rota com dado de titular sem a marca; o `Recorder` e a fonte de política ligados ao middleware.
- **Nagare:** outbox e relay próprios, fatos `nagare.audit.recorded.v1`; catálogo com os tipos públicos do Kiroku; o `Recorder`.
- **Kagi:** fato `kagi.audit.recorded.v1`; `GET /v1/audit` depreciada; escopos, audiência e papel `auditor`.
- **Kanri:** fato `kanri.audit.recorded.v1` com o operador; `audit_log` removida; `kiroku` incluído com qualquer produto.
- **Kiroku:** serviço novo, com os testes de cadeia, adulteração, isolamento, política e BYOC.

## Para depois

- Total de controle do `daily_close` (contagem de eventos por tenant e dia, conferida pelo Kiroku): muda o payload do fechamento do Kura e o ADR 04; card próprio.
- Entrada de eventos de sistemas do cliente (decidido: fora por enquanto).

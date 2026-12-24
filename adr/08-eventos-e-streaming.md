# 08: Eventos internos e streaming de eventos para o cliente

- **Status:** Aceito em 2026-12-17 (escolhas em "Escolhas aprovadas")
- **Data:** 2026-12-17
- **Base:** `00` a `07` desta pasta. Relacionados: ADR-0004 (outbox), ADR-0018 (expiração de holds), ADR-0020 (Nagare), ADR-0023 (consumidor travado), ADR-0026 (fechamento diário), ADR-0027 (fronteiras e BYOC), ADR-0035 (índices).
- **Conferir com:** `09-plano-de-controle.md` (decidido em paralelo; ver "Conflitos").

## Contexto

Os eventos da Kumi servem a quatro coisas:

1. **Integração entre produtos e plataforma:** o projetor do Kura, o registro do tenant (`kanri.tenant.v1`), a revogação (`kagi.access.v1`), o provisionamento (`hashira.provisioning.v1`).
2. **Medição de uso:** o Kanri mede pelos eventos de negócio do outbox (`04`, seção 5).
3. **Entrega ao cliente:** o Nagare leva os eventos até o cliente por webhook (ADR-0020).
4. **Auditoria das mudanças.**

Já decidido nos ADRs aceitos: borda só de transporte (`01`); validação única no produto (`02`); estado do tenant em memória alimentado por evento, com revalidação periódica (`02`, `03`); cota medida de forma assíncrona pelos eventos do outbox (`04`); RLS por `tid` em tabelas compartilhadas, sem schema por tenant (`07`).

### O que existe no código (lido nesta sessão)

**`kumi-events` (Go, franz-go):**
- CloudEvents 1.0 em modo binário: headers `ce_specversion`, `ce_id` (UUIDv7), `ce_source`, `ce_type`, `ce_time`, `ce_subject` (id do agregado), `ce_tenantid`, `ce_aggregatetype`, `ce_aggregateversion`, mais `content-type` e `traceparent` (`go/cloudevent/event.go:16-39`, `record.go:22-69`). O valor é o JSON do recurso REST inteiro.
- Chave da partição `<tenant_id>:<aggregate_id>` (`record.go:18-20`).
- Consumidor em grupo, commit manual depois do efeito, uma goroutine por partição em ordem, 5 tentativas em memória (100 ms a 5 s), depois `<topic>.dlq` com headers `kumi_dlq_*` (`consumer/processor.go:103-185`).
- Dedupe: só a interface `Deduper` e uma implementação em memória. O Kura implementa a tabela `inbox` na mão; o Kagi confia na versão.
- Não há schema dos eventos, `ce_dataschema`, registry, AsyncAPI nem política de evolução. O payload é o struct gerado do OpenAPI REST.

**Outbox (`kumi-store/go/outbox`, relay no `kumi-events`):**
- Tabela na mesma transação do comando, uma por schema de tenant, com RLS por `kumi.tenant_id`.
- Relay por polling de 1 s por tenant, `pg_try_advisory_xact_lock` por outbox, `FOR UPDATE SKIP LOCKED`, envio em ondas de um registro por chave em ordem de `aggregate_version`, marca `published_at` depois do envio (pelo menos uma vez).
- Faltam: limpeza das linhas publicadas (o outbox cresce para sempre), teto de tentativas (uma mensagem que nunca publica trava a chave), métricas de backlog e de idade.

**Tópicos:**
- Kura: `kura.transaction.v1`, `kura.hold.v1`, `kura.scheduled_transaction.v1`, `kura.daily_close.v1`, `kura.{ledger,asset,account,balance_key,route,holder,fee_package}.v1`. Tipos `kura.<agregado>.<verbo>.v1`.
- Kagi: `kagi.access.v1` (`kagi.access.revoked.v1`) e `kagi.key.v1` (`kagi.key.rotated.v1`), com `aggregate_version` = `UnixMilli`. Até o ADR 25 os dois tipos saíam sem `.v1` e o relay os recusava.
- Dev: 3 partições, replicação 1, 7 dias, `delete`. A lista de tópicos está escrita à mão em quatro lugares (script do compose, `values.yaml` do chart, provisionador, projetor). Com `auto_create_topics_enabled: false`, os `.dlq` precisam ser criados à mão.
- A retenção de 7 dias contradiz o `Reproject` do Kura, que exige o log completo.

**Consumidores:** projetor do Kura (grupo, inbox no Postgres), Kagi lifecycle (grupo), provisionamento (cliente próprio, sem DLQ), `hashira.Watcher` e `revocation.Watcher` (sem grupo, toda réplica lê tudo; a revogação segura a prontidão até o fim do lookback).

**Nagare (ADR-0020, `kumi-blocks/nagare`):**
- Consome os tópicos do catálogo embutido (6 tipos do Kura), grava `events` uma vez por `ce_id` e cria `deliveries` únicas por `(subscription_id, event_id)`.
- Standard Webhooks v1 (HMAC-SHA256, `whsec_`, `webhook-id` = id do evento), corpo CloudEvent estruturado sem as extensões internas.
- Rotação com sobreposição (24 h padrão, até 7 dias), backoff 30 s → 4 h com jitter, `Retry-After` respeitado, circuito por assinatura, entrega vence em 72 h e vira `dead`, retry e replay das `dead`, proteção SSRF no cadastro e na conexão.
- Escopos `webhooks:{subscriptions,deliveries}:{read,write}`.
- Faltam: API de eventos e pull com cursor, reenvio do que já foi entregue, desativação automática do endpoint, evento de teste. Dados em schema por tenant (contra o `07`).

### Lerian (estudo `07 - Plataforma`, Streaming Hub e System Facts)

| Vale copiar | Fraqueza deles |
|---|---|
| CloudEvents binário no Kafka, roteado por header, não por tópico | Midaz e Tracer publicam **sem outbox** e engolem erro de publicação: evento perdido em silêncio. Outros produtos usam outbox. A durabilidade muda por produto. |
| Manifesto de eventos por produto e catálogo central; assinatura validada contra o catálogo (`422 unknown_event_type`) | Sem reenvio: eventos que chegam com o destino desativado **não são entregues nunca**; `resume` só traz eventos novos |
| Dedup por `ce-id` dentro do tenant; quarentena para evento sem tenant ou com id inválido | DLQ opaca: só uma contagem no `/health`, retida por 7 dias, sem listar nem reprocessar |
| Rotação de segredo com sobreposição de 24 h e duas assinaturas | Assinatura própria (`X-Webhook-Signature: v1,sha256=<hex>`): cada cliente escreve o verificador |
| Desativação automática com dois critérios (120 h contínuas e falhas espalhadas por 12 h), evento `hub.destination.disabled`, e `verify` para voltar | Pull com cursor guardado no servidor e que só anda: pausar pula eventos, `?after=` adiante abandona o intervalo, dois consumidores disputam o cursor |
| Pull com `retention_loss`: a lacuna por retenção é explícita | Retenção do pull desligada por padrão; o armazenamento cresce sem limite |
| Idempotência obrigatória nas mutações, `ETag`/`If-Match`, `404` uniforme entre tenants | Autorização grossa: tudo é `subscriptions`/`post`, sem escopo para consumir; `AUTH_REQUIRED=false` por padrão |
| Tenant só do token; `ce-tenantid` validado na ingestão | Midaz grava o literal `default` quando não há tenant; BYOC ignora `ce-tenantid` e exige barramento dedicado |
| Assume-role com `ExternalId` para SQS e EventBridge | O nome do tipo existe em três formas (`ce-type`, chave do catálogo, `X-Lerian-Event-Type`) e o canônico some em SQS e EventBridge |

**Leitura:** a Lerian tem a casca de um produto de streaming (catálogo, verificação de destino, desativação, pull). A Kumi já tem o mais difícil, que é a garantia: outbox transacional em todo produtor, dedup por id e reenvio das falhas. O que falta à Kumi é a casca: contrato de evento escrito, catálogo gerado, API de eventos, pull e desativação.

### Mercado (fontes no fim)

- **CloudEvents 1.0:** `id`, `source`, `specversion` e `type` obrigatórios; `source`+`id` único, e a repetição com o mesmo id é duplicata. Extensões só com `a-z0-9`. Mudança incompatível troca o `type` e o `dataschema`, com o produtor emitindo os dois por um tempo. No Kafka, modo binário com headers `ce_`.
- **Outbox:** relay publica pelo menos uma vez, consumidor idempotente, ordem por agregado pela chave (Debezium usa `aggregateid` como chave).
- **Evolução de schema:** o padrão do Confluent é `BACKWARD`; `*_TRANSITIVE` compara com todas as versões. O registry do Redpanda aceita JSON Schema, mas **sem `$ref` externo**.
- **AsyncAPI 3.0:** canais (tópico), operações (send e receive), mensagens (payload e headers) e bindings Kafka com partições, réplicas, `retention.ms`, `cleanup.policy` e chave.
- **Kafka:** pelo menos uma vez; produtor idempotente por padrão (`acks=all`), ordem total por partição. Consumidor idempotente com tabela `(assinante, id)` na mesma transação. Retry não bloqueante com tópicos de retry e DLQ (Uber) troca a ordem pela vazão.
- **Standard Webhooks:** `webhook-id`, `webhook-timestamp`, `webhook-signature` (`v1,<base64 HMAC-SHA256>`), segredo `whsec_`, várias assinaturas na rotação, `410` desativa o endpoint. O assimétrico atual é `v2a` (ed25519); o `v1a` está depreciado.
- **Stripe:** retry por até 3 dias; reenvio manual por 15 dias no painel e 30 na CLI; sem ordem; segredo anterior ativo por até 7 dias na rotação; `GET /v1/events` com 30 dias, `starting_after`, `types`.
- **Svix:** imediato, 5 s, 5 min, 30 min, 2 h, 5 h, 10 h, 10 h; endpoint desativado depois de 5 dias de falha, com evento; "recover failed since", "replay missing" e reenvio individual; polling com iterator e commit de offset.
- **Pull:** Stripe (`starting_after`), Modern Treasury (`after_cursor`), GitHub (30 dias, `ETag`, `X-Poll-Interval`). O cursor é do cliente.
- **Multi-tenant no Kafka:** nomes hierárquicos, ACL por prefixo e quota por principal.

## Desenhos comparados

Feito à mão (ver "Nota de processo").

**Contrato do evento**

| Desenho | A favor | Contra | Veredito |
|---|---|---|---|
| **C1. Como hoje:** o struct gerado do OpenAPI, sem schema publicado | Zero trabalho | Mudança no REST muda o evento sem aviso; o cliente do webhook não tem contrato | Rejeitado |
| **C2. JSON Schema no repositório do produto + AsyncAPI 3.0 + checagem de compatibilidade no CI; sem registry em tempo de execução** | Um schema só: o `data` do evento é o mesmo componente do OpenAPI 3.1 (que é JSON Schema). Nada novo para operar. O cliente do webhook recebe JSON legível | A checagem só pega o que passa pelo CI | **Escolhido** |
| **C3. Registry do Redpanda em tempo de execução (JSON Schema ou Avro)** | O broker recusa evento fora do schema | Mais uma dependência no caminho do outbox, no BYOC também; sem `$ref` externo no JSON Schema; o webhook continua JSON; Avro troca o payload que o cliente vê | Rejeitado agora; o AsyncAPI deixa ligar depois |
| **C4. Protobuf + Buf** | Melhor checagem de quebra | O cliente final recebe JSON de qualquer jeito; dois formatos do mesmo recurso | Rejeitado |

**Pull com cursor para o cliente**

| Desenho | A favor | Contra | Veredito |
|---|---|---|---|
| **P1. Listagem de eventos com cursor do cliente** (`GET /v1/events?after=`, estilo Stripe e Modern Treasury) | Sem estado no servidor; reler é natural; vários leitores não disputam nada | O cliente guarda o cursor | **Escolhido** |
| **P2. Cursor guardado no servidor** (Lerian, Svix com `consumer_id`) | O cliente não guarda nada | Pausa pula eventos, leitores disputam, avanço adiante perde o intervalo (as fraquezas da Lerian) | Rejeitado |
| **P3. O cliente lê o Redpanda direto** | Vazão | Tópico interno vira contrato público; ACL por tenant num tópico compartilhado não existe | Rejeitado |

**DLQ dos consumidores internos**

| Desenho | A favor | Contra | Veredito |
|---|---|---|---|
| **D1. `<topic>.dlq` compartilhado (hoje)** | Já existe | Republicar no tópico original reentrega a todos os grupos; precisa criar um `.dlq` por tópico | Rejeitado |
| **D2. Uma DLQ por grupo consumidor (`<grupo>.dlq`) e reprocesso para `<grupo>.retry`, que o próprio grupo também lê** | O reprocesso só atinge quem falhou; um tópico por consumidor, não por tópico de origem | Um tópico a mais por consumidor | **Escolhido** |
| **D3. Retry não bloqueante em cadeia (Uber)** | Vazão | Quebra a ordem por agregado, que o projetor e o Kanri usam | Rejeitado como padrão |

## Decisão

### 1. Três classes de mensagem

| Classe | Exemplo | Quem lê | Vai ao cliente? |
|---|---|---|---|
| **Fato de domínio** | `kura.transaction.created.v1` | outros produtos, Kanri, auditoria, Nagare | Sim, se o catálogo marcar `public` |
| **Fato de controle** | `hashira.tenant.suspended.v1`, `kagi.access.revoked.v1` | réplicas dos produtos (estado em memória) | Nunca |
| **Comando e resposta** | `hashira.provisioning.requested.v1` e a resposta | o bloco destinatário | Nunca |

A classe e a visibilidade ficam no catálogo do produto (seção 3). O Nagare só consome tipos `public`. Um evento interno nunca sai por engano.

> **Atualização (ADR 23):** uma quarta classe, **fato de auditoria** (`audit`), para o que muda e não é fato de domínio (tentativas que falharam, ações de administração). Sai pelo mesmo outbox como `<produto>.audit.recorded.v1` no tópico `<produto>.audit.v1`, nunca é `public` e só o Kiroku a lê. Não é um segundo log: é a mesma transação e o mesmo relay.

### 2. Envelope: CloudEvents 1.0, modo binário no Kafka, estruturado no webhook

**Atributos** (headers `ce_*` no Kafka):

| Atributo | Valor | Muda |
|---|---|---|
| `id` | UUIDv7, gerado no outbox; a chave de dedup em todo lugar | — |
| `source` | `/<produto>` (ex. `/kura`) | hoje `kumi/core-kura` |
| `type` | `<produto>.<agregado>.<fato_no_passado>.v<major>` | Kagi ganha `.v1` |
| `subject` | id do agregado | — |
| `time` | instante do commit do fato (RFC 3339, UTC) | — |
| `datacontenttype` | `application/json` | — |
| `dataschema` | `urn:kumi:schema:<produto>:<tipo>` (URI de identificação, sem depender de domínio nem de rede) | **novo** |
| `tenantid` | `tid` do tenant, obrigatório | — |
| `aggregatetype`, `aggregateversion` | tipo e versão monotônica do agregado | Kagi para de usar `UnixMilli` |
| `actorid`, `actortype` | quem causou: `sub` ou `client_id` do token, e `user`, `app` ou `system` | **novo**, para auditoria (seção 9) |

- `traceparent` continua num header comum.
- A chave do registro Kafka continua `<tid>:<aggregate_id>`. Não usamos a extensão `partitionkey`: a chave já é ela.
- **No webhook e no pull:** o CloudEvent estruturado, só com `specversion`, `id`, `source`, `type`, `subject`, `time`, `datacontenttype`, `dataschema` e `data`. `tenantid`, `aggregate*` e `actor*` não saem: o tenant é o do token de quem assina, e o ator é dado interno.
- **Payload:** o estado completo do recurso, o mesmo schema do `GET` do produto (como a Stripe faz no evento "snapshot"). Ele carrega a `version` do recurso, e o cliente descarta o mais velho. Teto de 256 KiB por evento público. O que passa disso (por exemplo, partes do `daily_close`) é interno.

### 3. Nomes, versão e onde moram os schemas

- **Tipo:** `<produto>.<agregado>.<fato>.v<major>`, com o nome do produto, o mesmo do prefixo da API e dos escopos (`/kura/v1`, `kura:*` → `kura.*`). Escolha E1.
- **Tópico:** `<produto>.<agregado>.v1`. O `.v1` do tópico versiona a chave e a partição, não o payload. Um `v2` do tipo vai para o mesmo tópico.
- **Mudança compatível** (campo novo opcional, valor novo de enum documentado como aberto): mantém o tipo.
- **Mudança incompatível:** tipo novo `.v2`, `dataschema` novo, e o produtor publica `v1` e `v2` juntos por **180 dias** (escolha E3). O catálogo marca `v1` como `deprecated` com data.
- **Compatibilidade exigida:** `BACKWARD_TRANSITIVE` dentro do mesmo major: um consumidor novo lê qualquer evento antigo do mesmo major, que é o que o replay e o pull precisam.
- **Onde mora:** no repositório do produto, ao lado do OpenAPI:
  - o `data` de cada tipo é um componente do OpenAPI 3.1 do produto (o mesmo schema do recurso REST);
  - `api/asyncapi/<produto>-events.v1.yaml` (AsyncAPI 3.0) descreve canais, chave, mensagens, headers e os bindings Kafka (partições, retenção, `cleanup.policy`), mais as marcas `x-kumi-class` e `x-kumi-visibility`;
  - o CI roda a checagem de quebra entre o AsyncAPI e o schema do `main` e da última release. Quebra sem tipo novo reprova o PR.
- **Gerado do AsyncAPI** (uma fonte só, no lugar das quatro listas de hoje): as constantes de tipo e tópico em Go, a lista de tópicos do job do chart (com a DLQ e o retry de cada grupo), o catálogo que o Nagare carrega e a página do `kumi-api-docs`.
- Sem registry em tempo de execução (C3 rejeitado). O AsyncAPI já traz o binding de registry, se um dia valer a pena.

### 4. Outbox: como cada produto publica

Todo produtor publica **só pelo outbox**, na mesma transação do fato. Não existe publicação direta no Kafka para fatos de domínio nem de controle (é a fraqueza do Midaz e do Tracer). A exceção é a resposta do provisionamento, que passa a sair pelo outbox também.

- **Uma tabela `outbox` por banco de produto**, com `tid` e RLS (pelo `07`; hoje é uma por schema de tenant). O comando grava a linha com o `tid` já definido por `SET LOCAL kumi.tid`.
- **Relay:** um laço por banco, não por tenant. Ele atravessa tenants, então usa um papel próprio, sem `BYPASSRLS` geral, com uma política que só lhe permite `SELECT` e `UPDATE` no `outbox` (`07`, jobs entre tenants). Continua por polling (`FOR UPDATE SKIP LOCKED`, advisory lock por banco, lote de 100, ondas por chave em ordem de `aggregate_version`).
- **Ordem por agregado é garantida:** duas mudanças do mesmo agregado se serializam no lock da linha do agregado, e a segunda só fica visível depois da primeira. Entre agregados não há ordem, e ninguém deve depender dela.
- **Produtor Kafka:** idempotente (`acks=all`), explícito na configuração, não deixado ao padrão.
- **Poison:** depois de 20 tentativas, a linha vai para `quarantined_at`, libera a chave e dispara alerta. Ela só volta por comando do operador (`kumi-events outbox requeue`). Hoje uma linha ruim trava a chave para sempre. A queda do broker não conta tentativa (`15`, mudança de 2026-12-22).
- **Limpeza:** linhas publicadas há mais de 7 dias são apagadas pelo próprio relay, em lotes. O outbox não é histórico.
- **Métricas:** `kumi_outbox_pending`, `kumi_outbox_oldest_pending_seconds`, `kumi_outbox_quarantined`, `kumi_outbox_publish_duration_seconds`, sem tenant como label.
- **CDC (Debezium):** rejeitado. Kafka Connect seria mais uma peça para cada cliente BYOC, e o polling a 1 s cabe no atraso que o `04` aceita.

### 5. Tópicos no Redpanda

- **Compartilhados entre tenants, nunca um por tenant.** A chave `<tid>:<aggregate_id>` mantém a ordem por agregado e espalha tenants. Um tópico por tenant multiplicaria partições por tenants × agregados, e o isolamento é garantido de outro jeito (seção 8).
- **BYOC:** os mesmos tópicos, com um tenant. Nada muda no código.
- **Configuração** (do AsyncAPI, aplicada pelo job do chart; `auto_create_topics_enabled` continua `false`):

| Tópico | `cleanup.policy` | Retenção | Por quê |
|---|---|---|---|
| Fatos de domínio (`kura.*.v1`) | `delete` | 7 dias | Folga para consumidor parado. O histórico de longo prazo é o banco do produto, o `events` do Nagare (30 dias) e o `usage_records` do Kanri. |
| Estado do tenant (`kanri.tenant.v1`) | `compact` | último valor por `tid` | Uma réplica nova lê o estado de todos os tenants do tópico, sem depender de lookback |
| Revogação (`kagi.access.v1`) | `delete` | 1 dia | O lookback é de 20 min (`03`) |
| Rotação de chave (`kagi.key.v1`) | `compact` | último valor por `kid` | Estado |
| Comandos e respostas | `delete` | 7 dias | Saga com retentativa |
| `<grupo>.retry`, `<grupo>.dlq` | `delete` | 14 dias | Tempo de reprocessar |

- **Partições e réplicas:** no SaaS, 12 partições e replicação 3 com `min.insync.replicas=2` para fatos de domínio; nos tópicos de controle, 3. No dev e no BYOC pequeno, 3 partições e a replicação que o cluster tiver. Ficam como valores do chart, por instalação.
- **O `Reproject` do Kura deixa de depender do log completo:** ele reconstrói o modelo de leitura a partir do banco de escrita (ou do outbox recente), e não do Redpanda. O Redpanda é transporte, não fonte da verdade.
- **Sem armazenamento em camadas (tiered storage):** no Redpanda é recurso pago, contra a regra de só infra self-hosted sem licença.

### 6. Consumo interno

| Padrão | Para quê | Como |
|---|---|---|
| **Grupo** (`consumer.New`) | trabalho que acontece uma vez: projetor, Nagare, Kanri, auditoria, provisionamento | commit depois do efeito; dedupe durável |
| **Difusão** (toda réplica lê tudo, sem commit) | estado em memória: registro do tenant, revogação, chaves | do início do tópico compactado, ou de `agora − lookback`; prontidão só depois de alcançar o fim |

- **Idempotência:** a tabela `inbox (tid, consumer, event_id)` sai do Kura e vira peça da `kumi-store` (`inbox.ProcessOnce(tx, …)`), gravada na mesma transação do efeito (padrão "idempotent consumer"). O dedupe por versão (`stateDeduper` do Kagi) só vale para upsert de estado com versão monotônica, e assim fica documentado.
- **Retry:** 5 tentativas em memória, bloqueando a partição (mantém a ordem por agregado). A queda do banco não conta tentativa: o consumidor espera (`15`, mudança de 2026-12-22). Erro permanente (`MarkPermanent`, payload inválido, tenant desconhecido) vai direto à DLQ.
- **DLQ e reprocesso (D2):** `<grupo>.dlq`, com o tópico, a partição, o offset e o motivo nos headers. O operador usa `kumi-events dlq list|replay|purge --group <g>`; o replay republica em `<grupo>.retry`, que o mesmo grupo assina. Alerta em qualquer mensagem nova na DLQ.
- **Provisionamento:** passa a usar o consumidor da lib, com DLQ e resposta pelo outbox.
- **Tenant no consumo:** o consumidor tira o tenant só do `ce_tenantid` e faz `SET LOCAL kumi.tid` antes do efeito. O RLS do destino recusa qualquer mistura.

### 7. Entrega ao cliente pelo Nagare

O ADR-0020 continua valendo no que já existe. Esta seção acrescenta e muda.

**Webhook (mantido):** Standard Webhooks v1, `webhook-id` = id do evento, corpo CloudEvent estruturado, rotação com sobreposição de 24 h (até 7 dias, como a Stripe), backoff com jitter, `Retry-After`, circuito por assinatura, SSRF no cadastro e na conexão, entrega vence em 72 h e vira `dead`. Ed25519 (`v2a`) fica para quando um cliente pedir, no mesmo header.

**Novo:**

1. **API de eventos** (`webhooks:events:read`):
   - `GET /v1/events?after=<cursor>&types=<filtro>&limit=` (1 a 500, padrão 100), em ordem de chegada, com `next_cursor` e `has_more`;
   - `GET /v1/events/{event_id}`.
   - É o pull com cursor (P1). O cursor é opaco e do cliente; nada fica guardado no servidor, então pausar ou ter dois leitores não perde nada.
   - **Ordem do cursor:** o `events` ganha `seq` por tenant, tirado de um contador por tenant na mesma transação da ingestão. O contador serializa a ingestão do tenant, então a ordem do `seq` é a ordem de commit e um leitor nunca pula uma linha que ainda vai aparecer.
   - **Retenção:** 30 dias. Cursor mais velho que a retenção responde `410` com `NAGARE-0005 cursor_expired` e o cursor mais antigo válido. A lacuna fica explícita (a ideia do `retention_loss` da Lerian, como erro).
   - **Long polling:** `wait=` até 20 s, para quem não quer webhook nem quer martelar a API.
   - Rate limit do produto (`04`), como qualquer rota.
2. **Reenvio do que já foi entregue:**
   - `POST /v1/subscriptions/{id}/recover` com `since` (até 30 dias): cria entregas novas para todo evento do intervalo que casa o filtro, entregues ou não (o "recover" do Svix);
   - `POST /v1/events/{event_id}/redeliver` com `subscription_id`.
   - O `webhook-id` é o mesmo, então o dedup do cliente absorve o que ele já processou.
3. **Desativação automática:** depois de **5 dias** de falha contínua (Svix), ou na hora com `410 Gone` (Standard Webhooks), a assinatura vai para `disabled` e o Nagare emite `nagare.subscription.disabled.v1` (fato público, entregue às outras assinaturas do tenant e mostrado no console). Os eventos continuam gravados em `events`. Ao reativar, o cliente chama `recover` desde quando quiser, dentro dos 30 dias. **Nada se perde no período desativado** (a fraqueza principal da Lerian).
4. **Evento de teste:** `POST /v1/subscriptions/{id}/test` envia `nagare.ping.v1` assinado.
5. **Catálogo gerado:** o catálogo do Nagare passa a ser a união dos AsyncAPI dos produtos, só os tipos `public`, com schema e exemplo por tipo, servido em `GET /v1/event-types`.
6. **Dados no modelo do `07`:** tabelas compartilhadas com `tid` e RLS, um laço de despacho por banco com papel próprio, e não mais schema por tenant nem laço por tenant.
7. **Outros destinos** (SQS, EventBridge, RabbitMQ, Kafka do cliente): fora agora. Quando vierem, são outro tipo de destino da mesma assinatura, com assume-role e `ExternalId` (a Lerian acertou nisso).

**Garantias escritas no contrato público:** pelo menos uma vez, `webhook-id` estável, sem ordem garantida (usar a `version` do recurso), retenção de 30 dias para pull e reenvio, assinatura verificável com qualquer biblioteca Standard Webhooks.

### 8. Isolamento por tenant e autorização

- **Tenant:** nos eventos, só o `ce_tenantid`, escrito pelo relay a partir do `tid` da linha do outbox, que o RLS já amarrou ao token (`07`). Nunca no corpo nem no tópico. Evento sem `ce_tenantid` válido vai à DLQ (quarentena).
- **Nagare:** o tenant da API vem só do `tid` do token; a ingestão grava com o `ce_tenantid`; o RLS impede ler evento de outro tenant. Recurso de outro tenant responde `404` igual ao inexistente.
- **Assinar exige o módulo:** só se assina um tipo cujo produto o tenant contratou (registro do tenant, `02`). Um tenant que perde o módulo para de receber na ingestão.
  - **Atualização (ADR 25):** a assinatura de um produto que sai do contrato fica como está e só deixa de receber; filtro só de produto sem contrato responde `403 KUMI-0003`.
- **Escopos do cliente:**

| Escopo | Permite |
|---|---|
| `webhooks:subscriptions:read` / `:write` | ver e gerenciar assinaturas, rotacionar segredo, testar |
| `webhooks:deliveries:read` / `:write` | ver entregas, retry, replay, recover, redeliver |
| `webhooks:events:read` (**novo**) | listar e ler eventos (pull) |

  Um escopo `webhooks:*` dá acesso ao `data` de todos os tipos públicos dos produtos contratados. Não há escopo por tipo de evento no começo (escolha E4).
- **Interno (Redpanda):** um principal SASL por produto, com ACL por prefixo (Kafka multi-tenancy): cada produto só produz em `<produto>.*` e só consome o que o AsyncAPI dele declara. O Nagare só lê tópicos com tipos `public`. Quota por principal no SaaS. No BYOC, a mesma configuração no cluster do cliente. **Detalhado pelo `47`:** SCRAM-SHA-512 sobre TLS e a tabela de permissões de cada serviço.

### 9. Medição de uso e auditoria saem dos mesmos eventos?

- **Medição: sim** (`04`, mantido). O Kanri é mais um grupo (`kanri-metering`) nos tópicos de domínio, dedup pelo id do evento em `usage_records`, total de controle no `daily_close`. O produto não sabe que é medido.
- **Auditoria das mudanças: sim.** Com `actorid` e `actortype` no envelope, um fato de domínio diz o quê, quando, quem e em que trace. Um consumidor de auditoria (grupo próprio, do Kiban no SaaS) grava a trilha imutável. Não há segundo "log de auditoria" escrito pelo produto.
- **Auditoria de acesso** (leituras, 401, 403, rate limit): **não** sai de eventos. Sai do log estruturado e do trace (`tid`, `sub`, rota, resultado). Publicar evento por leitura custaria o outbox no caminho de leitura.
  - **Atualização (ADR 23):** continua sem evento de domínio. O registro de acesso marcado `kumi.audit=access` vai do Collector ao tópico `kumi.access.v1` (OTLP em JSON) e o Kiroku o grava na trilha do tenant. Quem decide a marca é o middleware da `kumi-auth`, com a classe da rota e a política do tenant.
- **Dados pessoais:** eventos de titular (`kura.holder.*`) carregam dado pessoal. O CPF e o CNPJ passam a ir cifrados com a entrega 30 (`48`), na mesma versão do evento; o nome, não. Ficam 7 dias no tópico. **Não vão para o Nagare:** o catálogo de webhooks dele não tem evento de titular, e o que não está no catálogo não é consumido (corrigido em 2026-12-24; antes dizia 30 dias no Nagare). O apagamento por `tid` (`07`) inclui o `events` do Nagare e o `usage_records` não guarda payload.

## Ataque ao vencedor

1. **"Sem registry, um produtor publica payload quebrado."** O payload é o struct gerado do schema que o CI checa; o desvio só aconteceria escrevendo JSON à mão, o que a lib não oferece. O registry em tempo de execução custaria uma dependência no caminho do outbox de todo cliente BYOC.
2. **"Gerar o catálogo do AsyncAPI acopla o Nagare ao release dos produtos."** O Nagare lê o catálogo como dado (arquivo do chart), não como código. Um tipo novo é um `values` novo, sem release do Nagare.
3. **"O contador por tenant no `seq` do Nagare limita a vazão."** Serializa só a ingestão de um tenant: algumas milhares por segundo, acima da taxa que o rate limit do produto deixa entrar. Uma alternativa sem contador (`bigserial` global com atraso de visibilidade) foi rejeitada porque pode pular linha.
4. **"Retry bloqueante trava a partição."** No máximo ~10 s por mensagem ruim, depois DLQ. O retry não bloqueante quebraria a ordem por agregado.
5. **"7 dias de retenção perde medição se o Kanri cair mais que isso."** O total de controle no `daily_close` detecta, e a reconciliação lê o banco do Kura (`04`).
6. **"O relay entre tenants vê todos os tenants."** É o caso previsto no `07`: papel próprio, só `outbox`, auditado. A API não usa esse papel.
7. **"Payload completo vaza mais que o necessário."** É o mesmo dado que o `GET` com o mesmo escopo devolve. O evento "thin" da Stripe obriga uma ida à API por evento; com o `data` completo e a `version`, o cliente não precisa voltar.
8. **"Recover reenvia milhares de eventos já processados."** O `webhook-id` é o mesmo e o dedup do cliente é obrigatório no contrato. O recover tem teto de 10 000 eventos por chamada e passa pelo circuito.

**Ponto fraco que fica:** o cliente que não implementar dedup pelo `webhook-id` processa duas vezes em todo reenvio. Nenhum serviço de webhook resolve isso pelo HTTP; é contrato e documentação.

## Escolhas aprovadas

Aprovadas pelo usuário em 2026-12-17:

- **E1. Nome dos tipos:** o nome do produto, `kura.<agregado>.<fato>.vN`, com `source` `/kura`. A rota passa a ser `/kura/v1` e os escopos `kura:*`. Nada é renomeado nos tipos, que já são `kura.*`.
- **E2. Pull com cursor:** entra já, junto com o recover.
- **E3. Convivência de um `v1` com o `v2`:** 180 dias.
- **E4. Escopo:** um por produto no começo, sem escopo por tipo de evento.
- **E5. Retenção para o cliente:** 30 dias.
- **E6. Desativação automática:** depois de 5 dias de falha contínua ou de um `410`, sem perder eventos (recover ao reativar).

## Consequências e o que muda no código

**`libs/kumi-events`:**
- envelope: `dataschema`, `actorid`, `actortype`; `source` `/<produto>`; validar nomes de extensão `a-z0-9`;
- produtor idempotente com `acks=all` explícito;
- consumidor: DLQ por grupo (`<grupo>.dlq`), assinatura do `<grupo>.retry`, quarentena de evento sem tenant;
- CLI `kumi-events dlq list|replay|purge` e `outbox requeue`;
- gerador de constantes, catálogo e lista de tópicos a partir do AsyncAPI;
- relay: laço por banco, teto de tentativas com quarentena, limpeza de publicadas, métricas.

**`libs/kumi-store`:**
- `outbox` com `tid` e RLS numa tabela por banco, `quarantined_at`;
- `inbox` como peça da lib (`ProcessOnce` na transação), tirada do Kura.

**`libs/kumi-tenancy`:** `hashira.Watcher` lê o tópico compactado do início e segura a prontidão; provisionamento pelo consumidor da lib e resposta pelo outbox.

**`libs/kumi-auth`:** os watchers aceitam os tipos com `.v1` do Kagi.

**Kura:**
- `api/asyncapi/kura-events.v1.yaml` com todos os tipos, classe e visibilidade (`daily_close.balances` interno);
- trocar o `source` para `/kura` (os tipos já são `kura.*`);
- prefixo da API `/kura/v1` e escopos `kura:*` (E1; muda o `05` item 3, que dizia `/ledger/v1`);
- outbox único com `tid` (junto com a mudança de RLS do `07`);
- `actorid`/`actortype` nos eventos a partir do token;
- `Reproject` reconstrói do banco de escrita, não do log;
- usar a `inbox` da lib;
- apagar as três listas de tópicos escritas à mão.

**Nagare:**
- tabelas compartilhadas com `tid` e RLS (`07`);
- catálogo gerado dos AsyncAPI;
- `GET /v1/events`, `GET /v1/events/{id}`, `seq` por tenant, `410 cursor_expired`, `wait=`;
- `recover`, `redeliver`, `test`, estado `disabled` com evento `nagare.subscription.disabled.v1`;
- escopo `webhooks:events:read`;
- `dataschema` no corpo; teto de 256 KiB.

**Kagi:** tipos `kagi.access.revoked.v1` e `kagi.key.rotated.v1`, `aggregate_version` monotônica; resposta do provisionamento pelo outbox; escopo `webhooks:events:read` no catálogo.

**Hashira:** `kanri.tenant.v1` compactado com chave `tid` e o estado completo do tenant em cada evento.

**Kanri:** grupo `kanri-metering`, consumidor de auditoria.

**`kumi-helm` / `kumi-gitops`:** job de tópicos gerado do AsyncAPI, com `cleanup.policy`, retenção, partições e os tópicos de retry e DLQ por grupo; ACL e principal SASL por produto no SaaS; alertas de DLQ e de outbox.

**`kumi-api-docs`:** página de eventos gerada do AsyncAPI; guia de webhooks com pull, recover e desativação.

## Conflitos

| Com | Ponto | Como fica |
|---|---|---|
| ADR-0020 | Nagare com schema por tenant e laço por tenant | Segue o `07`: tabelas compartilhadas com RLS |
| ADR-0020 | Catálogo escrito à mão no Nagare | Gerado dos AsyncAPI |
| ADR-0020 | Ponto aberto `kura.*` vs `ledger.*` | Fechado: `kura.*` (E1) |
| `05` item 3 | Prefixo `/ledger/v1` | Passa a `/kura/v1`, com escopos `kura:*` (E1) |
| ADR-0020 | "Reenviar o que já foi entregue e pull ficam para o KUM-52" | Entram aqui (E2) |
| ADR-0004 / código atual | Outbox por schema de tenant, relay por tenant | Uma tabela por banco com RLS, relay por banco (`07`) |
| `04` | "Os tópicos guardam 7 dias" | Mantido para domínio; tópicos de estado passam a compactados |
| `03` D2 | Revogação por tópico com lookback de 20 min | Mantido; retenção do tópico de 1 dia; tipo com `.v1` |
| `02` | Registro do tenant carrega o estado na partida pelo Hashira | Pode carregar do tópico compactado; o Hashira continua como revalidação |
| Kura `Reproject` | Exige o log completo do Redpanda | Reconstrói do banco de escrita |
| `09-plano-de-controle.md` | Não existia quando este ADR foi escrito | Conferir: chave e compactação do `kanri.tenant.v1`, quem consome a auditoria, e se o Kanri continua consumidor direto dos tópicos de domínio |

## Nota de processo

O brief pedia `/pstack:arena` e `/pstack:interrogate`. As duas skills só rodam quando o usuário as chama, então esta sessão não as executou. A comparação ("Desenhos comparados") e o ataque ("Ataque ao vencedor") foram feitos à mão. A leitura do código, do estudo da Lerian e da web foi feita por subagentes e conferida contra os arquivos citados.

## Fontes

- CloudEvents 1.0.2: [spec](https://github.com/cloudevents/spec/blob/v1.0.2/cloudevents/spec.md), [primer (versionamento)](https://github.com/cloudevents/spec/blob/v1.0.2/cloudevents/primer.md), [binding Kafka](https://github.com/cloudevents/spec/blob/v1.0.2/cloudevents/bindings/kafka-protocol-binding.md).
- Outbox: [transactional outbox](https://microservices.io/patterns/data/transactional-outbox.html), [polling publisher](https://microservices.io/patterns/data/polling-publisher.html), [Debezium outbox event router](https://debezium.io/documentation/reference/stable/transformations/outbox-event-router.html).
- Schema: [Confluent schema evolution](https://docs.confluent.io/platform/current/schema-registry/fundamentals/schema-evolution.html), [Redpanda schema registry](https://docs.redpanda.com/current/manage/schema-reg/schema-reg-overview/), [Buf breaking](https://buf.build/docs/breaking/).
- AsyncAPI: [3.0.0](https://www.asyncapi.com/docs/reference/specification/v3.0.0), [bindings Kafka](https://github.com/asyncapi/bindings/blob/master/kafka/README.md).
- Kafka: [design](https://kafka.apache.org/42/design/design/), [producer configs](https://kafka.apache.org/42/configuration/producer-configs/), [topic configs](https://kafka.apache.org/42/configuration/topic-configs/), [multi-tenancy](https://kafka.apache.org/42/operations/multi-tenancy/).
- Consumo: [idempotent consumer](https://microservices.io/patterns/communication-style/idempotent-consumer.html), [Uber, reliable reprocessing](https://www.uber.com/blog/reliable-reprocessing/).
- Webhooks: [Standard Webhooks](https://github.com/standard-webhooks/standard-webhooks/blob/main/spec/standard-webhooks.md), [Stripe webhooks](https://docs.stripe.com/webhooks), [Stripe events list](https://docs.stripe.com/api/events/list), [Svix retries](https://docs.svix.com/retries), [Svix polling endpoints](https://docs.svix.com/advanced-endpoints/polling-endpoints).
- Pull: [Modern Treasury list events](https://docs.moderntreasury.com/platform/reference/list-events), [GitHub events](https://docs.github.com/en/rest/activity/events).
- Lerian: `~/Downloads/Lerian - Estudo dos Produtos/07 - Plataforma` (Conceitos e Arquitetura, Referência da API, `openapi/streaming-hub.yaml`) e as páginas de eventos do Midaz, Reporter, Lender, Matcher e Tracer.
- Código: `kumi-blocks/libs/kumi-events`, `kumi-blocks/libs/kumi-store/go/outbox`, `kumi-blocks/libs/kumi-tenancy`, `kumi-blocks/libs/kumi-auth/go/revocation`, `kumi-blocks/kura`, `kumi-blocks/kagi`, `kumi-blocks/nagare`, `docs/adr/0020-nagare-webhooks.md`.

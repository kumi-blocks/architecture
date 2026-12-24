# 18: Nagare: leitura por cursor, recuperação, reentrega e desligamento automático

- **Status:** Aceito em 2026-12-24 (proposto em 2026-12-17). Implementado. Pendente, de "Fora deste ADR": `POST /subscriptions/{id}/test`, o catálogo gerado do AsyncAPI e o email no desligamento
- **Card:** KUM-122
- **Data:** 2026-12-17
- **Base:** `08` seção 7 (entrega ao cliente), `10` e `12` (API do Nagare em huma, snapshot e drift), `13` (registro de tenants), `15` (`kumi-events`)
- **Revê:** o `08` em quatro pontos, listados em "Diferenças em relação ao 08"
- **Ajustado por:** `21` (RLS no lugar do schema por tenant da seção 5).

## Contexto

O `08` decidiu que o cliente também lê os eventos por cursor, com retenção de 30 dias, que pode pedir de novo o que perdeu (`recover` e `redeliver`) e que o webhook é desligado sozinho depois de 5 dias de falha ou de um `410`. O Nagare de hoje só entrega por webhook.

### O que existe no código (lido nesta sessão)

- `events`: uma linha por `ce_id` e tenant, com `received_at`, sem ordem de leitura. `deliveries`: uma por `(subscription_id, event_id)`, com FK para `events`.
- Isolamento: schema por tenant (`<tenant>_nagare`) mais RLS por `tenant_id` em todas as tabelas, `SET kumi.tenant_id` na transação. A ida para tabelas compartilhadas é o KUM-126.
- Limpeza: depois de 30 dias apaga as entregas que terminaram e os eventos que nenhuma entrega aponta.
- Circuito por assinatura: `consecutive_failures` e `blocked_until`. Não há estado `disabled` nem noção de "há quanto tempo falha".
- `retry` (uma entrega `dead` ou `pending`) e `replays` (as `dead` de um período) só mexem em entregas que já existem.
- Escopos `nagare:{subscriptions,deliveries}:{read,write}`. O `08` escreveu `webhooks:*`; o `12` trocou o prefixo para o nome do produto. Este ADR segue o `12`.
- Paginação das listagens: `kumi-core/page`, cursor opaco `base64(JSON{v,k,id,f})` com o hash dos filtros.

### Como outras plataformas fazem

| Plataforma | Leitura | Pedir de novo | Desligamento e aviso |
|---|---|---|---|
| **Stripe** | `GET /v1/events`, 30 dias, `starting_after`, do mais novo para o mais velho | reenvio manual por evento (painel 15 dias, CLI 30) | e-mail depois de dias de falha; o endpoint pode ser desligado |
| **Svix** | "polling endpoint" com iterator; o servidor guarda o offset por `consumer_id` | `recover` desde uma data; `resend` por mensagem | desliga depois de 5 dias de falha, com o webhook operacional `endpoint.disabled` |
| **GitHub** | sem leitura de eventos para webhooks; `GET /events` público com 30 dias, `ETag` e `X-Poll-Interval` | `redeliver` por entrega, até 3 dias | sem desligamento automático documentado |
| **Shopify** | sem leitura | sem reenvio | apaga a assinatura depois de 8 falhas em 4 h, com e-mail |
| **Modern Treasury** | `GET /events?after_cursor=` | reenvio por evento | sem desligamento documentado |
| **Lerian** (estudo do `08`) | cursor guardado no servidor, só anda | nenhum: evento chegado com o destino desligado se perde | desliga com dois critérios e emite `hub.destination.disabled` |

O padrão comum: retenção de 30 dias, cursor do cliente, reenvio por evento e por período com o mesmo id, desligamento com aviso por um canal que não é o endpoint desligado.

## Decisão

### 1. Armazenamento e retenção

**Opções:**

| Opção | A favor | Contra | Decisão |
|---|---|---|---|
| **A1. A tabela `events` que já existe, com `seq` por tenant** | Uma cópia só do evento; a entrega e a leitura veem o mesmo dado; o `redeliver` não precisa de outra fonte | O tempo de vida do evento passa a ser a retenção, não o das entregas | **Escolhida** |
| A2. Ler direto do Redpanda (offset do tópico como cursor) | Nada novo no banco | O tópico guarda 7 dias (`08` seção 5), mistura tenants na partição e o offset é por partição: o cliente veria a topologia | Rejeitada |
| A3. Tabela própria do feed, particionada por dia | `DROP PARTITION` barato | Duas cópias do evento; partição por dia com RLS e schema por tenant agora é complexidade sem volume que a peça | Rejeitada (revisitar com o KUM-126 se o volume pedir) |

- `events` ganha `seq bigint NOT NULL`, único por `(tenant_id, seq)`.
- **Retenção:** 30 dias por `received_at` (`NAGARE_RETENTION`, o mesmo valor que já apaga as entregas). A leitura e o `recover` só enxergam eventos dentro da janela, mesmo que a limpeza ainda não os tenha apagado. A limpeza continua apagando primeiro as entregas que terminaram e depois os eventos sem entrega.

### 2. Ordem e formato do cursor

**Como o `seq` é gerado:**

| Opção | A favor | Contra | Decisão |
|---|---|---|---|
| **S1. Contador por tenant (`event_counters`) na transação da ingestão** | A ordem do `seq` é a ordem de commit, então o leitor nunca pula uma linha que ainda vai aparecer; sem buracos | Serializa a ingestão do tenant | **Escolhida** (é a do `08`) |
| S2. `SEQUENCE` ou `bigserial` | Sem lock | O valor sai antes do commit: um leitor vê 11 antes de 10 commitar e pula o 10 | Rejeitada |
| S3. `received_at` com id de desempate | Nada novo | Mesmo problema da S2, mais o relógio de réplicas diferentes | Rejeitada |

- A ingestão trava a linha do contador (`INSERT ... ON CONFLICT DO UPDATE ... RETURNING`), insere o evento com `last_seq + 1` e só avança o contador se o evento era novo. Um evento repetido não gasta número, então o `seq` não tem buracos.
- **Sem buracos** é o que permite saber se um cursor expirou sem guardar nada: se o cursor aponta para depois de `S` e o menor `seq` dentro da retenção é `M > S + 1`, os eventos `S+1 .. M-1` foram apagados.

**Formato:** o cursor de sempre da `kumi-core/page` (`v`, `k`, `id`, `f`), com `k` = `seq` e `id` = id do evento. O hash `f` cobre o filtro `types` **e o tenant do token**. Um cursor emitido para outro tenant ou com outro filtro é `400 KUMI-0011 invalid_cursor`, e não lê nada de ninguém (o `seq` sozinho é por tenant e não vaza dado, mas recusar deixa o erro do cliente visível).

### 3. API

Todas sob `/nagare/v1`, tenant só do `tid` do token, rate limit e licença como as outras rotas.

| Rota | Escopo | O que faz |
|---|---|---|
| `GET /events?cursor=&types=&limit=&wait=` | `nagare:events:read` | Eventos depois do cursor, em ordem de `seq`. `limit` 1 a 500 (padrão 100). `types` usa os filtros das assinaturas (`kura.hold.*`). Sem cursor, começa no evento mais antigo da retenção |
| `GET /events/{event_id}` | `nagare:events:read` | Um evento dentro da retenção |
| `POST /subscriptions/{id}/recover` | `nagare:deliveries:write` | Agenda de novo todo evento com `time` em `[since, until)` que a assinatura recebe, entregue ou não |
| `POST /events/{event_id}/redeliver` | `nagare:deliveries:write` | Agenda de novo um evento para uma assinatura (`subscription_id` no corpo) |

**Leitura:**
- A resposta é `{data, next_cursor, has_more}`. **`next_cursor` vem sempre**, mesmo numa página vazia, porque é por ele que o cliente continua amanhã. Diferente das listagens, que só devolvem cursor quando há mais.
- Cada item é o CloudEvent estruturado que o webhook entrega (o mesmo `WebhookEvent`), mais o `seq`. Quem lê por cursor e quem recebe por webhook deduplicam pelo mesmo `id`.
- **Cursor expirado:** `410 NAGARE-0005 cursor_expired`. O `08` pedia "o cursor mais antigo válido" no corpo; aqui o cliente recomeça **sem cursor**, que lê do mais antigo da retenção. O problem+json da casa não tem campo de extensão, e "sem cursor" é o mesmo ponto de partida sem inventar um.
- **`wait`** (0 a 20 s): long polling. Se a página sai vazia, o Nagare tenta de novo a cada 500 ms até ter evento ou acabar o tempo. Cada tentativa é uma consulta curta; nenhuma conexão do banco fica presa.

**`recover`:**
- Corpo `{since, until?}`. `since` dentro da retenção, senão `400 KUMI-0001` no campo `body.since`. `until` padrão agora.
- Para cada evento casado: se a entrega não existe, cria; se existe e não está `pending`, volta para `pending` com tentativas e validade zeradas (o histórico de tentativas fica). Uma `pending` fica como está. O `webhook-id` é o mesmo: o dedup do cliente absorve o que ele já processou.
- Casa como a ingestão: tipo no filtro e evento depois da criação da assinatura.
- No máximo 10 000 eventos por chamada, em ordem de `time`. A resposta é `{recovered, has_more, next_since}`; com `has_more`, o cliente chama de novo com `since = next_since`. Repetir é seguro: o que já está `pending` não conta de novo.
- Assinatura `disabled` responde `409 NAGARE-0006 subscription_disabled`: as entregas nunca sairiam. Primeiro reativa, depois `recover`.

**`redeliver`:**
- Mesmo efeito do `recover` para um evento. Assinatura que não recebe o tipo do evento: `422 NAGARE-0007 event_type_not_subscribed`. Entrega sendo enviada agora: `409 NAGARE-0004`, como o `retry`. Desligada: `409 NAGARE-0006`. Evento fora da retenção ou de outro tenant: `404`.

**Por que não estender o `retry` e o `replays`:** eles operam em entregas que existem e são de uma assinatura. `recover` e `redeliver` partem do evento, criam a entrega quando ela não existe (assinatura desligada, filtro trocado, entrega apagada) e vão até os 30 dias da retenção, não os 72 h da entrega.

### 4. Desligamento automático e aviso

**Critério:**
- `410 Gone` do endpoint: desliga na hora (Standard Webhooks).
- **5 dias de falha contínua** (`NAGARE_DISABLE_AFTER`, padrão 120 h): a assinatura guarda `failing_since` (primeira falha da sequência) e `last_failure_at`. Um sucesso zera os dois. Depois de cada falha, se `now - failing_since >= 5 dias`, desliga.
- **Silêncio quebra a sequência:** se a falha anterior foi há mais de 24 h, a sequência recomeça. Sem isso, um endpoint que falhou uma vez numa segunda e só recebeu evento no sábado seguinte seria desligado na primeira tentativa de sábado. Com entregas pendentes o Nagare tenta pelo menos a cada 4 h (circuito até 30 min, backoff até 4 h), então uma falha real nunca fica 24 h sem tentativa.

| Opção de aviso | A favor | Contra | Decisão |
|---|---|---|---|
| **N1. Evento `nagare.subscription.disabled.v1` no próprio feed do tenant** | Sai por todas as outras assinaturas que casam, e aparece na leitura por cursor mesmo quando o único webhook é o que caiu; o console lê do mesmo lugar | Quem não tem outra assinatura nem lê o feed só vê pelo console ou pelo `GET` da assinatura | **Escolhida** (é a do `08`) |
| N2. Publicar no Redpanda e consumir de volta | Igual aos outros produtos | Vai e volta pelo broker para cair na mesma tabela; um evento a mais para o Kanri e a auditoria filtrarem | Rejeitada |
| N3. E-mail | O cliente vê sem integrar nada | Precisa de provedor de e-mail (SaaS ou SMTP), contato por tenant; fora do escopo do Nagare | Depois, no console ou no Kanri, consumindo o N1 |

- O desligamento, o evento e as entregas dele acontecem **na mesma transação**: ou a assinatura está `disabled` e o aviso existe, ou nada mudou.
- O evento entra pelo mesmo caminho da ingestão (`seq`, entregas para as outras assinaturas ativas que casam). O catálogo ganha o tipo com `origin: nagare`: ele é público e assinável, mas não tem tópico para consumir.
- `data` é a assinatura como o `GET` devolve, com `status: disabled`, `disabled_reason` (`endpoint_gone` ou `failing`) e `disabled_at`.
- **Desligada:** não recebe entregas novas na ingestão; as pendentes ficam paradas e viram `dead` pela validade de 72 h. Os eventos continuam em `events`.
- **Reativar:** `PATCH status: active` (ou `paused`) zera o circuito e a sequência de falhas. Depois, `recover` desde quando quiser, dentro dos 30 dias. Nada se perde.
- `disabled` só o Nagare põe: o `PATCH` aceita `active` e `paused`.

### 5. Isolamento por tenant

- Continua o modelo atual: schema por tenant mais RLS por `tenant_id`. `event_counters` nasce com `tenant_id` como chave e a mesma política, pronta para as tabelas compartilhadas do KUM-126.
- Toda consulta nova roda na transação do tenant do token (`kumi.tenant_id`). Evento, assinatura ou entrega de outro tenant respondem `404`, igual ao inexistente. O cursor carrega o hash do tenant (seção 2).
- Testes de integração cobrem: ler, ler por id, `redeliver` e `recover` com o token de outro tenant, e usar o cursor de outro tenant.

### 6. Escopos

| Escopo | Permite |
|---|---|
| `nagare:events:read` (**novo**) | `GET /events`, `GET /events/{id}` |
| `nagare:deliveries:write` | também `recover` e `redeliver` |

Sem escopo por tipo de evento (`08`, escolha E4).

### 7. Erros novos

| Código | Nome | Status |
|---|---|---|
| `NAGARE-0005` | `cursor_expired` | 410 |
| `NAGARE-0006` | `subscription_disabled` | 409 |
| `NAGARE-0007` | `event_type_not_subscribed` | 422 |

## Atacando a escolha

1. **"O contador por tenant vira gargalo."** Serializa só a ingestão de um tenant, por alguns milissegundos por evento: centenas a milhares por segundo, acima do que o rate limit do produto deixa entrar. Se um tenant passar disso, o contador vira por `(tenant, bloco de 100)` reservado de uma vez, ainda sem buraco visível. Não é preciso agora.
2. **"`410` por cursor expirado quebra clientes que só sabem paginar."** A alternativa é devolver silenciosamente do mais antigo, e o cliente nunca sabe que perdeu eventos (a fraqueza que o `08` apontou na Lerian). O erro explícito é o contrato.
3. **"Sem buraco no `seq` é frágil: um rollback depois de avançar o contador abre um."** O contador avança na mesma transação do `INSERT`. Rollback desfaz os dois. O único caminho que avança é o que inseriu.
4. **"`recover` de 30 dias pode mandar 100 mil eventos."** Teto de 10 000 por chamada, passa pelo circuito e pelo limite de entregas em voo da assinatura. O cliente controla o ritmo pelas chamadas.
5. **"Desligar por 5 dias é longo: o Nagare gasta tentativa com um endpoint morto."** O circuito já reduz a uma tentativa por vez, a cada até 30 min. O custo de 5 dias é pequeno; desligar cedo demais custa ao cliente uma reativação e um `recover`.
6. **"O aviso pelo feed não chega a quem só tem um webhook."** Chega pelo cursor e pelo console. E-mail é o N3, fora do Nagare.
7. **"A tabela `events` cresce com 30 dias de tudo."** É o que o `08` decidiu (E5). O índice novo é `(tenant_id, seq)`; a limpeza apaga em lotes de 5 000. Partição fica para quando o volume medido pedir (A3).
8. **"O `redeliver` exige que a assinatura case com o tipo; e se o cliente quer forçar?"** Mandar um tipo que a assinatura não pediu quebra o contrato do filtro e pode mandar dado que o endpoint não espera. Troque o filtro e reenvie.

## Diferenças em relação ao 08

| `08` | Aqui | Por quê |
|---|---|---|
| Escopo `webhooks:events:read` | `nagare:events:read` | O `12` trocou o prefixo dos escopos para o nome do produto |
| `410` devolve o cursor mais antigo válido | `410` e o cliente recomeça sem cursor | O problem+json não tem extensão; sem cursor é o mesmo ponto |
| `GET /v1/events?after=` | `?cursor=` | O mesmo nome das outras listagens do Nagare |
| `recover` com `since` | `since`, `until` e continuação por `next_since` | O teto de 10 000 precisa de um jeito de continuar |

## Fora deste ADR

- `POST /subscriptions/{id}/test` com `nagare.ping.v1` e o catálogo gerado dos AsyncAPI (`08` itens 4 e 5): outro card.
- Tabelas compartilhadas e o fim do schema por tenant: KUM-126.
- E-mail no desligamento (N3).

## Consequências

- Migração `00002`: `events.seq` com preenchimento das linhas que já existem, `event_counters`, colunas de falha e desligamento em `subscriptions`, `disabled` no `CHECK` de status.
- O snapshot `api/openapi/nagare.v1.yaml` e o teste de política de rotas ganham as 4 rotas e o escopo novo.
- `NAGARE_DISABLE_AFTER` (padrão `120h`) na configuração.
- **oasdiff:** `disabled` no enum de `status` e os campos `disabled_at` e `disabled_reason` na resposta da assinatura são quebra para o `oasdiff` (o schema tem `additionalProperties: false`). O Nagare ainda não tem versão publicada, então o gate do CI não tem base; `make api-breaking` local compara com o `HEAD` e acusa. A primeira release já sai com eles. Depois dela, um estado novo de assinatura pede `x-extensible-enum` ou `allow-breaking` (`10` seção 6).

## Como verificar

| O quê | Onde | Comando |
|---|---|---|
| Cursor: ordem, filtro, `next_cursor` em página vazia, `wait` | `tests/integration/events_test.go` | `go test -tags integration -count=1 ./tests/integration/...` |
| Retenção: cursor expirado `410`, evento fora da janela `404` | idem | idem |
| `recover` e `redeliver` com o mesmo `webhook-id` | idem | idem |
| Desligamento por `410` e por 5 dias, aviso pelo feed e por outra assinatura, reativação | idem | idem |
| Outro tenant: leitura, cursor, `recover`, `redeliver` | idem | idem |
| Política de desligamento, filtro em SQL, cursor | unitários em `domain` e `httpapi` | `go test -short ./...` |
| Drift do snapshot e política de rotas | `internal/webhooks/httpapi` | `go test -short ./internal/webhooks/httpapi` |

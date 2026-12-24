# 15: Como a `kumi-events` implementa o ADR 08

- **Status:** Aceito em 2026-12-24 (proposto em 2026-12-17). A decisão vale, mas só parte está em uso
- **Implementado (2026-12-24):** a lib inteira. Os produtos usam o relay, o consumidor e os tópicos `.retry` e `.dlq`.
- **Não implementado:** nenhum produto declara o `catalog` nem gera AsyncAPI, então o contrato dos eventos ainda não é publicado nem conferido no CI. O Kura usa o próprio `ProcessOnce`, o Nagare tem o catálogo embutido, e o job de tópicos do chart não lê o AsyncAPI.
- **Card:** KUM-118
- **Data:** 2026-12-17
- **Base:** `08` (eventos e streaming), `07` (RLS por tenant), `10` (OpenAPI gerado do código com huma)
- **Emenda (2026-12-22):** uma queda do broker ou do banco não gasta mais tentativa: a mensagem espera. Onde as seções 2 e 5 contam toda falha, vale a [mudança de 2026-12-22](#mudança-de-2026-12-22-a-queda-do-broker-ou-do-banco-espera), no fim.
- **Emenda (2026-12-24):** a limpeza do outbox, a retenção da inbox e a trava do relay mudaram. Onde as seções 3 e 5 dizem 30 dias, limpeza na transação do lote ou schema sem mudança, vale a [mudança de 2026-12-24](#mudança-de-2026-12-24-limpeza-com-índice-e-uma-trava-por-tenant), no fim.
- **Revê:** `08` em três pontos de implementação, listados em "Diferenças em relação ao 08"

## Contexto

O `08` decidiu o padrão de eventos. A `kumi-events` foi escrita antes e cobre só parte dele:

| O `08` pede | A lib tinha |
|---|---|
| `dataschema`, `actorid`, `actortype` no envelope; extensões só `a-z0-9` | nada disso; o `type` e o `source` não eram validados |
| Produtor idempotente com `acks=all` explícito | padrão do franz-go, sem configuração explícita |
| `inbox` durável, gravada na transação do efeito | só a interface `Deduper` e uma versão em memória; o Kura escreveu a sua |
| Retry em memória e DLQ **por grupo** (`<grupo>.dlq`), reprocesso por `<grupo>.retry` | DLQ por tópico de origem (`<tópico>.dlq`), sem reprocesso |
| CLI `dlq list|replay|purge` e `outbox requeue` | nada |
| Teto de tentativas no relay, quarentena, limpeza das publicadas, métricas | uma linha ruim travava a chave para sempre; o outbox crescia sem limite |
| Convivência de `v1` e `v2` por 180 dias | nada |
| AsyncAPI 3.0 com o mesmo schema da API, constantes, lista de tópicos e catálogo do Nagare gerados de uma fonte só, checagem de quebra no CI | nada |

Depois do `08`, o `10` mudou a fonte do OpenAPI: ele passa a ser **gerado do código** (huma), não escrito à mão. Isso muda a pergunta "de onde sai o AsyncAPI".

## Decisões

### 1. Envelope (`cloudevent`)

- `ce_dataschema` é **derivado**, não gravado: `urn:kumi:schema:<produto>:<type>`, calculado no relay a partir do `source` e do `type`. Não há coluna nova no outbox.
- `ce_actorid` e `ce_actortype` (`user`, `app`, `system`) vêm dos **headers da linha do outbox**. O comando grava `cloudevent.BuildHeaders(ctx, actor)`, que já junta o `traceparent`. Esses dois são os únicos `ce_*` aceitos de quem escreve; os outros continuam descartados (o produtor não forja `ce_id` nem `ce_tenantid`). O ator é opcional na lib enquanto os produtos não o gravam; o tipo, quando presente, é validado.
- O relay recusa publicar `type` fora de `<produto>.<agregado>.<fato>.v<N>`, `source` fora de `/<produto>`, ou `type` de outro produto que não o do `source`. Uma linha assim falha como qualquer falha de publicação e acaba em quarentena (seção 5). A checagem fica no relay, não em `cloudevent.BuildRecord`: o worker de provisionamento da `kumi-tenancy` ainda publica direto, com `source` antigo, até o `09` tirar a saga.
- `cloudevent.MarshalStructured(event)` gera o CloudEvent estruturado do webhook e do pull, só com os atributos públicos do `08` (sem `tenantid`, `aggregate*`, `actor*`). O Nagare usa isso em vez de montar o JSON à mão.

### 2. Consumo (`consumer`)

- **DLQ e retry por grupo:** o consumidor `Name: g` assina os tópicos que pediu **e** `g.retry`. Falha esgotada ou permanente vai para `g.dlq`. A constante `DeadLetterSuffix` continua `.dlq`, agora sufixo do grupo. Os headers `kumi_dlq_*` continuam; o `kumi_dlq_topic` guarda o tópico de origem mesmo quando a falha aconteceu no `g.retry`.
- **Retry em memória, bloqueando a partição:** mantido (5 tentativas, 100 ms a 5 s). A ordem por agregado vale mais que a vazão (`08`, D3 rejeitado).
- **Quarentena:** evento sem `ce_tenantid` válido, com envelope inválido ou de tenant desconhecido vai direto à DLQ, sem retry.
- **`consumer.Router`:** mapeia `type` para handler e ignora os tipos que o consumidor não conhece. É o que deixa um `v2` entrar no mesmo tópico sem quebrar quem só lê `v1` (seção 4).

### 3. Inbox (`inbox`)

- Pacote `inbox` **na `kumi-events`**, não na `kumi-store`: `inbox.New(db)` implementa o `consumer.Deduper` com `INSERT ... ON CONFLICT DO NOTHING` em `inbox (tenant_id, consumer, event_id)`, na mesma transação do efeito. O handler pega a transação com `inbox.TxFromContext(ctx)`.
- O DDL (`inbox/schema.sql`) é o mesmo do Kura hoje: chave `(tenant_id, consumer, event_id)`, RLS por `kumi.tenant_id`, `FORCE`. O produto copia para as suas migrações, como já faz com o outbox.
- Duas réplicas com o mesmo evento: a segunda espera a linha da primeira; se a primeira faz commit, a segunda vê duplicata; se faz rollback, a segunda processa.
- `inbox.DeleteProcessedBefore` apaga em lotes. A retenção mínima é 30 dias: maior que os 7 dias do tópico mais os 14 do `g.retry`, para um replay tardio ainda cair no dedupe.

### 4. Convivência de versões (`catalog`)

- O produto declara os tipos em Go num `catalog.Catalog`: produto, agregado, fato, major, tópico, classe, visibilidade, nome do schema do payload e, se depreciado, a data.
- `catalog.Catalog.BuildMessages(now, fato, payloads por major)` devolve uma `outbox.Message` por major **ativo** (com `id` próprio cada uma: são eventos distintos, de tipos distintos). Falta o payload de um major ativo: erro. Payload de um major depois do fim da janela: erro.
- O fim da janela é `deprecated + 180 dias` (`08`, E3). `catalog.Validate(now)` reprova um tipo depreciado sem sucessor no mesmo tópico, ou que passou do fim da janela e ainda está no catálogo. Rodado num teste do produto, isso obriga a tirar o `v1` quando o prazo vence.
- O consumidor de `v1` não vê o `v2`: o `Router` ignora o que não conhece, e o dedupe é por `ce_id`.

### 5. Relay e outbox

- **Produtor:** `relay.NewProducer` liga `acks=all` e idempotência explicitamente.
- **Quarentena sem coluna nova:** a linha com `attempts >= MaxAttempts` (padrão 20) sai do `FetchPending` do relay e libera a chave. O `08` falava em `quarantined_at`; `attempts` já diz o mesmo e evita uma migração em todo produto. O `last_error` guarda o motivo.
- **Requeue:** `kumi-events outbox requeue` zera `attempts` das linhas escolhidas.
- **Limpeza:** o relay apaga, em lotes de 1 000, as linhas publicadas há mais de `Retention` (padrão 7 dias), no máximo uma vez por minuto por outbox.
- **Métricas** (OTel, viram `kumi_outbox_*` no Prometheus, sem tenant como label): `kumi.outbox.pending`, `kumi.outbox.oldest_pending` (segundos), `kumi.outbox.quarantined` (gauges somados entre os outbox do processo), `kumi.outbox.publish.duration` (histograma) e `kumi.outbox.quarantined.total` (contador).
- As consultas novas ficam na `kumi-store/go/outbox` (`FetchRetryable`, `Requeue`, `DeletePublishedBefore`, `CountBacklog`), ao lado das que já existem. Nada muda no schema.
- **Laço por banco:** fica para depois. Ele depende de o outbox virar uma tabela por banco com o papel do relay (`07`), o que é mudança de dados de cada produto. Até lá o relay continua por tenant, e as métricas somam os outbox.

### 6. AsyncAPI: gerado do catálogo Go (code-first, como o OpenAPI)

- O AsyncAPI 3.0 do produto (`api/asyncapi/<produto>-events.v1.yaml`) é **gerado** por `asyncapi.Build(catalog, openapi)`: um canal por tópico, uma mensagem por tipo, headers `ce_*`, chave `<tid>:<aggregate_id>`, bindings Kafka (partições, `cleanup.policy`, `retention.ms`), `x-kumi-class`, `x-kumi-visibility`, `x-kumi-deprecated`, `x-kumi-sunset` e uma operação `receive` por grupo consumidor do próprio produto.
- O payload é o **schema do OpenAPI do produto** com o mesmo nome. O `Build` copia o componente e os que ele referencia para dentro do AsyncAPI, então o arquivo não tem `$ref` externo (o registry do Redpanda não aceita, `08`).
- O arquivo é gravado no repositório. Um teste do produto gera de novo e compara (`asyncapi.Verify`), como o `10` faz com o OpenAPI.
- **CLI** (`kumi-events asyncapi`):
  - `lint <arquivo>`: as regras do `08` (nomes, `source`, classe e visibilidade, bindings, janela de 180 dias, teto de 256 KiB declarado nos públicos);
  - `diff <base> <novo>`: checagem de quebra, rodada no CI contra o `main` e contra a última release (o "transitivo" do `08` na prática);
  - `topics <arquivo>...`: a lista de tópicos do job do chart, com `g.retry` e `g.dlq` de cada grupo;
  - `catalog <arquivo>...`: o catálogo do Nagare, só os tipos `public`, com schema por tipo.
- **Regras do `diff`** dentro do mesmo tipo: tipo removido antes do fim da janela, campo obrigatório novo, campo obrigatório removido, tipo de campo trocado, valor de `enum` removido e valor novo num `enum` sem `x-kumi-open-enum: true` são quebra. Campo opcional novo não é. A quebra só passa com major novo.

### 7. CLI de operação (`cmd/kumi-events`)

- `dlq list --group g` lista partição, offset, `ce_id`, `ce_type`, tópico de origem e motivo.
- `dlq replay --group g [--event-id id]` republica em `g.retry`, sem os headers `kumi_dlq_*` e com `kumi_replay_count`; o dedupe da `inbox` absorve o que já tinha sido aplicado.
- `dlq purge --group g` apaga, com `DeleteRecords`, tudo que estava na DLQ no momento da chamada.
- Um grupo cujo `g.dlq` ainda não existe tem a DLQ vazia: `list` não devolve nada, `replay` e `purge` não fazem nada.
- `outbox requeue --schema s --tenant t (--id id | --all)` devolve linhas da quarentena.
- Brokers por `KAFKA_BROKERS`, banco por `DATABASE_URL`. Nenhuma credencial em argumento.

## Opções comparadas

**Fonte do contrato de eventos**

| Opção | A favor | Contra | Veredito |
|---|---|---|---|
| **A1. AsyncAPI escrito à mão, Go gerado dele** (o texto do `08`) | O YAML é a fonte | Com o `10`, o schema do payload vem de struct Go; o YAML precisaria apontar para um OpenAPI que também é gerado. Duas fontes em sentidos opostos | Rejeitada |
| **A2. Catálogo Go é a fonte; AsyncAPI gerado e gravado; lista de tópicos e catálogo do Nagare saem do AsyncAPI** | Mesmo caminho do OpenAPI do `10`; o compilador pega tipo inexistente; o arquivo gravado continua sendo o contrato público e a entrada do chart e do Nagare | O AsyncAPI só existe depois de rodar o gerador | **Escolhida** |
| **A3. Sem AsyncAPI, só o catálogo Go** | Menos uma peça | O `08` pede AsyncAPI para o cliente e para o chart; o Nagare teria de importar código do produto | Rejeitada |

**Onde mora a inbox**

| Opção | A favor | Contra | Veredito |
|---|---|---|---|
| **I1. `kumi-store/go/inbox`** (o texto do `08`) | A `kumi-store` é a dona do SQL | Implementa uma interface da `kumi-events`; a `kumi-store` passaria a depender dela, ou a interface mudaria de lugar | Rejeitada |
| **I2. `kumi-events/go/inbox`** | Junto do consumidor que a usa; a `kumi-events` já depende da `kumi-store` | O DDL fica em duas libs (outbox numa, inbox na outra) | **Escolhida** |

**Quarentena do outbox**

| Opção | A favor | Contra | Veredito |
|---|---|---|---|
| **Q1. Coluna `quarantined_at`** | Data explícita | Migração em todo produto; mais um estado para manter coerente com `attempts` | Rejeitada |
| **Q2. `attempts >= MaxAttempts`** | Nenhuma migração; o requeue é zerar `attempts` | A data da quarentena não fica gravada (a métrica e o log dizem quando) | **Escolhida** |

**Reprocesso da DLQ**

| Opção | A favor | Contra | Veredito |
|---|---|---|---|
| **R1. Replay para `g.retry`** (o `08`) | Só o grupo que falhou recebe de novo | Um tópico a mais por grupo | **Escolhida** |
| **R2. Replay para o tópico original** | Nenhum tópico novo | Todos os grupos recebem de novo | Rejeitada |
| **R3. Replay direto no handler, pela CLI** | Sem tópico | A CLI precisaria do código do consumidor | Rejeitada |

**Convivência de versões**

| Opção | A favor | Contra | Veredito |
|---|---|---|---|
| **V1. Um evento por major ativo, `id` próprio, `Router` ignora tipo desconhecido** | Cada major é um CloudEvent válido sozinho; o webhook-id é estável por tipo | O consumidor que quer as duas versões vê dois eventos do mesmo fato | **Escolhida** |
| **V2. Um evento com os dois payloads** | Um registro só | Não é CloudEvent (um `type`, um `dataschema`) | Rejeitada |
| **V3. Conversor no consumidor** (upcasting) | O produtor publica só o último | Todo consumidor de todo produto carrega conversores; o cliente do webhook não tem como | Rejeitada |

## Ataque à escolha

1. **"Gerar o AsyncAPI do Go contraria o `08`."** Contraria o texto, não o objetivo. O `08` quer uma fonte só e o mesmo schema da API; o `10` pôs essa fonte no código. Ler o AsyncAPI para gerar Go faria do YAML a fonte do evento e do código a fonte do recurso, e os dois divergiriam. O arquivo gravado continua sendo o que o chart, o Nagare e o CI leem.
2. **"Sem `quarantined_at`, não dá para saber desde quando a linha está parada."** A métrica `kumi.outbox.quarantined` e o log `outbox message quarantined` dizem quando. Para a operação, importa que a chave andou e que há alerta.
3. **"Liberar a chave quebra a ordem do agregado."** Sim, para aquela linha. O `08` escolheu isso: travar a chave para sempre é pior, e o consumidor já checa a `aggregateversion`.
4. **"O `Router` ignorar tipos esconde erro de configuração."** Ignora só tipo que o consumidor não declarou; o log em `debug` mostra. Mandar para a DLQ faria todo `v2` novo encher a DLQ de quem ainda lê `v1`.
5. **"O replay pode aplicar duas vezes."** A `inbox` grava o `ce_id` na transação do efeito; um replay do que já foi aplicado vira duplicata. Consumidores sem `inbox` (o Nagare hoje, com dedupe próprio no `events`) seguem a mesma regra pelo `ce_id`.
6. **"A checagem de quebra é caseira."** É um subconjunto das regras de JSON Schema que importam ao cliente (campos obrigatórios, tipos, `enum`). Nenhuma lib self-hosted em Go faz isso para AsyncAPI; o `oasdiff` só lê OpenAPI. Se um dia valer a pena, troca-se o `diff` sem mudar o contrato.
7. **"Assinar `g.retry` exige o tópico existir."** Com `auto_create_topics_enabled: false`, sim. O `topics` da CLI gera `g.retry` e `g.dlq` de todo grupo declarado, e o job do chart os cria. Os testes usam criação automática.

**Ponto fraco que fica:** um consumidor de outro produto (o Nagare lendo o Kura) não aparece no AsyncAPI do produtor. O `topics` recebe vários arquivos e junta os grupos de todos, então o Nagare precisa publicar o seu AsyncAPI, mesmo que só com operações `receive`.

## Diferenças em relação ao 08

| `08` | Aqui | Por quê |
|---|---|---|
| AsyncAPI é a fonte; Go gerado dele | Catálogo Go é a fonte; AsyncAPI gerado e gravado | `10` (code-first) |
| `inbox` na `kumi-store` | `inbox` na `kumi-events` | Dependência entre libs |
| `quarantined_at` | `attempts >= MaxAttempts` | Sem migração |

## O que os produtos adotam depois

**Kura** (card do produto):
- trocar o `ProcessOnce` do `projection/adapters/postgres` pela `inbox` da lib (o DDL é o mesmo, sem migração);
- declarar o `catalog.Catalog` com todos os tipos (classe, visibilidade; `daily_close.balances` interno), gerar `api/asyncapi/kura-events.v1.yaml` e o teste `asyncapi.Verify`;
- gravar `cloudevent.BuildHeaders(ctx, actor)` no outbox, com o ator do token;
- criar os tópicos `kura-projector.retry` e `kura-projector.dlq` (os testes de integração do projetor ainda esperam `<tópico>.dlq`);
- usar `catalog.BuildMessages` onde hoje monta `outbox.Message` à mão.

**Nagare** (depois da migração para o huma):
- montar o corpo com `cloudevent.MarshalStructured`;
- carregar o catálogo da saída de `kumi-events asyncapi catalog` em vez do embutido;
- publicar um AsyncAPI com as operações `receive` do grupo de ingestão;
- os testes de integração esperam `<tópico>.dlq`; passam a `<grupo>.dlq`.

**Chart (`kumi-helm`):** o job de tópicos lê `kumi-events asyncapi topics` dos produtos instalados.

**`kumi-store`:** quando o outbox virar uma tabela por banco (`07`), o relay ganha a fonte por banco.

## Consequências

- O consumidor passa a assinar `g.retry` e a mandar falhas para `g.dlq`. Os tópicos `<tópico>.dlq` antigos deixam de receber.
- Uma linha do outbox com `type` fora do padrão deixa de ser publicada e acaba em quarentena. Os tipos do Kura já seguem o padrão.
- Os produtos continuam compilando sem mudança: as assinaturas antigas da lib foram mantidas.

## Mudança de 2026-12-22: a queda do broker ou do banco espera

As tentativas existem para tirar do caminho a mensagem ruim. Contar nelas a queda do broker ou do banco mandava mensagens boas para a quarentena ou para a DLQ em poucos minutos, à espera de um operador. O Kiroku já separava as duas coisas (`23`); a regra passa para a `kumi-events` e vale para todos.

| | Falha passageira | Recusa da mensagem | Erro desconhecido |
|---|---|---|---|
| **Relay** (`relay.IsPassing`) | broker inalcançável, timeout, sem líder, sem réplicas, throttling, credencial recusada: espera de 1s a 10s, sem limite e sem gastar tentativa | grande demais, tópico que não existe ou sem permissão, registro inválido: gasta tentativa | gasta tentativa |
| **Consumidor** (`consumer.PatientDeduper` com `inbox.IsPassing`) | conexão, timeout, serialização, recurso esgotado, failover, partição ou migração que falta: espera de 200ms a 10s, sem limite | `inbox.IsUnstorable` (SQLSTATE 22, 54 ou `CHECK`): o consumidor decide se tenta de novo; o Kiroku manda direto à DLQ | 5 tentativas, depois a DLQ |

- **Ordem e isolamento no relay:** a chave que falhou fica retida, em memória, e as outras continuam saindo. Um lote que não publicou nada faz o relay descansar até a próxima tentativa. O estado se perde no restart, sem efeito: a mensagem está no outbox.
- **Tópico que não existe** continua gastando tentativa: é erro de configuração, e esperar por ele esconderia a falta.
- **Produtor:** um registro sem resposta agora falha em 8s, em vez de segurar o lote até o broker voltar. O broker pode já ter gravado o registro, então o evento pode sair repetido. A garantia continua a mesma, pelo menos uma vez, e a `inbox` descarta o repetido.
- **Grupo de consumo:** a espera segura o rebalanceamento. Se outra réplica entra, o broker tira a que espera depois de 60s e passa as partições; o commit dela é recusado. O efeito precisa da `inbox` ou ser idempotente, o que já era regra.
- **Shutdown e probes:** a espera termina com o processo e o offset não avança. O `/readyz` já falha pela checagem do Postgres; o `/healthz` não olha o banco, então o pod não reinicia.
- **Métricas novas:** `kumi.outbox.waiting` e `kumi.events.waiting` dizem que há espera; `kumi.outbox.failures` e `kumi.events.failures` contam as tentativas gastas. O `relay.New` registra os gauges do outbox; o `RegisterMetrics` saiu.
- **Quem usa:** o relay, todo produto que publica, ao subir para a versão da lib com esta mudança; o `PatientDeduper`, o projetor do Kura, a ingestão do Nagare e os dois consumidores do Kiroku.

## Mudança de 2026-12-24: limpeza com índice e uma trava por tenant

- **Limpeza do outbox:** lia a tabela inteira dentro da transação que publica. Com 1 milhão de linhas e 10 tenants, sem nada para apagar, levava cerca de 300 ms. Agora usa um índice parcial, `outbox_published_idx (tenant_id, published_at) WHERE published_at IS NOT NULL`, e roda em transação própria depois do lote. Uma limpeza que falha vai para o log e não desfaz a marca do que saiu. O `tenant_id` vem primeiro porque a RLS filtra por ele: só com `published_at`, cada tenant lê as linhas vencidas dos outros. Kanri e Kagi não têm RLS no outbox e indexam só `published_at`.
- **Limpeza da inbox:** `inbox.MinRetention` passou de 30 para 60 dias. Um evento pode voltar depois de 7 dias no tópico, 30 na DLQ e até 14 no `g.retry`, e o Kafka apaga por segmento, ou seja, mais tarde que isso. O índice é `(tenant_id, processed_at)`. Um BRIN foi descartado: depois da primeira limpeza o Postgres reusa as páginas, e a data deixa de seguir a ordem física.
- **Trava do relay:** era por schema. Desde o `21` todos os tenants dividem o schema, então só um publicava por vez e os outros perdiam a volta. Com 50 tenants e um deles a 2 s por lote, saíram 17 de 588 mensagens dos outros em 12 s. A trava agora é por schema e tenant, o que basta para a ordem por chave, já que a chave começa pelo tenant.
- **Limite por processo:** cada lote segura uma conexão enquanto o broker responde. Sem limite, um broker lento deixaria os relays tomarem o pool, que em alguns serviços também atende outros workers. O processo publica no máximo 5 lotes ao mesmo tempo, metade do pool padrão. O custo: com mais de 4 tenants lentos ao mesmo tempo, os outros voltam a esperar.
- **Na troca de versão**, uma réplica antiga e uma nova usam travas diferentes e podem publicar o mesmo tenant juntas, fora de ordem. Não há ambiente publicado hoje. Se houver um rodando a versão antiga, pare o relay antigo antes de subir o novo.

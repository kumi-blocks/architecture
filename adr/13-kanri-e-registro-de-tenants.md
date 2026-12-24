# 13: Kanri e o registro de tenants nos produtos

- **Status:** Aceito em 2026-12-24 (proposto em 2026-12-17, KUM-53 e KUM-119). Implementado. Pendente, da seção 10: medição de uso e `usage_blocked`, cobrança, `resource_limits` nos produtos, apagar os dados do tenant depois do tombstone e `lock`/`unlock` no Kagi
- **Data:** 2026-12-17
- **Base:** `02` (registro em memória, prontidão, revalidação), `04` (planos e cotas), `05`, `07` (RLS), `08` (envelope, outbox), `09` (Kanri, `kanri.tenant.v1`, estados, Kagi), `10` (huma e `kumi-openapi`)
- **Não revê:** nada do `09`. Este ADR desce do "o quê" do `09` para o "como" da primeira versão, e registra o que fica para depois.
- **Ajustado por:** `41` (campo `extensions` no registro), `39` (`tenants.json` conferido contra a licença; o `registry-file` dá lugar ao pacote) e `40` (`KANRI-0003` sai).
- **Emenda (2026-12-22, ADR 42):** o escopo com que o Kanri aplica o estado no Kagi é `kagi:tenants:apply`, no lugar de `kagi:tenants:write`, e o Kanri pede o token com a própria chave (`private_key_jwt`), sem segredo. As rotas de operação aceitam só um operador, e as `self` aceitam qualquer tenant, sempre o do token. Quem recusa é a `kumi-auth`, com `KUMI-0004`, e `KANRI-0001` e `KANRI-0008` deixaram de existir.
- **Emenda (2026-12-24, ADR 44):** na seção 2, `closed` → removido deixa de ser automático. Dois operadores aprovam a remoção, cada serviço confirma, e só então o `worker` publica o tombstone. Os dados são apagados **antes** do tombstone, não depois.

## Contexto

O `09` decidiu o papel do Kanri e o contrato do tópico. Faltam as decisões de implementação que o `09` deixa abertas e que mudam o código:

1. onde o Kanri mora e o que entra na primeira versão;
2. como o outbox do Kanri publica num tópico de **uma partição, com uma ordem só**, quando o outbox da `kumi-store` é por tenant e com RLS;
3. de onde sai o `digest` do batimento sem dar falso alarme;
4. como o tombstone sai, se o outbox não grava valor nulo;
5. como o Kanri fala com o Kagi enquanto o `PUT /v1/tenants/{id}` não existe no Kagi;
6. como o MFA e os dois operadores são comprovados, se a `kumi-auth` não lê `amr`;
7. que forma a porta do registro tem na `kumi-tenancy` e onde ela entra no produto, que ainda resolve o schema por tenant (o RLS do `07` não entrou no `develop` do Kura e do Nagare);
8. como o produto passa do resolver atual (estático ou Hashira) para o registro sem quebrar o ambiente de dev.

O Hashira antigo (`services/platform-hashira`) foi lido como referência: idempotência por chave com hash do pedido, outbox na mesma transação, versão do agregado. A saga, os placements e o dublê em memória não entram (`09` seção 7).

## Decisão

### 1. Repositório e escopo da v1

- Repositório `kumi-blocks/kanri` (não `kiban/`, como o `09` seção 7 sugeria: o Mado, quando vier, é outro repositório). Módulo `github.com/kumi-blocks/kanri`, binário `platform-kanri`, layout e `Makefile` do Nagare: `cmd/`, `internal/<contexto>/{domain,command,query,adapters/postgres,httpapi}`, `internal/platform/{bootstrap,httpkit,migrate}`, `migrations/kanri`, `config/{local,dev}.env`.
- `RUN_MODE` `api`, `worker` e `all` (como o Kura e o Nagare). O deployment `metering` do `09` só nasce com a medição.
- Entram na v1 os contextos `tenants` e `commercial`. Ficam fora `metering` e `licensing` (seção 10).
- API code-first com huma e `kumi-openapi` (`10`): o subcomando `openapi` imprime o contrato, a `RoutePolicy` sai dele, e um teste compara com o `api/openapi/kanri.v1.yaml` commitado.

### 2. Tenant: estados, versão e o que o produto vê

| Transição | Rota | Quem | Efeito |
|---|---|---|---|
| — → `provisioning` | `POST /v1/tenants` | operação | grava o tenant, o contrato e os entitlements; publica `created` |
| `provisioning` → `active` | nenhuma: o reconciliador, quando o Kagi confirma a organização | `system` | publica `activated`; pede ao Kagi a organização ativa |
| `active` → `suspended` | `POST /v1/tenants/{id}/suspend` (`reason` = `payment`, `fraud` ou `request`, e `note`) | um operador com MFA | publica `suspended` na mesma transação |
| `suspended` → `active` | `POST /v1/tenants/{id}/reactivate` | um operador com MFA | publica `reactivated` |
| `active`/`suspended` → `closed` | `POST /v1/tenants/{id}/close` + `POST /v1/tenants/{id}/close/approve` | dois operadores diferentes, os dois com MFA | publica `closed`; marca `purge_after` = encerramento + 90 dias |
| `closed` → removido | nenhuma: o `worker`, depois de `purge_after` | `system` | publica o tombstone; o tenant sai do registro |

- `version` sobe em toda mudança do que o produto vê (estado, produtos, limites). Uma mudança que não muda o corpo (o nome do tenant, por exemplo) não sobe a versão.
- Ação inválida para o estado responde 409 `KANRI-0002`. Repetir a ação no estado de destino (suspender um suspenso) também é 409: a idempotência é pela `Idempotency-Key`, não pelo estado.
- Os entitlements resolvidos ficam numa coluna do tenant (`products jsonb`), recalculados quando o contrato muda. O registro sai só da linha do tenant, sem juntar com o catálogo na hora de publicar.
- O `nagare` entra sozinho no mapa quando o tenant tem qualquer produto contratado (`09` seção 4.2: os incluídos). A regra fica no Kanri, para o produto não ter lógica comercial.

**Dois operadores.** `POST /close` grava um pedido (quem pediu, motivo, validade de 24 h) e responde 202. `POST /close/approve` só passa com outro `sub` e dentro da validade; então encerra. Um pedido vencido ou aprovado pelo mesmo `sub` responde 409 `KANRI-0004`. Um pedido aberto por tenant; um novo pedido substitui um vencido.

**MFA.** A `kumi-auth` passa a expor o `amr` do token (`Claims.AuthMethods`, RFC 8176). O Kanri exige `mfa` no `amr` de quem suspende, reativa, pede ou aprova o encerramento. Sem ele: 403 `KANRI-0003`. Apps M2M não têm `amr`, então essas ações são só de pessoas, que é o que o `09` (U5) pede. O Kagi precisa emitir `amr` no access token de quem fez MFA (card próprio, seção 10).

**Tenant de plataforma.** `KANRI_PLATFORM_TENANT_ID` é obrigatório. As rotas de operação só aceitam token com `tid` igual a ele; as rotas `self` (`GET /v1/tenant`) só aceitam o contrário. Um token de cliente com escopo `kanri:*` de operação recebe 403 `KANRI-0001`. O resolver de tenant do Kanri conhece o tenant de plataforma e os tenants do próprio banco.

**Idempotência e auditoria.** Toda escrita exige `Idempotency-Key`; sem ela, a validação do huma responde 400 `KUMI-0001` (o `KUMI-0007` fica para quem chama o caso de uso sem HTTP). A chave é guardada por `sub` e operação, com o hash do pedido e a resposta, na mesma transação da mudança: a repetição devolve a mesma resposta; outro corpo com a mesma chave é 422 `KUMI-0008`. Toda mudança grava uma linha em `audit_log` (quem, `tid` do token, ação, motivo, versão resultante).

**Rotas e escopos.** Pelo item 3 do `05`, cada produto serve sob o próprio prefixo: as rotas deste ADR escritas como `/v1/...` são servidas em `/kanri/v1/...`. Um escopo por rota, como o `10` pede: `kanri:tenants:read`, `kanri:tenants:write` (criar e trocar contrato), `kanri:tenants:lifecycle` (suspender, reativar, pedir e aprovar encerramento), `kanri:registry:write` (republicar), `kanri:licenses:read` (arquivo do registro), `kanri:plans:read`, `kanri:plans:write` e `kanri:tenant:read` (a rota `self` do cliente). Separar `lifecycle` de `write` deixa dar a quem cadastra cliente o poder de criar sem o de suspender.

### 3. Catálogo de planos e contrato

- Plano: `POST /v1/plans` (id legível, nome) e versões imutáveis por `POST /v1/plans/{id}/versions`, com, por produto, `rate`, `resource_limits` e `meters[]` (`name`, `included`, `period`, `quota_policy` `soft|hard`). O preço e o `overage` ficam com o billing (seção 10). Versão publicada nunca muda; a próxima é `max + 1`.
- Contrato: o tenant aponta para `{plan_id, plan_version}` e pode ter exceções por produto (`rate`, `resource_limits`), que substituem as do plano campo a campo. `PUT /v1/tenants/{id}/contract` troca os dois, recalcula os entitlements e publica `entitlements_updated` se o corpo mudou.
- `meters` e `quota_policy` são guardados, mas nada os usa antes da medição. `usage_blocked` sai sempre `false` na v1.

### 4. Publicação: outbox próprio, um relay, uma ordem

**Escolha:** o Kanri tem a própria tabela `outbox`, com as colunas da `kumi-store` e **sem RLS** (o Kanri é um schema só, de plataforma). Um `relay.Source` do Kanri lê essa tabela sob um `pg_try_advisory_xact_lock`, e o `relay` da `kumi-events` monta o CloudEvent (`cloudevent.BuildRecord`, chave `<tid>:<tid>`) e publica.

| Opção | Ordem total no tópico | Escritor único | Veredito |
|---|---|---|---|
| **P1. Outbox próprio sem RLS + `relay` da lib com um `Source` do Kanri** | sim: um lote por vez, ordenado por `created_at` | sim, pelo advisory lock | **Escolhida** |
| P2. Outbox da `kumi-store` com RLS e um relay por tenant (como o Kura) | não: N relays intercalam | não | Rejeitada: quebra o digest do batimento, que exige ordem total |
| P3. Publicar direto no handler, depois do commit | — | — | Rejeitada: escrita dupla; um crash entre o commit e a publicação perde a suspensão |

**Batimento sem falso alarme.** Cada tenant guarda `published_version`, atualizada **na mesma transação** em que o relay marca a mensagem como publicada. O batimento sai a cada 30 s, sob o mesmo advisory lock, e só quando não há mensagem pendente do tópico. O `digest` e o `tenants` são calculados sobre `published_version` dos tenants não removidos, ou seja, sobre o que já está no tópico, não sobre o que está no banco. Por isso uma suspensão recém-gravada e ainda não publicada não faz o produto reler o tópico à toa. Uma mensagem que o relay da `kumi-events` pôs em quarentena (20 falhas, `15`) não conta como pendente: o batimento segue, o digest continua igual ao tópico, e a métrica de backlog do relay mostra a quarentena até alguém reenfileirar.

**Tombstone.** O outbox não guarda valor nulo, e um valor vazio não é tombstone para a compactação. O `worker`, sob o mesmo lock, publica o tombstone direto (chave `<tid>:<tid>`, valor nulo, `ce_type` `kanri.tenant.removed.v1` nos cabeçalhos) e só depois grava `removed_at`. Se cair entre os dois, publica de novo: dois tombstones são inofensivos.

**Conferência do tópico.** A cada 10 min o `worker` lê `kanri.tenant.v1` do offset 0 ao fim, compara a última versão de cada tenant com `published_version` e grava no outbox um `kanri.tenant.republished.v1` (mesma versão) para todo tenant ausente ou com versão diferente. `POST /v1/registry/republish` faz o mesmo para todos.

**Criação do tópico.** Na partida do `worker`, o Kanri cria `kanri.tenant.v1` se não existir, com `cleanup.policy=compact`, 1 partição, `min.compaction.lag.ms=3600000` e `delete.retention.ms=604800000` (`09` seção 4.2). Se existir com outra configuração, recusa subir. O fator de replicação vem da configuração (`KANRI_TOPIC_REPLICATION`, 3 no SaaS, 1 em dev).

### 5. Kagi: cliente da `/v1` e reconciliador

- Contrato que o Kanri usa (o do `09` seção 3): `PUT /v1/tenants/{tenant_id}` com `{"status", "products", "version"}`, `status` com os valores do Kanri (`provisioning`, `active`, `suspended`, `closed`), escopo `kagi:tenants:write`. Respostas 200, 201 e 204 = aplicado. 409 com versão maior já aplicada também conta como aplicado (o Kagi ignora versão menor ou igual).
- Token por client credentials (RFC 6749) no token endpoint do Kagi, com `golang.org/x/oauth2/clientcredentials`, que guarda o token até perto de vencer.
- Cada tenant guarda `identity_desired_version`, `identity_applied_version`, `identity_attempts`, `identity_next_attempt_at` e `identity_last_error`. Toda mudança que afeta o Kagi (estado, lista de produtos) sobe a versão desejada na mesma transação.
- O `worker` pega até 50 tenants com `desired > applied` e `next_attempt_at <= now()`, com `FOR UPDATE SKIP LOCKED`, e chama o Kagi fora da transação. Falha: recuo exponencial de 1 s até 5 min, com o erro gravado e visível em `GET /v1/tenants/{id}` (`identity.last_error`). Métrica `kanri_identity_pending` (tenants com diferença) e `kanri_identity_oldest_pending_seconds`, para o alerta de 5 min do `09`.
- `provisioning` → `active`: quando a primeira versão (`status=provisioning`, organização criada e desativada) é aplicada, o reconciliador ativa o tenant na mesma transação que grava `applied`, o que sobe a versão desejada para a organização ativa.
- **O Kagi ainda não tem o `PUT /v1/tenants/{id}`** (nem `lock`/`unlock`). Os testes do Kanri usam um fake HTTP fiel a esse contrato (escopo, idempotência por versão, 401 sem token). O endpoint no Kagi é card próprio. Enquanto ele não existir, um tenant criado fica em `provisioning` com o erro do Kagi visível, que é o comportamento correto.

### 6. O registro na `kumi-tenancy`

Pacote novo `github.com/kumi-blocks/libs/kumi-tenancy/go/registry`.

| Peça | O que faz |
|---|---|
| `Record` | o corpo do evento do `09` seção 4.2. `ParseRecord` valida: `tenant_id` UUID, `version` ≥ 1, `status` conhecido, chave de produto não vazia |
| `Registry` | mapa em memória, protegido por `RWMutex`. `Apply(Record)` ignora versão menor ou igual; `Remove(tid)`; `Lookup(tid)`; `Replace(map)` troca tudo de uma vez; `ReadDigest()` mantém `count` e o XOR de `sha256(tid ‖ version)[:8]` (tid em 16 bytes, versão em 8 bytes big-endian) a cada mudança |
| `Gate` | um `tenancy.Resolver` que envolve o resolver atual. Ordem: desconhecido, `provisioning`, `suspended` ou `closed` → 401 `KUMI-0013`; produto fora do mapa → 403 `KUMI-0003`; `usage_blocked` → 403 `KUMI-0016`. Depois chama o resolver de dentro (o schema) e devolve o `Tenant` com `Status` e o `Entitlement` do produto (`rate`, `resource_limits`, `usage_blocked`) |
| `KafkaFeed` | lê o tópico do offset 0 até o fim sem grupo de consumidores; fica pronto ao chegar no fim lido na partida; aplica registro, tombstone e batimento; no batimento que não bate, relê para um mapa novo e troca; se ainda não bater, segue e mede o desacordo. Confere a configuração do tópico na partida e falha se não for compactado com uma partição |
| `FileFeed` | lê um JSON (lista de `Record`) e relê a cada 60 s; arquivo inválido mantém o último bom e loga em `ERROR`. Fica pronto depois da primeira leitura boa, que é obrigatória na partida |
| Métricas OTel | `kumi.tenancy.feed_age_seconds` (desde o último batimento ou leitura boa), `kumi.tenancy.digest_mismatch` e `kumi.tenancy.tenants` |
| `Ready(ctx)` | para o `AddReadinessCheck`. Frescor velho **não** tira a prontidão (`09` seção 4.5): só aparece na métrica e no log |

Configuração (`registry.Config`):

| Variável | Padrão | Uso |
|---|---|---|
| `TENANCY_FEED` | vazio | `kafka` ou `file`. Vazio = sem registro (só durante a transição, seção 8) |
| `TENANCY_PRODUCT` | — | o produto do serviço (`kura`, `nagare`); o produto pode fixar |
| `TENANCY_FEED_TOPIC` | `kanri.tenant.v1` | tópico |
| `TENANCY_FEED_BROKERS` | `KAFKA_BROKERS` do produto | brokers |
| `TENANCY_FEED_FILE` | `/etc/kumi/tenancy/tenants.json` | arquivo do BYOC |
| `TENANCY_FEED_RELOAD_EVERY` | `60s` | releitura do arquivo |
| `TENANCY_FEED_STALE_AFTER` | `90s` | limiar do aviso de frescor |

**O registro vale só na requisição HTTP.** O `Gate` entra no `kumi-auth` (passo 3 do `02`). Os consumidores de eventos (projeção do Kura, ingestão do Nagare) seguem com o resolver de dentro: um evento que o Kura gravou antes de uma suspensão precisa ser projetado e entregue, e recusá-lo mandaria para a DLQ o que já aconteceu.

**Casos de conformidade:** `conformance/registry.yaml` com registros, versões fora de ordem, tombstone, batimento e os digests esperados, lidos pelos testes Go, para um produto em outra linguagem seguir o mesmo contrato.

### 7. Onde entra no produto

- Kura e Nagare: `buildResolver` continua igual (o schema). Uma função nova, `buildAdmission`, monta o `Gate` sobre ele quando `TENANCY_FEED` está definido, registra o feed como componente da API (`AddAPI`) e o `Ready` no `/readyz`. Só a autenticação HTTP recebe o `Gate`.
- No Nagare, a mudança fica em `bootstrap/tenancy.go` e na linha que monta a autenticação, porque a API está migrando para huma (KUM-116).
- `TENANCY_PRODUCT` fixo no código: `kura` e `nagare`.

### 8. Transição

`TENANCY_FEED` vazio mantém o comportamento de hoje (resolver estático ou Hashira), com um `WARN` na partida. É um modo temporário, aceito para não quebrar o ambiente de dev, que ainda não tem o tópico nem o Kanri. Sai junto com o pacote `hashira`, o `provisioning` e o `TENANCY_SOURCE` (card próprio, depois do RLS do `07`): aí `TENANCY_FEED` vira obrigatório.

**Por que o `kumi-hashira-client` fica.** Foi pedido tirar o uso dele do Kura e do Nagare e apagar o módulo das libs neste card. Não dá agora, por dois motivos que não dependem do Kanri:

1. **O Kagi importa o módulo.** `identity/eventsapi/provisioning.go` responde à saga `hashira.provisioning.v1` com os tipos do cliente, `platform/bootstrap/start.go` monta esse consumidor e o e2e (`e2e/fork_integration_test.go`) também usa. O Kagi está fora do escopo deste card. Apagar a lib quebra o build dele, porque o `go.mod` aponta para `../libs/kumi-hashira-client`. A `kumi-ratelimit` só carrega o `replace`, sem importar nada, e sai sem custo.
2. **Kura e Nagare ainda têm um schema por tenant, e é o Hashira que diz qual.** O resolver `hashira` da `kumi-tenancy` busca o schema base do tenant na API do Hashira. O `provisioning` da `kumi-tenancy` cria esse schema quando a saga pede, com o `BlockPlacement` do cliente no contrato do `Provisioner` de cada produto. O registro do Kanri não carrega schema, de propósito (`09` seção 4: o produto não cria nada por tenant). Tirar o cliente sem o RLS deixa o produto sem saber onde estão os dados de um tenant novo.

Alternativa descartada: derivar o schema do `tid` (`t_<tid>`) e criar o schema quando o registro mostra um tenant novo. Funcionaria, mas seria um terceiro mecanismo de provisionamento, com migração de dados dos schemas que o Hashira nomeou. Ele sairia de novo com o RLS, que já é o destino.

O que falta, em ordem:

1. Kagi: o KUM-120 entregou a `/v1` em huma, mas manteve o consumidor da saga e o import do cliente. O card do `PUT /v1/tenants/{id}` tira os dois junto com a fonte `hashira` do registro do Kagi.
2. RLS do `07` no Kura e no Nagare: coluna `tid`, um schema só. Saem o `Provisioner` de cada produto, o pacote `provisioning`, o resolver `hashira`, o `TENANCY_SOURCE` e os testes `hashira_tenancy_test.go` e `provisioning_test.go` do Kura. O `Gate` passa a ser o resolver e o `TENANCY_FEED` vira obrigatório.
3. Apagar `libs/kumi-hashira-client` e os `require`/`replace` dele no Kura, no Nagare, no Kagi e na `kumi-ratelimit`.

### 9. BYOC: o arquivo de tenants

`GET /v1/tenants/{id}/registry-file` (escopo `kanri:licenses:read`) devolve a lista com o registro atual do tenant, no formato que o `FileFeed` lê. É o `tenants.json` do `09` seção 5. Quando a emissão de licença entrar no Kanri, o mesmo conteúdo passa a sair no pacote de `GET /v1/licenses/{id}` e esta rota pode sair.

### 10. Fora desta versão (cards sugeridos)

| Item | Por quê fica fora |
|---|---|
| Medição de uso, `usage_records`, `usage_blocked`, `GET /v1/tenants/{id}/usage` e `/v1/tenant/usage`, deployment `metering` | Depende dos tópicos de negócio dos produtos e da unidade cobrável, ainda em aberto (`05`) |
| Billing (preço, excedente, fatura) | Idem |
| Emissão de licença no Kanri (`POST /v1/licenses`, pacote BYOC com `license.json` e `tenants.json`) | A ferramenta `kumi-license` já assina; falta o anel de chave no `kumi-keys` do Kanri e o fluxo com o CD |
| Kagi: `PUT /v1/tenants/{id}`, `lock`/`unlock`, `amr` no access token | Outro repositório, outro dono |
| Tirar `hashira`, `provisioning`, `TENANCY_SOURCE` e `kumi-hashira-client`; `TENANCY_FEED` obrigatório | Depende do RLS (`07`) nos produtos e da `/v1` do Kagi; ver "Por que o `kumi-hashira-client` fica" na seção 8 |
| Rate limit pelo `rate` do registro e `resource_limits` no Kura | `kumi-ratelimit` e a contagem na criação são de outro card; o registro já entrega os números |
| Apagar os dados do tenant nos produtos depois do tombstone (LGPD) | Cada produto apaga por `tid`; precisa do RLS |
| Criar o tópico e o Kanri no ambiente de dev e no chart | Deploy só quando pedido |
| Console (Mado) | Fora do KUM-53 |

## Ataque à escolha

1. **"Uma tabela de outbox sem RLS é uma exceção à `kumi-store`."** O RLS protege dados de um tenant contra outro dentro do mesmo produto. O Kanri não guarda dados de cliente final e é um schema só, de plataforma. O que importa aqui é a ordem total, que o RLS por tenant quebraria.
2. **"O batimento pode atrasar se sempre houver algo pendente."** Com milhares de tenants e poucas mudanças por dia, o relay drena em milissegundos. Se o pendente ficar preso (erro no Kafka), o batimento para, o `feed_age` sobe e o alerta dispara: é o sinal certo para "a publicação parou".
3. **"`published_version` pode divergir do tópico se o tópico for recriado."** É o caso da conferência de 10 min: ela lê o tópico, não confia na coluna, e republica.
4. **"Tombstone fora do outbox é escrita dupla."** É idempotente e só acontece depois de 90 dias. Um tombstone repetido não muda nada; um que não saiu sai na próxima volta, porque `removed_at` só é gravado depois.
5. **"O `Gate` em volta do resolver antigo mantém dois mecanismos."** O de dentro só dá o schema, até o RLS. A admissão (ativo, produto, uso) é só do registro. Quando o RLS entrar, o resolver de dentro some e o `Gate` vira o resolver.
6. **"Exigir `amr` antes de o Kagi emitir trava a operação."** Sim, de propósito: suspender e encerrar ficam indisponíveis até o Kagi emitir `amr`. A trava de emergência do Kagi (`09` seção 3) cobre fraude enquanto isso. Liberar sem MFA seria aceitar o risco que o `09` U5 recusou.
7. **"`TENANCY_FEED` vazio é o segundo modo que o `02` proíbe."** É transitório, com prazo amarrado a um card, e o código do caminho da requisição é o mesmo: sem registro, o `Gate` não é montado.
8. **"O produto confere a configuração do tópico e pode não subir."** É a defesa que o `09` pede contra um tópico criado com `delete`. O Kanri cria o tópico certo na partida do `worker`.

## Consequências

- O Kanri existe como repositório local, com ciclo de vida, catálogo, contrato, publicação no `kanri.tenant.v1` com batimento e conferência, e o reconciliador do Kagi.
- Os produtos ganham o registro por configuração (`TENANCY_FEED=kafka|file`) sem chamar o Kanri. O `/readyz` espera a carga.
- A `kumi-auth` passa a expor o `amr`.
- Um tenant novo fica em `provisioning` até o Kagi ter o `PUT /v1/tenants/{id}`.

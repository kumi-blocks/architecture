# 21: Fim do Hashira: tenants pelo Kanri e dados por RLS nos produtos

- **Status:** Aceito em 2026-12-24 (proposto em 2026-12-17, KUM-126). Implementado. Pendente: `lock`/`unlock` no Kagi e apagar os dados de um tenant encerrado nos produtos
- **Data:** 2026-12-17
- **Base:** `07` (RLS), `09` (Kanri, registro, Kagi pela `/v1`), `11` (índices em tabelas particionadas), `13` (registro na `kumi-tenancy` e a ordem para tirar o Hashira), `15` (outbox e inbox da `kumi-events`), `18` (`event_counters` do Nagare)
- **Emenda (2026-12-22):** o agendador do Kura não lança mais para um tenant que o `Gate` recusaria (`suspended`, `closed` e os outros casos). Onde a seção 3 diz que os workers rodam em todos os estados, vale a [mudança de 2026-12-22](#mudança-de-2026-12-22-o-agendador-do-kura-para-no-tenant-suspenso-ou-fechado), no fim.
- **Emenda (2026-12-22, ADR 42):** o escopo de `PUT /v1/tenants/{tenant_id}` é `kagi:tenants:apply`, no lugar de `kagi:tenants:write`.
- **Emenda (2026-12-24, ADR 44):** quem apaga os dados de um tenant é o papel de jobs no Kura, no Nagare e no Mamori, e o de manutenção no Kiroku, não o papel dono. Durante a remoção, os loops que criam dado de negócio param. As identidades do Kagi saem antes do tombstone, não depois.
- **Completa:** o `13`, seção 8 ("O que falta, em ordem") e a linha "Tirar `hashira`, `provisioning`…" da seção 10

## Contexto

O `13` deixou o `libs/kumi-hashira-client` de pé por dois motivos: o Kagi ainda o importa, e Kura e Nagare ainda guardam os dados com um schema por tenant que o Hashira nomeia e cria. O mesmo ADR fixou a ordem para tirar: (1) o Kagi passa a receber os tenants só pelo Kanri; (2) o RLS do `07` entra nos produtos; (3) o módulo é apagado.

Como estava no `develop` antes deste card:

- **Kura.** O RLS do `07` já está em todas as tabelas e partições dos quatro grupos (`holders`, `catalog`, `ledger`, `read`), com `FORCE ROW LEVEL SECURITY`, a política com `NULLIF` (falha fechada), o papel de jobs separado (`KURA_JOBS_DATABASE_URL`) e o `migrate` recusando superusuário, `BYPASSRLS` e herdeiro do dono. A chave das tabelas paginadas do `read` já é `(tenant_id, id)` (`11`). O que sobra do desenho antigo é o **endereço**: cada tenant aponta para uma "base" de schema (`tenant_acme` → `tenant_acme_ledger`, …). A base vem do `TENANCY_TENANTS`/`TENANCY_SCHEMA` ou do Hashira; o `provision` cria a base quando a saga pede e marca o schema com `COMMENT ON SCHEMA … 'kumi.tenant_id=…'`; os workers (relay, partições, holds, agendador, fechamento) leem a lista de tenants dessas marcas; o `migrate` roda uma vez por base.
- **Nagare.** O mesmo endereço por base (`<base>_nagare`), as tabelas com `tenant_id` e RLS, mas a política sem o `NULLIF` do `07` e sem papel de jobs: o `dispatch` e o `cleanup` passam por todos os tenants com o papel da API.
- **Kagi.** Responde à saga `hashira.provisioning.v1` e segue `hashira.tenant.v1` (suspender e reativar). Não tem o `PUT /v1/tenants/{id}` que o Kanri já chama (`13` seção 5). Guarda os tenants num schema só, com RLS, e o tenant de plataforma vem do `TENANCY_MODE=single`.
- **Libs.** A `kumi-tenancy` tem os pacotes `hashira` e `provisioning`, o `StaticResolver` com `TENANCY_SOURCE`, `TENANCY_MODE`, `TENANCY_TENANTS`, `TENANCY_TENANTS_FILE`, `TENANCY_TENANT_ID` e `TENANCY_SCHEMA`, e o `Tenant.Resources` (schema, banco, prefixo de tópico, bucket). A `kumi-store` monta o `search_path` a partir do `Resources.Schema` do tenant da transação.

Não há cliente em produção. Não existe dado a migrar dos schemas por tenant.

## Decisão

### 1. Ordem

A do `13`, sem mudança. Cada passo fica num commit próprio por repositório, e o build de todos passa ao fim de cada um:

1. Kagi: `PUT /v1/tenants/{id}`; saem os dois consumidores do Hashira.
2. Libs e produtos: o schema sai do tenant e vira configuração do produto; o registro do Kanri vira a única fonte de tenants; Kura e Nagare deixam o endereço por base.
3. `kumi-hashira-client` apagado das libs e de todos os `go.mod`.

### 2. Onde ficam os dados: um endereço por produto, não por tenant

| Opção | Contra | Veredito |
|---|---|---|
| **S1. Um conjunto de schemas por produto, com nome fixo da configuração (`DATABASE_SCHEMA`), e o tenant só no `SET LOCAL`** | Uma variável a mais por produto | **Escolhida** |
| S2. Schemas sem prefixo (`ledger`, `read`, `nagare`), fixos no código | Dois ambientes no mesmo banco (o banco por desenvolvedor do `KUMI_ENV=local` resolve isso por banco, mas os testes de integração usam um schema por teste para correr em paralelo no mesmo container) | Rejeitada |
| S3. Manter o `Resources.Schema` no tenant, com o mesmo valor para todos | O tenant continua dizendo onde estão os dados, e um tenant com schema diferente (um arquivo errado) seria um segundo endereço silencioso. É o que o `07` tirou | Rejeitada |
| S4. Schema derivado do `tid` (`t_<tid>`) | É o schema por tenant de novo (`13` seção 8) | Rejeitada |

- **`DATABASE_SCHEMA`** é a base dos schemas do produto. Padrão: `kura` no Kura (`kura_holders`, `kura_catalog`, `kura_ledger`, `kura_read`) e `nagare` no Nagare (`nagare_nagare`, para não mudar o formato `<base>_<grupo>` do `migrate`). Os testes de integração usam uma base por teste.
- A `kumi-store` recebe a base no `NewDB` (`postgres.WithSchema(base, suffixes...)`) e não lê mais o schema do tenant. O `InTx` continua fazendo `set_config('kumi.tenant_id', …, true)` e `set_config('search_path', …, true)` numa ida só. O `search_path` por transação, e não na conexão, segue funcionando atrás de um pool em modo de transação.
- O `migrate up` roda uma vez, na base do produto. Saem o `ListBaseSchemas`, o `IncludeProvisioned`, o aviso de schema sem marca e as marcas em `COMMENT ON SCHEMA`.

**O que acontece com o `TENANCY_SCHEMA` e o modo single do BYOC.** O `TENANCY_SCHEMA` sai: o nome do schema não é do tenant, é do produto, e passa a ser o `DATABASE_SCHEMA`. O `TENANCY_MODE=single` também sai. O BYOC é o mesmo código com o registro por arquivo (`TENANCY_FEED=file`, `tenants.json` com um registro, `13` seção 9): o mesmo RLS, um tenant só. O tenant de um BYOC é o do arquivo, e não existe um segundo caminho de resolução.

### 3. De onde vêm os tenants: só do registro

- **Requisição HTTP:** o `Gate` do `13` vira o resolver, sem resolver de dentro. `TENANCY_FEED` (`kafka` ou `file`) passa a ser obrigatório; vazio, o produto não sobe.
- **Eventos consumidos** (projeção do Kura, ingestão do Nagare): o tenant é o `tid` do envelope, sem consulta. A `kumi-tenancy` ganha um `tenancy.IDResolver`, que devolve `Tenant{ID}`. O motivo é o do `13` seção 6: um evento escrito antes de uma suspensão precisa ser processado, e o envelope foi assinado por quem publicou dentro da plataforma (`08`).
- **Workers que passam por todos os tenants** (relay do outbox, holds, agendador, fechamento no Kura; entrega, limpeza e relay no Nagare): a lista é o registro, **com todos os estados** (`provisioning`, `active`, `suspended`, `closed`). Um tenant suspenso ainda tem outbox a publicar e holds a vencer; quem recusa novas escritas é o `Gate`. O tenant sai da lista no tombstone. O registro roda também nos processos de worker (`AddWorker` quando o processo não serve API).
- **Partições** (Kura): deixam de ser por tenant. Com um schema só, o mantenedor cria os meses da base do produto, sem lista de tenants.

| Opção para a lista dos workers | Contra | Veredito |
|---|---|---|
| **W1. O registro do Kanri** | O worker passa a depender do tópico (ou do arquivo) para começar | **Escolhida**: é a fonte de verdade do `09`, e o `/readyz` já espera a carga |
| W2. `SELECT DISTINCT tenant_id` do outbox, com papel sem RLS | Um papel com `BYPASSRLS`, que o `07` proíbe | Rejeitada |
| W3. Uma tabela `tenants` no produto, preenchida na primeira escrita | Um segundo registro, que diverge do Kanri e precisa de limpeza | Rejeitada |
| W4. Função `SECURITY DEFINER` que lista os tenants com trabalho pendente | Resolve a escala (seção "Ataque", item 4), mas cada job precisa da sua função e todas furam o RLS de propósito | Adiada: só se a escala pedir |

### 4. RLS: o que muda e o que fica

- **Kura:** nada muda nas tabelas. As políticas, o `FORCE`, o `NULLIF`, o papel de jobs e a recusa no `migrate` já são os do `07`. O que muda é que todos os tenants agora estão de fato nas mesmas tabelas, e os testes de isolamento passam a rodar no endereço real (uma base, vários tenants), sem montar dois tenants numa base à mão.
- **Nagare:** migração `00003` troca as políticas pela forma com `NULLIF` (como a `ledger` `00010` do Kura), e o Nagare ganha o papel de jobs do `07`: `NAGARE_JOBS_DATABASE_URL` e `DATABASE_JOBS_ROLE`, usados pelos workers que passam por todos os tenants (`dispatch`, `cleanup`, relay). O `migrate` recusa como papel de aplicação ou de jobs um superusuário, um papel com `BYPASSRLS` ou um herdeiro do dono das tabelas, com a mesma checagem do Kura. Sem `NAGARE_JOBS_DATABASE_URL`, esses workers não sobem.
- **Papel de jobs:** continua sem `BYPASSRLS`. Ele abre cada transação no tenant da vez, como a API, e só se distingue para auditoria (`pg_stat_activity`, logs do Postgres) e para poder ter permissões diferentes no futuro. Quem cria partições (`KURA_PARTITIONS_DATABASE_URL`) segue sendo o papel dono, porque `CREATE TABLE … PARTITION OF` exige dono.
- **Outbox e inbox:** já têm `tenant_id` com RLS (`kumi-store` e `kumi-events`). O relay continua um por tenant, cada lote numa transação com `SET LOCAL`. A inbox tem a chave `(tenant_id, consumer, event_id)`, então o mesmo evento em dois tenants não colide. O `schema.sql` de referência das duas libs ganha o `NULLIF`, para o próximo produto copiar a forma certa.
- **Índices particionados (`11`):** a `PartitionedIndex` e as migrações Go de índice não mudam. Muda só o número de vezes que rodam: uma por produto, não uma por tenant. O índice de toda tabela com dado de tenant continua começando por `tenant_id` onde a consulta é por tenant, pela medição do `07`.
- **Chaves do Nagare:** ficam `(id, tenant_id)`. A medição do `07` mostrou o custo só em páginas por `id`; o Nagare pagina por `(tenant_id, seq)` (`18`), que já tem índice próprio.

### 5. O que o Kagi e o Kanri deixam de fazer

**Kagi** (passo 1):

- Ganha `PUT /v1/tenants/{tenant_id}` com `{status, products, version}`, escopo `kagi:tenants:write`, no contrato do `09` seção 3 e do cliente do Kanri: cria e mantém a organização, o console e o app admin; ativa ou desativa conforme o `status` (`provisioning`, `suspended` e `closed` = desativado; `active` = ativo); revoga os tokens do tenant ao sair de `active`; guarda `products`. Versão menor que a aplicada responde 409 com `applied_version`; igual responde 200 sem mudar nada.
- Saem `identity/eventsapi/provisioning.go` e `tenant_lifecycle.go`, os workers `provisioner` e `lifecycle`, e o ator `hashira` da auditoria (o novo é `kanri`, canal `api`). O tenant de plataforma continua provisionado na subida.
- O tenant de plataforma e o schema do Kagi passam a ser configuração do Kagi: `TENANCY_TENANT_ID` (nome mantido, porque o BYOC do `09` seção 5 já o usa) e `DATABASE_SCHEMA`. Sai o `TENANCY_MODE=single`.
- Ficam para outro card: `lock`/`unlock` (trava de emergência) e o corte de escopos por `products` (higiene de credencial do `09`). O `products` já fica guardado.

**Kanri:** o Kanri nunca chamou o Hashira. O que deixa de existir é o motivo do fake: o reconciliador fala com um Kagi que tem o `PUT`. O Kanri não precisa avisar os produtos de um tenant novo: com o RLS, um tenant novo não exige nada no produto (`09` seção 2). O Kanri não muda de código neste card, só o `go.mod` acompanha as libs.

### 6. O que sai da `kumi-tenancy` (e das outras libs)

| Sai | Por quê |
|---|---|
| Pacote `hashira` (resolver HTTP, breaker, `TokenSource`, watcher) | O registro do Kanri substitui |
| Pacote `provisioning` (saga) | Um tenant novo não exige nada no produto |
| `StaticResolver`, `Config` com `TENANCY_SOURCE`, `TENANCY_MODE`, `TENANCY_TENANTS`, `TENANCY_TENANTS_FILE`, `TENANCY_TENANT_ID`, `TENANCY_SCHEMA`; `Mode` e `Source` | O registro por arquivo cobre o dev e o BYOC; o schema é do produto |
| `Tenant.Resources` (`Schema`, `Database`, `TopicPrefix`, `Bucket`) | O tenant é só `ID`, `Status` e `Entitlement` |
| `ValidateSchema` | Vai para a `kumi-store`, que é quem monta o `search_path` |
| O resolver de dentro do `Gate` | O `Gate` é o resolver |
| `registry.Config.Enabled` e o modo sem registro | O `13` seção 8 amarrou o fim dele a este card |
| `libs/kumi-hashira-client` e os `require`/`replace` no Kura, no Nagare, no Kagi e na `kumi-ratelimit` | Ninguém importa mais |

Entram: `tenancy.IDResolver`, `registry.Registry.ListTenants` (todos os tenants, em ordem de id) e, na `kumi-testkit`, um `tenanttest` que monta um registro com N tenants ativos em vez de uma base por tenant.

### 7. Desenvolvimento local e ambiente de dev

- `config/local.env` e `config/dev.env` do Kura e do Nagare passam a `TENANCY_FEED=file` com um `config/tenants.json` versionado (os dois tenants de desenvolvimento de hoje, `…000a` e `…000b`, ativos, com o produto). O `KUMI_ENV=local` lê o arquivo do repositório.
- O chart do ambiente de dev precisa montar esse arquivo e as variáveis novas (`DATABASE_SCHEMA`, o papel de jobs do Nagare) antes do próximo deploy. O deploy só acontece quando pedido; até lá, o ambiente de dev segue com a imagem anterior.
- Os schemas antigos (`tenant_acme_*`, `tenant_globex_*`) ficam no banco do ambiente de dev sem uso e podem ser apagados à mão. Não há migração de dados: não há cliente em produção.

## Ataque à escolha

1. **"Um `WHERE` esquecido agora vaza de verdade, porque todos os tenants estão nas mesmas tabelas."** Esse é o ponto do `07`: quem isola é o banco, não a consulta. Os testes de isolamento leem sem `WHERE` como outro tenant e sem tenant, com o papel da API e com o de jobs, e conferem que toda tabela com `tenant_id` tem a política na forma certa. Uma tabela nova sem política quebra o teste de forma da política, não a produção.
2. **"Um papel com `BYPASSRLS` esquecido no banco desfaz tudo."** O `migrate` recusa subir com um papel de aplicação ou de jobs que seja superusuário, tenha `BYPASSRLS` ou herde o dono. No Nagare isso passa a valer também.
3. **"Sem o Kanri no ar, o worker não sabe quais tenants existem."** O registro é carregado do tópico compactado, que não depende do Kanri estar de pé, só do Kafka. Sem Kafka, o relay também não publica. No BYOC, é o arquivo.
4. **"Um loop por tenant não escala para milhares de tenants."** É o mesmo número de loops de hoje (um por base, e havia uma base por tenant). Com um schema só, ficou mais barato fazer melhor: uma função `SECURITY DEFINER` por job, que liste só os tenants com trabalho pendente (W4). Fica para quando a medição pedir, porque cada função é uma porta controlada através do RLS e merece revisão própria.
5. **"O consumidor de eventos aceita qualquer `tid`."** Aceitava antes também, para tenants conhecidos; um `tid` desconhecido ia para a DLQ. Agora o evento de um tenant que o registro ainda não tem (a criação chega antes do registro) é processado em vez de perdido. Quem pode publicar nos tópicos é a plataforma (ACL do Kafka, `08`), e o RLS grava o evento só no tenant do envelope.
6. **"`DATABASE_SCHEMA` errado num deploy cria um produto vazio ao lado do outro."** Só se o `migrate` rodar com ele. O `migrate` e o produto leem a mesma variável do mesmo ConfigMap, e o `/readyz` não fica pronto com as tabelas ausentes (a consulta da prontidão do banco falha).
7. **"Restaurar um cliente sozinho ficou impossível."** No SaaS, sim, e o `07` já aceitou isso: o cliente que exige restauração isolada ganha instalação dedicada. Apagar um cliente é `DELETE … WHERE tenant_id` pelo papel dono, em card próprio (LGPD, `13` seção 10).
8. **"O Kagi aplicar `closed` só desativando a organização não apaga nada."** De propósito: apagar identidades é o passo de remoção, depois do tombstone, e fica no mesmo card de apagar dados por `tid`.

## Consequências

- Nenhum produto conhece o Hashira, e `grep -ri hashira` nos repositórios só acha histórico e ADRs.
- Um tenant novo não exige nada no Kura nem no Nagare: aparece no registro e é atendido.
- `TENANCY_FEED` é obrigatório. Dev e testes usam o arquivo.
- O Nagare ganha papel de jobs e a política com falha fechada.
- A `kumi-tenancy` fica com `tenancy` (o `Tenant`, o contexto e o middleware) e `registry`.
- O Kagi tem o `PUT /v1/tenants/{id}`; `lock`/`unlock` continua em aberto. O corte de escopos por produto contratado veio depois, com o `26` (`CheckContracted`).
- O chart do ambiente de dev precisa do arquivo de tenants e das variáveis novas antes do próximo deploy.

### Como ficou (2026-12-17)

- **Kagi.** `PUT /v1/tenants/{tenant_id}` só aceita token do tenant de plataforma (outro tenant: 403 `KUMI-0004`) e recusa o próprio tenant de plataforma como alvo (409 `KUMI-0006`), para um `suspended` por engano não trancar os operadores. Versão menor que a aplicada: 409 `KAGI-0009` com `applied_version`; igual: 200 sem efeito. O Casdoor muda primeiro e o registro depois, sob o lock da linha; uma falha deixa o registro para trás e o reconciliador do Kanri reaplica. A migração `00003` aceita os quatro estados, cria `products text[]` e renomeia `status_version` para `version`. O catálogo de escopos troca o módulo `hashira` pelo `kanri`. O tenant de plataforma vem de `TENANCY_TENANT_ID` e o schema de `DATABASE_SCHEMA`. Os comentários da migração `00001`, já aplicada, ainda citam o Hashira e ficam como histórico.
- **Kura.** O rótulo `db_schema` das métricas de holds, agendador e fechamento passa a `tenant_id`. Com o `FORCE ROW LEVEL SECURITY`, nem o dono vê as linhas da partição `DEFAULT`; o mantenedor de partições conta o que há nela por `ANALYZE` e `reltuples`, exato enquanto a tabela cabe na amostra, o que basta para o alerta "maior que zero".
- **Nagare.** O papel de jobs (`nagare_jobs`) roda `dispatch`, `cleanup` e `rewrap`; a ingestão fica no papel da API, como a projeção do Kura. O Nagare não tinha relay de outbox; ganhou um com o `23`.
- **Fora dos repositórios deste card, antes do próximo deploy no ambiente de dev:** regras e testes do Prometheus do Kura com `tenant_id` no lugar de `db_schema`; o papel `nagare_jobs` no bootstrap do Postgres; nos charts, `DATABASE_SCHEMA`, `TENANCY_FEED=file`, o `tenants.json` montado em `/etc/kumi/tenancy/` e `NAGARE_JOBS_DATABASE_URL`; no Kagi, `DATABASE_SCHEMA` no lugar de `TENANCY_MODE` e `TENANCY_SCHEMA`.

### Mudança de 2026-12-22: o agendador do Kura para no tenant suspenso ou fechado

**O problema.** A seção 3 manteve todos os workers rodando em todos os estados, porque "quem recusa novas escritas é o `Gate`". Mas o `Gate` só vê requisições. Um lançamento agendado antes da suspensão ainda movia dinheiro durante ela, coisa que a API recusaria ao mesmo cliente. O dono decidiu parar.

**A regra.** Um job só move dinheiro se o `Gate` admitiria, naquele momento, uma requisição do mesmo tenant. O agendador consulta o mesmo `Gate`, no registro em memória, a cada agendamento: com a linha travada, logo antes de lançar. Recusa vira `failed`, com o código e o detalhe que a requisição receberia. Os outros jobs não mudam:

| Job do Kura | `suspended` e `closed` | Por quê |
|---|---|---|
| Agendador (`scheduler`) | **não lança**; o que vence vira `failed` | é o único job que tira dinheiro de uma conta |
| Expiração de holds (`holds`) | roda | só devolve saldo ao dono; parar prenderia dinheiro dele |
| Fechamento diário (`closing`) | roda | lê e grava o relatório; o dia fecha uma vez e confere a integridade do ledger |
| Relay do outbox (`relay`) e projeção (`projector`) | rodam | publicam e projetam o que já aconteceu |
| Partições (`partitions`) | roda | é do produto, não do tenant |

| Registro | O que o agendador faz com o que vence |
|---|---|
| `active`, com o `kura` | lança |
| `suspended`, `closed`, `provisioning` | `failed` com `KUMI-0013` e o estado no detalhe |
| `active` sem o `kura` no contrato, ou com `usage_blocked` | `failed` com `KUMI-0003` ou `KUMI-0016`, porque a API também recusa |
| velho | decide pelo último estado, como a requisição (`09` seção 4.5) |
| ainda não carregado, ou sem o tenant | espera: o agendamento segue `scheduled` |

**Na volta da suspensão.**

| Opção para o que venceu durante ela | Contra | Veredito |
|---|---|---|
| **V1. `failed` quando vence, sem lançar na volta** | O cliente precisa agendar de novo o que ainda quiser, com outro `external_id` | **Escolhida** |
| V2. Ficar `scheduled` e lançar tudo na volta | Em segundos sai de uma vez o que venceu em semanas, com data que o cliente não escolheu. Suspenso, ele não tinha como cancelar, e pode já ter pago por outro meio. Desfazer exige estorno | Rejeitada |
| V3. Um estado novo (`held`) que o cliente libera ou cancela | Estado e rotas novos no contrato para um caso raro; `failed` mais um novo agendamento dá o mesmo controle | Rejeitada |

A V1 é o que o Kura já fazia com uma recusa: conta bloqueada ou saldo insuficiente na data viram `failed`, sem nova tentativa. O que o Kura lança com atraso é o que uma falha **nossa** atrasou (banco fora do ar), e isso não muda. O registro sem o tenant entra nesse segundo caso: pode ser uma perda do tópico que o Kanri republica, então não vira uma recusa definitiva.

**Ataque.**

1. **"A suspensão chega no meio de um lançamento."** O que já foi admitido termina, como a requisição que o `Gate` já admitiu; o próximo falha. A linha travada garante um resultado só, mesmo com duas réplicas em estados diferentes do registro: ou `posted` com uma transação, ou `failed` com nenhuma.
2. **"Uma suspensão por engano derruba a folha do cliente."** Só o que venceu nela, e à vista: o `failed` traz o motivo e sai em `kura.scheduled_transaction.failed.v1`. Agendar de novo é barato; estornar um pagamento que não devia sair, não.
3. **"O agendador ficou parado durante toda a suspensão."** Então nada virou `failed`, e o que venceu é lançado com atraso na volta, como depois de qualquer parada. Fechar esse caso pediria guardar no Kura o histórico de estados do tenant. Risco aceito: exige o worker fora do ar pela suspensão inteira, o que o alerta `KuraSchedulerStale` mostra.

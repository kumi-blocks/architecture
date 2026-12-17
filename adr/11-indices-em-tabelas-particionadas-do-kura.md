# 11: Índices nas tabelas particionadas do Kura sem bloquear escrita

- **Status:** Aceito em 2026-12-17 (decidido como ADR-0035 do workspace antigo em 2026-12-16)
- **Card:** KUM-100
- **Data:** 2026-12-17
- **Relacionados:** ADR-0005 (modelo de dados, partição, expand/contract), ADR-0008 (goose e Squawk), ADR-0026 (fechamento diário); cards KUM-58 (manutenção de partições), KUM-92 (unicidade por tenant), KUM-43 (fechamento diário); ADR 07 (RLS e papel de migração)

## Contexto

`transactions`, `entries` e `operations` são particionadas por mês em `created_at` (ADR-0005). Hoje não há como criar ou trocar um índice nelas sem bloquear a escrita:

- O Postgres recusa `CREATE INDEX CONCURRENTLY` numa tabela particionada. Sem `CONCURRENTLY`, o `CREATE INDEX` na tabela pai segura um lock `SHARE` em todas as partições durante o build inteiro, e o lançamento para.
- O caminho manual é criar o índice na pai com `ON ONLY` (fica inválido), criar o de cada partição com `CONCURRENTLY` e fazer `ALTER INDEX ... ATTACH PARTITION`. A lista de partições muda com o tempo: o KUM-58 cria um mês novo todo mês, e cada tenant tem as suas. Uma migração SQL do goose não consegue percorrer essa lista fora de transação, porque `CREATE INDEX CONCURRENTLY` não roda dentro de `DO $$` nem de função.

Duas coisas ficaram presas por isso:

1. As UNIQUEs de `entries (transaction_id, seq, created_at)` e de `operations (account_id, asset_code, balance_key, balance_version, created_at)` não têm `tenant_id`, o que sobrou do KUM-92.
2. O fechamento diário (ADR-0026) lê `transactions`, `entries` e `operations` de um dia por `created_at`. Sem índice nessa coluna, ele varre a partição do mês inteira para cada ledger e cada dia.

Não há clientes em produção, então o backfill não pede cuidado especial. O que precisa valer é o padrão: a próxima mudança de índice nessas tabelas não pode bloquear escrita.

## Decisão

### 1. Migração Go do goose para índice em tabela particionada

Mudança de índice em `transactions`, `entries` ou `operations` é uma **migração Go do goose**, com `RunDB` (fora de transação), que usa `migrate.PartitionedIndex` (`internal/platform/migrate/partitioned_index.go`):

```go
migrate.PartitionedIndex{
    Table: "entries", Name: "entries_tenant_transaction_seq_idx", Unique: true,
    Columns: []string{"tenant_id", "transaction_id", "seq", "created_at"},
}
```

`Build(ctx, db)` faz, numa conexão só, com `lock_timeout = 5s` e `statement_timeout = 30min`:

1. `CREATE [UNIQUE] INDEX IF NOT EXISTS <nome> ON ONLY <pai> ...`. É só catálogo: a pai não tem dados. O índice nasce inválido.
2. Lista as partições que ainda não têm índice anexado a esse (`pg_inherits` das duas pontas), incluindo a `DEFAULT`.
3. Para cada uma: se ficou um índice inválido de uma tentativa anterior, `DROP INDEX CONCURRENTLY`; depois `CREATE [UNIQUE] INDEX CONCURRENTLY IF NOT EXISTS <partição><sufixo> ON <partição> ...` e `ALTER INDEX <nome> ATTACH PARTITION <partição><sufixo>`.
4. Repete os passos 2 e 3 até não sobrar partição (no máximo 5 rodadas) e confere que o índice da pai ficou válido. O Postgres valida a pai sozinho quando a última partição é anexada.

O índice da pai é criado **primeiro** de propósito: uma partição que o KUM-58 criar durante o build já nasce com o índice (o `CREATE TABLE ... PARTITION OF` clona os índices da pai, inclusive os parâmetros de storage), e a que escapar entre a listagem e o anexo é pega na rodada seguinte.

O nome do índice de cada partição é o da partição com o sufixo do nome da pai (`entries_y2027m01_tenant_transaction_seq_idx`). O nome da pai precisa começar com `<tabela>_`, e nenhum nome passa de 63 caracteres: o `Build` recusa antes de criar qualquer coisa. Partições criadas depois pelo KUM-58 recebem o nome gerado pelo Postgres (`entries_y2027m03_tenant_id_transaction_id_seq_created_at_idx`), o que não importa: nenhum código depende do nome do índice de partição.

O `Build` pode rodar de novo depois de uma falha (é o que o goose faz no próximo `migrate up`, já que a versão não foi gravada): ele limpa o que ficou inválido e continua de onde parou.

Ligação no código:

- `migrations.Go` é um `map[string][]*goose.Migration` por grupo. A versão da migração Go segue a mesma sequência dos arquivos SQL do grupo (a 00011 do `ledger` é Go; a 00012 é SQL).
- `migrate.Options.GoMigrations` recebe esse mapa, e o `openProvider` registra as do grupo com `goose.WithGoMigrations`. O `migrate up` do binário, o provisionador do Hashira e os testes passam `migrations.Go`.

**Remover** um índice de tabela particionada continua em SQL: `DROP INDEX CONCURRENTLY` também não funciona na pai. O `DROP INDEX` (ou `DROP CONSTRAINT`) na pai é só catálogo, mas pega `ACCESS EXCLUSIVE` na pai e nas partições. Ele vai num arquivo de contract com `SET LOCAL lock_timeout = '5s'`, que limita a espera e faz a migração falhar em vez de enfileirar escrita atrás do lock.

### 2. UNIQUEs com `tenant_id`

Migração 00011 (Go) cria:

| Índice | Colunas |
|---|---|
| `entries_tenant_transaction_seq_idx` (único) | `tenant_id, transaction_id, seq, created_at` |
| `operations_tenant_balance_version_idx` (único) | `tenant_id, account_id, asset_code, balance_key, balance_version, created_at` |

A 00012 (SQL, contract) remove as constraints antigas, `entries_transaction_id_seq_created_at_key` e `operations_account_id_asset_code_balance_key_balance_versio_key`. As duas vão no mesmo release, o que o ADR-0008 normalmente não permite para um contract. Aqui é seguro porque:

- nenhuma query cita essas constraints (não há `ON CONFLICT` nelas nem mapeamento de nome de constraint para erro);
- o binário anterior grava `tenant_id` igual em toda a transação, então a unicidade que ele assume continua garantida pelo índice novo.

`tenant_id` vem primeiro, como nos índices do KUM-92. As leituras dessas tabelas sempre trazem `tenant_id = current_setting('kumi.tenant_id')` pela política de RLS, então a coluna da frente é sempre filtrada por igualdade.

### 3. BRIN em `created_at`

Migração 00011 cria `transactions_created_at_brin_idx`, `entries_created_at_brin_idx` e `operations_created_at_brin_idx`, com `USING brin (created_at) WITH (pages_per_range = 32, autosummarize = on)`.

- **BRIN** porque as três tabelas só recebem insert, e o `created_at` é o relógio do processo no momento da escrita: a ordem física segue a ordem de `created_at`. O índice tem dezenas de KB por partição em vez de dezenas de MB de um btree, e quase não pesa na escrita.
- **`autosummarize = on`** porque uma faixa sem resumo casa com qualquer consulta. Sem ele, a faixa só é resumida quando o autovacuum passa na tabela, e o mês corrente fica quase todo sem resumo, que é justamente o que o fechamento lê. Com ele, o Postgres pede ao autovacuum que resuma cada faixa assim que ela enche.
- **`pages_per_range = 32`** (256 KB) para que um dia de um ledger caia em poucas faixas. O padrão de 128 páginas é grosso demais para o volume diário de um tenant pequeno.

### 4. RLS e papel de migração (ADR 07)

- As migrações, SQL e Go, rodam com o papel de migração, dono das tabelas. O build de índice não passa pelo RLS: ele indexa as linhas de todos os tenants do schema, e é isso que uma UNIQUE por tenant precisa.
- As UNIQUEs começam por `tenant_id`, e as políticas do ADR 07 filtram `tenant_id` por igualdade, então o papel da aplicação e o dos jobs usam a coluna da frente.
- Toda chamada a `migrate.New` passa `GoMigrations: migrations.Go` junto com `JobsRole`.

### 5. Chave `(tenant_id, id)` nas tabelas do `read` paginadas por `id`

O ADR 07 mediu que a página de `read.transactions` percorre a chave `(id, tenant_id)` e descarta as linhas dos outros tenants, e que um índice `(tenant_id, id)` ao lado da chave não é escolhido. O que resolve é a chave ser `(tenant_id, id)`. Essas tabelas não são particionadas, então vai em SQL, por expand/contract, em `transactions`, `holds`, `scheduled_transactions`, `ledgers`, `assets`, `accounts` e `holders`:

- `read` 00007 (expand, `NO TRANSACTION`): `CREATE UNIQUE INDEX CONCURRENTLY <tabela>_tenant_id_idx ON <tabela> (tenant_id, id)`, limpando antes um índice inválido de uma tentativa anterior.
- `read` 00008 (contract): `ALTER TABLE <tabela> DROP CONSTRAINT <tabela>_pkey, ADD CONSTRAINT <tabela>_pkey PRIMARY KEY USING INDEX <tabela>_tenant_id_idx`, com `lock_timeout = 5s`. A troca não reconstrói nada; o índice novo vira a chave e ganha o nome dela.

Os dois vão no mesmo release: os `ON CONFLICT (id, tenant_id)` das projeções inferem a chave pelo conjunto de colunas, não pela ordem, e nenhuma chave estrangeira aponta para essas tabelas. O teste `tests/integration/read_keys_test.go` confere a chave dos dois tenants e que o plano da página usa `transactions_pkey` com `tenant_id` no `Index Cond`.

Com a chave nova, a medição do ADR 07 (`KURA_RLS_COST=1`, 20 tenants, 100 mil transações) dá 0,036 ms (p95 0,046) para a página de transações com RLS, contra 0,649 ms antes. A consulta sem filtro de tenant, que só um superusuário faz, passa a 12,6 ms porque percorre a chave fora de ordem de `id`; nenhum caminho da aplicação roda assim.

## Prova

### Testes

`tests/integration/partitioned_indexes_test.go` (Testcontainers, Postgres 18.7):

- `TestPartitionedTablesHaveTenantUniquesAndCreatedAtBrin`: nos dois tenants do modo shared, os cinco índices existem, são válidos, têm um índice anexado por partição, as UNIQUEs começam por `tenant_id`, os BRIN têm `pages_per_range=32, autosummarize=on`, e não sobra UNIQUE sem tenant.
- `TestPartitionedIndexBuildResumesAfterAFailedPartition`: num schema à parte, o build de um UNIQUE falha numa partição com duplicata e deixa a pai e essa partição inválidas. Depois que a duplicata sai, o build seguinte limpa o índice inválido, anexa um índice válido que já existia sem estar anexado e valida a pai. Rodar de novo não muda nada. Uma partição criada depois nasce com os dois índices e os mesmos parâmetros, e a pai passa a recusar a duplicata.
- `TestDailyCloseReadsTheDayThroughTheCreatedAtBrin`: com um mês semeado (89.280 transações, 178.560 entries e 178.560 operations, em ordem de `created_at`) e um `VACUUM`, o `ReadActivity` real do fechamento lê o dia, e `pg_stat_user_indexes` mostra uso dos três BRIN da partição do mês.

### EXPLAIN

Mesmo volume, Postgres 18.7 local, migrado pelo `core-kura migrate up`, consultas do fechamento (`daily_closes.go`) rodadas como um papel sem `BYPASSRLS` e com `kumi.tenant_id` setado, para um dia de um ledger (720 transações de 89.280 na partição). A partição de `transactions` tem 1.276 páginas, a de `operations` 3.800.

| Consulta | Sem BRIN | Com BRIN |
|---|---|---|
| contagem de transações do dia | Seq Scan, 1.276 buffers, 3,4 ms | Bitmap Index Scan no BRIN, 97 buffers, 0,7 ms |
| operations do dia | Seq Scan paralelo em `transactions` + 720 index scans, 4.172 buffers, 5,3 ms | Hash Join de dois Bitmap Index Scans nos BRIN, 280 buffers, 3,5 ms |
| totais das entries do dia | Seq Scan paralelo nas duas partições, 4.523 buffers, 8,3 ms | Hash Join de dois Bitmap Index Scans nos BRIN, 276 buffers, 4,1 ms |

Trecho do plano da contagem com BRIN:

```
Aggregate (actual rows=1.00 loops=1)
  Buffers: shared hit=96 read=1
  ->  Bitmap Heap Scan on transactions_y2027m01 transactions (actual rows=720.00 loops=1)
        Recheck Cond: ((created_at >= '2027-01-15 00:00:00+00') AND (created_at < '2027-01-16 00:00:00+00'))
        Filter: ((ledger_id = '2222…'::uuid) AND (tenant_id = (current_setting('kumi.tenant_id', true))::uuid))
        Heap Blocks: lossy=92
        ->  Bitmap Index Scan on transactions_y2027m01_created_at_brin_idx (actual rows=920.00 loops=1)
              Index Cond: ((created_at >= '2027-01-15 00:00:00+00') AND (created_at < '2027-01-16 00:00:00+00'))
```

O mesmo EXPLAIN antes do `VACUUM`, com as faixas sem resumo, mostrou `Heap Blocks: lossy=1148`: o BRIN era usado, mas devolvia a partição quase inteira. É isso que o `autosummarize` evita.

## Alternativas consideradas

- **`CREATE INDEX` sem `CONCURRENTLY` na pai, numa migração SQL.** Simples, mas bloqueia a escrita de todas as partições durante o build. Rejeitada: é exatamente o que o card proíbe.
- **Migração SQL com `-- +goose NO TRANSACTION` e um `CREATE INDEX CONCURRENTLY` por partição, escrito à mão.** Funciona hoje, mas a lista de partições é diferente em cada tenant e cresce todo mês; o arquivo fica errado no mês seguinte. Rejeitada.
- **Comando separado (`core-kura indexes build`), fora do goose.** Daria mais controle de execução, mas cria um segundo caminho de deploy e um estado fora da `goose_db_version`. Rejeitada: a migração Go mantém a ordem e o registro do goose.
- **Btree em `(ledger_id, created_at)` para o fechamento.** Mais seletivo por ledger, mas é um índice grande em três tabelas quentes, pago em cada lançamento, para um job que roda uma vez por dia. Rejeitada por agora; se o volume por tenant crescer a ponto de o BRIN não bastar, volta como proposta.
- **BRIN com os parâmetros padrão.** Sem `autosummarize`, o mês corrente fica sem resumo até o autovacuum passar. Rejeitada pelo EXPLAIN acima.

## Consequências

- Qualquer índice novo em `transactions`, `entries` ou `operations` é um `migrate.PartitionedIndex` numa migração Go em `migrations/go_migrations.go`, com o número seguinte da pasta do grupo. O `migrations/README.md` diz isso.
- O Squawk não lê migração Go. O que ela faz é coberto pelo teste de integração e pela revisão de código, como os `EXECUTE format(...)` dentro de `DO $$` (ADR-0008).
- O build com `CONCURRENTLY` espera transações abertas no banco. Uma transação longa segura a migração (até o `statement_timeout` de 30 min), mas não bloqueia a escrita.
- A remoção de índice em tabela particionada continua pegando `ACCESS EXCLUSIVE` por um instante, limitada pelo `lock_timeout`.
- O BRIN depende do autovacuum estar ligado. Se for desligado na tabela, o fechamento volta a ler a partição inteira sem erro nenhum, só mais devagar.

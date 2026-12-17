# 07: Isolamento dos dados por tenant

- **Status:** Aceito em 2026-12-17
- **Data:** 2026-12-17

## Contexto
No SaaS multi-tenant, vários clientes dividem o banco de cada produto. No BYOC, a instalação é de um cliente só. O Kura já guarda todos os tenants nas mesmas tabelas, com a coluna `tid`, e as tabelas são particionadas por período (ADR-0035, hoje ADR 11). O isolamento hoje depende de toda consulta filtrar por `tid`.

## Opções consideradas
1. **Coluna `tid` só com filtro na consulta (estado atual):** barato, mas um `WHERE` esquecido vaza dado entre clientes.
2. **Schema por tenant:** um erro de consulta não cruza tenants, e restaurar ou apagar um cliente é fácil. Custos:
   - com tabelas particionadas, o número de tabelas cresce com tenants × tabelas × partições e degrada o Postgres (catálogo, planejamento, `VACUUM`, backup);
   - trocar o `search_path` por requisição conflita com pool em modo de transação;
   - migrações rodam N vezes.
3. **Banco por tenant:** isolamento físico total, com o maior custo de operação.
4. **Coluna `tid` com Row-Level Security:** o banco recusa linhas de outro tenant mesmo sem `WHERE`. Uma migração só, pool normal, e escala com muitos clientes.

## Decisão
- **SaaS:** coluna `tid` com Row-Level Security em toda tabela que tenha dado de tenant.
  - O isolamento tem um dono só, o banco.
  - O produto informa o tenant uma vez por transação (`SET LOCAL kumi.tid`), a partir do `tid` do token já verificado (ADR `02`).
  - O papel de banco do produto não tem `BYPASSRLS` e não é dono das tabelas; as tabelas usam `FORCE ROW LEVEL SECURITY`.
  - Transação sem `kumi.tid` definido não enxerga nenhuma linha: falha fechado.
- **Isolamento físico:** quem exigir recebe uma instalação dedicada, que é o mesmo artefato do BYOC rodando na nossa nuvem. Não existe um terceiro modo no produto.
- **BYOC:** o mesmo código e o mesmo RLS, com um tenant só.
- **Schema por tenant:** fica de fora. Pode ser reavaliado produto a produto, para um produto com poucos clientes grandes e sem particionamento.

## Consequências
- O Kura precisa de políticas RLS nas tabelas (inclusive nas partições), do `SET LOCAL` no início de cada transação, e de um papel de aplicação separado do papel de migração.
- Jobs internos que atravessam tenants (fechamento diário, medição) usam um papel próprio e explícito, auditado, nunca o papel da API.
- Os testes de integração provam que uma consulta sem `WHERE tid` não devolve linha de outro tenant, e que uma transação sem `kumi.tid` não enxerga nada.
- O custo do RLS é um predicado a mais por consulta. Medido no Kura (abaixo): é pequeno quando o índice usado tem o `tid`, mas nem todo índice começa por `tid`.
- Apagar um cliente (LGPD) é por `tid`. Restaurar um cliente isolado só é possível em instalação dedicada.

### Como ficou no Kura (2026-12-17)
- Toda tabela e partição com dado de tenant, nos quatro schemas (`holders`, `catalog`, `ledger`, `read`), tem `FORCE ROW LEVEL SECURITY` e a política `tenant_id = NULLIF(current_setting('kumi.tenant_id', true), '')::uuid`, com o mesmo `WITH CHECK`. Partição nova copia a política da tabela-mãe.
- A variável é `kumi.tenant_id`, não `kumi.tid`: quem a define é a `kumi-store` (`set_config(..., true)`, que é o `SET LOCAL`), a partir do tenant que a `kumi-auth` tirou do `tid` do token verificado. Renomear exige mudar a lib e as políticas juntas.
- O `NULLIF` fecha um buraco: numa conexão do pool que já teve tenant, a variável volta como `''`, e a política antiga dava erro de cast em vez de não mostrar nada. Agora a transação sem tenant não vê nem grava nada, também nesse caso.
- O papel da API (`DATABASE_URL`) e o dos jobs que passam por todos os tenants (`KURA_JOBS_DATABASE_URL`: expiração de holds, agendador, fechamento diário) são papéis distintos, ambos sem `BYPASSRLS`. Os jobs abrem cada transação no tenant da vez, como a API. O `migrate` recusa como papel de aplicação ou de jobs um superuser, um papel com `BYPASSRLS` ou um herdeiro do dono das tabelas.
- Testes de integração: com dois tenants no mesmo schema, `SELECT DISTINCT tenant_id` sem `WHERE` pela `kumi-store` devolve só o próprio tenant, com os dois papéis; sem tenant, nenhuma tabela ou partição mostra linha; toda política tem a forma acima.

### Custo medido (`KURA_RLS_COST=1`, `tests/integration/rls_cost_test.go`)
Postgres 18.7 em container, 20 tenants no mesmo schema, 100 mil transações intercaladas, 2 mil saldos por tenant. Mediana (p95) de planejamento + execução, em ms, de 300 `EXPLAIN ANALYZE`:

| Consulta | sem RLS, sem filtro | sem RLS, `tenant_id` na consulta | com RLS |
|---|---|---|---|
| transação por id (`read`) | 0,020 (0,026) | 0,021 (0,027) | 0,028 (0,036) |
| página de transações, 51 linhas (`read`) | 0,026 (0,034) | 0,650 (0,700) | 0,649 (0,687) |
| extrato, 51 linhas (`read`) | 0,198 (0,247) | 0,196 (0,223) | 0,231 (0,254) |
| saldo da conta (`read`) | 0,021 (0,026) | 0,021 (0,025) | 0,026 (0,032) |
| trava do saldo, `FOR UPDATE` (`ledger`) | 0,023 (0,030) | 0,025 (0,031) | 0,029 (0,037) |

- Nas buscas por chave, o RLS custa de 0,004 a 0,035 ms por consulta, o preço de avaliar o predicado e o `current_setting`. O plano é o mesmo.
- A página de transações custa 25 vezes mais, mas o custo é do isolamento, não do RLS: o mesmo valor aparece com `tenant_id` escrito na consulta. A chave de `read.transactions` é `(id, tenant_id)`, então a página percorre o índice por `id` e descarta as linhas dos outros tenants, e o custo cresce com o número de tenants no schema. Um índice `(tenant_id, id)` não resolve: o planejador do Postgres 18 dá o mesmo custo aos dois e fica com a chave primária. Com a chave `(tenant_id, id)`, a mesma página custa 0,018 ms. O mesmo vale para as outras tabelas do `read` paginadas por `id` (`holds`, `scheduled_transactions`, `ledgers`, `accounts`, `holders`, `assets`).
- Resolvido no ADR 11: a chave dessas tabelas do `read` passa a ser `(tenant_id, id)`, por expand/contract (`read` 00007 e 00008).

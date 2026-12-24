# 36: Postgres de um ambiente da Kumi: CloudNativePG no dev, o gerenciado do cliente no BYOC, e um só jeito de criar roles, bancos e schemas

- **Status:** Aceito em 2026-12-24 (proposto em 2026-12-18, KUM-129, fase 3). A decisão vale para os dois casos, mas só o dev e o local estão implementados
- **Implementado (2026-12-24):** os charts `kumi-postgres` e `kumi-provision`, usados pelo dev e pelo local.
- **Não testado:** o BYOC. O `kumi-provision` nunca rodou contra um banco gerenciado de nuvem. O Kanri e o Mado ainda usam um role só, dono e aplicação, e as perguntas do fim continuam abertas.
- **Data:** 2026-12-18
- **Base:** ADR 07 e 21 (RLS; o role da aplicação nunca é dono, superusuário nem `BYPASSRLS`), 31 (Kagi e Casdoor no mesmo banco, schemas `casdoor` e `kumi_identity`), 35 (segredos); os `migrate up` dos serviços no branch `kum-129-mado`; o stack local em `.run/stack`
- **Substitui:** o `kumi-postgres` antigo (roles gerenciados e `Database` do CloudNativePG) e o `psql` do `.run/stack/up.sh`

## Contexto

### O que os serviços esperam

- **Kura, Nagare e Kiroku:** três roles distintos por banco, o dono (migrações, partições, manutenção), o da aplicação e o dos jobs. O `migrate up` cria os schemas `<base>_<grupo>` e dá os `GRANT`, mas **os roles têm que existir antes** e ele recusa superusuário, `BYPASSRLS` ou o dono como role da aplicação.
- **Kagi:** um banco `kagi` com o schema `casdoor`, dono `kagi_engine` (o motor cria as tabelas dele a cada boot), e o `kumi_identity`, criado pelas migrações do Kagi com o role dono, que roda no boot e dá `GRANT` ao role da aplicação.
- **Kanri e Mado:** migram no schema `public` do próprio banco, como dono.

### Forças

- **Nenhum passo manual,** e o mesmo mecanismo contra um Postgres no cluster e contra o RDS, o Cloud SQL ou o Azure Database, onde não há superusuário.
- **Idempotente:** rodar de novo não muda nada além de convergir as senhas.
- **Um dono por coisa:** quem cria role e banco não cria tabela, e vice-versa.
- **Pouca memória no dev.**

## Decisão 1: onde o Postgres roda

| Opção | A favor | Contra | Veredito |
|---|---|---|---|
| Gerenciado da nuvem (RDS, Cloud SQL, Azure) | backup, HA e atualização sem operar nada; vive mais que o cluster | precisa de conta de nuvem: não serve para o dev nem para o teste local (ADR 00) | **BYOC de produção** (recomendado) |
| **CloudNativePG** | operador da CNCF, um `Cluster` declarativo, backup e PITR para o cliente que não tem Postgres gerenciado; cerca de 100 MiB o operador e 200 MiB uma instância | um operador e suas CRDs a mais | **dev e local**, e opção suportada no BYOC |
| StatefulSet simples ou chart pronto | o menor | backup, atualização e failover ficam por nossa conta; as imagens Bitnami deixaram de ser livres | rejeitada: seria um segundo caminho, pior, que nunca iria para cliente |

O chart `kumi-postgres` fica só com o `Cluster` (instâncias, imagem, disco, recursos, parâmetros) e o superusuário num Secret do `kumi-secrets` (ADR 35). Os clientes falam com `kumi-pg-rw` com `sslmode=require` (o CloudNativePG serve TLS por padrão).

## Decisão 2: quem cria roles, bancos e schemas

| Opção | Contra | Veredito |
|---|---|---|
| Roles gerenciados e CRD `Database` do CloudNativePG | só existem no CloudNativePG; no RDS precisaríamos de outro mecanismo | rejeitada |
| Um hook de banco em cada chart de serviço | cada chart leria a credencial de admin; seis cópias do mesmo SQL | rejeitada |
| Terraform ou Crossplane | pede credencial de nuvem e um plano de controle pesado; não existe no teste local | rejeitada para isso; o Terraform fica só para os recursos de nuvem do BYOC |
| **Um Job de `psql` no chart `kumi-provision`, guiado por values** | um chart a mais na ordem de sync | **escolhida** |

O Job conecta com o admin (`kumi-pg-admin`: o superusuário do CloudNativePG, ou o usuário mestre do gerenciado, que só precisa de `CREATEROLE` e `CREATEDB`) e, para cada banco dos values:

1. cria cada role que falta já `NOSUPERUSER NOBYPASSRLS` e sempre aplica `ALTER ROLE ... LOGIN NOCREATEDB NOCREATEROLE PASSWORD` com a senha do Secret do serviço. Se um role existente tiver `SUPERUSER` ou `BYPASSRLS`, o Job tira os dois; um admin que não é superusuário não pode, e então o Job falha com o erro do Postgres em vez de seguir com um role que fura o RLS;
2. `GRANT <role> TO CURRENT_USER` quando o admin não herda o role. No Postgres 16 em diante, quem cria um role com `CREATEROLE` vira membro só com `ADMIN`, sem `SET`, e `CREATE DATABASE ... OWNER` exige poder assumir o dono; o teste é `pg_has_role(..., 'USAGE')`, que vale do 13 ao 18;
3. cria o banco com o dono, se falta, reaplica o dono, tira tudo do `PUBLIC` e dá `CONNECT` aos roles do banco;
4. cria vazios os schemas listados com o dono deles (hoje só o `casdoor` do `kagi_engine`).

Tudo dentro dos schemas é das migrações de cada serviço. Os valores entram por variáveis do `psql` (`:'pw'`, `:"role"`), nunca por concatenação de texto. O Job foi rodado contra um Postgres 18 como superusuário e como um admin só com `CREATEROLE` e `CREATEDB`, duas vezes seguidas cada.

Os roles agora são por produto (`kura_owner`, `kura_app`, `kura_jobs`, `kagi_owner`, `kagi_engine`, `kagi_app`, ...), no lugar do dono `kumi` com `CREATEDB` do stack local, compartilhado por todos.

## Ataque à escolha

1. **"Um Job com superusuário é um risco."** Só ele vê a credencial de admin; os serviços nunca. No gerenciado, o admin nem é superusuário.
2. **"O CloudNativePG já sabe criar roles; o Job duplica."** Usar os dois seria o duplicado. O Job funciona igual nos dois mundos; os roles do CloudNativePG só num.
3. **"Sem superusuário, `ALTER DATABASE ... OWNER` falha."** Não depois do passo 2: o admin passa a herdar o dono.
4. **"E o Kagi, que migra no boot e cria o banco se faltar?"** O banco já existe quando o Kagi sobe (onda depois do `kumi-provision`), então o `EnsureDatabase` dele não faz nada.

## Consequências

- O `kumi-postgres` perde os roles gerenciados, os `Database` e o Service externo.
- O dev e o local sobem um `Cluster` de uma instância; o BYOC aponta `database.host` para o gerenciado e desliga o app `kumi-postgres`.
- O Kanri e o Mado continuam no `public`, como dono. Separar dono e aplicação neles é mudança de código nos serviços.

## Perguntas abertas (só o dono decide)

1. **Backup do dev:** nenhum (recomendado; o dev é recriável e o dono recarrega os dados) ou o backup do CloudNativePG num bucket.
2. **Postgres do BYOC sem gerenciado:** oferecer o CloudNativePG com três instâncias e backup como caminho suportado (recomendado) ou exigir o gerenciado.
3. **Kanri e Mado com dono e aplicação separados**, como os produtos (recomendado, numa mudança dos serviços).

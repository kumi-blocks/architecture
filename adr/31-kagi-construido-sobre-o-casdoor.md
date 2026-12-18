# 31: O Kagi é construído sobre o código do Casdoor, não em volta dele

- **Status:** Aceito em 2026-12-18 (KUM-129), com as respostas no fim
- **Data:** 2026-12-18
- **Base:** ADRs 03, 06, 14, 16, 19, 24 e 26 a 30; a direção do dono do produto de 2026-12-18 ("o Casdoor se adapta ao Kagi, não o contrário"); o código do branch `kum-129-mado` (`kagi`) e o xorm `v1.1.6`.
- **Substitui:** em `06`, a regra "patches de poucas linhas no upstream, divergência pequena para continuar fazendo backport" e "arquivos nossos dentro do pacote do upstream, para não espalhar mudança nos arquivos dele"; a pendência 5 (banco ou schema de cada um).
- **Ajusta:** `30` ponto 2 (como o email único é garantido no banco) e a fase B (o que sai junto com as páginas hospedadas); `14` e `19` (o frontend do Casdoor deixa de ser mantido depois da fase B da `30`).

## Contexto

### A direção

O Kagi nasceu do Casdoor v4.29.0 (`06`) para ter um IdP pronto e construir o Kagi em cima. A `06` escolheu, porém, tratar o código do Casdoor como upstream a preservar: mudar pouco, colocar o nosso em arquivos `kumi_*` ao lado, chamar de fora. O dono do produto decidiu em 2026-12-18 que isso está invertido: **o código do Casdoor é do Kagi**. Onde o Kagi precisa de outro comportamento, muda-se a função que tem o comportamento. Não é um fork para seguir o upstream.

### Sintomas (lidos no código)

1. **Email único feito por DDL solto.** A `30` pede um email por instalação entre as pessoas dos tenants. O código tentou duas vezes criar o índice por fora do xorm, na subida (`object/kumi_console_signin.go`, `EnsureKumiConsoleEmailIndex`):
   - índice único parcial em `lower(email)`: na subida seguinte o `Sync2` lê o índice (`dialects/postgres.go`, `GetIndexes`), toma `lower(email)` por coluna e quebra;
   - coluna gerada `kumi_console_email` com índice `kumi_user_console_email` (mudança não commitada): o `Sync2` (`session_schema.go`, linhas 400 a 410) apaga **todo índice que a struct não declara**, e o `DropIndexSQL` do Postgres monta o nome `UQE_user_kumi_user_console_email`, que não existe. O `DROP` falha e a subida entra em pânico.

   A causa não é o SQL: é que o dono do schema da tabela `user` é a struct `User` com as tags do xorm, e qualquer coisa fora dela é desfeita ou quebra a subida. Também quer dizer que um índice criado por um DBA numa instalação é apagado em silêncio no próximo deploy.

2. **Dois bancos para um serviço.** As 58 tabelas do Casdoor ficam no banco `casdoor`, criadas e alteradas pelo `Sync2` a cada subida, sem versão. As tabelas do Kagi (`tenants`, `audit_log`, `outbox`, `signing_keys`, `initial_credentials`, `sign_in_flows`, `sign_in_attempts`) ficam no banco `kagi`, schema `kumi`, com goose e RLS. Consequências:
   - **escrita dupla sem atomicidade:** `CreateUser` grava o usuário no `casdoor` e depois, noutra transação, a auditoria e a credencial inicial no `kagi` (`command/deps.go`, `finish`). Se a segunda falha, a pessoa existe sem trilha e sem credencial;
   - dois backups, duas restaurações que precisam bater, duas credenciais. Localmente a conexão do Casdoor usa o superusuário do Postgres.

3. **Dados da Kumi no `properties` do Casdoor.** `kumi_profiles`, `kumi_extra_scopes`, `kumi_scopes` (escopos efetivos que viram claim do token), `kumi_temporary_password_expires_at` e `kumi_activated_at` (`adapters/casdoor/users.go`, `kumi/password.go`) moram num JSON genérico. Dado de autorização sem tipo, sem índice, sem restrição, e lido por parse de string a cada emissão.

4. **Checagem depois do fato.** `checkKumiRefreshedToken` rodava depois do `RefreshToken`, que já tinha girado o refresh token; a recusa apagava o novo e a sessão do console caía. Corrigido no `45e7f96` movendo a checagem para dentro, antes da rotação. É o padrão certo, e é o que esta ADR generaliza.

5. **Camadas que tratam o próprio código como sistema externo.** `kagi/identity` tem `domain`, `command`, `httpapi` e um `adapters/casdoor` (1.514 linhas) que fala com o pacote `object` pela porta `domain.CasdoorAdmin`, traduzindo `properties` de ida e volta. Ao mesmo tempo há 13 arquivos `object/kumi_*.go`, 3 em `controllers/kumi_*.go`, o filtro `routers/kumi.go` e cerca de 30 chamadas `kumi*`/`checkKumi*` enxertadas em 17 arquivos do upstream (`token_oauth.go`, `token_oauth_util.go`, `field_encryption.go`, `controllers/auth.go`...).

6. **Superfície que ninguém usa.** O console não usa mais as páginas hospedadas (`30`). O frontend `web` (o bundle de login e as 105 telas de administração) e o `web-old` continuam no repositório; as `/api/*` administrativas e seus controllers continuam registrados no Beego e só não respondem porque o `NewKumiSurfaceFilter` devolve 404 antes. Provedores de pagamento, SaaS de SMS, syncers (DingTalk, WeCom, Lark...), SAML, CAS, SCIM e as tabelas deles continuam compilados e sincronizados.

7. **Regras do upstream valendo para o código da Kumi.** O `kagi/CLAUDE.md` veio do Casdoor e diz "não adicione testes Go". Isso vale para o código original, não para o Kagi.

8. **Escolha de banco que o Kagi não suporta.** O `conf/app.conf` traz `driverName = mysql` e o `object` aceita MySQL, SQLite, MSSQL e CockroachDB; mas a parte do Kagi exige Postgres (pgx, goose com `DialectPostgres`, RLS). O binário já não sobe sem Postgres. O `EnsureKumiConsoleEmailIndex` ainda testava `driverName != "postgres"`.

### Forças

- Infraestrutura só self-hosted, Postgres (o stack local, o e2e e o chart).
- O Kagi é serviço de plataforma, vendido com os produtos; não há instalação de cliente com console ainda (`30`, chart do Mado adiado).
- O Mado e os e2e (`kagi/e2e`, `mado/tests/integration/e2e_kagi_test.go`) não podem quebrar no meio do caminho.
- Segurança e auditoria pesam mais que a facilidade de trazer commits do upstream.

## Decisão 1: o princípio e as fronteiras

### Opções

| Opção | Contra |
|---|---|
| A. Manter a `06`: upstream intocado, Kumi ao lado e por fora | É o que gerou os sintomas 1, 3, 4 e 5. Cada regra nova vira um gancho antes ou depois de uma função que não sabe dela |
| **B. O Kagi é dono do código: muda no lugar, remove o que não usa, não segue o upstream (recomendada)** | Trazer um commit do upstream vira portar à mão; o repositório deixa de "parecer" o Casdoor |
| C. Reescrever o IdP do zero e descartar o Casdoor | Joga fora OAuth/OIDC, MFA, WebAuthn e federação que funcionam; meses de trabalho sem ganho para o cliente |

### Decisão: B

**O que "o Kagi é dono" quer dizer, em regras:**

1. **Mudar no lugar.** Uma regra da Kumi que muda um comportamento do Casdoor entra na função que tem o comportamento, no ponto certo do fluxo, nunca num wrapper antes ou depois. Exemplo: a recusa por `resource` dentro do `RefreshToken`, antes de girar (`45e7f96`); a regra do email dentro de `AddUser`/`updateUser`.
2. **Dado da Kumi é coluna.** Campo novo vai na struct, com tipo e tag; nunca em `properties`.
3. **Remover o que não é usado.** O que a Kumi não oferece sai do código, não fica escondido atrás de um filtro de 404. O filtro de superfície continua como defesa em profundidade, não como a única barreira.
4. **Arquivo novo só para conceito novo.** `kumi_*.go` passa a significar "conceito da Kumi sem par no Casdoor" (assinatura pela porta `kumi-keys`, fluxo de login do console). Mudança de comportamento do Casdoor fica no arquivo do Casdoor.

**O que fica, o que muda no lugar, o que sai:**

| Parte | Destino |
|---|---|
| OAuth/OIDC (`token_oauth*.go`, `token_jwt.go`, descoberta, JWKS), DPoP, MFA TOTP e recuperação, WebAuthn, organização, aplicação, usuário, cert, provider de IdP OIDC e de mensagem, cifra de campos | **Fica e muda no lugar** |
| `kumi/` (regras puras do token e das chaves) | Fica |
| `kagi/identity` (a `/v1`, comandos, auditoria, outbox, eventos) | Fica; muda a fronteira com o `object` (Decisão 3) |
| Páginas hospedadas (`/login/*`, `/mfa/setup`, `/update-password`, `/forget`) e as `/api/*` que elas chamam | **Sai** na fase B da `30`, junto com `web` e `web-old` inteiros |
| Interface e `/api/*` de administração do Casdoor, controllers e rotas no `routers/router.go` | Sai: primeiro o registro das rotas, depois o código que fica morto |
| Pagamento, produto, plano, assinatura, cupom, pedido, transação; syncers; SAML, CAS, SCIM, device, registro dinâmico; MCP, agentes, OpenClaw; LDAP e RADIUS; provedores de SaaS de SMS e de storage | Sai, com as tabelas |
| IdPs sociais e corporativos além do OIDC genérico | Pergunta aberta 3 |

**Upstream: parar de seguir o código.** Não há remoto (`06`) e a divergência passa a ser grande de propósito. O que fica é **vigilância de segurança**: acompanhar os avisos do Casdoor e das dependências (GHSA, CVE) e, quando um atinge código que ainda temos, **portar a correção à mão** com teste, não `cherry-pick`. Cherry-pick de funcionalidade não é feito.

## Decisão 2: dados e schema

### 2.1 Um banco ou dois

| Opção | Contra |
|---|---|
| Dois bancos (hoje) | Escrita dupla sem atomicidade possível; dois backups e restaurações que precisam bater; duas credenciais |
| **Um banco `kagi`, dois schemas: `casdoor` (tabelas do motor) e `kumi` (tabelas do Kagi) (recomendada)** | O motor precisa de um papel próprio com dono do schema `casdoor`; mudança de configuração no stack, no e2e e no chart |
| Um banco, um schema só | Mistura as tabelas do motor (sem RLS, filtradas por `owner`) com as do Kagi (com RLS) e os nomes colidem (`user`, `token` contra os do Kagi no futuro) |

**Decisão: um banco, dois schemas.** O `object/ormer.go` já respeita o `search_path` da `dataSourceName` (`engine.SetSchema`), então o primeiro passo é configuração: `dbname=kagi search_path=casdoor`, com um papel `kagi_engine` dono do schema `casdoor`, no lugar do superusuário. Um banco não dá, sozinho, transação entre o xorm e o pgx do Kagi; ele a torna possível. A escrita atômica do usuário com a auditoria e o outbox é um card próprio (passo 6).

**Só Postgres.** O Kagi declara Postgres como o único banco: a subida falha com `driverName` diferente de `postgres`, e saem os ramos de MySQL, SQLite e MSSQL que tocarmos. Isso também importa para o email único: em Postgres, MySQL e SQLite um índice único aceita vários `NULL`; no MSSQL não.

### 2.2 Quem é dono do schema das tabelas do motor

| Opção | Contra |
|---|---|
| DDL solto na subida (o que foi tentado) | O `Sync2` desfaz ou quebra (sintoma 1). **Proibido** |
| **Agora: o `Sync2` com as tags da struct é o único dono; depois: migrações versionadas para tudo (recomendada, em duas etapas)** | Por um tempo, o schema do motor continua sem versão |
| Migrações versionadas já, desligando o `Sync2` | Baseline das 58 tabelas antes de remover as que saem; trabalho jogado fora e risco no meio da fase A da `30` |

**Decisão:**

1. **Agora:** toda mudança no schema de uma tabela do motor é **um campo com tag do xorm** na struct (coluna, `index`, `unique`, `null`). Nada de `Exec` de DDL fora das tags. O `Sync2` cria o que a struct declara e não apaga o que ela declara.
2. **Depois da limpeza (passo 7):** o schema `casdoor` passa a ter migrações goose, como o `kumi`, com um baseline das tabelas que restarem gerado do `Sync2` num banco vazio. O `createTable` deixa de chamar o `Sync2` fora de teste; as tags continuam servindo às consultas do xorm. Um teste compara o schema migrado com o que o `Sync2` criaria, para a struct e a migração não divergirem.

Motivo do depois: o `Sync2` altera tipo de coluna e apaga índices a cada subida, sem revisão; num serviço de identidade de fintech isso não fica. Mas o baseline só faz sentido sobre as tabelas que vão ficar.

### 2.3 Campos da Kumi: colunas, não `properties`

| Hoje (`properties`) | Vira |
|---|---|
| `kumi_profiles`, `kumi_extra_scopes` | colunas `profiles` e `extra_scopes` em `User` (`text[]` não existe no xorm; `varchar` com lista separada por espaço ou tabela no `kumi`, decidido no card) |
| `kumi_scopes` (escopos efetivos, claim do token) | calculado na emissão a partir de profiles e escopos; deixa de ser gravado |
| `kumi_temporary_password_expires_at`, `kumi_activated_at` | colunas `temporary_password_expires_at` e `activated_at` |
| `tid` e escopos em `TokenAttributes` da aplicação | colunas `tenant_id` e `scopes` em `Application` |

A migração dos valores é uma leitura do `properties` na subida que preenche a coluna onde ela está vazia, mantida até a primeira instalação.

### 2.4 Primeira aplicação: o email único

**Coluna anulável com índice único, declarada na struct.**

- `object/user.go`, na struct `User`: `SignInEmail *string \`xorm:"varchar(100) null unique" json:"-"\``. O xorm cria a coluna `sign_in_email` e o índice `UQE_user_sign_in_email`, que o `Sync2` reconhece nas subidas seguintes.
- **Quem tem valor:** só pessoa de tenant (`type = 'normal-user'`, `owner` fora de `built-in` e `admin`, email não vazio). O valor é `NormalizeKumiConsoleEmail(email)` (minúsculas, sem espaços). App, `built-in` e pessoa sem email ficam com `NULL`, que repete à vontade.
- **Onde é preenchido, no lugar:** uma função `setSignInEmail(user)` em `object/user.go`, chamada em `AddUser`, `AddUsers` e `AddUsersInBatch` antes do `Insert`, e em `updateUser` quando `columns` é vazio ou contém `email` (acrescenta `sign_in_email` às colunas).
- **Conflito:** a violação do índice vira `object.ErrSignInEmailTaken`; o adaptador a mapeia para `domain.ErrEmailUnavailable` (`409`). A checagem prévia `IsKumiConsoleEmailTaken` continua, para a resposta comum; o índice fecha a corrida entre duas criações.
- **Busca no login:** `FindKumiConsoleUsers` continua por `lower(email)` entre as pessoas dos tenants. Assim um banco com emails repetidos de antes do índice ainda responde "ambíguo" e grava `signin.ambiguous_email`, como a `30` decidiu.
- **Preenchimento das pessoas antigas:** `BackfillSignInEmails()` em `object/kumi_console_signin.go`, chamada pelo bootstrap depois do `Sync2`. Lê as pessoas com `sign_in_email IS NULL` e email, agrupa pelo email normalizado em Go e grava só os que não repetem e ainda não estão tomados. Devolve os repetidos, que o bootstrap registra como hoje (hash do email, `kagi_duplicate_emails`). É DML idempotente, não DDL.
- **Sai:** `EnsureKumiConsoleEmailIndex` e a mudança não commitada (coluna gerada e índice), `casdoor.EnsureUniqueEmails`, `kumiConsoleEmailIndex`, `kumiConsoleEmailColumn`, o teste de `driverName`, e as mensagens `unique email index ensured`/`not created` de `bootstrap/start.go` (trocadas pelo resultado do backfill).
- **Bancos locais já tocados pelas tentativas:** recriar o volume do stack, ou `DROP INDEX IF EXISTS kumi_user_console_email` e `ALTER TABLE "user" DROP COLUMN IF EXISTS kumi_console_email` à mão. Nenhum código para isso: não há instalação.

## Decisão 3: estrutura do código

### Opções

| Opção | Contra |
|---|---|
| A. Manter: `kagi/identity` hexagonal, `object` atrás da porta `CasdoorAdmin` como sistema externo | Tradução de `properties` de ida e volta; regra que muda o motor fica fora dele e vira gancho (sintoma 4) |
| B. Tudo dentro de `object` e `controllers`, sem `kagi/identity` | Perde a `/v1` em huma, os comandos testáveis com fakes, a auditoria e o outbox, que estão bem feitos; o `object` já tem mais de 230 arquivos sem fronteira |
| **C. Mistura com regra clara (recomendada)** | Exige julgamento em cada mudança; a regra abaixo é o critério |

### Decisão: C

- **`object` é o modelo e a persistência do motor, e o Kagi o muda.** Regras que pertencem a um fluxo do motor ficam **dentro** dele: emissão e refresh (`aud`, `resource`, DPoP, `amr`, teto de TTL, recusa de organização desativada), verificação de senha e MFA, email único, senha temporária.
- **`kagi/identity` é a aplicação da Kumi.** A `/v1`, os casos de uso, a auditoria, o outbox, os eventos, o fluxo de login do console (`30`), o catálogo de profiles e escopos. Regras que só existem para a `/v1` ficam aqui: anti-escalada (conceder só o que o chamador tem, `26`), escopos só de plataforma, onboarding.
- **A porta deixa de fingir que o motor é externo.** `domain.CasdoorAdmin` vira `domain.Directory` e `adapters/casdoor` vira `adapters/directory`: chamadas diretas a funções do `object`, sem montar nem ler `properties` (que some com a Decisão 2.3). Os fakes de `identitytest` continuam para os testes de comando.
- **Limites de login:** o bloqueio por email e por cliente da `30` (`sign_in_attempts`) fica no comando de login, que é o único caminho de senha depois da fase B. O limitador em memória por `organização/IP` do Casdoor (`CheckCredentialStuffing`) sai com as páginas hospedadas.
- **Nomes:** `kumi_*.go` só para conceito novo (Decisão 1, regra 4); funções novas dentro de arquivo do Casdoor sem prefixo `Kumi`; `kumi/` continua para regras puras sem banco.

**Testes.** O `kagi/CLAUDE.md` passa a dizer: código do Casdoor que não tocamos não ganha teste por obrigação; todo código da Kumi, inclusive uma mudança no lugar numa função do Casdoor, tem teste de unidade e, quando toca o banco ou o processo, teste de integração com Testcontainers sob `-tags 'integration kumi'`. Um bug corrigido no motor ganha o teste que o teria pego (o do `45e7f96` é o modelo).

## Decisão 4: plano de migração

Cada passo entrega sozinho, deixa o Mado e os e2e verdes e não depende do seguinte.

| Passo | O quê | Tamanho | Quando |
|---|---|---|---|
| 0 | Email único pela coluna `sign_in_email` (2.4); `kagi/CLAUDE.md` com a regra de testes; `driverName` só `postgres` na subida | S (1 a 2 dias) | **Agora, KUM-129** |
| 1 | Um banco `kagi` com schemas `casdoor` e `kumi`; papel `kagi_engine`; stack, e2e e chart | S | Card |
| 2 | Campos da Kumi em colunas (2.3), com o preenchimento a partir do `properties`; adaptador sem tradução | M | Card |
| 3 | `CasdoorAdmin` → `Directory`, `adapters/directory`; mover para dentro do motor as checagens que ainda rodam antes ou depois dele (listar as ~30 chamadas `kumi*` em arquivos do upstream e decidir uma a uma) | M | Card |
| 4 | Fim das páginas hospedadas (fase B da `30`) e remoção de `web`, `web-old`, das `/api/*` delas e do limitador por IP | M | Junto com a fase B |
| 5 | Remover administração, comércio, syncers, SAML/CAS/SCIM, MCP, LDAP/RADIUS e as tabelas deles, por grupos | L (vários cards S) | Cards |
| 6 | Escrita atômica do usuário com a auditoria e o outbox (mesma transação no mesmo banco) | M | Card, depois do 1 |
| 7 | Migrações goose para o schema `casdoor`, baseline e fim do `Sync2` fora de teste | M | Card, depois do 5 |

**Estado do passo 4 (2026-12-18, KUM-129, branch `kum-129-phase-b`):** feito junto com a fase B da `30`. Saíram `web` e `web-old` (790 arquivos, cerca de 204 mil linhas) com os passos de build no Makefile, Dockerfile, CI, arquivo de release e docs; as `/api/*` das páginas, os controllers delas, o filtro de arquivos estáticos, tema e branding das páginas, o limitador em memória por IP (`CheckCredentialStuffing`) e o código do motor que ficou sem chamador (cerca de 11 mil linhas de Go). Ficaram, de propósito, o pacote `idp` (SSO da fase C) e o `upgrade` (o passo 5 decide).

**Passo 0 em detalhe (o que fazer no KUM-129):**

1. Descartar a mudança não commitada de `object/kumi_console_signin.go`.
2. Campo `SignInEmail` em `User`, `setSignInEmail` nos três `AddUser*` e em `updateUser`, `ErrSignInEmailTaken` mapeado para `409 email_unavailable` no adaptador.
3. `BackfillSignInEmails` no lugar de `EnsureKumiConsoleEmailIndex`; o bootstrap registra os repetidos como hoje.
4. Testes:
   - unidade: normalização e quem recebe valor (pessoa, app, `built-in`, email vazio);
   - `kagi/e2e/sign_in_integration_test.go`: o fork **reinicia duas vezes** sem pânico (a regressão); mesmo email com caixa e espaços diferentes em dois tenants responde 409; dois apps e o `built-in` sem email convivem; o `checkRepeatedEmails` continua (o `UPDATE` por trás do índice muda só `email`, a busca por `lower(email)` acha dois e responde ambíguo), sem o `DROP INDEX kumi_user_console_email`;
   - rodar `kagi/e2e` e `mado/tests/integration` (`e2e_kagi_test.go`) antes do commit.

**Como não quebrar o console:** nenhum passo muda a `/v1` nem o endpoint de token. O passo 1 é configuração e muda o stack e o e2e no mesmo PR. O passo 4 só acontece com a fase B, quando o Mado já não chama nenhuma página hospedada. Os passos 5 e 7 removem só o que o filtro de superfície já responde 404, e o e2e `fork_integration_test.go` (passo 0 dele: `/api/*` administrativas respondem 404) continua valendo.

## Trade-offs

- **Dono do código vs. seguir o upstream:** ganhamos regras no lugar certo e um binário menor; perdemos o `cherry-pick`. Aceito: correção de segurança é portada à mão com teste, e o upstream muda rápido em áreas que vamos remover.
- **`Sync2` agora, migrações depois:** convivemos por um tempo com schema sem versão, mas sem DDL solto; o baseline sai sobre o schema final.
- **Mistura de camadas:** a regra "comportamento do motor dentro do motor; regra da `/v1` na aplicação" pede julgamento, mas elimina o gancho antes/depois que causou o sintoma 4.

## Ataque à escolha

- **"Sem upstream, um CVE do Casdoor passa despercebido."** A vigilância de avisos fica como tarefa recorrente; e cada grupo removido no passo 5 é superfície que deixa de precisar de correção.
- **"O índice único em `sign_in_email` não é parcial: e se outro tipo de usuário precisar do mesmo email?"** Só pessoa de tenant recebe valor; os outros são `NULL`, e vários `NULL` não colidem em Postgres.
- **"Um `UPDATE` direto no banco troca o email sem atualizar `sign_in_email`."** Ninguém escreve no banco do motor fora do `object`; a busca do login por `lower(email)` ainda detecta a repetição e recusa como ambígua. O passo 7 pode trocar a coluna por uma restrição gerada na migração, quando o `Sync2` não for mais o dono.
- **"Um banco só é um ponto único de falha."** Já era: os dois bancos estão no mesmo Postgres em todo ambiente.

## Consequências

- **Fica mais fácil:** adicionar uma regra (no lugar, com teste); ler o modelo (colunas, não JSON); backup e restauração (um banco); auditar a superfície (o que não existe não precisa de filtro).
- **Fica mais difícil:** trazer qualquer coisa do upstream; o repositório deixa de ser comparável ao Casdoor por `diff`.
- **A revisitar:** o baseline do passo 7 e o teste de equivalência struct × migração; a transação compartilhada entre xorm e pgx (passo 6).

## Perguntas abertas (só o dono responde)

1. **Só Postgres:** confirmar que o Kagi não roda em MySQL, SQLite nem MSSQL em nenhuma instalação (hoje a parte do Kagi já exige Postgres).
2. **Upstream:** confirmar "parar de seguir o código; portar à mão só correções de segurança".
3. **IdPs federados:** quais ficam além do OIDC genérico (SAML corporativo, Google Workspace, Microsoft Entra)? Os outros saem no passo 5.
4. **Um banco:** confirmar mover as tabelas do motor para o banco `kagi`, schema `casdoor`, recriando os bancos locais (não há instalação a migrar).

## Respostas (2026-12-18)

- **Banco:** só Postgres. A subida falha com outro `driverName`.
- **Upstream:** o Kagi para de acompanhar o Casdoor. Acompanhamos só os avisos de segurança, e cada correção é portada à mão, com teste. Substitui a regra de "patches de poucas linhas" da ADR 06.
- **Provedores federados:** ficam o OIDC genérico e as configurações prontas de Google e Microsoft Entra. Saem SAML, CAS, LDAP e os provedores sociais.
- **Um banco:** sim. Um banco `kagi`, com os schemas `casdoor` e `kumi`; os bancos locais são recriados.

## Respostas da segunda onda (2026-12-18)

- **Token do authorization code:** as regras da Kumi são checadas no authorize, antes de o código sair; nenhum token recusado chega a ser gravado, como no refresh.
- **DCR, CIMD e ID-JAG:** saem os três. Antes, os helpers de `private_key_jwt` que o cliente do console usa vão para um lugar próprio.
- **Rótulos dos escopos:** `label{en,pt}` dos contratos dos produtos sai em `GET /v1/scopes` e o console usa no editor de perfis.
- **Claim `name` da aplicação:** fica em `Application.TokenAttributes`, o recurso do próprio Casdoor para claims extras, usado como ele foi feito.
- **CI do Kagi:** passa a rodar em Postgres e com `make contracts-check`, nesta mesma issue.

## Respostas da terceira rodada (2026-12-18)

- **Código de login amarrado à chave:** o console manda `dpop_jkt` no authorize (RFC 9449), e o código só é trocado com a mesma chave.
- **Grants que a Kumi não usa:** saem `password`, `implicit` e os demais. Ficam `authorization_code` com PKCE, `refresh_token` e `client_credentials`.
- **Entrega do Kagi (imagem e GitOps):** vai para o KUM-124, com a esteira de release dos outros repositórios.

## Status da implementação (2026-12-18)

- **`dpop_jkt`:** `POST /v1/sign-in/password` e `sso/start` levam o thumbprint da chave DPoP do console. O fluxo o guarda, e o código o leva em `token.code_dpop_jkt`. Na troca, uma prova de outra chave, ou nenhuma, responde `invalid_dpop_proof` antes de o código ser gasto.

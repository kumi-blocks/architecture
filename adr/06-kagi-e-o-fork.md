# 06. O Kagi é o fork do Casdoor

- **Status:** Aceito em 2026-12-17 (dúvidas respondidas pelo usuário no mesmo dia)
- Data: 2026-12-17
- Depende de: ADR-0031, ADR-0032, `02`, `03` e `05` desta pasta.
- Código: `~/projects/professional/kumi-blocks/kagi` (local, sem remoto).

## Contexto

Até aqui havia duas peças de identidade:

- `services/platform-casdoor`: o fork do Casdoor v4.29.0 (a última toda Apache-2.0), com os backports de segurança, a porta `kumi-keys`, a correção do escopo concedido e o Vault/KMS;
- o "Kagi fino" em Go (WIP no branch `kum-115-kagi-go` de `services/platform-kagi`): um serviço à parte, com binário próprio, que falava com o Casdoor pelo SDK HTTP de administração, com uma credencial própria.

O `05` decidiu que Kagi e Casdoor vão juntos em todo cenário, inclusive no BYOC só com o Ledger. Duas peças que sempre sobem juntas, com uma chamada HTTP autenticada entre elas, são um deployment, uma credencial e uma superfície de administração a mais sem ganho. O usuário decidiu que o Kagi **é** o fork.

## Decisão

**Um repositório (`kumi-blocks/kagi`), um módulo Go (`github.com/kumi-blocks/kagi`), um binário.**

| Onde | O que fica | Por quê |
|---|---|---|
| raiz | o código do Casdoor v4.29.0, com patches de poucas linhas onde não há outro jeito | é o IdP; divergência pequena para continuar fazendo backport |
| `kumi/` | regras do token e das chaves: porta `kumi-keys`, regra de claims (`tid`, escopo, `aud`), `typ`, grants permitidos | código nosso, testável sem banco, chamado pelo `object` |
| `object/kumi*.go` | a ponte entre o Casdoor e o `kumi/`: assinatura, JWKS, cifra pelos processadores do xorm, recusa de emissão para organização desativada | arquivos nossos dentro do pacote do upstream, para não espalhar mudança nos arquivos dele |
| `kagi/` | o domínio da Kumi que veio do WIP: tenants (saga do Hashira), usuários, apps M2M, IdPs federados, catálogo de escopos, rotação, revogação, auditoria, API `/v1/*` e migrações goose | é o "Kagi" propriamente dito, agora como pacote do mesmo binário |

**Pacote Go próprio, não código dentro do Casdoor.** As regras e o domínio ficam em pacotes nossos (`kumi/`, `kagi/`). O upstream só recebe patches de chamada (uma linha ou poucas) nos pontos que não têm gancho. Assim o backport de um commit do upstream continua sendo um `cherry-pick` com reescrita do caminho do módulo.

**O domínio fala com o Casdoor no mesmo processo.** A porta `domain.CasdoorAdmin` do WIP continua. O adaptador muda: em vez do SDK HTTP com credencial de administração, um adaptador que chama o pacote `object` direto. Com isso some a aplicação de administração do Casdoor com segredo em variável de ambiente e a rota de administração deixa de precisar de rede.

### O que vem do WIP `kum-115-kagi-go`

| Fica (em `kagi/`) | Sai |
|---|---|
| `identity/domain`, `command`, `query`, `eventsapi`, `httpapi`, `contract` | `cmd/platform-kagi` (binário próprio) |
| `identity/adapters/catalog` e `adapters/postgres` | `identity/adapters/casdoor` (SDK HTTP e a credencial de administração) |
| `identity/identitytest` (fakes das portas) | `platform/bootstrap` (subida e ligação própria; vira `kagi.Start` chamado do `main.go`) |
| `platform/httpkit`, `contractkit`, `migrate`; `migrations/` | `tests/integration` (escritos contra dois processos e nunca verificados) |
| `api/` (OpenAPI, `errors.yaml`, cliente gerado como módulo aninhado) | CI, Dockerfile, `config/*.env` e README do WIP; todo o Java |

### Itens dos ADRs aceitos, aplicados no fork

- **Um formato de token, ES256, `tid`:** já era assim; o `kumi/` continua recusando access token sem `tid`.
- **`typ` conferido:** o access token sai com `typ: at+jwt`; id token, refresh token e qualquer outro JWT saem com `typ: JWT`.
- **Id token com chave separada:** o id token é assinado por um anel próprio na porta (`KEYS_ID_TOKEN_RING`, padrão `<anel>-id-token`, sempre diferente do anel do access token). Um id token não verifica com a chave do access token.
- **JWKS dos produtos só com as chaves do access token:** endpoint próprio, `GET /.well-known/access-token-jwks`, com as versões atual e anterior do cert da porta. É ele que a `kumi-auth` lê (`JWKSURL`). O `jwks_uri` padrão do OIDC (`/.well-known/jwks`) continua com as chaves do access token e as duas mais novas do anel do id token, porque o BFF do console verifica o id token por ele. Escolhido o endpoint próprio, e não tirar a chave do id token do `jwks_uri`, para não quebrar o OIDC dos clientes padrão.
- **Teto de 5 min no TTL:** a aplicação é lida e gravada com `ExpireInHours` limitado a 5 min (processadores do xorm), e o `kumi/` corta o `exp` em `iat + 300 s` em todo access token. O `iat` passa a ser obrigatório.
- **`tid` igual à organização da aplicação:** a emissão recusa um access token cujo `tid` não seja a organização dona da aplicação.
- **Grants desligados:** só `authorization_code`, `client_credentials` e `refresh_token` passam por `IsGrantTypeValid`, para toda aplicação, mesmo que a aplicação liste outros. Saem `token-exchange`, `jwt-bearer`, `device_code`, `password` e o implícito. As rotas de registro dinâmico (`/api/oauth/register`) e de device (`/api/device-auth`) não são registradas, o `response_type=device` é recusado no login e os fluxos por `tag` (como `wechat_miniprogram`) são recusados no endpoint de token. A descoberta OIDC só anuncia o que existe.
- **Sem auto-upgrade:** o pacote `upgrade` não consulta nem instala releases do upstream, e as rotas de upgrade não existem. O fork só muda por imagem nova.
- **Suspensão desativa a organização:** o `ChangeTenantStatus` do Kagi desativa a organização antes das aplicações (`SetOrganizationEnabled`). No fork, o endpoint de token e o de refresh recusam emitir para aplicação ou organização com `DisableSignin`, não só as telas de login. Quem recusa as requisições continua sendo o produto (`02`).

### Uma API só

Decidido pelo usuário em 2026-12-17, substituindo a regra anterior de "administração só por sessão": o Kagi expõe **uma API só**, a `/v1`. O Casdoor é motor interno, e ninguém fala com ele direto, nem por sessão nem por um nome interno. A regra vale igual no SaaS e no BYOC.

O fork serve tudo numa origem só, a porta do Casdoor (`httpport`). O `routers.NewKumiSurfaceFilter` roda antes de todos os filtros do Casdoor e decide o caminho assim:

| Caminho | O que acontece |
|---|---|
| `/v1/*` | a API do Kagi (`bootstrap.Start` devolve o handler e o `main.go` o monta). O Kagi não tem listener HTTP próprio; sobra só o admin do `kumi-runtime` (`ADMIN_ADDR`, saúde e métricas). |
| Protocolo OAuth/OIDC | `/api/login/oauth/access_token`, `/refresh_token`, `/introspect` e `/revoke`; `/api/userinfo` e `/api/user`; `/.well-known/openid-configuration`, `/.well-known/oauth-authorization-server`, `/.well-known/jwks` e `/.well-known/access-token-jwks`. |
| Telas de login | `/login`, `/login/*` (inclui `/login/oauth/authorize`), `/callback`, `/captcha`, `/mfa/setup`, `/update-password` e `/update-password/*`, `/result` e `/result/*`; arquivos `/assets/*`, `/favicon.ico`, `/favicon.svg`, `/manifest.webmanifest` e `/robots.txt`. |
| `/api/*` que as telas de login chamam | login e senha: `get-account`, `get-app-login`, `get-application`, `get-default-application`, `get-init-admin-status`, `login`, `logout`, `callback` (retorno do IdP federado) e `set-password` (troca de senha obrigatória). Captcha e código: `get-captcha-status`, `get-captcha`, `verify-captcha`, `send-verification-code` e `verify-code`. WebAuthn: `webauthn/signin/begin` e `webauthn/signin/finish`. MFA obrigatório no login: `mfa/setup/initiate`, `mfa/setup/verify`, `mfa/setup/enable`, `check-user-password` e `get-user-application`. |
| Todo o resto | **404**, com ou sem sessão. Isso inclui as `/api/*` administrativas, a interface de administração (`/`, `/organizations`, `/applications`…), `/swagger`, `/signup`, `/forget`, consentimento e prompt, SAML, CAS, SCIM, device e `/files`. |

Os usuários criados pelo Kagi nunca são administradores no Casdoor, então as `/api/*` das telas só alcançam a própria conta. Elas continuam recusando com 401 um access token, uma chave ou um segredo (`refuseKumiNonSessionCredential`): um token da Kumi nunca vira um usuário do Casdoor. Os servidores LDAP (389) e RADIUS (1812) do Casdoor não sobem.

**Operação pela `/v1`:**

| Antes, pela administração do Casdoor | Agora |
|---|---|
| criar organização | provisionamento do Hashira (`hashira.provisioning.v1`); suspensão e reativação por `hashira.tenant.v1` |
| criar aplicação M2M | `POST /v1/apps`, escopos em `PUT /v1/apps/{id}/scopes` |
| primeiro admin de um tenant | convite por email, mandado por um operador (`POST /v1/tenants/{id}/invitations`, ADR 42); a pessoa cria os apps do tenant em `POST /v1/apps` |
| aplicação do console (`authorization_code`) | criada pelo provisionamento, com `KAGI_CONSOLE_REDIRECT_URIS` |
| usuários: criar, acesso, desbloquear, desativar, resetar MFA | `/v1/users/*` |
| provider e federação com o IdP do cliente | `/v1/identity-providers` |
| chaves e certs | o worker de rotação, sobre a porta `kumi-keys` |
| auditoria | `GET /v1/audit` |

**Bootstrap sem a interface do Casdoor:**

- O tenant de plataforma vem de `TENANCY_TENANT_ID` e é provisionado na subida.
- O app admin da plataforma usa o segredo de `KAGI_PLATFORM_ADMIN_SECRET`.
- O primeiro admin humano vem de `KAGI_BOOTSTRAP_ADMIN_USERNAME`, `KAGI_BOOTSTRAP_ADMIN_EMAIL` e `KAGI_BOOTSTRAP_ADMIN_PASSWORD`, com os perfis `tenant-admin` e `platform-operator`. Ele é criado na subida se não existir; se já existir, fica como está. Os três vêm juntos: com um só, o fork não sobe.
- Os outros tenants vêm do Hashira.
- O `built-in/admin` do Casdoor fica sem senha e sem tela para defini-la.

### O que o fork faz a nosso favor

O fork deixou de ser só o IdP com patches: o Kagi roda dentro dele e usa o Casdoor por dentro.

- **Adaptador no mesmo processo** (`kagi/identity/adapters/casdoor`): a porta `CasdoorAdmin` chama as funções do `object` (organização, cert, aplicações, usuários, provedores) e o banco do Casdoor direto. Não há HTTP, SDK nem aplicação de administração com segredo. Organização desativada vira `DisableSignin`; app desativado guarda os grants e só muda `DisableSignin`; `tid` e escopos vão em `TokenAttributes`.
- **Subida no `main.go`** (`kagi/platform/bootstrap`): depois do Casdoor iniciar, o `bootstrap.Start` lê a configuração e **falha fechado** sem `DATABASE_URL`, `KAFKA_BROKERS`, `KAGI_PLATFORM_ADMIN_SECRET` ou `AUTH_ISSUER`, ou com `AUTH_LEEWAY` acima de 5 min. Migra o schema do Kagi (goose, `<schema>_identity`), devolve o handler da `/v1` para a porta do Casdoor e sobe o admin do `kumi-runtime` (`ADMIN_ADDR`, `:8081`). Sobem também os workers: relay do outbox, provisionador do Hashira, ciclo de vida do tenant e rotação. O Kagi parar derruba o processo.
- **JWKS lido no processo:** a API `/v1` verifica os tokens com a `kumi-auth`, mas lê as chaves do access token direto do `object` (`GetKumiAccessTokenJsonWebKeySet`), sem ida à rede. Os watchers de revogação e de rotação são os mesmos dos produtos.
- **Uma porta de chaves só:** a rotação do Kagi usa o mesmo `kumi-keys` que o Casdoor abriu (`kumi.ReadSigner`), com a mesma configuração `KEYS_*`, e cria o cert `cert-kumi` quando ele falta.
- **App admin da plataforma:** o tenant de plataforma ganha o app `admin` com o segredo de `KAGI_PLATFORM_ADMIN_SECRET` e os perfis `tenant-admin` e `platform-operator`. Ele não cria app em outro tenant: a rota `POST /v1/tenants/{id}/admin-apps` foi removida em 2026-12-22, e o primeiro admin de um cliente vem do onboarding (ADR 29).
- **`/.well-known/access-token-jwks` público:** a rota entrou na política do casbin do Casdoor. Sem isso o filtro de autorização respondia "Unauthorized operation" a quem não tinha sessão.

**Prova de ponta a ponta** (`kagi/e2e`, tag `integration`, Postgres e Redpanda por Testcontainers, o binário do fork como subprocesso, tudo por uma origem só):

0. As `/api/*` administrativas, `/organizations` e `/swagger` respondem 404, e a descoberta OIDC responde 200. O admin de bootstrap aparece em `GET /v1/users` do tenant de plataforma.
1. O Hashira provisiona um tenant pelo tópico `hashira.provisioning.v1`, e o Kagi responde `completed`.
2. Um operador com segundo fator recente convida o primeiro admin do tenant (ADR 42). A pessoa escolhe a senha pelo link do email, cadastra o segundo fator e cria um app do tenant, que cria um app M2M com o escopo `kura:ledgers:read`.
3. O app M2M recebe um token `client_credentials`.
4. A `kumi-auth` aceita esse token lendo `/.well-known/access-token-jwks`, com o `tid` do tenant e o escopo.
5. Um IdP OIDC federado é criado e listado pela `/v1/identity-providers`.
6. O evento `hashira.tenant.suspended.v1` faz a emissão seguinte responder `401 invalid_client` ("organization is disabled").

Os containers são removidos no fim.

## Consequências

- Um deployment a menos, sem credencial de administração entre Kagi e Casdoor, e o mesmo pacote no SaaS e no BYOC.
- O caminho do módulo mudou em todo o código do upstream (`github.com/casdoor/casdoor` → `github.com/kumi-blocks/kagi`). Um backport precisa reescrever esse caminho no patch antes do `git am`.
- O fork passa a exigir Go 1.27 (por causa das libs) e subiu algumas dependências menores pela seleção de versão.
- O repositório nasceu de um clone raso: o histórico começa em `v4.29.0` (um commit) e traz os commits da Kumi por cima. O upstream não está como remoto. Decidido: não trazer o histórico completo.
- `kumi/` (regras do token e das chaves) e `kagi/` (domínio) ficam separados. Decidido.
- Prova: um access token assinado pelo caminho do fork passa no verificador novo da `kumi-auth` (só ES256, `typ: at+jwt`, `iat`, `kid` opaco) lendo só o JWKS do access token; o id token e o refresh token assinados pelo fork são recusados (`object/kumi_test.go`).

## Pendências

1. **Rotação no provedor local:** o `kumi-keys` local não gira anel (só lê `v<n>.pem`). A rotação automática só existe com Vault Transit ou AWS KMS. Por isso o e2e não cobre a troca de chave.
2. **Rotação do anel do id token** pelo worker de rotação do Kagi (hoje só o anel do access token é girado pelo cert).
3. Do `03`, ainda não feitos no `kumi/`: `aud` restrita ao `resource` pedido e DPoP obrigatório nos escopos de dinheiro.
4. Charts: publicar só a porta do fork no `auth.<domínio>`; o filtro já esconde o resto. Não há nome interno para a administração do Casdoor.
5. Migrações do Kagi (goose, schema próprio) e do Casdoor (xorm) no mesmo Postgres: decidir banco ou schema de cada um no chart.
6. Configurar a `kumi-auth` dos produtos com `JWKSURL` apontando para `/.well-known/access-token-jwks`.
7. **Casdoor lê a porta só do `app.conf`:** o Beego não aceita `httpport` por variável de ambiente, ao contrário das outras chaves. O chart precisa montar o `app.conf` ou o fork precisa ler a porta da env.
8. **`client_credentials` exige `scope`:** o escopo do token é a interseção do pedido com o do app, então um pedido sem `scope` sai sem escopo. Decidir se o padrão passa a ser "todos os escopos do app".
9. **Libs:** nenhuma mudança foi necessária nesta rodada. O Testcontainers no macOS com OrbStack precisa de `DOCKER_HOST` apontando para o socket do OrbStack; vale documentar no `kumi-testkit`.
10. **Usuários e console:** o e2e não cobre o login por senha nas telas, MFA, auditoria nem o login do console (`authorization_code`), que dependem do BFF e do build do frontend.
11. **O que a `/v1` ainda não faz** (era da administração do Casdoor; grande demais para esta rodada):
    - provider de e-mail e SMS para código de verificação e MFA por e-mail ou SMS;
    - recuperar senha (`/forget`, hoje 404);
    - marca e tema das telas de login por tenant;
    - política de senha por tenant (hoje é global, `KAGI_MIN_PASSWORD_LENGTH`);
    - rotação manual e listagem das chaves;
    - ver e encerrar sessões de usuário;
    - consentimento e prompt de campos (`/consent`, `/prompt`, hoje 404);
    - apps `authorization_code` do próprio cliente, além do console.
12. **O frontend do Casdoor ainda traz as telas de administração no bundle.** Elas não funcionam, porque as `/api/*` respondem 404, e as rotas no servidor também respondem 404. Enxugar o build para só as telas de login fica pendente.
13. **Sobra de dependências:** os pacotes LDAP e RADIUS continuam compilados no binário, só não sobem. Tirá-los toca o upstream em mais lugares.

# 14. Kagi: a `/v1` que faltava e um binário sem o que não usamos

- **Status:** Aceito em 2026-12-24 (proposto em 2026-12-17, KUM-120). Implementado, menos o que está em "Pendências"
- **Data:** 2026-12-17
- **Depende de:** `03` (segurança do token), `05`, `06` (o Kagi é o fork), `09` (Kanri chama a `/v1` do Kagi), `10` (documentação de API: huma, code-first)
- **Código:** `kumi-blocks/kagi`, branch `kum-120-kagi-v1`
- **Ajustado por:** `30` (as páginas de login e o frontend saíram do Kagi; o login é uma tela do Mado), `31` (o código do Casdoor é nosso e se muda no lugar, então as regras de backport abaixo não valem mais) e `33` (o logo é um arquivo enviado, não uma URL).
- **Emenda (2026-12-22, ADR 42):** `kagi:branding:read` saiu do catálogo, porque nenhuma rota o pedia. Ler a marca pede só um token do tenant.

## Contexto

O `06` deixou o Kagi com uma API só, a `/v1`, e o resto do Casdoor respondendo 404. Na pendência 11 ficaram cinco coisas que só existiam na administração do Casdoor e que o console e os clientes precisam:

1. provedor de e-mail e SMS;
2. recuperação de senha (`/forget` responde 404);
3. marca das telas de login por tenant;
4. política de senha por tenant (hoje é global, `KAGI_MIN_PASSWORD_LENGTH`);
5. listagem e rotação manual das chaves.

As pendências 12 e 13 deixaram no artefato o que não usamos:

- o bundle do frontend traz todas as telas de administração do Casdoor (105 páginas), servidas como arquivos;
- o cliente LDAP (`go-ldap`) e o cliente RADIUS (`layeh.com/radius`) continuam compilados no binário. Os **servidores** LDAP (389) e RADIUS (1812) já não são importados pelo `main.go` desde o `06`, então os pacotes `ldap/` e `radius/` já não entram no binário.

Dois fatos do código pesam nas opções:

- **A `/v1` do Kagi ainda é design-first** (1.101 linhas de YAML à mão, módulo `kagi/api/gen/go` do oapi-codegen, `errors.yaml` + errgen, política de rota num mapa escrito à mão em `httpkit/auth.go`). O `10` decidiu huma, code-first, com snapshot commitado e erros declarados por rota.
- **As telas de login leem tudo do Casdoor:** o provedor de e-mail sai de `application.Providers` (`GetEmailProvider`), a recuperação é liberada pelo item de login "Forgot password?" do app, a marca vem do app (`logo`, `favicon`, `themeData`, `formBackgroundUrl`) e a regra de senha vem de `organization.PasswordOptions` (`CheckPasswordComplexityByOrg`, chamada pelo `set-password` das telas).

## Decisão

### 0. A `/v1` passa ao padrão do `10` antes de crescer

A `/v1` inteira migra para huma nesta rodada, e as rotas novas já nascem nela.

- `kagi/identity/httpapi`: `huma.Register` por operação, com `Security: [{bearerAuth: [<um escopo>]}]`, `x-kumi-surface` e `apierr.Declare` dos erros próprios.
- `ExportSpec()` alimenta a `RoutePolicy` do `kumi-auth` (ver o ataque abaixo), o teste de snapshot e o Swagger UI em `/v1/docs` (`apidocs`, modo `protected` por padrão, `KAGI_API_DOCS`).
- Snapshot commitado em `kagi/api/openapi/kagi.v1.yaml`, com `TestCommittedSpecIsWhatTheCodeServes` (`-update` para regravar).
- Catálogo de erros em Go (`kagi/identity/errcodes`, `errs.Define`), no lugar do `errors.yaml` e do errgen. Os códigos `KAGI-0003` a `KAGI-0005` não mudam; `KAGI-0001` e `KAGI-0002` saem do catálogo porque nenhuma rota os respondia, e o número não volta a ser usado.
- Saem o YAML à mão, o módulo aninhado `kagi/api/gen/go` (o `replace` no `go.mod` também) e o mapa `RoutePermissions`. Os payloads dos eventos `kagi.access.revoked.v1` e `kagi.key.rotated.v1` passam a ser structs Go em `contract`, com o mesmo JSON.
- **Contrato preservado:** caminhos, métodos, escopos, nomes de campo e status das 20 rotas existentes não mudam. O que muda é o detalhe do erro de validação (o huma diz o campo e a regra no `errors[]`, sempre com `KUMI-0001`). O `GET /v1/ping` passa a responder `"service":"kagi"`.

| Opção | Contra |
|---|---|
| **Migrar agora (escolhida)** | Um diff grande, mas mecânico; os testes HTTP existentes viram a rede de segurança |
| Rotas novas em huma e antigas no oapi-codegen | Duas fontes de contrato e duas políticas de rota no mesmo mux: a política do huma só conheceria metade das rotas |
| Rotas novas no YAML à mão e migrar depois | Mais 600 linhas de YAML para jogar fora |

**Atacando:**

- "O huma rejeita campo desconhecido, e o handler antigo também?" Sim, o `httpkit.DecodeBody` já recusava.
- "O `GET /v1/scopes` exige só token, sem escopo. O `NewRoutePolicyFromOpenAPI` aceita isso?" Não: ele exige exatamente um escopo por operação. Por isso o Kagi monta a política a partir do mesmo documento do huma, em processo. Operação com um escopo vira permissão. Operação com `Security: [{bearerAuth: []}]` vira "só autenticado", junto com o `/v1/` de 404. Depois chama `auth.NewRoutePolicy`. A fonte continua sendo o código, e a `kumi-auth` não muda (outras sessões mexem nas libs).

### 1. Provedor de e-mail e SMS

**Escolhido: o provedor é um `Provider` do Casdoor, gravado e lido só pela `/v1`, e ligado ao app do console do tenant.**

| Rota | Escopo |
|---|---|
| `GET`, `PUT`, `DELETE /v1/messaging/email` | `kagi:messaging:read` / `kagi:messaging:write` |
| `POST /v1/messaging/email/test` (`{to}`) | `kagi:messaging:write` |
| `GET`, `PUT`, `DELETE /v1/messaging/sms` | `kagi:messaging:read` / `kagi:messaging:write` |
| `POST /v1/messaging/sms/test` (`{to}`) | `kagi:messaging:write` |

- **E-mail:** só SMTP (tipo `Default` do Casdoor): `host`, `port`, `username`, `password` (só escrita, nunca volta), `from_address`, `from_name`, `tls` (`starttls` ou `tls`). Não há `none`: o `starttls` sobe a conexão quando o servidor oferece, e o Casdoor não tem modo que proíba TLS.
- **SMS:** só gateway HTTP (`Custom HTTP SMS`): `endpoint`, `method`, `content_type`, `message_template` (com `%s` onde vai o código), `body_template` opcional (com `{phoneNumber}`, `{phoneNumberNoPlus}`, `{code}` e `{content}`), `auth_header_name` e `auth_header_value`. O valor do cabeçalho é só escrita: nunca volta, e o `kumi_secrets.go` o sela no banco como os outros segredos. Um cabeçalho só, porque a coluna `http_headers` do upstream tem 500 caracteres e o valor selado ocupa mais que o claro. Serve um gateway self-hosted. Nenhum SDK de SaaS (Twilio, Aliyun…) fica exposto, mesmo compilado no binário.
- Um provedor por canal por tenant. Nome no Casdoor `<tid>-msg-email` e `<tid>-msg-sms`, dono `admin`, como os IdPs (`<tid>-idp-<nome>`). O app do console ganha o item com regra `All`, e o `applyApp` preserva os itens `-msg-` quando reescreve os IdPs.
- O segredo passa pelos processadores do xorm do `06` (`kumi_secrets.go`): fica selado no banco.
- O `test` manda uma mensagem fixa pelo mesmo caminho das telas (`object.SendEmail` e `object.SendSms`). Responde 204, ou 502 com o erro do servidor (`KAGI-0008`).

**Rede privada (SSRF):** um tenant que escolhe o host do SMTP pode apontar para a rede interna. Regra:

- `KAGI_MESSAGING_PRIVATE_HOSTS=false` (padrão): o `PUT` recusa host ou endpoint que resolve para endereço privado, de loopback ou link-local (`KUMI-0001`), e o envio usa o cliente "só internet" do Casdoor. O envio também confere, porque o DNS pode mudar depois do `PUT`.
- `true`: liberado. É o caso do BYOC, com o SMTP na rede do cliente, e dos testes com Mailpit.
- No fork: um patch de uma linha em `object/provider_tenant.go` (`isTenantProvider` também devolve `true` para um provedor `-msg-` quando a env está `false`). O resto está em `object/kumi_messaging.go`.

| Opção | Contra |
|---|---|
| **`Provider` do Casdoor pela `/v1` (escolhida)** | Herdamos o código de envio do upstream, inclusive tipos que não expomos |
| Porta própria de mensagens no Kagi, com tabela própria, e patch no `send-verification-code` para chamá-la | Patch no meio do fluxo de verificação do upstream, que muda a cada versão; dois lugares para o código de envio |
| SMTP só da instalação (env), sem configuração por tenant | O BYOC resolveria, mas no SaaS todo tenant mandaria e-mail com o nosso remetente; não atende o card |

**Atacando:** "por que não deixar todo tipo de provedor do Casdoor?" Cada tipo é um SaaS com conta (contra a regra de dependências), e cada um é mais superfície para validar. Quem precisar de um SaaS põe um gateway HTTP na frente. "MFA por e-mail ou SMS?" Não nesta rodada: o MFA continua TOTP obrigatório (`06`), e SMS como segundo fator é fraco (troca de chip). O provedor serve recuperação de senha e códigos de verificação.

### 2. Recuperação de senha

**Escolhido: o fluxo de "esqueci a senha" das telas do Casdoor, ligado por tenant pela `/v1`.**

- `GET`, `PUT /v1/password-recovery` com `{enabled}`, escopos `kagi:policies:read` / `kagi:policies:write`.
- O canal não é escolhido na `/v1`: a tela manda o código por e-mail ou por SMS conforme o que o usuário digitou, pelo provedor do tenant daquele canal.
- Ligar exige pelo menos um provedor (e-mail ou SMS): sem nenhum, 409 `KAGI-0006` (`recovery_without_provider`). Apagar o último provedor com a recuperação ligada também responde 409.
- Por baixo: o app do console grava os `SigninItems` explicitamente, com "Forgot password?" visível ou não. É o portão que o próprio `send-verification-code` do upstream confere para `method=forget`.
- **Achado:** sem `SigninItems` gravados, o Casdoor assume "Forgot password?" visível, e o `AddApplication` grava esses itens padrão em todo app novo, inclusive nos apps M2M. Hoje o envio de código de recuperação já passaria se houvesse provedor. Com esta decisão, todo app que o Kagi cria (console e M2M) nasce com o item escondido, a recuperação nasce desligada, e o estado lido pela `/v1` e pelo filtro é o do app do console (`<tid>-console`).
- O filtro de superfície (`routers/kumi.go`) abre `/forget`, `/forget/*` e `/api/get-email-and-phone`. O `get-email-and-phone` só responde quando a recuperação do tenant (`organization` da query) está ligada; senão, 404. Isso limita a enumeração de usuários aos tenants que ligaram a recuperação.
- O troco de senha usa o `set-password` com código, já liberado, e passa pela política de senha do tenant (seção 4).

| Opção | Contra |
|---|---|
| **Fluxo do Casdoor, ligado pela `/v1` (escolhida)** | As páginas e as quatro rotas de `/api/*` são do upstream; abrimos mais superfície pública |
| Fluxo próprio do Kagi em `/v1` sem token | Quebra a regra "toda operação da `/v1` tem um escopo"; reimplementa código, limite de tentativas e captcha que o Casdoor já tem |
| Só reset pelo admin (`POST /v1/users/{id}/...`) | Não é recuperação: o usuário depende de um admin acordado |

**Atacando:** "o `get-email-and-phone` revela se o usuário existe." Revela, e já revelava no upstream; aqui só para tenant que ligou a recuperação, e mascarado. Fechar de vez exige patch no controller do upstream, que fica como pendência.

### 3. Marca das telas de login

**Escolhido: um conjunto fechado de campos, gravado no app do console do tenant.**

- `GET`, `PUT /v1/branding` com `display_name`, `logo_url`, `logo_dark_url`, `favicon_url`, `background_url` e `primary_color` (`#rrggbb`), escopos `kagi:branding:read` / `kagi:branding:write`.
- URLs só `https`, até 200 caracteres (o tamanho da coluna do Casdoor).
- Grava no app do console (`logo`, `logoDark`, `favicon`, `formBackgroundUrl`, `title`, `themeData` com `isEnabled`), que é o que a tela de login lê. Não há segunda cópia na organização.

| Opção | Contra |
|---|---|
| **Campos fechados (escolhida)** | Menos personalização que a administração do Casdoor |
| Expor `formCss`, `signinHtml`, `headerHtml`, `footerHtml` | XSS armazenado na origem do login, que também serve a `/v1` e o OAuth: um admin de tenant roubaria a sessão de quem faz login |
| Upload de imagem para o Kagi | Exige provedor de storage; URL resolve o caso de hoje |

**Atacando:** "uma URL externa vaza o IP de quem abre o login para o host do tenant." Vaza para o tenant, que é o dono daquela tela; aceito. "E se o tenant tiver mais de um app de login?" Hoje só existe o do console (pendência 11 do `06`). Quando houver apps `authorization_code` do cliente, a marca passa a valer para todos os apps de login do tenant, e o contrato não muda.

### 4. Política de senha por tenant

**Escolhido: a política mora em `organization.PasswordOptions`, com uma opção nossa para o tamanho mínimo, e uma checagem só para a `/v1` e as telas.**

- `GET`, `PUT /v1/password-policy` com `min_length`, `require_mixed_case_and_digit`, `require_special`, `forbid_repeated_characters` e `max_age_days`, escopos `kagi:policies:read` / `kagi:policies:write`.
- `min_length` vai de `KAGI_MIN_PASSWORD_LENGTH` (o piso da instalação, padrão 12) a 128. O tenant sobe o piso, nunca desce.
- Mapeamento: `Aa123`, `SpecialChar` e `NoRepeat` são opções nativas do Casdoor; o tamanho vira `KumiMinLength:<n>`, que o upstream ignora; `max_age_days` é o `PasswordExpireDays` nativo.
- No fork: o `CheckPasswordComplexityByOrg` ganha uma chamada a `checkKumiPasswordPolicy` (`object/kumi_password.go`). O `CreateUser` da `/v1` passa a chamar a mesma função pelo adaptador, então a regra da API e a das telas são a mesma.
- O `EnsureOrganization` grava a política inicial só ao criar a organização. Hoje ele reescreve `PasswordOptions` com `AtLeast8` em toda reconciliação, o que apagaria a política do tenant.

| Opção | Contra |
|---|---|
| **`PasswordOptions` + opção `KumiMinLength` (escolhida)** | Um patch de uma linha no upstream; a coluna tem 100 caracteres (a política inteira usa menos de 60) |
| Só as opções nativas | O mínimo para no 8; a Kumi exige 12 desde o ADR-0031 |
| Política na tabela do Kagi, com as telas chamando o Kagi | Patch maior no upstream e uma ida a outro pacote no meio do `set-password` |

**Atacando:** "uma senha criada antes de subir o mínimo continua valendo." Continua; a política vale na próxima troca. Quem precisa forçar usa `max_age_days`. "Bloquear senha vazada?" O Casdoor tem plugins de checagem (`PasswordCheckPlugins`), que dependem de serviço externo; fica fora.

### 5. Gestão de chaves

**Escolhido: só o tenant de plataforma, só leitura e pedido de rotação.**

- `GET /v1/keys` (`kagi:keys:read`): as versões do anel do access token, com `kid`, `status` (`signing`, `previous`, `pending`, `retired`), `published_at` e `activated_at`. Lido do `kumi-keys` (`ListVersions`), do cert e da tabela `signing_keys`.
- `POST /v1/keys/rotate` (`kagi:keys:write`): pede ao `kumi-keys` uma versão nova **agora** e responde 202 com o `kid` novo. Quem publica e ativa continua sendo o worker de rotação, com o atraso de ativação (`06`): pular o atraso derrubaria quem ainda não tem a chave no cache do JWKS. Com o provedor local, que não gira anel, responde 409 `KAGI-0007` (`key_provider_cannot_rotate`).
- As chaves são da instalação, não do tenant. Por isso só o tenant de plataforma: um token de outro tenant, mesmo com o escopo, recebe 403 `KUMI-0004`. Os dois escopos entram no perfil `platform-operator`.
- Auditoria: `signing_key.rotation_requested`.

| Opção | Contra |
|---|---|
| **Listar e pedir rotação (escolhida)** | Não cobre a chave comprometida |
| Ativar na hora | Tokens assinados pela chave nova seriam recusados por quem ainda tem o JWKS antigo em cache |
| Revogar uma versão (comprometimento) | Exige tirar a versão do JWKS e derrubar todos os tokens dela; precisa de desenho próprio com o `03` (pendência) |

### 6. O que sai do binário

**Interface administrativa do Casdoor: um build próprio do frontend, sem tocar nos arquivos do upstream.**

- `web/vite.kumi.config.ts` estende o `vite.config` do upstream e troca o módulo `./App` por `web/src/kumi/KumiApp.tsx`, que só declara as rotas das telas de login liberadas no filtro: `/login`, `/login/*`, `/callback`, `/captcha`, `/mfa/setup`, `/update-password`, `/result`, `/forget`.
- As páginas são `React.lazy`; sem o `App.tsx`, o Vite não gera os chunks da administração.
- O Dockerfile usa `yarn build --config vite.kumi.config.ts`.
- **Sincronia com o upstream:** quando o upstream mexe numa tela de login, ela entra sozinha (o `KumiApp` importa a mesma página). Uma rota de login nova no upstream precisa entrar no `KumiApp` e no filtro: é uma decisão consciente, não um esquecimento, porque nada novo fica público sem passar pelo filtro.

| Opção | Contra |
|---|---|
| **Config e entrada próprias do Vite (escolhida)** | Duas listas de rotas de login (filtro e `KumiApp`) para manter juntas |
| Apagar as páginas de administração de `web/src` | Mais de cem arquivos apagados: todo backport de frontend vira conflito |
| Manter o bundle e confiar no 404 | O código da administração continua distribuído na imagem |

**LDAP e RADIUS: build tag `kumi`.**

- Recebem `//go:build !kumi` os arquivos que usam os clientes: `object/ldap_conn.go`, `object/ldap_autosync.go`, `object/syncer_activedirectory.go`, `object/mfa_radius.go` e `controllers/ldap.go`.
- Duas funções saem de arquivos maiores do upstream para arquivos novos com a mesma tag:
  - `CheckLdapUserPassword` (`check.go` → `check_ldap.go`);
  - `dialPamLdap` e `rotateLdapPassword` (`privileged_rotation.go` → `privileged_rotation_ldap.go`).
- Com `-tags kumi` entram no lugar `object/kumi_without_ldap_radius.go` e `controllers/kumi_without_ldap.go`, que recusam: os handlers de LDAP do router respondem 404, a sincronização automática não sobe e o MFA RADIUS não existe.
- `go list -deps -tags kumi .` não lista nenhum pacote de LDAP nem de RADIUS. Um teste em `kumi/` confere isso.
- O `main` tem um arquivo `//go:build !kumi` que não compila. Sem a tag não sai binário, então ninguém publica por engano um Kagi com LDAP. O `build.sh`, o Dockerfile e o e2e passam `-tags kumi`.
- Os pacotes `ldap/` e `radius/` (servidores) continuam no repositório e fora do binário, como já estavam.

| Opção | Contra |
|---|---|
| **Build tag (escolhida)** | Cinco arquivos do upstream com uma linha a mais no topo e dois com uma função a menos |
| Apagar os arquivos | Conflito de "modificado contra apagado" em todo backport desses arquivos, e o build padrão quebra |
| `replace` do `go-ldap` por um módulo vazio | Precisaria espelhar a API inteira da lib; frágil |
| Manter compilado (status quo) | Não atende o card |

**Atacando:** "por que não tirar também o SAML, o CAS, o SCIM, os pagamentos?" Estão fora do card, e cada um toca o upstream em mais lugares. O filtro já os deixa inalcançáveis. A tag `kumi` é o lugar para tirá-los depois, um de cada vez.

### Escopos novos

No catálogo do Kagi: `kagi:messaging:read|write`, `kagi:branding:read|write`, `kagi:policies:read|write` e `kagi:keys:read|write`.

| Perfil | Escopos novos |
|---|---|
| `tenant-admin` | `messaging`, `branding` e `policies` (leitura e escrita) |
| `platform-operator` | `keys` (leitura e escrita) |

O `ReconcileProfiles` da subida já recalcula os usuários com perfil. Os apps M2M guardam escopos, não perfil: um app de admin criado antes desta versão não ganha os escopos novos sozinho, e o operador os acrescenta com `PUT /v1/apps/{app_id}/scopes`. Como ainda não há cliente em produção, não há migração.

### Isolamento por tenant

Nenhuma rota nova recebe tenant no caminho. O tenant é o `tid` do token, e o adaptador só lê e grava objetos com o prefixo do tenant (`<tid>-msg-*`, `<tid>-console`) e a organização `<tid>`. Cada rota tem um teste em que o tenant B tenta ler ou mudar o que o tenant A configurou e só vê o próprio estado. As chaves são da plataforma, e o teste delas é o 403 para outro tenant.

### Contrato com o Kanri

Não muda. O `PUT /v1/tenants/{tenant_id}` do `09` não existe no Kagi ainda e não é escopo deste card. Quando entrar, já nasce em huma.

## Consequências

- A `/v1` do Kagi segue o `10`: contrato gerado do código, erros declarados por rota e Swagger UI em `/v1/docs`.
- Divergência do upstream nesta rodada:
  - 1 linha em `object/provider_tenant.go`;
  - 1 linha em `object/check.go` (chamada da política) e a função LDAP movida;
  - a função LDAP movida de `object/privileged_rotation.go`;
  - 1 linha de build tag em cinco arquivos.
  
  O resto é arquivo novo (`object/kumi_*.go`, `controllers/kumi_*.go`, `web/src/kumi/`, `web/vite.kumi.config.ts`).
- **Backport:** um patch do upstream em `CheckLdapUserPassword`, `dialPamLdap` ou `rotateLdapPassword` não aplica no arquivo antigo. Ele é reaplicado no arquivo novo (`*_ldap.go`). Um patch nos cinco arquivos com tag só conflita se mexer na primeira linha (cabeçalho de licença).
- O build exige `-tags kumi`. `go build .` sem tag falha de propósito.
- A recuperação de senha nasce desligada em todo tenant, inclusive nos que já existem (o `EnsureOrganization` grava os `SigninItems` do console na próxima reconciliação).

## Pendências

1. Revogar uma versão de chave comprometida (desenho com o `03`).
2. Rotação manual do anel do id token (continua a pendência 2 do `06`).
3. ~~Fechar a enumeração do `get-email-and-phone`.~~ A rota não é mais servida.
4. MFA por e-mail ou SMS, se o produto quiser oferecer além do TOTP.
5. ~~Tirar SAML, CAS, SCIM e pagamentos do binário.~~ O código foi removido, junto com LDAP e RADIUS.
6. ~~Teste de ponta a ponta das telas.~~ As telas são do Mado, e o e2e dele cobre o login.

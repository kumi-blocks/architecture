# 30: Login no console pela API do Kagi: uma URL, tela própria e tenant descoberto pelo email

- **Status:** Aceito em 2026-12-18 (KUM-129), com as respostas no fim
- **Data:** 2026-12-18
- **Base:** ADRs 03 (D8), 14, 16 (D2 a D4), 19, 24, 27, 28 e 29; o estudo da plataforma da Lerian (Access Manager: login único, MFA de login, comportamento de tenant na Lerian Cloud, opções de login do Console; referência de `POST /v1/login/oauth/access_token`, `POST /v1/sso/discover`, `/v1/login/mfa/*`, refresh, logout e SSO); a decisão do dono do produto de 2026-12-18.
- **Substitui:** `28` inteira (apelido do tenant, `/t/<apelido>` e "encontre sua organização").
- **Ajusta:** `24` seções 2, 4, 6, 7, 9, 11, 13.5 e 14; `19` (as páginas hospedadas do Kagi deixam de ser o login do console); `29` (email obrigatório para quem entra no console; o convite leva a URL do console, sem `/t/<id>`).
- **Emenda (2026-12-22, ADR 42):** o primeiro admin de um tenant entra por um convite por email (`POST /v1/tenants/{tenant_id}/invitations`), sem senha temporária. Onde o texto abaixo fala do convite da plataforma ou de `onboarding/people`, vale esta emenda.
- **Corrige:** a força "venda isolada" das ADRs 28 e 29. O Kagi, o Kanri e o Mado são serviços de plataforma; só os produtos financeiros (Kura, Nagare, ...) são vendidos à parte. O Kagi não precisa de login próprio para quem não usa o console.

## Contexto

### A decisão que já foi tomada

O dono do produto decidiu, olhando o Console da Lerian:

1. O console tem **uma URL para todos** e **a própria tela de login**, com a identidade da Kumi.
2. A pessoa digita o email. O console pergunta ao Kagi **como esse email entra** (senha, SSO, passkey). A resposta **nunca revela o tenant** e **falha aberta**: um email desconhecido recebe a mesma resposta de quem entra com senha.
3. A pessoa digita a senha. O BFF entra pela **API de autenticação do Kagi**, e **o Kagi resolve o tenant pelo email**, do lado dele.
4. O desafio de MFA e o cadastro do MFA também passam pela API.
5. Não há tenant na URL nem apelido por tenant. A ADR 28 sai.

Este documento não reabre essa escolha. Ele decide **como** fazê-la no Kagi e no Mado que existem.

### O que a Lerian faz (estudo, pasta 07)

- O Console tem a tela de login. `POST /v1/sso/discover` recebe só o email, responde `passwordEnabled`, `passkeyEnabled` e o `provider` de SSO, **nunca o tenant**, e falha aberta (email sem tenant responde como senha).
- `POST /v1/login/oauth/access_token` com `grantType=password` (o tenant vem do usuário, nunca do chamador). Com MFA, a resposta é `mfaRequired` com um `mfaToken` curto; sem fator cadastrado e com MFA exigido, `401 AUT-0019` com um `mfaToken` só de cadastro e `availableMethods`.
- `POST /v1/login/mfa/verify` (código ou código de recuperação → tokens), `/setup` (TOTP: `secret` e URL `otpauth`, e um código de recuperação) e `/confirm` (confirma e continua o login com o mesmo token).
- `POST /v1/login/oauth/refresh_token`, `POST /v1/logout` com `id_token_hint`.
- SSO: `GET /v1/sso/start` com email, provedor e `code_challenge` S256; o IdP volta ao callback **do Console** (`/signin/sso/callback`); o Console troca código, `state` e verificador (`grantType=sso_code`). O Auth confere se o email devolvido pelo IdP é do mesmo tenant que começou.
- O tenant é uma organização do Caradhras (fork do Casdoor, a mesma base do Kagi). A resolução por SSO usa `domain`/`domainHome` da organização. Sobre o mesmo email em vários tenants o estudo diz só que "a pessoa entra no tenant padrão dela; sem padrão, o Auth escolhe um".
- O Console tem `TRUSTED_PROXIES` (de onde ler o IP do chamador) e `ALLOWED_ORIGINS` (escritas só dessas origens).

### O que existe hoje (lido no código, branch `kum-129-mado`)

**Kagi (`kagi`, com as fases 1 e 2 das ADRs 26 a 29)**
- **Concessões.** `kumi/claims.go` (`allowedGrantTypes`) aceita só `authorization_code`, `client_credentials` e `refresh_token`. O grant `password` do Casdoor existe em `object/token_oauth.go` (`GetPasswordToken`), mas é recusado.
- **Login do Casdoor.** `controllers/auth.go` (`Login`) é uma API de navegador: guarda o passo do MFA na sessão do Casdoor (`setMfaUserSession`, cookie), responde `NextMfa` ou `RequiredMfa`, e só depois do MFA chega a `HandleLoggedIn`, que trata `NeedUpdatePassword` (`RequiredUpdatePassword`) e, no fluxo de código, chama `object.GetOAuthCode(..., resource, ..., amr...)`. O cadastro do TOTP (`controllers/mfa.go`, `MfaSetupInitiate`/`Verify`/`Enable`) recebe o `secret` **de volta do cliente**.
- **`amr`.** `controllers/kumi_auth_methods.go` monta `pwd`/`fed` e `otp`/`mfa` (ADR 16, D4) e o grava no código; o refresh mantém (`readKumiTokenAuthMethods`).
- **Emissão.** `GetOAuthToken` valida `client_assertion` (`ValidateClientAssertion`, `private_key_jwt`), confere `resource` (`checkKumiResource`), a prova DPoP antes do grant, prende o token à chave (`bindTokenToDPoPKey`) e recusa o token sem DPoP ou sem escopo do recurso (`checkKumiIssuedToken`). Tudo isso vale para a troca de código e para o refresh.
- **Enumeração e senha temporária.** `object/kumi_signin.go`: usuário inexistente responde como senha errada, no mesmo tempo (`answerUnknownSigninUser`, ADR 28); senha temporária vencida (`temporary-password-expired`) só depois da senha certa (ADR 29).
- **Limites.** `object/password_security.go` (`CheckCredentialStuffing`) bloqueia por `organização/IP`, em memória da réplica. O IP vem de `util.GetClientIpFromRequest`, que **confia em `X-Forwarded-For` de qualquer IP privado ou de loopback quando `trustedProxies` está vazio** (`util/request.go`, `isTrustedProxy`). Não há limitador na `/v1`; a `kumi-ratelimit` é por `tid:produto` e o Kagi não a usa.
- **`/v1`.** Toda rota passa pela `kumi-auth` com bearer token (`identity/httpapi/router.go`). Não existe rota de `/v1` sem token.
- **Pessoas.** `object/user.go`: `Email` tem índice **não único**, comum a todas as organizações. O mesmo email pode existir em vários tenants. `POST /v1/users` e `POST /v1/tenants/{id}/onboarding/people` aceitam email opcional (`omitempty`).
- **Console por tenant.** App `<tid>.console` com o `tid` estático do app, `private_key_jwt` confiando em `KAGI_CONSOLE_JWKS_URI` e reconciliado na subida (ADR 29, C). As redirect URIs vêm de `KAGI_CONSOLE_REDIRECT_URIS`.
- **Superfície.** `routers/kumi.go` libera ao navegador as páginas de login (`/login/<tid>`, `/mfa/setup`, `/update-password`, `/forget`) e as `/api/*` que elas chamam (`/api/login`, `/api/mfa/setup/*`, `/api/set-password`, ...).
- **SSO.** Já existe IdP OIDC por tenant (`identity/command/providers.go`), ligado ao app de console e usado pelas páginas hospedadas.

**Mado (`mado`, fase 1 das ADRs 26 a 29; o lado do Mado da fase 2 ainda não está no branch)**
- `internal/console/command/login.go`: `StartLogin` grava `pending_logins` (PKCE, `nonce`, tenant) e manda ao authorize do Kagi com `client_id=<tid>.console`; `FinishLogin` troca o código com `client_assertion` e prova DPoP de uma chave nova da sessão, confere o id token e cria a sessão.
- `adapters/kagi/client.go`: `BuildAuthorizeURL` (`prompt=login` no step-up), `ExchangeCode`, `RefreshToken` com `resource`, `RevokeToken`, `BuildLogoutURL`, `addClientAssertion`.
- `httpapi/routes.go`: `GET /bff/login`, `GET /bff/callback`, `GET /bff/jwks`. SPA: `/` (landing com o ID do tenant e o último lembrado) e tudo abaixo de `/t/$tenant`.
- e2e (`tests/integration`): compila o `kagi/web`, abre a tela do Kagi (`signInToKagi`, `setUpMFA`, `passMFA`) e faz o step-up nela.

### Forças

1. **Tenant nunca vem do chamador**, nem aparece antes da autenticação completa. É o que a Lerian faz e o que a ADR 19 já defendia (sem seletor de tenant).
2. **O token não muda.** `tid`, `aud` por `resource`, DPoP, `amr` e a rotação do refresh (ADRs 03, 16, 24) são os mesmos; produto nenhum percebe a troca.
3. **O BFF continua sem expor token ao navegador** (ADR 05, item 8; ADR 24).
4. **A senha passa a cruzar o BFF.** O BFF é primeira parte e confidencial, mas é uma superfície nova.
5. **Um IP só.** Do ponto de vista do Kagi, todo login vem do BFF. Limite por IP e auditoria precisam do IP de quem está no navegador.
6. **Reaproveitar o fork.** O Kagi já verifica senha, MFA, recuperação, senha temporária e emite tokens; o que falta é a forma de API, não a regra.
7. **Convenções** (ler 2 ou 3 irmãos antes de escrever): Kagi com casos de uso em `identity/command`, portas em `domain`, operações em `identity/httpapi` com `operation{id, scope, surface, errors}`; Mado com portas em `internal/console/domain/ports.go`, adaptador em `adapters/kagi` e endpoints próprios só em `/bff/*`.

---

## Ponto 1: a API de autenticação do Kagi

### Opção 1A: o BFF dirige o `/api/login` do Casdoor como se fosse um navegador

| Dimensão | Avaliação |
|---|---|
| Complexidade | Baixa no Kagi, alta no Mado |
| Custo | O BFF guarda um cookie de sessão do Casdoor por login em andamento; o passo do MFA fica na sessão do Casdoor de uma réplica |
| Escalabilidade | Ruim: o estado do login fica na sessão do Casdoor |
| Familiaridade | Alta |

**Prós:** quase nada novo no Kagi. **Contras:** o `/api/login` precisa do nome do app e da organização, ou seja, do tenant antes da senha (força 1); o segredo do TOTP vai e volta pelo cliente; o captcha e o limite por IP enxergam o BFF; respostas no formato do Casdoor (`status`, `data`, `data2`) viram contrato do Mado. **Descartada.**

### Opção 1B: ligar o grant `password` do OAuth no Kagi

| Dimensão | Avaliação |
|---|---|
| Complexidade | Baixa |
| Custo | O grant precisa do `client_id` do tenant; não há como dizer "MFA pendente" no OAuth padrão |
| Escalabilidade | Boa |
| Familiaridade | Média |

**Contras:** o grant `password` está fora do OAuth 2.1 e o Kagi o recusa de propósito; não há passo de MFA, de cadastro de MFA nem de troca de senha; exige o tenant (`client_id=<tid>.console`) antes de saber quem é a pessoa. A Lerian só o usa porque pôs extensões em volta (`mfaRequired`, `AUT-0019`). **Descartada.**

### Opção 1C (recomendada): API de login de primeira parte na `/v1` do Kagi, que termina num código de autorização

Operações novas em `/v1/sign-in/*`, chamadas **só pelo BFF**, autenticado como cliente de console da plataforma (ponto 3). O login anda por um **fluxo** guardado no Kagi; cada passo responde o próximo. O último passo não emite tokens: devolve um **código de autorização de uso único** do app `<tid>.console`, preso ao PKCE do BFF, que o BFF troca no endpoint de token que já existe. Assim há **um caminho só de emissão** (DPoP, `resource`, `amr`, `private_key_jwt`, recusa sem escopo, rotação do refresh).

| Dimensão | Avaliação |
|---|---|
| Complexidade | Média: um fluxo, sete operações, um autenticador de cliente |
| Custo | L no Kagi; a regra (senha, MFA, temporária, recuperação) é a do fork, chamada pelo pacote `object` |
| Escalabilidade | Boa: o fluxo fica no Postgres do Kagi, qualquer réplica continua |
| Familiaridade | Alta: mesmo estilo de `/v1` (huma) e mesma emissão |

**Prós:** o tenant só aparece depois da autenticação completa; o segredo do TOTP fica no servidor; o IP do usuário chega assinado (ponto 4); o contrato é nosso e entra no OpenAPI do Kagi; a emissão não muda.
**Contras:** uma superfície nova sem bearer token na `/v1`; um estado de fluxo a manter.

### Opção 1D: API que emite os tokens direto, como a Lerian

**Contra:** duplicaria a emissão (prova DPoP, `cnf.jkt`, `resource`, `amr`, a checagem de escopo e a família do refresh) num segundo caminho, que teria de ser mantido igual ao primeiro a cada mudança do fork. O código interno custa uma chamada a mais entre servidores e nada mais. **Descartada.**

### Decisão 1: 1C

**O fluxo.** Tabela `sign_in_flows` no Postgres do Kagi, sem RLS (o tenant ainda não é conhecido no começo), como o `outbox`; escrita só pelos casos de uso.

```sql
CREATE TABLE sign_in_flows (
    id_hash          bytea       PRIMARY KEY,        -- SHA-256 do flow_token (256 bits aleatórios)
    stage            text        NOT NULL CHECK (stage IN ('mfa', 'mfa_setup', 'password_change', 'sso')),
    tenant_id        uuid,                           -- conhecido depois da senha
    user_id          uuid,
    first_factor     text        NOT NULL,           -- pwd | fed
    code_challenge   text        NOT NULL,           -- S256 do BFF
    nonce            text        NOT NULL,
    pending_secret   bytea,                          -- TOTP em cadastro, selado pela porta de chaves do Kagi
    client_ip        inet        NOT NULL,
    attempts         int         NOT NULL DEFAULT 0,
    expires_at       timestamptz NOT NULL            -- criado + 5 min, sem renovação
);
```

O `flow_token` é o `mfaToken` da Lerian, com dois limites a mais: vale para **um** fluxo do cliente de console que o abriu e **não sai do BFF** (ponto 4).

**Operações** (tag `Sign-in`, autenticação do cliente de console no lugar do bearer; nenhuma aparece para o navegador):

| Operação | Método e caminho | Entrada | Saída | Reaproveita |
|---|---|---|---|---|
| `discoverSignIn` | `POST /v1/sign-in/discover` | `email` | `{password: true, sso: null \| {id, display_name}, passkey: false}` | nada; falha aberta |
| `signInWithPassword` | `POST /v1/sign-in/password` | `email`, `password`, `code_challenge`, `nonce` | `next` = `mfa` \| `mfa_setup` \| `password_change`, `flow_token`, `methods`; ou erro único | `CheckUserPassword`, `answerUnknownSigninUser`, `checkKumiTemporaryPassword`, bloqueio por usuário |
| `changeSignInPassword` | `POST /v1/sign-in/password-change` | `flow_token`, `new_password` | próximo passo | o fluxo do `NeedUpdatePassword`, `CheckPassword`, `CompleteKumiTemporaryPassword` |
| `startMfaSetup` | `POST /v1/sign-in/mfa/setup` | `flow_token`, `type=app` | `secret`, `otpauth_url` | `GetMfaUtil(...).Initiate`; o segredo fica em `pending_secret` |
| `confirmMfaSetup` | `POST /v1/sign-in/mfa/confirm` | `flow_token`, `passcode` | `recovery_codes` (uma vez) e `code` | `SetupVerify` e `Enable` com o segredo do servidor |
| `verifySignInMfa` | `POST /v1/sign-in/mfa/verify` | `flow_token`, `passcode` \| `recovery_code` | `code`, `client_id` | `VerifyMfaWithLimit`, `MfaRecover`, `markKumiSecondFactor` |
| `startSsoSignIn` | `POST /v1/sign-in/sso/start` | `email`, `provider`, `code_challenge`, `nonce` | `authorize_url` do IdP | `idp` do fork; **fase C** |
| `finishSsoSignIn` | `POST /v1/sign-in/sso/finish` | `state`, `code` do IdP | `next` = `mfa` \| `mfa_setup`, `flow_token` | vínculo de usuário do fork; **fase C** |
| `requestPasswordReset` | `POST /v1/sign-in/password-reset` | `email` | sempre `202` | recuperação do fork (ADR 14 §2); **fase B** |
| `confirmPasswordReset` | `POST /v1/sign-in/password-reset/confirm` | `reset_token`, `new_password` | `204` | idem; **fase B** |

Regras:

- **Ordem depois da senha:** troca da senha temporária, depois cadastro do MFA, depois verificação. O Casdoor faz o contrário (MFA, depois troca). Com a senha primeiro, quem soube da senha temporária (o operador, ADR 29) não cadastra o próprio autenticador sem antes perder a senha que conhecia.
- **MFA exigido de todos** (`MFARequired` da organização, ADR 16): sem fator cadastrado, `next=mfa_setup`; nunca sai código sem `mfa` no `amr`. Só TOTP nesta rodada (`methods: ["app"]`); email entra quando houver canal.
- **Sem "lembrar MFA".** Não há cookie do Kagi no navegador, e o console não o recria: todo login pede o segundo fator. Toda sessão do console nasce com `mfa` (ver ponto 1, step-up).
- **O código** é o do `object.GetOAuthCode` de hoje: app `<tid>.console`, `redirect_uri` fixa (a única de `KAGI_CONSOLE_REDIRECT_URIS`), `scope=openid profile`, `nonce` e `code_challenge` do BFF, `amr` do fluxo (`pwd otp mfa` ou `fed otp mfa`). Vale 60 s e uma vez. A resposta traz `client_id` para o BFF saber com que cliente trocar; é o primeiro momento em que o tenant aparece, e só para quem passou pelos dois fatores.
- **Erros** no `problem+json` da `/v1`, com códigos novos `KAGI-00xx`: `sign_in_failed` (senha errada, pessoa inexistente, email ambíguo, pessoa desativada: **uma** mensagem), `temporary_password_expired` (só depois da senha certa), `sign_in_locked` (ponto 4), `mfa_failed`, `flow_expired`, `tenant_unavailable` (tenant suspenso ou encerrado, só depois da senha certa).
- **Reaproveitado sem mudança:** refresh (`/api/login/oauth/access_token`, `grant_type=refresh_token` com `resource` e DPoP), revogação (`/api/login/oauth/revoke`), JWKS, id token e `amr` no refresh.
- **Sai de uso pelo console:** a sessão do Casdoor, `RequiredMfa`/`NextMfa`, o `end_session` com `post_logout_redirect_uri`.

**Logout.** Sem sessão do Kagi no navegador, sair é revogar: o BFF revoga o refresh (`/api/login/oauth/revoke`) e apaga a sessão com os access tokens por produto, que de qualquer forma vencem em até 5 min (ADR 03). Não há redirecionamento ao Kagi. Com SSO (fase C), não há logout no IdP do cliente, como na Lerian.

**Step-up (ADR 24, seção 7).** Hoje o step-up existe para a sessão que entrou com MFA lembrado. Sem lembrar MFA, toda sessão tem `mfa` no `amr`, e o step-up deixa de acontecer no uso normal.

| Opção | Contra | Veredito |
|---|---|---|
| **Manter o `MADO-0001` como rede de segurança: se ocorrer (sessão antiga, token sem `mfa`), a SPA guarda o rascunho, o BFF encerra a sessão e a pessoa entra de novo pela tela do console, com o email já preenchido** | Pede senha de novo, não só o código | **Escolhida** |
| Operação `POST /v1/sign-in/step-up` com `id_token_hint` da sessão, só o segundo fator | Mais uma operação e um caminho que começa com credencial de sessão; só se paga se o "lembrar dispositivo" voltar | Fica desenhada para quando houver "lembrar" (pergunta 2) |
| `prompt=login` no authorize | O authorize do navegador sai do console | Descartada |

A lista "antes de enviar" do BFF (`MoneyPermissions` e `kanri:tenants:lifecycle`) e a tradução do RFC 9470 continuam como estão; só muda o que acontece depois do `MADO-0001`.

---

## Ponto 2: como o Kagi encontra o tenant pelo email

O índice já existe: `user.email` é indexado em todas as organizações. A questão é o mesmo email em mais de um tenant.

### Opção 2A (recomendada): email único na instalação para quem entra no console

| Dimensão | Avaliação |
|---|---|
| Complexidade | Baixa: índice único parcial, checagem nas criações e mudanças de email |
| Custo | Quem trabalha para dois clientes usa dois emails (ou `pessoa+cliente@`) |
| Escalabilidade | Uma consulta por chave |
| Familiaridade | Alta: é o modelo implícito da Lerian (uma organização por domínio) |

**Prós:** uma pessoa, um tenant, sem ambiguidade; nenhum oráculo (a senha é testada contra uma conta só); bloqueio por email é bloqueio por pessoa; nenhuma tela a mais. **Contras:** a criação de uma pessoa com email já usado em **outro** tenant responde 409 ao `tenant-admin`, que fica sabendo que o email existe em algum lugar da instalação (ver Ataque).

### Opção 2B: vários tenants e "tenant padrão", como o estudo da Lerian descreve

**Contras:** as outras contas da pessoa ficam inalcançáveis pelo console; "o Auth escolhe um" é arbitrário; a senha certa de uma conta que não é a padrão responde como errada. **Descartada.**

### Opção 2C: vários tenants e escolha depois da senha

A senha é conferida em cada conta com o email; com mais de uma conta que aceita a senha, o console mostra a lista dessas organizações (só para quem já provou a senha) e segue com o MFA da escolhida.

**Contras:** N verificações de hash por tentativa (o tempo revela N, salvo com número fixo de verificações); bloqueio e contagem por email e por conta ao mesmo tempo; credential stuffing multiplicado; mais uma tela. **Fica como evolução**, se aparecer a necessidade de uma pessoa em vários clientes: o contrato de 1C comporta (`next=choose_tenant`) sem quebrar nada.

### Decisão 2: 2A

- **Regra:** email obrigatório e único, comparado em minúsculas e sem espaços, entre os usuários de pessoa (`type = normal-user`) de todas as organizações de tenant. Apps (M2M) e a organização `built-in` ficam fora. O username continua único **por tenant** e continua sendo o identificador da API (`POST /v1/users`, onboarding).
- **No Kagi:** índice único parcial em `lower(email)` com o mesmo filtro, criado por uma migração do Kagi; `AddUser` e a troca de email conferem antes e respondem `409 KAGI-00xx email_unavailable` com a mesma mensagem para qualquer origem do conflito.
- **Contrato:** `email` passa a ser obrigatório em `POST /v1/users` e em `POST /v1/tenants/{tenant_id}/onboarding/people`, e não pode ser apagado (`PATCH` que o esvazia é 422). É uma quebra da `/v1` antes da primeira instalação com console (o chart do Mado está adiado, ADR 24 §11), registrada no changelog do contrato.
- **Migração dos dados:**
  1. A migração lista os emails repetidos e os usuários sem email por tenant, em log, e **só cria o índice quando não há repetição**. Com repetição, o Kagi sobe sem o índice e marca a pendência na saúde (`/readyz` continua pronto; métrica `kagi_duplicate_emails`).
  2. Enquanto houver repetição, um email repetido não entra pelo console: responde `sign_in_failed` e grava `signin.ambiguous_email` na trilha de cada tenant envolvido, para o admin corrigir.
  3. Usuário sem email não entra pelo console até o admin preencher.
  4. Nos ambientes locais e de teste, isso é limpeza de semente; o e2e cria pessoas com emails distintos.
- **SSO (fase C):** a primeira entrada federada só vincula ou cria conta quando o IdP confirma o email (`email_verified`), e só dentro do tenant do provedor; email que já pertence a outro tenant é recusado, como a Lerian faz.

---

## Ponto 3: que cliente o BFF é e como ele se autentica

O `tid` do token vem do app que o emite (`<tid>.console`, ADR 29 C4). O BFF não sabe o tenant antes do login.

| Opção | Contra | Veredito |
|---|---|---|
| Um cliente de console único da plataforma que também recebe os tokens | O `tid` sai do atributo do app; mudar isso mexe em emissão, marca, IdP por tenant e logout (é a C4 rejeitada na ADR 29) | Descartada |
| O BFF escolhe `<tid>.console` antes do login | Exige o tenant antes da senha (força 1) | Descartada |
| **Duas identidades: o cliente de login da plataforma (`console`) chama `/v1/sign-in/*`; a troca do código, o refresh e a revogação seguem com `<tid>.console`, como hoje** | O Kagi verifica dois tipos de `client_assertion` | **Escolhida** |

- **Cliente de login `console`.** Não é um app do Casdoor: é uma identidade de configuração. O Kagi o verifica pelas chaves de `KAGI_CONSOLE_JWKS_URI`, as mesmas em que os apps `<tid>.console` já confiam (ADR 29, C1), com o cache e o timeout que já usa. Sem a variável, `/v1/sign-in/*` responde 404 (instalação sem console).
- **A asserção** (RFC 7523), assinada a cada chamada pelo Mado com a chave do anel `mado-client` (ADR 24 §2): `iss = sub = console`, `aud` = emissor do Kagi, `exp` de no máximo 60 s, `jti` único (cache de replay de 60 s no Kagi, como o da prova DPoP) e as claims `client_ip` e `user_agent` do navegador (ponto 4). Vai no cabeçalho `Kumi-Client-Assertion`; as operações de `/v1/sign-in/*` são registradas num mux com esse autenticador, fora da `kumi-auth`.
- **Depois do código:** o BFF troca o código em `/api/login/oauth/access_token` com `client_id=<tid>.console`, `client_assertion` desse app, o verificador PKCE e a prova DPoP da chave nova da sessão: é o `FinishLogin` de hoje, sem a parte do navegador. O id token é conferido como hoje (`iss`, `aud`, `nonce`, `tid` igual ao do `client_id` da resposta).
- **Tokens por produto:** sem mudança. Refresh com `resource=urn:kumi:<produto>` e a prova da sessão (ADR 16 D2, ADR 24 §6); revogação com `<tid>.console`. Não é preciso token exchange.
- **O navegador** continua só com `__Host-mado` e, durante o login, `__Host-mado-login` (id opaco do fluxo do BFF). O `flow_token` do Kagi, o código e os tokens ficam no BFF.

---

## Ponto 4: segurança

**A senha no BFF.**
- Chega só em `POST /bff/sign-in/password` e `/bff/sign-in/password-change`, vai direto ao Kagi e não fica em nenhuma estrutura que sobreviva à requisição: nem banco, nem log, nem atributo de trace, nem mensagem de erro. O huma do `/bff` não loga corpo; o teste do handler confere que o corpo não aparece no log nem no span.
- TLS do BFF ao Kagi fora do ambiente local, com a origem do Kagi fixa na configuração (`MADO_KAGI_ISSUER`), nunca vinda da requisição.
- O segredo do TOTP em cadastro e os códigos de recuperação passam pelo BFF uma vez, na resposta, e não são gravados no Mado.

**O IP de quem está no navegador.**
- O Mado lê o IP do chamador só além de `MADO_TRUSTED_PROXIES` (CIDRs do gateway na frente dele, como o `TRUSTED_PROXIES` da Lerian); sem a variável, usa o endereço da conexão.
- O IP vai **dentro da asserção assinada** (`client_ip`). Nas rotas `/v1/sign-in/*`, o Kagi ignora `X-Forwarded-For` e usa a claim. Um cabeçalho solto poderia ser forjado por qualquer coisa na rede interna; a claim só pelo dono da chave do Mado.
- **Dependência separada:** o `isTrustedProxy` do fork confia em qualquer IP privado quando `trustedProxies` está vazio. O chart do Kagi passa a definir `trustedProxies` com o gateway, para as rotas que ainda leem o cabeçalho.

**Limites e bloqueio (no Kagi, que é quem sabe o resultado).**

| Chave | Limite inicial | Onde |
|---|---|---|
| IP do navegador (claim) | 20 tentativas de senha ou código por 5 min | Postgres do Kagi (`sign_in_attempts`, janela deslizante), igual entre réplicas |
| Email (hash SHA-256 do email normalizado, para existente **e** inexistente) | 5 falhas em 15 min → `sign_in_locked` por 15 min | idem; o bloqueio do Casdoor por usuário continua por baixo |
| Fluxo | 5 códigos errados de MFA → fluxo encerrado | `sign_in_flows.attempts`, mais o `VerifyMfaWithLimit` do usuário |
| Cliente `console` inteiro | 50 por segundo | memória da réplica; teto contra um BFF comprometido |
| `discover` | 30 por minuto por IP | idem ao IP |

- O bloqueio por email vale também para email inexistente, com a mesma mensagem e no mesmo número de tentativas: o bloqueio não vira oráculo de existência.
- O limite por `organização/IP` do Casdoor (`CheckCredentialStuffing`) não serve aqui (o tenant só aparece depois); a tabela acima o substitui nas rotas novas.
- O BFF tem um limite próprio grosseiro por IP (memória) só para não repassar rajadas; a decisão é do Kagi.

**Enumeração.**
- `discover` responde sempre o mesmo formato. Até a fase C, sempre `{password: true, sso: null, passkey: false}`. Na fase C, o SSO é decidido **pelo domínio verificado do email** (o B3 da ADR 28, que entra junto com o SSO), nunca pela existência da pessoa: o que vaza é "o domínio X é cliente com SSO", o mesmo que a ADR 28 aceitou.
- Senha errada, pessoa inexistente, email ambíguo e pessoa desativada: um código, uma mensagem e o mesmo tempo (`answerUnknownSigninUser` já gasta a verificação de hash). Senha temporária vencida e tenant indisponível só depois da senha certa.
- O 409 de email repetido na criação é visto só por quem já tem `kagi:users:write` num tenant; é auditado e limitado (ver Ataque).

**CSRF e origem no login.**
- Antes do login não há sessão nem `csrf_token`. Os `POST /bff/sign-in/*` exigem `Origin` igual à origem pública do console e o cabeçalho `X-Mado-CSRF` com o valor lido de `GET /bff/sign-in` (que cria o fluxo e o cookie `__Host-mado-login`, `SameSite=Strict`, 10 min). Sem CORS, nenhum outro site manda o cabeçalho.
- O cookie de login amarra os passos ao navegador que começou: um `flow_token` copiado não serve sem ele, e o BFF nunca o mostra.
- Login CSRF (fazer a vítima entrar na conta do atacante) fica barrado pelo `Origin` e pelo cookie `Strict`.

**Tempo de vida.** Fluxo do Kagi: 5 min a partir da senha, sem renovação; o cadastro de MFA não o estende (como na Lerian). Código: 60 s, uso único. Fluxo do BFF (`pending_logins`): 10 min.

**Auditoria.** No Kagi, pela trilha de sempre (ADRs 23 e 25), no tenant da pessoa: `signin.succeeded` (com `amr`), `signin.failed` (motivo interno: senha, MFA, temporária vencida), `signin.locked`, `signin.password_changed`, `signin.mfa_enrolled`, `signin.ambiguous_email`; todos com o IP e o user agent da asserção e `client=console`. Falha de email que não resolve para tenant nenhum não tem trilha de cliente: vai só para o log estruturado e para a métrica do Kagi, com o hash do email.

---

## Ponto 5: o que sai e o que fica

| Item | Decisão |
|---|---|
| ADR 28 | Substituída. Nada dela foi implementado além da mensagem única de login (fase 1), que fica |
| `kagi/web` (páginas hospedadas) | **Fase A:** continua no ar, sem uso pelo console. **Fase B:** sai da superfície pública (`KAGI_HOSTED_LOGIN=off` por padrão; `routers/kumi.go` deixa de liberar `/login/*`, `/mfa/setup`, `/update-password`, `/forget` e as `/api/*` delas). O código é apagado num card próprio. Não há outro cliente interativo: os apps M2M usam `client_credentials` |
| Grant `authorization_code` do `<tid>.console` | Fica: é a troca do código que a API devolve |
| `KAGI_CONSOLE_REDIRECT_URIS` | Fica com **um** valor, a `redirect_uri` fixa dos códigos (`<origem do console>/bff/callback`); sai a raiz do console, que só servia ao logout do Kagi |
| `GET /bff/login`, `GET /bff/callback`, `BuildAuthorizeURL`, `BuildLogoutURL`, `prompt=login` | Saem do Mado |
| `KAGI_CONSOLE_JWKS_URI`, `GET /bff/jwks`, `private_key_jwt` | Ficam e passam a valer também para o cliente de login |
| Landing com ID do tenant, cookie `mado_last_tenant`, rotas `/t/$tenant/*` | Saem. As rotas ficam na raiz (`/org/users`, `/ledger`, `/ops/tenants`, ...); o tenant e a área vêm de `/bff/me` (sessão) |
| `/t/<id>` em links antigos (convites da ADR 24 13.6 e 29) | Redireciona para `/` (e depois para o caminho sem o prefixo); o console nunca mais gera esse link |
| Convite da plataforma (ADR 29 B3) | Mostra a URL do console e o email da pessoa, além da senha temporária; email obrigatório |
| Fase 2 da ADR 24 §14 (apelido) e fase 3 ("encontre sua organização") | Saem do plano |

---

## Trade-offs

- **API própria vs. a do Casdoor:** escrevemos sete operações em vez de dirigir o `/api/login`, para ter o tenant só no fim, o segredo do TOTP no servidor, o IP assinado e um contrato nosso. A regra continua a do fork.
- **Código interno vs. tokens direto:** uma chamada a mais entre servidores compra um caminho só de emissão. O DPoP, o `resource` e o `amr` não ganham uma segunda implementação.
- **Email único vs. pessoa em vários clientes:** escolhemos a regra simples e sem oráculo; quem precisa de dois clientes usa dois emails até a 2C existir.
- **Sem "lembrar MFA":** um código a cada login de até 8 h, em troca de não ter step-up no uso normal nem cookie de dispositivo para proteger.

## Ataque à escolha

- **"A senha agora passa por mais um serviço."** Passa por um serviço da mesma instalação, de primeira parte, sem gravar nada, por TLS. A alternativa (tela no Kagi) foi a que o dono do produto recusou; a Lerian faz igual. O que muda o risco é log e trace, e há teste para os dois.
- **"Um BFF comprometido tenta senhas de todo mundo com IPs falsos."** Ele já teria as sessões de todos. O teto do cliente `console`, o bloqueio por email (que não depende do IP) e a trilha com `client=console` limitam e mostram o abuso; a chave do Mado é revogável pelo anel.
- **"O 409 de email repetido enumera emails da instalação."** Só para quem já é `tenant-admin` num tenant, com MFA, auditado. É o custo da 2A; a 2C não o tem, mas tem os seus.
- **"Sem step-up, uma sessão de 8 h move dinheiro sem pedir de novo."** É a regra da ADR 24 §7 de hoje: o MFA do login vale a sessão. O que muda é que toda sessão passa a ter esse MFA.
- **"O fluxo no Postgres é mais um estado."** Curto (5 min), apagado pelo mesmo laço que limpa códigos vencidos, e é o que deixa qualquer réplica continuar o login; a sessão do Casdoor não deixa.
- **"Tirar o `kagi/web` perde a recuperação de senha."** Por isso a recuperação entra pela API na mesma fase B que desliga as páginas.

## Consequências

- **Fica mais fácil:** uma URL para todo cliente; nada de ID ou apelido de tenant; o e2e deixa de compilar o `kagi/web`; o Kagi deixa de ser acessado pelo navegador no uso do console.
- **Fica mais difícil:** o Kagi ganha uma superfície sem bearer token e um fluxo com estado; email vira dado obrigatório e único de pessoa; o Mado passa a desenhar as telas de troca de senha e de cadastro de MFA que hoje são do Kagi.
- **Revisitar:** 2C se uma pessoa precisar de vários clientes; o step-up só do segundo fator se o "lembrar dispositivo" voltar; passkey (o `discover` já tem o campo); o SSO por domínio verificado junto com a fase C.

---

## Plano por repositório

Antes de escrever código em qualquer repositório, ler 2 ou 3 irmãos do mesmo tipo no `develop` (caso de uso, operação huma, adaptador, porta) e copiar as convenções: nomes, classe ou registro, como a implementação é escolhida e ligada.

### Fase A: login pela tela do console (entrega sozinha)

**kagi — L (cerca de 2 semanas)**
- `platform/bootstrap/config.go`: `KAGI_SIGN_IN_*` (limites e tempos acima), leitura de `KAGI_CONSOLE_JWKS_URI` também para o cliente `console`.
- Migração `migrations/identity/00005_sign_in.sql`: `sign_in_flows`, `sign_in_attempts`; índice único parcial de email (condicional, ponto 2).
- `identity/domain`: `SignInFlow`, `SignInStage`, erros `KAGI-00xx` em `errcodes`, ações de auditoria novas em `audit.go`; porta `SignInAuthority` para o que vem do fork (senha, MFA, troca, código).
- `identity/adapters/casdoor/signin.go`: implementa a porta chamando `object` (`CheckUserPassword`, `answerUnknownSigninUser`, `checkKumiTemporaryPassword`, `GetMfaUtil`, `VerifyMfaWithLimit`, `MfaRecover`, `SetPassword`/`CompleteKumiTemporaryPassword`, `GetOAuthCode` com o `amr`), procurando a pessoa por email em todas as organizações de tenant.
- `identity/adapters/postgres`: fluxos e contadores.
- `identity/command/sign_in.go`: `DiscoverSignIn`, `SignInWithPassword`, `ChangeSignInPassword`, `StartMfaSetup`, `ConfirmMfaSetup`, `VerifySignInMfa` (no estilo de `onboarding.go` e `users.go`).
- `identity/httpapi/sign_in.go` e um autenticador `clientAssertion` (asserção, `jti`, `client_ip`) num mux à parte em `router.go`; `api/openapi/kagi.v1.yaml` regenerado (`TestCommittedSpec`).
- `users.go`/onboarding: email obrigatório e único, `409 email_unavailable`.
- e2e `kagi/e2e`: login completo pela API (senha, cadastro de TOTP, verificação, troca do código com DPoP e `resource`), senha temporária com troca antes do MFA, email desconhecido igual a senha errada (resposta e tempo), bloqueio por email existente e inexistente, IP da asserção na trilha.

**mado — M a L (cerca de 1,5 semana)**
- `domain`: `SignInFlow` no `pending_logins` (passa a guardar `flow_token` cifrado, `email`, estágio e `return_to`; `tenant_id` vira opcional); porta `IdentityProvider` com `Discover`, `SignInWithPassword`, `ChangePassword`, `StartMfaSetup`, `ConfirmMfaSetup`, `VerifyMfa`, `ExchangeCode`.
- `adapters/kagi/client.go`: chamadas a `/v1/sign-in/*` com a asserção do cliente `console` (reaproveita `addClientAssertion` com `iss=sub=console` e as claims de IP e user agent); saem `BuildAuthorizeURL` e `BuildLogoutURL`.
- `command`: `StartSignIn`, `SubmitPassword`, `ChangePassword`, `SetUpMfa`, `ConfirmMfa`, `VerifyMfa` (o último cria a sessão, como `FinishLogin`); `Logout` só revoga e apaga.
- `httpapi`: `GET /bff/sign-in`, `POST /bff/sign-in/{discover,password,password-change,mfa/setup,mfa/confirm,mfa/verify}`, `MADO_TRUSTED_PROXIES`, checagem de `Origin` e `X-Mado-CSRF` antes da sessão; saem `/bff/login` e `/bff/callback`. `mado.v1.yaml` regenerado.
- SPA: tela de login com a marca da Kumi (email, senha, troca de senha, cadastro de TOTP com QR gerado no navegador a partir do `otpauth_url` e códigos de recuperação, código de MFA ou de recuperação); rotas sem `/t/$tenant`; sai a landing; `MADO-0001` leva ao login com email preenchido e rascunho guardado; i18n `en`.
- e2e: entra na tela do próprio console contra o Kagi real (senha temporária → troca → cadastro de TOTP → console), sai por revogação, `MADO-0001` simulado; deixa de compilar o `kagi/web` e de usar `signInToKagi`. Os testes de unidade cobrem os novos casos de uso e handlers no padrão do repositório.

**libs — zero.** O Mado já assina a asserção; a `kumi-auth` não muda.

**architecture — S.** Esta ADR; nota de "substituída" na 28; emenda na 24 (seções 2, 4, 6, 7, 9, 11, 13.5, 14 e tabela de dependências), na 19 e na 29.

### Fase B: recuperação de senha e fim das páginas hospedadas — S a M (cerca de 1 semana)
- Kagi: `requestPasswordReset` e `confirmPasswordReset` (sempre `202`; só em tenant com recuperação ligada e provedor de email, ADR 14 §2; link com a origem do console vinda da configuração, nunca da requisição); `KAGI_HOSTED_LOGIN=off` e a superfície de `routers/kumi.go` reduzida; e2e de que `/login/<tid>` responde 404.
- Mado: "Esqueci a senha" e `/reset-password`, visíveis só quando o `discover` disser que há recuperação (campo novo, igual para todo email, decidido pela instalação e não pela pessoa).

**Estado (2026-12-18, KUM-129, branch `kum-129-phase-b`):** feita. `POST /v1/sign-in/password-reset` (sempre `202`, salvo o bloqueio por IP, `429`) e `POST /v1/sign-in/password-reset/confirm` (`204`; link usado ou vencido `401 KAGI-0031`; senha fora da política `400 KAGI-0004`, o link continua valendo). O link é de uso único, 30 minutos, só o hash SHA-256 fica na tabela `password_resets`, e vai para `<KAGI_CONSOLE_URL>/reset-password#token=…`; a troca encerra os tokens da pessoa e é auditada. O provedor é da instalação, por `KAGI_PASSWORD_RESET_EMAIL`: `env` no SaaS (SMTP da Kumi pelas variáveis `KAGI_PASSWORD_RESET_SMTP_*` e `KAGI_PASSWORD_RESET_FROM_*`), `platform` no BYOC (o provedor do tenant da plataforma, `PUT /v1/messaging/email`), `off` por padrão; sem provedor, ligar a recuperação do tenant responde `409 KAGI-0006`. Em vez de `KAGI_HOSTED_LOGIN=off`, as páginas foram apagadas: o motor não serve página nem arquivo estático, `/login/<tid>` responde 404, e `web`, `web-old`, as `/api/*` delas e o código que só elas usavam saíram (passo 4 da `31`). Mado: "Esqueci a senha" na etapa da senha e a página `/reset-password`.

### Fase C: SSO corporativo — M (cerca de 1,5 semana)
- Kagi: domínios verificados por tenant (TXT), `discover` por domínio, `startSsoSignIn`/`finishSsoSignIn` com PKCE e `state` no fluxo, `email_verified` obrigatório, MFA do Kagi depois do IdP (ADR 16 D4).
- Mado: botão do provedor, `GET /bff/sso/start` e `GET /bff/sso/callback` (o callback do IdP é o do console, como na Lerian; cada IdP cadastra essa URL).

**Total:** fase A cerca de 3,5 semanas (Kagi e Mado em paralelo depois do contrato da API), B cerca de 1, C cerca de 1,5.

---

## Perguntas abertas (só o dono decide)

1. **Um email, um tenant (2A):** confirmar. Quem atende dois clientes usa dois emails até existir a escolha depois da senha (2C).
2. **"Lembrar este dispositivo" no MFA:** recomendado não ter (código a cada login, sessão de até 8 h). Se quiser, a operação de step-up só com o segundo fator entra junto.
3. **Páginas hospedadas do Kagi:** desligar na fase B (recomendado) ou manter como reserva atrás de configuração?
4. **Recuperação de senha no console:** só para tenant com provedor de email e recuperação ligada (recomendado, como hoje), ou também pelo email da instalação quando o tenant não tiver?

## Respostas (2026-12-18)

- **Um email, um tenant:** confirmado (2A). O email é obrigatório e único na instalação para quem entra no console. O username continua por tenant para a API. A escolha do tenant depois da senha (2C) fica como evolução.
- **"Lembrar este dispositivo":** não existe. Toda sessão nasce com o segundo fator.
- **Páginas hospedadas do Kagi:** saem do ar na fase B.
- **Recuperação de senha:** o email sai pelo provedor de email da instalação, nunca do tenant. No SaaS ele é o da Kumi. No BYOC quem configura é o cliente, dono da instalação. Não há provedor por tenant para a recuperação. O `discover` mostra "Esqueci a senha" só quando a instalação tem provedor.
- **Achado fora do escopo:** com `trustedProxies` vazio, o fork confia em `X-Forwarded-For` vindo de qualquer IP privado (`util/request.go`). As rotas `/v1/sign-in/*` ignoram esse cabeçalho; o padrão do fork fica para um card próprio.

# 34: Login no console pelo SSO do tenant (fase C da ADR 30)

- **Status:** Aceito em 2026-12-18, com as respostas no fim
- **Data:** 2026-12-18
- **Base:** ADRs 03 (D10), 16 (D4), 24 (seção 7), 26, 27, 29, 30 (ponto 1, ponto 4, fase C e respostas), 31 (respostas: só OIDC, Google e Microsoft; regras do código checadas no authorize; `dpop_jkt` no authorize; só `authorization_code` com PKCE, `refresh_token` e `client_credentials`) e 32 (ponto 5, a mudança da MFA por tenant e `kumi_mfa`, a lista de IPs, o ajuste "SSO pelos tipos de provedor do Kagi"); o estudo da plataforma da Lerian (pasta 07: Login único, Configurar o SSO no Console, Requisitos de deploy do SSO); o código do branch `kum-129-mado` (`kagi`, `mado`) e o trabalho em andamento da fase B (`kagi-phase-b`).
- **Ajusta:** `30` fase C (o callback do IdP é o do console; o fluxo de SSO entra no mesmo `sign_in_flows`); `32` ajuste "SSO pelos tipos de provedor" (a URL de retorno mostrada ao admin passa a ser a do console; o ID do diretório da Microsoft fica obrigatório); `29` ponto A (credencial inicial `sso`).
- **Não muda:** a emissão (código interno trocado no endpoint de token, DPoP, `resource`, `amr`, rotação do refresh), um email por tenant (`30`, resposta 1), a ausência de "lembrar dispositivo" e de logout no IdP do cliente.

## Contexto

### O que já está decidido

- O console tem uma tela de login só, e o Kagi acha o tenant pelo email (`30`). O `discover` nunca revela o tenant e falha aberto. Na fase C ele decide o SSO **pelo domínio verificado do email**, nunca pela existência da pessoa (`30`, ponto 4).
- O BFF fala com `/v1/sign-in/*` assinando a asserção do cliente `console` no cabeçalho `Kumi-Client-Assertion`, com `client_ip` e `user_agent` do navegador. O último passo devolve um código de uso único do app `<tid>.console`, preso ao PKCE do BFF, que o BFF troca com DPoP no endpoint de token (`30`, pontos 1 e 3).
- O código nasce preso à chave DPoP da sessão (`dpop_jkt`, RFC 9449) e as regras da Kumi são conferidas antes de ele sair (`31`, segunda e terceira rodadas).
- Ficam só os provedores `oidc`, `google` e `microsoft` (`31`), cadastrados por tipo em `/v1/identity-providers`, um por tenant no console (`32`).
- A MFA é política do tenant: `required` (padrão) ou `optional`. Com `optional`, o token leva `kumi_mfa: optional` e a `kumi-auth` aceita dinheiro sem `mfa` no `amr`, sempre com DPoP. O tenant da plataforma não desliga (`32`, mudança de 2026-12-18).
- A política de SSO é `optional` ou `required`. Em `required`, a senha fica só para as pessoas de acesso de emergência, e o Kagi recusa salvar sem uma pessoa `tenant-admin` com essa marca (`32`, ponto 5).
- A lista de IPs vale no Kagi no login e no refresh, e no BFF a cada chamada (`32`).
- As páginas hospedadas do Kagi e as `/api/*` delas saem na fase B (`30`, resposta 3), junto com o `web` (`31`, passo 4).

### O que a Lerian faz (estudo, pasta 07; só inspiração)

- O IdP volta ao **callback do Console** (`/signin/sso/callback`). O Console manda código, `state` e verificador PKCE ao Auth, que confere o fluxo e o email devolvido. A URL de callback é uma configuração da instalação (`PLUGIN_AUTH_SSO_CALLBACK_URL`), igual no Auth, no Identity, no Console e no provedor.
- O tenant do SSO vem do `domain` da organização. O `domainHome` marca o único tenant em que uma pessoa nova do domínio ganha conta no primeiro login por SSO (criação no primeiro acesso). Não há verificação do domínio: quem o grava é o operador.
- No primeiro login, só se cria ou vincula conta com email confirmado. Google: `email_verified`. Entra: ID do diretório fixo no provedor e email no domínio do UPN; sem ID do diretório, nunca confirma. OIDC: `email_verified`.
- `disablePasswordLogin`: o primeiro login por SSO bem-sucedido desliga a senha. Depois disso, a senha certa recebe `403 AUT-1013`.
- A MFA da Lerian ainda é pedida depois do SSO para quem tem MFA habilitada.
- Remover o provedor volta a ligar a senha. As sessões existentes vivem até vencer.

### O que existe hoje (lido no código)

**Kagi**
- `identity/command/providers.go` e `adapters/directory/providers.go`: CRUD de provedor por tipo (`Custom` com descoberta, `Google`, `AzureAD` do motor), ligado ao app `<tid>.console` (`attachProvider`). A resposta traz `redirect_uri` = `ProviderRedirectURI` = `<emissor do Kagi>/callback` (`platform/bootstrap/config.go`).
- `routers/router.go`: `/api/callback` só redireciona para a página `/callback` do frontend, e essa página chama `/api/login` com o código do IdP. **As duas saem na fase B.** O SSO não pode depender delas.
- `controllers/auth.go`: o vínculo no motor é `getExistUserByBindingRule` (email verificado, telefone ou **nome de usuário**), e `linkUserByProvider` grava o id externo numa coluna por tipo do `User`. Não há emissor no vínculo. Para `AzureAD`, o id é o do goth.
- `idp/custom.go`: `parseIdTokenClaims` decodifica o id token **sem verificar a assinatura** e não confere o `nonce`. O PKCE com o IdP existe (`CodeVerifier`), mas só se o chamador o passar. `idp/goth.go` (`AzureAD`) não usa PKCE e não expõe `tid`/`oid` de forma tipada.
- `identity/command/sign_in.go`: o fluxo da fase A (`sign_in_flows`, `moveToSecondFactor`, `finishSignIn`, `checkAllowlist`, `checkTenant`). O `CHECK` da migração `00005_sign_in.sql` já aceita `stage = 'sso'`. O `discover` responde `sso: null` para todo email.
- O `dpop_jkt` do código (`31`, terceira rodada) ainda não está no `object.Code` nem no `SignInCodeRequest`.

**Mado**
- `internal/console/command/sign_in.go`: `StartSignIn` grava o fluxo (PKCE, `nonce`, CSRF); a chave DPoP da sessão só nasce em `authenticate`, na troca do código.
- `httpapi/routes.go`: todo cookie é `__Host-`, `SameSite=Strict`. Um cookie `Strict` **não vai** na navegação que volta do IdP (outro site), então o callback do SSO não acharia o fluxo pelo cookie de login de hoje.

**Fase B em andamento (`kagi-phase-b`):** recuperação de senha pela API (`password_reset.go`), sempre `202`, email só pelo provedor da instalação, e mudanças no `sign_in.go` e no `kumi_console_signin.go`.

### Forças

1. **O Kagi sai do navegador na fase B.** O SSO não pode trazer de volta uma rota pública do Kagi.
2. **Domínio é o elo entre email e tenant.** Sem domínio verificado, um tenant mal-intencionado cadastraria o domínio de outra empresa e mandaria as pessoas dela para o próprio IdP.
3. **O IdP do cliente está fora da nossa confiança** (`03`, D10). O que o Kagi aceita dele precisa ser conferido: assinatura, emissor, `nonce`, diretório.
4. **Email é mutável no IdP; o sujeito não.** No Entra, a claim `email` nem é verificada (o caso "nOAuth").
5. **Uma regra de MFA só**, que combine a política do tenant, o `amr` e o `kumi_mfa` sem um terceiro caminho.
6. **Convenções** (ler 2 ou 3 irmãos no `develop` antes de escrever): Kagi com casos de uso em `identity/command`, portas em `domain`, operações huma em `identity/httpapi`; mudança de comportamento do motor no lugar (`31`, regra 1); dado da Kumi é coluna ou tabela, nunca `properties`. Mado com portas em `domain/ports.go`, adaptador em `adapters/kagi` e rotas só em `/bff/*`.

---

## Ponto 1: o fluxo, de ponta a ponta

### Onde o IdP devolve o navegador

| Opção | Contra | Veredito |
|---|---|---|
| A. No `/callback` do Kagi, que troca o código do IdP e redireciona ao console com o código do Kagi | Mantém uma rota pública do Kagi depois da fase B (força 1). O Kagi passa a ler o IP do navegador por `X-Forwarded-For`, que a `30` recusou nas rotas de login. A amarração ao navegador que começou o login precisaria de um cookie do Kagi | Descartada |
| **B. No BFF (`<origem do console>/bff/sso/callback`), que repassa `state` e código ao Kagi em `/v1/sign-in/sso/finish`, sob a asserção assinada (recomendada)** | O código do IdP passa pelo BFF. Ele não basta sozinho: só o Kagi tem o segredo do cliente e o verificador PKCE da ida ao IdP | **Escolhida** |
| C. O BFF fala direto com o IdP e manda as claims ao Kagi | O segredo do IdP do cliente iria para o Mado, e o Kagi confiaria em claims que não verificou | Descartada |

A B é o que a Lerian faz e o que a `30` já tinha previsto para a fase C. O Kagi continua sem rota de navegador. O IP e o user agent chegam a cada passo dentro da asserção, e o cookie do BFF amarra o fluxo ao navegador.

**A URL de retorno** é uma só por instalação: a origem de `KAGI_CONSOLE_REDIRECT_URIS` mais `/bff/sso/callback`. O Kagi a calcula na subida, no lugar de `<emissor>/callback`, e a devolve em `redirect_uri` nas respostas de provedor, como hoje. O admin a cadastra no IdP.

### Os passos

```
navegador        Mado (BFF)                         Kagi                                  IdP do cliente
  | email  ──────> POST /bff/sign-in/discover ─────> discover: domínio verificado com SSO?
  | <── {sso: {id, display_name}, password: ...}
  | clique ──────> POST /bff/sign-in/sso/start ────> sso/start (challenge, nonce, dpop_jkt)
  |                                                  flow 'sso': state, nonce e PKCE do IdP
  | <── 302 authorize_url + cookie __Host-mado-sso (Lax)
  | ───────────────────────────────────────────────────────────────────────────────────────> login no IdP
  | <── 302 /bff/sso/callback?code&state ───────────────────────────────────────────────────
  | ───────────> GET /bff/sso/callback ────────────> sso/finish (flow_token, state, code)
  |                                                  troca no IdP, confere o id token,
  |                                                  acha a pessoa, lista de IPs, tenant
  |                                                  └─ next = mfa | mfa_setup | done (código)
  | <── 302 /sign-in (passo de MFA) ou / (sessão criada, como hoje)
```

1. **Descoberta.** `discoverSignIn` normaliza o email e procura o domínio em `tenant_domains` com `status = 'verified'`. Se o tenant do domínio tem provedor ligado ao console, responde `sso: {id, display_name}` e `password` conforme a política (ponto 4). Para qualquer outro email, a resposta da fase A, igual. Não olha a pessoa.
2. **Início.** `POST /v1/sign-in/sso/start` com `email`, `code_challenge`, `nonce` e `dpop_jkt`. O Kagi resolve de novo domínio, tenant e provedor (nunca aceita o provedor do chamador) e abre um fluxo `stage = 'sso'`. Esse fluxo guarda o `state` do IdP (hash de 256 bits aleatórios), o `nonce` do IdP, o verificador PKCE do IdP (selado pela porta de chaves, como o `pending_secret`), o `dpop_jkt`, o `code_challenge` e o `nonce` do BFF, o provedor e o `client_ip` do início. Responde `authorize_url` e `flow_token`. O `authorize_url` leva `response_type=code`, `scope=openid email profile`, `state`, `nonce`, `code_challenge` S256 e `login_hint` com o email (`domain_hint` no Entra). Domínio sem SSO responde `sso_unavailable`, a mesma resposta para qualquer email.
3. **Ida ao IdP.** O BFF guarda `flow_token` e `state` no `pending_logins`, grava o cookie `__Host-mado-sso` e responde `302` para o `authorize_url`. Esse cookie leva o id do fluxo do BFF e é `HttpOnly`, `Secure`, `Path=/`, **`SameSite=Lax`**, 10 min. É o único cookie `Lax` do console, porque a volta do IdP é uma navegação de outro site.
4. **Volta.** `GET /bff/sso/callback` acha o fluxo pelo cookie e compara o `state` da URL com o guardado (tempo constante). Sem cookie, com `state` diferente ou com o fluxo vencido, mostra o erro genérico e não chama o Kagi. Isso barra o login CSRF. Com `error=` do IdP, chama o `finish` com o erro, para a trilha, e mostra o erro genérico.
5. **Conclusão no Kagi.** `POST /v1/sign-in/sso/finish` com `flow_token`, `state` e `code`. O Kagi:
   1. consome o `state` (uso único) e confere que pertence ao `flow_token`;
   2. troca o código no IdP com o segredo do cliente e o verificador PKCE, e a URL de retorno fixa;
   3. confere o id token (ponto 2, "Conferência do IdP");
   4. acha a pessoa (ponto 2) e confere a pessoa ativa, `checkTenant` e `checkAllowlist` com o IP da asserção do `finish`;
   5. segue para `moveToSecondFactor` com `first_factor = fed` (ponto 5).

   O `amr` sai `fed` mais o segundo fator, quando houver.
6. **Troca do código.** Igual à fase A: `client_id=<tid>.console`, `client_assertion`, verificador PKCE e prova DPoP da chave da sessão. O código só é trocado com a chave de `dpop_jkt`.

### Onde mora cada segredo

| Segredo | Quem gera | Onde fica | Vida |
|---|---|---|---|
| Verificador PKCE e `nonce` do BFF ao Kagi | Mado | `pending_logins` | 10 min |
| Chave DPoP da sessão | Mado, no `StartSignIn` (sai de `authenticate`) | `pending_logins`, selada como a da sessão; vira a da sessão no fim | 10 min, depois a sessão |
| `flow_token` | Kagi | hash em `sign_in_flows`; valor só no BFF | 5 min |
| `state`, `nonce` e verificador PKCE do Kagi ao IdP | Kagi | `sign_in_flows` (hash do `state`; verificador selado) | 5 min, `state` de uso único |
| Segredo do cliente no IdP | admin do tenant | provedor no motor, cifrado como hoje | até trocar |

O `state` sai na URL e pode vazar (histórico, logs do IdP). Sozinho ele não serve: o `finish` exige também o `flow_token`, que nunca sai do BFF, e o cookie do navegador que começou.

**IP e user agent na volta.** O redirecionamento não carrega nada assinado. Cada chamada do BFF ao Kagi leva uma asserção nova, com o IP e o user agent da requisição daquele momento. O fluxo guarda o IP do início e o `finish` usa o seu. Um IP diferente entre início e fim não recusa (rede móvel, IPv6 temporário): a trilha registra os dois. A lista de IPs vale para o IP do `finish`, que é o da sessão que vai nascer.

**`dpop_jkt` também no login por senha.** A resposta da `31` vale para os dois caminhos. A chave passa a nascer no `StartSignIn`, `password` e `sso/start` levam `dpop_jkt`, e o `object.Code` ganha a coluna. Se isso não tiver entrado antes, entra na C1 para os dois.

---

## Ponto 2: como a identidade externa encontra a pessoa

### Opções

| Opção | Contra | Veredito |
|---|---|---|
| A. Só por email verificado, a cada login | O email muda no IdP (casamento, troca de domínio) e a conta se perde. No Entra, `email` não é verificado, e uma conta de outro diretório com o mesmo email entraria (o "nOAuth") | Descartada |
| **B. Vínculo pelo sujeito imutável, gravado no primeiro login, que é por email verificado com regras por tipo (recomendada)** | Uma tabela e uma operação de desvincular a mais | **Escolhida** |
| C. Vínculo pelo sujeito feito pelo admin, sem email | O admin teria de copiar o `sub`/`oid` de cada pessoa do IdP | Descartada |

### Decisão 2: B

**A tabela.** `federated_identities` no schema `kumi`, com RLS por `tenant_id`, por migração goose. O login lê fora do escopo do tenant por uma função de busca, como faz com `sign_in_flows`.

```sql
CREATE TABLE federated_identities (
    tenant_id      uuid        NOT NULL,
    user_id        uuid        NOT NULL,
    provider_name  text        NOT NULL,
    issuer         text        NOT NULL,
    subject        text        NOT NULL,
    email_at_link  text        NOT NULL,
    last_email     text        NOT NULL,
    linked_at      timestamptz NOT NULL,
    last_seen_at   timestamptz NOT NULL,
    UNIQUE (issuer, subject),
    UNIQUE (tenant_id, provider_name, user_id)
);
```

**O sujeito por tipo.**

| Tipo | `issuer` | `subject` | Por quê |
|---|---|---|---|
| `oidc` | o emissor descoberto | `sub` | é o identificador estável do OIDC |
| `google` | `https://accounts.google.com` | `sub` | estável por conta Google |
| `microsoft` | `https://login.microsoftonline.com/<tid>/v2.0` | `oid` | o `sub` do Entra muda por registro de app; o `oid` é da pessoa no diretório |

O vínculo não usa as colunas por tipo do `User` do motor (`linkUserByProvider`): elas não guardam o emissor e cabem um id por tipo. O `getExistUserByBindingRule` (com o vínculo por **nome de usuário**) não é chamado pelo console.

**Primeiro login (sem vínculo para `issuer` e `subject`).** A pessoa é procurada pelo email normalizado (`sign_in_email`, `31`) **só no tenant do provedor**. O vínculo só nasce se tudo vale:

1. o domínio do email é um domínio verificado desse tenant;
2. o IdP confirma o email, conforme o tipo:
   - `google`: `email_verified = true` e `hd` igual ao domínio. Só contas do Workspace do domínio; uma conta Google pessoal criada com o email da empresa não entra;
   - `microsoft`: `tid` igual ao ID do diretório do provedor, e o domínio do `email` igual ao do `preferred_username` (UPN), como a Lerian. **O ID do diretório passa a ser obrigatório** no tipo `microsoft` do console. Sem ele (`common`), qualquer diretório entraria, e o email do Entra não prova nada;
   - `oidc`: `email_verified = true`;
3. a pessoa está ativa e não tem vínculo com outro sujeito desse provedor.

Se alguma falha, a resposta é `sign_in_failed` e a trilha do tenant leva o motivo interno: `sso_email_unverified`, `sso_domain_unverified`, `sso_no_person` ou `sso_link_conflict`. A pessoa nunca é procurada em outro tenant: um email que pertence a outro tenant é recusado, como a `30` decidiu. O primeiro login grava `user.sso_linked` e, se havia credencial inicial `sso` aberta, a conclui (ponto 3).

**Logins seguintes.** Valem só `issuer` e `subject`. O email do IdP não conta mais para achar a pessoa. A regra do diretório (`tid`) continua valendo em todo login da Microsoft.

**Email que muda no IdP.** O Kagi não troca o email da pessoa por conta própria: o email do Kagi é único na instalação e muda pelo admin, com as regras da `30`. Quando o email do IdP difere do `last_email`, o Kagi atualiza `last_email` e grava `user.sso_email_changed` na trilha. O console mostra o aviso na página da pessoa. Se a pessoa digitar o email novo no login e o domínio for o mesmo, o `discover` a manda ao mesmo IdP, e o vínculo a acha.

**Desvincular.** `DELETE /v1/users/{id}/federated-identities/{provider}` (`kagi:users:write`, com step-up), para uma conta do IdP trocada ou errada. Apagar o provedor apaga os vínculos dele. Trocar o provedor por outro emissor deixa os vínculos antigos sem uso: cada pessoa se vincula de novo no próximo login, pelas regras do primeiro.

**Conferência do IdP (muda no lugar, em `idp/`).**
- O id token tem a assinatura verificada pelo `jwks_uri` da descoberta, com cache e renovação quando aparece um `kid` desconhecido. Valem também `iss`, `aud`, `azp` quando houver, `exp`, `iat` e o `nonce` do fluxo. Hoje o `parseIdTokenClaims` só decodifica.
- `google` e `microsoft` passam pelo mesmo cliente OIDC do `Custom`, com emissor fixo (`accounts.google.com`; `login.microsoftonline.com/<tid>/v2.0`). Sai o goth do `AzureAD`, que não tem PKCE, não confere `nonce` e não dá `tid`/`oid` tipados.
- PKCE S256 sempre na ida ao IdP. Os três tipos aceitam.
- As claims usadas vêm só do id token verificado. O `userinfo` não sobrescreve o `sub`, o `email`, o `email_verified`, o `hd` nem o `tid`.

---

## Ponto 3: quem pode entrar pela primeira vez

### Opções

| Opção | Contra |
|---|---|
| **A. A pessoa existe antes: criada ou convidada (ADR 29), com credencial inicial `sso` (recomendada)** | O admin cadastra cada pessoa, como hoje |
| B. Criação no primeiro acesso: toda pessoa do domínio verificado entra com um profile padrão do tenant | Qualquer conta do IdP do cliente vira pessoa da Kumi, e o controle de quem entra passa a ser do IdP. O profile padrão precisa da regra contra escalada (`32`, 2.5) no momento em que o admin o escolhe, e não há ator no login |

### Decisão 3: A agora; B só se o dono pedir (pergunta 1)

- `POST /v1/users` e o onboarding da plataforma aceitam `"initial_credential": "sso"`. A pessoa nasce **sem senha utilizável**, sem senha temporária, com `initial_credentials.channel = 'sso'`. A resposta não traz credencial, e o convite mostra a URL do console e o email. O primeiro login por SSO conclui a credencial inicial.
- `sso` só é aceito com provedor ligado ao console e email num domínio verificado do tenant; fora disso, `422`.
- Se B entrar depois: um campo `sso_jit_profile` na política, que o admin salva sob a regra contra escalada (só um profile cujos escopos ele tem), nunca `tenant-admin`, e a trilha `user.created` com ator `sso`. O vínculo segue as regras do ponto 2.

---

## Ponto 4: SSO obrigatório, senha e acesso de emergência

A `32` já decidiu a política (`optional` ou `required`) e a marca de emergência. Falta o que acontece com a senha.

- **Onde mora.** A política fica numa coluna da organização, `sso_policy`, e a marca numa coluna do `User`, `break_glass`. É o padrão da nota de implementação da `32` (`ip_allowlist` na organização) e da regra "dado da Kumi é coluna" (`31`).
- **Vale só com provedor e domínio.** Sem provedor ligado ao console, ou sem domínio verificado, a política não pode ser `required`. Apagar o provedor volta a política para `optional`, como na Lerian.
- **`discover` no domínio de um tenant `required`:** `sso: {...}, password: false`. A tela mostra o botão do provedor e um link discreto, "Acesso de emergência com senha", que abre o formulário de senha. O link aparece para todo email de domínio com SSO, para não revelar quem é de emergência.
- **Senha num tenant `required`**, para quem não é de emergência: a pessoa não tem senha utilizável (abaixo), então qualquer senha responde `sign_in_failed`, sem oráculo.
- **O que acontece com as senhas que existem:**

| Opção | Contra |
|---|---|
| **Ao salvar `required`, o Kagi torna inutilizável a senha de toda pessoa sem a marca de emergência, na mesma transação, e grava `user.password_cleared` para cada uma (recomendada)** | Voltar a `optional` exige nova senha: recuperação (fase B) ou senha temporária reemitida pelo admin |
| Guardar as senhas e só recusá-las | Uma senha antiga, talvez vazada, volta a valer em silêncio no dia em que a política voltar a `optional` |

  Decisão: tornar inutilizável. Não é pergunta: guardar uma credencial que não pode ser usada só cria risco. A tela de política avisa quantas senhas vão sair antes de salvar.
- **Recuperação de senha (fase B) num tenant `required`:** continua `202` para todo email, e o email só sai para quem tem a marca. Os outros geram `signin.password_reset_skipped` na trilha. Em Minha conta, "trocar senha" some para quem entra só por SSO.
- **Acesso de emergência:**
  - sempre exige o TOTP do Kagi, mesmo com a MFA do tenant `optional`. O `amr` sai `pwd otp mfa`, e o token não leva `kumi_mfa: optional`;
  - não tem isenção da lista de IPs (`32`);
  - todo login de emergência grava `signin.break_glass` e gera um evento para o Kiroku;
  - salvar `required` exige uma pessoa ativa, com `tenant-admin`, a marca e MFA cadastrada. Tirar a marca da última, ou desativá-la, é `409`, como a proteção do último admin (`32`, ponto 4).

---

## Ponto 5: MFA depois do SSO

A `16` (D4) diz que o segundo fator do federado é o TOTP do Kagi, porque cada IdP manda o `amr` de um jeito: o Entra manda `mfa` até para dispositivo lembrado, o Google não manda. A tabela da `32` diz que a MFA do IdP conta "se o IdP mandar `amr`". As duas não cabem juntas, e esta ADR escolhe.

| Opção | Contra |
|---|---|
| **A. O TOTP do Kagi depois do IdP, quando a política do tenant pede MFA. O `amr` do IdP não conta (recomendada, mantém a `16` D4)** | A pessoa passa por dois segundos fatores quando o IdP também pede um |
| B. Confiar no `amr`/`acr` do IdP, por provedor, se o admin ligar (`trust_idp_mfa`): `mfa` no `amr` do Entra, ou um `acr` configurado no `oidc`; Google nunca | O Kagi passa a aceitar um segundo fator que não viu, de um IdP fora da nossa confiança (`03`, D10), para mover dinheiro |

**Decisão: A** (pergunta 2, se o dono quiser B como opção do tenant).

| Política de MFA do tenant | O que o login por SSO pede | `amr` | `kumi_mfa` | Dinheiro |
|---|---|---|---|---|
| `required` (padrão; sempre na plataforma) | IdP e depois TOTP do Kagi (cadastro no primeiro login, se faltar) | `fed otp mfa` | ausente | sim, com DPoP |
| `optional` | só o IdP | `fed` | `optional` | sim, com DPoP (`32`) |
| qualquer, pessoa de emergência pela senha | senha e TOTP | `pwd otp mfa` | ausente | sim, com DPoP |

É o `moveToSecondFactor` de hoje, com `first_factor = fed`. Nada novo na `kumi-auth`.

---

## Ponto 6: domínios do tenant

- **Quem declara:** o `tenant-admin` em Segurança › Login único (SSO) › Domínios, com `kagi:idps:write` e step-up. A tabela `tenant_domains` (schema `kumi`, RLS) guarda `tenant_id`, `domain` (minúsculas, IDNA em punycode), `token`, `status` (`pending`, `verified`, `lost`), `verified_at` e `last_checked_at`. O índice único parcial em `domain` com `status = 'verified'` garante um tenant por domínio verificado.
- **Prova:** registro TXT `_kumi-challenge.<domínio>` com `kumi-verify=<token>` (128 bits). O admin pede a verificação (`POST /v1/identity-domains/{domain}/verify`), e o Kagi consulta o DNS na hora. Um laço diário confere de novo os verificados. Três falhas seguidas (cerca de 72 h) viram `lost`: o `discover` deixa de oferecer SSO para o domínio, e a trilha e o console avisam o admin. Voltar o TXT verifica de novo.
- **Só o domínio exato.** `acme.com` não cobre `br.acme.com`; cada subdomínio é declarado.
- **Recusados:** domínios de email público (lista na configuração do Kagi, com `gmail.com`, `outlook.com`, `hotmail.com`, `yahoo.com`, `icloud.com` e outros) e sufixos públicos.
- **Conflito entre tenants:** vários tenants podem ter o mesmo domínio `pending`; o primeiro que verifica fica com ele. Para os outros, a verificação responde `409 domain_taken`. Isso diz ao admin que o domínio está em uso na instalação. É o mesmo custo aceito no `409` de email (`30`, ponto 2), visto só por quem tem `kagi:idps:write`, e auditado. Uma disputa (empresa vendida, domínio tomado por engano) é resolvida pela plataforma por suporte, numa operação de plataforma `releaseTenantDomain`, com trilha nos dois tenants. Só uma pessoa da plataforma com o segundo fator libera um domínio, mesmo onde a política é `optional`; um app recebe 403 (`KUMI-0004`) (2026-12-22).
- **Pessoa de um domínio verificado por outro tenant** (um consultor com email `@acme.com` cadastrado no tenant B, quando o A verificou `acme.com`): o `discover` aponta ao SSO do A, e o `finish` não a acha no A. Ela entra pela senha, pelo link da tela, e o login por senha segue a política do tenant B. O console de B não avisa que o domínio tem SSO em outro tenant, porque isso vazaria o tenant.
- **BYOC sem DNS público:** `KAGI_SSO_PREVERIFIED_DOMAINS` (lista na configuração da instalação, que é do cliente) marca domínios como verificados para um tenant, com trilha na subida. No SaaS a variável não existe.

---

## Ponto 7: sessão, logout e desprovisionamento

- **Logout da Kumi:** como na fase A. O BFF revoga o refresh e apaga a sessão. Não há logout no IdP do cliente (`30`).
- **Logout no IdP não chega à Kumi.** O Google não tem back-channel logout, o Entra só tem front-channel para OIDC, e o SCIM saiu na `31`. A sessão do console vive até o fim: 8 h absolutas e 30 min ociosa, encurtáveis pelo tenant (`32`).
- **Desativar a pessoa na Kumi** continua imediato: `disableUser` revoga os refresh tokens, e os access tokens vencem em até 5 min.
- **Desativada só no IdP:** a pessoa não entra mais (o IdP recusa), mas a sessão aberta continua até vencer. A pergunta 3 decide se isso basta.

| Opção | Contra |
|---|---|
| **A. Aceitar até a sessão vencer, com o tenant podendo encurtá-la e o admin desativando na Kumi quando precisa de corte na hora (recomendada para a C)** | Até 8 h de sessão de uma conta já desligada no IdP, se o admin não desativar na Kumi |
| B. Guardar o refresh token do IdP (selado) e, a cada refresh da Kumi, no máximo a cada 30 min, renová-lo no IdP; falha de `invalid_grant` encerra a sessão | Mais uma credencial do cliente guardada; o Google só dá refresh token com `access_type=offline` e consentimento; uma queda do IdP derruba as sessões, ou é ignorada e o controle vira opcional |
| C. SCIM de volta | Foi removido na `31`; é uma superfície inteira, com provisionamento, para resolver o desligamento |

---

## Ponto 8: lista de IPs e auditoria

- **Lista de IPs:** conferida no `finish`, depois de achar a pessoa e antes do código, com o IP da asserção. No refresh e no BFF, como hoje. Nos passos de MFA depois do SSO, a mesma checagem da fase A. Sem isenção para emergência.
- **Limites:** `sso/start` conta no limite por IP do `discover` (30/min). O `finish` conta como tentativa no limite por IP (20 em 5 min) quando falha. O bloqueio por email não se aplica ao SSO, porque não há senha a adivinhar; uma falha repetida do mesmo sujeito no `finish` é só trilha.
- **Trilha** (no tenant do provedor, com IP e user agent das asserções do início e do fim, `client=console` e o nome do provedor):
  - `signin.succeeded` com `amr` `fed ...`;
  - `signin.failed` com o motivo interno: `idp_error`, `idp_token_invalid`, `sso_email_unverified`, `sso_domain_unverified`, `sso_no_person`, `sso_link_conflict`, `ip_not_allowed`, `tenant_unavailable`;
  - `user.sso_linked`, `user.sso_unlinked`, `user.sso_email_changed`, `user.password_cleared`;
  - `signin.break_glass`, `signin.password_reset_skipped`;
  - `domain.claimed`, `domain.verified`, `domain.lost`, `domain.released`;
  - `policy.updated`, com `sso_policy`.

  Falha antes de saber o tenant (state errado, fluxo vencido) vai só para o log e a métrica do Kagi.

---

## Ponto 9: testes

- **IdP de teste:** `mock-oauth2-server` (NAV) em Testcontainers. É uma imagem pequena, fala OIDC com descoberta, JWKS, PKCE e `nonce`, e aceita claims por emissor (`hd`, `tid`, `oid`, `preferred_username`, `email_verified`, `amr`) por configuração JSON. Um Keycloak cobriria o mesmo a um custo de subida de dezenas de segundos e com realm a montar. Ele entra como módulo do `kumi-testkit`, se o Mado e o Kagi o usarem; senão, no `kagi/e2e`.
- **Kagi, unidade:** as regras de primeiro vínculo por tipo, em tabela (Google sem `hd`; Entra com `tid` errado ou com email fora do domínio do UPN; `oidc` sem `email_verified`); a conferência do id token (assinatura trocada, `kid` desconhecido, `nonce`, `iss`, `aud`, vencido); `sso_policy` com a limpeza de senhas e a proteção da última pessoa de emergência; domínios (normalização, público recusado, `lost` depois de três falhas, com o DNS por porta falsa).
- **Kagi, e2e (`-tags 'integration kumi'`):**
  - SSO completo pela API contra o IdP de teste, com o redirecionamento seguido pelo teste: `start`, login no mock, `finish`, TOTP e troca do código com DPoP e `resource`;
  - outra chave DPoP na troca é recusada;
  - segundo login pelo sujeito com outro email;
  - email de outro tenant recusado;
  - `state` reaproveitado recusado;
  - lista de IPs no `finish`;
  - `required` sem senha utilizável, e a pessoa de emergência entra pela senha com TOTP;
  - a política `optional` sai com `kumi_mfa`.
- **Mado:** unidade dos casos de uso e handlers (cookie `Lax` só no SSO, `state` comparado, sem chamada ao Kagi sem cookie). O e2e entra pelo console real contra o Kagi real e o mock: `discover` com SSO, botão, volta, MFA e console aberto.
- **Manual, antes de ligar no SaaS:** uma lista no PR da C1, feita contra um domínio de teste do Google Workspace e um diretório de teste do Entra. Cadastro do provedor com a URL de retorno, verificação do TXT, convite `sso`, primeiro login, login com email trocado no IdP, conta Google pessoal com o email do domínio recusada e conta de outro diretório do Entra recusada.

---

## Trade-offs

- **Callback no BFF vs. no Kagi:** o código do IdP passa pelo Mado, mas o Kagi continua sem rota de navegador, e o IP continua assinado. O código sozinho não serve sem o segredo e o verificador, que só o Kagi tem.
- **Vínculo pelo sujeito vs. email a cada login:** uma tabela e uma operação de desvincular compram contas que sobrevivem à troca de email e fecham o "nOAuth" do Entra.
- **Convite antes vs. criação no primeiro acesso:** mais trabalho do admin, em troca de o Kumi decidir quem entra, e não o IdP do cliente.
- **TOTP do Kagi depois do IdP:** um segundo fator a mais quando o IdP já pediu, em troca de uma regra de MFA só, que o Kagi viu acontecer.
- **Domínio verificado por DNS:** mais um passo para o admin, em troca de nenhum tenant roubar o login de outra empresa.

## Ataque à escolha

- **"Um `tenant-admin` comprometido liga o SSO para o próprio IdP e entra como qualquer pessoa do tenant."** Ele precisa de um domínio verificado e de pessoas com email nele. Com o IdP dele, só passa no primeiro vínculo de quem ainda não tem vínculo, e a pessoa precisa existir. Ele já criava pessoas e dava acesso (`kagi:users:write`). Trocar o provedor é `idp.updated` com step-up na trilha, e os vínculos do emissor antigo não servem ao novo.
- **"O cookie `Lax` abre CSRF."** Ele só existe entre o `start` e a volta, só serve ao `GET /bff/sso/callback` e só funciona com o `state` daquele fluxo. Nenhum outro cookie do console fica `Lax`.
- **"O domínio `lost` derruba o login de um cliente por um erro de DNS."** São três dias de falha seguida, com aviso desde a primeira. Quem tem senha (tenant `optional`) ou a marca de emergência continua entrando.
- **"Limpar as senhas ao ligar `required` é irreversível."** Volta com a recuperação ou com a senha temporária. A tela avisa antes, e a trilha registra cada pessoa.
- **"Dois segundos fatores irritam quem tem MFA no Entra."** O tenant pode pôr a MFA em `optional` e assumir o risco, como a `32` já permite, ou o dono abre a opção B do ponto 5.
- **"Até 8 h de sessão de quem saiu da empresa."** O tenant encurta a sessão; desligamentos sensíveis passam por desativar na Kumi, que é imediato. A opção B do ponto 7 fica desenhada.

## Consequências

- **Fica mais fácil:** um cliente com Google Workspace ou Entra entra sem senha da Kumi. A senha some de quem não precisa dela. O IdP é conferido de verdade (assinatura, `nonce`, diretório).
- **Fica mais difícil:** o admin cadastra e verifica domínios. O Kagi ganha duas tabelas, um laço de DNS e um cliente OIDC endurecido no `idp/`. O Mado ganha o primeiro cookie `Lax`.
- **Revisitar:** criação no primeiro acesso (pergunta 1), MFA do IdP (pergunta 2), conferência no IdP (pergunta 3), passkey (depois do SSO, `32`), vários provedores por tenant.

---

## Plano por fase

Antes de escrever código em qualquer repositório, ler 2 ou 3 irmãos do mesmo tipo no `develop` (caso de uso, operação huma, adaptador, porta, migração) e copiar as convenções: nomes, struct ou registro, como a implementação é escolhida e ligada.

### C0: domínios e IdP endurecido — M (cerca de 1 semana); **pode rodar antes de a fase B entrar**

Não toca `sign_in.go` nem as páginas hospedadas.
- **kagi:**
  - `tenant_domains` (migração, RLS), as operações `listIdentityDomains`, `claimIdentityDomain`, `verifyIdentityDomain`, `deleteIdentityDomain` e a `releaseTenantDomain` da plataforma, com a porta de DNS e o laço diário;
  - `federated_identities` (migração, RLS);
  - `idp/`: assinatura pelo JWKS, `nonce`, PKCE sempre, Google e Microsoft pelo cliente OIDC com emissor fixo, saída do goth;
  - `directory_id` obrigatório no tipo `microsoft`;
  - o IdP de teste em Testcontainers.
- **mado:** a aba Domínios em Segurança › Login único (SSO), com o TXT a copiar e o status.

### C1: login por SSO — M (cerca de 1,5 semana); **depois de a fase B entrar**

Mexe nos mesmos arquivos da fase B (`sign_in.go`, `kumi_console_signin.go`) e troca a URL de retorno que as páginas hospedadas usam.
- **kagi:**
  - `discover` por domínio;
  - `startSsoSignIn` e `finishSsoSignIn` em `identity/command/sign_in.go`, com as colunas novas de `sign_in_flows`;
  - o vínculo do ponto 2 e `DELETE /v1/users/{id}/federated-identities/{provider}`;
  - `initial_credential: sso`;
  - `ProviderRedirectURI` igual a `<origem do console>/bff/sso/callback`;
  - `dpop_jkt` no código, se ainda não estiver;
  - trilha e e2e.
- **mado:**
  - a chave DPoP no `StartSignIn`;
  - `POST /bff/sign-in/sso/start` e `GET /bff/sso/callback`, com o cookie `__Host-mado-sso`;
  - na tela de login, o botão do provedor e o link de emergência;
  - na página da pessoa, os vínculos (desvincular) e o aviso de email diferente;
  - e2e com o mock.
- **manual:** a lista do ponto 9.

### C2: SSO obrigatório — S (cerca de 3 dias); **depois de B e da C1**

Precisa da recuperação da fase B.
- **kagi:**
  - `sso_policy` na organização e `break_glass` no `User`;
  - `getSignInPolicy` e `updateSignInPolicy` com a limpeza das senhas e as proteções;
  - recuperação só para quem tem a marca;
  - TOTP sempre na emergência.
- **mado:** a política na página de SSO, com o aviso de quantas senhas saem, a marca de emergência na página da pessoa e "trocar senha" escondido em Minha conta.

### C3: conforme as respostas

Criação no primeiro acesso (S), MFA do IdP por provedor (S), conferência no IdP no refresh (M).

**Total:** C0 cerca de 1 semana, C1 cerca de 1,5, C2 cerca de 0,5. A C0 roda em paralelo à fase B.

**architecture — S.** Esta ADR, mais uma nota na `30` (fase C), na `32` (URL de retorno, ID do diretório obrigatório, coluna `sso_policy`) e na `29` (credencial `sso`).

---

## Perguntas abertas (só o dono decide)

1. **Quem entra pela primeira vez por SSO:**
   - só quem já foi convidado pelo admin (recomendado);
   - toda conta do domínio verificado, criada no primeiro login com um profile padrão escolhido pelo admin, nunca `tenant-admin`.
2. **MFA depois do SSO, com a política do tenant em `required`:**
   - sempre o TOTP do Kagi depois do IdP (recomendado; mantém a ADR 16 D4);
   - o admin pode ligar, por provedor, "confiar na MFA do IdP". Vale o `amr`/`acr` do Entra ou do `oidc`, nunca o do Google.
3. **Pessoa desligada no IdP com sessão aberta no console:**
   - a sessão vive até vencer (8 h, ou menos se o tenant encurtar), e o corte na hora é desativar a pessoa na Kumi (recomendado);
   - o Kagi guarda o refresh token do IdP e confere a conta no IdP a cada 30 min, encerrando a sessão se o IdP recusar;
   - SCIM de volta.

## Respostas (2026-12-18)

1. **Primeiro login por SSO:** só quem o admin já convidou (ADR 29). O SSO vincula a pessoa que já existe; não há criação no primeiro acesso.
2. **Segundo fator depois do SSO, com a política em `required`:** sempre o TOTP do Kagi depois do IdP. Não há opção de confiar na MFA do provedor; a ADR 16 D4 fica como está.
3. **Pessoa desligada no IdP com sessão aberta:** a sessão vive até vencer. O corte imediato é desativar a pessoa na Kumi. Não há checagem periódica no IdP nem SCIM.

## Status da implementação (2026-12-18)

- **C1 no Kagi:**
  - `discover` por domínio verificado, `POST /v1/sign-in/sso/start` e `/finish`;
  - o vínculo por `sub` (ou `oid`), ou na primeira vez por email confirmado no domínio verificado, só para quem foi convidado;
  - `federated_identities` (migração 00011), listar e desvincular;
  - `initial_credential: sso` e `ProviderRedirectURI` em `<origem do console>/bff/sso/callback`.
  - Uma recusa de `initial_credential: sso` responde `400` (o `ValidationFailed` da kumi-core), não o `422` do ponto 3.
- **C2 no Kagi:**
  - `GET` e `PUT /v1/sign-in-policy`, com a limpeza das senhas e `user.password_cleared`;
  - `PUT /v1/users/{id}/break-glass` e a proteção da última pessoa de emergência (`409`);
  - recuperação só para quem tem a marca, e TOTP sempre na emergência;
  - apagar o último provedor volta a política para `optional`.
- **Mado:**
  - a chave DPoP nasce no `StartSignIn`;
  - `POST /bff/sign-in/sso/start` responde JSON com a `authorize_url`, e a SPA navega até ela, porque um `fetch` não segue um 302 entre sites;
  - `GET /bff/sso/callback` com o cookie `__Host-mado-sso`, que é `Lax`;
  - as telas de login, da pessoa e da política.
- **Fica fora:**
  - a coluna `initial_credentials.channel` e o onboarding da plataforma com `sso`;
  - `KAGI_SSO_PREVERIFIED_DOMAINS`, que não está na lista da C1;
  - a lista manual do ponto 9.

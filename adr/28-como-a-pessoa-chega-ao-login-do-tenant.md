# 28: Como a pessoa chega ao login do seu tenant

- **Status:** Substituída pela ADR 30 em 2026-12-18. Só a mensagem única de login, feita na fase 1, continua valendo.
- **Data:** 2026-12-18
- **Base:** ADRs 19 e 24 (seções 6 e 13.5); achados do uso local do console (ADR 24, seção 13).
- **Ajusta:** `24` seções 6 e 13.5.
- **Emenda (2026-12-22, ADR 42):** `kagi:tenants:write` e `kagi:branding:read`, citados abaixo, não existem mais.
- **Conjunto:** as ADRs 26 a 29 respondem juntas aos pontos que ficaram abertos depois da seção 13 da ADR 24.

## Contexto

### O que existe hoje (lido no código)

- **Mado, entrada.** `web/src/router.tsx`: a rota `/t/$tenant` chama `/bff/me`; sem sessão, `goTo(buildLoginURL(params.tenant, ...))`. `internal/console/httpapi/routes.go` (`startLogin`) faz `ids.Parse(q.Get("tenant"))` e recusa qualquer coisa que não seja UUID (`tenant must be the tenant id`). `finishLogin` grava o cookie `mado_last_tenant` com o UUID. `web/src/routes/LandingPage.tsx` pede o ID cru e oferece o último tenant lembrado.
- **Mado, authorize.** `internal/console/command/login.go` monta o authorize com `client_id=<tid>.console` (`adapters/kagi/client.go`, `BuildAuthorizeURL`). Ou seja: **o BFF precisa do UUID antes de sair para o Kagi**; o apelido tem de ser resolvido no BFF.
- **Kagi, organização.** `kagi/kagi/identity/command/tenants.go` (`ensureIdentity`): a organização do Casdoor tem `DisplayName: tenant.ID.String()`, nome = UUID. App de console `<tid>.console` (`domain/identity.go`, `BuildConsoleApp`). Tabela `tenants` do Kagi (`kagi/kagi/migrations/identity/00001_identity.sql`): `id, status, status_version, provisioned_at` — nenhum nome, nenhum apelido.
- **Kagi, estado vindo do Kanri.** `PUT /v1/tenants/{tenant_id}` (`identity/httpapi/identities.go`, `applyTenantState`, escopo `kagi:tenants:write`) leva só `status`, `products`, `version`. Sem Kanri, o Kagi provisiona sozinho o tenant da plataforma (`ProvisionTenant`).
- **Kagi, login.** `routers/kumi.go`: `/login` sem tenant → 302 para `/login/<TENANCY_TENANT_ID>` (ADR 19 §1, que **rejeitou o seletor de tenant por enumeração**). `web/src/kumi/KumiApp.tsx`: `/login/:owner` com `owner` = UUID. O app de console aceita só o método `Password` (`adapters/casdoor/apps.go`); o campo aceita username ou email da organização.
- **Kagi, enumeração de conta já existente.** `object/check.go:354` responde `The user: <org>/<username> doesn't exist` (motivo `user-not-found`), diferente de senha errada (`password or code is incorrect`). Hoje a tela de login de cada tenant já diz se um email existe naquele tenant. Isso é independente desta decisão, mas pesa nela.
- **Kanri.** `kanri/migrations/kanri/00001_kanri.sql`: `tenants.name text NOT NULL`, nome comercial, sem unicidade. O registro publicado (`libs/kumi-tenancy/go/registry/record.go`, `Record`) não tem nome nem apelido.
- **Pessoas.** Usuários do Kagi são por organização: o mesmo email pode existir em vários tenants, com senhas e MFA diferentes. Não há identidade global.
- **ADR 24.** Seção 6 adiou `/t/acme` ("precisaria de um campo único no Kanri e de uma consulta sem login, que permite enumerar tenants"); 13.5 tornou `/t/<id>` a entrada oficial e descartou guardar email e tenant no Mado (seção 12: o Mado não guarda dado de negócio).

### Forças

1. **Venda isolada.** O Mado depende sempre do Kagi; do Kanri só no SaaS (`MADO_CONTRACT_SOURCE=kanri|file`). O Kagi precisa funcionar sem o Kanri. Uma solução que só funciona com o Kanri quebra o BYOC e o Kagi sozinho.
2. **Enumeração.** Endereço legível é adivinhável por natureza (Slack, Atlassian, Zendesk, Auth0 Organizations aceitam isso). O que não pode vazar é: quais pessoas existem, em quais tenants, e metadados do tenant (status, plano, nome comercial) por chamada sem login.
3. **Phishing.** Fluxos que mandam email com links precisam de links com origem fixa da instalação, nunca vinda da requisição. Apelidos antigos não podem ser reaproveitados por outro tenant (link antigo levaria a pessoa à tela de login de outro tenant, com a marca dele).
4. **Self-hosted**, sem dependência de serviço externo.
5. **Convenções.** Kagi: casos de uso em `identity/command`, portas em `domain`, adaptadores `casdoor`/`postgres`, operações registradas em `identity/httpapi` com `operation{id, scope, surface, errors}`. Mado: portas em `internal/console/domain/ports.go`, adaptador `adapters/kagi`, endpoints próprios só em `/bff/*`.

---

## Ponto A: endereço legível do tenant

### Opção A1: apelido no Kanri, replicado para o Kagi e para o registro

O Kanri ganha `tenants.handle` único; publica em `kanri.tenant.v1` (`Record.Handle`) e manda no `PUT /v1/tenants/{id}`. O Kagi guarda a réplica; o Mado resolve pelo Kagi ou pelo Kanri.

| Dimensão | Avaliação |
|---|---|
| Complexidade | Alta: três repositórios mais a lib `kumi-tenancy` e o schema do evento |
| Custo | Réplica com unicidade em dois lugares; corrida em renomeações cruzadas (A sai de `acme`, B entra em `acme`; o Kagi recebe B antes de A e viola a unicidade até o retry do reconciliador) |
| Escalabilidade | Boa |
| Familiaridade | Alta: é o mesmo caminho do `status` |

**Prós:** o operador escolhe o apelido no mesmo formulário de criação do tenant; um dono só no SaaS.
**Contras:** no BYOC e no Kagi sozinho o dono vira o arquivo `tenants.json` ou a configuração, então são três fontes por modo de venda; todo produto recebe um campo que só o login usa; o admin do cliente não pode trocar o próprio endereço sem passar pelo operador.

### Opção A2 (recomendada): apelido é do Kagi, como endereço da página de login

O apelido é um dado de **roteamento do login**, não comercial: fica no Kagi, ao lado da marca das páginas de login (ADR 14 §3, ADR 19 §3). O Kagi garante unicidade, reserva apelidos antigos e responde uma resolução mínima `apelido → tenant_id`. O Mado resolve pelo Kagi, que é a única dependência que ele sempre tem.

| Dimensão | Avaliação |
|---|---|
| Complexidade | Média: uma migração e quatro operações no Kagi; adaptador e cache no Mado |
| Custo | O operador define o apelido num segundo passo, depois que o Kanri provisiona o tenant no Kagi |
| Escalabilidade | Boa: uma linha por apelido, consulta por chave com cache no BFF |
| Familiaridade | Alta: mesmo padrão de `/v1/branding` |

**Prós:** funciona igual em SaaS, BYOC e Kagi sozinho; o Kagi também ganha `/login/acme`; o admin do cliente troca o endereço dele (como o "workspace URL" do Slack); nenhum produto nem o evento do registro mudam; nenhuma réplica.
**Contras:** o nome comercial (Kanri) e o apelido (Kagi) são dois campos diferentes, de donos diferentes; a tela de tenants da operação mostra o apelido lendo o Kagi; o ADR 24 §6 ("campo único no Kanri") é revisto.

### Opção A3: mapa apelido → ID no Mado

| Dimensão | Avaliação |
|---|---|
| Complexidade | Baixa |
| Custo | O Mado passa a guardar dado de cadastro |
| Escalabilidade | Boa |
| Familiaridade | Alta |

**Contras:** viola a seção 12 do ADR 24 (o Mado só guarda sessão); o Kagi sozinho não ganha nada; o endereço existiria só no console e não no login. **Descartada.**

### Regras do apelido (valem para A1 ou A2)

- **Formato:** `^[a-z0-9](?:[a-z0-9-]{1,38}[a-z0-9])$` (3 a 40 caracteres), só ASCII minúsculo (evita homóglifos), sem `--` (evita `xn--`), e nunca no formato de UUID (o parâmetro `/t/<x>` continua aceitando UUID sem ambiguidade). Gravado e comparado em minúsculas.
- **Palavras reservadas** (lista fixa no domínio do Kagi, ampliável): `admin, api, app, apps, assets, auth, bff, billing, callback, console, docs, help, kagi, kanri, kiroku, kumi, kura, login, logout, mado, nagare, oauth, platform, plataforma, root, security, settings, signin, signup, status, support, suporte, system, t, www`. A plataforma tem apelido próprio vindo da configuração, não desta lista.
- **Unicidade:** global na instalação, sobre apelidos atuais **e antigos**.
- **Renomear:** o antigo vira alias do mesmo tenant e continua resolvendo (o BFF redireciona para o atual). Fica reservado para sempre contra outros tenants; só o operador da plataforma libera um alias, explicitamente. Custo: alguns apelidos "queimados", aceitável. Limite de uma troca por dia por tenant, para não virar ferramenta de esconder phishing.
- **UUID continua valendo.** Links de convite antigos (`/t/<uuid>`, ADR 24 13.6) seguem funcionando; o SPA troca a URL para o apelido depois do login (`replace`).
- **Sem apelido:** o tenant funciona só por UUID, como hoje. O apelido é opcional.

### Enumeração no Ponto A (A2)

- `GET /v1/login-addresses/{handle}` no Kagi responde **só** `{tenant_id, handle}` (o `handle` atual, quando a chamada veio por um alias). Nada de nome, status, plano, marca.
- **Mesmo 404** para apelido inexistente, tenant suspenso, encerrado ou em provisionamento (o login falharia de qualquer forma; responder diferente revelaria o status).
- Limite por IP no Kagi e no BFF; `Cache-Control: public, max-age=60` no 200 e `max-age=10` no 404.
- O que sobra é inerente a endereço legível: saber que `acme` é cliente. O ADR 19 já trata o UUID e a página de login do tenant como públicos. Aceitar e documentar.

---

## Ponto B: entrar com email sem saber o tenant

### Opção B1: só o endereço e o último tenant (hoje), com o apelido de A

| Dimensão | Avaliação |
|---|---|
| Complexidade | Nenhuma além de A |
| Custo | Quem perdeu o link depende do admin ou do suporte |
| Escalabilidade | n/a |
| Familiaridade | Alta |

**Prós:** zero superfície nova. **Contras:** não atende ao pedido ("entrar com email sem saber o tenant").

### Opção B2 (recomendada): "Receber meus endereços por email" (email-first que sempre responde igual)

Padrão do "Find your workspaces" do Slack. A pessoa digita o email; a resposta é sempre a mesma ("se houver acesso com esse email, enviamos os endereços"); o Kagi, de forma assíncrona, procura o email em todas as organizações ativas e manda **um** email com a lista de tenants (nome de exibição da marca e link do console), ou nada se não houver conta. Depois a pessoa entra pelo link com email e senha, na tela do Kagi do tenant.

| Dimensão | Avaliação |
|---|---|
| Complexidade | Média: página no `kagi/web`, operação pública, consulta entre organizações, envio assíncrono, modelo de email |
| Custo | Precisa de provedor de email no nível da instalação (o da organização da plataforma); sem ele a opção fica oculta |
| Escalabilidade | Boa: uma consulta por email com índice, com limites |
| Familiaridade | Média: reaproveita o envio de recuperação de senha (ADR 19 item 7) |

**Prós:** não revela nada a quem não controla a caixa de email; resolve o "mesmo email em vários tenants" naturalmente (lista todos); fica no Kagi, então funciona para o Kagi vendido sozinho; não cria identidade global.
**Contras:** uma ida à caixa de email; vetor de bombardeio de email se mal limitado.

### Opção B3: descoberta por domínio do email (home realm discovery por domínio verificado)

O tenant registra e verifica (TXT no DNS) domínios como `acme.com.br`; o email digitado leva direto ao login daquele tenant com `login_hint`.

| Dimensão | Avaliação |
|---|---|
| Complexidade | Alta: verificação de domínio, revalidação, conflitos entre tenants |
| Custo | Não cobre email pessoal (gmail etc.) nem dois tenants com o mesmo domínio (holding e filial) |
| Escalabilidade | Boa |
| Familiaridade | Baixa |

**Prós:** um passo só para empresas com domínio próprio; revela só "domínio X é cliente", não pessoas. **Contras:** custo alto para cobertura parcial. Bom candidato para depois, quando houver SSO corporativo (IdP do tenant), que é onde ele mais rende.

### Opção B4: descoberta direta por email (email → lista de tenants na tela)

**Descartada:** enumeração de conta e de vínculo pessoa↔cliente para qualquer um, sem prova de posse do email.

### Opção B5: email e senha num formulário só, tentando em todas as organizações

**Descartada:** ambíguo quando o email existe em vários tenants com senhas diferentes; multiplica tentativas de credential stuffing por N organizações; o lockout por tenant vira oráculo; o MFA de cada organização é diferente. Só se resolve com identidade global.

### Opção B6: identidade global (uma pessoa, vários tenants)

**Descartada agora:** muda o modelo do Kagi (usuário por organização do Casdoor), a emissão (`tid` no token), o MFA e a auditoria. É uma decisão de produto própria; B2 não fecha essa porta.

---

## Análise de trade-offs

- **Dono do apelido:** o que decide é a força 1. O Kanri não existe em todo modo de venda; o Kagi existe sempre que existe login. O apelido serve para chegar ao login, então mora com o login. O custo de A2 é o segundo passo do operador e dois campos (nome comercial no Kanri, apelido no Kagi), que é a mesma separação que o Auth0 faz (`display_name` e `name` da organização).
- **Público vs credencial:** a resolução pública mínima é igual em risco a uma resolução por credencial do BFF, porque o próprio BFF reage de forma observável a `/t/<x>`. A credencial só traria uma chave a mais para o Mado no BYOC. A proteção real é a resposta mínima e uniforme e o limite de taxa.
- **Descoberta:** B2 troca um passo a mais (abrir o email) por nenhuma enumeração. B3 é complemento, não substituto.
- **Onde fica a página de B2:** no Kagi, não no Mado. O SPA do Mado não pode chamar o Kagi (CSP `default-src 'self'`, sem CORS); um `/bff/*` exigiria repassar o IP do cliente ao Kagi por um cabeçalho confiável e daria ao Mado um papel de identidade. Na origem do Kagi, a página tem o IP real para o limite de taxa, o captcha que o Kagi já tem e serve o Kagi vendido sozinho.
- **Origem dos links do email:** vem da configuração do Kagi (origem das `KAGI_CONSOLE_REDIRECT_URIS` do app de console, já configuradas), nunca da requisição. Assim a operação pública não vira gerador de email de phishing com a marca da Kumi.

## Decisão

1. **Ponto A: A2.** O apelido (`handle`) é do Kagi, opcional, único na instalação, com aliases reservados nas renomeações e resolução pública mínima. O Mado aceita `/t/<apelido>` e `/t/<uuid>`.
2. **Ponto B: B2**, sobre A. A raiz do console mantém "endereço da organização" e "último tenant", e ganha o link "Não sabe o endereço? Receba por email", que abre a página do Kagi. B3 fica para depois, junto do SSO corporativo. B4, B5 e B6 descartadas.
3. **Dependência do Kagi que esta decisão expõe:** a tela de login do tenant deixa de diferenciar "usuário não existe" de "senha errada" (`object/check.go:354`). Sem isso, B2 protege a descoberta e a tela de login continua enumerando dentro de cada tenant.

## Consequências

- **Fica mais fácil:** compartilhar o endereço do console (`console.<domínio>/t/acme`); o cliente que perdeu o link se recupera sozinho; o Kagi sozinho ganha `/login/acme` e "encontrar minhas organizações".
- **Fica mais difícil:** o operador define o apelido depois do provisionamento; o Kagi passa a ter uma operação pública que dispara email (precisa de limite, fila e monitoração).
- **Revisitar:** o ADR 24 §6 (dono do apelido) e 13.5 (entrada oficial passa a ser `/t/<apelido>` quando houver); o ADR 19 §1 ganha a página "encontrar minhas organizações" sem reabrir o seletor de tenant; B3 quando o SSO corporativo entrar.

---

## Esboço de implementação por repositório

### Kagi (`kagi/kagi/identity`), tamanho M

**Migração** `kagi/kagi/migrations/identity/00004_login_addresses.sql`:
```sql
CREATE TABLE tenant_handles (
    handle      text        PRIMARY KEY CHECK (handle = lower(handle)),
    tenant_id   uuid        NOT NULL REFERENCES tenants(id),
    is_current  boolean     NOT NULL,
    created_at  timestamptz NOT NULL DEFAULT now(),
    retired_at  timestamptz
);
CREATE UNIQUE INDEX tenant_handles_one_current ON tenant_handles (tenant_id) WHERE is_current;
```
Sem RLS por tenant nesta tabela (a resolução é anterior a saber o tenant), como o `outbox`; escrita só pelos casos de uso.

**Domínio** (`identity/domain`): `Handle` com `ParseHandle` (formato, reservadas, não-UUID), `ErrHandleTaken`, `ErrHandleInvalid`, `ErrHandleChangedRecently` em `errcodes`. Ação de auditoria `tenant.handle_changed` (alvo `tenant`).

**Casos de uso** (`identity/command`, no estilo de `tenants.go` e `settings.go`):
- `SetTenantHandle` (tenant atual, pelo admin) e `SetTenantHandleOf` (operador, para outro tenant): grava o novo como atual, aposenta o anterior como alias, audita.
- `ReleaseTenantHandle` (operador): libera um alias aposentado.
- `ResolveLoginAddress` (`identity/query`): apelido ou alias → `tenant_id` e apelido atual, só para tenant `active`.
- `SendOrganizationLinks`: grava um pedido no outbox/fila e responde; o worker procura usuários habilitados com aquele email em organizações ativas e envia um email com a lista. Sem conta, não envia nada.

**Operações** (`identity/httpapi`, registradas como as de `/v1/branding`):
| Operação | Método e caminho | Escopo | Observação |
|---|---|---|---|
| `getLoginAddress` | `GET /v1/login-address` | `kagi:branding:read` | apelido atual e aliases do tenant |
| `setLoginAddress` | `PUT /v1/login-address` | `kagi:branding:write` | pede `mfa` no `amr` (mudar o endereço é sensível) |
| `setTenantLoginAddress` | `PUT /v1/tenants/{tenant_id}/login-address` | `kagi:tenants:write` | só tenant da plataforma, como `applyTenantState` |
| `releaseLoginAddress` | `DELETE /v1/login-addresses/{handle}` | `kagi:tenants:write` | só alias aposentado |
| `resolveLoginAddress` | `GET /v1/login-addresses/{handle}` | público | `{tenant_id, handle}` ou 404 uniforme, limite por IP, cache curto |
| `requestOrganizationLinks` | `POST /v1/organization-links` | público | `{email}` → sempre 202; captcha do Kagi quando o limite apertar |

Escopo: reaproveitar `kagi:branding:*` (o endereço é parte das páginas de login) evita mexer nos profiles; a alternativa é um par novo `kagi:login-address:*`, a decidir.

**Login (`routers/kumi.go`, `web/src/kumi`)**: `/login/<apelido>` → 302 para `/login/<tid>` pelo mesmo filtro que já trata `/login`. Página nova `/find-organization` em `KumiApp.tsx` (campo de email, mensagem única, sem diferença de tempo). O link de `/login` sem tenant (ADR 19 §1) pode ganhar "Não é aqui? Encontre sua organização".

**Email:** modelo `organization_links` no mesmo mecanismo da recuperação de senha, com o provedor da organização da plataforma; lista `display_name` da marca de cada tenant (ou o apelido, ou "sua organização") e o link `<origem do console>/t/<apelido ou uuid>`. A origem vem das `KAGI_CONSOLE_REDIRECT_URIS`; sem ela (Kagi sozinho sem console), o link é a página de login do Kagi do tenant (`/login/<apelido>`).

**Limites:** por IP (ex.: 10/h em `requestOrganizationLinks`, 60/min em `resolveLoginAddress`) e por email (1 envio a cada 15 min, com hash do email, sem guardar o email em claro). Resposta imediata e processamento assíncrono garantem tempo uniforme.

**Bootstrap:** `KAGI_PLATFORM_TENANT_HANDLE` opcional para o tenant da plataforma (`ProvisionTenant`), aceito mesmo sendo palavra reservada.

**Fora do escopo, mas dependência registrada:** mensagem única para usuário inexistente e senha errada (`object/check.go:354`, `controllers/auth.go:848/913`).

### Kanri, tamanho zero

Nada. O nome comercial continua sendo do Kanri (ADR 24 13.2). Nenhuma mudança em `kanri.tenant.v1` nem no `PUT` para o Kagi.

### libs, tamanho zero

Nada no `kumi-tenancy`. O contrato do Kagi copiado em `mado/contracts/` é regenerado com as operações novas.

### Mado (`.wt/kum-129/mado`), tamanho S a M

- **Porta** em `internal/console/domain/ports.go`: `ResolveLoginAddress(ctx, handle) (LoginAddress, error)` na interface do Kagi; adaptador em `adapters/kagi/client.go` chamando `GET /v1/login-addresses/{handle}`.
- **Cache** no BFF: positivo 60 s, negativo 10 s, em memória e com tamanho limitado (mesmo espírito do cache de contrato de 60 s, seção 8).
- **`startLogin`** (`httpapi/routes.go`): `tenant` aceita UUID ou apelido; apelido resolvido antes de `StartLogin.Execute`; desconhecido → `/?login_error=unknown_address` (mesma mensagem para inexistente e inativo). `return_to` padrão `/t/<apelido atual>`.
- **`/bff/me`**: novo `tenant_handle` (opcional). Lido do Kagi uma vez por sessão (`GET /v1/login-address` com o token da sessão, ou resolução reversa se o profile não tiver `kagi:branding:read`; a decidir: guardar o apelido usado no login na sessão é o caminho mais simples e não depende de escopo).
- **SPA:** `router.tsx`, `tenantRoute.beforeLoad` compara `params.tenant` com `me.tenant_id` **ou** `me.tenant_handle`; se for outro tenant, vai ao login dele; se for o UUID do próprio tenant e houver apelido, `navigate({replace: true})` para o apelido. Todos os links internos usam o parâmetro atual, sem mudança.
- **Landing** (`LandingPage.tsx`): campo "Endereço da organização" (aceita apelido, UUID ou a URL colada inteira, extraindo o último segmento); "Continuar em <apelido>" para o último tenant; link "Não sabe o endereço? Receba por email" para `<emissor do Kagi>/find-organization`. Cookie `mado_last_tenant` passa a guardar o apelido quando houver.
- **Configurações do tenant:** tela "Endereço do console" (proxy de `getLoginAddress`/`setLoginAddress`, já coberto pelo proxy genérico; step-up pelo RFC 9470 se o Kagi responder assim, ou lista de antes da seção 7).
- **Operação:** `ops/TenantPage.tsx` mostra e define o apelido (`setTenantLoginAddress`), habilitado quando o tenant está provisionado no Kagi; `ClientPeoplePage` (13.6) devolve `login_url` com o apelido.
- **Testes:** tabela no `httpapi` (UUID, apelido, alias, desconhecido), SPA (canonicalização, landing), e2e com `/t/<apelido>` contra o Kagi real.

### architecture, tamanho S

Novo ADR (ou seção 13.9 do ADR 24 mais um ADR do Kagi) registrando A2 e B2, revisando o ADR 24 §6 e 13.5 e citando o ADR 19 §1.

## Tamanho total

**M a L**: Kagi M (migração, 6 operações, página, email assíncrono, limites), Mado S-M, architecture S, Kanri e libs zero. A pode sair antes de B; B depende de A só para links bonitos (funciona com UUID).

## Ataque à escolha

- **"A resolução pública enumera tenants."** Enumera apelidos adivinháveis, como qualquer endereço legível; não devolve nada além do UUID, que o ADR 19 já trata como público. Status não vaza (404 uniforme) e há limite de taxa.
- **"B2 bombardeia caixas de email."** Só envia para emails que têm conta; um envio por email a cada 15 min; limite por IP e captcha.
- **"O email de B2 vira modelo de phishing."** A origem do link é configuração do Kagi; o texto não leva nada digitado pela pessoa além do próprio email de destino.
- **"Alias reservado para sempre desperdiça nomes."** Desperdiça poucos; o operador libera quando tiver certeza. Reaproveitar sem controle entrega links antigos de um cliente à tela de login de outro.
- **"O operador precisa de dois passos."** Sim, e a tela de operação pode encadear os dois quando o Kagi confirmar o provisionamento; é o custo de não ter dois donos.

## Perguntas que só o dono do produto responde

1. **Quem escolhe o apelido:** só o operador na criação, ou também o admin do cliente depois (recomendado: os dois, com MFA para o admin)?
2. **Renomeação:** aliases reservados para sempre com liberação manual (recomendado) ou liberados depois de N dias?
3. **Apelido do tenant da plataforma:** qual (`kumi`, `plataforma`, outro) e se pode ficar fora da lista de reservadas?
4. **Escopo das operações de endereço:** reaproveitar `kagi:branding:*` ou criar `kagi:login-address:*`?
5. **B2 sem provedor de email na plataforma** (BYOC sem SMTP): esconder a opção (recomendado) ou mostrar uma mensagem "fale com o admin"?
6. **Conteúdo do email de B2:** mostrar o nome de exibição da marca de cada tenant (mais útil) ou só o apelido?
7. **Prioridade da dependência de enumeração na tela de login do Kagi** (`object/check.go:354`): entra junto (recomendado) ou em card separado?
8. **B3 (domínio verificado):** vale abrir card agora ou só junto do SSO corporativo?

## Respostas (2026-12-18)

- **Quem escolhe o apelido:** o operador, ao criar o tenant, e o admin do cliente depois, com MFA.
- **Alias antigo:** reservado para o mesmo tenant sem prazo; só o operador libera.
- **Tenant da plataforma:** apelido `kumi`.
- **Escopo:** novo, `kagi:login-address:read` e `kagi:login-address:write`, para não misturar com a marca do login.
- **BYOC sem SMTP:** a página "encontre sua organização" não aparece quando a instalação não tem email configurado.
- **Email da descoberta:** mostra o nome de exibição de cada tenant e o endereço.
- **Enumeração no login do Kagi:** corrigida junto, na fase 1: a mesma mensagem para pessoa inexistente e senha errada.
- **Descoberta por domínio verificado:** depois, junto com o SSO corporativo.

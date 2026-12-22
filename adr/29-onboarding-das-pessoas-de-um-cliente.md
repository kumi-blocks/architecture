# 29: Onboarding das pessoas de um cliente: credencial inicial, operação da plataforma no tenant e confiança do console

- **Status:** Aceito em 2026-12-18 (KUM-129), com as respostas no fim
- **Data:** 2026-12-18
- **Base:** ADRs 03 (D8), 16, 21, 24 (seções 2, 7, 12 e 13.6) e 25; achados do uso local do console (ADR 24, seção 13).
- **Emenda (2026-12-22):** a rota `POST /v1/tenants/{id}/admin-apps` foi removida do Kagi. Onde o texto abaixo a cita como existente, vale esta emenda.
- **Emenda (2026-12-22, fase 0 da ADR 42):** o onboarding (criar, reemitir e cancelar) vale só até alguém concluir um login no tenant, por senha ou por SSO. Depois disso o Kagi responde 409 (`KAGI-0047`, `tenant_entered`), e a primeira entrada fica gravada de vez em `tenants.entered_at`. Onde o texto abaixo diz outra coisa, vale esta emenda.
- **Emenda (2026-12-22, fase 2 da ADR 42):** o convite por email substitui o ponto B inteiro. As rotas são `/v1/tenants/{tenant_id}/invitations`, com o escopo `kagi:tenants:invite`, só para uma pessoa da plataforma com o segundo fator recente. O convidado é sempre `tenant-admin` e escolhe a senha pelo link, e o operador não vê link nem senha. As rotas `onboarding/people`, a senha temporária dada pela plataforma e o escopo `kagi:tenants:onboard` saíram do Kagi, e `kagi:tenants:write` foi dividido. A credencial inicial de uma pessoa criada pelo próprio tenant (ponto A) continua valendo.
- **Ajustado por:** `42` seção 5 (convite por email, já valendo; segundo operador e contato de recuperação, ainda não).
- **Ajusta:** `24` seção 13.6 e a tabela de dependências.
- **Conjunto:** as ADRs 26 a 29 respondem juntas aos pontos que ficaram abertos depois da seção 13 da ADR 24.

## Contexto

### O que existe hoje (lido no código)

**Mado (branch `kum-129-mado`, `.wt/kum-129/mado`)**
- `internal/console/command/create_client_person.go`: só área da plataforma, exige MFA na sessão, só `tenant-admin` ou `auditor`, gera senha de 20 caracteres (`generatePassword`) e a devolve ao operador uma vez.
- `internal/console/adapters/kagi/people.go` (`People.CreateTenantPerson`): com o token do operador faz `POST /v1/tenants/{id}/admin-apps` → recebe `client_id` + `client_secret` de um app M2M com **todos os escopos de `tenant-admin`** → `client_credentials` pedindo `kagi:users:write kagi:apps:write` → `POST /v1/users` → `DELETE /v1/apps/{id}`. Sem transação: falha no meio deixa um app admin vivo no tenant do cliente, com segredo que passou pela memória do BFF.
- Rota `/bff/platform/tenants/{tenant_id}/people` (`internal/console/httpapi/routes.go`), tela `web/src/routes/ops/ClientPeoplePage.tsx`.
- Step-up: `internal/console/adapters/openapi/catalog.go` (`needsMFA`) marca permissões de dinheiro e de ciclo de vida; `proxy/proxy.go` recusa sem MFA.
- `config/local.env` linha 3: "The console app of each tenant must trust MADO_PUBLIC_ORIGIN/bff/jwks". Os testes (`tests/integration/e2e_kagi_test.go` ~l.247) fazem `UPDATE application SET federated_credentials = ... WHERE client_id = '<tid>.console'` direto no banco do Casdoor.

**Kagi (`kagi/kagi`, `develop`)**
- `identity/command/tenants.go`: `ensureIdentity` → `ensureApps` cria o console (`domain.BuildConsoleApp`, segredo aleatório que ninguém recebe) e o app `admin`. `ensureApp` **só cria quando falta**; um app existente nunca é atualizado. `ProvisionTenant` roda na subida só para o tenant da plataforma; `ApplyTenantState` (PUT do Kanri) chama `ensureIdentity` para os outros. `ReconcileProfiles` já é o precedente de "reconciliar todos os tenants provisionados na subida".
- `identity/adapters/casdoor/apps.go` (`AddApp`/`applyApp`): console com `authorization_code`+`refresh_token`, `TokenFields` só com escopos, `tid` como atributo estático do app (o `tid` do token vem do app).
- `object/oauth_dcr.go` `setPrivateKeyJwtCredential` / `getPrivateKeyJwtCredential`: `private_key_jwt` é guardado como `FederatedCredential{Issuer: clientId, Subject: clientId, JwksUri}`; `object/token_oauth_util.go` `ValidateClientAssertion` já valida. `Application.TokenEndpointAuthMethod` existe. A DCR exige `https` no `jwks_uri`.
- `identity/command/apps.go` `CreateAdminApp`: confere `caller == PlatformTenantID`, alvo provisionado e ativo, audita **no tenant alvo** (`tenant.admin_app_created`). É o precedente de "operação de plataforma num tenant".
- `identity/command/users.go` `CreateUser`: senha vem do chamador, `NeedUpdatePassword` nunca é marcado. Vale tanto para o operador quanto para o `tenant-admin` do próprio cliente.
- O fork do Casdoor já tem: `User.NeedUpdatePassword` (`object/user.go`), recusa de token enquanto pendente (`object/check.go` l.604, `IsSigninPending` em `object/organization.go`), página `web/src/pages/auth/UpdatePasswordPage.tsx` acionada pelo `LoginPage` (`RequiredUpdatePassword`), e MFA obrigatório na organização (`MFARequired: true` em `ensureIdentity`) que força o cadastro do segundo fator no primeiro login. `PasswordExpireDays` é por organização (não serve para "senha temporária").
- Convites: `object/invitation.go` é o convite de **auto-cadastro** do Casdoor (código + página de signup). O console tem `DisableSelfSignup = true` e os profiles/escopos do Kagi não passam pelo signup: não serve sem reescrever o fluxo.
- Mensageria (`identity/command/settings.go`): provedor de email/SMS **por tenant**, configurado pelo `tenant-admin` do próprio cliente; recuperação de senha só liga com provedor. Um tenant recém-criado **não tem email**. Em self-hosted não há canal de email garantido.
- Catálogo (`identity/adapters/catalog/scopes.yaml`): `kagi:tenants:write` (aplicar estado + criar admin app). `platform-operator` não tem escopo de pessoas de outro tenant.
- Auditoria: `user.created`, `user.disabled`, `user.mfa_reset`, `tenant.admin_app_created`, `password_recovery.updated`... (`identity/domain/audit.go`), indo para o Kiroku (ADR 25).

**Princípios que pesam**
- ADR 03 D8: "Não existe credencial de plataforma que aja em qualquer tenant."
- ADR 24: o operador nunca vê dado de cliente, sem personificação; o Mado não muda serviço e não guarda cadastro de pessoa (seção 12).
- Cada módulo vendido sozinho: o Kagi tem de funcionar sem Mado e sem Kanri; o Mado no BYOC não tem área de plataforma.

### Forças
1. O operador hoje sabe uma senha que não expira e não precisa ser trocada: pode entrar como o admin do cliente a qualquer momento.
2. O caminho do BFF cria e destrói uma credencial com poder de `tenant-admin` no tenant do cliente, sem atomicidade.
3. Nenhum tenant novo entra no console sem SQL manual.

---

## Ponto A: credencial inicial

### Opção A1: Manter (senha gerada pelo Mado, mostrada uma vez, sem expiração)
| Dimensão | Avaliação |
|---|---|
| Complexidade | Nenhuma |
| Custo | Zero agora; risco permanente |
| Escalabilidade | Igual |
| Familiaridade | Total |

**Prós:** já existe. **Contras:** operador conhece credencial permanente de um cliente (viola o espírito do D8); senha trafega Mado → Kagi; nada obriga troca; o mesmo defeito vale para o `tenant-admin` criando colegas.

### Opção A2: Senha temporária gerada pelo Kagi, troca obrigatória no primeiro login, com expiração
Kagi gera a senha, marca `NeedUpdatePassword`, grava `temporary_password_expires_at` (TTL configurável, ex. 72 h) e devolve a senha **uma vez** na resposta. O primeiro login leva à `UpdatePasswordPage` e, em seguida, ao cadastro de MFA (já obrigatório na organização). Senha temporária vencida: login recusado com mensagem "peça uma nova".
| Dimensão | Avaliação |
|---|---|
| Complexidade | Baixa/Média: um campo, uma checagem no sign-in, um flag no `CreateUser` |
| Custo | S–M no Kagi; Mado remove código |
| Escalabilidade | Sem impacto |
| Familiaridade | Alta: o fork já tem `NeedUpdatePassword` e a página |

**Prós:** funciona em qualquer instalação, sem email; reaproveita o fork; credencial do operador morre na primeira troca ou no prazo; serve também para o `tenant-admin`. **Contras:** o operador ainda vê a senha temporária e, dentro do prazo, pode usá-la antes da pessoa (risco residual, detectável: a pessoa não consegue entrar e a trilha mostra); precisa de hook no sign-in do fork para o prazo.

### Opção A3: Convite do Kagi (link único com expiração; a pessoa define senha e MFA)
Pessoa criada sem senha e desabilitada até aceitar; Kagi guarda `hash(token)`, prazo e uso único; página nova no `kagi/web` "definir senha"; envio por email do tenant (ou da plataforma).
| Dimensão | Avaliação |
|---|---|
| Complexidade | Média/Alta: tabela, página, fluxo, canal de envio |
| Custo | M–L no Kagi + `kagi/web` |
| Escalabilidade | Sem impacto |
| Familiaridade | Média: o `Invitation` do Casdoor é de signup e não encaixa |

**Prós:** com email entregue direto à pessoa, o operador **nunca** conhece a credencial; padrão de mercado. **Contras:** sem canal de email (tenant novo, self-hosted sem SMTP) o link volta para o operador e o ganho de segurança sobre A2 é nulo; mais superfície (página pública com token).

### Análise
O que tira o operador do caminho é o **canal fora de banda**, não o formato (senha ou link). Sem email garantido, A3 degrada para "link mostrado ao operador", que tem o mesmo risco de A2 com muito mais código. A2 resolve a parte que vale sempre (não expira, não força troca, senha gerada fora do Kagi) e é a base em que A3 se apoia depois (o "link" vira só outra forma de entregar o primeiro acesso).

### Decisão A
**A2 agora; A3 como extensão quando houver canal de email**, sem jogar fora A2:
- `POST /v1/users` (e a operação de plataforma do ponto B) passam a aceitar `"initial_credential": "temporary_password"` (padrão) e respondem `temporary_password` + `temporary_password_expires_at` **uma vez**. O campo `password` continua aceito só para automação do próprio tenant (com `temporary: true` opcional) — decidir se deprecia (pergunta aberta).
- Em seguida (card próprio): `"initial_credential": "email_invite"` aceito só se o tenant (ou a plataforma, ver pergunta) tiver provedor de email; aí nada volta ao chamador.

---

## Ponto B: tela de pessoas de clientes na plataforma

### Opção B1: Manter só criar, pelo app temporário do BFF
| Dimensão | Avaliação |
|---|---|
| Complexidade | Média (já feita) |
| Custo | Zero; dívida de segurança |
| Escalabilidade | 4 chamadas por pessoa, sem transação |
| Familiaridade | Já está no código |

**Prós:** nenhum serviço muda. **Contras:** um app com escopos completos de `tenant-admin` existe por segundos no tenant do cliente e o segredo passa pelo BFF; falha entre o `POST /admin-apps` e o `DELETE` deixa o app vivo (sem compensação); a trilha do cliente mostra "admin app criado/apagado" em vez de "a plataforma criou a pessoa X"; o Mado vira orquestrador de identidade (contra a seção 12 do ADR 24); não dá para evoluir para convite.

### Opção B2: API de plataforma ampla `/v1/tenants/{id}/users` (`kagi:tenants:people:write`): listar, criar, desabilitar, resetar MFA, reenviar
| Dimensão | Avaliação |
|---|---|
| Complexidade | Média |
| Custo | M no Kagi, M no Mado |
| Escalabilidade | Boa |
| Familiaridade | Reaproveita os comandos de usuário existentes |

**Prós:** uma chamada, atômica, auditada no Kagi; tela completa de suporte. **Contras:** é exatamente a "credencial de plataforma que age em qualquer tenant" que o D8 proíbe; listar a equipe é dado de cliente (contra o ADR 24); reset de MFA/desabilitar uma pessoa existente do cliente é poder de tomada de conta sem consentimento; exige modelo de consentimento/acesso de suporte que não existe.

### Opção B3: API de plataforma estreita de **onboarding** `/v1/tenants/{id}/onboarding/...` (`kagi:tenants:onboard`)
Só o que a plataforma mesma iniciou: criar uma pessoa `tenant-admin`/`auditor` com credencial inicial do ponto A, listar **só os convites que a plataforma emitiu** (status pendente/concluído/vencido), reemitir a credencial temporária ou cancelar **enquanto o primeiro acesso não foi concluído**. Depois do primeiro login, a pessoa é do cliente e a plataforma não a vê nem mexe.
| Dimensão | Avaliação |
|---|---|
| Complexidade | Média |
| Custo | M no Kagi; S no Mado (remove código, tela vira lista + ações) |
| Escalabilidade | Uma chamada atômica por ação |
| Familiaridade | Mesmo padrão de `CreateAdminApp` (caller = tenant da plataforma, auditoria no alvo) |

**Prós:** acaba o app temporário e o segredo no BFF; atômico e auditado nos dois tenants; menor privilégio (não lê nem altera pessoa ativa do cliente); compatível com D8 por ser uma exceção nomeada e limitada a onboarding, como o `admin-apps` era; resolve o "cliente perdeu o único admin" sem tocar na conta antiga: a plataforma cria **outro** admin e o cliente desativa o antigo (deixou de valer em 2026-12-22: ver a emenda no topo). **Contras:** precisa guardar quem iniciou e o estado do primeiro acesso; recuperação de conta existente fica fora (decisão consciente).

### Análise
B2 entrega mais tela, mas inverte o princípio de que a plataforma não vê nem age no cliente. B1 é o pior dos dois: poder total de `tenant-admin` em trânsito para fazer uma coisa pequena. B3 dá ao operador exatamente o que ele precisa para destravar um cliente (criar, ver se o convite foi aceito, reemitir) com o menor poder possível, e põe a regra no dono da identidade (ADR 02: o produto é dono da autorização).

### Decisão B
**B3.** O BFF deixa de orquestrar: a tela chama a operação do Kagi pelo proxy genérico (`/api/kagi/v1/tenants/{id}/onboarding/...`), com step-up no Mado (nova permissão em `needsMFA`) e `amr=mfa` conferido no Kagi (defesa em profundidade, como o Kanri faz com `KANRI-0003`). `CreateClientPerson`, `adapters/kagi/people.go` e `/bff/platform/tenants/{id}/people` são removidos. `POST /v1/tenants/{id}/admin-apps` foi removida em 2026-12-22. Listar/desabilitar/resetar MFA de pessoas ativas do cliente: **não** — é do `tenant-admin` do cliente. Acesso de suporte com consentimento fica fora deste ADR (pergunta aberta).

---

## Ponto C: confiança do console por tenant

### Opção C1: Configuração de plataforma no Kagi (`KAGI_CONSOLE_JWKS_URI`) aplicada pelo provisionamento e reconciliada
| Dimensão | Avaliação |
|---|---|
| Complexidade | Baixa |
| Custo | S no Kagi |
| Escalabilidade | Um registro por app de console; reconciliação paginada na subida |
| Familiaridade | É o que o ADR 24 §2 já escolheu; mesmo padrão de `KAGI_CONSOLE_REDIRECT_URIS` e `ReconcileProfiles` |

**Prós:** sem novo canal nem API; Kagi sozinho continua funcionando (variável vazia = console com segredo como hoje); o operador de instalação define quem é o console, como já define as redirect URIs. **Contras:** trocar o console (outra URL) exige reconciliar todos os tenants; o Kagi precisa alcançar o `jwks_uri` (cache e timeout).

### Opção C2: O Kanri passa o `jwks_uri` no `PUT /v1/tenants/{id}`
| Dimensão | Avaliação |
|---|---|
| Complexidade | Média |
| Custo | S–M em Kanri e Kagi |
| Escalabilidade | Igual |
| Familiaridade | Baixa: o Kanri não sabe nada de console |

**Prós:** um lugar só para dados por tenant. **Contras:** acopla Kanri ao Mado; no Kagi sem Kanri (BYOC só Kagi + Mado) não há quem passe; é configuração de instalação disfarçada de estado de contrato (ADR 21).

### Opção C3: O Mado se registra por API em cada tenant (estilo DCR, `PUT /v1/tenants/{id}/console-client`)
| Dimensão | Avaliação |
|---|---|
| Complexidade | Média/Alta |
| Custo | M no Kagi, M no Mado (consumidor de `kanri.tenant.v1` ou job) |
| Escalabilidade | Corrida entre criação do tenant e registro |
| Familiaridade | Baixa |

**Prós:** o Mado é dono da própria chave. **Contras:** o Mado ganharia credencial de plataforma para mexer no app de console de qualquer tenant (contra D8) e passaria a consumir eventos; no BYOC sem área de plataforma, quem chama?

### Opção C4: Um cliente de console único para a plataforma
| Dimensão | Avaliação |
|---|---|
| Complexidade | Alta |
| Custo | L no fork |
| Escalabilidade | Ótima |
| Familiaridade | Baixa |

**Prós:** uma configuração. **Contras:** no fork o app pertence a uma organização e o `tid` sai do atributo estático do app (`applyApp`); um cliente multi-organização muda o modelo de `tid`, o login por tenant, o branding/IdP por tenant (ficam no app de console) e o logout. Desproporcional.

### Decisão C
**C1**, completando o que o ADR 24 §2 deixou como dependência:
- `KAGI_CONSOLE_JWKS_URI` (opcional). Com valor: o app de console é criado/atualizado com `TokenEndpointAuthMethod=private_key_jwt`, `FederatedCredentials=[{issuer=<tid>.console, subject=<tid>.console, jwksUri}]` e **sem segredo utilizável** (segredo vazio ou recusado). Sem valor: comportamento atual.
- `ensureApp` ganha "garantir confiança do console" para app existente (hoje só cria), chamado por `ensureIdentity` (cobre tenant novo via `ApplyTenantState`) e por um `ReconcileConsoleTrust` na subida, igual ao `ReconcileProfiles` (cobre tenants antigos e troca de URL).
- Validação: `https` obrigatório, exceto quando o `KAGI_ISSUER` é `http` (desenvolvimento), espelhando a regra da DCR.

---

## Trade-offs consolidados
- **Segurança vs. dependência de email:** escolhemos o que funciona sem canal (A2) e deixamos o canal como melhoria (A3), em vez de bloquear tudo por SMTP.
- **Conveniência do suporte vs. D8:** B3 abre mão de "ver e consertar a equipe do cliente" para manter a plataforma fora dos dados do cliente; o cliente que perdeu o admin recebe um admin novo (até 2026-12-22; ver "Admin perdido" nas respostas).
- **Mado fino vs. mudanças em serviço:** as três decisões movem regra para o Kagi (dono da identidade) e **removem** código do Mado; o ADR 24 já previa isso como dependência.

## Consequências
- Mais fácil: tenant novo entra no console sem SQL; uma chamada atômica por pessoa; trilha do cliente mostra "a plataforma criou X" com o operador como autor; o `tenant-admin` também passa a criar colegas com senha temporária.
- Mais difícil: o Kagi ganha estado de onboarding e um hook de sign-in no fork (manter na atualização do upstream); trocar a URL do console exige reiniciar o Kagi com a nova variável.
- Revisitar: convite por email (A3) quando houver canal; acesso de suporte com consentimento do cliente; deprecar `password` livre no `POST /v1/users` e o uso de `admin-apps` pelo console; os testes do Mado deixam de escrever `federated_credentials` no banco.

---

## Plano de implementação por repositório

### kagi (`kagi/kagi`) — L no total (A2 S/M, B3 M, C1 S)
**C1**
- `platform/bootstrap/config.go`: `ConsoleJWKSURI string env:"KAGI_CONSOLE_JWKS_URI"`, validação https/http-dev; passar a `domain.Settings`.
- `identity/domain/identity.go`: `App.ClientJWKSURI`; `BuildConsoleApp(..., jwksURI)`.
- `identity/adapters/casdoor/apps.go` `applyApp`: para console com `ClientJWKSURI`, `TokenEndpointAuthMethod="private_key_jwt"`, credencial federada `issuer=subject=ClientID()`, segredo zerado; reaproveitar a mesma forma de `setPrivateKeyJwtCredential` (extrair helper no `object` se necessário).
- `identity/command/tenants.go`: `ensureApp` → se existe e é console, `UpdateApp` quando a confiança diverge; novo `ReconcileConsoleTrust` (paginado como `ReconcileProfiles`), ligado na subida em `platform/bootstrap/start.go`.
- Auditoria: `console.trust_updated` (sistema, worker) no tenant.
- Testes: unit de `applyApp`/`ensureApp`; e2e `login_pages_integration_test.go` com assertion assinada por chave de teste.

**A2**
- Migração `migrations/identity/00004_initial_credentials.sql`: tabela `initial_credentials (tenant_id, user_id, issued_by_tenant, issued_by_subject, channel, expires_at, completed_at, revoked_at, created_at)` com RLS por `tenant_id` como as outras. Serve a A2 e a B3.
- `identity/domain`: `InitialCredential`, TTL em `Settings` (`KAGI_TEMPORARY_PASSWORD_TTL`, padrão 72h).
- `identity/command/users.go`: `CreateUser` gera a senha (mover o gerador com classes de caracteres do Mado para cá, respeitando `CheckPassword`), marca `NeedUpdatePassword` (campo novo em `domain.User`/`AddUser`), grava `initial_credentials`, devolve a senha uma vez. Contrato: `initial_credential` no corpo, `temporary_password`/`temporary_password_expires_at` na resposta; `password` explícito continua (pergunta aberta).
- Fork: no caminho de sign-in por senha (onde `IsSigninPending`/`NeedUpdatePassword` é checado), recusar quando há `initial_credentials` aberta e vencida; marcar `completed_at` quando a troca acontece (hook no update de senha que limpa `NeedUpdatePassword`). Mensagem i18n no `kagi/web` (`UpdatePasswordPage`/`LoginPage`): "Sua senha temporária venceu; peça uma nova a quem te cadastrou".
- Eventos/auditoria: `user.created` com `initial_credential=temporary_password`; `user.initial_credential_completed`; `user.initial_credential_expired` (ao recusar).

**B3**
- Catálogo `scopes.yaml`: `kagi:tenants:onboard` ("Create the first people of a customer tenant and follow their first sign-in (platform operators only)"), no profile `platform-operator`.
- Endpoints (huma, `identity/httpapi/identities.go`, `registerTenants`), todos com caller = tenant da plataforma, alvo provisionado e ativo, `amr` com `mfa` (novo erro `KAGI-00xx step_up_required` 403), auditoria no alvo **e** no tenant da plataforma:
  - `POST /v1/tenants/{tenant_id}/onboarding/people` — cria pessoa `tenant-admin`|`auditor` (nunca `platform-operator`), responde `temporary_password` uma vez. 201, `409` para username repetido (corrige o 500 da tabela de dependências do ADR 24).
  - `GET /v1/tenants/{tenant_id}/onboarding/people` — só pessoas com `initial_credentials.issued_by_tenant = plataforma`: id, username, profile, status (`pending|completed|expired|revoked`), `expires_at`, quem emitiu. Sem email/nome depois de `completed` (pergunta aberta).
  - `POST /v1/tenants/{tenant_id}/onboarding/people/{user_id}/reissue` — só se `pending|expired` e enquanto ninguém entrou no tenant (emenda de 2026-12-22): nova senha temporária, prazo novo, a anterior invalida.
  - `POST /v1/tenants/{tenant_id}/onboarding/people/{user_id}/revoke` — só se `pending|expired` e enquanto ninguém entrou no tenant (emenda de 2026-12-22): desabilita a pessoa.
- Comandos: `CreateOnboardingPerson`, `ReissueInitialCredential`, `RevokeInitialCredential` em `identity/command/onboarding.go`; query em `identity/query`. Ler 2-3 comandos irmãos (`apps.go`, `users.go`, `tenants.go`) antes, para manter `change`/`finish`/`startSpan`.
- `api/openapi/kagi.v1.yaml` regenerado (`TestCommittedSpec`).

### mado (`.wt/kum-129/mado`) — S/M
- Remover `command/create_client_person.go` (+ teste), `adapters/kagi/people.go`, a rota `/bff/platform/tenants/{id}/people` e o `onboardingScopes`.
- `make contracts` com o novo `kagi.v1.yaml`; tipos da SPA regenerados.
- `adapters/openapi/catalog.go`: incluir `kagi:tenants:onboard` nas permissões que pedem step-up.
- `web/src/routes/ops/ClientPeoplePage.tsx`: escolhe tenant → lista de convites da plataforma (status, vence em) → "Cadastrar pessoa" (diálogo, mostra senha temporária + link `/t/<id>` uma vez, com aviso de prazo) → ações "Reemitir" e "Cancelar" só para pendente/vencido. i18n `en` (e `pt` quando ligado).
- Testes: tirar o `UPDATE application SET federated_credentials` de `tests/integration/e2e_kagi_test.go` e subir o Kagi de teste com `KAGI_CONSOLE_JWKS_URI=<mado>/bff/jwks`; `config/local.env` e docs de dev.
- ADR 24: marcar 13.6 como substituída e atualizar a tabela de dependências.

### kagi/web — S
- Mensagens de senha temporária vencida e de troca obrigatória (a página já existe). Na tela de usuários do próprio tenant (no console do Mado, `routes/org`), o `tenant-admin` passa a ver "senha temporária, vence em" ao criar colega.

### architecture — S
- Este ADR e emenda no 24 (13.6 e tabela de dependências) e no 03 D8 (exceção nomeada: `onboarding`).

### kanri, libs — nada
- O Kanri continua só aplicando estado. `kumi-auth` não muda (step-up continua no Mado + `amr` no Kagi).

### Ordem sugerida
1. C1 (destrava o console para todo tenant novo; menor e independente).
2. A2 no `POST /v1/users` (beneficia também o `tenant-admin`).
3. B3 + migração do Mado (remove o app temporário).
4. A3 (convite por email) em card separado, quando o canal estiver decidido.

---

## Perguntas abertas (só o dono decide)
1. **Prazo da senha temporária:** 72 h está bom? Configurável por instalação basta, ou por tenant (política de senha)?
2. **`password` livre no `POST /v1/users`:** manter para automação do próprio tenant, ou obrigar sempre senha temporária gerada pelo Kagi?
3. **Email da plataforma para onboarding:** quando o tenant novo não tem provedor, o Kagi pode usar o provedor de email do **tenant da plataforma** para mandar o convite (A3)? Isso faz a Kumi enviar email em nome do cliente.
4. **Recuperar admin existente:** confirmar que a resposta ao "cliente perdeu o único admin" é criar outro admin (B3), sem reset de senha/MFA de conta existente. Ou vocês querem um acesso de suporte com consentimento do cliente (outro ADR)?
5. **O que a lista do onboarding mostra depois do primeiro acesso:** só "concluído" (sem nome/email) ou nada (a linha some)?
6. **`POST /v1/tenants/{id}/admin-apps`:** manter para automação ou deprecar quando B3 existir? (Removida em 2026-12-22.)
7. **Instalações já existentes:** a reconciliação de C1 na subida pode trocar o segredo do app de console de todos os tenants de uma vez (ninguém o usa hoje), ou alguém depende dele?

## Respostas (2026-12-18)

- **Tela da plataforma:** só os convites que a plataforma emitiu, até o primeiro acesso. A equipe ativa do cliente continua fora do alcance da Kumi (ADR 24, 13.6).
- **Prazo da senha temporária:** 72 h, configurável por instalação.
- **`password` em `POST /v1/users`:** continua para a automação do próprio tenant.
- **Convite por email:** fica para depois, em card próprio; usará o email da instalação quando existir.
- **Admin perdido:** recupera-se criando um admin novo pela plataforma; não há acesso de suporte. **Mudou em 2026-12-22:** depois que alguém entra no tenant, a plataforma não cria outro admin. Por ora, a Kumi não recupera o cliente cujo único admin perdeu o acesso. Está planejado um contato de recuperação, que o próprio cliente cadastra antes.
- **Lista depois do primeiro acesso:** o convite fica como "ativado", com a data, e sem ações.
- **`admin-apps`:** removida em 2026-12-22. A resposta de 2026-12-18 a mantinha para automação, mas ela dava a um operador o segredo de um app com o `tenant-admin` inteiro dentro do cliente. A automação do cliente usa os apps que o admin dele cria.
- **Até quando vale o onboarding (2026-12-22):** criar, reemitir e cancelar valem até a primeira entrada de qualquer pessoa no tenant, por senha ou por SSO, e depois respondem 409 (`KAGI-0047`), mesmo que essa pessoa seja desativada ou removida. Os atos ficam nas duas trilhas, a do cliente e a da Kumi.
- **Segredo dos apps de console:** nada depende dele (o Mado usa `private_key_jwt`), então a reconciliação pode trocá-lo.

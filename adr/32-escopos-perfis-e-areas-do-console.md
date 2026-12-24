# 32: Escopos, profiles e áreas do console

- **Status:** Aceito em 2026-12-18 (KUM-129), com as respostas no fim
- **Data:** 2026-12-18
- **Base:** ADRs 03 (D1, D8), 14, 16 (D1), 24 (seções 7, 8 e 13), 25 (seção 5), 26 (partes A e B, respostas e a nota de 2026-12-18 sobre os escopos de produto do `tenant-admin`), 27, 29 e 30; o estudo da plataforma da Lerian (pasta 07: Console, Configurações, Autorização, Segurança, Produtos, Sistema, Notification Layer, Access Manager, controle de acesso no nível do produto, declarações de plugin) e, nas pastas 01 a 06, só os nomes de permissão dos produtos.
- **Ajusta:** `24` seção 7 (a lista de step-up sai do código do Mado e vem do catálogo) e seção 8 (o texto cita `kanri:self:read`; o escopo é `kanri:tenant:read`); `25` seção 5 (a exceção de `kiroku:exports:write` e `kiroku:settings:write`); `26` (a regra contra escalada passa a valer para os escopos de produto, e os profiles de sistema passam a ser regras sobre o catálogo).
- **Não muda:** o token, a emissão, o gate de produto contratado em cada produto (`KUMI-0003`), o proxy genérico do Mado.
- **Ajustado por:** `40` (a marca `step_up` vale na API; nova marca `fresh_mfa`), `41` (página de extensões) e `42` (cada escopo declara `callers` e `tenant`, no lugar da marca `platform_only`; a regra contra escalada cresce).
- **Emenda (2026-12-22, ADR 42):** `kagi:tenants:write` virou `kagi:tenants:apply` (o Kanri aplica o estado) e `kagi:domains:release` (um operador libera um domínio), `kagi:tenants:onboard` virou `kagi:tenants:invite` e `kagi:branding:read` saiu do catálogo, porque nenhuma rota o pedia. No Kagi, `kagi:users:mfa`, `kagi:idps:write`, `kagi:messaging:write`, `kagi:tenants:invite` e `kagi:domains:release` pedem `fresh_mfa`.

## Contexto

O dono do produto pediu que o console faça sentido como produto: um admin inicial que administra tudo do tenant, operadores que criam profiles para funções específicas e escopos bem cortados para isso funcionar. A referência é o Console e o Access Manager da Lerian. Este ADR decide o que o console oferece por área e página, como o catálogo de escopos é feito e mantido, quais profiles a Kumi entrega e as configurações de segurança por tenant.

### O que a Lerian faz (estudo, pasta 07)

- **Console em duas camadas:** a camada de plataforma (login, catálogo de produtos, navegação, idioma e tema) e um módulo por produto (Midaz, Reporter, Flowker, Tracer, Streaming Hub, Matcher, Lender).
- **Configurações**, na engrenagem, com sete seções:
  - Aplicações e Parceiros;
  - Autorização: Usuários, Funções, Grupos e Permissões, com barra lateral própria;
  - Segurança, com as abas MFA e Passkey (de cada pessoa) e as abas Single sign-on e Lista de IPs permitidos (do tenant);
  - Produtos (ligar e desligar módulos), Sistema (idioma e tema no navegador, fuso horário do tenant) e Notification Layer (entrega de email, SMS e webhook, perfis de entrega e configurações em tempo de execução).
- Uma seção some sem a permissão de leitura dela; o botão some ou fica desabilitado sem a de escrita. Segurança sempre aparece, porque a MFA e a passkey próprias valem para toda pessoa conectada.
- **Permissão é recurso + ação.** As ações são verbos HTTP (`users:get`, `applications:post`) ou semânticas quando o verbo não descreve a rota (`transfers:process`, `workflows:activate`, `repayment:reverse`, `regulatory-approval:post`). A Lerian avisa: não derive a permissão do caminho da rota.
- **Papéis por produto**, nos níveis Admin, Editor, Contributor e Viewer. Uma pessoa pode ser Editor no Midaz e Viewer no Reporter. Papéis de sistema são imutáveis e papéis do tenant são livres.
- **Cada produto declara as próprias permissões e papéis** (`PUT /v1/declarations/{slug}`, chamado pelo produto na subida). O catálogo não é mantido à mão no Identity.
- **Admin do Access Manager:**
  - as permissões de escrita do Identity (users, groups, roles, applications, partners, providers, security, mfa-admin, passkeys-admin, user-status) têm `grantable: false` e só chegam a uma pessoa pelo grupo admin (`IDE-1083`);
  - o grupo admin não perde o papel de admin (`IDE-1084`).
- **Segurança do tenant:**
  - SSO com um provedor por tenant, e SSO e passkey não ficam ligados juntos (`IDE-1068`, `IDE-1069`);
  - MFA por app autenticador ou email; a organização pode exigir um método, e quem não o tem cadastra no login (`AUT-0019`);
  - a lista de IPs tem duas chaves, console (pessoas) e API (apps), proteções contra o admin se trancar fora, e sem isenção para o admin.
- **O que o Console não expõe:** provedores de comunicação, vínculo app-provedor, fluxos de token e verificações explícitas de permissão ficam só na API.
- **Separação de funções:** não há exceção no admin. Onde existe, ela é uma ação própria do produto, como a aprovação regulatória do Reporter.

### O que o código faz hoje (lido no `kum-129`)

- **Catálogo:** `kagi/kagi/identity/adapters/catalog/scopes.yaml`, feito à mão.
  - Cinco módulos (`kura`, `nagare`, `kanri`, `kiroku`, `kagi`), cada escopo com `platform_only` quando é o caso, e três profiles de sistema com a lista de escopos escrita por extenso.
  - O `tenant-admin` tem todos os `kagi:*` de tenant, `kanri:tenant:read`, `kiroku:audit:read`, `kiroku:audit:verify`, todo `kura:*` e todo `nagare:*` do catálogo.
- **Os produtos já declaram os escopos.** Cada operação dos OpenAPI (`kura`, `nagare`, `kiroku`, `kanri`, `kagi`) tem o escopo em `security`. A `kumi-auth` monta a política de rotas a partir dele (`NewRoutePolicyFromOpenAPI`). O catálogo do Kagi é uma segunda cópia do mesmo dado.
- **A cópia já divergiu.** O Nagare protege `listEvents` e `getEvent` com `nagare:events:read` (`nagare/internal/webhooks/httpapi/api.go`, `nagare.v1.yaml`), e esse escopo **não está no catálogo do Kagi**. Ninguém consegue recebê-lo (`KAGI-0003`), e a página "Stream" do console (`nav.ts`, `nagare.listEvents`) nunca aparece para ninguém.
- **Marcas espalhadas em três lugares:**
  - dinheiro na `kumi-auth` (`MoneyPermissions`: `kura:transactions:write`, `kura:holds:write`, com DPoP e `amr` `mfa` obrigatórios);
  - step-up no Mado (`stepUpPermissions` em `internal/console/adapters/openapi/catalog.go`: `kanri:tenants:lifecycle`, `kagi:tenants:onboard`, mais as de dinheiro);
  - só da plataforma no YAML do Kagi.
- **Regra contra escalada (ADR 26, fase 1):** `KAGI-0011 scope_not_held` vale só para `kagi:*` e para os escopos só da plataforma.
- **Profiles do tenant** (ADR 26, parte A): decididos para a fase 3, ainda sem rota no contrato.
- **Kagi tem API sem tela no console:**
  - provedores de identidade (`/v1/identity-providers`, `kagi:idps:*`);
  - email e SMS (`/v1/messaging/*`, `kagi:messaging:*`);
  - política de senha e recuperação (`/v1/password-policy`, `/v1/password-recovery`, `kagi:policies:*`);
  - marca (`/v1/branding`, `kagi:branding:*`);
  - auditoria do Kagi (`/v1/audit`, `kagi:audit:read`);
  - chaves de assinatura (`/v1/keys`, só da plataforma).
- **Kagi não tem:**
  - política de MFA do tenant (o login do console sempre exige TOTP: sem MFA cadastrada, o fluxo vai para `mfa_setup` em `command/sign_in.go`; a organização tem `MFARequired` no adaptador do Casdoor);
  - lista de IPs, passkey e política de sessão do tenant;
  - autoatendimento da própria conta fora do login (trocar senha, refazer MFA, códigos de recuperação);
  - reativar e apagar pessoa.
- **Telas do Mado** (`web/src/routes`, `lib/nav.ts`):
  - Organização: Pessoas e Apps;
  - Ledger: Ledgers, Ativos, Conta e Transação;
  - Eventos: Assinaturas e Stream;
  - Auditoria: Trilha, Registro e Configurações da trilha;
  - Operação, só na plataforma: Tenants, Planos e Pessoas de clientes;
  - Início.
- **Kiroku:** a mudança de configuração é ela mesma uma entrada da trilha, com antes e depois, e a retenção tem pisos (`change_hot_days` de pelo menos 30, `archive_years` de 1 a 10; `kiroku.v1.yaml`, `updateSettings`).

### Forças

- **Decisão já tomada:** o `tenant-admin` usa tudo do contratado (ADR 26, nota de 2026-12-18). O Kagi é serviço de plataforma, não é vendido sozinho; só os produtos financeiros são vendidos à parte. Instalação só self-hosted.
- **Um escopo por ação real de página, não por rota.** A Lerian mostra o custo dos dois extremos: o verbo HTTP por recurso dá dezenas de permissões sem papel de trabalho por trás, e um `write` amplo demais mistura postar e estornar.
- **Renomear custa:** concessões avulsas de pessoa e de app guardam o nome, e apps M2M de clientes pedem o escopo por nome no `client_credentials`.
- **Mesmo padrão em tudo:** o produto é o dono da autorização (ADR 02). O catálogo deve ser derivado do que o produto aplica, como o Mado já faz com as operações.

---

## Ponto 1: áreas e páginas do console

### Opção 1A: manter o menu por produto e pôr as configurações dentro de "Organização"

**Prós:** o que existe; nada a mover.
**Contras:** Organização vira uma lista de dez páginas sem ordem. SSO, MFA e lista de IPs ficam ao lado de Pessoas sem a distinção entre "o que é meu" e "o que é do tenant". Não bate com a referência que o dono escolheu.

### Opção 1B (recomendada): o modelo da Lerian, com os produtos no menu principal e Configurações em áreas

- **Menu principal:** Início e um módulo por produto contratado (Ledger, Eventos, Auditoria), como hoje.
- **Configurações** (engrenagem) com:
  - **Access Manager:** Pessoas, Profiles, Apps e Segurança do tenant;
  - **Produtos**, **Sistema**, **Notificações** e **Minha conta**.
- **Na plataforma:** a mesma Configurações, mais a área **Operação**.

**Prós:** separa produto de administração; cada página tem um dono de escopo claro; é o modelo que o cliente da Lerian já conhece.
**Contras:** mexe no `nav.ts` e no layout. A Notificações da Kumi é menor que a Notification Layer, porque a Kumi não tem produto de notificação.

### Opção 1C: um console de administração separado do console de operação

**Contras:** duas sessões e dois menus para o mesmo admin, e o ADR 24 já decidiu uma URL e uma sessão. Rejeitada.

### Decisão 1: **1B**

Na tabela, **Existe** quer dizer tela e API prontas; **Parcial**, API pronta e tela faltando (ou o contrário); **Falta**, nenhuma das duas.

#### Tenant de cliente

| Área / página | Operações (`operationId`) | Escopos | Hoje | Lerian |
|---|---|---|---|---|
| **Início**: contrato, plano, produtos, `usage_blocked` | `kanri.getOwnTenant` | `kanri:tenant:read` | Parcial (sem uso medido, ADR 24) | página inicial com os cards dos produtos |
| **Ledger**: ledgers, ativos, contas, titulares, transações, holds, rotas, tarifas, fechamentos, agendadas | `kura.*` | `kura:*` | Parcial: ledgers, ativos, conta, transação e estorno existem; titulares, holds, rotas, tarifas, fechamentos e agendadas faltam | módulo Midaz |
| **Eventos**: assinaturas, entregas, stream | `nagare.*` | `nagare:*` | Parcial: a página Stream existe, mas `nagare:events:read` não está no catálogo | Streaming Hub |
| **Auditoria**: trilha, registro, verificação, exportação, configurações | `kiroku.*` | `kiroku:*` | Existe | Auditoria de templates, por produto |
| **Config › Access Manager › Pessoas** (lista, criar, acesso, desativar, desbloquear, reset de MFA) | `kagi.listUsers`, `getUser`, `createUser`, `updateUserAccess`, `disableUser`, `unlockUser`, `resetUserMfa` | `kagi:users:read`, `kagi:users:write`, `kagi:users:status` (novo), `kagi:users:mfa` | Existe; faltam reativar e apagar (API e tela) | Autorização › Usuários, com acesso efetivo e segurança |
| **Config › Access Manager › Profiles** (sistema só leitura, do tenant editáveis) | `kagi.listProfiles`, `getProfile`, `createProfile`, `replaceProfile`, `deleteProfile` | `kagi:profiles:read`, `kagi:profiles:write` | Falta (ADR 26, parte A, fase 3) | Funções e Grupos |
| **Config › Access Manager › Apps** | `kagi.listApps`, `getApp`, `createApp`, `deleteApp`, `replaceAppScopes` | `kagi:apps:read`, `kagi:apps:write` | Existe | Aplicações |
| **Config › Access Manager › Segurança › Login único (SSO)** | `kagi.listIdentityProviders` e demais operações de provedor, mais a política de SSO (nova) | `kagi:idps:read`, `kagi:idps:write` | Parcial: API existe, sem tela; o SSO do console é a fase C da ADR 30 | Segurança › Single sign-on |
| **Config › Access Manager › Segurança › Política de login** (MFA exigida e métodos, senha, recuperação, sessão) | `kagi.getPasswordPolicy`, `updatePasswordPolicy`, `getPasswordRecovery`, `updatePasswordRecovery`, mais `getSignInPolicy` e `updateSignInPolicy` (novas) | `kagi:policies:read`, `kagi:policies:write` | Parcial: senha e recuperação têm API, sem tela; MFA e sessão faltam | Segurança › MFA (política) |
| **Config › Access Manager › Segurança › Passkeys** (política do tenant) | política de passkey (nova) | `kagi:policies:*` | Falta (card próprio) | Segurança › Passkey |
| **Config › Access Manager › Segurança › Lista de IPs** | `getIpAllowlist`, `replaceIpAllowlist` (novas) | `kagi:allowlist:read`, `kagi:allowlist:write` (novos) | Falta | Segurança › Lista de IPs permitidos |
| **Config › Access Manager › Marca** | `kagi.getBranding`, `updateBranding` | `kagi:branding:*` | Parcial: API sem tela; perde uso quando as páginas hospedadas saem (ADR 30, fase B) | sem tela equivalente |
| **Config › Produtos** (contratados, instalados, bloqueados; sem ligar e desligar) | `kanri.getOwnTenant` e `/bff/me` | `kanri:tenant:read` | Parcial (dado no Início, sem página) | Produtos, com interruptores |
| **Config › Sistema** (idioma e tema no navegador) | nenhuma | nenhum | Falta (só tela) | Sistema |
| **Config › Notificações** (provedores de email e SMS do tenant e teste de envio) | `kagi.getEmailProvider`, `saveEmailProvider`, `testEmailProvider`, `deleteEmailProvider` e as mesmas de SMS | `kagi:messaging:read`, `kagi:messaging:write` | Parcial: API sem tela | Notification Layer › Perfis de entrega |
| **Config › Minha conta** (MFA própria, códigos de recuperação, senha, sessões) | autoatendimento (novo) | nenhum: o sujeito é a própria pessoa | Falta | Segurança › MFA e Passkey |

Como as páginas se comportam:

- **Página sem leitura:** some (ADR 24, seção 8). **Botão sem escrita:** aparece desabilitado, com o escopo que falta.
- **Só leitura em Segurança:** a página aparece em modo leitura.
- **Minha conta e Sistema** aparecem para toda pessoa conectada.
- **Produtos:** só leitura. O contrato é comercial, é do Kanri e muda pelo operador (ADR 13). O tenant não liga produto como na Lerian: ligar algo que não foi contratado não tem efeito, porque o produto recusa (`KUMI-0003`).
- **Sistema:** o fuso horário do tenant não entra. O fuso é do ledger (ADR 24, seção 13.8), e um fuso do tenant precisaria de um lugar para guardar configuração que hoje não existe. Ver pergunta 7.
- **Notificações:** são os provedores do tenant para códigos de login e recuperação. Webhook é a área Eventos. Uma camada de notificação como produto não existe e não entra.
- **Parceiros** (Lerian): fora deste ADR. A Kumi não tem o conceito; vira card se um cliente pedir.

#### Tenant da plataforma

| Área / página | Operações | Escopos | Hoje |
|---|---|---|---|
| **Operação › Tenants** (criar, contrato, suspender, reativar, encerrar com segundo operador) | `kanri.listTenants`, `getTenant`, `createTenant`, `changeTenantContract` e as operações do ciclo de vida | `kanri:tenants:read`, `kanri:tenants:write`, `kanri:tenants:lifecycle` | Existe |
| **Operação › Planos** | `kanri.listPlans`, `getPlan`, `createPlan`, `createPlanVersion` | `kanri:plans:read`, `kanri:plans:write` | Existe |
| **Operação › Pessoas de clientes** (onboarding) | `kagi.listOnboardings`, `createOnboardingPerson`, `cancelOnboarding`, `reissueTemporaryPassword` | `kagi:tenants:onboard` | Existe |
| **Operação › Registro** (arquivo do tenant, republicar) | `kanri.getRegistryFile`, `republishRegistry` | `kanri:licenses:read`, `kanri:registry:write` | Parcial: API sem tela |
| **Operação › Chaves de assinatura** | `kagi.listSigningKeys`, `rotateSigningKey` | `kagi:keys:read`, `kagi:keys:write` | Parcial: API sem tela |
| **Auditoria da plataforma** | `kagi.listAudit` | `kagi:audit:read` | Parcial: API sem tela (a plataforma não tem Kiroku, porque `platformServices` = kagi e kanri) |
| **Configurações** | as mesmas de Access Manager, Sistema, Notificações e Minha conta | as mesmas | como no cliente |

---

## Ponto 2: o catálogo de escopos

### 2.1 Regras de nome

1. **Formato:** `<módulo>:<recurso>:<ação>`. O módulo é o produto (`block`), e há **um módulo por produto**.
2. **Recurso:**
   - substantivo em inglês no plural, com hífen quando composto (`scheduled-transactions`);
   - **no singular só quando é o recurso único do próprio chamador** (`kanri:tenant:read`). Esta regra legitima o nome que existe.
3. **Ações:**
   - `read` para ler;
   - `write` para criar, mudar e apagar quando um mesmo papel faz as três coisas;
   - um verbo próprio **só quando uma função real precisa de um sem o outro**, como fazem o `repayment:reverse` e o `regulatory-approval:post` da Lerian (`reverse`, `verify`, `status`, `mfa`, `lifecycle`, `onboard`).
4. **Proibido:** escopo por verbo HTTP, e escopo derivado do caminho da rota.
5. **Marcas declaradas no escopo:**
   - `money`: move dinheiro. DPoP e `amr` `mfa` no produto (`kumi-auth`) e step-up no Mado.
   - `step_up`: o Mado pede o segundo fator antes de enviar, sem DPoP.
   - `platform_only`: concedido só no tenant da plataforma (ADR 26, parte B).
   - `separated`: fica fora do `tenant-admin` e de todo profile de sistema; é concedido escopo a escopo.
6. **Descrição:** uma frase em inglês com o que a pessoa pode fazer, mais o rótulo da página do console em `pt` e `en` (o editor de profiles mostra os dois, Ponto 4).

### 2.2 Quem declara os escopos

#### Opção 2A: YAML do Kagi mantido à mão (hoje)

**Prós:** custo zero.
**Contras:** já divergiu (`nagare:events:read`). Cada produto novo exige um PR no Kagi, e as marcas ficam em três repositórios.

#### Opção 2B (recomendada): cada produto declara os escopos no próprio OpenAPI, e o catálogo do Kagi é gerado no build

- Cada contrato (`kura`, `nagare`, `kiroku`, `kanri`, `kagi`) ganha na raiz um bloco `x-kumi-scopes`: módulo, escopos, descrição, rótulos e marcas.
- Um teste do contrato em cada produto falha se uma operação usa em `security` um escopo que o bloco não declara, ou se o bloco declara um escopo que nenhuma operação usa.
- O Kagi copia os blocos para `identity/adapters/catalog/products/<produto>.yaml` por `make scopes`, como o Mado faz com `make contracts`. O CI do Kagi falha se a cópia difere do `develop` do produto.
- O catálogo continua embutido no binário, com as invariantes da ADR 26.
- **As marcas viram uma fonte só:**
  - a `kumi-auth` lê `money` do contrato (`NewRoutePolicyFromOpenAPI` soma ao `MoneyPermissions`);
  - o Mado lê `money` e `step_up` dos contratos que já copia, e a lista fixa `stepUpPermissions` sai;
  - o Kagi lê `platform_only` e `separated`.
- **Os profiles de sistema continuam no YAML do Kagi.** São decisão da Kumi, não do produto. Eles passam a ser **regras sobre o catálogo** em vez de listas (Ponto 3), então um escopo novo de produto entra no `tenant-admin` sem PR no Kagi.

| Dimensão | Avaliação |
|---|---|
| Complexidade | Média: um gerador pequeno e testes de contrato |
| Custo | 1 PR por produto (bloco e teste), 1 no Kagi (leitor, cópia e CI), 1 na `libs` e 1 no Mado |
| Escalabilidade | Produto novo: declara no próprio repositório e roda `make scopes` no Kagi |
| Familiaridade | Mesmo padrão de `make contracts` e `NewRoutePolicyFromOpenAPI` |

**Prós:** acaba a divergência, que vira erro de CI; o produto é o dono do que aplica; mesma ideia da declaração de plugin da Lerian sem o estado em tempo de execução.
**Contras:** o Kagi ainda precisa de um release para conhecer um escopo novo. É aceitável: o produto novo também precisa de release.

#### Opção 2C: declaração em tempo de execução, como a Lerian (`PUT /v1/declarations/{slug}` na subida do produto)

**Contras:**
- o catálogo vira estado mutável no banco do Kagi e depende da ordem de subida;
- numa instalação self-hosted com versões diferentes por produto, o catálogo muda sem release do Kagi;
- o próprio estudo mostra o custo: a seção de acesso responde `501` em multi-tenant.

Rejeitada.

#### Decisão 2.2: **2B**

### 2.3 Lista revisada

A coluna **Mudança** compara com o `scopes.yaml` de hoje.

| Módulo | Escopo | Usado por | Marcas | No `tenant-admin` | Mudança |
|---|---|---|---|---|---|
| kura | `kura:ledgers:read` / `write` | Ledgers | | sim | |
| kura | `kura:assets:read` / `write` | Ativos | | sim | |
| kura | `kura:accounts:read` / `write` | Contas, contas do titular | | sim | |
| kura | `kura:holders:read` / `write` | Titulares | | sim | |
| kura | `kura:balances:read` | Saldos | | sim | |
| kura | `kura:limits:write` | `setOverdraftLimit` | `step_up` | sim | **renomeado** de `kura:balances:write`: o nome dizia "escrever saldo", e a operação define limite de cheque especial, que é risco de crédito |
| kura | `kura:statements:read` | Extrato, fechamentos diários | | sim | |
| kura | `kura:transactions:read` | Transações, agendadas | | sim | |
| kura | `kura:transactions:write` | `createTransaction`, `createScheduledTransaction`, `cancelScheduledTransaction` | `money` | sim | perde o estorno |
| kura | `kura:transactions:reverse` | `reverseTransaction` | `money` | sim | **novo**: estornar é o par clássico de separação de quem lança (Lerian: `repayment:reverse`) |
| kura | `kura:holds:read` / `write` | Holds (criar, confirmar, cancelar) | `write`: `money` | sim | |
| kura | `kura:routes:read` / `write` | Rotas | | sim | |
| kura | `kura:fees:read` / `write` | Tarifas, simulação | `write`: `step_up` | sim | |
| nagare | `nagare:subscriptions:read` / `write` | Assinaturas, tipos de evento, rotação de segredo | | sim | |
| nagare | `nagare:deliveries:read` / `write` | Entregas, reenvio, replay, recuperação | | sim | |
| nagare | `nagare:events:read` | Stream (`listEvents`, `getEvent`) | | sim | **novo no catálogo** (o Nagare já aplica; correção) |
| kiroku | `kiroku:audit:read` | Trilha, registro, exportações, configurações (leitura) | | sim | |
| kiroku | `kiroku:audit:verify` | Verificação, checkpoints | | sim | |
| kiroku | `kiroku:exports:write` | Exportar | `step_up` | **sim** | sai da exceção (2.4) |
| kiroku | `kiroku:settings:write` | Configurações da trilha | `step_up` | **sim** | sai da exceção (2.4) |
| kanri | `kanri:tenant:read` | Início, Produtos | | sim | |
| kanri | `kanri:tenants:read` / `write`, `kanri:tenants:lifecycle`, `kanri:registry:write`, `kanri:licenses:read`, `kanri:plans:read` / `write` | Operação | `platform_only`; `lifecycle` também `step_up` | não | |
| kagi | `kagi:users:read` | Pessoas | | sim | |
| kagi | `kagi:users:write` | criar pessoa e mudar o acesso dela | `step_up` em `updateUserAccess` quando concede | sim | perde desativar e desbloquear |
| kagi | `kagi:users:status` | desativar, reativar (nova), desbloquear | | sim | **novo**: suporte que desbloqueia sem dar acesso (Lerian: `user-status`) |
| kagi | `kagi:users:mfa` | reset de MFA de outra pessoa | `step_up` | sim | |
| kagi | `kagi:profiles:read` / `write` | Profiles | `write`: `step_up` | sim | já decidido na ADR 26 |
| kagi | `kagi:apps:read` / `write` | Apps | `write`: `step_up` | sim | |
| kagi | `kagi:idps:read` / `write` | SSO | `write`: `step_up` | sim | |
| kagi | `kagi:policies:read` / `write` | Política de login: senha, recuperação, MFA, passkey, sessão | `write`: `step_up` | sim | descrição ampliada |
| kagi | `kagi:allowlist:read` / `write` | Lista de IPs | `write`: `step_up` | sim | **novo** |
| kagi | `kagi:messaging:read` / `write` | Notificações | | sim | |
| kagi | `kagi:branding:read` / `write` | Marca | | sim | ver pergunta 6 |
| kagi | `kagi:audit:read` | Auditoria da plataforma; API para clientes | | sim | |
| kagi | `kagi:tenants:write`, `kagi:tenants:onboard`, `kagi:keys:read` / `write` | Operação | `platform_only`; `onboard` e `keys:write` também `step_up` | não | |

- **Autoatendimento sem escopo:** trocar a própria senha, refazer a própria MFA, gerar códigos de recuperação e encerrar as próprias sessões. O Kagi confere que o sujeito do token é o alvo, como a Lerian faz.
- **Nada é removido.** `kagi:audit:read` fica: é a única trilha do tenant da plataforma, e é a API de quem não contrata o Kiroku. O Kiroku entra em todo plano (`IncludedProducts`), então o cliente usa a área Auditoria.

### 2.4 A exceção do Kiroku, revista contra a Lerian

- **O que a ADR 25 fez:** deixou `kiroku:exports:write` e `kiroku:settings:write` fora de todo profile, para o admin não diminuir a própria auditoria.
- **Três fatos de hoje mudam a conta:**
  1. **A exceção é só cosmética.** O `tenant-admin` tem `kagi:users:write` e concede os dois a si mesmo ou a outra pessoa. A própria ADR 25 registrou isso.
  2. **Com a regra contra escalada estendida aos produtos (2.5), a exceção vira um impasse.** Ninguém no tenant tem os dois, então ninguém no tenant pode concedê-los. E o operador da Kumi não age em tenant de cliente (ADR 03, D8).
  3. **O Kiroku já se protege sozinho:**
     - a mudança de configuração é uma entrada da trilha, com antes e depois, encadeada e assinada;
     - a retenção tem pisos que nenhum escopo derruba;
     - a exportação é leitura em massa do que o admin já lê com `kiroku:audit:read`.
- **A Lerian** não tem exceção no admin; a separação está em ações próprias do produto.

**Decisão:** os dois entram no `tenant-admin` com a marca `step_up`. A marca `separated` existe no catálogo, mas começa vazia. Quem quer um admin que não exporta cria um profile próprio. Se o dono preferir manter a exceção, a regra contra escalada precisa de uma isenção para escopos `separated`, concedidos com step-up e auditados (pergunta 1).

### 2.5 Regra contra escalada nos escopos de produto

- **Hoje** (ADR 26, ajuste da fase 1) ela vale só para `kagi:*` e para os escopos só da plataforma, porque o `tenant-admin` não tinha os de produto. Agora tem.
- **Decisão:** a regra vale para **todo escopo**, em profiles, pessoas e apps (`KAGI-0011 scope_not_held`). Só se concede o que o autor tem, e manter o que o alvo já tem não conta como conceder. Exceção: a pessoa que a plataforma cria em outro tenant pelo onboarding (ADR 29). O app de admin da plataforma (`admin-apps`), a exceção de antes, foi removido em 2026-12-22.
- **Consequência:** um admin sem acesso a dinheiro não cria um app que move dinheiro.

### 2.6 Migração dos nomes

Os nomes mudados são `kura:balances:write` → `kura:limits:write`, e a divisão de `kura:transactions:write` (estorno) e de `kagi:users:write` (status).

- **Tabela de apelidos (`renamed_from`) no catálogo, por uma versão:**
  - o Kagi aceita o nome velho na escrita e grava o novo;
  - o `ReconcileProfiles` da subida reescreve as concessões avulsas de pessoas e apps e audita como `user.scopes_recomputed` e `app.scopes_recomputed` (nova ação);
  - quem tinha o escopo dividido ganha os dois (`kura:transactions:write` → `write` + `reverse`; `kagi:users:write` → `write` + `status`), então ninguém perde acesso.
- **Apps M2M que pedem o nome velho em `scope`** recebem os dois nomes no token por uma versão (o Kagi expande o apelido na emissão). Os produtos aceitam os dois durante a janela (a `RoutePolicy` lê `renamed_from` do contrato).
- **Remoção:** os apelidos saem na versão seguinte, com nota de release.

---

## Ponto 3: profiles de sistema

### Opção 3A: listas fixas no YAML, como hoje

**Contras:** cada escopo novo de produto exige mexer à mão no `tenant-admin`. Foi assim que o `nagare:events:read` ficou de fora.

### Opção 3B (recomendada): profiles de sistema como regra sobre o catálogo

```yaml
profiles:
  - name: tenant-admin
    include: {modules: "*", actions: "*"}
    exclude: {marks: [platform_only, separated]}
  - name: viewer
    include: {modules: "*", actions: [read]}
    exclude: {marks: [platform_only]}
```

`NewCatalog` expande a regra uma vez e guarda o efetivo, então nada muda no cálculo de hoje. O `GET /v1/profiles` mostra a regra e a lista expandida.

### Decisão 3: **3B**, com estes profiles

| Profile | Onde | Conteúdo | Por quê |
|---|---|---|---|
| `tenant-admin` | cliente | tudo menos `platform_only` e `separated` (hoje vazio) | decisão do dono; modelo do grupo admin da Lerian |
| `viewer` | cliente | toda ação `read` de todo módulo (inclui `kiroku:audit:read` e `kagi:users:read`) | o Viewer da Lerian; o primeiro profile que todo cliente pede |
| `auditor` | cliente | `kanri:tenant:read`, `kiroku:audit:read`, `kiroku:audit:verify`, `kiroku:exports:write` | quem audita precisa entregar a exportação (pergunta 3) |
| `platform-operator` | plataforma | todos os `platform_only` | como hoje |
| `platform-viewer` | plataforma | os `platform_only` de leitura (`kanri:tenants:read`, `kanri:plans:read`, `kanri:licenses:read`, `kagi:keys:read`). Fica sem `kagi:tenants:onboard`, porque esse escopo não separa ler de escrever | suporte da Kumi sem poder de suspender nem de mudar contrato |

- **Não entram como sistema:** "operador financeiro" e "desenvolvedor".
  - Os dois variam de cliente para cliente: lança mas não estorna? Cria app?
  - Eles viram **modelos** na tela de profiles (Ponto 4): o cliente cria um profile a partir do modelo e ajusta.
- **O tenant da plataforma** usa o `tenant-admin` para a própria equipe. Os escopos de produto ali não têm efeito, porque a plataforma não contrata produto.

---

## Ponto 4: profiles definidos pelo tenant e o editor

### Regras (ADR 26, parte A, mais este ADR)

- **Nome e limite:** nome `^[a-z][a-z0-9-]{1,62}$`, sem repetir nome de sistema; até 50 por tenant (`Settings`).
- **Escopos aceitos:**
  - só do catálogo (`KAGI-0003`);
  - nenhum `platform_only` fora da plataforma (`KAGI-0010`);
  - **só os que o autor tem** (`KAGI-0011`, agora para todo escopo);
  - só de produto contratado quando o Kagi conhece os produtos (`tenant.version > 0`), com o código de `module_not_contracted`.
- **Ciclo de vida:**
  - apagar profile em uso: `409`, com quantas pessoas o têm;
  - perder escopo: vale em até 5 min (o prazo do token);
  - recálculo com pendência e retentativa.
- **`step_up`** em `createProfile`, `replaceProfile` e `deleteProfile`, porque mudar um profile muda o acesso de várias pessoas de uma vez.
- **Profiles de sistema:** somente leitura. Ao contrário da Lerian, não há "grupo admin" separado: na Kumi o profile e o grupo são a mesma coisa (ADR 26). A proteção do último admin entra como regra nova: o Kagi recusa (`409`) tirar o `tenant-admin` ou desativar a última pessoa ativa que o tem.

### O editor no console

- **Agrupado por módulo**, com o nome do produto e só os contratados. Dentro do módulo, **por página**, com os rótulos do `x-kumi-scopes`.
  - Cada linha é um recurso, com as colunas Ler, Escrever e as ações próprias (Estornar, Status, MFA).
  - Cada célula mostra a descrição ao passar o mouse e os selos "move dinheiro" e "pede segundo fator".
- **O que a regra contra escalada recusaria aparece desabilitado**, com o motivo "você não tem este escopo". A SPA lê os escopos efetivos da pessoa em `/bff/me`.
- **"Começar de"**: copiar um profile de sistema ou um modelo (operador financeiro, desenvolvedor, suporte).
- **Prévia:** quais páginas do console a pessoa com o profile vai ver. O Mado calcula pelo `nav.ts` e pelo catálogo de operações (operação → escopo), sem chamar o produto.
- **Aviso antes de salvar** com `users_count`: "muda o acesso de N pessoas".

---

## Ponto 5: segurança por tenant

| Configuração | Hoje no Kagi | Decisão | Quem muda | Step-up |
|---|---|---|---|---|
| **MFA das pessoas** | o login do console sempre exige TOTP; sem MFA cadastrada, vai para o cadastro; `MFARequired` no Casdoor | **sempre exigida no console**, sem chave para desligar (ADR 16, console de dinheiro). *(Mudou em 2026-12-18: o tenant pode desligar; ver o fim deste ADR.)* A política do tenant escolhe os métodos aceitos: TOTP hoje; passkey quando existir. Email por código não entra como segundo fator (é o mesmo canal da recuperação). A política também diz se "lembrar MFA" vale e por quanto tempo, até o limite da instalação | `kagi:policies:write` | sim |
| **SSO** | `kagi:idps:*` com CRUD de provedor; o login do console por SSO é a fase C da ADR 30 | um provedor por tenant no console. A política de SSO é nova: `optional` ou `required`. Em `required`, a senha fica só para as pessoas marcadas como acesso de emergência, e o Kagi recusa salvar sem pelo menos uma pessoa com `tenant-admin` nessa marca. A MFA do IdP conta como `mfa` só se o IdP mandar `amr` (ADR 30, fase C) | `kagi:idps:write` | sim |
| **Passkeys** | não existe na API do Kagi; o suporte a WebAuthn no fork está por verificar | card próprio, depois do SSO. Passkey como primeiro fator e também como método de MFA. A regra de exclusão SSO/passkey da Lerian não é necessária, porque cada uma entra pela política | `kagi:policies:write`; cada pessoa cadastra a própria em Minha conta | sim |
| **Lista de IPs** | não existe | lista por tenant, com as chaves `console` (pessoas) e `api` (apps), entradas CIDR com tamanho mínimo de prefixo e rótulo. **Onde vale:** no Kagi no login, no refresh e no `client_credentials`; no BFF do Mado a cada chamada da sessão. Os produtos não mudam: o token de 5 min com DPoP limita o uso fora da rede. As proteções da Lerian no console (confirmar a primeira entrada, "adicionar meu IP", confirmação separada para a chave `api`) entram, e não há isenção para admin | `kagi:allowlist:write` | sim |
| **Política de senha** | existe (`/v1/password-policy`) | só falta a tela | `kagi:policies:write` | sim |
| **Recuperação de senha** | existe (`/v1/password-recovery`) | só falta a tela | `kagi:policies:write` | sim |
| **Sessão** | 8 h absoluta e 30 min ociosa, fixas (ADR 03, D1) | o tenant pode **encurtar**, nunca alongar. Campo na política de login, aplicado pelo Mado | `kagi:policies:write` | sim |
| **Provedores de email e SMS** | existe | só falta a tela (Notificações) | `kagi:messaging:write` | não |

- **Uma política de login por tenant:** a recomendação é guardar MFA, sessão, SSO obrigatório e passkey numa tabela `sign_in_policies` do Kagi, com RLS (padrão da ADR 26, A1), e não em propriedades do Casdoor. Senha e recuperação continuam onde estão.
- **Auditoria:** toda mudança gera `policy.updated`, `allowlist.updated` ou `idp.*` no `audit_log`, com o fato para o Kiroku.
- **Na plataforma:** o step-up de segurança usa a lista do Mado, que passa a ser lida das marcas (2.2).

---

## Trade-offs

- **Catálogo gerado (2B) contra YAML à mão:** custa um gerador e um teste por produto, mas a divergência já aconteceu. O mesmo passo junta as marcas, hoje em três repositórios.
- **Ações próprias só onde há função real:** a lista cresce de 4 escopos (`reverse`, `limits`, `status`, `allowlist`) e mais `events:read`, que já existia no produto. Fica longe das dezenas de pares recurso:verbo da Lerian, e as funções que os clientes pedem cabem (estornar, desbloquear, só ler).
- **Fim da exceção do Kiroku:** troca uma separação que só existia no papel por step-up e pela própria trilha do Kiroku. O ganho é a regra contra escalada sem isenção.
- **Lista de IPs no Kagi e no BFF, não em cada produto:** cobre console e apps sem mexer em cinco produtos. A brecha é um token emitido dentro da rede e usado fora dela por até 5 min, com DPoP.

## Ataque à escolha

- **"Com tudo no `tenant-admin`, um admin comprometido move dinheiro."** Ele já movia (ADR 26, nota). Dinheiro continua exigindo DPoP, `amr` `mfa` e step-up, e a lista de IPs fecha o login de fora da rede da empresa. Quem quer separar cria um profile de admin sem `money`.
- **"A regra contra escalada trava o cliente."** Só se ninguém tiver o escopo. Com o `tenant-admin` completo e `separated` vazio, o admin concede tudo do contratado.
- **"Renomear quebra integração do cliente."** A janela de apelidos de uma versão cobre pedido, token e produto; a reconciliação reescreve o que está guardado.
- **"O produto pode declarar um escopo `platform_only` errado."** A marca passa por PR no produto e pela cópia revisada no Kagi; a regra do ADR 26, parte B, continua no Kagi.

## Consequências

- **Mais fácil:**
  - escopo novo de produto chega ao `tenant-admin` e ao editor sem tocar no YAML;
  - as marcas têm uma fonte só;
  - o cliente monta funções (suporte, financeiro sem estorno, só leitura);
  - as configurações de segurança que a Lerian oferece passam a existir no console.
- **Mais difícil:**
  - mais uma extensão nos contratos (`x-kumi-scopes`) e um passo de cópia no Kagi;
  - a política de login vira tabela nova no Kagi;
  - a janela de apelidos exige cuidado em dois releases.
- **Rever:**
  - o fuso horário do tenant (pergunta 7);
  - Parceiros, se um cliente pedir;
  - passkey depois do SSO;
  - a regra de produto contratado também para pessoas e apps (hoje só em profile, ADR 26).

## Plano por repositório

### Fase 1: correções (S, cerca de 1 dia)

- **kagi:** `nagare:events:read` no `scopes.yaml`, no módulo `nagare` e no `tenant-admin`. O `ReconcileProfiles` entrega aos usuários.
- **architecture:** ADR 24, seção 8: `kanri:self:read` → `kanri:tenant:read`.

### Fase 2: catálogo gerado e marcas (M, cerca de 1,5 semana)

- **libs (`kumi-auth`):** ler `x-kumi-scopes` (marca `money` e `renamed_from`) em `NewRoutePolicyFromOpenAPI`; `MoneyPermissions` fica como piso.
- **kura, nagare, kiroku, kanri, kagi:** bloco `x-kumi-scopes` na raiz do OpenAPI e teste de contrato nos dois sentidos (escopo usado e escopo declarado).
- **kura:** `kura:limits:write` e `kura:transactions:reverse` nas operações, com `renamed_from`.
- **kagi:**
  - `make scopes` e `identity/adapters/catalog/products/*.yaml`;
  - o leitor junta os módulos e expande as regras dos profiles (`include`/`exclude`);
  - `kagi:users:status` em `disableUser`, `unlockUser` e `enableUser` (novo);
  - apelidos na escrita e na emissão; `ReconcileProfiles` também para apps;
  - a regra contra escalada para todo escopo;
  - os profiles `viewer` e `platform-viewer`, e `kiroku:exports:write` no `auditor`.
- **mado:**
  - `make contracts`;
  - o step-up vem das marcas `money` e `step_up` dos contratos (`adapters/openapi/catalog.go`); some `stepUpPermissions`.

### Fase 3: profiles do tenant e o editor (M/L, já dimensionada na ADR 26)

- **kagi:** a parte A da ADR 26 e a proteção do último `tenant-admin`.
- **mado:** Profiles com o editor do Ponto 4 (grade por módulo e página, modelos, prévia de páginas, aviso de `users_count`).

### Fase 4: Configurações com as APIs que já existem (M, cerca de 1,5 semana, só mado)

- **Layout:** `nav.ts` e `ConsoleLayout` com a engrenagem.
- **Páginas:**
  - Segurança: senha e recuperação;
  - SSO (lista e edição de provedor; o login por SSO segue a fase C da ADR 30);
  - Notificações, Produtos, Sistema e Marca (se ficar, pergunta 6);
  - na plataforma: Chaves, Registro e Auditoria (`kagi.listAudit`).
- **Telas de produto que faltam:** titulares, holds, rotas, tarifas, fechamentos e agendadas. Este item vira **card próprio** por tamanho (M).

### Fase 5: segurança nova (L, cerca de 2 a 3 semanas)

- **kagi:**
  - tabela `sign_in_policies` com RLS, as rotas `getSignInPolicy` e `updateSignInPolicy`, e MFA, sessão e SSO obrigatório aplicados no login;
  - lista de IPs (`ip_allowlists` com RLS, rotas, checagem no login, no refresh e no `client_credentials`, erro novo `KAGI-00xx ip_not_allowed`);
  - autoatendimento de Minha conta: trocar senha, refazer MFA, códigos de recuperação, sessões;
  - reativar pessoa.
- **mado:** checagem da lista de IPs por sessão no BFF; as páginas Política de login, Lista de IPs (com as proteções contra se trancar fora) e Minha conta.
- **Cards próprios:**
  - passkeys (Kagi e fork, M);
  - apagar pessoa (ADR 27 já deixou fora);
  - Parceiros, se pedido;
  - tela de uso, quando o Kanri medir.

## Tamanho

| Fase | Tamanho |
|---|---|
| 1 | S |
| 2 | M |
| 3 | M/L (ADR 26) |
| 4 | M, mais um card M de telas do Ledger |
| 5 | L, mais o card M de passkeys |

Total sem os cards: cerca de 6 a 8 semanas, com a fase 3 já contada na ADR 26.

## Perguntas abertas (só o dono responde)

1. **Exceção do Kiroku:** `kiroku:exports:write` e `kiroku:settings:write` entram no `tenant-admin` com step-up (recomendado), ou a separação fica? Se ficar, a regra contra escalada precisa de uma isenção para eles.
2. **MFA no console:** sempre exigida, sem chave para o tenant desligar (recomendado), ou o tenant pode desligar?
3. **Profiles de sistema:** entregar `viewer` e `platform-viewer` e pôr a exportação no `auditor` (recomendado)? Ou também um "operador financeiro" de sistema em vez de modelo?
4. **Estorno separado:** dividir `kura:transactions:write` em `write` e `reverse` (recomendado), com a migração da seção 2.6?
5. **Lista de IPs:** aplicar no Kagi (login, refresh, `client_credentials`) e no BFF (recomendado), ou também a cada requisição nos produtos, que é mais caro e fecha a janela de 5 min?
6. **Marca:** com o login no console (ADR 30), a página Marca sai, ou a marca passa a aparecer na tela de login depois que o email identifica o tenant?
7. **Fuso horário do tenant em Sistema**, como na Lerian: entra (guardado no Kagi, na política do tenant), ou fica só o fuso por ledger da seção 13.8 da ADR 24?

## Respostas (2026-12-18)

- **Exceção do Kiroku:** sai. `kiroku:exports:write` e `kiroku:settings:write` entram no `tenant-admin`, com step-up, e a regra contra escalada vale para todo escopo.
- **MFA no console:** sempre obrigatória. A política do tenant só endurece, nunca afrouxa. *(Mudou no mesmo dia: ver "o segundo fator passa a ser escolha do tenant", abaixo.)*
- **Profiles prontos:** entram `viewer` e `platform-viewer`. O `auditor` fica como está, sem exportação. Não há modelos de profile na tela; o admin monta os profiles específicos no editor.
- **Estorno:** separado, em `kura:transactions:reverse`.
- **Lista de IPs:** aplicada no Kagi (login, refresh, `client_credentials`) e no BFF. Aplicar em cada produto vira card.
- **Marca:** sai das páginas de login, porque o login é um só e não conhece o tenant antes do email. A marca do cliente (logo e nome) aparece dentro do console, depois de entrar. A tela de login continua sendo da Kumi.
- **Fuso horário:** cada tenant tem o seu, em Sistema, com padrão America/Sao_Paulo. As telas mostram as datas nesse fuso.

### Mudança de 2026-12-18: o segundo fator passa a ser escolha do tenant

O dono do produto mudou a resposta sobre a MFA. Ela deixa de ser sempre obrigatória: o `tenant-admin` pode desligá-la para as pessoas do tenant. Com ela desligada, o segundo fator não é pedido no login nem no step-up das operações, inclusive as de dinheiro.

- **Padrão:** ligada. Cada tenant novo nasce com a MFA obrigatória; desligar é uma escolha explícita na página Segurança do Access Manager.
- **Quem pode mudar:** só quem tem `kagi:policies:write`. Desligar exige o segundo fator de quem desliga, enquanto ele ainda vale, e a mudança vai para a trilha. A página avisa o que se perde.
- **Pessoa que já tem autenticador:** com a política desligada, o login não pede o código. O cadastro continua disponível para quem quiser usar, e religar a política volta a exigir de todos.
- **Tenant da plataforma:** a MFA não pode ser desligada. Os operadores administram todos os clientes.
- **Nos produtos (ajusta a ADR 16 D4):** hoje a `kumi-auth` recusa permissões de dinheiro a um token de pessoa sem `mfa` no `amr`. O produto não pode confiar na simples ausência do `amr`. Por isso o Kagi passa a pôr no token de pessoa uma claim assinada com a política do tenant (`kumi_mfa: optional`), e a `kumi-auth` aceita dinheiro sem `mfa` só quando essa claim diz `optional`. O DPoP continua obrigatório para dinheiro em qualquer caso.
- **No console:** o BFF não pede step-up quando a política está desligada. O `MADO-0001` só acontece com a política ligada.
- **O que se perde:** com a MFA desligada, quem descobre a senha de uma pessoa move dinheiro em nome dela. A decisão é do cliente, e a trilha registra quem desligou e quando.

### Ajuste de 2026-12-18: renomes sem apelido

A Kumi não tem cliente em produção. Por isso `kura:balances:write` vira `kura:limits:write` direto, em todo lugar, sem apelido, sem reconciliação e sem `renamed_from` no bloco `x-kumi-scopes`. Um renome depois do primeiro cliente volta a precisar de apelido, decidido no ADR daquele renome.

### Nota da implementação no Kagi (2026-12-18): o que vem do Casdoor

- **Profiles do tenant:** são `Role` do Casdoor, com a organização do tenant como dono. O `Role` ganhou as colunas `scopes`, `updated_time` e `recompute_pending`. Quem tem o profile continua na lista de profiles da pessoa, como os de sistema, que não são `Role`. `Role.users` e `Permission` ficam sem uso: a `Permission` do Casdoor é recurso e ação do casbin, não o catálogo de escopos, e o token já lê `kumi_scopes`.
- **Segundo fator do tenant:** é a regra do `MfaItems` da organização (`Required` ou `Optional`). O Kagi só volta a pôr `Required` no tenant da plataforma.
- **Lista de IPs:** é uma coluna nova da organização, `ip_allowlist`. O `IpWhitelist` do Casdoor é uma lista só, de 200 caracteres, sem rótulo e sem as chaves `console` e `api`, e só vale nas páginas hospedadas.
- **Fuso horário:** coluna `time_zone` da organização. Sem valor, vale America/Sao_Paulo.

### Ajuste de 2026-12-18: escopo de base

O console lê o contrato do tenant em `GET /v1/tenant` do Kanri, com `kanri:tenant:read`. Uma pessoa cujo profile do tenant não tinha esse escopo não via produto nenhum, e o Kagi recusava o token do Kanri (`invalid_target`). Ler o próprio tenant passa a ser um direito de toda pessoa, não um escopo que cada profile precisa carregar.

- **No catálogo:** o escopo ganha a marca `baseline: true`, que o `GET /v1/scopes` também mostra. Hoje só `kanri:tenant:read` a tem. Um escopo de base não pode ser `platform_only`.
- **No Kagi:** o cálculo dos escopos efetivos soma a base a toda pessoa de qualquer tenant, sejam quais forem os profiles e os escopos soltos. Por isso o token, o `GET /v1/users/{id}` e a regra contra escalada veem o escopo. A regra mora no código que calcula os escopos (ADR 31), e a reconciliação dos profiles leva a base às pessoas que já existiam.
- **Sem conceder nem tirar:** um profile ou uma pessoa que lista um escopo de base é recusado com `KUMI-0001`. A regra contra escalada nunca barra um escopo de base. Os profiles de sistema deixam de listá-lo, e o `auditor` fica com `kiroku:audit:read` e `kiroku:audit:verify`.
- **Apps:** a base é das pessoas. Um app continua recebendo só os escopos que tem.
- **No editor do Mado:** o escopo de base aparece marcado e travado, com o aviso "every person has it", e nunca vai no corpo do profile nem da pessoa.

### Ajuste de 2026-12-18: SSO pelos tipos de provedor do Kagi

O formulário de SSO pedia emissor e as três URLs (autorização, token, userinfo) porque a API só tinha o OIDC genérico. Passa a ser assim:

- O Kagi expõe os tipos de provedor que suporta (`GET /v1/identity-provider-types`): hoje `oidc`, `google` e `microsoft`, os que a ADR 31 mantém, cada um com os campos que pede. O console mostra um select com esses tipos e só os campos do escolhido; a lista não fica escrita no console.
- `google`: client ID e secret. `microsoft`: client ID, secret e, opcional, o ID do diretório do cliente. `oidc`: emissor, client ID e secret; o Kagi lê `<emissor>/.well-known/openid-configuration` ao salvar, recusa emissor que não responde ou não bate, e guarda as URLs descobertas.
- Os tipos são os do Casdoor (`Google`, `AzureAD`, `Custom` com descoberta), no próprio código dele, como pede a ADR 31.
- A resposta de cada provedor traz a URL de retorno (redirect URI), que o console mostra para o admin copiar e cadastrar no provedor dele.

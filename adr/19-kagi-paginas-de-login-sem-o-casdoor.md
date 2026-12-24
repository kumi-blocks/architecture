# 19. Kagi: páginas de login da Kumi, sem nada do Casdoor

- **Status:** Substituída pela ADR 30, cuja fase B removeu as páginas do Kagi. Continuam valendo a seção 2 (`built-in` fechado) e a seção 8 (Swagger da `/v1` na própria instância)
- **Data:** 2026-12-17
- **Depende de:** `06` (o Kagi é o fork, uma API só), `14` (marca, recuperação e política de senha pela `/v1`; build enxuto do frontend), `16` (MFA e emissão)
- **Código:** `kumi-blocks/kagi`, branch `kum-125-kagi-login`

## Contexto

O `14` deixou o frontend só com as telas de login (`web/src/kumi/KumiApp.tsx`, `vite.kumi.config.ts`), mas ninguém abriu essas telas num navegador. Abrindo, apareceu isto:

1. `/login` sem tenant cai na organização `built-in` do Casdoor. Como o `built-in/admin` nasce sem senha (`06`), a página chama `get-init-admin-status` e manda para `/init-admin`, que não existe no `KumiApp`: 404.
2. Rodapé "Powered by Casdoor" com link para casdoor.org, logo do Casdoor puxado de `cdn.casbin.org` e favicon, manifest e título do `index.html` do Casdoor.
3. O título da aba, o `og:title` e o emissor do TOTP no app autenticador saem com o nome da organização, que no Kagi é o id do tenant.
4. A tela de MFA oferece "Get the free Casdoor Authenticator app" (link para `app.casdoor.ai`) e "Remember this account for 0 hours".
5. A regra de tamanho mínimo aparece crua: `KumiMinLength:12`.
6. Depois de um login direto (sem OAuth), depois do MFA e depois de trocar a senha, a página vai para `/` ou `/account`, que são do console de administração do Casdoor: 404.
7. **O e-mail de recuperação sai sem assunto e sem corpo.** O provedor gravado pela `/v1` (`14` §1) não tem `Title` nem `Content`, e o Casdoor monta o e-mail com eles. O código nunca chega. O e2e do `14` só mandava a mensagem de teste, que tem texto próprio.

## Decisão

### 1. `/login` sem tenant vai para o login do tenant de plataforma

O filtro de superfície (`routers/kumi.go`) responde `302` de `/login` para `/login/<TENANCY_TENANT_ID>`, com a query preservada. Uma navegação dentro da página para `/login` faz uma carga completa, e o servidor redireciona.

| Opção | Contra |
|---|---|
| **Redirecionar para o tenant de plataforma (escolhida)** | Um usuário de cliente que digita `/login` vê o login da plataforma e não entra |
| Página Kumi "entre pelo link da sua organização" | Mais uma tela que ninguém pediu; o cliente chega pelo `authorize` do console, nunca por `/login` |
| Seletor de tenant | Enumeração de tenants na página pública |
| `404` | É a URL que todo operador digita primeiro |

**Atacando:**

- "O redirect expõe o id do tenant de plataforma." Ele já está no `tid` de todo token da plataforma; não é segredo.
- "E um cliente que digita `/login`?" Ele entra pelo `authorize` que o console do cliente monta, com o `client_id` do console do tenant. É o único caminho documentado.
- Sem `TENANCY_TENANT_ID` válido, `/login` responde `404`. O Kagi já não sobe sem ele.

### 2. A organização `built-in` e o `built-in/admin` ficam fechados

- Na subida, `object.CloseKumiBuiltIn` grava `DisableSignin` na organização `built-in` e no app `app-built-in`. O fork já recusa login e emissão de token para quem tem `DisableSignin` (`06`).
- O filtro responde `404` a qualquer pedido que nomeie `built-in` ou `app-built-in` no caminho ou num valor da query: `/login/built-in`, `/forget/app-built-in`, `get-application?id=admin/app-built-in`, `get-default-application?id=admin/built-in` etc.
- `get-init-admin-status` sai da lista pública e `/init-admin` continua sem rota.
- O `built-in/admin` continua sem senha.

| Opção | Contra |
|---|---|
| **Fechar pela flag e pelo filtro (escolhida)** | A organização e o admin continuam no banco |
| Apagar a organização `built-in` | O upstream recria na subida (`InitDb`) e vários pontos dele assumem que ela existe |
| Dar senha ao `built-in/admin` | Cria uma credencial que ninguém usa e que alguém vai precisar guardar |

**Atacando:** "um `POST /api/login` com `organization=built-in` no corpo passa pelo filtro." Passa, e o `DisableSignin` recusa. O filtro não lê o corpo de propósito: a flag é a defesa, e o filtro só tira a organização das páginas.

### 3. Marca padrão da Kumi; a do tenant quando ele configura

- **Onde mora o padrão:** no build do frontend, não no banco. O `GET /v1/branding` continua devolvendo só o que o tenant gravou (`14` §3), e um campo vazio mostra o padrão da Kumi.
- **O padrão:** logo SVG próprio (claro e escuro), favicon `/favicon.svg`, título "Kumi", cor primária `#2b50c8`, sem rodapé. Tudo servido pela própria origem, nada de CDN.
- **O tenant com marca:** título, logo, logo escuro, favicon, fundo e cor vêm do app do console. A tela de MFA, que no upstream não tem marca, ganha o logo e a cor do tenant.
- **No servidor:** `applyKumiBrandDefaults` (chamado no `theme_filter.go`) troca o fallback do upstream. Antes, o título vazio virava o nome da organização (o id do tenant). Agora vira "Kumi". O título e o favicon do `index.html` já saem certos no primeiro paint (`branding.go` procura os marcadores do `index.html` Kumi).
- **TOTP:** o emissor no app autenticador é o `display_name` da marca, senão "Kumi". A conta é o e-mail, senão o username (`object.ReadKumiTotpLabel`, chamado do `controllers/mfa.go`).

| Opção | Contra |
|---|---|
| **Padrão no build, marca do tenant no banco (escolhida)** | Trocar o padrão da Kumi pede um build novo |
| Gravar a marca Kumi no app do console ao criar o tenant | O `GET /v1/branding` passaria a devolver a marca Kumi como se fosse do tenant, e um tenant que apaga a marca ficaria sem nada |
| Padrão por variável de ambiente | Configuração a mais para algo que não muda entre instalações |

### 4. Como o build Kumi troca o upstream sem editar os arquivos dele

O plugin do `vite.kumi.config.ts` passa a trocar módulos inteiros. Quem importa o módulo do upstream recebe o da Kumi, e só os arquivos de `web/src/kumi/` enxergam o original.

| Módulo do upstream | Troca Kumi | O que muda |
|---|---|---|
| `Conf.ts` | `KumiConf.ts` | tema padrão da Kumi, sem rodapé customizado |
| `lib/setting.tsx` | `KumiSetting.tsx` | logo padrão; o link "voltar ao login" leva ao login do tenant do app, não a `/login` |
| `hooks/use-application-chrome.ts` | `KumiApplicationChrome.ts` | título e favicon da aba: os do tenant, senão os da Kumi |
| `components/layout/PoweredBy.tsx` | `KumiFooter.tsx` | sem rodapé |
| `components/common/CloudPromo.tsx` | `KumiCloudPromo.tsx` | sem promoção do Casdoor Cloud |
| `components/user/CasdoorAppConnector.tsx` | `KumiAppConnector.tsx` | sem o link do autenticador do Casdoor |
| `lib/password-checker.tsx` | `KumiPasswordChecker.tsx` | "A senha deve ter pelo menos 12 caracteres" no lugar de `KumiMinLength:12` |

O `index.html` é reescrito no build: título, favicon, sem manifest do CDN e textos de falha de carga sem "Casdoor". Cada marcador é procurado, e se o upstream mudar o `index.html` o build quebra com a linha a atualizar. O "lembrar por N horas" do MFA fica escondido por CSS (`kumi.css`): o `ADR-0031` pede MFA em todo login.

| Opção | Contra |
|---|---|
| **Trocar módulos no plugin (escolhida)** | Um export novo num módulo trocado precisa entrar na troca; o `typecheck` acusa |
| Editar os arquivos do upstream | Conflito em todo backport do frontend |
| Copiar as páginas de login para `web/src/kumi` | Seis páginas grandes que deixam de receber as correções do upstream |

### 5. Rotas que levavam a 404

| Rota | Antes | Agora |
|---|---|---|
| `/` | 404 no servidor; destino do login direto, do MFA e da troca de senha | página Kumi da sessão: quem entrou, "Trocar senha", "Configurar a verificação em duas etapas" (só sem MFA ativo) e "Sair". Sem sessão, vai ao login |
| `/account` | 404 (destino do MFA concluído fora do OAuth) | vai para `/` |
| `/login` (dentro da página) | página do `built-in` | carga completa, e o servidor redireciona (§1) |
| `/update-password`, `/forget` sem app | abriam o `app-built-in` | vão para a mesma página com o app padrão da organização da sessão |
| `/result` | página de "conta criada" do cadastro | sai do `KumiApp` e do filtro: o cadastro não existe |
| `/signup`, `/init-admin` | 404 | continuam 404, e nenhuma página aponta para eles |

**Login sem aplicativo de destino.** Sem `redirect_uri` (login direto em `/login/<tenant>`), o Casdoor manda para `/` ou `/account`. Enquanto não há console (Mado), o destino é a página da sessão acima.

| Opção | Contra |
|---|---|
| **Página da sessão em `/` (escolhida)** | Não leva a lugar nenhum; o usuário fecha a aba |
| Destino configurado por tenant (`/v1/branding` ou app padrão) | Campo novo na `/v1` e validação de URL sem ter para onde apontar hoje. Um destino mal configurado volta a dar 404 |
| Voltar ao login | O usuário entra e parece que nada aconteceu |

**Atacando:** "quando o Mado existir, a página da sessão fica sobrando." Não fica: o console entra pelo OAuth com `redirect_uri` e não passa por ela. A página continua sendo o destino do login direto e da troca de senha. Se um dia o tenant quiser mandar o login direto para outro lugar, o destino por tenant entra como acréscimo, com `/` como padrão.

**Sessão ativa e volta ao `authorize`.** O app do console nasce com `EnableAutoSignin`. Com sessão no tenant, o `authorize` emite o `code` sem pedir clique em "Continuar como ana", como qualquer IdP OIDC faz sem `prompt=login`. Isso também vale para a volta ao `authorize` depois de configurar o MFA, que antes parava nesse botão. Os apps de tenants já provisionados não mudam: não há clientes em produção.

**Troca voluntária de senha.** A página da sessão apaga o `signinUrl` guardado na aba antes de abrir a troca, e a troca volta para `/`. Antes, um `signinUrl` que sobrava de outro fluxo na mesma aba (por exemplo, a recuperação de outro tenant) mandava o usuário para o login errado.

**Configuração da página.** A configuração que o servidor injeta nas páginas (meta `casdoor-web-config` e cookie `jsonWebConfig`) sai sem `staticBaseUrl` (`https://cdn.casbin.org`) e sem `defaultApplication` (`app-built-in`). As telas da Kumi não carregam nada desse CDN. Ícones de provedor federado sem logo próprio passam a não ter imagem (pendência 6).

### 6. E-mail de recuperação

O provedor de e-mail gravado pela `/v1` ganha assunto e corpo padrão: "Your verification code", com o código (`%s`) e o nome do usuário. É o modelo que o Casdoor usa no envio. Personalizar o texto por tenant fica pendente.

### 7. Testes de navegador

`kagi/e2e/login_pages_integration_test.go` (tag `integration`):

- Postgres, Redpanda e Mailpit por Testcontainers, como os outros e2e.
- **Chromium em container** (`chromedp/headless-shell`, fixado por digest, Chromium 160), dirigido pelo `chromedp` (Go, MIT). O teste espera o `/json/version` do Chromium, não só a porta. Os campos são preenchidos com `Input.insertText`, porque o `SendKeys` e o `SetValue` do chromedp v0.16 não funcionam com o Chromium atual da imagem. O container alcança o fork por `host.docker.internal` (`host-gateway`). Nada de SaaS nem conta, e nenhum browser instalado na máquina.
- O fork sobe com o build real do frontend (`web/build`, que precisa ser gerado antes).
- **Tenant de plataforma, sem marca:** `/login` redireciona; marca Kumi; login do admin de bootstrap; MFA obrigatório configurado com TOTP; home; troca de senha (com a regra de tamanho legível); sair; login com senha nova e TOTP; recuperação pelo e-mail no Mailpit; login com a senha recuperada.
- **Tenant cliente, com marca:** `authorize` do console; marca do tenant (título, logo servido por HTTPS); login; MFA; o callback do console recebe o `code`; login direto; troca de senha; recuperação; login.
- **Em toda página:**
  - nada de "casdoor" ou "casbin" no texto, no título e nos atributos visíveis;
  - nenhum pedido a outro host além da origem e do host do logo do tenant;
  - nenhuma resposta 404 da origem;
  - nenhuma página 404 do frontend.
- Capturas em `KAGI_E2E_SCREENSHOTS`.
- O login direto, nos dois tenants, termina na página da sessão, que não oferece MFA a quem já tem. O login pelo `authorize`, com `redirect_uri`, termina no callback com o `code`.

### 8. Swagger da `/v1` aponta para a própria instância

A spec versionada (`kagi/api/openapi/kagi.v1.yaml`) mantém `https://auth.kumi.dev` em `servers`, e o teste de drift continua igual. A página `/v1/docs/` serve a spec com `servers: [{url: "/"}]`, que o Swagger resolve para a origem da página, e com o "Try it out" ligado. Usa o `WithServers` e o `WithTryItOut` que o `apidocs` da `libs/kumi-openapi` já tem: a lib não muda.

| Opção | Contra |
|---|---|
| **`"/"` relativo (escolhida)** | Atrás de um proxy que serve o Kagi sob outro prefixo, o prefixo precisa entrar no `WithServers`, como no Kura |
| `AUTH_ISSUER` | Num acesso por outro nome (porta local, túnel, BYOC atrás de outro host) o Swagger chama o issuer e não a instância aberta. O CSP da página (`connect-src 'self'`) bloqueia o pedido |
| Ler o `Host` do pedido | Confia num cabeçalho do cliente para montar a página; o relativo dá o mesmo resultado sem isso |

O "Try it out" só envia o token que o usuário cola em "Authorize". Com `KAGI_API_DOCS=protected` (padrão), a página já exige um token válido para abrir.

| Opção | Contra |
|---|---|
| **chromedp + Chromium em container (escolhida)** | API mais baixa que a do Playwright |
| Playwright com browsers baixados na máquina | Baixa e executa binários fora de container; o modo automático desta sessão recusou |
| Cypress (já está no `web/` do upstream) | Roda em Node, longe do harness Go que sobe o fork, o Kafka e o Mailpit |

## Consequências

- **Divergência do upstream:**
  - backend:
    - `routers/theme_filter.go` (1 linha);
    - `routers/branding.go` (2 marcadores);
    - `controllers/mfa.go` (o rótulo do TOTP, 2 linhas no lugar de 6);
    - `main.go` (1 chamada);
    - `conf/web_config.go` (1 chamada);
  - frontend: nenhum arquivo do upstream muda; tudo é arquivo novo em `web/src/kumi/`, `web/public/favicon.svg` e o plugin.
- **Backport:** um patch do upstream num módulo trocado (§4) chega às telas só pelo que a troca reexporta. Um export novo ou mudado num desses módulos precisa ser revisto na troca.
- O `index.html` do upstream mudar quebra o build Kumi de propósito.
- O `go.mod` ganha `chromedp` e `cdproto`, só usados no e2e.

## Pendências

1. Texto do e-mail de recuperação por tenant e por idioma.
2. Idioma: as telas seguem o idioma do navegador, com o inglês como padrão. Decidir se o padrão da Kumi passa a ser português.
3. A troca de senha voluntária reaproveita a página da troca obrigatória, e o título diz "You need to update your password".
4. Fechar também o envio de código para o `built-in` no `send-verification-code` (o corpo não é lido pelo filtro; hoje só a flag e a falta de provedor seguram).
5. Trocar a marca padrão da Kumi pela identidade visual final quando ela existir.
6. Logos padrão dos provedores federados servidos pelo próprio Kagi, no lugar do CDN do upstream.

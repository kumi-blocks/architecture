# 42: Um padrão único de acesso: quem pode chamar, sobre o tenant de quem e em qual instalação

- **Status:** Aceito em 2026-12-22, com as decisões do dono no fim. Implementado, com o que falta na seção "O que continua aberto"
- **Data:** 2026-12-22
- **Base:** ADR 02 (dono de cada validação), 03 (D8), 08 seção 8, 09, 16 (DPoP e MFA), 26, 29, 32 (escopos declarados no contrato), 35, 40 (marcas impostas pela API) e 41
- **Ajusta:** `03` D8 (as exceções passam a sair do contrato), `23` seção 4 (o que o registro de acesso leva, e o destino do que não pode ser gravado), `29` ponto B (até quando vale o onboarding, o convite e o contato de recuperação), `32` seções 2.1 (a marca `platform_only` dá lugar a `callers`) e 2.5 (a regra contra escalada cresce), `35` (chave própria no lugar de segredo partilhado entre serviços), `41` seção 7 (a checagem do app do Kanri vira regra comum)
- **Ajustado por:** `43` seção 7 (um escopo `own` pode aceitar um serviço, só pela conexão que o cliente criou).
- **Emenda (2026-12-24, ADR 43):** as seções 1, 3 e 4 já trazem a conexão. A `kumi-auth` aceita a declaração desde a entrega 3.1 do `43`, e a conexão existe no Kagi desde a 3.2. Faltam a tela no Mado (3.3) e o Mamori declarar `service:kura` (3.4). Até lá, nenhum escopo `own` nomeia um serviço.

## Contexto

O pedido do dono: uma forma padronizada e unificada de gerenciar escopos de rota, quem pode chamar quem, de quem e o quê, no SaaS e no BYOC.

O escopo diz **o quê**. Faltam três respostas no mesmo lugar: **que tipo de chamador**, **sobre qual tenant** e **em qual instalação**. Cada serviço as resolvia no próprio código, com checagens parecidas. Uma regra repetida em vários lugares é difícil de revisar, de testar e de mostrar ao cliente.

Este ADR guarda as decisões e as regras. O andamento de cada fase é acompanhado fora deste repositório.

## Opções

Critérios: falhar fechado, uma fonte só, BYOC sem internet, custo no caminho do dinheiro do Kura, simplicidade para um time pequeno, só self-hosted, e a distância até o que existe.

| Opção | A favor | Contra | Veredito |
|---|---|---|---|
| **A. Regra no escopo, no `x-kumi-scopes` do serviço, imposta pela `kumi-auth`** | Já é a fonte do Kagi (concede), da `kumi-auth` (autoriza) e do Mado (mostra). A mesma linha decide **quem recebe** e **quem usa**. Sem rede nem peça nova | Duas rotas do mesmo escopo não podem ter regras diferentes: divide-se o escopo | **Escolhida** |
| B. Regra em cada operação (`x-kumi-access`) | Fica ao lado do handler | O Kagi concede por escopo e só veria a regra por derivação. Todas as rotas de um escopo teriam de dizer o mesmo: é a opção A escrita uma vez por rota | Segunda |
| C. Arquivo central na `libs`, por escopo | Revisão entre serviços antes do merge | Tira do produto a declaração que o ADR 32 lhe deu. Escopo novo pede dois PRs. A revisão se consegue na matriz (seção 6) | Rejeitada |
| D. Tabela central por rota, ou serviço de política | Um lugar para olhar | É o `routes.yaml` que o ADR 02 eliminou. Como serviço, põe rede e um ponto único de queda no caminho do dinheiro | Rejeitada |
| E. OPA, Cedar ou OpenFGA | Regras ricas e por objeto | Nossas regras são pertinência a listas curtas. [OPA](https://www.openpolicyagent.org/docs/integration) e [Cedar](https://docs.cedarpolicy.com/auth/authorization.html) cabem numa biblioteca, mas trazem outra linguagem; o OpenFGA traz mais um armazenamento para o cliente BYOC operar | Rejeitada |
| F. Malha com mTLS | Prova qual processo chama | Não sabe quem é a pessoa, o tenant nem o segundo fator. O cliente teria de instalar a malha | Rejeitada como autorização |

## Decisão

**Cada escopo declara, no contrato do serviço que o aplica, quem pode chamar e sobre o tenant de quem. O Kagi só concede o escopo a quem está na lista, e a `kumi-auth` recusa a rota a quem não está. O Kagi assina no token que tipo de chamador é aquele. O que não foi declarado não sobe.**

### 1. O vocabulário

Campos novos de cada escopo em `x-kumi-scopes`:

| Campo | Valores | Significado |
|---|---|---|
| `callers` (obrigatório) | `person` | Uma pessoa, no próprio tenant |
| | `app` | Um app criado por um tenant |
| | `operator` | Uma **pessoa** do tenant que opera a instalação: a Kumi no SaaS, o próprio cliente no BYOC. App nunca é operador |
| | `service:<nome>` | Um serviço da Kumi com chave própria |
| `tenant` (obrigatório) | `own` | Só o `tid` do token. Um serviço entra aqui só por uma conexão (seção 3) |
| | `customers` | O registro de controle de outros tenants. **Só existe no SaaS** |
| | `installation` | O que é da instalação inteira: planos, chaves de assinatura, registro |
| `grants` | `credential` | A rota cria ou troca um meio de entrar, ou dá acesso a alguém |
| | `invitation` | O meio de entrar vai só para a pessoa convidada, nunca para quem chamou |

O **segundo fator** continua nas marcas `money`, `step_up` e `fresh_mfa` (ADR 40). `separated` fica. `platform_only` sai: passa a ser o mesmo que `callers` não ter `person` nem `app`.

O **tipo de instalação** não é um campo. Só as rotas que agem sobre outro tenant mudam entre SaaS e BYOC, e isso `customers` já diz. Os serviços que têm escopo `customers` (Kagi e Kanri) exigem `KUMI_INSTALLATION=saas|byoc`, sem padrão. Em `byoc`, essas rotas não são registradas e respondem 404, e o serviço não sobe se a configuração se contradiz (por exemplo, com o Kanri na lista de serviços).

Quatro exemplos (descrição e rótulos omitidos):

```yaml
x-kumi-scopes:
  scopes:
    - {name: "kura:transactions:write", callers: [person, app], tenant: own, marks: [money]}
    - {name: "kagi:tenants:apply", callers: ["service:kanri"], tenant: customers}
    - {name: "kanri:tenants:lifecycle", callers: [operator], tenant: customers, marks: [fresh_mfa]}
    - {name: "kagi:apps:write", callers: [person, app], tenant: own, grants: credential, marks: [step_up]}
```

A rota não muda: continua dizendo só o seu escopo em `security`.

**Rota sem escopo** precisa dizer por quê, com `x-kumi-open: {class, reason}`. As classes são `public` (saúde, JWKS, documentação), `token` (qualquer token válido: catálogo, marca) e `console` (a asserção do Mado, no login). As rotas do Kagi que não estão no contrato entram numa tabela única, com a mesma forma e o mesmo limite de tenant. Sem escopo e sem `x-kumi-open`, o serviço não sobe.

**Quando dividir:** se duas rotas do mesmo escopo precisam de regras diferentes, o escopo está errado. É o caso de `kagi:tenants:write`, que vira `kagi:tenants:apply` (o Kanri aplica o estado) e `kagi:domains:release` (um operador libera um domínio). `kagi:tenants:onboard` vira `kagi:tenants:invite`.

### 2. Quem é o chamador vem assinado

Claim novo `kumi_caller`: `person`, `operator`, `app` ou `service:<nome>`, calculado num só ponto da emissão do Kagi, junto do `tid`. Nada que um tenant configure o altera.

- `operator` é a pessoa do tenant da plataforma, e também vale como `person` no próprio tenant: a equipe da Kumi administra as próprias pessoas e lê a própria trilha como qualquer cliente. No BYOC, toda pessoa é `operator`, e está certo: a instalação é dela.
- Pessoa e app passam a ter uma definição só. Os serviços deixam de decidir isso cada um por si.
- Token sem o claim é recusado. Quem usar outro emissor no BYOC (ADR 23 seção 14) precisa emiti-lo, como já precisa do `tid`.

### 3. Como um serviço prova quem é, e quem chama quem

**A prova é uma chave própria, não um segredo partilhado.** O serviço pede o token ao Kagi com `private_key_jwt` ([RFC 7523](https://www.rfc-editor.org/rfc/rfc7523)), como o Mado já faz (ADR 29, C1): um anel da `kumi-keys` (`kanri-client`) e a parte pública num endereço JWKS do próprio serviço. O Kagi lê na configuração a lista de serviços (nome e endereço das chaves) e, a cada subida, **reconcilia** os apps deles. Nenhuma rota de `/v1/apps` cria ou muda esse tipo de app. Só ele recebe `kumi_caller: service:<nome>`.

**"A pode chamar a rota R de B"** se declara uma vez, em B: `callers: ["service:a"]` no escopo de R. O Kagi tira daí os escopos do app de A, menos os `own`, que só saem por uma conexão. Um serviço citado num contrato e ausente da lista de nomes conhecidos quebra o CI do Kagi.

**A regra do Kanri vira a segunda linha do exemplo.** Uma pessoa ou outro app recebe 403 antes do handler, com a recusa na trilha da plataforma, como já é desde o ADR 41. No BYOC a rota nem existe.

**Rotação:** o anel publica a chave nova ao lado da antiga, passa a assinar com ela e retira a antiga depois da validade da asserção mais o cache do JWKS. Não há troca combinada entre dois lados. Se uma chave vazar, retira-se a chave e revoga-se o `client_id` em `kagi.access.v1`. Tirar um serviço da lista desativa o app dele.

**Um serviço que age por um cliente precisa de uma conexão (ADR 43, seção 7).** Num escopo `own`, `service:<nome>` só recebe token para o tenant que criou a conexão, por ato de uma pessoa dele. O tenant vem do token, como para qualquer chamador: o serviço não o escolhe na requisição. O cliente vê a conexão e pode apagá-la. O primeiro caso é o Kura chamando o Mamori.

A `kumi-auth` confere a declaração do escopo, mas não sabe o que é uma conexão. Quem garante que sem conexão não há token é o Kagi, na emissão.

**Um escopo `own` que aceita serviço não pode dar leitura de dado do cliente.** Cada operação de um escopo assim diz em `x-kumi-service` por que a resposta não dá dado do cliente ao serviço, e nenhuma é `x-kumi-audit: sensitive`. A `kumi-auth` recusa o contrato sem o motivo.

| Opção | Contra | Veredito |
|---|---|---|
| A. Recusar todo `GET` e toda operação `sensitive` | Proíbe `GET /decisions/{id}/outcome`, de que o Kura precisa (ADR 43). Um `POST` que devolve dado passa | Rejeitada |
| B. Pedir o motivo só no `GET` | O `POST` continua sem controle | Rejeitada |
| **C. Pedir o motivo em toda operação do escopo** | Uma linha a mais em cada operação, hoje cinco, no Mamori | **Escolhida** |

Uma rota nova não chega ao serviço sem alguém escrever o motivo. **O limite:** a `kumi-auth` confere que o motivo existe, não que é verdade. A revisão do contrato continua necessária, e cada motivo precisa de um teste no produto que prove o que ele diz.

**Apps administrativos de uso geral não fazem parte do padrão.** Todo app tem dono: ou uma pessoa do tenant o criou, com os escopos que escolheu, ou é de um serviço, com chave própria. A conexão junta os dois: o cliente a cria, e a chave é do serviço. Os dois primeiros operadores da instalação vêm da configuração (`KAGI_BOOTSTRAP_ADMIN_*` e `KAGI_BOOTSTRAP_SECOND_OPERATOR_*`).

O token de ServiceAccount do Kubernetes também serviria como prova. Ficou de fora: exigiria confiar no emissor de cada cluster e não funciona no ambiente local. Um jeito só.

### 4. O que o sistema garante por construção

**Na subida e no CI**, a `kumi-auth` recusa o contrato que fere uma destas:

| # | Regra | O que garante |
|---|---|---|
| 1 | Todo escopo tem `callers` e `tenant`, com palavras conhecidas | Nenhuma rota fica sem regra |
| 2 | `own` só aceita `person`, `app` e `service:<nome>`. Com serviço, o escopo não pode ter `grants` nem `fresh_mfa`, e cada operação diz em `x-kumi-service` por que não dá dado do cliente. A rota não tem `tenant_id` em caminho, query ou corpo | O tenant vem sempre do token, e um serviço nunca dá acesso a um cliente |
| 3 | `customers` só aceita `operator` e `service:*` | Um cliente só age sobre si |
| 4 | `customers` nunca tem `grants: credential`, e a resposta não tem campo de senha, segredo ou link | **A Kumi não recebe um meio de entrar no cliente** |
| 5 | `installation` só aceita `operator` | O que é da instalação passa por uma pessoa |
| 6 | `grants` exige `step_up` ou `fresh_mfa`; com `operator`, sempre `fresh_mfa` | Dar acesso pede segundo fator |

**Ao conceder**, o Kagi aplica:

| # | Regra | O que garante |
|---|---|---|
| 7 | Um escopo só vai para um tipo que está em `callers`. Vale ao conceder e a cada emissão de token | Quem recebe e quem usa seguem a mesma linha |
| 8 | Só se concede o que se tem (ADR 32, 2.5). Exceção: um escopo de tenant que só aceita `app`, que nenhuma pessoa pode ter, é concedido por quem tem todos os escopos do `tenant-admin` | Ninguém cria alguém mais forte que si, e o administrador consegue criar o app de um produto que só atende apps |
| 9 | Mudar o meio de entrar de outra pessoa exige ter os escopos dela | A regra 8 vale também para pessoas que já existem |
| 10 | Mudar como o tenant inteiro entra exige `fresh_mfa` e todos os escopos do `tenant-admin`, e é ato de pessoa | É uma decisão do administrador do tenant |

O suporte que o ADR 32 quis continua com `kagi:users:status`, dentro da regra 9.

Com o padrão completo, vale a regra do dono: **nenhum operador e nenhum serviço da Kumi obtém, pela API, acesso a dado de cliente, nem direto nem criando uma credencial.** O dado só é lido com token do próprio tenant (RLS pelo `tid`), nenhuma rota emite token de outro tenant, e nenhuma rota de operador entrega credencial. A ressalva é a conexão: um serviço age por um tenant só pela que o cliente criou, num escopo que não lê dado, visível e revogável (ADR 43). Que o escopo não lê dado está escrito em cada operação dele, e conferir isso é da revisão do contrato (seção 3). Os limites estão nas seções 5 e 8.

### 5. O primeiro admin, e o admin perdido

**O que já vale.** Os quatro itens abaixo e a recuperação pelo contato. A plataforma convida, reenvia e cancela o convite só **enquanto ninguém entrou** naquele tenant, por senha ou por SSO. O Kagi grava a primeira entrada uma vez, e ela não se apaga, mesmo que a pessoa seja desativada ou removida. Dali em diante a resposta é 409 (`KAGI-0047`). Quem entrou por SSO conta como ativado.

**O que este ADR decide para o convite:**

1. O operador informa o email do primeiro admin. O Kagi manda um link de uso único direto a ele. Nem a resposta nem a trilha trazem link ou senha. No SaaS, o envio usa o servidor de email da instalação, que vem do ambiente.
2. Há **um convite por vez**. Um novo cancela o anterior.
3. **Um segundo operador confirma o email antes do envio**, como já acontece ao fechar um tenant.
4. O primeiro acesso de cada admin mostra quem mais tem acesso ao tenant. O ato fica na trilha da Kumi e na do cliente, mesmo com o Kiroku desligado (ADR 41, seção 6).

**Admin perdido.** O `tenant-admin` cadastra antes um contato de recuperação, com `fresh_mfa`. O operador só dispara o convite para esse contato, sem ver nem mudar o endereço. Todos os admins são avisados, e o link só vale depois de 72 h, prazo em que qualquer admin cancela. Sem contato, não há caminho pela Kumi. O primeiro acesso ao console pede esse contato ou um segundo admin.

**Depois de recuperado.** O contato vira o admin, com senha e segundo fator novos, também num tenant que exige SSO: ele entra por senha, como acesso de emergência. O acesso dos admins de antes é desligado, com aviso, e o novo admin religa quem deve continuar. O contato usado sai, e o console pede outro. Trocar ou remover o contato avisa o anterior e os admins. Isso, como suspender ou fechar o tenant, encerra a recuperação em andamento.

**O segundo operador.** Vale para o convite do primeiro admin e para todo escopo que só um operador pode ter, venha de onde vier. Quem pediu não confirma, nem a própria pessoa, e o pedido vence em 24 h. A regra está no cálculo dos escopos de cada pessoa: o que ninguém confirmou não entra no token. Os dois primeiros operadores vêm da configuração, que é também a saída quando não há quem confirme. `KAGI_SECOND_OPERATOR=off` dispensa o segundo, e o Kagi só o aceita com `DEPLOYMENT_ENV` definido como `local` ou `dev`: sem a variável, não sobe. Ele avisa no log e no console, e a trilha marca o que alguém confirmou sozinho.

**O limite.** Dizer quem é o dono de um tenant novo é palavra da Kumi. Nenhuma regra de rota substitui essa conferência: ela é controle humano, com registro, e por isso pede duas pessoas.

No BYOC, o primeiro admin vem da configuração (`KAGI_BOOTSTRAP_ADMIN_*`), do próprio cliente. As rotas de recuperação da plataforma não existem ali: quem perde os admins põe um `KAGI_BOOTSTRAP_ADMIN_USERNAME` novo e reinicia o Kagi.

### 6. Onde se aplica e como se testa

Ordem na `kumi-auth`: token, chamador, escopo, segundo fator, estado do tenant, limite de taxa, handler. A regra é resolvida na subida; por requisição são comparações em memória. Num protótipo fora dos repositórios, a decisão da rota de dinheiro custou 3 ns, sem alocação. O custo real continua sendo verificar a assinatura.

O Kagi monta a política pelo mesmo leitor de contrato dos outros. As checagens próprias de cada serviço saíram.

| Teste | Onde |
|---|---|
| Toda rota tem regra, todo escopo tem rota, e as regras 1 a 6 | Subida e CI de cada serviço |
| **Matriz rota × chamador, gerada do contrato:** manda a toda rota um token de cada tipo, sem token, com `aud` errada e, no Kagi e no Kanri, nas duas instalações. Quem não está na lista tem de receber a recusa prevista. Estende o `authtest`. Ninguém escreve teste por rota | Cada serviço |
| Regras 7 a 10, e a prova de que nenhuma rota `customers` deixa uma credencial utilizável no tenant | Kagi, integração |
| Matriz em arquivo versionado. Um acesso que **se alarga** aparece no PR do serviço, e o `openapi-publish` pede a revisão do dono do acesso no PR de docs | Cada serviço, `tools`, `kumi-api-docs` |
| A decisão de quem chama só existe na `kumi-auth`, com exceções listadas | Teste de cada serviço, com `authtest.FindCallerChecks` |

**Recusas:** o registro de negação ganha o motivo (`caller`, `scope`, `second_factor`), o tipo de chamador e o tenant citado. A de um operador ou serviço fica na trilha da plataforma, que é o tenant dele. Uma métrica por motivo não depende do Kiroku, que o cliente pode ter desligado.

**O que já vale no registro de acesso:** ele leva o padrão da rota em `http.route` e o caminho pedido em `url.path`, limpo e com limite de tamanho. O que nunca poderá ser gravado na trilha vai para a DLQ do grupo, com métrica, e pode ser reprocessado. Uma falha passageira do banco espera. Uma entrada ruim não segura as seguintes (ADR 23, seção 4).

### 7. Onde se vê

- **Equipe e clientes:** a matriz serviço × escopo × chamador × tenant, gerada no `kumi-api-docs` (página `acessos`), com duas seções fixas: o que a plataforma faz no tenant de um cliente, e qual serviço chama qual.
- **Operador:** a mesma matriz em Operação (`/ops/access`), no Mado, que já embute os contratos.
- **Cliente, em Apps e Pessoas:** o que cada um pode chamar, a partir dos escopos. O editor de apps só oferece escopos que um app pode ter.
- **Cliente, "O que a Kumi pode fazer no seu tenant":** a lista dos escopos `customers` em linguagem comum, com os atos já registrados (`/org/kumi-access`).
- **Proxy do Mado:** segue a mesma matriz. Só encaminha operações cujo chamador é o tipo da sessão.

### 8. O que o padrão não cobre

O padrão decide quem chama uma rota. Estas partes têm regra própria:

| O que | A regra |
|---|---|
| **Mensageria e coleta de telemetria** | Não passam por rota. Ganham autenticação própria antes do primeiro cliente em produção: um usuário por serviço, com permissão por prefixo, e rede restrita (ADR 08 seção 8). Não com token do Kagi: no Redpanda, o [login por OIDC exige licença paga](https://docs.redpanda.com/current/get-started/licensing/overview/) |
| Banco de dados | Segue os ADRs 07 e 36: RLS, papéis separados para migrar e para atender, e cada processo só com a credencial do papel que usa |
| Chaves de assinatura e cofre | Seguem o ADR 35 |
| Revogação | Segue os ADRs 03 (D2) e 25, em todo serviço que aceita token |
| Conteúdo da resposta de uma rota `customers` | A regra conhece o tenant, não o conteúdo. Vale a revisão da matriz |
| Trabalho agendado | Não é requisição. O agendador do Kura consulta o mesmo `Gate` das rotas antes de cada lançamento (ADR 21) |

## Migração

Cada fase funciona sozinha. Tamanhos: S, M, L.

| Fase | Repositório | O que muda | Tamanho | Risco |
|---|---|---|---|---|
| 0 (feita) | kagi, libs, kiroku, kura | O que não esperava o padrão (abaixo) | S | Baixo |
| 1 (feita) | libs | Campos novos, regras 1 a 6, `x-kumi-open`, matriz gerada no `authtest`. Até a fase 7, um contrato sem os campos novos seguia no modo antigo | M | Baixo |
| 2 (feita) | kagi | O padrão no emissor: `kumi_caller`, `KUMI_INSTALLATION`, escopos declarados e divididos, concessão e lista de serviços | L | **Alto:** é o emissor |
| 3 (feita) | kanri, kumi-helm, kumi-gitops | Declara os escopos e entra com a chave própria | M | Médio |
| 4 (feita) | kura, nagare, kiroku | Declaram os escopos | S cada | Baixo |
| 5 (feita) | kagi, mado | Segundo operador, contato de recuperação (seção 5) e a saída do app administrativo de uso geral | L | **Alto:** muda como um cliente entra |
| 6 (feita) | mado, kumi-api-docs, tools | As telas da seção 7, a matriz publicada e a revisão exigida | M | Baixo |
| 7 (feita) | libs, e todo serviço que usa a `kumi-auth` | Sai o modo antigo: contrato sem os campos não sobe em lugar nenhum | S | Médio |

**O que a fase 0 deixou valendo:**

- O onboarding fecha na primeira entrada no tenant (seção 5).
- Só uma pessoa da plataforma, com o segundo fator, libera um domínio de email. Um app é recusado.
- O Kagi só lê a credencial de quem chama no cabeçalho `Authorization`, e ela vale só para aquela requisição. A senha de uma pessoa só é conferida nas rotas de login da `/v1`, com os limites e a trilha delas.
- O registro de acesso tem formato limitado, e o que não pode ser gravado vai para a DLQ (seção 6).
- O agendador do Kura não lança para um tenant suspenso ou fechado (ADR 21).

**O que a fase 2 deixou valendo:**

- Todo access token leva `kumi_caller`, e `KUMI_INSTALLATION` é obrigatória para o Kagi subir.
- Os escopos do Kagi declaram `callers` e `tenant`, e as regras 1 a 10 valem nele.
- Os escopos divididos: `kagi:tenants:apply` e `kagi:domains:release` no lugar de `kagi:tenants:write`, e `kagi:tenants:invite` no lugar de `kagi:tenants:onboard`. Uma migração na subida do Kagi refez as concessões gravadas.
- O convite por email (seção 5, itens 1 e 2) já vale.

**O que a fase 3 deixou valendo:**

- Os escopos do Kanri declaram `callers` e `tenant`. Os de operador só aceitam uma pessoa do tenant da plataforma, e ligar uma extensão só aceita uma pessoa. Na subida, o Kagi tira das concessões gravadas o que a declaração não dá.
- `KUMI_INSTALLATION` é obrigatória também para o Kanri. Em `byoc`, ele não tem as rotas `customers` nem chama o Kagi.
- O Kanri entra no Kagi só com a própria chave, o anel `kanri-client`, e pede o escopo `kagi:tenants:apply` pelo nome. A parte pública sai em `/.well-known/jwks.json`, dentro do cluster, e o Kagi a lê de `KAGI_SERVICES`. O segredo partilhado saiu dos dois lados.
- Nenhum dos dois espera pelo outro para subir. O Kanri tenta de novo até o Kagi aceitar.

**O que a fase 4 deixou valendo:**

- Todo produto declara `callers` e `tenant`. No Kura, no Nagare e no Kiroku todo escopo é `own` e aceita uma pessoa ou um app do tenant do token, nunca um serviço. Um operador entra ali como pessoa do tenant dele. As marcas não mudaram, e nenhuma concessão gravada saiu.
- Nenhum escopo dos três tem `grants`. O segredo de uma assinatura do Nagare assina as entregas para o cliente e não abre nada na Kumi, e a exportação do Kiroku sai pela própria rota, com o token.
- O Kiroku grava o tipo do ator de um acesso pelo `kumi_caller` do token.
- No Kura, a regra custa uma comparação em memória por requisição, sem consulta, trava nem alocação. Isso foi conferido no código; a latência sob carga ainda não foi medida.

**O que a fase 5 deixou valendo:**

- O convite do primeiro admin e o acesso de operador esperam um segundo operador (seção 5). O fechamento de um tenant já era assim, no Kanri.
- O contato de recuperação, com os escopos `kagi:recovery:read` e `kagi:recovery:write` para o cliente e `kagi:tenants:recover` para o operador. A resposta ao operador só diz se existe contato.
- O console mostra, no primeiro acesso, quem mais administra a organização, e pede um contato ou um segundo admin enquanto falta.
- O Kagi não cria mais o app `admin` em nenhum tenant, e apaga na subida os que existiam. `KAGI_PLATFORM_ADMIN_SECRET` saiu.

**O que a fase 6 deixou valendo:**

- As telas da seção 7, sem redesenho. A do cliente lê a trilha dele e mostra o que os operadores da Kumi fizeram, também com o Kiroku desligado. Ela não existe no console da instalação do cliente, onde esses escopos não existem.
- O proxy do Mado só encaminha uma operação a uma sessão do tipo que o contrato aceita. As outras respondem como uma operação que não existe, e não entram no menu. Um contrato que não diz quem chama impede o Mado de subir.
- A matriz publicada sai dos contratos publicados. De um contrato que ainda não diz quem chama, a página diz só isso.
- O `openapi-publish` compara quem pode chamar cada rota com a versão anterior e mostra a diferença no resumo. Quando alguém ganha acesso, o PR de docs leva a etiqueta `access-widened`, sai do auto-merge e recebe o status `access-review`, que espera a aprovação do dono do acesso no último commit. Uma primeira versão conta como acesso que se alarga.

**O que a fase 7 deixou valendo:**

- Um escopo sem `callers` ou sem `tenant` impede a subida de todo serviço, e não entra no catálogo do Kagi. A política montada em código, para quem não tem contrato OpenAPI, segue as mesmas regras.
- Um token sem `kumi_caller` é recusado em todo lugar.
- `platform_only` não é mais uma marca do contrato. O Kagi ainda o usa como nome derivado de `callers`, nas regras de profile e na resposta de `GET /v1/scopes`.

**O que continua aberto:**

- **A conexão** (seção 3): entregas 3.3 e 3.4 do ADR 43.
- **Os motivos e os testes do Mamori** (seção 3): um `x-kumi-service` em cada operação de `mamori:decisions:write`, com um teste que prove cada um. Entram com a declaração de `service:kura` (3.4).
- **Autenticação da mensageria e da telemetria** (seção 8 e decisão 5), antes do primeiro cliente em produção.
- **Os dois operadores reais** da produção, na configuração da instalação.
- **O status `access-review` como obrigatório** na `develop` do `kumi-api-docs`. O status já aparece no PR; torná-lo obrigatório é uma regra do repositório, pronta em `tools/scripts/protect-branches.sh` com `ACCESS_REVIEW=1`. Ela também encerra o push direto nessa branch.
- **A latência do Kura sob carga** com a regra nova, ainda não medida.
- **O e2e com dois operadores e com o email de recuperação.** As regras têm teste de integração no Kagi; o caminho inteiro no navegador, não.

**A ordem que importa:** o Kagi emite `kumi_caller` antes de alguém exigi-lo. O token dura 5 min, então a virada é curta. A prova por chave entra no Kagi antes de entrar no Kanri. Entre as duas subidas, os tenants novos esperam em `provisioning`. As concessões gravadas com os nomes antigos são refeitas numa migração do Kagi, na fase 2.

## Rejeitado

| O que | Por que |
|---|---|
| Permissão por objeto (este ledger, esta conta) | É regra do caso de uso, e nenhum cliente pediu |
| Condições ou linguagem dentro da regra | Se uma rota precisa de "se", são dois escopos ou uma regra do domínio |
| Política editável em execução | Mudar quem pode chamar passa por PR e revisão |
| Campo para o tipo de instalação | Nenhuma rota precisa dele além das `customers` |
| Estender só a marca `platform_only` | Não separa um serviço de um operador, nem pessoa de app |
| Acesso de suporte ao tenant do cliente | Ninguém pediu. Se vier, é uma concessão **do cliente**, com prazo, nunca uma rota de operador |
| Declarar tópicos do Kafka no mesmo bloco | O AsyncAPI já os declara |

## Consequências

- **Melhor:** a pergunta "quem pode chamar isto?" tem uma resposta, no contrato, e a mesma linha vale para conceder, autorizar, testar e mostrar.
- **Quebra para o cliente:** os escopos que mudam como as pessoas entram ficam só para pessoas. O editor de apps explica o motivo.
- **Para a Kumi:** rota de operador é sempre de uma pessoa, nunca de um app, nem para ler. O inventário não achou automação que dependa disso.
- **O SaaS depende de email** para um cliente entrar. Sem servidor configurado, o convite é recusado com erro claro. O ambiente de dev precisa de um servidor de email de teste.
- **A Kumi precisa de dois operadores** para convidar o primeiro admin de um cliente e para dar acesso de operador. Só `local` e `dev` podem dispensar o segundo.
- **Escolher o escopo certo para uma rota continua sendo revisão humana.** A matriz versionada ao lado do contrato e a comparação do `openapi-publish` mostram o que mudou; decidir é de quem revisa.
- **A `kumi-auth` decide por todos.** Ela pede o teste mais rigoroso. Em troca, saíram as cópias da mesma decisão em cada serviço. O que ainda lê o tipo do chamador fora dela está na lista de exceções do teste de cada serviço, com o motivo.
- **Mudar o padrão mexe em todo serviço.** Uma regra nova na `kumi-auth` só vale quando cada serviço sobe a versão dela.

## Como verificar

- Tirar `callers` de um escopo do Kura: o serviço não sobe e o CI falha.
- Subir o Kagi com `KAGI_SECOND_OPERATOR=off` e sem `DEPLOYMENT_ENV`: ele não sobe.
- No console de um cliente, chamar pelo proxy uma operação só de operador: 404 `MADO-0004`.
- Dar um chamador novo a um escopo: o PR de docs leva a etiqueta `access-widened` e o status `access-review` fica pendente até a aprovação.
- Declarar `customers` com `grants: credential`: não sobe.
- A matriz gerada passa em cada serviço, nas duas instalações: toda combinação fora da lista recebe a recusa prevista, com o registro na trilha certa.
- Convidar o primeiro admin: a resposta e a trilha não têm senha nem link. Depois do primeiro acesso, por senha ou SSO: 409.
- Dar o profile de operador a alguém: o token da pessoa não tem escopo de operador até outro operador confirmar.
- Iniciar a recuperação de um tenant: o link é recusado antes de 72 h e depois de um admin cancelar.
- Trocar a chave do Kanri com o tráfego correndo: nenhuma chamada falha, e a chave velha é recusada depois do prazo.
- Subir o Kagi com `KUMI_INSTALLATION=byoc`: as rotas `customers` respondem 404.
- Depois da migração, nenhum token sai com escopo fora de `callers`.

## Decisões do dono (2026-12-22)

1. **Um segundo operador confirma o email do primeiro admin**, a partir do primeiro cliente real.
2. **Cliente sem admin e sem contato de recuperação:** a Kumi **não** recupera o acesso. Não há exceção.
3. **Dar perfil de operador exige um segundo operador**, junto com a 1, para que a confirmação seja mesmo de duas pessoas.
4. **Sem app administrativo de uso geral na plataforma.** Um cliente BYOC que precise de automação usa um app criado pelo admin dele.
5. **Mensageria autenticada antes do primeiro cliente em produção**, com rede restrita.
6. **O Kura não lança transações agendadas de um tenant suspenso ou fechado.** Já vale; a regra está no ADR 21.
7. **O `tenant-admin` inteiro concede a um app o escopo que só aceita apps** (2026-12-23). É a exceção da regra 8. O primeiro caso é `mamori:decisions:write` (ADR 43): sem ela, ninguém no cliente conseguiria criar o app.

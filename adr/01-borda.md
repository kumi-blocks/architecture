# 01: A borda da Kumi em cada cenário

- **Status:** Aceito em 2026-12-17 (decisões em `05-decisoes-aprovadas.md`)
- **Data:** 2026-12-17
- **Base:** `00-contexto.md`
- **Afeta:** ADR-0014 (borda Envoy + Torii), ADR-0027 (seções 1, 2, 4 e 11.6), ADR-0030 (seção 3, passthrough do `api`), ADR-0034 (rotas da borda)
- **Temas vizinhos:** `02-validacao-unica.md`, `03-seguranca-do-token.md`, `04-planos-cotas-licenca.md`
- **Emenda (2026-12-22, ADR 42):** quem lê o `X-Forwarded-For` é o serviço. `AUTH_TRUSTED_PROXIES` lista os CIDRs ou endereços dos proxies na frente dele: o IP de quem chama é o primeiro valor, da direita para a esquerda, que não é um deles. Sem a lista, ou quando a conexão não vem de um proxy dela, vale o endereço da conexão. A leitura fica na `kumi-auth`, igual em todos os serviços, e o valor continua só para registro e limite, nunca para autorizar.

## Contexto

### O problema

O usuário quer fechar a borda e o controle de acesso com quatro critérios: seguro, correto, performático e **cada validação feita uma vez, num dono só**. O produto não pode ter um modo "com gateway" e outro "sem gateway", e o cliente que leva só o Ledger não pode carregar peças sem sentido para ele.

A borda precisa servir três cenários:

1. **SaaS multi-tenant**, na nossa nuvem, com vários produtos.
2. **BYOC com dois ou mais produtos**, no cluster do cliente.
3. **BYOC só com o Ledger (Kura)**. O cliente costuma ter gateway, WAF e IdP próprios.

### O que existe hoje, e o que se valida duas vezes

Levantado no código (`services/edge-torii`, `kumi-blocks/kura`, `libs/kumi-auth`) e no ADR-0014:

| Checagem | Envoy (borda) | Torii (ext_authz e rate limit) | Kura (produto) |
|---|---|---|---|
| TLS | sim | | |
| Normalização do caminho e roteamento por prefixo | sim | | roteador próprio |
| Corpo até 1 MiB | sim (`buffer`, 413) | | **sim** (`MaxBytesReader` em `httpkit/request_body.go`, 1 MiB) |
| Assinatura do token, `iss`, `exp` | | sim | **sim** (`kumi-auth`) |
| Audiência | | sim | **sim** |
| Escopo da rota | | sim (`routes.yaml`, cópia à mão) | **sim** (do próprio OpenAPI, nega por padrão) |
| Tenant do token | | sim | **sim** |
| Tenant existe e não está suspenso | | sim (entitlements do Hashira) | não |
| Módulo contratado | | sim (`KUMI-0003`) | não |
| Rate limit por tenant | | sim (GCRA no Valkey) | não |

Três conclusões:

- **Token, audiência, escopo, tenant e tamanho do corpo já são validados duas vezes.** O ADR-0014 manteve isso de propósito ("defesa a mais"), mas fere o requisito do usuário.
- **Suspensão, módulo contratado e rate limit só existem quando há Torii.** No BYOC só com o Kura, essas regras somem. Ou seja, hoje a segurança do produto **já tem dois modos**, e quem decide qual vale é a presença da borda.
- O Torii custa cerca de 1,6 mil linhas de Go, mais 1,6 mil de teste, dois deployments, a configuração do Envoy, um Valkey e um acoplamento por endpoint com cada produto (o problema que o ADR-0034 tenta resolver).

### O que o mercado faz

- **Formance** valida o JWT no gateway (plugin do Traefik) **e** em cada módulo. É exatamente a validação dupla que o usuário recusa.
- **Lerian** não tem gateway. Cada produto chama o Access Manager por requisição, e o middleware lê o JWT **sem verificar a assinatura**. Rede no caminho quente e confiança em claim não verificada: os dois são o que não queremos.
- **SaaS puro** (Stripe, Modern Treasury, Unit, Pismo, Mambu) tem borda própria com rate limit por org. Faz sentido para quem só vende SaaS, nunca BYOC.
- **Produto único self-hosted** (TigerBeetle, Blnk, Fineract) não tem gateway. A auth fica no produto, e a exposição é do cliente.
- **Gateway API do Kubernetes** é o padrão de exposição entre implementações (Envoy Gateway, Traefik, Istio, Cilium, as nuvens). O dono do serviço publica um `HTTPRoute` no próprio namespace, e a plataforma é dona do `Gateway` e decide quem pode se ligar a ele (`allowedRoutes`).

## Critérios

| # | Critério |
|---|---|
| C1 | Cada validação tem um dono só, e é feita uma vez por requisição |
| C2 | O binário e a configuração de segurança do produto são os mesmos nos três cenários |
| C3 | Quem leva só o Ledger não instala nada que não use |
| C4 | Falha fechada no que é segurança; nada de rede por requisição no caminho quente |
| C5 | O gateway, o WAF e o IdP do cliente BYOC entram sem conflito |
| C6 | Custo de manter: pouco código nosso na borda, padrão aberto, sem SaaS externo |

## Opções consideradas

### A. Borda inteligente em todo lugar (Torii obrigatório, também no BYOC só com o Ledger)

O Torii vira parte obrigatória de qualquer instalação. Para validar uma vez só, o produto passa a confiar no que a borda manda: headers assinados ou um token interno emitido pela borda, com mTLS da borda até o produto.

- **A favor:** um lugar só para política, rate limit global e métricas por tenant.
- **Contra:**
  - **fere C3:** o cliente do Ledger, que já tem gateway e WAF, instala Envoy, Torii, Valkey e uma PKI de mTLS só para o Kura confiar num header;
  - o produto deixa de se proteger sozinho. Um serviço dentro da rede que alcance o pod, ou um erro de NetworkPolicy, vira acesso sem token. Só o mTLS fecha isso, e é mais uma PKI para operar no cluster do cliente;
  - o token interno é um segundo formato de token, contra o requisito de identidade ("os produtos só conhecem um formato de token");
  - rede extra no caminho quente: ext_authz por gRPC e uma ida ao Valkey por requisição.
- **Rejeitada.**

### B. Estado atual: Torii no SaaS e no BYOC com 2+ produtos, ausente no Ledger sozinho, produto valida tudo de novo

- **A favor:** já existe e já foi medido (KUM-39).
- **Contra:**
  - **fere C1:** token, audiência, escopo, tenant e corpo checados duas vezes;
  - **fere C2:** suspensão, módulo contratado e rate limit só valem com o Torii. O mesmo Kura é mais permissivo sem ele;
  - mantém o acoplamento por endpoint (ADR-0034) e o custo de dois serviços nossos na borda.
- **Rejeitada.**

### C. Borda que valida o token por configuração (Envoy Gateway `SecurityPolicy`, plugin JWT do Traefik ou Kong) e produto que confia nela

O mesmo de A, sem código nosso: o filtro JWT do proxy verifica a assinatura e passa as claims em headers.

- **A favor:** zero código nosso na borda.
- **Contra:**
  - os filtros JWT dos proxies não fazem o que a `kumi-auth` faz (`tid` obrigatório, vínculo `kid`↔`tid` do perfil `kumi`, revogação por evento, os casos de `conformance/tokens.yaml`);
  - o produto confiar no header recria o problema de A (mTLS ou dois modos); se não confiar, volta a validação dupla (é o modelo da Formance);
  - prende a regra de segurança a uma implementação de gateway, quando o BYOC traz a do cliente.
- **Rejeitada.**

### D. Sem gateway em nenhum cenário, um host por produto (modelo Lerian, sem a validação por rede)

- **A favor:** o mais simples.
- **Contra:** no SaaS e no BYOC com vários produtos ainda é preciso terminar TLS, publicar um nome e se proteger por IP. Sem uma entrada comum, cada produto repete isso, com um certificado e um DNS cada. Um host por produto também muda a URL da API conforme o pacote.
- **Rejeitada como desenho geral.** É, na prática, o cenário 3 da opção E.

### E (recomendada). Borda de transporte, sem código nosso; o produto é o dono único de toda validação de acesso

**A borda nunca abre o token.** Ela termina o TLS, roteia por prefixo e protege o transporte. Tudo o que depende de identidade fica no produto, que valida uma vez, localmente, com a `kumi-auth`. A borda é configuração padrão da Gateway API, não código nosso, e o Torii deixa de existir.

**O que a borda faz (dona da proteção de transporte):**

- termina o TLS e publica os nomes (`api.<domínio>`, `auth.<domínio>`);
- roteia por prefixo, um por produto (`/kura`, `/credito`…), e por método quando o produto separa superfícies (todo `GET` em `/kura` para o `query-api`, o resto para o `kura-api`; `HTTPRouteMatch.method` da Gateway API);
- normaliza o caminho para que o roteamento seja correto (barras duplicadas, barra escapada);
- protege o transporte sem identidade: limite de conexões, de tamanho de header, timeouts, limite de taxa **por IP** contra flood anônimo e, se o operador quiser, um WAF (no SaaS, Coraza com OWASP CRS no Envoy Gateway; no BYOC, o do cliente).

**O que a borda nunca faz:**

- verificar a assinatura do token, ler claims (nem sem verificar), decidir tenant, escopo, plano ou módulo;
- injetar header que o produto use para autorizar;
- chamar o Hashira, o Kagi ou qualquer serviço por requisição;
- limitar por tenant (isso exigiria abrir o token).

**O que o produto faz (dono único de toda validação de acesso), igual nos três cenários:**

- assinatura com JWKS em cache, `iss`, `exp`, `aud`, escopo da operação a partir do próprio OpenAPI (já existe no `httpkit` do Kura), tenant só do token;
- tamanho do corpo por operação (já faz, 1 MiB);
- tenant ativo e módulo contratado, pelo registro do tenant em memória alimentado por evento do Hashira (dono definido no tema 02); revogação de credencial (tema 03);
- rate limit e licença (tema 04).

A lista detalhada de donos é do tema 02. Este documento só fixa a fronteira: **identidade e acesso são do produto; transporte é da borda.**

**Como a borda é entregue:**

- **Cada produto publica a própria rota.** O chart do produto traz um `HTTPRoute` para o próprio prefixo, ligado a um `Gateway` informado nos values (`gateway.parentRef`). Rota desligada quando não há `Gateway`.
- **A plataforma, ou o cliente, é dona do `Gateway`.** É o chart `kumi-gateway` que já existe (ADR-0030), sem nome fixo, com `gatewayClass` nos values. `allowedRoutes` limita quais namespaces podem se ligar, e um prefixo já ocupado não é tomado por outro produto (regra de conflito da Gateway API: a rota mais antiga ganha). O CI do chart guarda-chuva confere que os prefixos não colidem.
- **O produto serve o próprio prefixo.** O Kura responde em `/kura/v1/...`, e não em `/v1/...` com a borda cortando o prefixo. A URL pública é a mesma nos três cenários, a documentação é uma só, e a borda não precisa reescrever caminho (`ReplacePrefixMatch` é suporte "estendido" da Gateway API, e o gateway do cliente pode não ter).

#### A borda em cada cenário

| | SaaS multi-tenant | BYOC com 2+ produtos | BYOC só com o Ledger |
|---|---|---|---|
| Gateway | **obrigatório** | **obrigatório** (uma entrada comum) | **ausente da nossa parte** |
| Quem fornece | nós: Envoy Gateway (Apache-2.0) com o `kumi-gateway` | o `Gateway` que o cliente já tem (Istio, Envoy Gateway, Cilium, nuvem); se não tiver, o chart guarda-chuva instala um (Envoy Gateway ou Traefik), desligável | o cliente expõe o Service do Kura com o que já tem (ingress, gateway, WAF, API manager); o chart do Kura traz um `HTTPRoute` opcional para quem usa Gateway API |
| Nomes | `api.<domínio>`, `auth.<domínio>` | `api.<domínio do cliente>`, mais `auth` se o Kagi estiver no pacote | o que o cliente escolher; o caminho continua `/kura/v1/...` |
| Proteção de transporte | nossa: `ClientTrafficPolicy` e `BackendTrafficPolicy` do Envoy Gateway (conexões, headers, timeouts, taxa por IP), WAF opcional | do cliente, ou a do gateway instalado pelo chart | do cliente |
| Peças nossas na borda | configuração (`kumi-gateway` + `HTTPRoute` de cada produto) | só os `HTTPRoute`; o `Gateway` é do cliente ou opcional | **nenhuma** |
| Código do produto | o mesmo | o mesmo | o mesmo |

**Por que o cliente do Ledger justifica o desenho.** Ele já tem gateway, WAF e IdP. Qualquer borda nossa seria uma segunda camada de proxy na frente da camada dele, sem nada que ele não tenha. E se a segurança do Kura dependesse da nossa borda (opções A, B e C), ele teria de levá-la mesmo assim, ou ficar com um Kura mais fraco. Com E, o Kura se protege sozinho, e a borda vira uma escolha de exposição. Daí sai a regra para os outros cenários: se o produto se protege sozinho para o cliente do Ledger, ele se protege sozinho em todo lugar. Uma borda que também checasse acesso seria a segunda validação.

#### Como o gateway e o WAF do cliente BYOC encaixam

- O produto é um backend HTTP comum atrás de qualquer proxy. Ele só exige que o proxy **repasse o header `Authorization` intacto** e não reescreva o caminho fora do prefixo. Isso vai no guia de instalação, com exemplos para Gateway API, ingress-nginx, Kong e um WAF de nuvem.
- **TLS:** o cliente termina o TLS onde quiser. Entre o proxy dele e o produto, TLS ou mTLS é decisão de rede do cliente (malha de serviço, por exemplo). O produto não depende disso para autorizar, porque não confia em nada que venha da rede além do token.
- **Se o gateway do cliente também validar o JWT** (comum em API managers), isso é política dele, sobre o IdP dele. Para nós, o dono continua sendo o produto. Não oferecemos um modo "confiar no gateway do cliente": seria o segundo modo.
- **Token exchange no gateway do cliente** (troca o token externo por um do IdP dele): funciona sem nada nosso, desde que o token final tenha o formato que o produto aceita. Qual é esse formato no BYOC (só o do Kagi, com o IdP do cliente federado, ou também o perfil `external` do ADR-0024) é a dúvida 1 do `02`, não da borda.
- **IP do cliente final para o limite por IP e para auditoria:** vem do `X-Forwarded-For`, lido pelo serviço só atrás dos proxies de `AUTH_TRUSTED_PROXIES` (emenda no topo). O produto só registra esse IP, nunca autoriza por ele.

#### Código nosso ou configuração

| | Torii (Go, nosso) | Configuração de Gateway API (Envoy Gateway, Traefik ou o do cliente) |
|---|---|---|
| Código | ~1,6 mil linhas + ~1,6 mil de teste, mais o `envoy.yaml` | zero; um `HTTPRoute` de ~20 linhas por produto e as policies do SaaS nos values |
| Deployments | Envoy, `torii-authz`, `torii-ratelimit`, Valkey | os pods do controlador de gateway (no BYOC, os do cliente) |
| Por requisição | ext_authz gRPC, assinatura (ou cache), uma ida ao Valkey | nenhum salto além do proxy |
| Produto novo | regras e release do Torii (ADR-0034 tentava resolver) | o chart do produto traz o `HTTPRoute` |
| Atualização de segurança | nós corrigimos e lançamos | CVE do Envoy ou do Traefik corrigido upstream, só subir a versão |
| Prende a uma implementação | Envoy (o ext_authz e o RLS são da API do Envoy) | não no núcleo (Gateway API). As policies de proteção do SaaS são do Envoy Gateway, mas ficam só nos values do SaaS e não estão no caminho de segurança |

**Escolha: configuração.** O que justificaria código nosso na borda é a regra que só nós sabemos aplicar, e essa regra (token, tenant, escopo, plano) passa a morar no produto. O que sobra na borda é genérico e já é resolvido pelos proxies.

### Por que E atende aos critérios

| | C1 uma vez, um dono | C2 mesmo produto | C3 Ledger enxuto | C4 falha fechada, sem rede | C5 gateway do cliente | C6 custo |
|---|---|---|---|---|---|---|
| A Torii obrigatório | sim, com mTLS | sim | **não** | rede por requisição | conflita (dois proxies) | alto |
| B hoje | **não** | **não** | sim | rede por requisição | sim | alto |
| C JWT no proxy | **não**, ou mTLS | depende do proxy | sim | sim | conflita | baixo |
| D sem gateway | sim | sim | sim | sim | sim | TLS e DNS por produto |
| **E transporte na borda** | **sim** | **sim** | **sim** | **sim** | **sim** | **o menor** |

## Ataque ao desenho escolhido

Os pontos fracos de E, testados contra os critérios do usuário, e a resposta de cada um.

1. **Flood com token inválido chega ao produto e custa verificação de assinatura.**
   Hoje o Torii absorve esse custo. Com E, o pod do produto absorve. Mitigações, todas antes de verificar a assinatura e só para recusar (nunca para aceitar): formato e tamanho do token, `alg` permitido, `kid` presente no JWKS em cache, `exp` e `aud` lidos antes da assinatura. A borda limita a taxa por IP e o número de conexões. O cache de token já verificado (hoje no Torii, `tokens.Cache`) passa para a `kumi-auth`, então um cliente legítimo paga uma verificação por token, não por requisição. Uma verificação ES256 custa dezenas de microssegundos. O KUM-39 mediu o custo de CPU da verificação no Torii, e esse custo muda de lugar, não cresce. **Resolvido**, com a condição de que o cache e as checagens prévias entrem na `kumi-auth` (tema 02).
2. **Vizinho barulhento: o tenant acima da cota chega ao pod do produto.**
   Chega, e é recusado em memória depois do cache de token, sem tocar o banco. É o mesmo custo que hoje ele tem no Torii, só que em outro pod. O limite exato entre réplicas (o GCRA no Valkey de hoje) é decisão do tema 04. **Aberto para o 04:** se ele exigir um contador global por tenant, ele fica no produto (biblioteca), nunca na borda, porque a borda não sabe o tenant.
3. **"Módulo não contratado" e "tenant suspenso" deixam de ser recusados na borda.**
   As duas passam para o produto, no registro do tenant em memória que o `hashira.tenant.v1` já alimenta (o `02` decidiu assim, e não pela `aud` do emissor, para a perda de módulo valer na hora e não só no `exp`). Os códigos `KUMI-0003` e `KUMI-0013` continuam os mesmos, agora respondidos pelo produto. As duas regras passam a valer também no BYOC, pelo resolver estático, o que hoje não acontece. **Resolvido pelo 02.**
4. **Perder a visão central por tenant (métricas e log de acesso por tenant na borda).**
   A borda registra IP, rota, status e latência. O tenant, o app e a rota aparecem no log e nas métricas OTel do produto, que é quem sabe. O correlacionamento é pelo `traceparent`, que a borda propaga. **Aceito.**
5. **Um produto toma o prefixo de outro.**
   `allowedRoutes` no `Gateway` restringe os namespaces que podem se ligar a ele. A Gateway API resolve conflitos de forma determinística (a rota mais antiga ganha), e o CI do chart guarda-chuva recusa prefixos repetidos. Mesmo que uma rota errada fosse aceita, o produto errado recusaria o token pela audiência. **Resolvido.**
6. **Um serviço dentro da rede fala direto com o pod do produto, sem passar pela borda.**
   Não muda nada, porque o produto não confia na rede. Por isso não precisamos de mTLS para a autorização. A NetworkPolicy continua como higiene, não como controle de acesso. **Resolvido.** É a vantagem de E sobre A e C.
7. **O produto ainda tem "dois modos"?**
   Não da borda. O produto não sabe se há gateway, e nenhuma variável muda o que ele valida. O que ainda varia entre cenários é a tenancy (`shared` com o Hashira ou `single` com tenant fixo, ADR-0010 e ADR-0024). Isso não é da borda, mas é exatamente o tipo de modo que o usuário quer eliminar. **Aberto para o 02.**
8. **Corpo grande e path traversal.**
   O limite de corpo passa a ter um dono, o produto, que já o aplica por operação. A borda só tem os limites genéricos do proxy (header, conexões, timeouts), que protegem o próprio proxy e não validam o contrato. A normalização do caminho na borda serve para rotear certo, e o roteador do produto continua recusando o caminho que não casa com o contrato. **Resolvido**, com a fronteira escrita: o proxy protege o proxy, o produto valida a requisição.
9. **No SaaS, uma regra de política nova que só faz sentido na entrada (bloqueio de país, lista de IPs de um tenant).**
   Bloqueio de país ou de IP **sem tenant** é transporte, então fica na borda, por configuração. Lista de IPs **por tenant** exige saber o tenant, então é do produto, pela claim. **Regra para o futuro:** se a regra precisa do token, ela é do produto.
10. **Desempenho de ponta a ponta.**
    Saem do caminho quente o salto gRPC do ext_authz, o salto gRPC do rate limit e a ida ao Valkey. Sai também a segunda verificação do token. O produto já fazia a dele. **Melhora.** A medir de novo com o `tools/noisyneighbor` quando o Torii sair.

## Decisão

**Opção E**, se o usuário aprovar:

- **SaaS multi-tenant:** gateway obrigatório, Envoy Gateway pela Gateway API, só configuração (chart `kumi-gateway`). Faz TLS, prefixo, normalização e proteção de transporte por IP. Não abre o token.
- **BYOC com 2+ produtos:** gateway obrigatório como entrada comum. É o `Gateway` do cliente, ou um instalado pelo chart guarda-chuva quando o cliente não tem. Os produtos publicam só os próprios `HTTPRoute`.
- **BYOC só com o Ledger:** nenhum gateway nosso. O cliente expõe o Kura com o que já tem. O chart traz um `HTTPRoute` opcional.
- **O Torii é descontinuado, sem sobrar código Go na borda.** O que ele fazia vai para o produto (token, escopo, tenant ativo, módulo contratado, rate limit) ou para a configuração do gateway (TLS, prefixo, proteção por IP). O `edge-envoy` próprio também sai: no SaaS a entrada é o Envoy Gateway, configurado pela Gateway API.
- **A borda nunca abre o token,** nem para ler claims, nem para rate limit, nem para log.
- **Cada produto serve sob o próprio prefixo** (`/kura/...`), com a mesma URL pública em todo cenário.

## Consequências

### Para o ADR-0034 (rotas da borda geradas do OpenAPI)

**Fica superado, sem ser implementado.** Ele resolvia "como a borda conhece rota e escopo de cada endpoint". Com E, a borda não conhece endpoint nem escopo, só o prefixo do produto. O escopo por operação já é aplicado pelo produto a partir do próprio OpenAPI, com negação por padrão, então o `routes.yaml` do Torii, o teste cruzado e a dependência do Torii no `core-kura` saem junto com o Torii.

O que do ADR-0034 sobrevive, em outro lugar:

- **o padrão de entrega** (o produto declara a própria rota e a entrega no próprio chart; a plataforma é dona do `Gateway`) vira o `HTTPRoute` de cada produto, sem manifesto próprio e sem observador nosso;
- **o `x-kumi-product`** (`name`, `prefix`, `audience`) no OpenAPI continua útil, como fonte do prefixo servido pelo produto e do `HTTPRoute` gerado no chart;
- **o mapa de escopos com descrição** (esquema `oauth2` no OpenAPI) é útil para o catálogo de escopos do Kagi (KUM-104). Isso passa a ser decisão de identidade, não de borda.

A crítica do ADR-0034 à opção A ("não cumpre K2, a borda não recusa rota desconhecida") deixa de valer. O K2 pedia uma segunda recusa, e o requisito agora é recusar uma vez, no dono.

### Para outros ADRs (a atualizar só se o usuário aprovar)

- **ADR-0014:** quase todo substituído. Sai o Torii como ext_authz e rate limit, saem os headers `x-kumi-*`, sai o Valkey da borda. O Envoy próprio (`edge-envoy`) dá lugar ao Envoy Gateway pela Gateway API. Fica a regra "o Hashira não fica na borda". A frase "dispensar a validação no bloco exige outro ADR" passa a ser o contrário: a borda é que não valida.
- **ADR-0027:** o Torii sai do Kiban (seções 1, 2 e 10) e a linha "Torii + vários produtos" da seção 4 muda para "uma entrada comum". O Valkey deixa de ser obrigatório para a borda (seção 5). A seção 11.6 fica resolvida pela remoção do acoplamento. A resposta 1(a) do usuário ("Hashira e Torii são plataforma") precisa ser revista para o Torii.
- **ADR-0030:** o `api` deixa de ser `TLSRoute` em passthrough para o Envoy próprio. Vira um listener HTTPS como os outros, com os `HTTPRoute` dos produtos. Some o motivo do listener por nome contra o curinga (o passthrough), mas ele pode continuar.
- **Kura:** passa a servir sob `/kura` (o OpenAPI ganha `servers` ou o prefixo nos caminhos). O chart ganha o `HTTPRoute` opcional. O cache de token verificado e as checagens prévias entram na `kumi-auth`.

### Riscos aceitos

- Sem rate limit exato por tenant na entrada. Depende do tema 04.
- No BYOC, a proteção de transporte é do cliente. Documentamos o mínimo esperado (TLS, limite de conexões, repasse do `Authorization`), mas não o garantimos.
- As policies de proteção do SaaS usam CRDs do Envoy Gateway. Trocar a implementação no SaaS exige reescrevê-las, não o produto.

## O que fica para os outros temas

- **02, validação única:** a tabela completa de donos. Este documento fixa só "identidade e acesso no produto, transporte na borda". Pontos que dependem dele: a tenancy `shared`/`single` como possível segundo modo; o cache de token verificado e as checagens prévias contra flood na `kumi-auth`.
- **03, segurança do token:** prazo do token e revogação de credencial; como recusar cedo, antes da assinatura, sem nunca aceitar por claim não verificada.
- **04, planos, cotas e licença:** rate limit no produto e se ele precisa ser global entre réplicas (com Valkey no produto, o que muda a infraestrutura mínima do ADR-0027 seção 5) ou aproximado por réplica.

## Conflitos com os outros arquivos desta pasta

Conferido em 2026-12-17. Existiam o `00` e o `02`; o `03` e o `04` ainda não estavam na pasta.

**Com o `00-contexto.md`:** a proposta do `00` punha "plano inclui o produto" no emissor (só emitir `aud` contratada). Este documento segue o `02`, que tira isso do emissor e põe no produto (ver abaixo).

**Com o `02-validacao-unica.md`, de acordo:**
- a borda não abre o token, não injeta `x-kumi-*` e não decide autorização (o conflito que o `02` temia, ext_authz mantido, não existe);
- rate limit do plano no produto, depois da verificação. O `02` acrescenta um argumento que reforça este documento: na borda, sem abrir o token, a chave seria um `tid` não verificado, e um atacante esgotaria o balde da vítima;
- tenant ativo e módulo contratado aplicados pelo produto, a partir do registro do tenant em memória. Este documento foi ajustado para isso (antes dizia "módulo contratado via `aud`").
- o `02` deixou para o `01` a pergunta "se ainda sobra código Go no Torii". Resposta: não sobra; o Torii sai inteiro.

**Com o `02`, divergências a resolver:**
1. **Limite de corpo.** A tabela do `02` põe "limite de corpo" na borda. Este documento o põe no produto, que já o aplica (`MaxBytesReader`, 1 MiB) e conhece o limite de cada operação. Na borda ficam só os limites genéricos do proxy (header, conexões, timeouts), que protegem o próprio proxy. Proposta: o `02` mover "limite de corpo" para o produto, ou o usuário decidir qual dos dois é o dono.
2. **Que borda é a do SaaS.** O `02` fala em "Torii/Envoy no SaaS" e "Envoy nosso". Este documento troca o `edge-envoy` próprio pelo Envoy Gateway configurado pela Gateway API. Não muda nada do que o `02` decide, só o nome da peça.

## Perguntas para o usuário

1. **Opção E**, com o Torii descontinuado? Ou manter o Torii só no SaaS como "defesa a mais", aceitando a validação dupla ali?
2. **Rate limit por tenant:** aceita perder o limite exato na entrada e deixá-lo no produto (decisão do tema 04)?
3. **Prefixo servido pelo produto** (`/kura/v1/...` em todo cenário, inclusive no BYOC só com o Ledger), em vez de a borda cortar o prefixo?
4. **BYOC com 2+ produtos sem Gateway API no cluster do cliente:** o chart guarda-chuva instala um gateway (Envoy Gateway ou Traefik), ou exigimos que o cliente tenha um?

## Nota de método

O brief pedia `/pstack:arena` e `/pstack:interrogate`. Os dois skills só podem ser disparados pelo usuário (não por outra sessão nem pelo modelo). A comparação de opções e o ataque ao vencedor acima foram feitos diretamente nesta sessão. Para rodar os dois, o usuário pode chamá-los nesta sessão, apontando para este arquivo.

## Fontes

- Gateway API, `HTTPRoute` (correspondência por método, `ReplacePrefixMatch` como suporte estendido, regra de conflito): https://gateway-api.sigs.k8s.io/api-types/httproute/
- Gateway API, rotas entre namespaces e `allowedRoutes`: https://gateway-api.sigs.k8s.io/guides/multiple-ns/
- Envoy Gateway, `ClientTrafficPolicy` e `BackendTrafficPolicy`: https://gateway.envoyproxy.io/docs/concepts/gateway_api_extensions/
- Código: `services/edge-torii`, `kumi-blocks/kura/internal/platform/httpkit/request_body.go`, `kumi-blocks/libs/kumi-auth`
- ADRs 0014, 0024, 0027, 0030, 0034; estudo da Lerian e de mercado resumido em `00-contexto.md`

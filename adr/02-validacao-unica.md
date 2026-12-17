# 02. Validação única: quem valida o quê no controle de acesso

- **Status:** Aceito em 2026-12-17 (decisões em `05-decisoes-aprovadas.md`)
- Data: 2026-12-17
- Depende de: `00-contexto.md`. Conversa com `01-borda.md`, `03-seguranca-do-token.md` e `04-planos-cotas-licenca.md`.

## Contexto

Hoje a mesma requisição ao Ledger é validada até três vezes:

| Validação | Kagi (emissão) | Torii (ext_authz) | Kura (`kumi-auth` + `kumi-tenancy`) |
|---|---|---|---|
| assinatura, `exp`, `iss`, `aud` | | sim (`tokens.Verifiers`) | sim (`auth.Verifier`) |
| escopo da rota | | sim, por `routes.yaml` escrito à mão | sim, pelo `security` do OpenAPI (`httpkit/contract.go`) |
| tenant ativo | guarda `SUSPENDED` | sim (entitlements) | sim (`hashira.Resolver` marca `suspended`) |
| plano inclui o módulo | | sim (`entitlements.Contracts`) | |
| rate limit do plano | | sim (GCRA no Valkey) | |

O README do Torii diz que o Kura "continua validando o token" e que os headers `x-kumi-*` servem só a log e métrica. Ou seja: a borda valida, o produto valida de novo, e há duas tabelas de escopo (o `routes.yaml` do Torii e o OpenAPI do Kura) mantidas em sincronia por um teste.

Além disso, a `kumi-auth` tem dois perfis de token (`kumi` e `external`), com `WithSingleTenant`, `WithExternalSharedTenancy` e prefixo de escopo. Isso é um segundo modo dentro do produto, e contraria a regra do projeto: "o IdP do cliente entra por federação dentro do nosso IdP; os produtos só conhecem um formato de token".

O usuário quer: cada validação com um dono, feita uma vez, sem modo "com gateway" e "sem gateway" no produto, segura e rápida nos três cenários (SaaS; BYOC com 2+ produtos; BYOC só com o Ledger).

## Alternativas comparadas

As três foram postas lado a lado contra os três cenários. Os skills `/pstack:arena` e `/pstack:interrogate` só podem ser disparados pelo usuário, então a comparação e o ataque abaixo foram feitos nesta sessão, sem eles.

### A. Emissor e produto (borda não abre o token)

O emissor decide identidade e credencial. O produto verifica o token localmente e aplica tudo que depende do token ou dos dados. A borda faz só transporte.

- SaaS: funciona; a borda fica simples.
- BYOC 2+: igual ao SaaS, sem peça extra.
- BYOC só Ledger: o cliente põe o gateway dele na frente; o Kura não muda.
- Custo: uma verificação ES256 por requisição no produto (dezenas de µs), mais buscas em mapa em memória.
- Risco: cada produto precisa usar a mesma lib, do mesmo jeito. Resolve-se tendo uma só lib com um só middleware.

### B. Tudo no gateway com mTLS (produto confia na borda)

O Torii verifica token, escopo, plano e rate limit; o produto confia nos headers `x-kumi-*` porque só aceita conexão mTLS da borda.

- SaaS: funciona e centraliza.
- BYOC só Ledger: o cliente tem o gateway dele. Ou o Kura passa a validar token quando não há Torii (dois modos, proibido), ou o cliente é obrigado a rodar o nosso Torii na frente do gateway dele (peça sem sentido para ele).
- Escopo por rota fica longe do código que define a rota: volta a tabela manual ou uma geração a mais.
- Segurança: qualquer processo dentro da malha com um certificado válido vira superusuário de todos os tenants. O produto não tem como provar a quem pertence a requisição.
- Rejeitada: quebra o cenário 3 ou cria dois modos.

### C. Híbrido (o estado atual)

A borda valida token, escopo, tenant e plano; o produto revalida token e escopo.

- É exatamente a repetição que o usuário recusou, com duas tabelas de escopo.
- Rejeitada.

### Vencedor: A, com quatro correções que saíram do ataque

1. **Plano e tenant ativo saem do emissor e vão para o produto, por requisição, numa só busca em memória.** A proposta do `00` punha "plano inclui o produto" no emissor. Ataque: se o plano perde o módulo ou o tenant é suspenso, o token já emitido continua valendo até o `exp`, e aí seria preciso uma lista de revogação no produto. Seriam dois donos para a mesma pergunta (emissor na emissão, produto na revogação). Já existe no produto um estado do tenant em memória, alimentado por `hashira.tenant.v1` (o `hashira.Resolver` já marca `suspended`). Pôr "ativo", "módulo contratado", "uso bloqueado" e "plano de rate limit" nesse mesmo registro custa zero a mais no caminho e vale na hora. Para um evento perdido não deixar um tenant suspenso operando sem prazo, o registro tem prontidão (a réplica só fica pronta depois de carregá-lo) e é revalidado periodicamente com o Hashira (alinhado com o `03`). O Kagi fica só com identidade e não precisa conhecer planos.
2. **Rate limit do plano vai para o produto, depois da verificação.** Ataque: na borda, sem abrir o token, a chave do rate limit seria um `tid` não verificado. Um atacante manda lixo com o `tid` da vítima e esgota o balde dela (429 para a vítima). Abrir o token na borda para evitar isso repete a verificação. Na borda fica só o limite por IP e por conexão, que é outra validação (abuso antes da autenticação), não a mesma.
3. **Um só formato de token.** O perfil `external` sai da `kumi-auth`. O IdP do cliente entra por federação no nosso IdP (regra do projeto). O produto deixa de ter dois modos de leitura de claims.
4. **A tabela de escopo por rota sai só do OpenAPI do produto.** O `routes.yaml` do Torii deixa de existir, porque a borda não checa escopo.

Outros ataques e a resposta:

- *Primeira requisição de um tenant que o produto nunca viu exige ir ao Hashira.* Igual a hoje, com singleflight e breaker. No SaaS o produto pode carregar a lista de tenants na partida. Hashira fora e tenant nunca visto: 503 `KUMI-0015`, como hoje.
- *Réplicas com rate limit em memória deixam passar N vezes o plano.* Por isso, conforme o `04`, o adaptador no SaaS é o Valkey (exato entre réplicas, uma ida sub-ms); o adaptador em memória fica como opção para quem roda uma réplica ou aceita aproximação. O dono continua sendo o produto, pela mesma porta.
- *Credencial de app revogada continua valendo até o `exp`.* O token é curto. Se o `03` exigir corte imediato, a lista de negação entra no mesmo passo de "validade do token" no produto, alimentada pelo emissor. Não cria dono novo.
- *O produto precisa ler eventos do Hashira.* Já lê. No BYOC só com o Ledger não há Hashira: o resolver estático (que já existe) responde o tenant único, ativo, com o módulo `ledger`. É um adaptador da mesma porta, escolhido por configuração, e não um modo do produto: o caminho do código é o mesmo.
- *"Porta com dois adaptadores" não é dois modos?* Não no sentido que o usuário recusou. Dois modos seria o produto ter `if gateway { confiar no header } else { validar }`. Aqui o produto sempre executa os mesmos passos; muda só de onde vem o estado do tenant.

## Decisão

### Regra geral

- **Emissor (Kagi sobre o IdP)** decide quem é a pessoa ou o app e emite um token curto, ES256, com `tid`, `aud` e escopos que a credencial tem. Não consulta plano.
- **Plano de controle (Kiban: Hashira e Kanri)** decide o estado comercial do tenant. O Kanri é dono de contratos, planos, medição de uso e licença (ADR-0027, `04`); o Hashira publica o registro do tenant (ativo, módulos contratados, plano de rate limit, `usage_blocked`) em `hashira.tenant.v1`. Nenhum dos dois está no caminho da requisição.
- **Produto** aplica, por requisição e sem rede, tudo que depende do token ou dos dados: verificação do token, escopo, estado do tenant, rate limit, isolamento e permissão fina. Uma lib (`kumi-auth` + `kumi-tenancy`), um middleware, a mesma ordem em todo produto.
- **Borda** (Torii/Envoy no SaaS, gateway do cliente no BYOC) faz TLS, roteamento por prefixo, os limites genéricos do proxy (conexões, tempo, cabeçalhos), limite por IP e WAF. O limite de corpo é do produto, por operação (`01`). Não abre o token e não decide autorização.

### Tabela validação → dono → quando → custo

| Validação | Dono | Quando | Custo no caminho da requisição |
|---|---|---|---|
| Identidade (login, MFA, federação com o IdP do cliente) | Emissor | Emissão | Zero |
| Credencial (segredo do app, chave, sessão) | Emissor | Emissão | Zero |
| Integridade e validade do token (assinatura, `exp`, `nbf`, `iss`, e o que o `03` exigir: `typ`, `iat`, revogação) | Produto | Por requisição | Uma verificação ES256 com JWKS em memória (dezenas de µs); opcionalmente cache por hash do token até o `exp` |
| `aud` (o token é para este produto) | Produto | Por requisição, no mesmo passo acima | Desprezível |
| Escopo da operação | Produto | Por requisição | Busca em mapa `padrão de rota → escopo`, gerado do OpenAPI na partida |
| Tenant ativo | Hashira decide; produto aplica | Assíncrono (evento), revalidação periódica, prontidão na partida + por requisição | Busca no registro do tenant em memória (a mesma que já resolve o schema) |
| Plano inclui o produto | Hashira decide; produto aplica | Assíncrono (evento) + por requisição | Mesma busca acima, sem custo a mais |
| Isolamento por tenant | Produto | Por requisição | `tid` só do token; schema/conexão do tenant vem do mesmo registro. Nenhum header de tenant é lido |
| Permissão fina sobre o recurso (esta conta, este ledger, este holder) | Produto | Por requisição, no caso de uso | Filtro na própria consulta ao banco; sem chamada a PDP externo |
| Rate limit do plano | Produto | Por requisição, depois da verificação | GCRA no Valkey no SaaS (uma ida, sub-ms); em memória como opção (ns) |
| Tamanho do corpo | Produto | Por requisição, por operação | `MaxBytesReader` com o limite da operação |
| Limite por IP, limites genéricos do proxy, WAF | Borda | Por requisição, antes de tudo | Na borda; não chega ao produto |
| Cota (volume no período) | Kanri mede e decide; Hashira publica; produto aplica o corte | Assíncrono (medição pelos eventos de negócio) + por requisição (`usage_blocked` no registro do tenant) | Zero a mais (mesma busca) |
| Licença (BYOC) | Kanri emite; produto verifica | Na partida e por relógio (expiração) | Zero por requisição |

### Ordem fixa no produto

1. Ler o `Authorization`; verificar token (assinatura, `exp`, `iss`, `aud` e as exigências do `03`). Falha: 401 `KUMI-0002`.
2. Escopo da rota pelo mapa do OpenAPI; rota sem escopo é negada. Falha: 403 `KUMI-0004`.
3. Registro do tenant em memória: desconhecido ou suspenso 401 `KUMI-0013`; módulo não contratado 403 `KUMI-0003`; uso bloqueado 403 `KUMI-0016` (`04`).
4. Rate limit do plano. Falha: 429 `KUMI-0012`.
5. Handler, com o tenant no contexto; o caso de uso faz a permissão fina na consulta.

São os mesmos códigos que o Torii e o Kura já usam, então o cliente não percebe a mudança.

### Como o produto obtém o escopo por rota sem tabela manual

O Kura já faz isso: `httpkit/contract.go` lê o OpenAPI embutido, exige exatamente um escopo `bearerAuth` por operação e monta `RoutePermissions`. Isso sobe para a `kumi-auth`, para todo produto fazer igual:

- `auth.NewRoutePolicyFromOpenAPI(spec []byte, scheme string)` devolve a `RoutePolicy`. O produto passa o contrato embutido e não escreve mapa nenhum.
- O lint do contrato (já existe no `core-kura`) recusa operação sem escopo ou com mais de um.
- O catálogo de escopos do Kagi (`scope-catalog.yaml`) passa a ser conferido contra os OpenAPI dos produtos no CI (ou gerado deles), para não haver escopo no contrato que o emissor não conheça.

### Cenários

| | SaaS | BYOC 2+ produtos | BYOC só Ledger |
|---|---|---|---|
| Emissor | Kagi + IdP nosso | Kagi + IdP nosso, IdP do cliente federado | Ver dúvida 1 |
| Estado do tenant | Hashira por evento | Hashira do cliente por evento, ou estático | Resolver estático: um tenant, módulo `ledger` |
| Borda | Envoy nosso: TLS, prefixo, IP | Gateway nosso ou do cliente | Gateway do cliente, se houver |
| Código do produto | igual | igual | igual |

## O que muda

### `kumi-auth`

- Sai o perfil `external` (`ProfileExternal`, `WithExternalIssuer`, `WithSingleTenant`, `WithExternalSharedTenancy`, `AUTH_TENANT_CLAIM`, `AUTH_SCOPE_CLAIMS`, `AUTH_SCOPE_PREFIX`, `AUTH_EXTERNAL_SHARED_TENANCY`, algoritmos RSA). Um formato de token: ES256, `tid`, `scope` (sem vínculo `kid`↔`tid`, retirado pelo ADR-0031 e pelo KUM-115; ver `03`). Depende da resposta à dúvida 1.
- Entra `NewRoutePolicyFromOpenAPI`, tirado do `contract.go` do Kura.
- O middleware passa a ter a ordem acima completa: verificação, escopo, estado do tenant (ativo, módulo, cota), rate limit. O rate limit é uma porta (`IRateLimiter`) com adaptador no Valkey (SaaS) e em memória (opção), conforme o `04`.
- O limite de corpo passa a ser do produto, por operação (`MaxBytesReader`), conforme o `01`.
- Opcional, por medição: cache de token verificado por hash até o `exp`, como o `tokens.Cache` que hoje está no Torii.

### `kumi-tenancy`

- O registro do tenant (`tenancy.Tenant`) ganha módulos contratados, plano de rate limit e `usage_blocked`, vindos do mesmo `hashira.tenant.v1` e da mesma consulta. O `EntitlementsResolver` (hoje usado pelo Torii) se funde ao `Resolver`: um cache, uma fonte.
- O registro tem prontidão: a réplica só fica pronta depois de carregar o estado dos tenants. E é revalidado periodicamente com o Hashira (a cada TTL do token), para que um evento perdido não deixe um tenant suspenso operando sem prazo (`03`).
- O `StaticResolver` aceita os mesmos campos no arquivo, para o BYOC sem Hashira.

### Torii

- Sai o serviço de `ext_authz` (`internal/authz`, `routes.yaml`, cache de entitlements e de tokens).
- Sai o rate limit por tenant no Valkey (`internal/ratelimit`).
- Fica a configuração do proxy: TLS, rota por prefixo, limites genéricos, limite por IP. O limite de corpo por operação sai da borda e vai para o produto (`01`). Se ainda sobra código Go no Torii é assunto do `01`.
- Os headers `x-kumi-tenant-id`, `x-kumi-subject` e afins deixam de ser injetados; o produto loga o que verificou.

### Kagi

- Não passa a consultar planos. Continua emitindo `aud` e escopos conforme a credencial do app ou do usuário.
- Não recusa emissão por consulta ao estado do tenant: a checagem de "tenant ativo" é do produto, por requisição. A suspensão desativa a organização no Casdoor (ADR-0031, `03`), o que só impede tokens novos.
- O catálogo de escopos é conferido contra os OpenAPI no CI.

## Consequências

- Cada validação tem um dono e roda uma vez. A borda não decide autorização.
- O produto é igual nos três cenários. O que muda entre eles é configuração de adaptador (resolver estático ou Hashira; rate limit em memória ou Valkey), não ramos de código.
- Suspensão, perda de módulo e uso bloqueado valem na hora em que o evento chega, sem lista de revogação à parte; se o evento se perder, a revalidação periódica fecha o prazo.
- A borda fica fina e barata; o caminho quente do produto não faz rede depois do primeiro contato com um tenant.
- Custo: todo produto precisa embutir a `kumi-auth` atual. Um produto que ficar para trás numa versão da lib aplica regras antigas. Mitigação: conformidade da lib (`kumi-auth/conformance`) rodada no CI de cada produto.
- Custo: no SaaS, uma ida ao Valkey por requisição para o rate limit. Em memória, fica aproximado por réplica.
- Perde-se a proteção "barrar tenant suspenso antes de chegar ao produto". Ela só economiza CPU do produto; a borda continua cortando abuso por IP.

## Alinhamento com 01, 03 e 04

Depois de lidos os outros três ADRs, este foi ajustado sem mudar a decisão central:

- `01`: o limite de corpo é do produto, por operação; a borda fica com os limites genéricos do proxy e não abre o token.
- `03`: sai o vínculo `kid`↔`tid` (ADR-0031, KUM-115). O registro do tenant ganha prontidão e revalidação periódica. A lista de revogação de credenciais do `03` entra no passo 1 do produto, não na borda. Desativar a organização no Casdoor na suspensão continua: é o efeito na identidade (sem tokens novos), não uma segunda checagem por requisição.
- `04`: o Kanri mede uso e decide o bloqueio; o Hashira publica. Rate limit no produto, Valkey no SaaS e memória como opção. Uso bloqueado responde 403 `KUMI-0016`.

## Dúvidas que só o usuário responde

1. **BYOC só com o Ledger: quem emite o token?** Pela regra "um formato de token", seria o Kagi + IdP nosso, com o IdP do cliente federado, o que leva duas peças a mais para quem só quer o Ledger. A outra opção é manter o perfil `external` na `kumi-auth`, que é um segundo modo de leitura de token no produto.
2. **Suspensão de tenant: basta o registro no produto, ou também se desativa a organização no Casdoor (sem tokens novos)?** O `03` mantém a desativação; este ADR a trata como efeito na identidade, não como segunda checagem.

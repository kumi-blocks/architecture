# 03: Segurança do token de acesso

- **Status:** Aceito em 2026-12-17 (decisões em `05-decisoes-aprovadas.md`)
- **Data:** 2026-12-17
- **Base:** `00-contexto.md`; ADR-0013, 0014, 0021, 0029, 0031, 0032; código em `kumi-blocks/libs/kumi-auth` (incluindo o worktree do KUM-115), `kumi-keys` e `services/platform-casdoor`.
- **Ajustado por:** `42` (D8: as exceções passam a ser os escopos com `tenant: customers`, declarados no contrato).
- **Responde a:** se identidade, tenant ativo, plano e permissões são decididos uma vez, na emissão de um JWT ES256 curto, alguém consegue burlar uso ou segurança pelo token?

## Contexto

A proposta em discussão decide tudo na emissão: o Casdoor (com o pacote `kumi/` e o Kagi fino) emite um access token ES256 com `tid`, `sub`, `client_id`, `scope` e `aud`. O produto verifica localmente: assinatura pelo JWKS em cache, `iss`, `aud`, `exp`, escopo da rota e tenant só pelo `tid`. Não há chamada de rede por requisição.

O que o código mostra hoje:

- `kumi-auth` aceita `ES256` e `EdDSA`, exige `kid` presente no JWKS e uma assinatura só, recusa `none`/`HS*`/`RS*`. Folga de relógio padrão de 30 s, máximo 5 min. **Não confere `typ`** e **não conhece `cnf`** (nem DPoP nem mTLS).
- No `main` das libs o verificador ainda exige `kid = <tid>-v<n>`. O worktree do KUM-115 troca por `kid` opaco (ADR-0031: uma chave só assina todos os tenants) e traz o pacote `revocation` (`kagi.access.revoked.v1`, lookback de 20 min, registro em memória).
- O watcher de revogação **não segura a prontidão** do processo: uma réplica nova atende antes de terminar de ler o lookback.
- O Casdoor do fork emite `jti`, suporta DPoP (RFC 9449, `cnf.jkt`, `token_dpop.go`) e **não** suporta mTLS (RFC 8705). Ele também tem grants que a Kumi não usa: `token-exchange` (RFC 8693), `jwt-bearer`, `device_code`, `refresh_token` e registro dinâmico de cliente (DCR).
- O `kumi/claims.go` confere só o **formato** do `tid`, não se ele é a organização dona da aplicação. Pedido sem escopo recebe todos os escopos do sujeito.
- O id token do Casdoor é assinado com a mesma chave e o mesmo `kid` do access token.

## O ponto central

Um token auto-contido é uma **decisão em cache**. A pergunta certa não é "dá para burlar", e sim "por quanto tempo uma decisão velha ou errada continua valendo, e quem a corrige". A resposta deste ADR:

1. **Para app e usuário, a garantia é o tempo de vida do token, não o evento.** O emissor recusa emitir para app ou usuário desativado e para escopo fora do plano. Então, mesmo sem nenhum evento, uma decisão velha vale no máximo `TTL + folga` (5 min + 30 s). O estado do tenant (suspensão e módulo) não fica no token: o produto o confere em cada requisição, no registro em memória do `02`.
2. **O evento é a otimização.** `kagi.access.revoked.v1` derruba a janela para segundos no caso normal.
3. **O que o token prova é só autenticação e autorização grossa** (quem, qual tenant, quais operações). Cota, saldo, limites de valor e regras de negócio nunca vão no token: são verificados onde o dado mora.

Com isso, o modelo é seguro desde que três coisas sejam verdade: o emissor nunca emite errado (tratado como o ponto mais crítico), a chave de assinatura nunca sai do cofre, e um token roubado não é reaproveitável (DPoP).

## Decisão

### D1. Duração do token

| Token | Duração | Renovação |
|---|---|---|
| Access token M2M | **5 min** | o cliente pede outro com as credenciais (client credentials + DPoP). Sem refresh token. |
| Access token de usuário (console) | **5 min** | refresh token **rotativo e de uso único**, com detecção de reuso (reuso revoga a família inteira), vinculado à mesma chave DPoP, sessão absoluta de **8 h** e ociosa de **30 min**. |
| Refresh token | ver acima | fica no Casdoor (cifrado, ADR-0031). Revogar usuário revoga a família. |

Por que 5 min e não 15 ou 1: 5 min limita a decisão velha a um intervalo aceitável para um core banking sem evento, e o custo é um pedido de token a cada ~4 min por cliente (o SDK renova aos 80 % da vida). 1 min multiplicaria por 5 a carga no emissor e o acoplamento de disponibilidade sem ganho real, porque o evento já cobre o caso normal.

Consequência: o emissor passa a ser um serviço de **alta disponibilidade**. Com o Casdoor fora por mais de 5 min, nenhum cliente consegue operar. Isso é o preço do modelo e precisa de réplicas, banco do Casdoor em HA e um SLO próprio.

### D2. Revogação: lista em memória por evento, com prazo garantido pelo TTL

Escolhido: **lista de "não antes de" em memória, alimentada por `kagi.access.revoked.v1`**, como no pacote `revocation` do KUM-115, com quatro ajustes:

1. **Chaves da lista:** `(tid)`, `(tid, sub)` e `(tid, client_id)`, cada uma com um `not_before`. O token é recusado se `iat < not_before`. O tamanho é limitado: uma entrada expira depois de `TTL + folga`, então a lista tem só as revogações dos últimos minutos.
2. **Prontidão:** a réplica só fica pronta depois de ler o tópico desde `agora − lookback` até o fim. Hoje ela atende antes. Lookback de 20 min fica (é maior que `TTL + folga` com margem).
3. **Quem publica:** o Kagi, **sempre depois** de mudar o Casdoor (desativar organização, aplicação ou usuário; trocar escopos). A ordem garante que um token novo emitido depois do evento já sai com a decisão nova. Publica em:
   - desativar ou apagar app ou usuário, reset de MFA (já previsto);
   - remoção de escopo de um app ou usuário (novo): revoga aquele `client_id` ou `sub`.

   **Estado do tenant (suspensão, módulo, plano) não passa por esta lista.** Segue o `02`: o produto lê o registro do tenant da `kumi-tenancy`, alimentado por `hashira.tenant.v1`, e recusa tenant suspenso (401 `KUMI-0013`) ou módulo fora do plano (403 `KUMI-0003`) em cada requisição, em memória. Este ADR acrescenta duas exigências a esse registro, pelas mesmas razões do item 2: prontidão só depois de carregar o estado dos tenants, e revalidação periódica com o Hashira (a cada `TTL`), para que um evento perdido não deixe um tenant suspenso operando para sempre. E mantém do ADR-0031 que suspender desativa a organização no Casdoor, o que só impede tokens novos (não é a checagem de suspensão, que é do produto).
4. **Relógios:** o `not_before` é escrito pelo Kagi e comparado ao `iat` escrito pelo Casdoor. Os dois estão na mesma infra com NTP. O Kagi grava `not_before = agora + 2 s` para cobrir a diferença entre os dois relógios. Um token legítimo emitido nesses 2 s é recusado e o cliente pede outro.

Se o tópico ou o watcher falhar, o produto **continua atendendo** (não fecha): a decisão velha ainda é limitada pelo TTL. O produto expõe a métrica de atraso do watcher, e um alerta dispara com atraso acima de 30 s.

**Rejeitados:**

- **Introspecção (RFC 7662) por requisição:** é o modelo da Lerian. Atualização imediata, mas paga uma ida à rede por requisição (1–5 ms no mesmo cluster), acopla a disponibilidade de todo produto à do emissor a cada chamada e transforma o emissor no gargalo de tráfego. A janela que ela fecha (segundos, com o evento) não vale esse custo.
- **Introspecção com cache curto:** dá a mesma janela que o evento, com rede e mais uma peça.
- **Só o TTL, sem evento:** 5 min de decisão velha em toda suspensão é ruim para fraude e para cobrança. O evento custa uma consulta em memória.
- **Lista no Valkey compartilhado:** uma ida à rede por requisição para ganhar consistência entre réplicas que o tópico já dá (toda réplica lê tudo, sem consumer group).

### D3. Checagem síncrona no produto

**Nenhuma chamada síncrona a Kagi, Casdoor ou Hashira por requisição.** O que o produto faz em cada requisição é local:

- assinatura e claims do token (JWKS em cache);
- prova DPoP, quando o token é vinculado (D5);
- lista de revogação em memória;
- escopo da rota (mapa gerado do OpenAPI, negação por padrão);
- tenant só do `tid`, filtro por tenant e RLS no Postgres (`kumi-store`).

O que é "síncrono" fica no banco do próprio produto, na mesma transação da operação, e não é controle de acesso: saldo, idempotência, limites de valor por conta e **cotas duras que contam recursos** (por exemplo, número de ledgers) quando o `04` decidir que existem.

### D4. Falsificação

- **Algoritmo:** o perfil `kumi` passa a aceitar **só ES256**. O Casdoor não assina EdDSA (ADR-0032), então aceitar EdDSA é superfície sem uso. A chave do JWKS precisa ser do tipo do `alg`. `none`, `HS*` e `RS*` continuam recusados antes de olhar a chave, o que fecha a confusão RS/HS.
- **`kid`:** só procura no JWKS em cache. O verificador ignora `jku`, `x5u`, `jwk` e `x5c` do cabeçalho (o go-jose já ignora; a suíte de conformance passa a ter um caso para cada um). `kid` desconhecido dispara no máximo uma busca a cada 30 s.
- **`typ`:** o verificador exige `typ: at+jwt` (RFC 9068), e o pacote `kumi/` passa a gravá-lo no access token. Hoje o id token sai com a mesma chave e o mesmo `kid`, e só a `aud` (o `client_id`) o separa. Com `typ`, um id token, um logout token ou qualquer outro JWT que o Casdoor assine nunca passa como access token.
- **`crit`:** recusado (o Java já recusa; o Go passa a recusar também).
- **Chave vazada:** ver D7.

### D5. Roubo e replay: DPoP obrigatório para M2M

Escolhido: **DPoP (RFC 9449)** para todo token M2M, e **mTLS (RFC 8705) não agora**.

| | DPoP | mTLS (RFC 8705) |
|---|---|---|
| Suporte no emissor | já existe no fork (`cnf.jkt`) | não existe no Casdoor |
| Passa pela borda | sim: a prova vai num header, a borda continua só TLS e roteamento (como o `00` propõe) | a borda termina o TLS, então precisa repassar o certificado num header e o produto precisa confiar na borda (mTLS borda → produto). Dois saltos de confiança e o produto passa a depender de quem está na frente |
| Cenário 3 (borda do cliente) | funciona sem nada do cliente | depende do WAF ou gateway do cliente repassar o certificado do jeito certo |
| PKI | nenhuma: o cliente gera um par de chaves | emitir, distribuir, rotacionar e revogar certificados por cliente |
| Custo por requisição | uma verificação ES256 a mais (~50–80 µs) e uma consulta ao cache de `jti` | quase zero no produto, o custo está no handshake TLS |
| Replay | prova com `htm`, `htu`, `iat` e `jti`; janela de 60 s | nenhum, o canal amarra |

Como o produto verifica, sem dois modos: o verificador olha o `cnf` do token. Com `cnf.jkt`, exige a prova DPoP válida para aquela requisição. Sem `cnf`, a rota precisa permitir token portador. A `RoutePolicy` ganha uma marca por permissão: as permissões de movimentar dinheiro (`ledger:transactions:write`, holds, estornos e equivalentes do Nagare) **exigem token vinculado**. O emissor também recusa emitir essas permissões sem DPoP, então são duas travas da mesma regra, uma em cada ponta (não é a mesma validação repetida: o emissor decide o que concede, o produto confere a prova de posse da requisição).

Cache de `jti` da prova: em memória por réplica, pelo tempo da janela (60 s). Uma prova reaproveitada em outra réplica dentro da janela passa. Isso é aceito: o atacante precisaria da prova inteira (que só vale para aquele método e URL) e o risco é a repetição da mesma operação, que a idempotência do Kura (ADR-0007) já neutraliza para escrita. Um cache compartilhado no Valkey custaria uma ida à rede por requisição e não é usado.

Tokens de usuário no console: o access token também é DPoP, com a chave não exportável do WebCrypto no navegador. A alternativa (BFF, token nunca no navegador) é decisão do usuário (ver "Decisões em aberto").

mTLS fica como evolução para cliente que exija FAPI/Open Finance. Se entrar, entra pelo mesmo `cnf` (`x5t#S256`) e pela mesma marca na `RoutePolicy`, sem um segundo modo no código do produto.

### D6. Erro no emissor que concede demais

O emissor é o único dono da decisão. Um bug nele é a falha mais grave do modelo, porque o produto não re-checa o plano. Mitigações:

- **`tid` amarrado à organização:** o `kumi/claims.go` passa a recusar emitir se o `tid` do token for diferente da organização dona da aplicação (hoje só confere o formato). Assim, um `tokenAttributes` errado gravado pelo Kagi ou pela administração do Casdoor não vira acesso a outro tenant.
- **Grants desligados:** `token-exchange`, `jwt-bearer`, `device_code`, `password`, `implicit` e o DCR ficam desligados nas aplicações da Kumi e recusados pelo pacote `kumi/`. Ficam só `client_credentials`, `authorization_code` com PKCE `S256` e `refresh_token` (só no console). O `token-exchange` é o caminho clássico de troca entre tenants (a regressão da CVE-2026-9094 do ADR-0031).
- **Escopo:** propriedade testada no emissor: o escopo concedido é sempre subconjunto de (escopos do sujeito ∩ escopos do plano do tenant), e a `aud` é exatamente a dos prefixos concedidos. Pedido sem escopo continua recebendo todos os do sujeito, porque o plano já foi aplicado quando o Kagi gravou os escopos.
- **Administração do Casdoor:** a UI e a API de administração do Casdoor não têm rota pública. Quem é admin do Casdoor emite para qualquer tenant; só o Kagi fala com ela (ADR-0031).
- **Produto:** negação por padrão (rota sem permissão é 403), escopo exato sem curinga.
- **Detecção:** o Kagi audita cada mudança de escopo; o produto registra `jti`, `tid`, `sub`/`client_id` e o escopo usado em cada escrita, nunca o token.

### D7. Chave de assinatura e rotação (`kumi-keys`)

- **Uma chave só para todos os tenants (ADR-0031) é aceita, com condição:** em SaaS a chave fica num provedor **não exportável** (Vault Transit com `exportable=false`, KMS de nuvem). O adaptador `local` (arquivo PEM) só vale para dev e testes. O motivo: chave por tenant só limita o estrago se a chave privada for copiada. Com a chave não exportável, a ameaça real é alguém controlar o Kagi ou o Casdoor e pedir assinaturas, e aí ele assina para qualquer tenant com qualquer chave. No BYOC o emissor é do cliente e single-tenant, então o raio é o próprio cliente.
- **Rotação normal:** pré-publicação (ADR-0031 item 4), troca depois de `KAGI_KEYS_ACTIVATION_DELAY`, versão antiga publicada por mais de `TTL + folga`.
- **Rotação de emergência (novo):** gira a chave, **tira o `kid` comprometido do JWKS na hora** e publica `kagi.key.rotated.v1`. O produto busca o JWKS de novo e troca o cache só quando a busca termina (`Refresh`, não `Invalidate`), para não responder 503 se o emissor estiver lento. Todo token com o `kid` antigo cai: todos os clientes pedem token novo. Precisa de runbook e de um teste de ponta a ponta manual.
- **JWKS:** buscado só por HTTPS, no endereço interno do Casdoor, com a CA da plataforma. Um JWKS envenenado (DNS interno, proxy) é a outra forma de "chave vazada".

### D8. Produto errado e tenant errado

- **Produto errado (`aud`):** cada produto confere a própria `aud` e os escopos têm prefixo do produto, então um token sem `ledger:*` não faz nada no Kura. O risco que sobra é o token com várias `aud` (ex.: `kura` e `nagare`) entregue a um produto e repetido no outro. Com DPoP, a prova amarra método e URL, então o token sozinho não serve. Para M2M sem DPoP (leitura), o SDK pede token por produto com `resource` (RFC 8707). O Casdoor já lê o parâmetro `resource` no endpoint de token; o pacote `kumi/` passa a restringir a `aud` ao `resource` pedido (e aos escopos dele), e o SDK pede um produto por vez.
- **Tenant errado (IDOR):** o tenant vem só do `tid`; nenhum header, path ou corpo escolhe tenant, salvo as exceções abaixo. Toda consulta roda na transação de tenant da `kumi-store` com RLS. O `id` de recurso de outro tenant responde 404, nunca 403 (não revela existência).
- **Tenant ativo:** hoje um usuário pertence a uma organização só, então não há troca de tenant. Se um dia houver usuário em vários tenants, a troca é um token novo por tenant, nunca um header.
- **Chamada entre produtos:** um produto que chama outro em nome de um tenant usa o token do chamador ou um token próprio com o mesmo `tid`. Não existe credencial de plataforma que aja em qualquer tenant. Token do tenant da plataforma (`hashira:*`) não é aceito em rota de dados de tenant.
- **Exceções no Kagi (2026-12-22):** só as rotas `/v1/tenants/{tenant_id}/...`, para quem é do tenant da plataforma: o estado do tenant (só o app do Kanri, ADR 41), o onboarding de pessoas (ADR 29) e a liberação de um domínio de email (ADR 34). Nenhuma cria app em outro tenant: a rota `admin-apps` foi removida.

### D9. Cota e uso

- O token **não** carrega número de cota nem limite de taxa, só o que o plano libera (`aud` e escopos). Um número no token ficaria velho por 5 min e seria uma segunda fonte da verdade.
- **Rate limit em memória por réplica:** com N réplicas, o limite efetivo é N vezes o configurado, e quem espalha requisições entre réplicas aproveita isso. A chave do limite é `tid` (e `client_id`), lida do token assinado, então pedir tokens novos não zera o balde. A correção (dividir o limite pelo número de réplicas, ou balde compartilhado) é do `04`.
- **Cota medida de forma assíncrona:** o excesso possível é o atraso da medição mais o atraso do evento de corte. É uma questão de cobrança (excedente), não de segurança, e o `04` define o limite tolerado. Recurso contável com limite duro é checado no banco do produto (D3).
- **Emissão de token:** o Casdoor limita pedidos de token por `client_id` e por IP, para que pedir token não vire forma de sobrecarregar o emissor.

### D10. IdP federado do cliente comprometido

Quem controla o IdP do cliente entra como qualquer usuário federado **daquele tenant**. O que limita o estrago:

- o IdP está ligado só à aplicação do console daquele tenant; o `tid` vem da aplicação, nunca de claim do IdP (teste de isolamento do ADR-0031);
- usuário federado novo nasce **sem escopo**; os escopos vêm de `kumi_scopes`, gravados pelo Kagi. Claims de grupo ou papel do IdP não viram escopo sem regra explícita do admin do tenant;
- a conta federada é ligada por `(provedor, sub)`, **nunca por e-mail**. Ligar por e-mail deixaria o IdP do cliente assumir a conta local do admin do tenant;
- tokens do console são de usuário e duram 5 min; credenciais M2M (as que movem dinheiro em volume) não passam pelo IdP federado;
- o admin do tenant pode desligar o provedor, o que revoga os usuários federados (evento por `sub`).

O que sobra: o MFA do usuário federado é do IdP do cliente (ADR-0031). Se o IdP cair, a Kumi não percebe. Exigir `acr`/`amr` de MFA para escopos de dinheiro, ou um segundo fator nosso, é decisão do usuário.

### D11. Relógio e validade

- Folga de 30 s (`AUTH_LEEWAY`), teto de 5 min. `iat` no futuro além da folga é recusado.
- Exigir `iat` além de `exp` (hoje só `exp` é obrigatório), porque a revogação depende do `iat`.
- O emissor rejeita qualquer configuração de TTL acima de 5 min para access token (o Casdoor guarda em horas, `ExpireInHours`; o pacote `kumi/` força o teto).
- Todos os nós com NTP (chrony) e alerta de desvio acima de 1 s. No BYOC, é requisito de instalação.
- A janela da prova DPoP é de 60 s em torno do relógio do produto.

## Tabela de ameaças

| # | Ameaça | Cenário de ataque | Impacto | Mitigação escolhida | Quem implementa | Custo por requisição |
|---|---|---|---|---|---|---|
| 1 | Decisão velha: tenant suspenso | Tenant suspenso por falta de pagamento ou fraude continua usando tokens já emitidos | Operações de um tenant que não deveria operar | Produto checa o estado do tenant no registro em memória (`02`), alimentado por `hashira.tenant.v1`, com prontidão e revalidação periódica; Casdoor desativa a organização (sem tokens novos) | Hashira, `kumi-tenancy`, produto | consulta em mapa em memória (~50 ns) |
| 2 | Decisão velha: plano rebaixado | Tenant tira um produto do plano e continua usando o token antigo | Uso de produto não pago | Produto checa o módulo no mesmo registro (`02`); Kagi troca escopos e `aud` das aplicações para os próximos tokens | Hashira, Kagi, `kumi-tenancy` | igual a 1 |
| 3 | Decisão velha: app ou usuário revogado | Credencial M2M apagada ou funcionário desligado continua com token válido | Acesso indevido, até 5 min (segundos com o evento) | Revogação por `client_id` ou `sub`; refresh token da família revogado | Kagi, Casdoor, `kumi-auth` | igual a 1 |
| 4 | Watcher atrasado ou réplica nova | Réplica sobe e atende antes de ler as revogações recentes | Revogação ignorada naquela réplica até o TTL | Prontidão só depois de ler o lookback; métrica e alerta de atraso | `kumi-auth/revocation` | nenhum (só na partida) |
| 5 | Burlar rate limit | Espalhar requisições entre réplicas, ou pedir tokens novos para zerar o balde | Uso acima do contratado, vizinho barulhento | Balde por `tid` do token assinado; correção entre réplicas no `04` | produto (`04`) | consulta em memória |
| 6 | Burlar cota | Usar além da cota no intervalo da medição assíncrona | Excesso de uso (cobrança) | Excedente cobrado; recursos contáveis checados no banco do produto | Hashira, produto (`04`) | zero (assíncrono) |
| 7 | Confusão de algoritmo | Token com `alg: none`, `HS256` com a chave pública como segredo, ou `RS256` | Falsificação total | Lista fixa: só ES256; tipo da chave igual ao `alg`; uma assinatura só | `kumi-auth` | zero |
| 8 | Injeção pelo cabeçalho | `kid` estranho, `jku`/`x5u`/`jwk` apontando para chave do atacante | Falsificação total | `kid` só no JWKS em cache; cabeçalhos de chave ignorados; `crit` recusado; busca por `kid` desconhecido limitada a 1/30 s | `kumi-auth` | zero |
| 9 | Confusão de tipo de token | Id token ou outro JWT assinado pela mesma chave usado como access token | Acesso com um token que não é de acesso | `typ: at+jwt` emitido e exigido; `aud` de produto | pacote `kumi/`, `kumi-auth` | zero |
| 10 | Chave de assinatura vazada | Cópia da chave privada ou acesso ao cofre | Falsificação para qualquer tenant (uma chave só) | Provedor não exportável em SaaS; rotação de emergência com remoção do `kid`; acesso ao cofre só pelo Kagi | `kumi-keys`, Kagi, operação | zero |
| 11 | JWKS envenenado | DNS interno ou proxy entrega um JWKS com chave do atacante | Falsificação total | JWKS só por HTTPS com a CA da plataforma, endereço interno fixo | `kumi-auth`, Helm | zero (só na busca) |
| 12 | Produto errado | Token com várias `aud` entregue a um produto e repetido em outro | Ação em outro produto com escopo concedido | `aud` por produto; escopos com prefixo; DPoP amarra método e URL; SDK pede token por produto | Casdoor (`kumi/`), SDK, `kumi-auth` | zero |
| 13 | Tenant errado (IDOR) | Mudar `tenant_id` em header, path ou corpo; id de recurso de outro tenant | Vazamento ou escrita entre tenants | Tenant só do `tid`; RLS em toda consulta; 404 para recurso de outro tenant | `kumi-tenancy`, `kumi-store`, produto | já existe |
| 14 | Roubo e replay | Token lido em log, proxy, máquina do cliente ou SSRF, usado de outro lugar | Movimento de dinheiro pelo atacante por até 5 min | DPoP obrigatório nas permissões de dinheiro, nas duas pontas; `Authorization` nunca em log | Casdoor, SDK, `kumi-auth`, produto | ~50–80 µs (uma verificação ES256 a mais) |
| 15 | Replay da prova DPoP | A mesma prova enviada a outra réplica na janela | Repetição da mesma operação | `jti` em memória por réplica, janela de 60 s, idempotência do Kura | `kumi-auth`, Kura | consulta em memória |
| 16 | Emissor concede demais | Bug no `kumi/claims.go` ou no Kagi; `tokenAttributes` errado; grant `token-exchange` | Escopo ou tenant errado no token, que o produto aceita | `tid` = organização da aplicação; grants desligados; propriedade testada (escopo ⊆ sujeito ∩ plano); admin do Casdoor sem rota pública; auditoria | Casdoor (`kumi/`), Kagi | zero |
| 17 | IdP federado comprometido | Atacante controla o IdP do cliente e entra como usuário dele, ou como o admin por e-mail | Acesso ao console daquele tenant | Ligação por `(provedor, sub)`; usuário novo sem escopo; `tid` da aplicação; desligar o provedor revoga | Casdoor, Kagi | zero |
| 18 | Rotação de chave quebra tráfego | Chave nova assina antes de estar no JWKS; antiga sai cedo | 401 em massa (disponibilidade) | Pré-publicação; atraso de ativação; antiga publicada por mais de `TTL + folga`; `Refresh` sem derrubar o cache | Kagi, `kumi-auth` | zero |
| 19 | Relógio desviado | Produto adiantado recusa tokens válidos; atrasado aceita vencidos; Kagi e Casdoor divergem no `not_before` | Indisponibilidade ou janela maior | Folga de 30 s; NTP com alerta; `not_before + 2 s`; teto de TTL no emissor | operação, Kagi, Casdoor | zero |
| 20 | Emissor fora do ar | Casdoor indisponível por mais de 5 min | Nenhum cliente opera | Casdoor em HA com SLO; SDK renova aos 80 % da vida; JWKS servido do cache | operação | zero |

## Comparação com a Lerian (Access Manager por requisição)

| | Lerian | Kumi (este ADR) |
|---|---|---|
| Onde se decide | `POST /v1/authorize` no Access Manager a cada requisição | na emissão do token; o produto verifica localmente |
| Assinatura no produto | o middleware lê o JWT **sem verificar** a assinatura | verificada em todo produto, sem exceção |
| Auth por padrão | desligada (`AUTH_REQUIRED`) | sempre ligada, sem flag |
| Revogação | imediata (o Access Manager responde na hora) | segundos pelo evento; no pior caso 5 min e 30 s |
| Latência por requisição | uma ida à rede (ms) | ~0,1 ms de CPU, sem rede |
| Disponibilidade | Access Manager fora = todo produto fora (ou aberto) | produto independe do emissor por requisição; depende dele a cada 5 min por cliente |
| Roubo de token | portador | DPoP nas permissões de dinheiro |
| BYOC com um produto | Access Manager opcional, o que na prática significa sem auth | mesmo verificador; o emissor é o Casdoor no cluster do cliente (ver conflito C3) |

O ganho da Lerian é a revogação imediata. Ela paga com rede em toda requisição, um ponto único de falha e, por ler o JWT sem verificar, confia inteiramente na rede entre produto e Access Manager. Para a Kumi, a revogação em segundos cobre o mesmo caso sem esses custos.

## Custo de desempenho

Por requisição, no produto, tudo em memória:

| Etapa | Custo aproximado |
|---|---|
| Verificação ES256 do token | 50–80 µs |
| Claims, `aud`, `typ`, escopo, lista de revogação | < 5 µs |
| Prova DPoP (só tokens vinculados) | 50–80 µs + consulta ao cache de `jti` |
| Total | ~0,1–0,2 ms de CPU, nenhuma ida à rede |

Se o perfil mostrar a verificação como gargalo, um cache das claims por hash do token (como o `TORII_TOKEN_CACHE_TTL` do ADR-0014) tira a verificação repetida. A prova DPoP não entra no cache, porque muda a cada requisição.

Fora da requisição: um pedido de token por cliente a cada ~4 min, a busca do JWKS a cada 10 min e o consumo do tópico de revogação.

## Alternativas rejeitadas

- **Introspecção ou autorização por requisição (modelo Lerian):** ver D2 e a comparação.
- **Token longo (1 h) com revogação só por evento:** a garantia passaria a depender do evento. Um evento perdido daria até uma hora de decisão velha.
- **Chave por tenant (ADR-0013):** não protege contra a ameaça realista (controle do emissor) e o Casdoor assina com uma chave só (ADR-0031). Fica condicionada a provedor não exportável.
- **mTLS agora:** ver D5.
- **Cota no token:** ver D9.
- **Re-checar o plano no produto (lista de entitlements por tenant):** seria a mesma validação em dois lugares, contra o requisito do `00`, e traria de volta a dependência do Hashira em cada produto. O plano é decidido uma vez, no emissor, e o rebaixamento chega pelo evento.

## Consequências

**Mudanças que este ADR pede** (não feitas aqui):

- `kumi-auth`: só ES256 no perfil `kumi`; exigir `typ: at+jwt` e `iat`; recusar `crit` no Go; casos de conformance para `jku`/`x5u`/`jwk`/`x5c`; verificar `cnf.jkt` e a prova DPoP com cache de `jti`; marca na `RoutePolicy` para permissões que exigem token vinculado; prontidão segurada pelo watcher de revogação; métrica de atraso; `Refresh` em vez de `Invalidate` na rotação.
- Pacote `kumi/` do Casdoor: `typ: at+jwt`; `tid` igual à organização da aplicação; recusar grants fora da lista; teto de 5 min no TTL; recusar escopos de dinheiro sem DPoP; restringir `aud` aos escopos pedidos.
- Kagi: revogação também em plano rebaixado e remoção de escopo; `not_before = agora + 2 s`; ligação federada por `(provedor, sub)`; usuário federado sem escopo; runbook de rotação de emergência.
- `kumi-keys`: recusar o adaptador `local` fora de dev, ou ao menos avisar na partida.
- SDK e clientes: DPoP, renovação aos 80 % da vida, token por produto.
- Operação: Casdoor em HA com SLO; NTP com alerta; `Authorization` e prova DPoP fora de todo log.

**Brechas que sobram, aceitas:**

- até 5 min e 30 s de decisão velha se o tópico de eventos falhar;
- replay da prova DPoP entre réplicas dentro de 60 s, neutralizado em escrita pela idempotência;
- excesso de uso até o corte da cota (é cobrança, não segurança);
- comprometimento do Casdoor ou do Kagi emite para qualquer tenant (uma chave, um emissor);
- MFA do usuário federado depende do IdP do cliente;
- token portador de leitura (sem DPoP) roubado vale por até 5 min.

## Conflitos com os outros documentos

Lidos `01-borda.md` e `02-validacao-unica.md` (versões de 2026-12-17). O `04-planos-cotas-licenca.md` ainda não existia; quem consolidar deve conferi-lo.

- **C0. Com o `02`: suspensão e módulo.** O `02` põe a suspensão e o módulo no produto, pelo registro do tenant, e diz que o Kagi não recusa emitir para tenant suspenso ("seria a segunda checagem"). Este ADR adota o registro do `02` como dono dessa decisão (D2), mas registra duas diferenças: (a) o registro precisa de prontidão e de revalidação periódica, senão um evento perdido deixa o tenant suspenso operando sem prazo, já que nesse caso o TTL do token não limita nada; (b) desativar a organização no Casdoor (ADR-0031) continua, porque é o efeito da suspensão na identidade, não uma segunda checagem por requisição. Se o usuário quiser o `02` ao pé da letra (Casdoor emite para tenant suspenso), a garantia passa a depender só do registro, e (a) vira obrigatório.
- **C0b. Com o `02`: lista de negação.** O `02` deixa em aberto se o TTL curto dispensa a lista. Este ADR responde que não: para app e usuário revogados, a lista por evento é necessária (custa uma consulta em memória) e o TTL é só o teto. Para o tenant, a lista não é usada (C0).
- **C0c. Com o `02`: `kid` ligado ao `tid`.** O `02` (passos 1 e formato único) mantém o vínculo `kid`↔`tid`. O ADR-0031 e o KUM-115 tiraram esse vínculo, porque o Casdoor assina todos os tenants com uma chave só. Este ADR segue o ADR-0031 (D7). O `02` precisa ser corrigido, ou o usuário decide voltar a uma chave por tenant (e o Casdoor teria de assinar com o cert da organização).
- **C0d. Com o `01` e o `02`: mTLS.** Os dois rejeitam mTLS como forma de **autorizar** (certificado no lugar do token). Este ADR também rejeita mTLS por ora, mas por outro motivo: aqui ele seria prova de posse do token (RFC 8705), junto com o token, não no lugar dele. Não há conflito, só nomes parecidos. O `01` e o `02` não citam DPoP; a prova DPoP é verificada no produto, no mesmo passo do token, e a borda só precisa repassar o header `DPoP` sem mexer.
- **C1. ADR-0014 (Torii abre o token e checa entitlements na borda).** O `00`, o `01` e o `02` tiram isso da borda. Este ADR concorda. A consequência é que o rate limit por tenant sai da borda (onde o ADR-0014 usava o Valkey compartilhado e era exato entre réplicas) e vai para o produto. O `02` deixa em aberto memória ou Valkey; o `04` decide.
- **C2. `kumi-auth` no `main` ainda exige `kid = <tid>-v<n>`** (ADR-0013), e o README ainda fala do perfil `external`. O KUM-115 tira os dois. Este ADR assume o KUM-115.
- **C3. BYOC com só o Ledger e IdP do cliente** (dúvida 1 do `02`, citada pelo `01`). O ADR-0029/0031 diz que o Casdoor e o Kagi sobem sempre, e o IdP do cliente entra por federação. O `00` pede que o cliente só com o Ledger não carregue peças sem sentido. Se o usuário decidir que o Kura confia direto no IdP do cliente (perfil `external`), as mitigações 9, 14 e 16 (`typ`, DPoP, regras do `kumi/`) deixam de valer nesse cenário, e volta o problema do tenant sem amarração (o antigo perfil `external`). Este ADR recomenda manter o Casdoor também ali.
- **C4. ADR-0013 diz TTL de 15 min; ADR-0031 diz 5 min.** Este ADR fica com 5 min.
- **C5. "Validar uma vez" (`00`) e DPoP nas duas pontas.** O emissor decide se concede a permissão de dinheiro só com DPoP; o produto confere a prova de posse em cada requisição. São verificações diferentes (concessão e posse), não a mesma repetida. O `02` deve registrar isso para não contar como duplicação.

## Decisões em aberto (do usuário)

1. Exigir MFA comprovado (`acr`/`amr`) para escopos de dinheiro em usuário federado, ou aceitar o MFA do IdP do cliente.
2. Console com BFF (token nunca no navegador) ou SPA com DPoP no navegador.
3. Se mTLS (RFC 8705) entra para clientes que exigirem FAPI/Open Finance, e quando.
4. Se aceita uma chave de assinatura só em SaaS, com a condição do provedor não exportável.
5. Se aceita até 5 min e 30 s de decisão velha quando o tópico falha, ou se o produto deve fechar (recusar tudo) com o watcher atrasado.
6. Se autorização mais fina que o tenant (por ledger, por conta) é necessária. Hoje todo usuário com o escopo vê todos os recursos do tenant.

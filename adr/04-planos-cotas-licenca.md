# 04: planos, cotas, rate limit, medição de uso e licença

- **Status:** Aceito em 2026-12-17 (decisões em `05-decisoes-aprovadas.md`)
- **Base:** `00-contexto.md`. Alinhado com `01-borda.md`, `02-validacao-unica.md` e `03-seguranca-do-token.md` (ver "Conflitos").
- **Relacionados:** ADR-0003 (códigos de erro), ADR-0010 (Hashira), ADR-0014 (Torii e rate limit no Valkey), ADR-0021, ADR-0024, ADR-0027 (Kiban, Kanri, licença BYOC, KUM-103).
- **Ajustado por:** `39` (claims da licença, vínculo com o `tenants.json`) e `41` (Nagare e Kiroku deixam de ser produtos).
- **Emenda (2026-12-22, ADR 42):** a taxa que vale é a do contrato do tenant, que chega ao serviço no registro do tenant. `RATELIMIT_DEFAULT_*` só vale para o tenant cujo contrato não define `rate`. Com o contrato como limite, o SaaS precisa do Valkey (`RATELIMIT_BACKEND=valkey`): em memória cada réplica tem o seu balde, e o tenant recebe a taxa contratada vezes o número de réplicas. A memória fica para uma réplica só, para o dev e para o BYOC que só quer uma proteção grosseira.
- **Situação (2026-12-24):** só a taxa e a licença estão em vigor. **`resource_limits` ainda não limita nada:** o Kanri aceita e publica, o registro entrega e o Mado mostra, mas nenhum produto confere o número ao criar. O Kanri também aceita qualquer nome de limite, então um nome errado passa sem aviso. **`usage_blocked` nunca fica `true`:** os produtos o respeitam, mas a medição de uso (seção 5) não existe. Não prometa nenhum dos dois num contrato até um produto declarar os seus limites e a medição existir.

## Contexto

A Kumi vende produtos sozinhos (só o Kura) ou juntos, em três cenários:

1. SaaS multi-tenant, na nossa nuvem;
2. BYOC com dois ou mais produtos;
3. BYOC só com o Kura, muitas vezes atrás do gateway, do WAF e do IdP do cliente.

Faltava decidir:

- o que é um plano;
- quem aplica cada limite;
- como o rate limit funciona com várias réplicas;
- se a cota corta na hora ou tolera estouro;
- de onde vem a medição para cobrança;
- como a licença BYOC funciona e o que acontece quando vence.

Os requisitos de `00-contexto.md` valem aqui:

- cada validação tem um dono só;
- o produto não tem dois modos;
- quem leva só o Kura não carrega peça sem sentido;
- nenhuma dependência de SaaS externo.

### O que já está decidido pelos vizinhos

- **`01`:** a borda nunca abre o token. O Torii sai. Rate limit por tenant, se existir, fica no produto.
- **`02`:**
  - o produto aplica tudo o que depende do token, nesta ordem: verificação, escopo, estado do tenant (ativo, módulo, cota) e rate limit;
  - o estado comercial do tenant fica num registro em memória (`kumi-tenancy`), alimentado por `hashira.tenant.v1`, com resolver do Hashira ou estático;
  - o rate limit é uma porta `IRateLimiter`, e o armazenamento fica para o 04.
- **`03`:**
  - o token não carrega número de cota nem de taxa (D9);
  - TTL de 5 min;
  - recurso contável com limite duro é checado no banco do produto, na transação.

### O que já existe

- **Hashira:** `entitlements` por tenant, com módulos e `rate_limit {plan, requests_per_second, burst}` (`services/platform-hashira/internal/tenants/contract/tenant.go:55-73`). O `plan` é texto livre. Não há catálogo.
- **Torii:** GCRA num script Lua no Valkey, uma chave por tenant, com janela de recusa em memória (ADR-0014, `services/edge-torii/internal/ratelimit`).
- **Kura:** eventos por outbox transacional (`kura.transaction.v1`, `kura.hold.v1`, `kura.daily_close.v1` …). Os tópicos são compartilhados entre tenants e guardam 7 dias.
- **ADR-0027** (aceito) já decidiu:
  - a licença BYOC é um arquivo assinado pelo Kanri, verificado sem rede, com a chave pública na imagem;
  - quando vence, o caminho do dinheiro continua, e as operações administrativas novas e os upgrades são recusados;
  - o Kanri é dono de contratos, medição e emissão de licença;
  - o Valkey é "só de quem precisa".
- Não existe código de licença, de medição nem de cota.

### O que o mercado faz

| Quem | Rate limit | Cota de volume | Medição, cobrança e licença |
|---|---|---|---|
| **Stripe** | 100 req/s por conta em produção, 25 por endpoint; 429; limite de concorrência separado; aumento por conta | Não corta volume. Cobra por uso. | Billing Meters: eventos assíncronos, agregados no fim do período; correção só nas últimas 24 h |
| **Modern Treasury** | 100 req/s somando todas as chaves; listas 20 req/s; 20 lançamentos/s por conta do ledger; `X-Rate-Limit-*` | Não documenta corte por volume. Preço por contrato. | Por contrato |
| **Unit** | 1.000 req/min por IP e por ambiente; 429 | Não documenta corte por volume | Por contrato |
| **Formance** | Gateway próprio (Traefik) | Planos no plano de controle da cloud | Self-hosted Enterprise exige `LICENCE_TOKEN`. Não achamos documentação pública de medição. |
| **Lerian** | Por produto, por IP, desligado por padrão, Valkey; `ALLOW_RATELIMIT_FAIL_OPEN` no Streaming Hub | Não documenta | `LICENSE_KEY` validada em `license.lerian.io`, renovada a cada 6 h, até 30 dias sem resposta; vencida, 14 dias de carência e o produto **para**; alternativa `LICENSE_FILE_PATH` assinado, sem rede |

O padrão do mercado é este:

- o **rate limit** protege capacidade, é rígido e responde 429;
- **o volume não é cortado no meio do período**. Mede-se o uso e cobra-se o excedente por contrato;
- ninguém derruba o caminho do dinheiro do cliente por causa de cota.

## Decisão

### 1. O que é um plano

Um plano é uma **versão imutável** no catálogo do **Kanri**:

| Campo | Exemplo | Para quê |
|---|---|---|
| `products[]` | `kura`, `nagare` | Módulos contratados. Licença no BYOC. |
| `rate` por produto | `{rps: 50, burst: 100}` | Rate limit (seção 3) |
| `resource_limits` por produto | `kura.ledgers: 5` | Limite duro de recurso contável, no banco do produto (seção 4) |
| `meters[]` por produto | `kura.postings`: 100.000/mês incluídos | Medição e fatura (seção 5) |
| `quota_policy` por medidor | `soft` (cobra excedente) ou `hard` (bloqueia) | Cota (seção 4) |
| `overage` | preço por unidade acima do incluído | Fatura |
| `features[]` | `kura:scheduled` | **Fora no começo** (escolha N5) |

- O **contrato** (Kanri) liga um tenant a uma versão de plano, com exceções negociadas.
- Os **entitlements** (Hashira) são o plano resolvido para o tenant, sem preço:
  - módulos;
  - `rate` e `resource_limits` por produto;
  - estado de uso por produto (`ok` ou `usage_blocked`).
- Hashira e Kanri são módulos do Kiban (ADR-0027). Nenhum dos dois fica no caminho da requisição.

### 2. Como o plano chega a quem aplica

Um caminho só: **o registro do tenant em memória do produto** (`02`), alimentado por `hashira.tenant.v1` (`entitlements_updated`), com prontidão e revalidação periódica (`03`).

| Fato | Dono da decisão | Como chega | Quem aplica e como |
|---|---|---|---|
| Tenant ativo, módulo contratado | Hashira | Registro do tenant | Produto: 401 `KUMI-0013` / 403 `KUMI-0003` (`02`) |
| Taxa por segundo | Kanri → Hashira | Registro do tenant (`rate`) | Produto: `IRateLimiter`, 429 `KUMI-0012` |
| Uso bloqueado (medidor `hard` estourado) | Kanri decide, Hashira publica | Registro do tenant (`usage_blocked`) | Produto: 403 **`KUMI-0016` `usage_limit_reached`** (novo, sem `Retry-After`) |
| Limite de recurso contável | Kanri → Hashira | Registro do tenant (`resource_limits`) | Produto: na transação de criação, no próprio banco, 403 `KUMI-0016`. **Ainda não implementado** |
| A instalação pode rodar o produto | Kanri | Arquivo de licença (seção 6) | Produto: na partida e a cada hora |

**O que fica fora do token:** taxa, cota e limites. A razão está no `03` D9: um número no token ficaria velho por 5 min e seria uma segunda fonte da verdade. O emissor (Kagi) não conhece planos (`02`).

**No BYOC sem Kiban**, o resolver estático do registro (`TENANCY_MODE=single`) carrega o tenant único. Ele tem os módulos da licença, sem `rate`, sem medidores e sem bloqueio, a menos que o operador configure `rate`. O código é o mesmo. O que muda é o adaptador do resolver, como o `02` já decidiu.

### 3. Rate limit

**Dono: o produto, depois da verificação do token** (`01`, `02`).

- A chave do balde é `tid:produto` lido do token assinado. Pedir tokens novos não zera o balde.
- Limitar na borda pelo `tid` sem verificar deixaria qualquer um esvaziar o balde de outro tenant.

**Várias réplicas.** A porta `IRateLimiter` (`02`) tem dois adaptadores, escolhidos por configuração como a porta `kumi-keys`:

| Adaptador | Exatidão | Custo | Onde usar |
|---|---|---|---|
| **Valkey (GCRA central)** | Um balde por `tid:produto` para todas as réplicas: exato | Uma ida ao Valkey por requisição (~0,2 a 0,5 ms no cluster). Uma dependência no caminho quente, com falha aberta. | **SaaS** e qualquer instalação que venda limite por plano |
| **Memória por réplica** | Limite real = `limite × réplicas`. Com HPA, muda sozinho. Um plano de 50 req/s com 3 réplicas aceita até 150. | Zero de rede (ns) | Uma réplica, dev, BYOC que só quer proteção grosseira |

- **"Dividir o plano pelo número de réplicas"** (ideia do `02`): rejeitado como padrão. O número de réplicas muda com o HPA e não chega ao pod de forma confiável. O balanceador também não espalha um tenant por igual. O resultado seria um limite que muda sem ninguém mexer.
- **Falha do Valkey: falha aberta.** O rate limit protege capacidade e justiça comercial, não segurança (ADR-0014).
- **Janela de recusa em memória:** depois de um 429, a réplica responde 429 sem ir ao Valkey até o `retry_after`. Ela já existe no Torii e vai para a lib com o GCRA. O script Lua do Torii vira `kumi-ratelimit` (Go; Java quando houver produto Java).
- **Resposta:** 429 `KUMI-0012`, `Retry-After`, `RateLimit` e `RateLimit-Policy` (ADR-0003, ADR-0014).

**Proteção de capacidade é outra coisa.** Todo produto tem um limite de requisições em andamento, em memória, configurado pelo operador e independente de plano. Ele existe nos três cenários. Protege o processo, não vende nada.

**A borda** faz limite por IP e por conexão (`01`). A chave é outra, e por isso não repete a validação do produto.

### 4. Cota

Há três tipos de limite, e cada um tem o seu mecanismo:

| Tipo | Exemplo | Mecanismo | Exatidão |
|---|---|---|---|
| **Taxa** | 50 req/s | Rate limit (seção 3) | Exata com Valkey |
| **Recurso contável** | no máximo 5 ledgers | Contagem no banco do produto, na mesma transação da criação (`03`) | Exata, sem custo no caminho do dinheiro (só em criações administrativas) |
| **Volume no período** | 100.000 lançamentos/mês | Medição assíncrona pelos eventos (seção 5) | Ver abaixo |

**Volume no período. Recomendação: estouro tolerado, com cobrança de excedente.** Corte `hard` só por evento, e só nos planos que pedem (gratuito, sandbox, trial).

| Opção | Como funciona | A favor | Contra |
|---|---|---|---|
| **A. Corte exato por requisição** | Contador atômico (Valkey `INCR` ou linha no Postgres) antes de cada lançamento | Nunca passa | Contador no caminho quente de todo lançamento. O contador sobe antes do commit, e um rollback o deixa errado (ou exige duas fases com o banco). No BYOC só com o Kura, exige Valkey. Recusa o pagamento do cliente final por regra comercial. |
| **B. Estouro tolerado + corte por evento (recomendada)** | O Kanri mede pelos eventos e avisa em 80 % e 100 %. Num medidor `hard`, marca `usage_blocked`, que chega ao registro do tenant em segundos. | Nada no caminho quente. A mesma medição da fatura. É o que o mercado faz. | O tenant passa alguns segundos do limite (atraso do relay, do consumo do Kanri e do evento). No `soft`, o excedente vira cobrança. |
| **C. Só cobrança, nunca corta** | B sem o bloqueio | O mais simples | Um tenant gratuito pode gerar custo sem limite |

- **Excesso tolerado no `hard`:** o que passar entre o 100 % e a chegada do bloqueio. Na ordem de segundos vezes a taxa do tenant, que o rate limit já limita.
- **O que o bloqueio corta:** só as operações medidas daquele produto (por exemplo, novos lançamentos). Leituras e estornos continuam.

**Por que não a A:** um ledger que recusa um Pix porque o cliente passou de 100.000 lançamentos no mês é um incidente para o cliente final. Stripe, Modern Treasury e Unit cortam taxa (429) e cobram volume. Nenhum deles corta volume por requisição.

### 5. Medição de uso para cobrança

**Fonte: os eventos de negócio do outbox. As métricas OTel ficam só para operação.**

| Fonte | Exatidão | Auditoria | Veredito |
|---|---|---|---|
| Métricas OTel | Agregadas, às vezes amostradas. Um coletor que cai perde pontos. Sem id por unidade. | Não prova a fatura linha a linha | Operação e alerta |
| Logs da borda | Contam requisições, retentativas e 4xx, não unidades de negócio. A borda não sabe o tenant (`01`). | Fraca | Não |
| **Eventos do outbox** | Escritos na mesma transação do lançamento. Entrega ao menos uma vez e dedupe pelo id do evento: efeito exatamente uma vez. | Cada unidade faturada aponta para um evento e um lançamento | **Sim** |

**Como funciona:**

1. O Kanri consome os tópicos de negócio. Ele grava em `usage_records` (só inserção, id do evento como chave única): tenant, produto, medidor, `occurred_at` e quantidade.
2. A fatura agrega por período e guarda a versão do plano e o intervalo de eventos. Reprocessar dá o mesmo número.
3. **Total de controle:** o Kura acrescenta a contagem do dia por medidor ao `kura.daily_close.completed.v1`. O Kanri compara com o que mediu. Uma diferença abre alerta e reconciliação contra o banco do Kura. Isso cobre também um Kanri fora por mais que os 7 dias de retenção do tópico.
4. Os medidores excluem o que não é cobrável. A transação só anotada (`noted`) também dispara `kura.transaction.created.v1` e precisa ficar fora.

**O produto não sabe que é medido.** Ele publica os eventos que já publica, mais o total de controle.

**No BYOC** (escolha N3), o padrão recomendado é licença de valor fixo, sem medição. Se o preço for por volume:

- o relatório de uso é agregado pelo agente de ciclo de vida (KUM-75), a partir do total de controle do `daily_close`;
- ele é assinado e enviado para fora pelo agente, ou exportado pelo cliente;
- nunca é código dentro do produto.

### 6. Licença

O ADR-0027 já decidiu o formato e o vencimento. Este documento completa o resto.

**Validação online: rejeitada.**

- O BYOC de banco muitas vezes não tem saída para a internet.
- Ela faria do nosso serviço uma dependência de disponibilidade do cliente.
- A Lerian precisa do arquivo assinado e de 30 dias de tolerância justamente porque a validação online falha.
- Com o arquivo, não há servidor de licença para operar.

**Conteúdo do arquivo** (JSON com assinatura ES256 e `kid` da chave de licença do Kanri):

- `license_id`, `customer`, `deployment_id`;
- `products[]` e `plugins[]` (ADR-0027 11.3);
- `not_before`, `expires_at`, `warn_days` (30);
- opcional: o volume contratado, só como informação para o relatório de uso.

**Chave:**

- O Kanri assina pela porta `kumi-keys`, com provedor não exportável (`03` D7).
- A chave é **outra**, não a de tokens.
- As chaves públicas, com `kid`, ficam **embutidas no binário**. Uma chave vinda do chart poderia ser trocada pelo cliente.
- A rotação vem numa release que aceita a chave antiga e a nova.

**Onde é checada:** no produto, pela lib `kumi-license` (KUM-103):

- **na partida:** arquivo ausente, assinatura inválida ou produto fora da lista → o produto não sobe e loga o motivo;
- **a cada hora:** relê o arquivo (o Secret montado se atualiza sem reinício) e reavalia as datas. Nada por requisição, além de ler um estado em memória nas operações administrativas;
- **exposição:** `/readyz` (informativo) e a métrica `kumi_license_days_remaining`.

**Quando vence** (ADR-0027, opção a):

- desde 30 dias antes, há aviso no log, na métrica e no `/readyz`, sem ficar não pronto;
- depois de `expires_at`, o caminho do dinheiro continua. São recusadas, com 403 **`KUMI-0017` `license_expired`**, a criação de ledger, de app e de webhook. A migração de upgrade também recusa.
- **Não há carência separada:** o aviso de 30 dias faz esse papel, e nada para de verdade.

**Relógio:**

- a verificação usa o relógio do sistema, sem anti-adulteração;
- quem está decidido a burlar troca o binário;
- a licença evita uso por engano e dá ao suporte um fato verificável;
- quem garante é o contrato.

**Licença também no SaaS (muda o ADR-0027).**

- Nossa instalação SaaS recebe do Kanri uma licença com todos os produtos, renovada pelo CD.
- Sem isso, o SaaS seria o modo "sem licença" do produto, e o código de licença só rodaria no cliente.

**Renovação:**

- pelo agente de ciclo de vida, se o cliente o instala;
- sem agente, o suporte entrega o arquivo novo e o cliente atualiza o Secret.

### 7. O que fica dentro do produto e o que fica fora

| Dentro do produto (mesmo código nos três cenários) | Fora do produto |
|---|---|
| Ler `rate`, `resource_limits` e `usage_blocked` do registro do tenant | Catálogo de planos, contratos e preços (Kanri) |
| Aplicar o rate limit (`kumi-ratelimit`; Valkey ou memória por configuração) | Medir uso, decidir bloqueio e faturar (Kanri) |
| Contar recurso na transação de criação | Publicar o estado do tenant (Hashira) |
| Limite de requisições em andamento (capacidade) | Limite por IP e WAF (borda nossa ou do cliente) |
| Verificar a licença (`kumi-license`) | Emitir e renovar a licença (Kanri, CD, agente) |
| Publicar eventos, mais o total de controle no `daily_close` | Relatório de uso do BYOC (agente) |

### 8. Os três cenários

| | SaaS multi-tenant | BYOC com 2+ produtos | BYOC só com o Kura |
|---|---|---|---|
| Plano | Kanri → Hashira → registro do tenant | O contrato vira a licença. Com Kiban, igual ao SaaS. Sem Kiban, resolver estático. | Contrato vira a licença; resolver estático |
| Rate limit por tenant | Produto, Valkey | Produto, se houver `rate`. Valkey ou memória. | Nenhum por padrão. O gateway do cliente decide. |
| Capacidade | Produto | Produto | Produto |
| Limite de recurso | Produto, no banco | Produto, se configurado | Produto, se configurado |
| Cota de volume | Kanri, por evento | Nenhuma, ou relatório (N3) | Nenhuma, ou relatório (N3) |
| Medição | Kanri, pelos eventos | Agente (N3) | Agente (N3) |
| Licença | Arquivo do Kanri, renovado pelo CD | Arquivo | Arquivo |
| Peças a mais para o cliente | — | Valkey, só se quiser limite exato | **Nenhuma:** um Secret com a licença |

## Desenhos comparados

| Desenho | Validação única | Um modo só | Só Kura leve | Exatidão | Veredito |
|---|---|---|---|---|---|
| **D1. Borda dona** (Torii: rate limit e cota; o produto não sabe de plano) | Não. Sem abrir o token, o balde é falsificável. Abrindo, o token é verificado duas vezes. | Não: as regras só valem com Torii (`01`) | Sim | Boa | Rejeitado (`01`, `02`) |
| **D2. Plano no token** (`rl` carimbado pelo emissor) | Sim | Sim | Sim | Boa | Rejeitado: número velho por 5 min, segunda fonte da verdade, o Kagi teria de conhecer planos (`03` D9) |
| **D3. Plano no registro do tenant; Valkey no SaaS, memória como opção** | Sim | Sim (adaptadores) | Sim | Exata no SaaS | **Escolhido** |
| **D4. Igual ao D3, só memória dividida por réplicas** (`00`, `02`) | Sim | Sim | Sim | Varia com o HPA | Rejeitado como padrão. A memória fica como adaptador. |

## Ataque ao vencedor

1. **"Valkey no caminho quente do Kura aumenta latência e risco."** Uma ida de ~0,3 ms. Falha aberta: o Valkey fora não para lançamentos. A janela de recusa corta as idas de quem estourou. O `01` tirou do caminho o ext_authz e o salto do RLS, e o ganho líquido continua positivo.
2. **"O evento de bloqueio se perde e o tenant gratuito usa sem limite."** O registro revalida com o Hashira a cada TTL (`03`). O Kanri reemite o bloqueio enquanto o uso estiver acima.
3. **"A cota por evento deixa passar."** Alguns segundos vezes a taxa, que o rate limit já limita. No `soft`, vira cobrança. O corte exato custaria o caminho quente de todo lançamento.
4. **"A medição perde unidades se o Kanri cair mais de 7 dias."** O total de controle no `daily_close` detecta, e a reconciliação contra o banco do Kura corrige.
5. **"A contagem de recurso na transação tem corrida entre duas criações."** Ela conta com `SELECT … FOR UPDATE` na linha do tenant, ou com uma restrição no banco. Criações administrativas são raras, e o bloqueio não atinge lançamentos.
6. **"O cliente BYOC adultera o relógio ou o arquivo."** A assinatura impede adulterar o arquivo. Contra o relógio não há defesa offline barata. Aceito: o contrato garante.
7. **"Licença no SaaS é burocracia."** É o que mantém um caminho só, e põe o código de licença sob uso diário.
8. **"Rate limit em memória no BYOC com 3 réplicas engana o cliente."** O adaptador é escolha do operador, documentada com a fórmula `limite × réplicas`. No BYOC a instância é de um cliente só, e não há vizinho para proteger.

**Ponto fraco que fica:** no BYOC sem Kiban, não há rate limit por tenant nosso, a menos que o operador configure `rate` no resolver estático. É coerente (um cliente só, gateway dele), mas precisa estar escrito no contrato BYOC.

## Escolhas que só o usuário faz

- **N1. Cota de volume nos planos pagos:** (a) **recomendado:** `soft`, estouro cobrado como excedente; (b) `hard` com corte por evento; (c) corte exato por requisição (desaconselhado).
- **N2. Planos gratuitos, sandbox e trial:** (a) **recomendado:** `hard`, por evento; (b) `soft`.
- **N3. Preço no BYOC:** (a) **recomendado no começo:** valor fixo por produto e período, sem medição; (b) faixas de volume, com relatório do agente; (c) volume medido e enviado pelo agente.
- **N4. Unidade cobrável do Kura:** lançamentos confirmados, contas ativas, requisições, ou uma combinação. Recomendação: lançamentos confirmados, sem `noted`.
- **N5. Recursos de um produto por plano** (por exemplo, agendamento só no plano maior): (a) **recomendado no começo:** não; o plano diz produto, taxa, limites de recurso e cota; (b) sim, como módulos finos no registro do tenant e linhas na licença.
- **N6. Rate limit exato no SaaS** (pergunta 3 do `02`): (a) **recomendado:** sim, Valkey; (b) memória por réplica, aceitando `limite × réplicas`.
- **N7. Licença também no SaaS** (muda o ADR-0027): (a) **recomendado:** sim; (b) não.
- **N8. O que o bloqueio de volume corta:** (a) **recomendado:** só as operações medidas (novos lançamentos), com leituras e estornos livres; (b) o produto inteiro para o tenant.

## Consequências

- **Libs:**
  - o GCRA e a janela de recusa do Torii viram a lib `kumi-ratelimit`, adaptador Valkey da porta `IRateLimiter` (`02`);
  - o adaptador de memória é um GCRA local.
- **Hashira:**
  - o `plan` de texto livre vira referência a uma versão de plano do Kanri;
  - os entitlements ganham `resource_limits` e `usage_blocked` por produto, publicados em `hashira.tenant.v1`.
- **Kanri:** ganha catálogo de planos, contratos, `usage_records`, conciliação e emissão de licença.
- **Kura:**
  - acrescenta o total de controle ao `kura.daily_close.completed.v1`;
  - conta ledgers na transação de criação, se o plano limitar.
- **ADR-0003:** ganha `KUMI-0016 usage_limit_reached` (403) e `KUMI-0017 license_expired` (403).
- **KUM-103 (`kumi-license`):** ganha o formato da seção 6.
- **Deploy do SaaS:** recebe arquivo de licença.
- **Valkey:** passa a ser dependência dos produtos **no SaaS** (adaptador do rate limit). No BYOC continua opcional.

## Conflitos

| Com | Ponto | Como fica |
|---|---|---|
| `00-contexto.md` | "Plano inclui o produto" no emissor | Segue o `02`: no registro do tenant. O emissor não conhece planos. |
| `00-contexto.md` | "Rate limit em memória" | Memória é adaptador. O padrão do SaaS é Valkey (N6). |
| `00-contexto.md` | "Corte de cota por evento" | Mantido. O canal é o registro do tenant, não a lista de revogação (`03` D2). |
| `02` | "Hashira mede" a cota (tabela de donos) | **Conflito pequeno:** quem mede é o Kanri (ADR-0027). O Hashira só publica `usage_blocked`. Os dois são módulos do Kiban, então o ajuste é de texto no `02`. |
| `02` | "Dividir o plano pelo número de réplicas" como saída para a memória | Rejeitado como padrão (seção 3). Só funciona com número fixo de réplicas. |
| `02` | Código de erro da cota "a definir no 04" | `KUMI-0016 usage_limit_reached`, 403 |
| `02` | Licença "(BYOC)" na tabela de donos | Licença em todos os cenários (N7) |
| `03` D9 | Token sem taxa e sem cota | De acordo. O `rl` no token foi considerado e rejeitado (D2). |
| `03` D3 / D9 | Recurso contável com limite duro no banco do produto | De acordo. Virou o tipo "recurso contável" da seção 4. |
| `01` | "Sem rate limit exato por tenant na entrada; depende do 04" | Exato no produto com Valkey. A borda não muda. |
| ADR-0014 (Proposto) | Rate limit no Torii | Já substituído pelo `01`. O código do limiter migra para a lib. |
| ADR-0027 (Aceito) | "Licença: não se aplica" no SaaS | Licença também no SaaS (N7) |
| ADR-0027 (Aceito) | "Valkey só Torii e Mamori" | Valkey também nos produtos, no SaaS |
| ADR-0027 (Aceito) | Comportamento no vencimento | Mantido. Detalhado: códigos, horário, sem carência separada. |

## Nota de processo

O brief pedia `/pstack:arena` para comparar os desenhos e `/pstack:interrogate` para atacar o vencedor. As duas skills só rodam quando o usuário as chama (`disable-model-invocation`), então esta sessão não as executou. A comparação ("Desenhos comparados") e o ataque ("Ataque ao vencedor") foram feitos à mão. Para rodar as skills, o usuário chama `/pstack:arena` e `/pstack:interrogate` sobre este arquivo.

## Fontes

- Stripe: [rate limits](https://docs.stripe.com/rate-limits), [usage-based billing](https://docs.stripe.com/billing/subscriptions/usage-based/how-it-works).
- Modern Treasury: [rate limits](https://docs.moderntreasury.com/reference/rate-limits).
- Unit: [using the API](https://www.unit.co/docs/api/using-the-api/).
- Formance: [operator setup](https://docs-git-main-formance.vercel.app/deploy/self-hosted/installation/operator-setup).
- Lerian: `~/Downloads/Lerian - Estudo dos Produtos/07 - Plataforma`, seções License Manager, Rate limits e Streaming Hub.

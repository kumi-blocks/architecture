# 09: O plano de controle (o papel do antigo Hashira)

- **Status:** Aceito em 2026-12-17 (escolhas em "Escolhas do usuário")
- **Data:** 2026-12-17
- **Base:** `00` a `07` desta pasta (aceitos) e ADR-0027 (catálogo, Kiban, Kanri)
- **Revê:** ADR-0010, ADR-0012, ADR-0021 (a saga), ADR-0027 (seções 2 e 10), ADR-0029 (seção 3)
- **Vizinho:** `08-eventos-e-streaming.md`, escrito ao mesmo tempo (lido antes de fechar; ver "Alinhamento com o `08`")
- **Ajustado por:** `39` (rotas de licença, `kind` do tenant, `tenants.json` conferido contra a licença), `40` (app não escreve contrato nem plano) e `41` (extensões no registro).
- **Emenda (2026-12-22, ADR 42):** `kagi:tenants:write` virou `kagi:tenants:apply` (o Kanri aplica o estado) e `kagi:domains:release` (um operador libera um domínio). O texto abaixo usa o nome antigo.
- **Emenda (2026-12-24, ADR 44):** `closed` deixa de ser final até a ordem de apagar os dados: dois operadores podem reabrir. O tombstone só sai depois de todos os serviços confirmarem a remoção, e não só pelo prazo. A exportação durante os 90 dias ainda não existe.

## Contexto

O Hashira antigo (`services/platform-hashira`) não foi migrado para a `kumi-blocks`. Ele foi desenhado para um mundo que os ADRs `01` a `07` mudaram:

| O Hashira antigo supunha | O que vale agora |
|---|---|
| Schema por tenant em cada produto, criado por uma saga de provisionamento (`hashira.provisioning.v1`, ADR-0012) | Coluna `tid` com RLS no SaaS (`07`). O produto não cria nada por tenant. |
| O Torii lê os entitlements por HTTP (`GET /v1/tenants/{id}/entitlements`) | O Torii saiu (`05` item 1). Quem recusa é o produto, pelo registro do tenant em memória (`02`). |
| O produto resolve o tenant por HTTP, com cache, TTL de 60 s, breaker e uma credencial própria para falar com o Hashira (`kumi-tenancy/go/hashira`) | O registro precisa de **prontidão** (todos os tenants carregados antes de atender) e de **revalidação periódica** (`02`, `03` D2) |
| `plan` em texto livre, rate limit no Hashira, nenhum catálogo | Plano é versão imutável no catálogo do Kanri. O Kanri mede e decide o bloqueio (`04`). |
| Modos `shared`, `dedicated`, `cell` e `single` no tenant e no produto | Um formato de token só (`05` item 2), sem modo no produto. Isolamento físico = instalação dedicada, o mesmo artefato do BYOC (`07`). |
| O Kagi entra na saga por Kafka (ADR-0021) | O ADR-0029 diz que o plano de controle cria a organização no IdP pelo Kagi |

Falta decidir: o que o plano de controle faz, se Hashira e Kanri continuam separados, quem é dono de cada dado entre o plano de controle e o Kagi, como o estado do tenant chega aos produtos, como fica cada cenário, quem chama a API e o que fazer com o código antigo.

### O que o mercado faz

| Quem | Como o plano de controle fala com o plano de dados | Plano de controle fora do ar | Fonte |
|---|---|---|---|
| **Lerian** (Tenant Manager) | O produto consulta o Tenant Manager e guarda por tenant com TTL (`MULTI_TENANT_CACHE_TTL_SEC`, 120 s), com breaker. Eventos de ciclo de vida do tenant vão por Redis. | Tenant fora do cache: 503 `TENANT_MANAGER_UNAVAILABLE` ou 504. O `/readyz` do Matcher fica 503 até o Tenant Manager responder uma vez. | `02 - Tracer/Tracer - 1 Conceitos e Arquitetura.md` (Multi-tenancy); `02 - Tracer/Tracer - 2 Referencia da API.md` (Erros de capacidade e autenticação); `04 - Matcher/Matcher - 1 Conceitos e Arquitetura.md` (Tenancy; Saúde e desligamento); `07 - Plataforma/Plataforma - 1 Conceitos e Arquitetura.md` (Modo multi-tenant) |
| **Lerian** (BYOC) | Não há Tenant Manager. `MULTI_TENANT_ENABLED=false` em todo serviço, com organização e tenant padrão por variável. | — | `07 - Plataforma/Plataforma - 1 …` (Multi-tenancy: "O BYOC é single-tenant"; Modo multi-tenant); `04 - Matcher/…` (`DEFAULT_TENANT_ID`) |
| **Lerian** (identidade) | Cada tenant é uma organização no IdP (Caradhras). O estudo não documenta quem cria a organização quando nasce um tenant. | — | `07 - Plataforma/Plataforma - 1 …` (Configurar a resolução do tenant) |
| **Lerian** (Console) | Interface única, com página para ligar e desligar produtos do tenant, lendo e gravando pelo Access Manager | — | `07 - Plataforma/Plataforma - 1 …` (O que é o Lerian Console?; Produtos) |
| **Formance Cloud** | O Membership (organizações, usuários, stacks) é o plano de controle. Um agente na região disca para o Membership por gRPC e aplica o estado desejado como CRDs (`Stack`, um CR por módulo), que o Operator reconcilia. Módulos ligados por `fctl stack modules enable`. | Não documentado. Como os stacks são CRDs reconciliados no cluster, devem seguir rodando (inferência nossa). | [arquitetura](https://docs.formance.com/manage/architecture), [control plane self-hosted](https://docs.formance.com/deploy/self-hosted/installation/control-plane), [agent gRPC](https://pkg.go.dev/github.com/formancehq/stack/components/agent/internal/grpc@v0.6.0), [operator](https://github.com/formancehq/operator), [cloud](https://docs.formance.com/deploy/cloud/overview) |
| **Formance** (licença) | `LICENCE_TOKEN` amarrado ao cluster, entregue pelo comercial | Validação em tempo de execução não documentada | [operator setup](https://docs.formance.com/deploy/self-hosted/installation/operator-setup) |
| **Envoy xDS** | Snapshot inteiro (SotW) ou delta, com versão, ACK/NACK e heartbeat | O Envoy segue com a última configuração aceita | [xDS protocol](https://www.envoyproxy.io/docs/envoy/latest/api-docs/xds_protocol) |
| **Kubernetes** | list + watch a partir do `resourceVersion`; um 410 força novo list | O informer segue com o último estado | [API concepts](https://kubernetes.io/docs/reference/using-api/api-concepts/) |
| **AWS SaaS** | Plano de controle global (onboarding, identidade, tenants), separado do plano de aplicação, onde roda a carga | — | [control plane vs. application plane](https://docs.aws.amazon.com/whitepapers/latest/saas-architecture-fundamentals/control-plane-vs.-application-plane.html) |

Três lições:

1. **Último estado bom.** Envoy, Kubernetes e (pela inferência) a Formance seguem com o último estado quando o plano de controle cai. A Lerian é o contraexemplo: tenant fora do cache vira 503, e a réplica não fica pronta sem o Tenant Manager. É exatamente o acoplamento que queremos evitar.
2. **Snapshot + delta + resync.** O padrão maduro é carregar o estado inteiro, aplicar mudanças e ter um jeito barato de detectar divergência e recarregar (o 410 do Kubernetes, o SotW do xDS).
3. **No BYOC de um cliente só não há plano de controle.** A Lerian desliga o multi-tenant por variável, o que é um segundo modo no produto. Queremos o mesmo resultado sem o modo.

## Decisão

### 1. Hashira e Kanri viram um módulo só: o Kanri

O antigo Hashira (tenants) e o Kanri (catálogo, contratos, medição, licença) viram **um módulo, o Kanri**: um serviço, um banco, uma API, dentro do produto de plataforma Kiban (ADR-0027 seção 10). O nome Hashira sai de uso.

**Por quê:**

- O ADR-0027 (seção 10, grupo A) já registrava que o KUM-53 "é o mesmo domínio do Hashira". Os dois respondem à mesma pergunta: qual cliente é e o que ele pode usar.
- Sem o Torii e sem a saga, sobra pouco do Hashira: o cadastro, o ciclo de vida, a sincronia com o Kagi e a publicação do registro. Tudo isso depende do contrato, que é do Kanri.
- Separados, o Kanri decidiria `usage_blocked` e mandaria ao Hashira só para publicar (`04`). Isso seria um salto e uma fila a mais para um campo.
- Um banco só deixa a mudança de contrato e a nova versão do registro na mesma transação, com o outbox.

**Fronteiras internas** (pacotes, não serviços), seguindo o layout Go do ADR-0004:

| Contexto | Dono de |
|---|---|
| `tenants` | cadastro, ciclo de vida, sincronia com o Kagi, publicação do registro |
| `commercial` | catálogo de planos (versões imutáveis), contratos, entitlements resolvidos |
| `metering` | `usage_records`, conciliação com o total de controle, decisão de `usage_blocked` |
| `licensing` | emissão e renovação dos arquivos de licença |

**Deployments** (mesma imagem, `RUN_MODE`, como o Kura):

- `api`: a API `/v1`;
- `worker`: relay do outbox, reconciliador do Kagi, batimento do registro;
- `metering`: consome os tópicos de negócio dos produtos. Fica separado porque o volume é o dos produtos, e um atraso na medição não pode atrasar uma suspensão.

O Kanri **nunca está no caminho da requisição** de um produto (`02`, `04`).

### 2. Ciclo de vida do tenant

```
provisioning ──► active ◄──► suspended
                   │             │
                   └────► closed ◄┘
```

| Estado | Entra quando | Produto | Kagi |
|---|---|---|---|
| `provisioning` | `POST /v1/tenants` | 401 `KUMI-0013` | organização criada, desativada |
| `active` | o Kagi confirmou a organização | atende | organização ativa |
| `suspended` | operação (`payment`, `fraud`, `request`) | 401 `KUMI-0013` | organização desativada (`05` item 10) |
| `closed` | encerramento do contrato | 401 `KUMI-0013` | organização desativada, apps apagados |

- `closed` é final. O registro mantém o tenant como `closed` até os dados serem apagados (LGPD, por `tid`, `07`), **90 dias** depois do encerramento, com exportação disponível ao cliente nesse prazo (U4). Depois disso o Kanri publica a remoção (tombstone) e o tenant some do registro. **Situação (2026-12-24):** o tombstone existe, mas nenhum produto apaga os dados do tenant ainda. Como apagar fica para um ADR próprio.
- `usage_blocked` **não** é estado do tenant. É por produto, dentro de `active` (`04`).
- Com o RLS (`07`), um tenant novo não exige nada nos produtos. A saga do ADR-0012 sai. O único passo externo da criação é a organização no Kagi.
- Instalação dedicada e célula não são estados nem modos. A dedicada é o artefato do BYOC (`07`). Célula fica fora da v1; se vier, entra como campo aditivo do registro.

### 3. Relação com o Kagi

**Quem é dono de cada dado:**

| Dado | Dono (fonte da verdade) | Quem tem cópia |
|---|---|---|
| `tid`, nome, estado do tenant | Kanri | Kagi (`kagi_registry.tenants`), produtos (registro) |
| Plano, contrato, produtos contratados, `rate`, `resource_limits`, `usage_blocked` | Kanri | produtos (registro). O Kagi recebe só a lista de produtos. |
| Organização no Casdoor e o `DisableSignin` dela | Kagi, **derivado** do estado do Kanri | — |
| Usuários, apps M2M, escopos de cada app, IdPs federados, MFA | Kagi | — |
| Chaves de assinatura, revogação de credencial | Kagi (`03`) | produtos (JWKS, lista de revogação) |
| Licença | Kanri (emite) | produto (verifica, `04`) |

O `tid` do token e o id do tenant no Kanri são a mesma chave (ADR-0029).

**Como o Kanri fala com o Kagi: pela `/v1`, por estado desejado e reconciliação.**

- Um endpoint novo no Kagi, idempotente: `PUT /v1/tenants/{tenant_id}` com `{status, products[], version}`.
  - Cria a organização (e o app do console) se não existir.
  - Ativa ou desativa a organização conforme `status`.
  - Guarda `products[]`: o Kagi só oferece e só concede escopos desses produtos, e tira dos apps os escopos de um produto que saiu do contrato (`03`, ameaça 2). Isso é higiene de credencial, não a checagem: quem recusa a requisição é o produto.
  - Ignora `version` menor ou igual à que já aplicou.
  - Escopo `kagi:tenants:write`, que só o app M2M do Kanri (no tenant de plataforma) tem.
- No Kanri, cada tenant tem `identity_desired_version` e `identity_applied_version`. O `worker` chama o Kagi até as duas baterem, com recuo exponencial. Uma diferença por mais de 5 min dispara alerta.
- O primeiro admin do tenant é uma pessoa criada pelo onboarding, depois da ativação (ADR 29). É ela quem cria os apps do tenant; a plataforma não cria app em outro tenant.

**Por que a `/v1`, e não a saga por Kafka do ADR-0021:**

- Com o RLS, a saga teria um participante só: o Kagi. Uma saga de um passo é uma chamada idempotente com retentativa.
- O operador vê o erro do Kagi na hora, na resposta ou no estado do tenant.
- O Kagi perde dois consumidores Kafka (`kagi-provisioner` e `kagi-tenants`), o que deixa o Kagi do BYOC mais simples.
- O ADR-0029 já pedia "o Hashira cria a organização pelo Kagi".

**Kagi fora do ar não atrasa a suspensão.** A mudança de estado é gravada no Kanri e publicada no registro na mesma transação. Os produtos recusam em segundos, e o Kagi só alcança depois (sem tokens novos). O contrário também vale, e é o que limita o pior caso (seção 4.5).

**Trava de emergência (break-glass).** Se o Kanri estiver fora e for preciso parar um tenant (fraude), a operação usa o Kagi: `POST /v1/tenants/{id}/lock` desativa a organização e publica `kagi.access.revoked.v1` com a chave `(tid)` (`03` D2). Os tokens em uso caem em segundos e não saem tokens novos. O reconciliador do Kanri nunca reativa uma organização travada. Destravar é explícito, e quando o Kanri volta a operação registra a suspensão nele.

### 4. Como os produtos recebem o estado do tenant

#### 4.1 Escolha: um tópico compactado com o estado inteiro de cada tenant

O registro do tenant (`02`) é alimentado por **um tópico Kafka compactado, de uma partição, com o estado completo de cada tenant, chaveado pelo `tid`**. O próprio tópico é o snapshot: ler do começo ao fim dá o estado de todos os tenants, e continuar lendo dá as mudanças.

É o list + watch do Kubernetes, com o Kafka no lugar do servidor de API:

- o "list" é ler o tópico do offset 0 até o fim;
- o "watch" é continuar consumindo;
- o "resync" é ler de novo do offset 0.

**Por que não o HTTP do Hashira antigo (consulta por tenant com TTL) nem um snapshot por HTTP:**

- A prontidão dependeria do Kanri. Com o Kanri fora, nenhuma réplica de produto nova ficaria pronta: nem escala, nem deploy, nem reinício. É o defeito da Lerian. O Kafka já é dependência de prontidão do produto, pelo watcher de revogação (`03` D2), então o tópico não acrescenta nenhuma.
- Todo produto precisaria de uma credencial M2M para chamar o Kanri (hoje é `hashira.NewClientCredentials`). Com o tópico, essa credencial some.
- Haveria dois canais para o mesmo dado (HTTP e evento), cada um com sua forma de falhar.

#### 4.2 Contrato do evento

- **Tópico:** `kanri.tenant.v1` (substitui `hashira.tenant.v1`).
  - `cleanup.policy=compact`, **1 partição**, replicação 3 e `min.insync.replicas=2`;
  - `min.compaction.lag.ms` de 1 h e `delete.retention.ms` de 7 dias, para que um consumidor lento ainda veja uma remoção.
  - Uma partição dá ordem total, o que a verificação da seção 4.4 exige. O volume é pequeno (milhares de tenants, poucas mudanças por dia).
- **Chave:** a do `08` (`<tid>:<aggregate_id>`), que aqui é o `tid` dos dois lados, então um valor por tenant. Valor nulo (tombstone) = tenant removido depois da limpeza dos dados.
- **Envelope:** o do `08` seção 2: CloudEvents 1.0 em modo binário, saindo do outbox do Kanri. `source` = `/kumi/kanri`; `subject`, `tenantid` = `tid`; `aggregatetype` = `tenant`; `aggregateversion` = `version`; `dataschema` = `urn:kumi:schema:kanri:<tipo>`; `actorid`/`actortype` = o operador ou `system`. Classe **fato de controle**, visibilidade interna (nunca sai pelo Nagare).
- **Tipos** (`<produtor>.<agregado>.<fato>.v1`, `08` seção 3): `kanri.tenant.created.v1`, `.activated.v1`, `.suspended.v1`, `.reactivated.v1`, `.entitlements_updated.v1`, `.usage_updated.v1`, `.closed.v1` e `.republished.v1`. Todos com o mesmo corpo. O tipo é só informativo (log, auditoria); **o consumidor decide sempre pelo estado do corpo**, nunca pelo tipo.
- **Corpo:** o estado inteiro, nunca só a diferença (event-carried state transfer, o mesmo princípio do payload do `08`):

```json
{
  "tenant_id": "5d1c…",
  "version": 42,
  "status": "active",
  "status_reason": null,
  "products": {
    "kura": {
      "rate": { "rps": 50, "burst": 100 },
      "resource_limits": { "ledgers": 5 },
      "usage_blocked": false
    },
    "nagare": {
      "rate": null,
      "resource_limits": {},
      "usage_blocked": false
    }
  },
  "plan": { "id": "growth", "version": 3 },
  "updated_at": "2026-12-17T12:00:00Z"
}
```

| Campo | Regra |
|---|---|
| `version` | Sobe a cada mudança do tenant. O consumidor ignora versão menor ou igual à que tem. Isso deduplica a entrega ao menos uma vez e as republicações. |
| `status` | `provisioning`, `active`, `suspended` ou `closed`. Só `active` atende. |
| `products` | Chave = nome do produto, o mesmo da rota, do escopo e do evento (`kura`: `/kura/v1`, `kura:*`, `kura.*`; decisão do usuário em 2026-12-17, que substitui o `ledger` do `05` item 3 e do `08` E1). Produto fora do mapa = não contratado (403 `KUMI-0003`). Os incluídos (o `nagare`, webhooks, ADR-0027 C1) entram sozinhos quando há qualquer produto contratado. |
| `rate` | Nulo = sem rate limit por plano (só a proteção de capacidade, `04` seção 3) |
| `plan` | Só informativo. O produto nunca decide por ele. |
| Fora do corpo | Nome do tenant, preço, contrato e dados pessoais. O produto não precisa deles. |

Versão como no `08`: campo novo opcional mantém o tipo; mudança incompatível abre os tipos `.v2`, publicados junto com os `.v1` por 90 dias.

- **Batimento:** a cada 30 s, o `worker` publica no mesmo tópico, com a chave fixa `_checkpoint`, `type` = `kanri.registry.checkpointed.v1` e `tenantid` = o tenant de plataforma (o `08` exige `tenantid` em todo evento):

```json
{ "published_at": "2026-12-17T12:00:30Z", "tenants": 1234, "digest": "9f2c4a1b0e7d3c55" }
```

  - `digest` = XOR de `sha256(tid ‖ version)` (os 8 primeiros bytes) de todos os tenants presentes, de modo que o produto possa calcular o mesmo valor aos poucos, aplicando e desfazendo o XOR a cada mudança.

#### 4.3 Snapshot inicial e prontidão

1. Ao subir, a réplica lê o offset final da partição e consome do offset 0 até ele. Não há grupo de consumidores nem offset salvo: cada réplica lê o tópico inteiro, como o watcher de revogação.
2. A réplica fica pronta quando chega a esse offset. Não espera batimento: com o Kanri fora, ela precisa ficar pronta com o que o tópico tem.
3. Kafka inacessível na partida: a réplica não fica pronta. É o mesmo comportamento do watcher de revogação (`03` D2), e não é dependência nova.
4. Custo: 10 mil tenants com ~400 bytes cada são ~4 MB, lidos em menos de 1 s.

#### 4.4 Revalidação periódica

A cada batimento, a réplica compara o `tenants` e o `digest` com os do próprio mapa. Como a partição é única, quando a réplica lê o batimento ela já aplicou tudo o que veio antes, então os valores têm de bater exatamente.

- **Bate:** nada a fazer, e o relógio de frescor (4.5) zera.
- **Não bate:** a réplica relê o tópico do offset 0 para um mapa novo e troca o mapa de uma vez. Se ainda não bater, a falta está no tópico, não na réplica: ela segue com o que leu, mede `kumi_tenancy_digest_mismatch` e dispara alerta.
- **Do lado do Kanri:** o `worker` lê o próprio tópico e compara com o banco a cada 10 min. Republica (`kanri.tenant.republished.v1`, mesma `version`) todo tenant ausente ou com versão diferente. Isso cura até a perda do tópico (Kafka recriado), sem passo manual. A operação também pode pedir `POST /v1/registry/republish`.

Isso cumpre o que o `02` e o `03` exigem (um evento perdido não deixa um tenant suspenso operando sem prazo) sem uma segunda fonte por HTTP. O prazo é de 30 s quando a falta é na réplica e de 10 min quando é no tópico, e as duas faltas disparam alerta.

#### 4.5 Plano de controle fora do ar: o limite

**Regra: o produto nunca fecha por falta do plano de controle. Ele segue com o último estado e fica pronto, e o limite é de alerta, não de corte.**

| Sem batimento há | O que acontece |
|---|---|
| até 90 s (3 batimentos) | normal |
| mais de 90 s | `kumi_tenancy_feed_age_seconds` acima do limiar: alerta de aviso. O `/readyz` informa `tenancy: stale`, sem ficar não pronto. |
| mais de 5 min (o TTL do token) | alerta crítico (página): a garantia "uma decisão nova vale em segundos" está quebrada |
| qualquer tempo | tenant conhecido: decide pelo último estado. Tenant desconhecido: 401 `KUMI-0013`. Não há 503 por falta do Kanri. |

**Por que não há corte depois de N horas:**

- Com o Kanri fora, ninguém decide nada novo: nenhuma suspensão, nenhum bloqueio de uso. O último estado é o estado verdadeiro no momento da queda.
- Cortar depois de N horas derrubaria **todos** os tenants por uma falha nossa, inclusive o caminho do dinheiro. É o incidente que o `04` e o ADR-0027 recusam para a licença.
- O caso perigoso é outro: o Kanri de pé, mas a publicação parada (Kafka ou relay com problema). Uma suspensão gravada não chega. Esse caso tem três defesas:
  - o alerta;
  - o reconciliador do Kagi, que fala por HTTP e não depende do Kafka, desativa a organização. Sem tokens novos, o tenant para no máximo em `TTL + folga` (5 min + 30 s, `03` D1);
  - a trava de emergência (seção 3) derruba os tokens em uso em segundos.

**O limite, então:** decisão nova vale em segundos no caso normal e em até 5 min e 30 s com a publicação parada. Com o Kanri fora, nada novo é decidido, e o último estado vale sem prazo, com alerta a partir de 90 s.

Tenant novo criado com a publicação parada: o produto ainda não o conhece e responde 401 até o registro chegar. Como a organização no Kagi só é ativada depois de o Kanri gravar `active`, a janela é a do atraso da publicação, e o cliente repete.

#### 4.6 Uma porta e dois adaptadores no produto

A `kumi-tenancy` tem um registro (`Lookup(tid)`, em memória) e uma porta de alimentação com dois adaptadores, escolhidos por configuração como a `kumi-keys` e o `IRateLimiter`:

| Adaptador | Fonte | "Snapshot" | "Mudança" | "Revalidação" | Frescor |
|---|---|---|---|---|---|
| `kafka` | `kanri.tenant.v1` | ler do offset 0 ao fim | consumir | `digest` do batimento | tempo desde o último batimento |
| `file` | um arquivo JSON montado (Secret ou ConfigMap) | ler o arquivo | — | reler a cada 60 s (o Secret montado se atualiza sem reinício) | tempo desde a última leitura boa |

- O arquivo é **uma lista de registros no mesmo formato do corpo do evento**. O mesmo parser, a mesma validação e o mesmo mapa. A única diferença é de onde os bytes vêm.
- Não há `mode` (`shared` ou `single`): o `tid` vem sempre do token (`05` item 2), e o arquivo do BYOC só tem um tenant.
- A ordem por requisição continua a do `02`: verificação do token, escopo, registro do tenant (401 `KUMI-0013`, 403 `KUMI-0003`, 403 `KUMI-0016`), rate limit.

### 5. Os três cenários

| | SaaS multi-tenant | BYOC com 2+ produtos | BYOC só com o Kura |
|---|---|---|---|
| Plano de controle | Kanri, na nossa nuvem | **Nenhum** no cluster do cliente. O contrato fica no nosso Kanri, que gera os arquivos. | **Nenhum** |
| Registro no produto | adaptador `kafka` | adaptador `file`, um tenant | adaptador `file`, um tenant |
| De onde vem o tenant | `POST /v1/tenants` | arquivo gerado pelo Kanri junto com a licença | igual |
| Organização no Kagi | o Kanri cria pela `/v1` | o Kagi do cliente sobe com a organização do mesmo `tid` (`TENANCY_TENANT_ID`, `06`) | igual |
| Suspensão | Kanri → registro + Kagi | não existe. O contrato e a licença regem (`04`). | igual |
| Licença | arquivo do Kanri, renovado pelo CD (`04` N7) | arquivo | arquivo |
| Peças a mais | — | um arquivo de tenant | um arquivo de tenant |

**Pacote de instalação do BYOC.** O Kanri gera, para cada contrato BYOC, o `license.json` assinado (`04`) e o `tenants.json` com um registro. O chart monta os dois e passa o mesmo `tid` ao Kagi. O `tenants.json` não precisa de assinatura: o produto só sobe se estiver na licença, e a licença é assinada. Adulterar o `tenants.json` só mexe no que a licença já permite.

**Muda o ADR-0027:** o Kiban no BYOC com 2+ produtos passa a ser só o console (Mado). O Kanri não vai para o cliente. Gerir o ciclo de vida de um tenant só dentro da casa do cliente não tem uso, e seriam mais um banco, um serviço e uma credencial para ele operar.

**Se aparecer um BYOC com vários tenants** (por exemplo, um cliente que revende), o mesmo Kanri sobe no cluster dele e os produtos trocam o adaptador para `kafka`. O produto não muda. Fica fora da v1.

**Instalação dedicada na nossa nuvem** (`07`): é um BYOC operado por nós. Segue a coluna do BYOC, com o `tenants.json` e a licença entregues pelo nosso CD. A suspensão é uma troca do arquivo, e o produto aplica em até 60 s.

### 6. A API do plano de controle

**Quem chama:**

- o **console** (Mado), pelo BFF (`05` item 8), em duas áreas: a da operação da Kumi e a do cliente;
- a **operação** por automação (scripts, CD) com um app M2M do tenant de plataforma.

**Quem não chama:** os produtos (leem o tópico) e o Kagi (é chamado, não chama).

**Regras:**

- Os escopos `kanri:*` de operação só valem com `tid` = tenant de plataforma. Um token de cliente com esse escopo é recusado.
- Todo humano com escopo de escrita da operação precisa de MFA comprovado (`acr`/`amr`, como o `05` item 7 pede para escopos de dinheiro).
- Toda escrita exige `Idempotency-Key` e grava auditoria (quem, quando, motivo).
- Um token de plataforma nunca é aceito em rota de dados de tenant dos produtos (`03`).

| Operação | Escopo | Quem |
|---|---|---|
| `POST /v1/tenants` (nome, versão de plano, exceções) | `kanri:tenants:write` | operação |
| `GET /v1/tenants`, `GET /v1/tenants/{id}` | `kanri:tenants:read` | operação |
| `POST /v1/tenants/{id}/suspend` (`reason` obrigatório), `/reactivate` | `kanri:tenants:lifecycle` | um operador, com MFA (U5) |
| `POST /v1/tenants/{id}/close` | `kanri:tenants:close` | dois operadores, cada um com MFA: o primeiro pede, o segundo aprova (U5) |
| `PUT /v1/tenants/{id}/contract` (versão de plano e exceções) | `kanri:contracts:write` | operação |
| `GET /v1/plans`, `POST /v1/plans/{id}/versions` | `kanri:plans:read`, `kanri:plans:write` | operação |
| `GET /v1/tenants/{id}/usage` | `kanri:usage:read` | operação |
| `POST /v1/licenses`, `GET /v1/licenses/{id}` (inclui o `tenants.json` do BYOC) | `kanri:licenses:issue`, `kanri:licenses:read` | operação, CD |
| `POST /v1/registry/republish` | `kanri:registry:admin` | operação |
| `GET /v1/tenant` (o do próprio `tid`: estado, produtos, plano) | `kanri:self:read` | cliente, pelo console |
| `GET /v1/tenant/usage` | `kanri:self:read` | cliente, pelo console |

- O cliente **não escreve** na v1: mudar de plano é pelo comercial (U2).
- Ciclo de vida por ação (`/suspend`, `/reactivate`, `/close`) e não por `PUT status`, para exigir o motivo e dar escopos diferentes a suspender e a encerrar.
- Sai do contrato antigo: `GET /v1/tenants/{id}/placements/{block}`, `GET` e `PUT /v1/tenants/{id}/entitlements` e `POST /v1/tenants/{id}/provisioning/retry`.

### 7. O que fazer com o código do Hashira antigo

**Reescrever no monorepo (`kumi-blocks/kiban/`), copiando à mão as peças que servem. Não migrar o repositório.**

| Peça (`services/platform-hashira`) | Destino |
|---|---|
| Idempotência (`command/idempotency.go`, `adapters/postgres/idempotency.go`) | copiar |
| Outbox e eventos (`adapters/postgres/events.go`), migrações (`platform/migrate`), `httpkit` (erros, corpo, validação) | copiar, já alinhados às libs atuais |
| Domínio do tenant (`domain/tenant.go`, `entitlements.go`): versão, validação, estado | reescrever: sai `Mode` e `Placements`, entram `provisioning`/`closed` e os produtos com limites |
| Saga (`command/provisioning.go`, `domain/provisioning.go`, `adapters/postgres/provisioning.go`, `contract/provisioning.go`, `eventsapi/provisioning_replies.go`, `detached_steps_gauge.go`): cerca de 1.000 linhas | descartar |
| Placements e modos (`domain/placement.go`, `query/get_tenant_placement.go`), rotas de entitlements | descartar |
| `adapters/memory/store.go` (dublê de teste) | descartar. Os testes usam Postgres por Testcontainers. |
| Contrato OpenAPI `hashira-tenants.v1.yaml` | reescrever como `kanri.v1.yaml`, com o corpo do evento em `webhooks:` (ADR-0009) |
| `kumi-hashira-client` (lib) | apagar |
| `services/platform-hashira` e o chart `kumi-helm/charts/platform-hashira` | arquivar quando o Kanri novo existir |

Das ~4.300 linhas escritas à mão (sem o cliente gerado), cerca de um quarto é saga e placement. O resto segue padrões que as libs já mudaram (perfil `external`, `kid` por tenant, schema por tenant). Copiar peça por peça custa menos que migrar e depois limpar.

## Alternativas comparadas

As skills `/pstack:arena` e `/pstack:interrogate` não estavam disponíveis para esta sessão (só o usuário pode chamá-las, como registrado no `04`). A comparação e o ataque foram feitos à mão.

### Como o estado chega ao produto

| Desenho | Prontidão sem o Kanri | Credencial no produto | Canais | Divergência detectada | Só Kura leve | Veredito |
|---|---|---|---|---|---|---|
| **R1. HTTP por tenant com TTL** (Hashira antigo, Lerian) | Não: tenant fora do cache vira 503 | Sim | HTTP + evento | só no TTL | resolver estático à parte | Rejeitado |
| **R2. Snapshot por HTTP + eventos delta + revalidação por HTTP** | Não: o snapshot exige o Kanri | Sim | HTTP + evento | sim | adaptador de arquivo | Rejeitado: dois canais e o Kanri na prontidão |
| **R3. Só polling do snapshot por HTTP** (30 s) | Não | Sim | HTTP | sim | adaptador de arquivo | Rejeitado: o Kanri na prontidão, e o `05` item 4 pede corte "em segundos" |
| **R4. Tópico compactado com o estado inteiro + batimento com digest** | **Sim** (só o Kafka, que já é exigido) | **Não** | **evento** | sim, a cada 30 s | adaptador de arquivo | **Escolhido** |
| **R5. Estado no token** | — | — | — | — | — | Rejeitado pelo `02` e pelo `03` D9 |

### Hashira e Kanri

| Desenho | Veredito |
|---|---|
| **K1. Um módulo (Kanri), contextos internos, deployments por `RUN_MODE`** | **Escolhido** |
| K2. Dois módulos no mesmo binário (Kiban A1), com o Kanri publicando `usage_blocked` para o Hashira | Rejeitado: um salto a mais para um campo, e dois donos do mesmo registro |
| K3. Dois serviços | Rejeitado: o ADR-0027 já juntou a plataforma num artefato |

### Kanri e Kagi

| Desenho | Veredito |
|---|---|
| **I1. `/v1` do Kagi, estado desejado e reconciliação** | **Escolhido** |
| I2. Saga por Kafka (ADR-0021) | Rejeitado: um participante só depois do `07`, e dois consumidores a mais no Kagi |
| I3. O Kagi consome `kanri.tenant.v1` como mais um consumidor | Rejeitado: o Kanri não sabe quando a organização ficou pronta para ativar o tenant, e uma falha no Kagi some do estado do tenant |

## Ataque ao vencedor

1. **"Toda réplica de todo produto lê o tópico inteiro."** São MB, não GB, e uma vez na partida. O watcher de revogação já faz o mesmo.
2. **"Uma partição é um gargalo."** São poucas mudanças por dia e um batimento a cada 30 s. Uma partição aguenta milhares de mensagens por segundo. A ordem total é o que deixa o digest exato.
3. **"A compactação apaga o histórico."** O histórico é auditoria e fica no banco do Kanri. O tópico só guarda o estado atual, e é isso que se quer dele.
4. **"O digest com XOR colide."** Para uma colisão esconder uma divergência, a diferença teria de dar XOR zero em 64 bits. A chance é desprezível, e a conferência do Kanri contra o banco (a cada 10 min) é independente do digest.
5. **"O Kafka vira dependência do caminho de controle e da prontidão."** Já era, pelo `03` D2 e pelo outbox. O Kanri não vira.
6. **"Kafka fora com o Kanri de pé: suspensão não chega."** O reconciliador do Kagi usa HTTP e corta os tokens novos. O pior caso é `TTL + folga`. A trava de emergência derruba os tokens em uso.
7. **"O produto nunca fecha: um tenant suspenso pode operar enquanto o Kafka estiver fora."** No máximo 5 min e 30 s, pela razão acima. Fechar por falta de frescor derrubaria todos os tenants para proteger contra um.
8. **"O arquivo do BYOC é um segundo modo."** É um adaptador da mesma porta, com o mesmo formato e o mesmo código depois da leitura, como `kumi-keys` local e KMS. O produto não tem `if byoc`.
9. **"Chamar o Kagi por HTTP acopla a criação de tenant à disponibilidade do Kagi."** Só a ativação espera o Kagi. Suspender e mudar o contrato valem no produto sem ele, e o reconciliador alcança depois.
10. **"Juntar Hashira e Kanri põe a medição, que é pesada, junto do cadastro, que é crítico."** Ficam no mesmo binário, mas em deployments diferentes (`metering` separado). Um atraso na medição não atrasa a publicação do registro.
11. **"Tenant criado e token emitido antes de o produto ver o registro."** A organização só é ativada depois de o Kanri gravar `active`, e a publicação leva segundos. Na janela, 401, e o cliente repete. Aceito.

**Ponto fraco que fica:** o tópico compactado precisa ser criado com a configuração certa (compactado, uma partição, sem retenção por tempo). Um tópico criado errado (`delete` com 7 dias) apaga tenants que não mudam há uma semana. Defesas: o produto confere a configuração do tópico na partida e recusa subir se estiver errada; a conferência do Kanri republica o que faltar.

## Alinhamento com o `08`

O `08-eventos-e-streaming.md` (Proposto) foi lido antes de fechar este documento. Os dois concordam no essencial: o estado do tenant vai num tópico compactado, chaveado pelo `tid`, com o estado completo em cada evento, consumido por difusão (toda réplica lê do início e só fica pronta ao alcançar o fim, `08` seções 5 e 6). Este documento adotou do `08` o envelope, os atributos (`source`, `dataschema`, `aggregateversion`, `actor*`), a forma dos tipos e a regra de versão.

| Ponto | `08` | Este documento | Como fica |
|---|---|---|---|
| Produtor e nome do tópico | `hashira.tenant.v1` | `kanri.tenant.v1` (Hashira e Kanri viram um módulo) | U1 aceita. O `08` troca o nome. |
| Partições do tópico de estado do tenant | 3, como todo tópico de controle | **1** | Exceção: a ordem total é o que deixa o digest do batimento exato (4.4). O volume não pede mais. O AsyncAPI do Kanri declara a partição única. |
| Revalidação | "o Hashira continua como revalidação" (por HTTP, conflito com o `02`) | digest no batimento, sem HTTP | Fica o digest. O produto não chama o plano de controle. |
| Batimento no tópico | não existe | `kanri.registry.checkpointed.v1`, chave `_checkpoint`, `tenantid` = tenant de plataforma | O `08` acrescenta o tipo ao catálogo de fatos de controle. |
| Classe "comando e resposta" (`hashira.provisioning.*`) | mantida | a saga sai (seção 2) | A classe fica no `08` para uso futuro, sem nenhum tópico hoje. O consumidor de provisionamento da `kumi-tenancy` sai. |
| Kagi como consumidor de grupo dos eventos de tenant | listado | sai: o Kanri chama a `/v1` do Kagi (seção 3) | O `08` tira o grupo `kagi-tenants`. |
| Kanri como consumidor dos tópicos de domínio | grupo `kanri-metering` | o mesmo, num deployment próprio (`metering`) | De acordo |
| Nome dos produtos | `ledger` (E1 a) | `kura` em rota, escopo, evento e no mapa `products` | Decidido pelo usuário: o nome do produto (`kura.*`, `/kura/v1`, `kura:*`). O `08` troca o E1. |

## O que muda

### Libs (`kumi-tenancy` e vizinhas)

- `tenancy.Tenant` ganha `Status` e, para o próprio produto, `Rate`, `ResourceLimits` e `UsageBlocked`. Saem `Resources` (`Schema`, `Database`, `TopicPrefix`, `Bucket`) quando o produto migrar para o RLS (`07`).
- Novo registro em memória (`Lookup`) com a porta de alimentação e os adaptadores `kafka` (`kanri.tenant.v1`: leitura do offset 0, prontidão, batimento, digest, releitura) e `file` (mesmo formato, releitura a cada 60 s). Métricas `kumi_tenancy_feed_age_seconds`, `kumi_tenancy_digest_mismatch` e `kumi_tenancy_tenants`. Verificação da configuração do tópico na partida.
- Saem o pacote `hashira` (resolver HTTP, breaker, `TokenSource`, watcher), o pacote `provisioning` (saga), o `StaticResolver` com `TENANCY_TENANTS`/`TENANCY_MODE`, e a lib `kumi-hashira-client`.
- `kumi-core`: confirma `KUMI-0013`, `KUMI-0003` e `KUMI-0016`; `KUMI-0015` (Hashira indisponível) deixa de ser usado.
- Um conjunto de casos de conformidade (`conformance/tenant-registry.yaml`) com os registros de exemplo, as versões fora de ordem, o tombstone e os digests esperados, para um futuro produto Java seguir o mesmo contrato.

### Kagi

- Novo `PUT /v1/tenants/{tenant_id}` (estado desejado, idempotente por `version`) e `POST /v1/tenants/{id}/lock` e `/unlock` (trava de emergência), com o escopo `kagi:tenants:write` e `kagi:tenants:lock`.
- `kagi_registry.tenants` guarda `products[]` e `locked`. O catálogo de escopos oferecido e concedido se limita aos produtos do tenant. Um produto que sai do contrato tira seus escopos dos apps.
- Saem os consumidores `kagi-provisioner` (`hashira.provisioning.v1`) e `kagi-tenants` (`hashira.tenant.v1`) (`identity/eventsapi/provisioning.go` e `tenant_lifecycle.go`), o `KAGI_PROVISIONING_ENABLED` e a fonte `hashira` do registro. O e2e do `06` (passos 1 e 6) passa a usar a `/v1`.

### Produtos (Kura, Nagare e os próximos)

- Trocam o `buildResolver`/`layeredResolver`/`addTenantWatcher` pelo registro novo, com `TENANCY_FEED=kafka|file`. O `/readyz` passa a esperar a carga do registro.
- Perdem a credencial M2M para falar com o Hashira e o pacote `provision` (a saga), quando o RLS do `07` entrar.
- Aplicam `usage_blocked` (403 `KUMI-0016`) e `resource_limits` do registro (`04`). **Situação (2026-12-24):** nenhum produto aplica `resource_limits` ainda, e nada põe `usage_blocked` em `true`.
- O Nagare usa o produto `nagare` do registro.

### Kanri (novo, `kumi-blocks/kiban/`)

- Contextos `tenants`, `commercial`, `metering` e `licensing`. Deployments `api`, `worker` e `metering`.
- Outbox para `kanri.tenant.v1`, batimento, conferência do próprio tópico e republicação.
- Reconciliador do Kagi.
- Geração do pacote do BYOC (`license.json` e `tenants.json`).

### ADRs

- **ADR-0012 e ADR-0021:** a saga e o Kagi como bloco da saga saem. Ficam como histórico.
- **ADR-0010:** o Hashira como plano de controle passa a ser o Kanri. Saem os modos de tenancy.
- **ADR-0027:** seção 2 (linhas Hashira e Kanri viram uma linha); seção 10 (o Kiban é o Kanri e o Mado; sem o Torii); BYOC com 2+ produtos sem o Kanri; "Hashira (placements)" sai do "usa se existir" do Kura e do Nagare.
- **ADR-0029, seção 3:** "Hashira" passa a ser "Kanri". A regra (o plano de controle cria a organização pelo Kagi) fica.
- **`02`, `03` e `04`:** onde se lê `hashira.tenant.v1` e "Hashira publica", leia `kanri.tenant.v1` e "Kanri publica". A "revalidação com o Hashira a cada TTL" (`02`, `03` D2) passa a ser o digest do batimento a cada 30 s, sem HTTP.
- **`06`:** a tabela "Operação pela `/v1`" troca o provisionamento por Kafka pelo `PUT /v1/tenants/{id}`.

## Escolhas do usuário

Aprovadas em 2026-12-17, todas com a recomendação:

- **U1. Nome:** o módulo se chama **Kanri**, e o nome Hashira se aposenta.
- **U2. Console do cliente na v1:** só leitura (estado, produtos, plano e uso). A troca de plano é feita pelo comercial.
- **U3. BYOC (com 2+ produtos ou só com o Kura):** sem plano de controle no cliente. O tenant vem do `tenants.json` gerado junto com a licença, e o Kiban no BYOC é só o console (muda o ADR-0027).
- **U4. Prazo entre `closed` e a remoção dos dados:** 90 dias.
- **U5. Quem suspende e quem encerra:** suspender exige um operador com MFA e motivo; encerrar exige dois operadores com MFA.
- **Nomes dos produtos:** rota, escopo e evento usam o nome do produto (`/kura/v1`, `kura:*`, `kura.*`), não `ledger`. Isso muda o `05` item 3, o `01` e a escolha E1 do `08`.

## Consequências

- O produto deixa de chamar o plano de controle por HTTP e perde uma credencial. O Kanri sai da prontidão dos produtos.
- Uma réplica nova sobe com o Kanri fora. Uma suspensão vale em segundos e, com a publicação parada, em até 5 min e 30 s.
- O produto é igual nos três cenários. Muda o adaptador de alimentação (`kafka` ou `file`), não o código.
- O BYOC não ganha nenhum serviço novo: um arquivo a mais, gerado junto com a licença.
- O Kagi perde os consumidores Kafka de tenant e ganha dois endpoints na `/v1`.
- Um serviço de plataforma a menos que o desenho antigo (Hashira, Torii e Kanri viram Kanri).
- Fica a exigência operacional de criar o tópico compactado certo, conferida pelo produto na partida.

## Fontes

- Lerian: `~/Downloads/Lerian - Estudo dos Produtos/`
  - `07 - Plataforma/Plataforma - 1 Conceitos e Arquitetura.md`: Multi-tenancy; Modo multi-tenant; O que é o Lerian Console?; Produtos; Configurar a resolução do tenant; Variáveis de ambiente do Access Manager; License Manager; Lifecycle Management.
  - `07 - Plataforma/Plataforma - 2 Referencia.md`: Emitir uma credencial de serviço.
  - `02 - Tracer/Tracer - 1 Conceitos e Arquitetura.md` (Multi-tenancy) e `Tracer - 2 Referencia da API.md` (Erros de capacidade e autenticação).
  - `04 - Matcher/Matcher - 1 Conceitos e Arquitetura.md`: Tenancy; Resolução de tenant; Saúde e desligamento.
  - `01 - Midaz/Midaz - 2 Referencia da API.md`: Recusas de autenticação e de tenant.
  - O estudo não documenta a API, os estados nem os eventos do Tenant Manager; o que está acima vem das docs dos produtos que dependem dele.
- Formance: [arquitetura](https://docs.formance.com/manage/architecture), [control plane self-hosted](https://docs.formance.com/deploy/self-hosted/installation/control-plane), [cloud](https://docs.formance.com/deploy/cloud/overview), [conceitos](https://docs.formance.com/getting-started/concepts), [operator](https://github.com/formancehq/operator), [agent gRPC](https://pkg.go.dev/github.com/formancehq/stack/components/agent/internal/grpc@v0.6.0), [operator setup e licença](https://docs.formance.com/deploy/self-hosted/installation/operator-setup). Não há documentação pública de medição nem do comportamento com o plano de controle fora.
- Padrões: [Envoy xDS](https://www.envoyproxy.io/docs/envoy/latest/api-docs/xds_protocol), [Kubernetes API concepts](https://kubernetes.io/docs/reference/using-api/api-concepts/), [AWS SaaS: control plane vs. application plane](https://docs.aws.amazon.com/whitepapers/latest/saas-architecture-fundamentals/control-plane-vs.-application-plane.html).
- Código: `services/platform-hashira` (contrato `api/openapi/hashira-tenants.v1.yaml`, domínio em `internal/tenants/domain`), `kumi-blocks/libs/kumi-tenancy/go` (`hashira/`, `tenancy/`, `provisioning/`), `kumi-blocks/kura/internal/platform/bootstrap/tenancy.go`, `kumi-blocks/kagi/kagi/identity` (`httpapi/routes.go`, `eventsapi/`).

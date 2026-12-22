# 25: Correções achadas no Kiroku: revogação, ator de app, produto contratado e rota

- **Status:** Aceito em 2026-12-17 (KUM-130)
- **Data:** 2026-12-17
- **Base:** ADRs 03, 08, 13, 15, 16, 21 e 23; achados da implementação do Kiroku (KUM-128).
- **Ajusta:** `03` (nome dos eventos de revogação e rotação), `08` seção 8 (o que acontece com a assinatura quando o produto sai do contrato), `16` (o `sub` do token de app), `23` seção 11 (papéis que leem a trilha).
- **Ajustado por (propostos):** `41` (o Nagare só ingere para quem o tem ligado).

## Contexto

A implementação do Kiroku achou cinco defeitos que já existiam antes dele:

1. O Kagi grava `kagi.access.revoked` e `kagi.key.rotated` no outbox. O relay da `kumi-events` exige `<produto>.<agregado>.<fato>.v<major>` (ADR 08 seção 3) e recusa os dois, que ficam presos no outbox. Suspender um tenant, desativar um usuário ou um app e resetar o MFA não derrubam o token antes dos 5 minutos dele, e a rotação de chave não avisa os produtos (ADR 03 itens 6 e 7).
2. No token de app (client credentials), o Kagi põe `sub = admin/<tenant>-<app>`, herdado do Casdoor, e `client_id` com o identificador do app. A `kumi-auth`, o Kanri, o Kiroku e o próprio Kagi classificam o ator como `app` só quando o `sub` é vazio ou igual ao `client_id` (ADR 23 seção 3). Todo app aparece como pessoa na trilha.
3. O Nagare deixa qualquer tenant com `nagare` assinar `kura.*` e `kiroku.*`, contratados ou não. O ADR 08 seção 8 já dizia "assinar exige o módulo", mas nada aplicava.
4. Os registros de acesso do Kagi saem sem `route`: a `RoutePolicy` do Kagi é montada com `NewRoutePolicy`, que não guarda o `operationId`.
5. O papel `tenant-admin` não tem escopo do Kiroku. O usuário decidiu que o admin do tenant lê a trilha.

### Por que os testes não pegaram o item 1

- Os dois lados estavam de acordo entre si e errados em relação ao meio. Os watchers da `kumi-auth` aceitavam o nome sem versão, e o teste de integração deles produz um evento falso direto no Redpanda, sem passar pelo relay.
- O e2e do Kagi sobe o binário com Postgres e Redpanda e já lia o fato de auditoria do Kafka, mas nunca leu `kagi.access.v1` nem `kagi.key.v1`.
- O teste de rotação do e2e verificava os tokens com um `RemoteKeySet` que busca o JWKS de novo ao ver um `kid` desconhecido. A chave nova era aceita mesmo sem evento, então a falta do evento não aparecia.

## Decisões

### 1. Nome dos eventos de revogação e rotação

- Os tipos passam a ser `kagi.access.revoked.v1` (tópico `kagi.access.v1`) e `kagi.key.rotated.v1` (tópico `kagi.key.v1`). Payload, chave e tópico não mudam.
- O Kagi não declara mais os próprios nomes: usa as constantes `revocation.EventType`, `revocation.DefaultTopic`, `rotation.EventType` e `rotation.DefaultTopic` da `kumi-auth`. Um lado não muda sem o outro.
- Os watchers reconhecem o tipo pela família (`cloudevent.ParseType` e `Family()`), em qualquer major, e **não aceitam mais o nome sem versão**: o relay nunca o publica, e aceitá-lo foi o que escondeu o defeito.
- A varredura dos outros repositórios (Kura, Kanri, Nagare, Kiroku, Kagi) não achou outro tipo fora do padrão.

**Como a lacuna fecha:**

- teste unitário na `kumi-auth`: `cloudevent.ValidateNames("/kagi", tipo)` passa para os dois tipos, e o nome sem versão é recusado;
- teste unitário no Kagi: toda mensagem que o adaptador grava no outbox passa por `cloudevent.ValidateNames` com o source do Kagi;
- e2e do Kagi, pelo caminho real: o binário grava no outbox, o relay publica no Redpanda, um produto com os watchers da `kumi-auth` recebe. A revogação (suspensão do tenant) faz o produto recusar um token emitido antes dela. A rotação faz o produto aceitar o token da chave nova com um `RemoteKeySet` que **não** busca o JWKS sozinho, então só o evento explica o aceite.

**Opções comparadas:** (a) aceitar nomes sem versão no relay; (b) corrigir o nome no Kagi e manter a tolerância nos watchers; (c) corrigir o nome e tirar a tolerância. A (a) abre exceção no padrão do ADR 08 para um caso só. A (b) corrige, mas deixa a mesma porta para o próximo erro. Fica a (c).

### 2. Ator de app: o `sub` do token de app é o `client_id`

**Opções:**

| Opção | O que muda | Contra |
|---|---|---|
| A. O Kagi emite `sub = client_id` no token de app | só o emissor | quem guardou o `sub` antigo de um app precisa mudar (não há cliente em produção) |
| B. Claim nova (`kumi_actor: app`) lida pela `kumi-auth` | emissor e todos os leitores | mais um claim, e o `sub` continua sem sentido para quem lê o token fora da `kumi-auth` |
| C. A `kumi-auth` reconhece o formato `admin/<...>` | só os leitores | amarra os produtos a um detalhe interno do Casdoor |

**Decisão: A.** O RFC 9068 (seção 2.2) diz que, num grant sem dono do recurso, como client credentials, o `sub` identifica o cliente. É também o que o Casdoor já faz no registro dinâmico de cliente. A regra da `kumi-auth` (ADR 23 seção 3) fica como está, e com ela o Kanri, o Kiroku e o Kagi: o defeito estava no emissor, não nos leitores.

- O pacote `kumi/` do fork escreve `sub = client_id` quando o token é de um app (usuário do tipo `application`). Token de pessoa não muda.
- A revogação por app continua pela chave `(tid, client_id)` (ADR 03), que agora é também a do `sub`.
- O registro do token no banco do Casdoor (`token.user`) não muda; a busca do token pelo access token não usa o `sub`.

**Ataque:** um usuário cujo `sub` coincidisse com o `client_id` de um app viraria `app`. Não acontece: o `sub` de pessoa é um UUID do Casdoor e o `client_id` de app tem o formato `<tenant>.<app>`.

### 3. Assinar exige o produto contratado

O ADR 08 seção 8 já decide que só se assina um tipo de um produto contratado e que o tenant que perde o produto para de receber na ingestão. Este ADR decide o resto:

- **O produto de um tipo** é o primeiro segmento (`kura.transaction.created.v1` → `kura`). Os tipos do próprio Nagare (`nagare.*`) são sempre permitidos: quem assina já contratou o `nagare`.
- **Quem diz o contrato** é o registro de tenants (ADR 13 e 21), em memória, o mesmo que já admite o tenant na API. Nada de chamada ao Kanri.
- **Criar ou mudar os filtros:** cada filtro precisa casar com pelo menos um tipo de produto contratado. Um filtro que casa com tipo do catálogo, mas só de produto não contratado, responde `403 KUMI-0003 module_not_contracted`, o mesmo código do gate do produto. Filtro que não casa com tipo nenhum continua `422 NAGARE-0002`.
- **Listar tipos** (`GET /nagare/v1/event-types`) mostra só os tipos dos produtos contratados.
- **Ingestão:** um evento de produto que o tenant não contrata não é gravado nem entregue (descartado com log). Tenant que o registro não conhece ainda é erro: o evento vai para o retry e é lido de novo, para que o atraso do registro não perca evento.

**Quando o tenant deixa de contratar um produto que já tem assinatura:**

| Opção | Efeito |
|---|---|
| a. Apagar a assinatura | perde URL, segredo e histórico; recontratar obriga a refazer tudo |
| b. Desativar (`disabled`) | some também a entrega dos outros produtos da mesma assinatura (`kura.*` e `kiroku.*` juntos) |
| c. Manter a assinatura como está e só parar de receber os tipos do produto | nada a migrar; recontratar volta a entregar |

**Decisão: c.** A assinatura não muda de estado nem de filtros. A ingestão deixa de gravar os eventos do produto, então eles não chegam por webhook nem pela API de eventos. O que já estava gravado continua até a retenção de 30 dias (foi produzido sob o contrato) e pode ser lido, reenviado ou recuperado. Ao recontratar, volta a receber do ponto em que o registro mudou; o período sem contrato não é recuperável, porque nunca foi gravado. Uma mudança de filtros feita depois passa pela regra de criar ou mudar: um filtro só de produto sem contrato é recusado.

**Ataque:** um tenant com `kura` contratado assina `kura.*`, deixa de contratar e espera receber de graça. Não recebe: o corte é na ingestão, não no cadastro.

### 4. `route` nos registros de acesso do Kagi

A `kumi-auth` ganha `RoutePolicy.WithOperations(map[padrão]operationId)`, para uma política montada fora do OpenAPI. O Kagi passa o `operationId` de cada operação do documento gerado. Um teste do Kagi exige `operationId` em toda rota da política, menos o catch-all `/v1/`.

### 5. `tenant-admin` lê a trilha

**Opções:**

| Opção | Escopos do `tenant-admin` |
|---|---|
| a. Só leitura | `kiroku:audit:read` |
| b. Leitura e verificação | `kiroku:audit:read`, `kiroku:audit:verify` |
| c. Tudo | b mais `kiroku:exports:write` e `kiroku:settings:write` |

**Decisão: b.** Verificar é ler: confere a cadeia e lê checkpoints assinados, sem mudar nada nem tirar dado do sistema. A exportação tira uma cópia em massa da trilha, com IP e nome de quem agiu; a configuração decide o que entra na trilha e por quanto tempo, e um admin não deve poder diminuir a auditoria de si mesmo por padrão. Os dois ficam fora de todo perfil e são dados escopo a escopo a quem precisar. O papel `auditor` continua, com `kiroku:audit:read` e `kiroku:audit:verify`, para quem lê a trilha sem administrar identidades.

**Ataque:** o `tenant-admin` tem `kagi:users:write` e pode dar `kiroku:exports:write` a outro usuário. É verdade, e fica registrado na trilha (`user.access_updated`); o perfil é o padrão de menor privilégio, não uma barreira contra o próprio admin. Os usuários que já têm o perfil recebem os escopos novos na reconciliação de perfis da subida do Kagi.

## O que muda no contrato de eventos

| Antes | Depois | Quem consome |
|---|---|---|
| `kagi.access.revoked` (nunca publicado) | `kagi.access.revoked.v1` em `kagi.access.v1` | watcher de revogação da `kumi-auth` em todo produto |
| `kagi.key.rotated` (nunca publicado) | `kagi.key.rotated.v1` em `kagi.key.v1` | watcher de rotação da `kumi-auth` em todo produto e no Kagi |
| `ce_actortype: user`, `ce_actorid: admin/<tenant>-<app>` em fato causado por app | `ce_actortype: app`, `ce_actorid: <client_id>` | Kiroku, Nagare (entrega), quem lê `actorid` |
| acesso do Kagi sem `route` | `route` = `operationId` | Kiroku (ação `kagi.<operationId>`) |

Os watchers não aceitam mais o nome sem versão. Como ele nunca chegou ao Kafka, nenhum consumidor perde evento.

## Consequências

- **libs:** `kumi-auth` com os watchers pela família do tipo, `EventType` com `.v1` e `RoutePolicy.WithOperations`.
- **Kagi:** nomes da `kumi-auth` no outbox; `sub = client_id` no token de app; `operationId` na política; `tenant-admin` com leitura e verificação do Kiroku; e2e do outbox ao produto.
- **Nagare:** regra do produto contratado na criação, na mudança, na listagem de tipos e na ingestão.
- **Kiroku, Kanri, Kura:** nenhuma mudança de código; o ator certo chega pelo token.
- **Ambiente de dev:** o Kagi do ambiente precisa da versão nova para a revogação funcionar; tokens de app emitidos antes da troca expiram em 5 minutos.

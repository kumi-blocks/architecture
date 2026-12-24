# 41: Nagare e Kiroku são extensões que o cliente liga e desliga

- **Status:** Aceito em 2026-12-22
- **Data:** 2026-12-22
- **Base:** ADR 08, 09, 13, 15, 18, 21, 23, 25, 32, 39 (licença) e 40 (MFA recente)
- **Ajusta:** `04` e `09` (produtos vendidos sozinhos), `13` (registro de tenants), `23` (tabela "no SaaS sempre ligado" e a remoção do `audit_log` do Kagi), `25` seção 3 (o que o Nagare ingere), `32` (página de produtos sem liga/desliga)
- **Ajustado por:** `42` seção 3 (a regra da seção 7, de que só o app do Kanri aplica o estado de um tenant, vira declaração do escopo)
- **Emenda (2026-12-24, ADR 44):** os atos da remoção dos dados de um tenant ficam só na trilha da plataforma, ao contrário da seção 7. A partir da ordem de apagar, nenhum evento do tenant é aceito, nem os fatos do Kanri da seção 6 nem os casos de dúvida da seção 3.

## Contexto

O pedido do dono: Nagare e Kiroku não são produtos. São extensões que o cliente habilita ou desabilita, e uma extensão desligada não pode dar trabalho à nossa infraestrutura para aquele tenant.

Hoje, no código:

| Onde | O que acontece |
|---|---|
| Kanri | `IncludedProducts` soma Nagare e Kiroku a `products` em todo contrato (`commercial/domain/plan.go`). Não há como desligar |
| Nagare, ingestão | Um grupo lê todos os tópicos públicos. Só descarta o evento se o produto de **origem** não está no contrato; não pergunta se o tenant tem Nagare. Grava o evento mesmo sem assinatura (`ingest_event.go`) |
| Nagare, loops | Dispatch e relay de 1 s por tenant: cerca de 2 consultas por segundo com o tenant parado |
| Kiroku, ingestão | Não consulta o registro. Cada fato custa inbox, trava da cadeia, hash e inserção |
| Kiroku, loops | Relay de 500 ms e export de 5 s por tenant: cerca de 2,2 consultas por segundo |
| Kura, Nagare | Mandam leituras e negações para a trilha sem saber se o tenant tem Kiroku |
| Kanri, auditoria | O que um operador faz num tenant fica **só** na trilha Kiroku daquele tenant. O tenant da plataforma não está no registro, então a trilha dele é gravada, mas ninguém consegue ler |

## Decisão

### 1. Modelo

- **Produto:** o que se vende. Hoje, `kura`.
- **Extensão:** `nagare` e `kiroku`. Vem com qualquer produto; o plano só define limites; o cliente liga e desliga.
- **Plataforma:** `kagi`, `kanri`, `mado`. Não aparecem em contrato.

`IncludedProducts` acaba. Uma extensão em `products` de um plano é erro 400. O plano e o registro ganham um bloco `extensions`, com os limites; o registro leva também os períodos:

```json
"products":   {"kura": {}},
"extensions": {"nagare": {"resource_limits": {}, "windows": [{"from": "2027-01-02T10:00:00Z", "to": "2027-02-01T09:00:00Z"}]},
               "kiroku": {"windows": [{"from": "2027-01-02T10:00:00Z"}]}}
```

`windows` são os períodos em que a extensão esteve ligada: num instante `t`, ela está ligada se alguma janela tem `from ≤ t < to`. **Não basta olhar se a última está aberta:** nos 2 minutos da seção 3, `to` e `from` estão no futuro, e isso cortaria antes da hora. Os loops reavaliam a cada volta do supervisor, porque nenhum evento chega no instante da virada. Janelas fechadas há mais de 30 dias saem, menos a última (os tópicos retêm 7). `"always_on": true` no lugar de `windows` vale onde não há chave (seções 7 e 8). O registro leva também o `kind` do tenant (ADR 39); ausente vale `saas`. O `Gate`, que hoje só olha `products`, passa a ler `extensions`. O dono desse estado é o Kanri, separado do contrato: trocar de plano não mexe na chave do cliente.

- **Kagi** recebe no mesmo campo `products` os produtos e as extensões **disponíveis**, não as ligadas. A rota dele não muda. Ligar ou desligar não altera profiles nem escopos.
- **Mado:** o menu mostra o que está instalado e ligado, mais a trilha enquanto houver dado nela. Contrato e plano passam a listar só produtos; as extensões ganham página própria.
- **Padrão de um tenant novo no SaaS:** todas as extensões desligadas (`"windows": []`). Quem liga é o cliente, e só o que vai usar. Os tenants que já existem não mudam, e onde não há chave (seções 7 e 8) continua `always_on`.
  - **O preço:** até o cliente ligar o Kiroku, o que as pessoas e os apps dele fazem não entra na trilha, e esse período não se recupera. Isso inclui o primeiro login e a criação da equipe. Continuam entrando os fatos do Kanri e os atos de operador (seção 6), e o `audit_log` do Kagi guarda as mudanças de acesso. O console avisa na visão geral e na página de extensões.
- **Catálogo:** `GET /kanri/v1/catalog` (escopo `kanri:plans:read`, só da plataforma) lista os produtos que se vendem e as extensões, pelo nome. É a mesma lista que o Kanri usa para aceitar uma versão de plano, e o editor de planos do Mado monta as opções com ela: um produto novo aparece sem mudar o console. Os nomes de limites e medidores continuam texto livre, porque nenhum produto declara os seus.

### 2. Quem liga e desliga

`PUT /kanri/v1/tenant/extensions/{name}` `{"enabled": false, "reason": "..."}`, escopo novo `kanri:extensions:write`, do admin do cliente, com MFA recente (ADR 40) e recusado para apps. O operador da Kumi **vê** o estado e não muda: senão a Kumi poderia desligar a auditoria de um cliente.

Pedir o estado que já vale (ou que já está marcado para valer) responde 200 sem mudar nada. Religar dentro dos 2 minutos abre outra janela depois da que vai fechar; não cancela o fechamento, porque um consumidor pode já tê-lo aplicado. Tenant fora de `active`, `byoc` ou `platform`: 409.

### 3. A regra do instante

- **Ligar e desligar valem dali a 2 minutos**, e a resposta traz `effective_at`. A mudança leva cerca de 1 s para sair do Kanri; valendo na hora, um consumidor ainda aceitaria eventos do intervalo. O registro é dado como velho após 90 s sem heartbeat (`TENANCY_FEED_STALE_AFTER`); com 2 minutos, todo consumidor em dia já conhece a mudança. Para isso ser verdade, duas correções: a idade do registro passa a contar do `published_at` do heartbeat (hoje conta da hora em que o consumidor o leu, e um consumidor atrasado parece em dia), e o Kanri não manda heartbeat enquanto houver tenant com versão por publicar, mesmo com o evento em quarentena.
- Um evento é aceito se o `ce_time` dele cai numa janela. O resultado não depende de atraso, reentrega ou replay (no tópico de retry, a decisão usa o tipo do evento, não o tópico): o que veio antes de desligar é processado, o que veio no intervalo não é.
- O **Nagare** exige também que a extensão esteja ligada agora: com os webhooks parados, gravar o evento devido não serviria para nada. O Kiroku registra o devido.
- **Na dúvida, aceita.** Tenant desconhecido, registro velho ou registro no formato antigo (sem o bloco `extensions`) segue o caminho de hoje. O erro custa trabalho, não perda.
- **A ingestão espera a primeira carga do registro.** Hoje não espera: a cada reinício, todo tenant seria "desconhecido", e os eventos do intervalo entrariam.

### 4. O que "desligada" para

| Peça | Mudança |
|---|---|
| Consumidores | A `kumi-events` ganha `Admit`, que decide pelo tópico e pelos cabeçalhos (`ce_tenantid`, `ce_time`, ator operador) **antes** de span, parse, retry e deduplicação. Recusado: só avança o offset |
| Loops por tenant | O supervisor não abre os loops rápidos. Uma passada por hora cuida do que já existe: outbox, retenção, checkpoint, arquivo, export (gerar e expirar), entregas pendentes para `dead`, troca de chave |
| Acessos (`kumi.access.v1`) | Kura e Nagare têm o registro e param de emitir para o tenant sem Kiroku. Kagi e Kanri não têm; o Kiroku descarta os deles na chegada |
| API | `403` com código novo, "extensão desligada". No Kiroku, leitura, verificação e export continuam abertos; um export pode levar até uma hora |

Um tenant desligado sai de cerca de 2 consultas por segundo por serviço para algumas consultas **por hora**, e nenhum evento novo dele vira transação, com a exceção da seção 6.

**O que sobra, dito com clareza:** os tópicos são compartilhados. O Kura publica sempre, porque a projeção dele lê os mesmos tópicos. Cada consumidor ainda busca a mensagem e lê os cabeçalhos antes de descartar: rede e uma consulta em memória. **Não vale remover:** um tópico por tenant multiplica partições, e filtrar no produtor faria o Kura conhecer as extensões. Uma métrica de descartados por extensão mostra se um dia isso pesar.

### 5. Dados guardados e volta

- **Nagare:** os webhooks param no `effective_at`. Entregas pendentes terminam como `dead`, com o motivo. Assinaturas e segredos ficam; eventos e entregas vencem nos 30 dias de sempre. Ao religar, as assinaturas voltam; o que venceu ou morreu não é reenviado sozinho.
- **Kiroku:** nada é apagado antes da hora. Retenção, arquivo e object lock seguem a configuração.
- **O intervalo é permanente.** Não há captura retroativa, e a tela avisa antes de desligar.
- A cadeia de hash não quebra: `seq` é dado na inserção, e os fatos de desligar e ligar marcam o intervalo.
- **Armadilha a corrigir:** o último estado conhecido de cada recurso (`target_state`) envelhece com o Kiroku desligado, e o primeiro fato depois da volta atribuiria a uma pessoa tudo o que mudou no intervalo. Um estado anterior à janela em que cai o **evento** (não à janela atual, senão um replay daria outro resultado) conta como ausente, e o fato vira `baseline`, como já existe.

### 6. O Kiroku pode ser desligado?

**Sim, pelo cliente, como pedido.** A trilha é dele. Mas essa chave pode esconder um ato, então:

1. Só uma pessoa do cliente, com MFA recente, motivo e aviso de que o período não se recupera.
2. **Exceção ao "nenhum processamento":** com o Kiroku desligado, continuam entrando os fatos do Kanri e os atos de operador da Kumi naquele tenant. São poucos por mês. Hoje o fato do Kagi não diz que o ator é um operador: ele passa a preencher `operator`, e a `auditfact` leva isso num cabeçalho próprio, fora do prefixo `ce_`, que o relay descarta. Sem isso o cliente deixaria de ver o que a Kumi fez com ele, e a própria desativação não ficaria registrada.
3. O ledger não muda: os lançamentos do Kura são imutáveis por conta própria.
4. O `audit_log` do Kagi **não** é removido, ao contrário do que o ADR 23 previa. Com o Kiroku desligado, é o único registro de mudanças de acesso.

**Onboarding (2026-12-22):** a plataforma só cria, reemite e cancela pessoas num tenant até alguém entrar nele, por senha ou por SSO; depois o Kagi responde 409 (`KAGI-0047`, ADR 29). O onboarding e a desativação ficam nas duas trilhas, a do cliente e a da Kumi.

**Dever legal:** clientes regulados podem ter obrigação de manter trilha. Não verificamos o texto de nenhuma norma; isso é para o jurídico.

### 7. A trilha da própria Kumi

Não pode depender da chave de um cliente. O Kanri passa a gravar cada ato de operador em **duas** trilhas, a do tenant e a da plataforma, na mesma transação. O onboarding do Kagi já grava nas duas, mas em transações separadas; passa a usar uma. O tenant da plataforma entra no registro (`kind: platform`), sem produtos e com o Kiroku `always_on`, e a área da plataforma do Mado passa a alcançar o Kiroku, o que a torna legível, com checkpoint, arquivo e retenção. É a trilha da Kumi sobre os atos da Kumi: não abre dado de cliente. A conta de um cliente BYOC no nosso ambiente (`kind: byoc`, ADR 39) funciona igual. Os quatro supervisores do Kura e o do Nagare, que hoje abrem loop para todo tenant do registro, pulam esses dois tipos.

No Kagi, o convite do primeiro admin e a liberação de um domínio também gravam nas duas trilhas, na mesma transação. O estado que o Kanri aplica por `PUT /v1/tenants/{id}` fica só na trilha do tenant, porque o Kanri já gravou o ato do operador nas duas. Só o app do Kanri (`<tenant da plataforma>.kanri`) chama essa rota: o escopo dela, `kagi:tenants:apply`, só aceita `service:kanri` (ADR 42). O Kagi recusa com 403 uma pessoa ou outro app, e a recusa fica no registro de acesso da plataforma. Numa instalação sem o Kanri, a rota recusa todos.

### 8. BYOC

**Instalado é ligado.** A chave é instalar ou não o serviço, com custo zero, e quem decide é o cliente. O `tenants.json` traz as extensões com `always_on` e não traz `kind` (ADR 39 seção 6), e a rota de ligar e desligar recusa um tenant `byoc`: uma chave no nosso Kanri só chegaria lá com um arquivo novo, horas depois. Sem Kiroku, `AUDIT_ACCESS_READS=off`, como hoje. O Mado local mostra as extensões instaladas, só para leitura.

## Rejeitado

| Alternativa | Por quê |
|---|---|
| Tirar do contrato para desligar | Mistura venda com preferência do cliente |
| Só esconder no console | O processamento continua |
| Guardar só o estado atual e a data da última mudança | Um atraso ou replay perde eventos devidos ou aceita eventos do intervalo |
| Pausar e recuperar depois | Só adia a demanda |
| Apagar os dados ao desligar | Perda irreversível por um clique |
| Kiroku ligado por padrão em tenant novo | Era o desenho inicial. O dono preferiu que nada rode para um cliente sem ele pedir |

## Consequências

- Quebra: registro de tenants, `tenants.json`, API de planos e contrato. Aceitável: não há cliente em produção.
- **Ordem:** consumidores (Kiroku, Nagare, Kura, Mado) antes do Kanri. Um Nagare antigo com o registro novo responderia "não contratado" a todos. Os novos aceitam o formato antigo até o Kanri trocar.
- **Migração:** o registro ignora uma versão igual à que já tem, então a migração do Kanri sobe a `version` de cada tenant vivo e os publica de novo. Nos tenants que já existem, as duas extensões começam ligadas desde a criação, para nada parar sem pedido. A conferência de 10 minutos do Kanri passa a comparar o tópico com `version`, não com `published_version`.
- READMEs do Kanri, Kura e Nagare e páginas do `kumi-api-docs` precisam trocar "produto" por "extensão".

## Como verificar

- Passado o `effective_at` e consumido o atraso, eventos do Kura para o tenant não geram nenhuma escrita no Nagare nem no Kiroku (contar transações).
- Desligar o Kiroku com consumidor atrasado: os eventos anteriores entram, os posteriores não. Repetir com replay.
- Registro parado, ou consumidor atrasado na leitura dele: nada se perde.
- Reiniciar o Nagare e o Kiroku com eventos do intervalo no tópico: nenhum entra.
- Dentro dos 2 minutos, nas duas direções, API, loops e ingestão seguem o estado anterior.
- A verificação da cadeia passa através de um intervalo, e o primeiro fato depois dele é `baseline`.
- Suspender um tenant com Kiroku desligado aparece nas duas trilhas, e a da plataforma é legível pela API do Kiroku.
- Kiroku desligado: um acesso negado no Kura não gera mensagem em `kumi.access.v1`.

## Decisões do dono (2026-12-22)

1. O cliente **pode** desligar o Kiroku, com as travas da seção 6. **Nota:** a conferência do jurídico para clientes regulados continua pendente. Se ela exigir, entra uma marca de "obrigatória" no contrato, que não está neste desenho.
2. Os fatos do Kanri e os atos de operador **continuam entrando** com o Kiroku desligado.
3. Todas as extensões **desligadas** por padrão em tenant novo do SaaS: o cliente habilita o que usa. Substitui a decisão anterior, do mesmo dia, que deixava o Kiroku ligado.

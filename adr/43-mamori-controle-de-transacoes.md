# 43: Mamori, controle de transações: regras, limites e revisão

- **Status:** Aceito em 2026-12-23. Fases 1, 2 e 5 (simulação) implementadas
- **Data:** 2026-12-22. Revisado em 2026-12-24, antes da fase 3 (seções 5 e 7, e a ordem da fase 3), de novo na entrega 3.4 (seções 3 e 7, e o que passa para a 3.5 e a 3.6), e antes da 3.5 (seção 5: o `observe`, a fila, o prazo no `COMMIT`; seção 7: ligar exige política)
- **Base:** ADR 02, 03, 04, 07, 08, 13, 15, 16, 21, 23, 25, 32, 40, 41 e 42
- **Ajusta:** `13` e `41` (o catálogo de produtos vendidos ganha `mamori`), `42` seções 3 e 4 (a conexão que o cliente cria para um serviço, seção 7)
- **Substitui:** a decisão antiga de usar o Valkey para os contadores do Mamori, citada no ADR 04

## Contexto

O Kura garante que o lançamento fecha e que há saldo. Ninguém responde se aquela transação **deveria** acontecer: se passa do limite noturno, se é a décima em cinco minutos, se alguém precisa olhar antes. O **Mamori** (守り, proteção) responde isso, para o Kura e para qualquer outro ledger ou gateway. É a base de Pix, crédito e adquirência.

A referência é o Tracer, da Lerian. Lido na documentação pública extraída em 2026-12-13:

| Tema | Tracer | Mamori |
|---|---|---|
| Regras por expressão, versões, reversão, modo consultivo, trilha com hash | Tem | Tem de ter. Não é diferencial |
| Quem consome um limite | Só o ledger Midaz, por gRPC interno. A rota HTTP confere e não move contador | Qualquer chamador, por HTTP |
| REVIEW | Recusa a transação no modo bloqueante. A fila fica por conta do cliente | O dinheiro fica reservado e uma pessoa decide |
| Testar uma regra antes de ligar | Modo consultivo, dali para a frente. Não achamos teste sobre o passado | Também sobre as decisões já registradas |
| Comportamento da conta | O cliente calcula e envia. Os limites somam valor | Limite por quantidade na primeira fase. Outros sinais depois |
| Janela de horário do limite | UTC | Fuso do cliente |

**Ideia central:** o Tracer devolve uma resposta; o Mamori acompanha a decisão até o fim.

## Decisão

**O Mamori é um produto vendido, um serviço Go próprio, que decide, reserva limite e conduz a revisão. Não move dinheiro, não lê saldo e nunca chama o Kura. Os contadores ficam no Postgres, na mesma transação da decisão.**

### 1. Produto, não extensão

O Mamori está ao lado do Kura, não do Nagare e do Kiroku. O ADR 41 separa os dois tipos, e aqui vale a coluna do produto:

| | Extensão (Nagare, Kiroku) | Produto (Kura, Mamori) |
|---|---|---|
| Como o cliente obtém | Vem com qualquer produto | Contrata, sozinho ou com outros |
| Onde aparece | `extensions` do plano e do registro | `products` do plano, do contrato, do registro e da licença |
| Liga e desliga | O cliente, no console | Não há chave. Está no contrato ou não está |
| Quem usa | Serve aos outros produtos | O cliente, direto pela API e pelo console |

O que isso exige:

- **Funciona sem o Kura.** Um tenant só com `mamori` contrata, cria o app dele, escreve política, decide, revisa e consulta. Nenhuma tela ou rota supõe um ledger da Kumi. As extensões ficam disponíveis para ele como para qualquer tenant.
- **O Kura funciona sem o Mamori**, sem mudança para quem não o contratou.
- **Tudo o que um produto tem:** API pública e documentada, área própria no Mado, escopos e perfis no Kagi, limites no plano, chart próprio e um CI que o prova instalado sozinho.
- **Dentro da Kumi, o Kura é mais um cliente dele.** A decisão, a reserva e a revisão são as mesmas da API pública. Só muda quem se autentica (seção 7).

**Se o Mamori sai do contrato**, o `Gate` recusa a API dele, e a ligação com o Kura deixa de valer no mesmo instante. Tratar isso como indisponibilidade pararia o ledger de quem só cancelou um produto. O Kura lê o registro de tenants, registra a mudança e segue sem controle. As revisões abertas são recusadas, e o dinheiro volta. Ligar o controle num ledger sem `mamori` no contrato é recusado.

**Forma:** repositório `mamori`, Go, no layout dos outros serviços, com banco próprio e RLS. Contextos internos: `policy` (regras, limites, versões), `decision` (avaliação, reserva, revisão) e `simulation`. Regras, limites e revisão são um produto só, com um preço.

**Como se vende:** controle de transações e limites. Não prometemos detectar fraude por modelo estatístico. Uma pontuação externa entra como campo do pedido, e uma regra a lê.

**Fora:** aprendizado de máquina, busca de dados externos durante a decisão, listas restritivas de terceiros, execução de pagamento.

### 2. A decisão

| Operação | O que faz |
|---|---|
| `POST /mamori/v1/decisions` | Avalia, reserva os limites e grava. Exige `Idempotency-Key` |
| `POST /mamori/v1/decisions/{id}/confirm` | A transação aconteceu. Leva o valor real, que pode ser menor, ou maior pelas tarifas de um hold |
| `POST /mamori/v1/decisions/{id}/release` | A transação não aconteceu. Devolve o limite |
| `GET /mamori/v1/decisions/{id}/outcome` | O resultado de uma decisão que o próprio chamador criou |
| `POST /mamori/v1/decisions/unguarded` | Conta uma transação que já aconteceu sem decisão e registra o que teria saído. Repetir não conta de novo |
| `POST /mamori/v1/evaluations` | Só avalia. Não reserva nada |

O pedido traz `context` (um texto do chamador; o Kura manda `kura:<id do ledger>`), operação, valor em unidades mínimas e ativo como no Kura, contas de origem e destino, metadados e, se houver, a pessoa que iniciou.

**O chamador obedece a um campo só, `outcome`:** `allow`, `deny` ou `review`. Em modo consultivo ele vem sempre `allow`, e `verdict` mostra o que teria acontecido.

```
allow  → reserved → confirmed | released | expired
review → in_review → reserved → ...
                   → denied | expired
deny   → fim
```

- **Repetir** a mesma chave, com o mesmo pedido:

| Estado da decisão | Resposta |
|---|---|
| Reservada, negada ou em revisão | A mesma, sem reservar de novo |
| Vencida ou liberada | Avalia de novo e reserva, com `attempt` maior. Um `allow` antigo sem reserva não vale |
| Confirmada | `settled`: a transação já aconteceu |

- **A mesma chave com outro pedido** é recusada para um app. Para o Kura, substitui a tentativa anterior de forma atômica, porque a tarifa pode mudar entre duas tentativas. Só uma tentativa **reservada** cede o lugar. Uma negada, em revisão ou confirmada fica como está e responde com `other_request`, que diz ao Kura que a decisão é do pedido original: a negada não reabre, e ninguém revisa um pedido que muda.
- **A tentativa que cedeu e mesmo assim lançou** (o Kura lançou a tentativa 1 enquanto a 2 a substituía): confirmar a 1 é recusado, e ela entra por `unguarded`, com a chave do lançamento e o motivo `superseded`. O Kura libera a tentativa 2 assim que descobre a corrida, e o vencimento é só a rede de segurança.
- Confirmar ou liberar duas vezes dá o mesmo resultado. As duas dizem qual `attempt`.
- **A reserva vence** se ninguém confirmar. O prazo padrão é 15 min, e o chamador pode pedir mais, porque um hold pode durar dias.
- **Confirmar depois do vencimento é aceito**, conta no limite e fica marcado `late`. O dinheiro já se moveu: recusar deixaria o contador mentindo. O total pode passar do teto, e uma métrica mostra quanto.

### 3. Regras e políticas

- **CEL**, com `cel-go`. A expressão é compilada e tem o custo limitado ao salvar; a decisão só avalia o que já está em memória. A instância confere a versão publicada no banco, dentro da transação da decisão, e recarrega se estiver atrasada. Assim, uma regra publicada vale na decisão seguinte.
- Uma **política** reúne regras e limites. Publicar cria uma versão imutável; reverter publica de novo o conteúdo de uma anterior. Cada `context` usa uma política, com um modo: `off`, `advisory` ou `enforce`.
- **O modo da política mora só no Mamori**, e quem chama obedece ao `outcome`. O Kura guarda outra coisa: se pergunta antes de lançar (seção 5).
- Todas as regras rodam, e vence a mais severa: `deny`, `review`, `allow`. A resposta diz quais casaram.
- **Campo ausente não vira `allow`.** Uma regra que lê um campo que não veio é inconclusiva e resulta em `review`. Quem espera a ausência a testa com `has()`.
- Uma regra que compara valor declara o ativo. O console mostra decimais; a API usa unidades mínimas.

### 4. Limites

- Por **valor** ou por **quantidade**; por transação, dia, semana ou mês; no fuso IANA escolhido no limite; com janela de horário opcional.
- O limite vale para cada conta, para um grupo informado no pedido ou para o `context` inteiro.
- Cada limite diz o que acontece no estouro: `deny` ou `review`. Se for `review`, a reserva ultrapassa o teto só se alguém aprovar.
- A hora é a do servidor, nunca a do pedido. A exceção é o `unguarded`, que traz `occurred_at`: a transação conta no período em que aconteceu, até 31 dias atrás, com um minuto de tolerância para o futuro. O registro guarda também a hora do servidor.

**Onde ficam os contadores:**

| Opção | A favor | Contra | Veredito |
|---|---|---|---|
| **A. Postgres, na transação da decisão** | Decisão, reserva e evento valem juntos ou não valem. Nada a reconciliar. Já é peça de toda instalação | Decisões que disputam o mesmo contador entram em fila | **Escolhida** |
| B. Valkey, com gravação posterior | Mais rápido num contador muito disputado | Uma queda ou troca de nó pode perder reservas e deixar passar além do teto. Pede reconciliação e mais uma peça no BYOC | Rejeitada para limites |
| C. Somar as decisões a cada pedido | Sem contador | O custo cresce com o uso, e duas decisões simultâneas não se veem | Rejeitada |

A reserva é um `UPDATE` condicional (`reservado + confirmado + valor ≤ teto`), com os contadores sempre na mesma ordem, para não haver deadlock. O limite por conta espalha a disputa. O limite do `context` inteiro a concentra numa linha: é o caso a medir antes de vender. Se não bastar, a saída é dividir esse contador em partes, ainda no Postgres.

### 5. Integração com o Kura

O Kura lança dentro de uma transação de banco com os saldos travados. A chamada de rede não pode acontecer ali.

| Opção | Contra | Veredito |
|---|---|---|
| **A. O Kura chama antes de abrir a transação do lançamento** | Um limite pode ficar reservado por instantes e ser devolvido, se faltar saldo | **Escolhida** |
| B. O Kura chama dentro da transação | Um Mamori lento prende conexões e, com elas, o ledger inteiro | Rejeitada |
| C. O cliente chama o Mamori e depois o Kura | Quem esquecer ou pular a chamada escapa do controle. É como outro ledger usa o Mamori, mas no Kura podemos fechar | Rejeitada para o Kura |

**O caminho de um `POST /v1/transactions`:**

1. Leitura curta. Se a chave já tem resposta, devolve-a. Senão, lê o controle do ledger e resolve rota e tarifas.
2. Pergunta ao Mamori, sem transação aberta. A referência sai do hash de tenant, operação e chave de idempotência; na agendada, do id dela. O Kura não grava nada antes: a repetição acha a mesma reserva.
3. Abre a transação, toma a chave e relê o controle. **Confere o que vai lançar com o que foi decidido:** mesma origem, ativo e destino, valor igual ou menor, e pelo menos 30 s de reserva.
4. Lança e grava o acerto (`confirm`) na mesma transação. Um worker o entrega até conseguir.

- **Se o passo 3 não bate**, responde 503, que não fica guardado, e a repetição pede outra decisão. Um 4xx ficaria guardado por 7 dias e falharia a agendada de vez.
- **`deny`** é 422 com código próprio e o id da decisão. Fica guardado, e a mesma chave repete a recusa mesmo que a política mude. A resposta não diz qual regra casou, para não ensinar a contorná-la.
- **`release` só é gravado junto de uma recusa guardada ou de um hold cancelado.** Um timeout ou um 409 por chave em uso não libera nada: a reserva pode ser do pedido vencedor. Sem repetição, ela vence.
- **`settled` nunca vira lançamento.** O Kura relê a chave. Se um pedido simultâneo acabou de lançar, devolve a resposta dele. Se não há resposta guardada, a chave é antiga: abaixo.

**A chave que o Kura já esqueceu.** O Kura guarda a resposta por 7 dias, e o Mamori guarda a decisão sem prazo. Uma chave repetida depois disso volta como `settled`, e um 503 se repetiria para sempre.

| Opção | Contra | Veredito |
|---|---|---|
| **A. Recusar com 422 e código próprio, que pede outra chave** | Num ledger controlado, uma chave lançada não serve de novo, nem depois de 7 dias | **Escolhida** |
| B. Pôr a data na referência | Uma repetição na virada do prazo vira outra decisão e outro lançamento | Rejeitada |
| C. O Mamori esquecer a decisão junto com o Kura | Perde a decisão que a trilha e a simulação usam, e amarra a retenção dos dois | Rejeitada |

A recusa também evita um lançamento repetido por engano. O `unguarded` usa como referência o id da transação, não a chave, então nunca cai neste caso.

**O que passa pelo controle:**

| Operação | Pergunta? | Com o Mamori fora, lento ou ambíguo |
|---|---|---|
| Transação | Sim | 503 com `Retry-After` |
| Agendada | Sim. Passa a escolher sem trava, perguntar, e só então travar e reconferir | Continua agendada e tenta no próximo ciclo. `deny` falha de vez |
| Criar hold | Sim. A reserva dura até `expires_at` mais 1 h | 503 com `Retry-After` |
| Commit de hold | Não. O destino já foi decidido. Confirma o valor usado, com as tarifas | Segue |
| Cancelar ou vencer hold | Não. Libera | Segue |
| Estorno | Não, e na v1 não devolve limite | Segue |
| `noted` | Não move saldo | Segue |

#### O controle no ledger

| Estado | O que o Kura faz |
|---|---|
| `off` | Nada (padrão) |
| `observe` | Lança como hoje e envia depois, pela mesma fila dos acertos, como `unguarded`. Sem espera e sem risco: o Mamori fora do ar não afeta o ledger. É como um cliente começa. Os detalhes estão abaixo |
| `enforce` | Pergunta antes. Sem resposta, não lança. É o "ledger controlado" deste ADR |

Sem o `observe`, uma queda pararia até quem só está experimentando uma política. A suspensão abaixo é um `observe` com hora para acabar.

#### Como o `observe` envia

- **O que conta:** transação e agendada, no lançamento, e hold no commit, com o valor usado. Hold criado, cancelado ou vencido não vai: o `unguarded` não tem devolução, e um hold cancelado contaria para sempre. Um hold que atravessa a virada do período conta num período em `observe` e em outro em `enforce`.
- **O pedido:** contas e titulares vão pelo id, nunca por nome ou documento. Com mais de uma conta debitada, a origem não vai, e a regra que a lê fica inconclusiva. Com mais de um ativo, vai um registro por ativo. Em `enforce`, um lançamento com mais de um ativo é recusado, porque duas decisões não são atômicas.
- **A transação guarda `control` = `unguarded`, sem o id da decisão.** O id só chega depois, e transação pronta não se altera. O id da transação já é a chave no Mamori.

| Fila | Contra | Veredito |
|---|---|---|
| **A. Tabela no banco do ledger, com entrega por HTTP** | Uma linha a mais por lançamento observado | **Escolhida.** Grava com o lançamento ou não grava, e cada tenant falha sozinho |
| B. Outbox e Redpanda | O tópico guarda 7 dias, não 31, e um tenant sem conexão para a partição dos outros | Rejeitada |
| C. Ler `transactions` por cursor | A hora da linha é anterior ao commit, então o cursor pode pular uma | Rejeitada |

- **Nenhuma conexão com o banco fica aberta durante a chamada.** O worker reserva um lote, chama e apaga.
- **A fila tem limite:** 5 milhões de registros por tenant, configurável, uns 3,3 GB (653 bytes por linha, medido num Postgres 18 local). Acima dele, ou com 31 dias, saem os mais antigos, com registro na trilha e alerta. O lançamento nunca falha por causa da fila. **Descartar vale só em `observe`:** em `enforce`, um lançamento que não chega ao Mamori faz o limite contar a menos. A 3.6 decide a fila cheia de novo, com alternativas.
- **Há um teto por instalação,** configurável, com 20 GB por padrão. O Mamori fora do ar para todos ao mesmo tempo é o caso provável, e o limite por tenant não protege o disco. Cada réplica da API lê o tamanho da tabela a cada 15 s e, acima do teto, para de enfileirar, mesmo com o worker parado. O lançamento segue, com `control` = `none`, e a trilha de cada ledger registra o intervalo e a quantidade.
- **Na remoção do tenant (ADR 44),** a fila é da classe `erase`. O worker segue até ela vencer ou esvaziar, e uma linha que sobre em `drain` é bloqueio com motivo.

#### Quando o Mamori não responde, em `enforce`

| Opção | Contra | Veredito |
|---|---|---|
| **A. Recusar sempre. Uma pessoa pode suspender o controle, com prazo** | Alguém precisa agir numa queda longa | **Escolhida** |
| B. `allow` automático, por configuração | Quem derruba ou atrasa o Mamori desliga o controle. E se ele negou e a resposta se perdeu, o Kura lança o que foi negado | Rejeitada |
| C. `allow` automático até um teto por transação | O mesmo, com o valor dividido em partes | Rejeitada |

- **Nada além de um `allow` conhecido e conferido vira lançamento.** Timeout, 5xx, 401, 403, 429 e resposta desconhecida viram 503.
- **Suspensão:** até 4 h, com motivo. Termina sozinha. Mora no Kura, então funciona com o Mamori fora.
- **Prazo:** 250 ms por chamada, 2 s no agendador. O Mamori desiste da própria transação antes disso, com 200 ms. **Ainda não estão provados.** No [teste de carga de 2026-12-23](https://github.com/kumi-blocks/mamori/actions/runs/51347628158), com 1 ms de rede, limite por conta e 80% do teto, o p99 de decidir teve mediana de 93 ms, e a pior das 5 rodadas deu 467 ms. A máquina era compartilhada. O `enforce` só abre depois de medir em ambiente dedicado (entrega 3.6).
- **O prazo do pedido** é um só e conta da entrada: 1,25 s, sendo 250 ms do Mamori e 1 s para lançar. O 1 s ainda está em medição no Kura. Se não resta tempo para a chamada e o lançamento, 503 sem perguntar.
- **O prazo não cancela um `COMMIT` já enviado.** Vencido antes, desfaz, e o 503 quer dizer que nada foi gravado. Depois de enviado, o `COMMIT` tem limite próprio. São 5 s, e nem a desconexão do cliente o cancela. Se ele vence ou a conexão cai, o resultado é incerto: o mesmo 503, que manda repetir com a mesma chave sem dizer se gravou. Dentro do Kura é um erro à parte, e nele a reserva não é liberada.
- **Disjuntor** por instância do Kura, só para falha de transporte e 5xx, e um teto de chamadas simultâneas por tenant, para um não derrubar os outros.
- **Acerto parado:** alerta com 1 min. Com 10 min, antes de a reserva vencer, o Kura trata o controle daquele tenant como indisponível. Um acerto que o Mamori recusa de vez sai da fila com alerta e não trava o tenant. Falta de token não é recusa: o acerto espera (seção 7).

**A cota de requisições.** Hoje o Mamori tem um balde por tenant, com a taxa do contrato, e cada lançamento gasta duas chamadas. Um app do cliente poderia esgotá-lo e parar o ledger.

| Opção | Contra | Veredito |
|---|---|---|
| **A. Um balde próprio para `service:kura`, por tenant** | Mais uma taxa para configurar | **Escolhida** |
| B. O Kura sem limite | Uma falha em laço no Kura derruba o Mamori para todos | Rejeitada |
| C. O mesmo balde, com taxa maior | O app do cliente continua podendo esgotá-lo | Rejeitada |

O balde do Kura começa em 3 vezes a taxa do contrato: decidir, confirmar e uma folga para o agendador, que não passa pelo limite do Kura. É um palpite, a medir em `observe`. O balde é escolhido pelo `kumi_caller` do token, na libs, nunca num handler.

**Quem muda:** `PUT /v1/ledgers/{id}/control` muda o estado, suspende e escolhe o que fazer na revisão (`refuse` ou `hold`). Escopo `kura:ledger-controls:write`, só pessoa do tenant, com `fresh_mfa`. Nenhum operador da Kumi tem rota. Cada mudança vai à trilha, e cada transação guarda `control` (`decided`, `unguarded` ou `none`). Quando é `decided`, guarda também o id da decisão.

#### O destino no hold

Um hold sem destino seria um desvio: reserva sem dizer para quem, e o commit leva o dinheiro a uma conta que a regra nega. O commit por rota vai além, porque também pode debitar **outras** contas (`Hold.MeasureRouteCommit` só soma o saldo retido).

| Opção | Contra | Veredito |
|---|---|---|
| Manter sem destino | O desvio acima | Rejeitada |
| Opcional; sem ele, o commit pergunta | Pode negar depois que o Pix saiu | Rejeitada |
| **Conta obrigatória em ledger controlado, conferida no commit; destino externo opcional** | Quem não sabe o destino usa uma conta de passagem, e a transferência seguinte é decidida | **Escolhida** |

```go
type HoldDestination struct {
    AccountID ids.UUID
    External  *ExternalDestination
}

type ExternalDestination struct {
    Rail        Rail
    Ref         string
    Institution string
}
```

- `account_id` é a conta que o commit credita. Num Pix, a conta de liquidação. Uma transação comum já mostra a conta nas pernas e aceita só o `external`.
- **O commit só pode:** debitar o saldo retido, creditar `account_id`, creditar uma conta fixa da rota (uma comissão, por exemplo) e lançar as tarifas do pacote. Qualquer outra perna é 422 `hold_destination_mismatch`, e o hold segue pendente.
- **O destino externo é uma declaração do cliente.** O Kura não vê o Pix e não prova para onde ele foi.
- **Dado pessoal:** uma chave Pix pode ser CPF, telefone ou email. `ref` é um identificador que o cliente gera, estável por favorecido, com 16 a 128 letras, números, `-` ou `_`. Esse formato já exclui CPF, CNPJ, telefone e email. Hash simples de CPF não serve, porque dá para testar todos. O `ref` continua tratado como dado pessoal.
- Em ledger controlado, o hold também exige `expires_at`, hoje opcional.
- Um hold criado antes de ligar o controle é liquidado normalmente e fica marcado `none`.
- **O que resta:** uma regra que lê `external` com `has()` não pega quem omite o campo. A publicação avisa.

### 6. Revisão

No Kura, com `outcome: review`:

1. O Kura cria um **hold** do valor total, já com as tarifas, e guarda o lançamento resolvido. Responde **202** com o id da transação em revisão e da decisão. A repetição com a mesma chave precisa devolver o mesmo 202: hoje o Kura lê todo status diferente do esperado como erro.
2. O caso aparece na fila do Mado, com as regras que casaram, os dados do pedido e o prazo.
3. Uma pessoa aprova ou recusa, com motivo. O Mamori publica `mamori.review.approved.v1` ou `mamori.review.refused.v1`. Se ninguém responde, publica `mamori.review.expired.v1`.
4. O Kura consome o evento, que é só um aviso, e lê o resultado no Mamori. Aprovado: faz o commit do hold com o lançamento guardado e confirma a decisão. Recusado ou vencido: cancela o hold.

Regras:

- **O prazo vence como recusa.** Padrão de 24 h, por política. O hold vence um pouco depois da revisão, para uma aprovação de última hora ainda valer.
- **O evento pode se perder ou atrasar.** O Kura também consulta a decisão das revisões que passaram do prazo. Nenhum dinheiro fica preso esperando uma mensagem.
- **O limite só é reservado na aprovação**, no período da decisão original. A aprovação passa do teto de um limite que pede revisão, e nunca do teto de um limite que nega: nesse caso ela é recusada e a revisão continua aberta.
- **A reserva aprovada dura pelo menos 24 h**, porque quem pediu só fica sabendo depois.
- **Uma recusa é definitiva:** repetir o pedido com a mesma chave não abre outra revisão.
- **Aprovar não garante o lançamento.** Se a conta foi bloqueada ou fechada nesse meio-tempo, o Kura recusa, cancela o hold e libera o limite.
- **Quem iniciou não aprova.** Vale quando o pedido traz a pessoa que iniciou. A transação agendada hoje não guarda quem a criou, e passa a guardar.
- **Só lançamentos com uma conta de origem e um ativo.** Com mais de uma origem, a v1 recusa com código próprio. Vários holds atômicos ficam para quando houver caso real.
- O 202 é novidade para o cliente da API. Cada ledger escolhe entre reservar e esperar (`hold`) ou recusar (`refuse`, o padrão), então ninguém recebe um 202 sem ter pedido.

Fora do Kura, a fila, os prazos e o evento funcionam igual, com webhook pelo Nagare. Segurar o dinheiro fica com o ledger do cliente.

### 7. Quem pode chamar

| Escopo | Quem | Marca |
|---|---|---|
| `mamori:decisions:write` (decidir, confirmar, liberar, ver o resultado da própria decisão) | app, `service:kura` | `money` (exige DPoP) |
| `mamori:decisions:read` | pessoa, app | nenhuma |
| `mamori:policies:read` | pessoa, app | nenhuma |
| `mamori:policies:write` (rascunho) | pessoa, app | `step_up` |
| `mamori:policies:publish` (publicar, reverter, mudar modo, ligar a um `context`) | pessoa | `fresh_mfa` |
| `mamori:reviews:write` | pessoa | `step_up` |

**Segunda pessoa para publicar:** o tenant pode exigir que quem publica não seja quem editou. Começa desligado, porque um tenant pode ter uma pessoa só. Depois de ligado, desligar também exige duas. Ficou fora da fase 2 por decisão do dono (2026-12-23), sem fase marcada.

#### Como o Kura age pelo cliente

| Opção | Contra | Veredito |
|---|---|---|
| **A. Conexão:** o cliente autoriza o Kura, que prova quem é com a própria chave | Um tipo de app a mais no Kagi | **Escolhida** |
| B. Um token do Kura, com o tenant no pedido | O tenant deixa de vir do token. Uma chave vazada alcança todos | Rejeitada |
| C. O Kagi emite para o Kura um token de qualquer tenant com os dois produtos | Um erro no emissor vale para quem nunca autorizou | Rejeitada |
| D. Um segredo por tenant no Kura | O Kura vira cofre de credenciais dos clientes | Rejeitada |
| E. Troca de token ([RFC 8693](https://www.rfc-editor.org/rfc/rfc8693)) | Exige o token de alguém, e o agendador não tem | Rejeitada |

A **conexão** é um app dentro do tenant do cliente:

- **Só uma pessoa do tenant a cria ou apaga**, com `fresh_mfa` (`kagi:connections:write`). Sem ela, o Kagi não emite nada.
- **A prova é a chave do Kura** (`private_key_jwt`). O endereço das chaves vem da lista de serviços do Kagi, nunca do pedido. Não há segredo para guardar.
- O token sai com o `tid` do cliente, `kumi_caller: service:kura`, `aud: mamori`, um escopo só, 5 min, preso por DPoP. O pedido não tem campo de tenant.
- **É igual no SaaS, no BYOC e no agendador.** Outro emissor no BYOC cadastra um cliente com os mesmos claims e a chave do Kura.
- **`service:<nome>` num tenant de cliente só sai de um app do tipo conexão.** Hoje o Kagi recusa emiti-lo fora do tenant da plataforma. A trava abre só para esse tipo, que nenhuma rota de `/v1/apps` cria ou muda.
- **A revogação de hoje já serve**, porque compara tenant e cliente.

**A lista de IPs do cliente não vale para a conexão.** O Kagi a aplica a todo token de app do tenant. Com ela ligada, o Kura não receberia token, e todo lançamento viraria 503.

| Opção | Contra | Veredito |
|---|---|---|
| **A. A conexão fica fora da lista** | O cliente não restringe de que rede o Kura chama | **Escolhida** |
| B. O cliente põe o IP do Kura na lista | É um endereço interno, que muda sem aviso. Um esquecimento para o ledger | Rejeitada |

A lista protege um segredo que pode vazar do cliente. A conexão não tem segredo: a prova é a chave do Kura, com DPoP. A tela da conexão diz que a lista não vale para ela.

**Apagar a conexão com o controle ligado:**

| Opção | Contra | Veredito |
|---|---|---|
| **A. Apagar vale na hora, e o ledger em `enforce` responde 503** | Quem apaga sem ler o aviso para os lançamentos | **Escolhida** |
| B. O Kagi recusa enquanto houver ledger em `enforce` | O Kagi dependeria do Kura, e o cliente não poderia cortar o acesso numa emergência | Rejeitada |
| C. O Kura desliga o controle sozinho | Quem só tem `kagi:connections:write` desligaria o controle sem `kura:ledger-controls:write` | Rejeitada |

- O Mado mostra antes quais ledgers estão em `observe` ou `enforce` e leva a desligar o controle primeiro. É aviso, não trava: a API do Kagi aceita apagar.
- A pessoa volta a lançar recriando a conexão, suspendendo o controle ou passando a `off`. As duas últimas moram no Kura e não dependem da conexão.
- **Ligar `observe` ou `enforce` exige a conexão pronta e uma política no contexto do ledger:** o Kura pede um token e chama `POST /evaluations`, que não grava nada, antes de aceitar a mudança. Sem a política, todo registro seria recusado.
- **Os acertos pendentes esperam até 31 dias**, com alerta. A conexão recriada tem o mesmo `client_id`, então as decisões continuam sendo dela, e a confirmação entra como `late`. Depois disso, saem da fila com registro na trilha: o maior período de um limite é o mês, que já acabou, e a confirmação não mudaria mais nenhuma decisão. O Mamori aceita a confirmação de um período cujo contador ele já apagou (71 dias depois do início: 40 do maior período e 31 do acerto atrasado).

No Mamori, `service:kura` só toca contextos `kura:<ledger>`, com o id do ledger, e nenhum app escreve neles. A pessoa liga a política pelo mesmo caminho de qualquer contexto. Um contexto sem política ligada é recusado.

**O que muda no ADR 42:**

- `own` aceita `service:<nome>`, mas só por uma conexão. A regra 2 mudou na `kumi-auth` com a entrega 3.1, que também recusa `grants` e `fresh_mfa` num escopo que aceita serviço. Quem lê os contratos (Kagi e Mado) recebe a versão nova antes de o Mamori declarar `service:kura`, ou não sobe. O serviço continua sem poder escolher o tenant.
- A conciliação dos serviços na subida do Kagi **não** dá esses escopos ao app do serviço. E a conexão tem um id próprio, `kura-connection`: no BYOC, o tenant da plataforma é o do cliente, e os dois apps teriam o mesmo nome.
- A regra do dono ganha uma ressalva: um serviço só age por um tenant pela conexão que o cliente criou, num escopo que não lê dado, visível e revogável.

**O `serviceclient` já é usado pelo Kanri**, para aplicar o estado dos tenants no Kagi. O que muda nele não pode quebrar esse uso:

- **DPoP opcional.** O Kanri segue como está.
- **Um token por tenant**, com a emissão de um sem travar os outros.
- **Renovar em segundo plano.** Ele já renova 30 s antes de vencer, mas dentro da requisição e com uma trava: um Kagi lento atrasaria todos os lançamentos. Passa a haver uma renovação por vez em cada tenant, e o token atual serve enquanto isso. Só a primeira emissão de um tenant espera.

| Ataque | O que consegue | O que limita |
|---|---|---|
| Kura invadido | Gastar ou devolver limite e sondar as regras dos ledgers conectados. **E lançar sem perguntar: o Mamori não protege contra o próprio Kura** | Não lê política, fila nem decisão de outro. Não aprova nem publica |
| Chave do Kura vazada | O mesmo no Mamori, para os tenants conectados | Trocar a chave e revogar. Cada cliente pode apagar a própria conexão |
| Token vazado | Nada sem a chave DPoP | 5 min, um tenant |
| Tenant forjado | Nada | O `tid` vem assinado, e o RLS usa ele |

### 8. Simulação

`POST /mamori/v1/simulations` roda um rascunho sobre as decisões registradas de um período e responde quantas mudariam, o valor somado e as maiores. Roda no worker, em ordem de tempo, para os limites acumularem como na vida real.

- **A fonte é o registro do próprio Mamori**, não os eventos do Kura: os tópicos guardam 7 dias. Um cliente novo começa observando (`observe` no Kura, `advisory` nos outros) e em algumas semanas tem histórico para simular. Importar o passado do Kura fica para depois.
- O pedido fica **90 dias** por padrão, configurável, com os metadados da tabela abaixo. Depois sobra o resumo da decisão. A documentação pede que nome e documento não venham nos metadados.
- **Sem dado não vira resposta.** Uma transação que tinha uma chave que o rascunho lê, e que não foi guardada, fica fora de todos os números e é contada à parte. Isso vale para as anteriores ao rascunho. Ela só usa o limite se seguiu na época.
- **O rascunho é copiado ao pedir**, na `revision` que a pessoa leu. Editá-lo depois não muda uma simulação em andamento.
- **Modo:** em `enforce`, o que a política nega não conta nos limites. Em `advisory`, tudo conta, mesmo acima do teto. Quem pede escolhe, e o padrão é `enforce`.
- **O que aconteceu com cada transação vale:** uma liberada ou vencida devolve o limite na hora em que devolveu, e uma confirmada conta o valor real. Se ela nunca recebeu um `allow`, a simulação supõe que aconteceria inteira.
- **Os limites chegam ao início do período já com o que tinham.** A simulação lê antes dele o suficiente para o maior período dos limites, sem contar essas decisões no resultado.
- **Quem pode:** pedir exige `mamori:policies:write`. Ler o resultado exige `mamori:decisions:read`, porque ele mostra transações.
- **Uma simulação aberta por tenant**, com um teto de contadores em memória. Uma que passa do teto falha e diz por quê.
- **O que a simulação não diz:** o que as pessoas teriam feito diante da recusa. A tela avisa.

**Quais metadados ficam**

| Opção | Contra | Veredito |
|---|---|---|
| A. Todos, com aviso | Guarda por 90 dias dado pessoal que nenhuma regra lê | Rejeitada |
| B. Só as chaves da versão vigente | A simulação de uma chave nova lê "ausente" onde o valor existia, e erra sem ninguém notar | Rejeitada |
| **C. As chaves da versão vigente e do rascunho, e o nome das outras** | Uma regra sobre chave nunca usada começa sem histórico, e quem revisa vê só o que as regras leem | **Escolhida** |
| D. A pessoa declara as chaves | Depende de ela lembrar | Rejeitada |

- A avaliação lê todas as chaves. O corte é só no que se grava, e vale para todo chamador.
- **O nome também vem do cliente:** ficam até 20 por transação, na mesma linha do pedido, e saem com ele nos 90 dias ou na remoção do tenant (ADR 44).
- Uma regra que percorre o mapa inteiro (`metadata.exists(...)`) guarda todas as chaves. A página da política mostra o que fica.
- **O hash do pedido cobre também o que foi descartado**, para reconhecer a repetição, e fica com a decisão. É um SHA-256 simples: quem lê o banco e conhece o resto do pedido acha um valor previsível por tentativa. Calculamos 11 milhões de hashes por segundo em 4 CPUs, então todos os CPFs válidos levam cerca de um minuto e meio. **A corrigir**, numa mudança própria.

### 9. Eventos e trilha

- `mamori.decision.v1` (negadas e revisões), `mamori.review.v1`, `mamori.policy.v1` e `mamori.audit.v1`, pelo outbox (ADR 08). O Nagare entrega os três primeiros.
- **Decisão `allow` não vira evento:** dobraria o volume do ledger. Fica no registro do Mamori, consultável por API.
- O Kiroku guarda publicação, mudança de modo, revisão e negação, com a cadeia de hash que já existe. O Mamori não cria outra. Com o Kiroku desligado, a decisão continua no registro do Mamori, sem a prova encadeada.

### 10. BYOC e licença

`mamori` entra em `SoldProducts`, no Kanri, e na lista de produtos da licença (ADR 39). Instalado sozinho, precisa de Kagi (ou outro emissor), Postgres e Redpanda, e de nada do Kura. O medidor futuro é o número de decisões, sem contar `evaluations` nem simulações.

## Fases

O produto vem primeiro, e a integração com o Kura depois.

| Fase | Entrega | Pronto quando |
|---|---|---|
| 1. Produto mínimo | Regras, políticas, limites, decisão por HTTP, `advisory`, fuso, escopos e eventos. Entrada no catálogo do Kanri e na licença, chart, documentação e a área do Mado (políticas, limites, decisões) | Um tenant só com `mamori` faz o caminho inteiro, do contrato à decisão confirmada, sem o Kura instalado. O teste de carga publica p99 e o teto de um contador disputado |
| 2. Revisão | Fila no Mado, prazos, evento e webhook | Um ledger de fora da Kumi recebe a decisão da pessoa e age |
| 3. Kura ligado | Conexão, integração da seção 5 com o destino no hold, e `refuse` na revisão. Em seis entregas, abaixo | Nenhuma operação que a seção 5 manda decidir passa sem decisão num ledger ligado |
| 4. Revisão com hold | Seção 6 no Kura | Derrubar cada serviço no meio de uma revisão não prende nem perde dinheiro |
| 5. Simulação | Seção 8 | O resultado bate com o da mesma política em `advisory` |
| 6. Sinais | Janela móvel ("5 em 10 minutos"), destinatário novo, desvio da média | ADR próprio, com a medição da fase 1 em mãos |

As fases 1 e 2 já são vendáveis para quem tem outro ledger, e entregam o que o Tracer não oferece por HTTP. A fase 4 é a melhor demonstração para quem usa o Kura. A fase 3 depende das fases 1 e 2 do ADR 42, já feitas. A simulação não depende do Kura e passou na frente.

**A ordem da fase 3:**

| Entrega | Onde | O que muda | Pronto quando |
|---|---|---|---|
| 3.1 (feita) | libs | `serviceclient` (seção 7), `own` com `service:<nome>` e o balde por serviço | Os testes do Kanri passam sem mudança nele. Um Kagi lento não atrasa quem tem token válido |
| 3.2 (feita) | kagi | O tipo conexão, `kagi:connections:write`, e a conexão fora da lista de IPs | Sem conexão, nenhum token. Apagar derruba o token em uso |
| 3.3 (feita) | mado | Criar e apagar a conexão, com o aviso | Quem apaga lê o que para. A lista dos ledgers afetados depende do `control` e entra com a 3.5 |
| 3.4 (feita) | mamori | Aceitar o Kura, com o motivo de cada operação em `x-kumi-service` (ADR 42, seção 3) | Só `service:kura` escreve em `kura:<ledger>`, e nenhum app. O Kura só lê o resultado da decisão que ele criou |
| 3.5 | kura | A chave própria e o JWKS, `PUT /v1/ledgers/{id}/control` com `off` e `observe`, e a fila dos acertos. O fluxo de rede de `kura` para `mamori` (ADR 46). No Mado, a lista dos ledgers ligados no aviso de quem apaga a conexão, e o aviso de uma política ligada a um ledger que nunca enviou decisão | Com o Mamori fora, a latência é a de hoje. p50, p95 e p99 do lançamento medidos antes e depois |
| 3.6 | kura | `enforce`: transação, depois agendada, depois hold com destino. Suspensão e disjuntor. Liberar a tentativa que tomou o lugar de uma já lançada (seção 3) | O prazo de 250 ms foi medido em ambiente dedicado, e as verificações da seção 5 passam |

- **`observe` sai antes de `enforce`** porque prova a conexão, o token e a fila com tráfego real, sem poder parar o ledger.
- **`enforce` só abre para o cliente com transação, agendada e hold prontos.** Antes disso, a API o recusa: um ledger "controlado" com um caminho aberto engana quem o ligou.

## Rejeitado

| Alternativa | Por quê |
|---|---|
| Módulo dentro do Kura | Não venderia para outro ledger, e Kashi e Uketsuke dependeriam do Kura |
| Mamori comandar o hold no Kura | Ele passaria a mover dinheiro e a conhecer um ledger específico |
| Extensão, como Nagare e Kiroku | Viria com qualquer produto, sem preço próprio, e só existiria ao lado do Kura |
| Dois produtos, limites e antifraude | O mesmo pedido e a mesma decisão, com dois contratos para explicar |
| Linguagem de regras própria | CEL existe, é testada e tem custo limitável |
| OPA | Bom para autorização. Não tem reserva de limite, e a linguagem é mais difícil para um analista |

## Consequências

- **Melhor:** controle igual para todo produto que mova dinheiro, e revisão que funciona sem o cliente construir nada.
- **O Kura ganha uma dependência no caminho do dinheiro**, só nos ledgers que ligarem. Cada transação paga uma chamada de rede e uma gravação a mais.
- **Mamori fora do ar para os ledgers que ligaram o controle**, até voltar ou alguém suspender. O Kagi fora por mais de 5 min tem o mesmo efeito, e aí ninguém consegue entrar para suspender. Os dois precisam de mais de uma instância antes do primeiro cliente.
- O Kura ganha um estado novo (transação em revisão), uma resposta 202 e um consumidor de eventos no lado de escrita.
- Mais um serviço para operar, com banco, painel e alerta.

## Como verificar

- Instalar só o Mamori e a plataforma, sem o Kura: contrato, app, política, decisão, revisão e consulta funcionam, e o console não mostra nada do ledger.
- Tirar `mamori` do contrato com o Kura ligado e uma revisão aberta: o ledger segue lançando, e o hold é devolvido.
- 1.000 decisões simultâneas no mesmo limite: a soma aceita nunca passa do teto.
- Matar o Kura entre o lançamento e a confirmação: ao voltar, a decisão é confirmada uma vez.
- Repetir um pedido com a mesma chave: uma decisão, uma reserva, um lançamento.
- Um proxy entrega o pedido ao Mamori e corta a resposta: o Kura responde 503, e a repetição dá uma decisão, uma reserva e um lançamento. Depois de 16 min, dá uma reserva nova.
- Ledger em `observe` com o Mamori fora: lança com a latência de hoje, e o valor aparece nos limites depois, uma vez.
- Fila acima do limite ou com 31 dias: saem os mais antigos, a trilha diz quantos, e o lançamento não falha.
- Banco lento exatamente no `COMMIT`, além do prazo do pedido: o lançamento termina e responde certo. Conexão cortada ali: 503 que manda repetir, e a repetição dá um lançamento só.
- Mamori que negou e teve a resposta cortada: nada é lançado.
- Repetir uma chave lançada há mais de 7 dias, em `enforce`: 422 com código próprio, e nada é lançado.
- Um app do cliente esgota a cota dele no Mamori: o Kura continua decidindo.
- Tenant com lista de IPs que não tem o Kura: a conexão recebe token, e um app comum fora da lista não.
- Apagar a conexão em `enforce`: 503. Recriar: os acertos pendentes são entregues uma vez.
- Kagi lento com um token válido em mãos: nenhum lançamento espera por ele.
- Mudar a tarifa entre a decisão e o lançamento: 503, e a repetição lança com a tarifa nova já decidida.
- Dois pedidos com a mesma chave ao mesmo tempo: o perdedor não libera a reserva do vencedor.
- Mamori fora do ar: 503 sem esgotar as conexões do Kura. Uma agendada continua agendada. Com a suspensão, lança, e o valor aparece nos limites depois.
- Commit por pernas e por rota, com contas trocadas: nunca credita outra conta nem debita uma terceira.
- Aprovar no último segundo do prazo, com o evento atrasado: ou lança, ou devolve. Nunca os dois.
- Bloquear a conta durante a revisão e aprovar: o hold é cancelado e o limite volta.
- Publicar uma regra que nega tudo: a primeira decisão depois da resposta já nega, em todas as instâncias.
- Limite diário em `America/Sao_Paulo`: vira à meia-noite local.
- Sem conexão no tenant, o Kagi nega o token ao Kura, no SaaS e no BYOC, inclusive logo depois de o Kagi subir. Apagar a conexão derruba o token em uso.
- Um token `Bearer`, de outro serviço ou de outro tenant é recusado, e os contadores não mudam.

## Como as três decisões foram tomadas

Identidade do Kura, queda do Mamori e destino no hold tiveram três desenhos independentes sobre o código, julgados por um avaliador separado. Os quatro eram modelos do mesmo fornecedor, então a independência é parcial. O avaliador e o autor chegaram à mesma escolha:

- **Base:** recusar com 503, suspensão por uma pessoa e conta de destino obrigatória.
- **Do segundo desenho:** a conexão criada pelo cliente e o formato do `ref`.
- **Do terceiro:** conferir, dentro da transação, o que vai ser lançado com o que foi decidido.
- **Da revisão final:** o estado `observe`. Nenhum desenho notou que recusar na queda pararia um ledger que só observa.
- **Do avaliador:** o conflito de nomes no BYOC e a tarifa que muda no meio do caminho.

As linhas de código citadas foram lidas. Nada foi executado: prazos e limites são palpites até a medição da entrega 3.5.

A revisão de 2026-12-24 leu o código da libs, do Kagi, do Kura e do Mamori antes da fase 3 e também não executou nada. As escolhas dela (chave antiga, cota, lista de IPs e conexão apagada) não passaram pelos três desenhos.

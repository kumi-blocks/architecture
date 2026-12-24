# 44: Remoção dos dados de um tenant encerrado

- **Status:** Aceito em 2026-12-24. Nada implementado. O parecer jurídico da seção 5 continua pendente
- **Data:** 2026-12-24
- **Base:** ADR 07 (RLS), 08 (eventos), 09 (U4: 90 dias), 13, 21, 23, 33 (resposta 2), 36, 39, 40, 41, 42 e 43
- **Ajusta:** `09` seção 2 e `13` seção 2 (`closed` deixa de ser final até a remoção começar; o tombstone só sai depois das confirmações), `21` (qual papel do banco apaga), `33` (o Kagi deixa de apagar o logo por relógio próprio), `41` seção 7 (os atos da remoção ficam só na trilha da plataforma)
- **Depende do jurídico:** as linhas marcadas **H** na seção 5 são hipóteses. Até o parecer, nenhum dado de negócio do Kura é apagado

## Contexto

O ADR 09 prometeu apagar os dados de um tenant 90 dias depois do encerramento. O ADR 33 confirmou: sai tudo, menos o arquivo da trilha. O ADR 13 deixou a remoção para depois do RLS, que já existe. O que o código faz hoje:

| Onde | Hoje | Problema |
|---|---|---|
| Kanri | `closed` exige dois operadores e grava `purge_after`. Vencido o prazo, `removeDue` publica o tombstone e marca `removed_at` | **Ninguém apagou nada, e ninguém é perguntado.** O tenant some do registro com os dados nos produtos |
| Kura, Nagare, Kiroku, Mamori | Os loops por tenant leem a lista do registro | Depois do tombstone, os loops param. No Kiroku, o que faltava arquivar ou expurgar fica para sempre |
| Nagare, Kiroku | `Registry.Admits` aceita evento de tenant desconhecido (ADR 41: na dúvida, aceita) | Um replay depois do tombstone **recria** dados do tenant removido |
| Kagi | Apaga só os logos, por relógio próprio (`KAGI_TENANT_PURGE_AFTER`), e grava `purged_at` | Pessoas, apps, e-mails, segredos e vínculos de SSO ficam. O relógio não conhece o do Kanri |
| Kagi | O `PUT` de estado cria a organização se ela faltar | Apagar a linha `tenants` do Kagi permitiria recriar a organização |
| Todos | O `Gate` recusa `closed` com 401, e o Kagi desativa a organização | A exportação prometida para os 90 dias (`09`, U4) **não tem caminho** |
| Ambiente | Nenhum backup de produção definido (`36`) | Não há como dizer ao cliente quando o dado sai das cópias |

Não há cliente em produção: nenhum dado foi afetado, e dá para mudar os contratos sem período de convivência.

## Opções

### Quem dispara e quem confirma

| | A. Cada serviço no seu relógio | **B. Kanri coordena pelo registro, serviços confirmam por evento** | C. Kanri chama uma rota de cada serviço |
|---|---|---|---|
| Como funciona | O serviço vê `closed` e apaga depois de 90 dias, como o Kagi faz com o logo | A ordem é estado desejado no registro do tenant. Cada serviço simula, apaga e publica o que fez | `POST /v1/tenants/{id}/erase` em seis serviços |
| Falha parcial | Invisível: ninguém sabe quem terminou | Visível por serviço. O tombstone espera todos | Visível, com uma saga no Kanri |
| Serviço fora do ar | Continua quando volta | Continua quando volta: a ordem segue no tópico | Retentativa e recuo por serviço |
| Segurança | Um relógio errado apaga sem ninguém ver | Nenhuma credencial nova; duas pessoas aprovam um relatório | Uma credencial capaz de apagar qualquer tenant em qualquer serviço, por HTTP |
| Simulação e aprovação | Não cabem | Fazem parte do fluxo | Cabem |
| Custo | O menor | Um campo no registro, um tópico por serviço, um consumidor no Kanri | Seis rotas, seis escopos, seis clientes |

**Escolhida: B.** É o mesmo desenho de lista e reconciliação do ADR 09. O preço é que a remoção passa a depender de todos os serviços confirmarem: um serviço parado segura o fim, com alerta. Preferimos isso a declarar apagado o que não foi.

Também rejeitadas:

- **Um job central com acesso aos bancos:** junta numa credencial o poder que o ADR 07 separou e copia o schema de cada serviço para fora dele.
- **Cifrar por tenant e destruir a chave:** o ADR 33 já recusou para o arquivo. No Postgres, os dados não são cifrados por tenant hoje, e cifrar documento, nome e valores tiraria índice e busca do Kura. O `48` cifra só CPF e CNPJ, com índice cego, e não usa a chave para apagar.
- **Um tópico só para ordens:** seria um segundo estado do tenant, com outra ordem de entrega. No registro, "está em remoção" chega junto com o estado que o `Gate`, os loops e os consumidores já leem.

### Remoção automática ou aprovada

O ADR 13 deixa o `worker` agir sozinho no fim do prazo. **Muda para duas pessoas**, como no encerramento (`09`, U5): é o ato menos reversível da plataforma, acontece poucas vezes por ano, e o encerramento foi aprovado 90 dias antes, sem ver o que seria apagado. O custo é que um esquecimento atrasa a promessa. Por isso o relatório sai 15 dias antes, e o atraso alerta.

## Decisão

**O Kanri ordena, cada serviço apaga o que é seu e confirma, e o tenant só sai do registro depois de todos confirmarem duas vezes. Antes de apagar, há simulação e aprovação de duas pessoas. Até a ordem de apagar, dá para voltar atrás; depois dela, não.**

### 1. Linha do tempo

| Quando | Fase | O que acontece |
|---|---|---|
| Dia 0 | `closed` | Como hoje: acesso cortado, tokens revogados. Nada é apagado, exceto o contato de recuperação no Kagi, que já sai no encerramento |
| Dia 75 | `simulating` | O Kanri ordena a simulação. Cada serviço conta e publica o relatório |
| Dia 75 a 89 | `awaiting_approval` | Um operador aprova o relatório, um segundo confirma. Alerta no dia 85 |
| Dia 89, com aprovação | `draining`, 24 h ou mais | O Kanri ordena o escoamento: nada novo nasce, e o que já existe termina de ser publicado e lido. Nada é apagado |
| Dia 90, com todos escoados | `erasing` | O Kanri ordena a remoção. **Ponto sem volta** |
| Todos confirmaram | `quarantine`, 31 dias | O tenant continua no registro, para que consumidores recusem eventos atrasados. No fim, cada serviço conta de novo |
| Segunda confirmação | `removed` | Tombstone, `removed_at` e o registro final na trilha da plataforma |
| Fim da remoção + retenção de backup | — | As cópias venceram. A data vai no registro final |

- Sem aprovação no dia 89, nada é apagado: a fase fica em `awaiting_approval`, com alerta crítico. O escoamento começa quando a segunda pessoa confirmar.
- **Toda transição é atômica.** Aprovar, reabrir, pausar e as passagens de fase do `worker` abrem uma transação, travam a linha do tenant (`LockTenant`, como o encerramento já faz), conferem a fase e gravam a nova com o evento do registro no outbox. Entre uma reabertura e a segunda aprovação, ou entre uma reabertura e a ordem de apagar, **só uma vence**: a outra espera a trava, encontra outra fase e responde 409. O registro tem uma partição, então os serviços veem as versões na mesma ordem.
- **Por que 31 dias:** é mais que a maior retenção de tópico declarada no código (30 dias, a DLQ do Kiroku). Uma retenção maior num tópico com dado de tenant obriga a subir a quarentena.
- `tenants` do Kanri ganha a fase e uma tabela `tenant_erasures` guarda relatórios, aprovações e confirmações, sem dado pessoal além do `sub` dos operadores.

### 2. A ordem e a confirmação

O registro ganha um bloco opcional. O leitor atual ignora campo desconhecido, então um serviço antigo não quebra: ele só não confirma, e o fluxo espera.

```json
"status": "closed",
"erasure": {"id": "0199…", "mode": "simulate"}
```

`mode` é `simulate`, `drain`, `erase`, `paused` ou `verify`. Cada troca sobe a `version`. De `erase` em diante, a entrada do tenant fica fechada, inclusive em `paused`: sem o bloco, um serviço voltaria a aceitar eventos e a rodar loops de um tenant apagado pela metade. O Kagi, que não lê o registro, recebe o mesmo bloco no `PUT /v1/tenants/{id}`.

Cada serviço responde com `<serviço>.erasure.reported.v1`, no tópico interno `<serviço>.erasure.v1`, pelo outbox. **A linha é gravada no tenant da plataforma**, com o tenant removido só no corpo: a remoção apaga o outbox do tenant, e a resposta não pode sair junto nem depender do relay dele. O relay de cada serviço passa a rodar também para o tenant da plataforma, que hoje o Kura, o Nagare e o Mamori pulam.

```json
{"erasure_id": "0199…", "tenant_id": "5d1c…", "mode": "erase", "result": "done",
 "classes": [{"name": "subscriptions", "found": 12, "deleted": 12, "remaining": 0},
             {"name": "ledger", "found": 48211, "retained": 48211, "reason": "legal_hold"}],
 "blockers": []}
```

- `result` é `done` ou `blocked`. Números e nomes de classe, nunca conteúdo, URL ou nome de pessoa.
- **Participantes são os serviços instalados** (`kagi`, `kura`, `mamori`, `nagare`, `kiroku`), não os contratados hoje: o cliente pode ter usado e largado um produto. Quem não tem nada responde zero. O Mado fica de fora: só guarda sessões, que duram no máximo 8 horas.
- O serviço republica a resposta a cada hora enquanto a ordem estiver no registro. Uma resposta perdida se cura sozinha, sem o Kanri chamar ninguém.
- O Kanri aceita a resposta só do tópico daquele serviço (ACL por produtor, `08`) e só para o `erasure_id` atual.

### 3. Como um serviço apaga

1. **Escoa (`drain`).** Param os loops que criam dado de negócio e continuam os que esvaziam, como na tabela abaixo. Os consumidores ainda aceitam eventos do tenant, para o Kura projetar e o Kiroku registrar o que o próprio tenant publicou por último. O serviço confirma quando o outbox do tenant está vazio.
2. **Fecha a entrada (`erase`).** O Kanri só ordena 24 horas depois da última confirmação, com os grupos de consumo sem atraso. A partir daí os consumidores descartam os eventos do tenant pelos cabeçalhos. Essa regra vem antes das exceções do ADR 41, inclusive a que sempre aceita fatos do Kanri, e fica em `Registry.Admits`, na `kumi-tenancy`. Se ainda houver bloqueio (mês da trilha por arquivar, bucket inacessível), o serviço responde `blocked` para aquela classe, apaga as outras e tenta de novo.
3. **Apaga em lotes curtos**, uma transação por lote, das tabelas filhas para as mães. Objetos primeiro, linhas que apontam para eles depois: uma queda no meio não deixa objeto sem dono.
4. **Conta o que sobrou** e responde.

| Serviço | Para em `drain` | Continua em `drain` | Continua em `erase` |
|---|---|---|---|
| Kura | agendador, expiração de holds, fechamento diário | relay, projeção, expurgo de idempotência, fila do controle (ADR 43) | nada do tenant |
| Mamori | expiração de decisões, simulações | relay, limpeza | nada do tenant |
| Nagare | `dispatch`, `rewrap` | relay, limpeza | nada do tenant |
| Kiroku | geração de exportações | ingestão, relay, checkpoint, arquivo, retenção | **checkpoint e arquivo**, até o último mês ser arquivado |
| Kagi | nada: a organização já está desativada | relay | nada do tenant |

O loop da remoção e o relay do tenant da plataforma rodam sempre. Assim nenhum bloqueio depende de um loop parado: o outbox esvazia antes de `erase`, e o arquivo da trilha segue até acabar. Um evento que o relay desistiu de publicar também bloqueia, com alerta, e a operação o recoloca na fila (`outbox requeue`, ADR 15).

**Idempotência.** Não há cursor guardado: o progresso é o que ainda existe. Repetir continua de onde parou, e repetir depois do fim apaga zero. Uma tabela local `tenant_erasures`, por `erasure_id` e no tenant da plataforma, guarda quando simulou, quanto havia antes do primeiro `DELETE` e o que respondeu. O número de linhas apagadas é o que havia menos o que sobrou, e por isso não muda com quedas. Uma réplica por serviço apaga por vez, com um prazo de 2 minutos que ela renova; se cair, outra assume.

**Um supervisor só.** Os quatro serviços tinham cada um o seu, e dois nunca paravam o loop de um tenant que saiu. Ele passa a ser o `tenantloop` da `kumi-runtime`: cada loop declara o intervalo em cada modo (`Serving`, `Idle`, `Draining`, `Erasing`) e não roda no modo que não cita.

**Travas no serviço**, para um erro do Kanri não bastar para perder dados:

- só apaga com `status` = `closed` e nunca um tenant `platform`;
- só apaga um `erasure_id` que ele mesmo simulou há 72 horas ou mais;
- não apaga com o registro de tenants velho: uma pausa pode estar a caminho. A ordem é relida antes de cada lote;
- a transação abre no tenant (`kumi.tenant_id`), e o `DELETE` também filtra por `tenant_id`: RLS e consulta precisam errar juntos para atingir outro cliente.

**Papel do banco.** O ADR 21 previa o papel dono. No Kura, no Nagare e no Mamori, o papel de jobs já tem `DELETE`, está sob RLS e não altera schema, então basta. No Kiroku continua o papel de manutenção, o único que executa `purge_entries`.

**O Kagi é a exceção ao RLS.** O schema `casdoor` não tem RLS, e apps e provedores têm `Owner` = `admin`, com o tenant em outra coluna ou no nome. A remoção ali:

- fica num único ponto do motor, que recebe um UUID já validado e recusa vazio, `admin` e a plataforma;
- apaga por `Organization` onde há essa coluna, por `Owner` nas tabelas do tenant e pelo prefixo montado por `BuildProviderKey` nos provedores;
- **não apaga a linha `tenants` do Kagi.** Ela fica com estado, versão e `purged_at`, sem dado pessoal, para que um `PUT` atrasado não recrie a organização.

**Nenhuma tabela esquecida.** Cada serviço declara a classe de toda tabela com dado de tenant: `erase` ou `retain`, com o motivo. Um teste compara a lista com o catálogo do Postgres e falha se uma tabela não tiver classe, como já fazemos com a política de RLS. Nas do `casdoor`, compara com as structs do `Sync2`.

### 4. Simulação e aprovação

A simulação usa as mesmas classes e filtros da remoção e troca só o `DELETE` pela contagem. O relatório mostra, por serviço, quantas linhas e objetos saem, quais ficam e por quê, e os bloqueios.

| Rota do Kanri | Escopo | Quem |
|---|---|---|
| `GET /v1/tenants/{id}/erasure` | `kanri:tenants:read` | operador |
| `POST /v1/tenants/{id}/erasure/simulate` | `kanri:tenants:erase` | operador, MFA recente |
| `POST /v1/tenants/{id}/erasure/approve` | `kanri:tenants:erase` | dois operadores, um de cada vez, MFA recente |
| `POST /v1/tenants/{id}/reopen` e `/reopen/approve` | `kanri:tenants:lifecycle` | dois operadores, MFA recente |

- A aprovação cita o hash do relatório. Uma simulação nova anula as aprovações anteriores. A segunda aprovação tem 24 h, como no encerramento.
- Com bloqueio ou serviço sem resposta, não há o que aprovar: 409.
- O primeiro operador informa o destino da exportação: `delivered` ou `waived`, com a referência do pedido do cliente. Sem isso, 400.
- `kanri:tenants:erase` é separado de `lifecycle`: quem suspende um cliente não precisa poder apagá-lo. Só aceita operador, nunca app, e a mudança da matriz leva o motivo no commit (`42`).

### 5. O que sai, o que fica e por quê

**H** = hipótese, a confirmar com o jurídico. Na dúvida, fica: guardar a mais se corrige depois, apagar a mais não.

| Serviço | Sai | Fica | Por quê |
|---|---|---|---|
| **Kagi** | Pessoas, senhas e fatores, apps e segredos, sessões e tokens, provedores e vínculos de SSO, convites, recuperações, domínios, logos | `tenants` (estado, versão, datas) | Impede recriar a organização |
| | | **H** `audit_log` (ids, IP, ação) | O Marco Civil pede 6 meses de registros de acesso, mais que os 90 dias. A tabela também recusa `DELETE` por trigger |
| **Kura** | Respostas de idempotência, fila do controle, `inbox` e `outbox` já publicado | **H** Todo o resto: lançamentos, contas, saldos, holds, fechamentos, titulares, catálogo e modelo de leitura | Pode haver dever de guarda do cliente regulado. O modelo de leitura não pode ser refeito, porque os tópicos só têm 7 dias |
| **Kura**, com a entrega 30 (`48`) | nada | `holder_documents` sai com os titulares; `tenant_keys` sai por último | Sem a chave do tenant, o documento retido não se lê |
| **Mamori** | Pedidos completos, reservas, contadores, simulações, `outbox` já publicado | **H** Decisões, revisões, políticas e versões, contextos | Explicam por que uma transação passou ou foi barrada. O motivo de uma revisão é texto livre e pode ter dado pessoal |
| **Nagare** | Tudo: assinaturas, URLs, segredos, eventos, entregas, contadores | Nada | É cópia ou configuração sem uso após o encerramento |
| **Kiroku, Postgres** | Entradas, cabeças, checkpoints, estados de alvo, nomes de atores, configuração, exportações | Nada | A trilha de mudanças continua no arquivo |
| **Kiroku, arquivo** | Nada antes do prazo | O arquivo mensal, até o fim da retenção de cada objeto (1 a 10 anos, 5 por padrão) | ADR 33, resposta 2. O lock impede apagar antes |
| **Kanri** | Pedidos de encerramento e reabertura | Tenant, contrato, licenças e o registro da remoção | Prova do contrato e da própria remoção. `licenses` só aceita acréscimo |
| **Mado** | Sessões, que vencem em 8 h | Nada | — |

**Trilha.** `purge_entries` só apaga mudança já arquivada, e o arquivo só grava mês fechado. Essa regra não muda: se houver entrada do mês corrente, o Kiroku responde `blocked` até o mês virar e ser arquivado, cerca de um mês no pior caso. Os outros serviços não esperam por ele; a quarentena, sim. A trilha do cliente recebe fatos até `erase`, para não ficar com um buraco se ele reabrir, mas os atos da remoção vão só para a da plataforma: não criam entrada nova, e o cliente encerrado não lê mais a dele. Um tenant com mudanças na trilha e sem bucket de arquivo fica `blocked`: no SaaS, o bucket passa a ser obrigatório.

**Fim da retenção do arquivo.** Hoje ninguém apaga o arquivo vencido. O Kiroku responde com a maior data de retenção, e o Kanri a guarda. Nessa data, o Kanri abre outra remoção para o mesmo tenant, só para o Kiroku e só com a classe do arquivo, pelo mesmo caminho e com as mesmas aprovações. O mesmo vale para o que o Kura e o Mamori retiveram, quando o jurídico der um prazo.

**Fora dos bancos:**

| Onde | O que fazer |
|---|---|
| Object storage | Apagar pelo `ScopeToTenant`, que prende o prefixo `<tid>/`. O `Delete` do adaptador S3 já remove todas as versões. Vale para logos e exportações. A credencial do Kiroku só pode apagar objeto do arquivo vencido, e o lock garante isso |
| Tópicos comuns | Nada: vencem em 7 dias, e em até 30 na DLQ. A quarentena cobre os dois |
| Tópicos compactados | O dono publica o tombstone da chave do tenant: `kiroku.settings.v1` na remoção e `kanri.tenant.v1` no fim. Em `kagi.actor.v1` (ADR 27), o Kagi manda na remoção um por ator do tenant ainda no tópico, inclusive os esquecidos, com `actorfact.BuildTombstone`. Todo tópico compactado novo entra na lista |
| Chaves | Nenhuma é por tenant: assinatura do Kagi, checkpoint e licença são da plataforma. Os segredos do Nagare são linhas cifradas e saem com elas. **Não se destrói chave** |
| Valkey | Nada: contadores de rate limit vencem sozinhos |
| Logs e traces | Levam o `tid`, não devem levar dado pessoal, e vencem pela retenção do ambiente, que a produção precisa declarar |

**O que se pode prometer ao cliente.** "Apagamos tudo em 90 dias" é falso. O texto correto, até o parecer jurídico:

| Dado | Quando sai |
|---|---|
| Pessoas, acessos, webhooks e o que mais a tabela dá como apagado | A remoção **começa** 90 dias depois do encerramento e costuma acabar no mesmo dia |
| Trilha de auditoria consultável | Até cerca de um mês depois disso, porque o último mês precisa fechar e ser arquivado: perto de 120 dias no pior caso normal |
| Cópias em backup | Até 35 dias depois de cada item acima |
| Arquivo da trilha | No fim da retenção configurada, 5 anos por padrão |
| Lançamentos, titulares e o resto do Kura, decisões do Mamori e registros de acesso do Kagi | Ficam retidos, sem data, até o parecer jurídico |

O registro final traz as datas verdadeiras de cada linha, e é ele que se envia ao cliente. Um bloqueio ou uma aprovação atrasada muda essas datas e gera alerta.

### 6. Backups

Não se edita backup para tirar um cliente. A regra tem três partes:

1. **Prazo máximo de 35 dias** para backup automático e PITR, em todos os bancos, que é o teto do RDS. Snapshot manual com dado de cliente precisa de data para sair, no mesmo limite. É requisito do ambiente de produção, que ainda não existe.
2. **O registro final diz a data** em que a última cópia vence: fim da remoção mais o prazo configurado.
3. **Restaurar traz de volta quem já saiu**, então a restauração tem um passo a mais, antes de abrir o serviço:
   - **de um produto:** o Kanri lista os tenants removidos depois do instante do backup e abre uma remoção nova para cada um, com simulação, 72 horas e aprovação. Enquanto isso o tenant volta ao registro como `closed`, e o `Gate` responde 401;
   - **do Kanri:** ele pode voltar a um ponto em que o tenant estava ativo. Antes de ligar o `worker`, a operação compara encerramentos e remoções com a trilha da plataforma no Kiroku, que é outro banco e tem arquivo com lock.

### 7. Voltar atrás

`closed` deixa de ser final. **Até a ordem de apagar**, inclusive durante o escoamento, dois operadores reabrem o tenant, que volta para `suspended`, nunca direto para `active`: a reativação é um segundo ato, depois de conferir contrato e acesso. A simulação em curso é cancelada, e um novo encerramento conta 90 dias do zero.

| O que não volta com a reabertura | Por quê |
|---|---|
| Contato de recuperação do Kagi | Já é apagado no encerramento; o cliente cadastra de novo |
| Tokens e sessões | Revogados; as pessoas entram de novo |
| Lançamentos agendados que venceram | Viraram `failed` (ADR 21) |
| Eventos e entregas do Nagare com mais de 30 dias | Retenção normal |

O Kagi, ao reativar, liga **todos** os apps do tenant, inclusive os que o cliente tinha desligado. Já acontece na suspensão; a reabertura herda, e a implementação precisa corrigir antes, guardando quem estava ligado.

**Depois da ordem, não há reversão.** `reopen` responde 409. O ADR 21 já aceitou que não se restaura um cliente sozinho. Se algo sair errado no meio, a operação pode **pausar** (o Kanri publica o `mode` `paused`), o que para antes do próximo lote, mas não devolve o que saiu. Pausado, o tenant segue sem poder ser reaberto.

**Exportação.** Enquanto não houver exportação para tenant encerrado, o caminho é exportar **antes** de encerrar, ou reabrir, exportar e encerrar de novo. É pior que o que o `09` prometeu. Uma exportação completa por produto pede ADR próprio.

### 8. Registro na trilha

- Simulação, aprovações, ordem, confirmações por serviço, pausa, reabertura e tombstone viram fatos `kanri.audit.recorded.v1` na trilha da **plataforma**, com os dois operadores, o hash do relatório e as contagens. É essa trilha que prova a remoção: vive fora do tenant, tem cadeia de hash e arquivo com lock.
- O fato leva o `tid`, nunca o nome da empresa nem de pessoas do cliente.
- A reabertura vai nas duas trilhas, porque o cliente volta.
- O `tenant.purged` que o Kagi grava hoje na trilha do tenant deixa de existir: a confirmação ao Kanri o substitui.

### 9. BYOC

A instalação do cliente é dele: ao fim do contrato, ele apaga o ambiente, e nada aqui roda lá. No nosso ambiente, a conta `byoc` tem login no Kagi, trilha no Kiroku e licenças no Kanri, e passa pelo mesmo fluxo. Os supervisores que hoje pulam `byoc` continuam pulando; o loop da remoção, não.

## Desempenho e operação

Nada foi medido: não há código. Análise:

- **Volume:** no Nagare, a retenção de 30 dias já esvaziou eventos e entregas quando chega o dia 90. O peso está em `entries` do Kiroku e nas tabelas do Mamori, cujas chaves começam por `tenant_id`, então o lote acha as linhas por índice.
- **Risco principal:** `purge_entries` apaga tudo num só `DELETE`. Num tenant grande, é uma transação longa que segura o `VACUUM` da tabela de todos. A remoção a chama por janelas curtas de `recorded_at`.
- **Ritmo:** um tenant por vez por serviço, lotes de até 5.000 linhas, pausa entre lotes e `statement_timeout`.
- **Como medir antes de ligar:** p50, p95 e p99 das rotas de outros tenants, com e sem uma remoção de 10 milhões de entradas, `EXPLAIN (ANALYZE, BUFFERS)` do lote e linhas mortas depois. Critério: p99 dos outros tenants sobe no máximo 10%.
- **Métricas e alertas:** idade de cada fase por tenant, serviço sem resposta há 24 h, `blocked` há 24 h, aprovação pendente no dia 85, remoção vencida no dia 90, contagem maior que zero no fim da quarentena.

## Ataque à escolha

1. **"O Kanri comprometido apaga todo mundo."** Ele precisa publicar `closed`, a simulação e, 72 horas depois, a ordem. Os alertas de fase e a trilha da plataforma dão três dias para agir. Não é impossível, é visível.
2. **"Um serviço que nunca responde prende o tenant para sempre."** Prende, com alerta. Um serviço aposentado sai da lista de participantes por mudança de configuração, revisada, nunca por um botão "ignorar".
3. **"A quarentena mantém o tenant no registro além dos 90 dias."** Mantém `tid`, estado, versão e contrato, sem dado pessoal. Tirar antes é o que faz um replay recriar dados.
4. **"A contagem zero prova que apagou?"** Prova para as tabelas declaradas; o teste de cobertura garante que todas estejam declaradas. Não prova nada sobre logs ou cópias manuais, e por isso o registro final lista só o que foi verificado.
5. **"A promessa de 90 dias não se cumpre no Kura."** Correto, até o parecer. O registro final diz `retained` com o motivo, e o contrato com o cliente não deve prometer mais que isso.
6. **"Fica dado de cliente sem dono no Kura, porque o tenant saiu do registro."** Ninguém o acessa por API, e o Kanri lista os tenants com retenção em aberto. É o preço de esperar o jurídico.

## Entregas

| # | Repositório | O que entra | Pronto quando |
|---|---|---|---|
| 1 | kanri | O `worker` para de publicar o tombstone só pelo prazo | Tenant vencido continua no registro, com alerta |
| 2 | libs | Bloco `erasure` no registro, recusa em `Admits`, lista de tenants em operação, contrato do relatório, loop comum e teste de cobertura de tabelas | A conformidade cobre registro com e sem o bloco |
| 3 | kiroku, nagare, mamori, kura, kagi | Simular, apagar, verificar e responder. No Kagi, sai o relógio do logo | Com dois tenants, o outro fica idêntico linha a linha; matar o processo entre lotes e repetir chega a zero; com evento no outbox e mês por arquivar ao receber a ordem, o fluxo termina sozinho |
| 4 | kanri | Fases, aprovações, consumidor dos relatórios, reabertura | O tombstone só sai com todas as confirmações. Teste com Postgres: reabertura e segunda aprovação ao mesmo tempo, e reabertura contra a passagem para `erase`, repetidas; sempre uma vence, a outra recebe 409, e o registro publicado é o da vencedora |
| 5 | mado | Relatório, aprovação e reabertura na área da plataforma | Dois operadores concluem o fluxo no console |
| 6 | kumi-helm, kumi-gitops | Tópicos, ACLs, prazo de backup, passo de restauração | Uma restauração de teste não devolve um tenant removido |

A 1 é independente, pequena e corrige um defeito que já existe. As entregas 3 em `kagi`, `kura` e `mado` esperam a vez na fila da integração do ADR 43. O fluxo só liga em produção depois da 6 e do parecer.

## Perguntas ao dono

**Para o jurídico** (nenhuma verificada; são leituras nossas do texto das normas):

1. **Kura.** A Circular BCB 3.978, art. 67, manda instituições autorizadas guardarem dados de clientes e operações por 10 anos. O dever é do nosso cliente. A Kumi pode ou deve guardar por ele, ou deve entregar os dados e apagar? A LGPD (arts. 16 e 39) trata o fim do tratamento e manda o operador seguir as instruções do controlador.
2. **Titulares no Kura.** Se os lançamentos ficam, nome e documento ficam junto, ou dá para trocá-los por um código?
3. **Registros de acesso.** O Marco Civil, art. 15, pede 6 meses. Vale para a Kumi? Se valer, atinge também a retenção de 90 dias dos acessos no Kiroku, que é a mesma para clientes ativos.
4. **Mamori.** Decisões e revisões seguem o prazo dos lançamentos ou saem aos 90 dias?
5. **Contrato.** O quadro "O que se pode prometer ao cliente", da seção 5, serve como cláusula?

**De produto**, aceitas na avaliação do ADR e reversíveis enquanto não houver código:

6. Duas pessoas aprovam a remoção, em vez de ela ser automática.
7. O encerramento pode ser desfeito até a ordem de apagar.

## Consequências

- **Fica mais fácil:** responder a um cliente ou auditor o que saiu, quando, quem aprovou e o que ficou.
- **Fica mais difícil:** toda tabela, bucket ou tópico compactado novo com dado de tenant precisa declarar o que acontece no encerramento.
- **Contratos que mudam:** registro de tenants (campo opcional), `PUT /v1/tenants/{id}` do Kagi, API e matriz de acesso do Kanri, um tópico novo por serviço. `KAGI_TENANT_PURGE_AFTER` sai.
- **Fica pendente:** a exportação completa de um tenant, e a remoção de uma única pessoa (direito do titular), que é outro fluxo.

## Fontes

- Código lido em 2026-12-24, na `develop`: Kanri (`publish_registry.go`, `tenant.go`), Kagi (`command/tenants.go`), Kiroku (`archive_months.go`, `purge_entries`), `kumi-tenancy` (`registry`), `kumi-storage` (`s3.go`) e as migrações de todos os serviços.
- [Circular BCB 3.978](https://normativos.bcb.gov.br/Lists/Normativos/Attachments/50905/Circ_3978_v6_L.pdf), arts. 1 e 67
- [LGPD, Lei 13.709](https://planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709compilado.htm), arts. 5, 15, 16 e 39
- [Marco Civil da Internet, Lei 12.965](https://www.planalto.gov.br/ccivil_03/_ato2011-2014/2014/lei/l12965.htm), arts. 7 e 15
- [Retenção de backup do RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_WorkingWithAutomatedBackups.BackupRetention.html): de 0 a 35 dias

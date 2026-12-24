# 45: Backup e restauração do Postgres: cópia contínua que ninguém apaga antes da hora, e o que fazer com os eventos

- **Status:** Aceito em 2026-12-24
- **Implementado e testado (2026-12-24):** o backup do CloudNativePG no dev e no local, a restauração num instante escolhido, a restauração depois de perda total, a listagem do que foi desfeito, o realinhamento dos eventos, com todos os produtos e só com o Kura. As regras de alerta carregam no Grafana local e leem as métricas.
- **Não testado:** um alerta disparado de ponta a ponta, qualquer nuvem ou banco gerenciado, o teste trimestral do BYOC, a restauração de um banco grande e a expiração das cópias aos 35 dias.
- **Data:** 2026-12-24
- **Base:** ADR 08 e 15 (outbox, inbox, retenção dos tópicos), 33 (object lock), 35 (segredos), 36 (Postgres do ambiente), 37 (observabilidade), 43 (Mamori), 44 (remoção de dados)
- **Responde:** às perguntas 1 e 2 do `36`. Detalha a seção 6 do `44`

## Contexto

Nenhum chart configurava backup, e não havia objetivo de perda nem de tempo de retorno. Num cliente, um disco perdido ou um `UPDATE` errado custaria o livro de lançamentos.

Três forças puxam em sentidos opostos:

- **Guardar por tempo bastante** para achar o erro e voltar a antes dele, mas **não mais que 35 dias**, porque a remoção de um tenant promete isso (`44`).
- **Quem invade o banco não pode apagar as cópias**, mas o banco precisa de uma credencial para escrevê-las.
- **O banco volta no tempo, o Kafka não.** E um webhook que saiu não volta.

## Decisão 1: ferramenta

| Opção | Contra | Veredito |
|---|---|---|
| Suporte embutido do CloudNativePG | [Sai na 1.32](https://www.postgresql.org/about/news/cloudnativepg-1310-and-1303-released-3480/); o ambiente está na 1.31, a última que o tem | rejeitada |
| `pg_dump` agendado | Volta só à hora do dump: perde até um dia | rejeitada |
| Snapshot de volume | Depende do driver de disco da nuvem; o local não tem | rejeitada |
| **Plugin Barman Cloud** | Exige o cert-manager, também no local. Medido: cerca de 170 MiB a mais, somando cert-manager, plugin e sidecar | **escolhida** |

Uma cópia base por dia e o WAL arquivado a cada minuto em que houver escrita (`archive_timeout: 1min`). A imagem do Postgres fica fixada: a padrão do operador já passou para o 19, e uma cópia só volta na versão principal que a escreveu.

No BYOC com banco gerenciado, vale o backup da nuvem, com os requisitos da seção "BYOC". Sem gerenciado, o caminho suportado é o CloudNativePG com três instâncias e este backup.

## Decisão 2: quem apaga as cópias

| Opção | Contra | Veredito |
|---|---|---|
| Retenção do plugin | A credencial que o banco usa apaga as cópias. Quem toma o banco leva as duas coisas | rejeitada |
| **Object lock de 30 dias e expiração pelo bucket** | Não dá para apagar uma cópia antes, nem por engano nosso, nem a pedido de um cliente | **escolhida** |

- **Trava:** modo `COMPLIANCE`, 30 dias. Ninguém apaga nem encurta. Testado no SeaweedFS: a credencial do backup e a de admin recebem 403 ao apagar a versão.
- **Expiração:** o objeto expira com 32 dias e a versão sai um dia depois. A nuvem arredonda cada prazo para a meia-noite seguinte, então o pior caso é 35 dias, o teto do `44`.
- **Janela garantida:** qualquer instante dos últimos 30 dias.
- **Credencial:** só escreve, lê e lista o bucket de backup. Na nuvem, identidade de workload, sem chave guardada. Apagar versão, mudar a trava ou o ciclo de vida fica com a conta de administração, fora do cluster.

**Limites do local.** O SeaweedFS 4.03 aceita a regra das versões antigas e a ignora: lá, a cópia expirada continua ocupando disco. Ele também deixa quem escreve mudar o ciclo de vida do bucket, o que a nuvem separa por permissão. A trava vale nos dois.

## Decisão 3: cifra e chaves

- **Em repouso:** cifra do lado do servidor, pedida em cada envio. AES256 no dev; na nuvem, `aws:kms` com chave do cliente. Em trânsito, TLS na nuvem; dentro do cluster local, HTTP, como os outros buckets.
- **Onde fica a chave:** no KMS da nuvem, nunca no banco nem no bucket. Os pods só têm permissão de usá-la. Rejeitamos a chave entregue por nós a cada envio (SSE-C): ela viveria num Secret do cluster, e o desastre que leva o cluster levaria a chave.
- **Se a chave se perder, as cópias se perdem, sem volta.** Por isso a chave do KMS não pode ser apagada pela conta que opera o cluster, tem a maior espera de exclusão da nuvem (30 dias na AWS) e um alerta quando alguém agenda a exclusão.

**O backup do banco não basta.** O Kagi, o Mado e o Nagare cifram colunas com chaves que ficam fora do Postgres (`35`), e o Kagi e o Kiroku assinam com chaves de lá. Um banco restaurado num cluster novo, com Secrets gerados de novo, tem os segredos de webhook, os de segundo fator e os dos provedores de login ilegíveis.

| Perdeu | Efeito | Volta? |
|---|---|---|
| Senhas de banco | O `kumi-provision` aplica as novas | Sim, sozinho |
| `nagare-webhook-secrets` | Nenhum webhook é assinado; cada cliente rotaciona o segredo | Só com a chave |
| `kagi-cipher` | Segundo fator (TOTP) e segredos dos provedores de login ilegíveis; cada pessoa e cada tenant os cadastra de novo | Só com a chave |
| `kura-holders`, com a entrega 30 (`48`) | Todo CPF e CNPJ de titular ilegível. Lançamentos, saldos e nomes continuam certos | Só com a chave |
| `kumi-access.pem` | Tokens emitidos deixam de valer; as pessoas entram de novo | Sim, com chave nova |
| `kiroku-checkpoint.pem` | As assinaturas antigas só conferem com a parte pública guardada | Só para o que vier |
| `mado-sessions` | As pessoas entram de novo | Sim |

No BYOC essas chaves já moram no gerenciador de segredos ou no KMS do cliente (`35`), fora do cluster, e esse cofre precisa de recuperação própria. No dev e no local elas morrem com o cluster, de propósito.

## Decisão 4: objetivos

| | Objetivo | Medido no local (banco de 500 MB) | Por quê |
|---|---|---|---|
| **Perda (RPO)** | 5 minutos | 48 s, com lançamentos leves e o pod congelado no meio do minuto | O arquivamento sai a cada minuto; o resto é folga para o envio. O RDS [envia o log a cada 5 minutos](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_PIT.html): prometer menos exigiria outra réplica |
| **Retorno (RTO)** | 1 hora, da decisão de restaurar até os serviços no ar | 40 s de restauração, 7 s de eventos, 24 s para parar e 24 s para subir os serviços | O tempo cresce com o banco e com o WAL a repetir. A hora inclui conferir e decidir, que são o maior pedaço |

- Uma hora é hipótese até ser medida no tamanho real de cada cliente. O primeiro teste de restauração de uma instalação grava o número dela, e o contrato usa esse.
- A perda de um nó não é caso de backup: com três instâncias, uma réplica assume.
- A perda conta da última escrita arquivada. Se o arquivamento para, ela cresce sem limite: daí o alerta.

## Decisão 5: o que se restaura

**Voltar a um instante do passado é por produto. A instância inteira só volta ao último instante arquivado.**

A restauração sempre cria um cluster novo ao lado do atual, que segue no ar enquanto se confere. Depois, só o produto afetado aponta para o novo (`database.host` dele). Voltar todos para desfazer um erro de um só apagaria dados bons dos outros seis, e a trilha do Kiroku junto. A perda total é o único caso sem escolha, e nele o instante é o fim do arquivo.

O cluster antigo não sai sozinho: o `Cluster` tem `Prune=false,Delete=false` no Argo CD, e apagá-lo é um ato à parte, depois da conferência.

## Decisão 6: os eventos

Depois de voltar ao instante T, há dois problemas opostos.

### Eventos que faltam

Um consumidor que também voltou perdeu o que gravou entre T e o que estava lendo, mas o grupo no Kafka já passou dali. Medido em dois testes: **402 e 221 lançamentos sumiriam da leitura do Kura**, para sempre.

| Opção | Contra | Veredito |
|---|---|---|
| Voltar o grupo para antes de T | Relê também os eventos de lançamentos que não existem mais e os põe de volta na leitura | rejeitada |
| `core-kura reproject` | O mesmo, desde o começo do tópico, e recusa um tópico que já perdeu o começo | rejeitada |
| **Grupo no fim e outbox republicado** | Um passo a mais, com os serviços parados | **escolhida** |

O outbox do banco restaurado tem exatamente os eventos do que existe em T. `restore/events.sh reconcile`, no `kumi-gitops`, põe o grupo no fim e marca como não publicado o que o outbox criou nos últimos 10 minutos antes de T. O relay publica de novo com o mesmo id, e quem já tem o evento o descarta pelo inbox. Medido: a diferença foi a zero nos dois testes, sem nenhum lançamento a mais. No segundo, só o Kura voltou e os outros serviços ficaram no ar.

**A exceção é o Kiroku.** O que ele registrou aconteceu, mesmo que depois tenha sido desfeito. O grupo dele volta para antes de T e relê tudo.

O grupo dos nomes (`kiroku-directory`, `27`) volta ao **início** do tópico, que é compactado e tem o estado de hoje. Sem isso, um Kiroku restaurado voltaria a mostrar o nome de quem pediu para ser esquecido depois de T.

**Até onde a republicação cobre:**

- O outbox guarda por 7 dias o que publicou. O banco restaurado tem os 7 dias **anteriores a T**, porque a limpeza só roda com o serviço no ar. Então a idade de T não limita a republicação: uma cópia de 20 dias atrás também republica.
- O limite é o **atraso do consumidor em T**. A margem padrão é de 10 minutos. Se um consumidor estava mais atrasado que isso, use `MARGIN` maior, até 7 dias. O inbox guarda 60 dias (`15`), então repetir é seguro. Além de 7 dias de atraso, o evento não está em lugar nenhum.
- O que depende de T recente é o Kafka. Com **T há mais de 7 dias**, o tópico já não tem os primeiros eventos depois de T: a listagem abaixo sai incompleta, e o script avisa, e o Kiroku, se também voltou, fica com um buraco entre T e 7 dias atrás. A decisão 5 evita o segundo caso. Para o primeiro, o cluster antigo ainda tem os lançamentos: compare os dois bancos antes de apagá-lo.

### Eventos do que não existe mais

O Kura voltou a T, mas os outros serviços já consumiram eventos de depois de T, e webhooks já saíram.

**Como listar:** `restore/events.sh list` lê dos tópicos os eventos desde T e tira os que estão no outbox restaurado. Sobra o que foi desfeito, com hora, tenant, tipo, objeto, id e quantos webhooks foram entregues. Testado com carga no Kura: 1.762 eventos listados, exatamente os que existem no banco atual e não no restaurado, e os 5 webhooks marcados como entregues no Nagare (linhas semeadas para o teste) contados certo. No Kanri a lista traz também o `kanri.registry.checkpointed.v1`, que é o sinal periódico do registro e se ignora.

**O que fazer com cada um:**

| Serviço | O que ficou lá | O que se faz |
|---|---|---|
| **Kiroku** | Entradas do que foi desfeito | **Nada se apaga:** a trilha é só de inserção e encadeada, e o ato aconteceu. A lista é anexada ao registro do incidente. Os produtos não têm hoje um fato "restaurado para T"; quem lê a trilha só vê a diferença pelo incidente |
| **Nagare** | Eventos e entregas; o sistema do cliente já agiu | Não há como recolher. A operação manda a cada tenant a lista dos ids entregues, para ele desfazer do lado dele. As pendentes ainda saem quando o Nagare voltar, e nenhum comando as cancela: por isso a lista roda de novo depois que a fila dele esvazia |
| **Mamori** | Decisões confirmadas e o uso dos limites | Não consome o Kafka: o Kura o chamará por HTTP (`43`, ainda não ligado). O limite fica gasto até o período virar, o que erra para o lado de barrar. Não se volta o Mamori: ele atende também quem não usa o Kura |
| **Kura, leitura** | Nada: volta junto com a verdade | O passo anterior já resolve |
| **O cliente** | Transações que ele acha que fez | Recebe a lista e decide o que lançar de novo |

**A chave de idempotência de um lançamento desfeito.** O Kura restaurado não a conhece, então repetir o pedido lança de novo, que é o que se quer. Com o Mamori ligado, não: ele responde `settled`, e o Kura recusa com 422 e pede outra chave (`43`). O aviso ao cliente precisa dizer isso: **lance de novo com chave nova, e só o que está na lista**.

**Restaurar o Kagi traz de volta acessos retirados.** Pessoas removidas, senhas trocadas e apps revogados depois de T voltam a valer. A mesma lista, para o banco `kagi`, mostra cada mudança; a operação a refaz antes de abrir o login.

## Decisão 7: um tenant removido depois do instante restaurado

A remoção do `44` ainda não existe em código, e hoje nenhum tenant é removido. Quando existir, estes passos vêm antes de ligar os serviços:

**De um produto**, com o Kanri no presente:

1. Listar no Kanri os tenants com `removed_at` posterior a T e os que estavam em `erasing` ou `quarantine`.
2. Para cada removido, abrir uma remoção nova: o tenant volta ao registro como `closed`, com versão maior que a do tombstone, e o `Gate` responde 401. Seguem a simulação, as 72 horas e as duas aprovações.
3. Os que estavam em `erasing` recebem a ordem de novo; os em `quarantine` voltam a `erasing`, porque a contagem do fim acharia linhas.
4. Só então ligar o produto. O registro final da remoção ganha a data nova em que a última cópia vence: a restauração gerou cópias novas com o dado, e **os 35 dias recomeçam**.

**Da instância inteira**, em que o Kanri volta junto:

1. Com tudo parado, `restore/events.sh list` com `DATABASES=kanri` mostra os fatos do Kanri que o banco não tem mais: encerramentos, aprovações, remoções e licenças emitidas. Como a instância só volta ao último instante, a lista cobre a perda inteira.
2. A operação refaz esses atos no Kanri antes de ligar o `worker`. Sem isso, um tenant removido voltaria como ativo.
3. O `44` mandava conferir com a trilha do Kiroku. Na mesma instância ele voltou junto, então a fonte é o tópico. Numa instalação com o Kiroku em outra instância, valem as duas.

## Decisão 8: teste periódico e alertas

**Uma cópia que nunca foi restaurada não é um backup.**

| Onde | Quem | Frequência | O que prova |
|---|---|---|---|
| Ambiente local | Quem muda o chart, o operador, o plugin ou a versão do Postgres | A cada mudança dessas | Que a configuração restaura |
| Produção da Kumi | A operação, com um segundo operador que confere | Por trimestre, e antes do primeiro cliente | Os números reais de perda e retorno, no tamanho real |
| BYOC | O cliente, com o nosso roteiro | Na instalação e por trimestre | O mesmo, na conta dele |

O teste restaura num cluster ao lado, sem trocar nenhum serviço, roda a verificação do Kura, anota os tempos e apaga o cluster de teste. Leva minutos e não para nada. Ele é manual de propósito: não há ambiente permanente onde agendá-lo. O primeiro ambiente de produção o transforma em rotina agendada.

**A verificação do Kura** hoje só existe nos testes do repositório dele (`tests/invariants`). O comando `core-kura verify` entra na fila do Kura e passa a ser o passo oficial.

**Alertas.** O Collector lê as métricas de cada instância, e as regras vão no chart `kumi-lgtm`:

| Alerta | Quando | Por quê |
|---|---|---|
| `PostgresBackupLate` | Mais de 26 horas sem cópia base | O agendamento tenta uma vez por dia e **não repete a que falhou**. Aconteceu no teste: o object storage ficou sem memória no meio da cópia |
| `PostgresArchiveStalled` | Mais de 5 segmentos esperando por 5 minutos | A perda possível cresce, e o disco do banco enche |
| `PostgresMetricsMissing` | Nenhuma instância com métricas por 10 minutos | Sem métrica, os outros dois ficam mudos |

No dev e no local os alertas só aparecem no Grafana: não há para quem avisar. Produção precisa de um destino, que é pendência do `37`.

## BYOC com banco gerenciado: requisitos

Nada disto foi criado nem testado numa nuvem.

- PITR ligado, com retenção de **30 a 35 dias**. Snapshot manual com dado de cliente tem data para sair, no mesmo teto.
- Cópias protegidas contra a conta que opera o cluster: cofre com trava (na AWS, o AWS Backup com Vault Lock), em outra conta.
- Cifra com chave do cliente no KMS, com as regras da decisão 3.
- Alta disponibilidade em mais de uma zona. Perder a região só está coberto com cópia em outra, que é escolha e custo do cliente.
- A mesma ordem de restauração: instância nova ao lado, conferir, `list`, parar, `reconcile`, trocar o `database.host`. O script usa só SQL e o admin do `kumi-provision`, sem superusuário.
- Os dois primeiros alertas acima, com as métricas da nuvem.

## Ataque à escolha

1. **"Ninguém apagar por 30 dias quebra um pedido de remoção da LGPD."** O `44` já promete até 35 dias para as cópias, e uma cópia não se edita. O que muda é que não dá para adiantar.
2. **"Um backup envenenado também fica travado."** Fica, e é o preço. A janela de 30 dias existe para voltar a antes dele.
3. **"O script abre o RLS do outbox."** Só dentro da transação que faz o `UPDATE`, com os serviços parados e pelo admin, que já pode tudo ali. Ele confere que os serviços pararam antes de começar.
4. **"Republicar gera webhook repetido?"** Não para quem ficou no presente: o id é o mesmo, e o Nagare o descarta. Se o Nagare voltou junto, pode repetir a entrega de quem recebeu nos últimos instantes. O contrato já é de pelo menos uma vez, com id para o cliente descartar.
5. **"48 segundos de lançamentos perdidos é muito para um ledger."** É o pior caso, o de perder todas as instâncias. Zerar pede réplica síncrona, que cobre a queda de um nó e custa latência em todo lançamento. É decisão de quando houver um cliente com esse requisito.

## Consequências

- **Fica mais fácil:** dizer a um cliente quanto se perde, em quanto tempo volta e quando o dado dele sai das cópias.
- **Fica mais difícil:** restaurar deixa de ser só do banco. Todo serviço novo com outbox ou consumidor entra no `restore/events.sh`.
- **O local pesa mais:** o cert-manager passa a rodar nele.
- **Contratos:** nenhum muda. `componentDefaults.replicas: 0` passa a valer nos charts; antes virava 1.
- **Pendente:** `core-kura verify`; destino dos alertas; um fato na trilha que diga "restaurado para T"; o primeiro teste num banco grande.

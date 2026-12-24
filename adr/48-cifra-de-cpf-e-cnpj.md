# 48: CPF e CNPJ cifrados no Kura, com índice cego para achar e não repetir

- **Status:** Aceito em 2026-12-24. Nada implementado ainda: é a entrega 30, depois da 3.6 do ADR 43 e da entrega 19
- **Não testado:** nada foi implementado. A checagem da migração foi testada num Postgres 18, e o custo da cifra foi medido isolado; o do KMS não
- **Data:** 2026-12-24
- **Base:** ADR 07 (RLS), 08 (eventos), 23 (trilha), 33 (arquivos), 35 (segredos), 43 (Mamori), 44 (remoção de dados), 45 (backup), 47 (cifra em trânsito e no disco)
- **Ajusta:** `08`, `35`, `44` e `45`, na seção "O que muda nos outros ADRs"

## Contexto

O `47` cifra o caminho e o disco. Quem lê o banco por dentro, por uma injeção de SQL, uma cópia restaurada ou uma credencial de leitura, ainda vê o CPF em texto claro. Este ADR trata disso.

| Onde o CPF e o CNPJ estão hoje | Por quanto tempo |
|---|---|
| `kura_holders.holders.document`, com índice único por tenant | Enquanto o titular existir |
| `kura_read.holders.body`, a cópia para leitura | Idem |
| Outbox do Kura e tópico `kura.holder.v1` | 7 dias |
| `core-kura-projector.retry` e `.dlq`, e os do Kiroku, se um evento falhar | 7 dias no dev; o `44` admite até 30 |
| `idempotency_keys.request_hash`: SHA-256 **sem chave** do pedido com o CPF e o nome | 7 dias |
| Cópias do banco | Até 35 dias |

O hash sem chave não protege sozinho: sem contar os dígitos verificadores, um CPF tem um bilhão de combinações, que uma máquina testa em minutos. O nome no mesmo pedido atrapalha, mas não é segredo.

**Correção ao levantamento.** O roadmap e o `08` dizem que o CPF vai para o Nagare. No código, **não vai**: o catálogo de webhooks não tem evento de titular, e o que não está nele não é consumido. Nenhum cliente recebe CPF por webhook, e cifrar não quebra webhook nenhum. Também estão limpos:

- **Mamori:** recebe o id do titular, nunca o documento (`43`).
- **Trilha do Kiroku:** guarda só o nome do campo pessoal, não o valor. A cadeia de hash nunca viu um CPF, então nada é reescrito.

**O que este ADR não resolve:** o cliente pode escrever um CPF no `alias` da conta ou no `metadata` de um lançamento, e esses campos **vão** para o webhook. Não dá para distinguir um CPF de outro número de 11 dígitos. O contrato passa a dizer que não é lugar para dado pessoal.

## Decisão 1: como cifrar

| Opção | Contra | Veredito |
|---|---|---|
| `pgcrypto`, no banco | A chave passa pelo SQL, e quem está no banco é de quem queremos esconder | rejeitada |
| Cifra determinística, que dá para comparar | Um segredo só para ler e para comparar. Quem lê duas linhas iguais já sabe que são a mesma pessoa, sem chave nenhuma | rejeitada |
| Cofre de tokens num serviço à parte | Mais um serviço no caminho de cada titular, para um campo | rejeitada |
| Google Tink no lugar da `kumi-keys` | É madura, mas traria um segundo formato de cifra ao lado do que o Kagi, o Nagare e o Mado já usam, com casos de conformidade | rejeitada |
| **`kumi-keys` para o valor, e um índice cego (HMAC-SHA-256) para comparar** | Duas chaves, e uma tabela a mais | **escolhida** |

Cifra e HMAC vêm da biblioteca padrão do Go. O formato (`kk1`, AES-256-GCM com a chave de dados embrulhada pelo KMS) já existe.

### Uma chave de dados por tenant, não por linha

Hoje a `kumi-keys` pede uma chave nova ao KMS **a cada valor cifrado**. Serve para poucos segredos. Numa lista de 100 titulares, seriam até 100 chamadas ao KMS para abrir uma página.

| Opção | Contra | Veredito |
|---|---|---|
| Uma chave por valor (hoje) | Até 100 chamadas de rede por página | rejeitada |
| Reusar em memória por um tempo | Quem cadastra um titular por hora continua com uma chave por linha | rejeitada |
| **Uma chave por tenant, embrulhada pelo KMS e guardada no banco** | Uma tabela nova, `tenant_keys` | **escolhida** |

O texto cifrado leva junto a chave embrulhada, como hoje. Por isso quem lê não precisa da tabela, e a cópia para leitura pode ficar em outro banco. O cache por cabeçalho que já existe passa a acertar sempre: **uma chamada ao KMS por tenant, por pod, a cada 5 minutos**.

O id do titular entra como dado autenticado da cifra, e **não** no embrulho da chave, que é do tenant inteiro. Assim, trocar o texto cifrado de uma linha pelo de outra faz a leitura falhar. Hoje a `kumi-keys` só amarra o tenant e a finalidade.

### O índice cego

`HMAC-SHA-256(chave do tenant, finalidade + documento normalizado)`, com chave **separada** da que cifra, também embrulhada em `tenant_keys`.

| Onde calcular | Contra | Veredito |
|---|---|---|
| No KMS (`GenerateMac`, Vault) | Uma chamada de rede por cadastro. Na AWS, a chave HMAC [não tem troca automática](https://docs.aws.amazon.com/kms/latest/developerguide/hmac.html). Quem toma o pod já lê os documentos pela outra chave, então pouco protege a mais | rejeitada |
| Local, com hash lento (Argon2id) | Pesa no cadastro. Só ajuda se vazar a chave do índice e não a da cifra, e as duas têm a mesma proteção | rejeitada |
| **Local, com a chave na memória** | A chave vive no processo | **escolhida** |

**O que o índice revela:** que duas linhas do mesmo tenant são a mesma pessoa, e a unicidade já impede duas. Entre tenants não revela nada, porque a chave é outra. Continua sendo dado pessoal, e sai com o titular.

## Decisão 2: o banco

```text
holders            document sai; entra document_cipher
holder_documents   (tenant_id, key_version, document_index) único, holder_id
tenant_keys        (tenant_id, purpose, version) único, wrapped_key, status
```

- O índice fica em tabela própria, com uma linha por versão de chave, para que trocar a chave não exija mudar colunas.
- As duas tabelas têm RLS forçada e classe de remoção (`44`).
- O banco perde a checagem de formato do documento, porque não o vê mais. Ela já existe no domínio, que passa a ser o único lugar.
- Dois cadastros simultâneos do mesmo CPF continuam decididos pelo índice único: um entra, o outro recebe `KURA-0025`.
- `request_hash` passa a usar o índice cego no lugar do documento e a ser um HMAC. A versão do formato sobe.

**Os outros hashes de pedido ficam como estão.** O do lançamento, no Kura, e o da decisão, no Mamori, cobrem o `metadata`, onde o cliente pode ter posto um CPF contra o que o contrato diz.

- **Kura:** o próprio `metadata` está em claro na linha do lançamento. O hash não revela nada a mais.
- **Mamori:** ele guarda só parte do `metadata`, e do resto só o nome da chave (`43`). Se o único valor que falta for um CPF, quem tem a linha consegue testá-lo contra o hash. É um risco real e estreito, que aceito: fechar pede uma chave no caminho do lançamento, e o lançamento não pode depender do KMS.

## Decisão 3: a API e a busca

**O contrato de quem lê não muda:** `GET /holders` e `GET /holders/{id}` seguem devolvendo o documento completo, com a mesma permissão e o mesmo registro de leitura sensível.

**A busca por CPF não existe hoje.** O console só filtra as linhas já carregadas, e quem recebe `KURA-0025` não tem como achar o titular que já existe. O índice cego permite resolver isso:

| Opção | Contra | Veredito |
|---|---|---|
| `GET /holders?document=` | O CPF entra na URL, e daí em log de proxy, trace e histórico | rejeitada |
| Devolver o id existente no `KURA-0025` | Quem só pode cadastrar descobriria quem já é cliente | rejeitada |
| **`POST /v1/holders/lookup`, com o documento no corpo** | Um `POST` que só lê | **escolhida** |

Devolve zero ou um titular. Exige a permissão de leitura, é registrada como leitura sensível e tem limite de chamadas próprio, para não virar teste de CPF em massa. Responde do banco de escrita, onde está o índice, o que respeita a regra de que todo `GET` vai para a leitura e o resto para a escrita. O registro da leitura não leva o documento.

## Decisão 4: o evento

| Opção | Contra | Veredito |
|---|---|---|
| Continuar em texto claro, só com TLS e ACL | O CPF fica 7 dias no disco do Kafka, e mais tempo numa fila de erro | rejeitada |
| Tirar o documento do evento | A cópia para leitura vem do evento e ficaria sem ele | rejeitada |
| **Levar `document_cipher` no lugar de `document`** | Quebra o evento | **escolhida** |

O texto cifrado é gravado uma vez, no cadastro, e reenviado igual em cada evento, porque cifrar de novo daria outro valor e pareceria mudança.

**O documento não pode ser corrigido hoje.** Conferido no contrato (`PATCH` diz que `document` e `type` não mudam), no comando e no `UPDATE`, que não toca na coluna. Então ignorar o cifrado na trilha não esconde nada. Se um dia ele puder mudar, o evento ganha `document_version`, que sobe a cada correção: a trilha mostra que mudou, sem o valor nem o índice. **Quem abrir essa edição acrescenta o campo na mesma entrega.**

**Quem consome `kura.holder.v1`:**

| Consumidor | O que muda |
|---|---|
| Projeção do Kura | Grava o cifrado; quem decifra é o `GET` |
| Kiroku | Um campo novo já é tratado como pessoal, então o valor não entra na trilha. Precisa ignorar `document_cipher` na comparação, senão uma troca de chave pareceria mudança do titular |
| Nagare, Mamori, Mado | Nada |

**Mantenho `v1`.** A regra do `08` pediria `v2`, com os dois tópicos no ar. Não há consumidor externo, e o único tópico é o de quem desenvolve. Se um cliente entrar antes, vira `v2`.

## Decisão 5: nome, e-mail e telefone

| Dado | Cifrar por campo? | Por quê |
|---|---|---|
| CPF e CNPJ | **Sim** | Identificam sozinhos, não mudam, servem a fraude, e só precisam de comparação exata |
| Nome do titular | **Não agora** | Vai precisar de busca por parte do nome, que a cifra impede. Fica com TLS, disco cifrado, RLS e papel de banco |
| E-mail e telefone (Kagi) | **Não** | São a chave de login do motor e a busca do console. O Kura não os tem |
| `metadata` | **Não** | Conteúdo do cliente, com o aviso no contrato |

O custo de deixar o nome de fora é concreto: um vazamento do banco mostra nome e saldo juntos, sem o CPF. Se o dono ou um cliente não aceitar isso, a peça já estará pronta, e o preço é abrir mão da busca por nome. **Decidir antes do primeiro cliente**, porque depois é uma migração com dado real.

Valores e saldos também não: o banco precisa somá-los.

## Trocar chaves

| O que trocar | Como | Reescreve linha? |
|---|---|---|
| Chave do KMS | Automática no KMS, que guarda as versões antigas | Não |
| Chave que cifra, de um tenant | Versão nova em `tenant_keys`; um comando recifra as linhas nos dois bancos, em lotes | Sim |
| Chave do índice, de um tenant | Cadastro novo grava nas duas versões; o comando preenche a nova para os antigos; a leitura muda; a antiga sai | Sim |

As duas últimas só acontecem com suspeita de vazamento. Não há troca agendada: o volume por tenant fica muito abaixo do limite do AES-GCM com nonce aleatório, de 2³² usos por chave. O comando, `core-kura rotate-holder-keys`, pode parar e continuar, e é testado com cadastros acontecendo ao mesmo tempo. O texto cifrado antigo no Kafka expira em 7 dias; nas cópias, em 35.

## O que o cruzamento com outros ADRs muda

- **Remoção (`44`):** nada de destruir a chave para apagar os dados. O `44` já recusou, e as linhas são apagadas de verdade. `holder_documents` sai com os titulares, e `tenant_keys` por último. O destino dos titulares segue esperando o jurídico.
- **Backup (`45`):** a cópia tem o documento cifrado e a chave embrulhada, mas não a do KMS. Restaurar noutro cluster exige acesso a ela. Entra uma linha na tabela de chaves perdidas: **perdeu a chave `kura-holders`, perdeu todos os documentos, sem volta.** O dinheiro continua certo; os clientes reenviam os documentos.
- **KMS fora do ar:** lançamento, saldo e extrato não param, porque não leem documento. Cadastrar e ver titular respondem 503 quando o cache vence. O alerta é por taxa de erro do KMS.

## Ataque à escolha

1. **"Quem toma o pod do Kura lê tudo."** Lê. Cifra por campo protege do banco, da cópia e do Kafka, não do processo que precisa do dado. Cada chamada ao KMS fica registrada fora do alcance dele, mas uma por tenant, não por CPF.
2. **"A chave do índice na memória permite testar todos os CPFs."** Sim, em minutos, para aquele tenant. Quem chega lá já tem a chave que decifra. Por isso as duas têm a mesma proteção, e não vale pagar mais por uma.
3. **"Com `document` na resposta da lista, 100 CPFs saem por página."** Sim, e cada leitura fica na trilha. Mascarar na lista é decisão de produto, com quebra de contrato. Não a misturo aqui.
4. **"É muito para um campo."** São duas tabelas, uma extensão da lib e um comando. A alternativa barata, o hash sem chave, dá falsa segurança.

## Migração

**Não há dado de produção.** A migração recusa rodar se houver titular gravado, com a mensagem de recriar o ambiente local. É mais honesto do que manter um caminho de conversão que ninguém usaria.

**A checagem não pode confiar num `SELECT` comum.** O papel que migra é dono da tabela, mas a RLS é forçada e ele não tem tenant definido. Testado num Postgres 18, com um dono comum e titulares de dois tenants:

| Como conta | Resultado |
|---|---|
| `SELECT` direto | **0 linhas**: a migração seguiria e apagaria o documento de todos |
| Com `row_security = off` | Erro: a RLS filtraria. Seguro, mas nunca passa |
| `NO FORCE` e `row_security = off`, na mesma transação | **2 linhas** |

A migração usa a terceira forma e religa o `FORCE` antes de terminar. O `ALTER TABLE` trava a tabela até o fim, então ninguém cadastra entre a checagem e a mudança. Se um passo falhar, tudo volta. Se um dia o papel não for dono, dá erro, nunca zero. O mesmo vale para `kura_read.holders`.

**Teste obrigatório:** titulares em dois tenants, migração rodando como `kura_owner`. Ela recusa, os documentos continuam lá e o `FORCE` continua ligado. Sem titular nenhum, passa.

**Se um cliente entrar antes**, o plano é outro, e precisa do ok do dono:

1. Criar as tabelas e a coluna nova. O serviço grava nos dois formatos, e o evento sai como `v2`.
2. Um comando cifra os antigos em lotes e confere que toda linha decifra para o original.
3. A leitura passa para o cifrado. Uma semana de observação, em que voltar ainda é possível.
4. Apagar a coluna antiga. **Daqui não se volta**, só pelo backup.
5. O CPF em claro some do Kafka em 7 dias, das filas de erro em até 30 e das cópias em até 35. Só então se diz ao cliente que acabou.

## Quanto custa

Medido num container de 4 CPUs, só a operação: abrir um documento, **0,07 µs**; calcular o índice, **0,47 µs**. Uma página de 100 titulares custa cerca de 7 µs de cifra. O que pesa é a primeira leitura de cada tenant, que espera o KMS, e isso ainda não foi medido.

**Medir, antes e depois, na mesma máquina, três execuções alternadas:** cadastro, leitura de um, lista de 100 e a busca nova, com p50, p95, p99, vazão e alocações, cache quente e frio. O frio precisa de um KMS de verdade ou de um atraso simulado declarado. Um milhão de titulares no banco, com `EXPLAIN ANALYZE` no índice único. A carga de lançamentos roda junto, só para provar que não mudou. **Limite:** com cache quente, p99 de leitura até 5% acima de antes, além da variação entre execuções iguais.

## Entregas

Tudo isto é a entrega 30, depois da 3.6 (Kura e Mamori) e da 19 (chaves na AWS).

| Ordem | Repositório | O que | Pronto quando |
|---|---|---|---|
| 1 | `libs` | Na `kumi-keys`: chave de dados reutilizável, registro amarrado à cifra e índice com chave | Casos de conformidade novos; os antigos passam sem mudança; trocar a linha faz a leitura falhar |
| 2 | `kiroku` | Ignorar `document_cipher` na comparação | Evento com o cifrado trocado não gera mudança |
| 3 | `kumi-helm`, `kumi-gitops` | Chave `kura-holders`, e acesso ao KMS para o Kura | O ambiente sobe do zero |
| 4 | `kura` | Tabelas, cifra, evento, `lookup`, hash do pedido e o comando de troca | Ver abaixo |
| 5 | `mado` | Busca por documento pelo `lookup` | Acha um titular que não está na página carregada |

**Pronto quando, no Kura:**

- A busca por um CPF de teste em todas as tabelas, nos tópicos do Kafka, nas filas de erro, nos logs e numa cópia restaurada não acha nada.
- Dois cadastros simultâneos do mesmo CPF: um entra, o outro recebe `KURA-0025`. O mesmo CPF em dois tenants tem índices diferentes.
- Trocar as duas chaves com cadastros em andamento não perde nem duplica ninguém.
- A migração recusa com titulares de dois tenants, rodando como `kura_owner`.
- **Restauração em outro cluster:** com a chave `kura-holders`, os documentos abrem, o `lookup` acha e um CPF repetido é recusado. Sem ela, o Kura diz qual chave falta, e os lançamentos funcionam.
- Com o KMS fora do ar, lançamentos seguem.
- Os números de antes e depois estão no README.

A ordem 2 vem antes da 4 porque, no meio do caminho, o Kiroku precisa aceitar o evento novo.

## O que muda nos outros ADRs

- **`08`:** o evento de titular passa a levar o documento cifrado. Que ele não chega ao Nagare já foi corrigido lá.
- **`35`:** entra a chave `kura-holders`.
- **`44`:** duas tabelas do Kura ganham classe de remoção.
- **`45`:** uma linha nova na tabela de chaves perdidas.

## O que o dono decidiu (2026-12-24)

1. **O nome do titular fica sem cifra por campo**, para manter a busca por parte do nome. O custo aceito: um vazamento do banco mostra nome e saldo juntos.
2. **O evento `kura.holder.v1` muda sem criar um `v2`**, enquanto não houver cliente.

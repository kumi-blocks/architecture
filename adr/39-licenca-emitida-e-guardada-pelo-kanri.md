# 39: Licença emitida, renovada e guardada pelo Kanri; o formato continua JWS ES256

- **Status:** Aceito em 2026-12-22 (KUM-135)
- **Data:** 2026-12-22
- **Base:** ADR 04 seção 6 (licença), 09 seções 5 e 6 (BYOC sem plano de controle, escritas humanas), 13, 21, 22 (chave e pacote), 35 (nenhum OpenBao roda hoje), 40 (MFA recente), 41 (extensões)
- **Ajusta:** `22` (segunda chave embutida desde já; o Kanri registra antes de assinar; `deployment_id` deixa de ser conferido e o vínculo passa a ser o hash do `tenants.json`, o que revê a seção 5), `09` seção 5 (rotas, quem baixa, e adulterar o arquivo deixa de ser aceito), `04` seção 6 (nomes das claims)

## Contexto

Verificado no código:

- A licença é um JWS compacto. `alg` e `typ` são fixos e o `kid` é procurado numa lista de chaves embutida no binário (`libs/kumi-license/go/license/token.go`). A lista tem **uma** chave real, e não está vazia como o ADR 22 dizia.
- A emissão é manual, pela CLI `tools/kumi-license`. O Kanri não guarda nada: ninguém responde quais licenças existem, quando vencem e com que chave foram assinadas.
- O cliente não vê nem baixa a licença.
- `LICENSE_DEPLOYMENT_ID` só é comparado se estiver preenchido, e quem preenche é o cliente.
- O `tenants.json` do BYOC **não é assinado** nem conferido contra a licença (`registry.ReadFile`): editar o arquivo acrescenta tenants ou aumenta limites.
- O Kanri não sabe quem é BYOC. Todo tenant vai para `kanri.tenant.v1`, e os nossos workers abrem loops para um cliente que roda em outro lugar.

## Opções de formato

| Formato | Veredito |
|---|---|
| **JWS ES256 (atual)** | **Fica.** Já segue o que a [RFC 8725](https://www.rfc-editor.org/rfc/rfc8725.txt) pede: algoritmo fixo, uma chave para um algoritmo, `typ` explícito. É o único algoritmo da `kumi-keys`, e Transit e KMS o assinam |
| X.509 | Prova quem tem uma chave privada; aqui não há chave do cliente a provar. Produto e prazo virariam extensões ASN.1. A Red Hat usa certificados porque eles também [autenticam a máquina nos serviços dela](https://access.redhat.com/node/7051773) (a razão é inferência nossa) |
| PASETO | Não é RFC: o [draft expirou](https://datatracker.ietf.org/doc/draft-paragon-paseto-rfc/). O risco que ele elimina (troca de algoritmo) já está fechado |
| Arquivo assinado com Ed25519 | Bom, e o [FIPS 186-5](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.186-5.pdf) aprova. Exige um segundo algoritmo na `kumi-keys` sem ganho de segurança para este uso |
| Servidor de licença ou ativação online | Dá revogação real, mas muitos BYOC não têm saída para a internet (ADR 04), e uma queda nossa viraria queda do cliente |
| Híbrido (consulta opcional) | Quem quer burlar bloqueia a consulta. Dois caminhos de código por nada |

Produtos comparáveis fazem o mesmo, um arquivo assinado que se confere offline: [Confluent](https://docs.confluent.io/confluent-cli/current/command-reference/kafka/license/confluent_kafka_license_update.html), [Grafana Enterprise](https://grafana.com/docs/grafana/latest/administration/enterprise-licensing/) e [MinIO AIStor](https://docs.min.io/aistor/operations/licenses/) usam JWT; [Elastic](https://raw.githubusercontent.com/elastic/elasticsearch/main/x-pack/plugin/core/src/main/java/org/elasticsearch/license/LicenseVerifier.java) e [Redpanda](https://raw.githubusercontent.com/redpanda-data/redpanda/dev/src/v/security/license.cc) usam envelope próprio com RSA e chave pública embutida.

## Decisão

### 1. Claims (quebra o formato atual; não há cliente em produção)

- `products`: só o que se vende (`kura`).
- `registry_sha256` (novo): SHA-256, em hexadecimal minúsculo, dos bytes do `tenants.json` emitido junto. Presente no BYOC; ausente na licença do nosso SaaS.
- Sai `plugins`, que nenhum produto lê. `deployment_id` fica só como rótulo.
- **Extensões não entram na licença** (ADR 41): vêm com qualquer produto, e ligar ou desligar uma não pode exigir reemissão. O Nagare passa a aceitar qualquer licença válida com ao menos um produto. O Kiroku continua sem conferir licença: situação comercial não para trilha de auditoria.

### 2. Vínculo com a instalação

Kura e Nagare recusam um `tenants.json` cujo hash não bate com a licença verificada. Uma comparação só cobre tenants, produtos e limites. `LICENSE_DEPLOYMENT_ID` sai: uma conferência que o cliente desliga não controla nada. O Kiroku lê o mesmo arquivo sem conferir.

- **A regra vale nos dois sentidos.** Licença com `registry_sha256` só serve com `TENANCY_FEED=file`; licença sem ele é recusada com `file`. Sem isso, trocar o registro para um Kafka do próprio cliente pularia a conferência.
- **Bytes exatos.** O hash é do arquivo como está no disco, e a mesma leitura é conferida e interpretada. Nada é normalizado: um editor que acrescenta uma quebra de linha invalida o par, de propósito. Um codificador só, na `kumi-tenancy`, serve ao Kanri e à CLI, e o Kanri guarda os bytes (`bytea`, nunca `jsonb`).
- **Quem confere é o leitor do registro**, não a abertura da licença: o `migrate up` só usa a licença.

| Momento | Par que não bate |
|---|---|
| Reload | O serviço relê a licença e compara de novo. Se ainda não bate, mantém o último registro bom, registra erro, a idade do registro cresce e a leitura seguinte (60 s) tenta outra vez. É o que cura a troca pela metade |
| Início | Não sobe até o par bater |

**Armadilha:** um par errado que fica no lugar não derruba nada na hora, mas impede o próximo reinício ou pod novo. Por isso os dois arquivos trocam num `apply` só do Secret, o chart os monta **num volume só** no Kura e no Nagare (o kubelet troca o volume inteiro de uma vez; hoje são dois), o `kumi-license verify` confere o par antes da entrega, e o erro aparece em métrica e em `GET /kura/v1/license`.

**Custo aceito.** O ADR 22 seção 5 rejeitou o registro dentro da assinatura porque suspender um tenant passaria a exigir a chave. O hash traz esse custo de volta: mudar estado, produto ou limite no arquivo exige licença nova, e o `write-tenants` sai. Aceitamos porque no BYOC a troca já dependia de o cliente instalar o arquivo; quem não paga não recebe a renovação. Numa instalação dedicada operada por nós, suspender passa a pedir o operador da chave na fase A.

**Limite:** uma cópia inteira da instalação, com os mesmos dados e o mesmo arquivo, funciona. Um binário alterado também. Isso se trata no contrato (ADR 04: a licença não é DRM).

### 3. Chave de assinatura

- **Embutir agora uma segunda chave pública, reserva**, com a privada só offline. Se a primeira vazar, dá para reemitir na hora para instalações que já confiam na reserva. Depois do primeiro cliente isso só chegaria com upgrade. Quem gera a reserva é o dono; até lá o código funciona com uma chave só.
- **Fase A (sem infra nova):** o Kanri entrega um **rascunho** (claims e `tenants.json` prontos), o operador o assina com a CLI e a chave offline cifrada, e **registra** o token no Kanri, que o verifica e guarda. Sem o rascunho, a CLI escreveria outro `version` e outro `updated_at`, e o hash nunca bateria.
- **Fase B (quando houver OpenBao em produção):** o Kanri assina pelo Transit, com a mesma chave importada, não exportável, e política que só permite `sign` nela. O `kid` não muda. O provider `local` é recusado para emissão fora do build `kumi_dev`.
- Rotação: a do ADR 22 seção 3 (publicar a chave nova, esperar, trocar). O Kanri lista as licenças vivas por `kid`, o que diz quando a antiga pode sair.

### 4. Validade, carência e renovação

- `expires_at` = o menor entre `contract_ends_on` + 30 dias e `not_before` + 13 meses; `warn_days = 60`. A carência é regra de emissão, não campo do formato. O Kanri mostra as duas datas.
- O efeito do vencimento continua o do ADR 04: recusa operação administrativa e `migrate up`; **nunca para o caminho do dinheiro**.
- Renovar é emitir outra licença, que substitui a anterior no histórico. O produto relê o arquivo de hora em hora, sem reinício.

### 5. Revogação

**Não existe revogação offline.** No Kanri, "substituída" ou "cancelada" muda o histórico e bloqueia o download; o arquivo instalado vale até vencer. O que limita o estrago é o prazo (por isso o teto de 13 meses) e, no vazamento da chave, um release sem aquele `kid`, que só alcança quem atualiza. A tela diz isso a quem cancela.

### 6. Emissão pelo Kanri

`tenants` ganha `kind` (`saas`, `byoc` ou `platform`), que não muda depois de criado, e `contract_ends_on`, obrigatório no `byoc`.

**Um tenant `byoc` gera dois registros diferentes:**

| | No nosso `kanri.tenant.v1` | No `tenants.json` dele |
|---|---|---|
| `kind` | `byoc` | **ausente**, que vale `saas` |
| `products` | vazio | os do contrato |
| `extensions` | só `kiroku`, sempre ligado: a trilha da conta dele (login no nosso Kagi, licenças) | as duas, sempre ligadas (ADR 41 seção 8) |

Se o arquivo levasse `kind: byoc`, o Kura do próprio cliente pularia o tenant (ADR 41 seção 7), e relay, holds, agendador e fechamento parariam.

**O tenant `platform`** é criado pelo próprio Kanri ao subir, já ativo, sem plano e com a identidade dada como aplicada: o Kagi recusa com 409 o estado do tenant da plataforma, e o reconciliador tentaria para sempre. Contrato, ciclo de vida e extensões recusam esse tenant. A licença do **nosso SaaS** (ADR 04) pertence a ele: uma pessoa emite, e o CD só baixa. Como não há contrato, ela cobre tudo o que se vende e usa o teto de 13 meses.

Tabela `licenses`, só de inclusão, com exceção das colunas de cancelamento e substituição: id, tenant, `kid`, claims, token, bytes do `tenants.json`, origem (`registered`, `issued`), quem, motivo, datas, substituída por.

| Rota | Escopo |
|---|---|
| `GET /kanri/v1/tenants/{id}/licenses/draft` (fase A) | `kanri:licenses:read` |
| `POST /kanri/v1/tenants/{id}/licenses/register` `{token, reason}` (fase A) | `kanri:licenses:issue` |
| `POST /kanri/v1/tenants/{id}/licenses` `{reason}` (fase B) | `kanri:licenses:issue` |
| `POST /kanri/v1/tenants/{id}/licenses/{lid}/cancel` `{reason}` | `kanri:licenses:issue` |
| `GET /kanri/v1/tenants/{id}/licenses`, `GET /kanri/v1/licenses?expiring_within_days=60`, `GET .../{lid}/package` | `kanri:licenses:read` |
| `GET /kanri/v1/tenant/licenses`, `GET .../{lid}/package` (o próprio cliente) | `kanri:tenant_licenses:read` |

- O escopo `kanri:licenses:read` já existe para o arquivo de registro e passa a cobrir o rascunho e o pacote.
- Produtos, tenants e prazo **vêm do contrato**, não do corpo. O registro refaz as claims e o `tenants.json` a partir da linha do tenant e recusa um token que discorde. Se o contrato mudou depois do rascunho, é preciso outro. Um operador não consegue licenciar o que não foi contratado.
- O pacote é um zip com `license.jwt` e `tenants.json`, nos bytes guardados, e substitui `registry-file`. Dentro de um JSON, a extração do arquivo poderia mudar os bytes. O da plataforma só tem `license.jwt`.
- Se o contrato mudar depois da emissão, o Kanri marca a licença como diferente do contrato até sair outra.
- Emitir, registrar e cancelar pedem MFA recente e recusam token de app (ADR 40).
- **Um operador basta.** O conteúdo é derivado do contrato, tem prazo e não move dinheiro. Exigir dois travaria uma renovação urgente. O segundo operador continua onde o ato é irreversível: fechar tenant.
- Auditoria: `license.registered`, `.issued`, `.cancelled` e `.downloaded` nas duas trilhas (ADR 41 seção 7).

### 7. Como o cliente vê e baixa

- **O que emitimos:** o tenant BYOC tem organização no **nosso** Kagi, sem produtos. O admin dele entra no nosso console e vê só conta (com a trilha dela), plano e licenças, com download. Por isso o Kagi recebe `kiroku` para ele. Nada do contrato nem da licença se escreve por ali.
- **O que está instalado:** o Kura expõe `GET /kura/v1/license` (id, produtos, prazo, estado; nunca o token), e o Mado da instalação mostra. Não fala conosco. No nosso SaaS a rota responde 404: a licença ali é da Kumi, não do cliente.
- Quem não quer login no nosso console recebe o pacote por canal privado. No cluster ele continua sendo o Secret `kumi-license`.

## Consequências

- Quebra: claims da licença, `issue-byoc`, `write-tenants`, `registry-file`, `LICENSE_DEPLOYMENT_ID` e os dois volumes no chart.
- No desenvolvimento o registro também é por arquivo, então a licença de dev leva o hash do `config/tenants.json` de cada repositório, e a CLI a emite a partir do arquivo.
- O histórico existe desde a fase A, sem esperar o OpenBao.
- Clientes BYOC passam a ter pessoas no nosso Kagi, só para conta e licença.

## Como verificar

- `tenants.json` com um tenant a mais ou um limite maior: Kura e Nagare não sobem, e num reload mantêm o último arquivo bom. O mesmo com um só espaço a mais.
- Trocar os dois arquivos com intervalo entre eles, nas duas ordens: o serviço segue e termina com o par novo.
- Licença de BYOC com `TENANCY_FEED=kafka`, e licença sem `registry_sha256` com `file`: não sobem.
- Rascunho, assinatura pela CLI, registro e pacote: o Kura sobe com o pacote baixado, e abre os loops do tenant.
- Token assinado pela chave reserva é aceito; por chave fora da lista, recusado.
- Registrar um token com produto fora do contrato é recusado.
- Um tenant `byoc` não abre loop no Kura nem no Nagare, e a trilha da conta dele é legível e tem retenção.
- A licença do nosso SaaS aparece na lista de vencimentos.
- O token de um cliente não lê a licença de outro.

## Decisões do dono (2026-12-22)

1. Clientes BYOC **entram** no nosso console, só para conta, plano e licenças. O canal privado continua para quem não quiser.
2. **Um** operador emite.
3. Carência de **30 dias** e teto de **13 meses**.
4. **Duas pessoas** guardam a chave reserva offline. Falta o dono gerá-la.

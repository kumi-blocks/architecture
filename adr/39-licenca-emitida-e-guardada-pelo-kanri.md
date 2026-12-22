# 39: Licença emitida, renovada e guardada pelo Kanri; o formato continua JWS ES256

- **Status:** Proposto em 2026-12-22 (KUM-135)
- **Data:** 2026-12-22
- **Base:** ADR 04 seção 6 (licença), 09 seções 5 e 6 (BYOC sem plano de controle, escritas humanas), 13, 21, 22 (chave e pacote), 35 (nenhum OpenBao roda hoje), 40 (MFA recente), 41 (extensões)
- **Ajusta:** `22` (segunda chave embutida desde já; o Kanri registra antes de assinar; `deployment_id` deixa de ser conferido e o vínculo passa a ser o hash do `tenants.json`), `09` seção 5 (rotas e quem baixa), `04` seção 6 (nomes das claims)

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
- `registry_sha256` (novo): hash do `tenants.json` emitido junto. Obrigatório com o registro por arquivo (BYOC); ausente na licença do nosso SaaS.
- Sai `plugins`, que nenhum produto lê. `deployment_id` fica só como rótulo.
- **Extensões não entram na licença** (ADR 41): vêm com qualquer produto, e ligar ou desligar uma não pode exigir reemissão. O Nagare passa a aceitar qualquer licença válida com ao menos um produto. O Kiroku continua sem conferir licença: situação comercial não para trilha de auditoria.

### 2. Vínculo com a instalação

Kura e Nagare recusam um `tenants.json` cujo hash não bate com a licença verificada. Uma comparação só cobre tenants, produtos e limites. Se o hash não bate num reload, o serviço relê a licença antes de recusar, porque os dois arquivos trocam juntos. `LICENSE_DEPLOYMENT_ID` sai: uma conferência que o cliente desliga não controla nada. O Kiroku lê o mesmo arquivo sem conferir.

**Limite:** uma cópia inteira da instalação, com os mesmos dados e o mesmo arquivo, funciona. Um binário alterado também. Isso se trata no contrato (ADR 04: a licença não é DRM).

### 3. Chave de assinatura

- **Embutir agora uma segunda chave pública, reserva**, com a privada só offline. Se a primeira vazar, dá para reemitir na hora para instalações que já confiam na reserva. Depois do primeiro cliente isso só chegaria com upgrade.
- **Fase A (sem infra nova):** o operador assina com a CLI e a chave offline cifrada, e **registra** o arquivo no Kanri, que o verifica e guarda.
- **Fase B (quando houver OpenBao em produção):** o Kanri assina pelo Transit, com a mesma chave importada, não exportável, e política que só permite `sign` nela. O `kid` não muda. O provider `local` é recusado para emissão fora do build `kumi_dev`.
- Rotação: a do ADR 22 seção 3 (publicar a chave nova, esperar, trocar). O Kanri lista as licenças vivas por `kid`, o que diz quando a antiga pode sair.

### 4. Validade, carência e renovação

- `expires_at = fim do contrato + 30 dias`, com teto de 13 meses, e `warn_days = 60`. A carência é regra de emissão, não campo do formato. O Kanri mostra as duas datas.
- O efeito do vencimento continua o do ADR 04: recusa operação administrativa e `migrate up`; **nunca para o caminho do dinheiro**.
- Renovar é emitir outra licença, que substitui a anterior no histórico. O produto relê o arquivo de hora em hora, sem reinício.

### 5. Revogação

**Não existe revogação offline.** No Kanri, "substituída" ou "cancelada" muda o histórico e bloqueia o download; o arquivo instalado vale até vencer. O que limita o estrago é o prazo (por isso o teto de 13 meses) e, no vazamento da chave, um release sem aquele `kid`, que só alcança quem atualiza. A tela diz isso a quem cancela.

### 6. Emissão pelo Kanri

`tenants` ganha `kind` (`saas`, `byoc` ou `platform`) e `contract_ends_on`. Um tenant `byoc` vai para o `kanri.tenant.v1` **sem produtos**, só com a trilha da conta dele (login no nosso Kagi, licenças) no nosso Kiroku: Kura e Nagare não abrem loop para ele (ADR 41 seção 7). A licença do **nosso SaaS** (ADR 04) pertence ao tenant `platform`: uma pessoa emite, e o CD só baixa. Tabela `licenses`, só de inclusão, com exceção das colunas de cancelamento: id, tenant, `kid`, claims, token, origem (`registered`, `issued`), quem, motivo, datas, substituída por.

| Rota | Escopo |
|---|---|
| `POST /kanri/v1/tenants/{id}/licenses/register` `{token, reason}` (fase A) | `kanri:licenses:issue` |
| `POST /kanri/v1/tenants/{id}/licenses` `{reason}` (fase B) | `kanri:licenses:issue` |
| `POST /kanri/v1/tenants/{id}/licenses/{lid}/cancel` `{reason}` | `kanri:licenses:issue` |
| `GET /kanri/v1/tenants/{id}/licenses`, `GET /kanri/v1/licenses?expiring_within_days=60`, `GET .../{lid}/package` | `kanri:licenses:read` |
| `GET /kanri/v1/tenant/licenses`, `GET .../{lid}/package` (o próprio cliente) | `kanri:tenant_licenses:read` |

- O escopo `kanri:licenses:read` já existe para o arquivo de registro e passa a cobrir o pacote.
- Produtos, tenants e prazo **vêm do contrato**, não do corpo. O registro recusa um token que discorde dele. Um operador não consegue licenciar o que não foi contratado.
- O pacote é `license.jwt` + `tenants.json`, e substitui `registry-file`.
- Emitir, registrar e cancelar pedem MFA recente e recusam token de app (ADR 40).
- **Um operador basta.** O conteúdo é derivado do contrato, tem prazo e não move dinheiro. Exigir dois travaria uma renovação urgente. O segundo operador continua onde o ato é irreversível: fechar tenant.
- Auditoria: `license.registered`, `.issued`, `.cancelled` e `.downloaded` nas duas trilhas (ADR 41 seção 7).

### 7. Como o cliente vê e baixa

- **O que emitimos:** o tenant BYOC tem organização no **nosso** Kagi, sem produtos. O admin dele entra no nosso console e vê só conta, plano e licenças, com download. Não há rota de escrita.
- **O que está instalado:** o Kura expõe `GET /kura/v1/license` (id, produtos, prazo, estado; nunca o token), e o Mado da instalação mostra. Não fala conosco.
- Quem não quer login no nosso console recebe o pacote por canal privado. No cluster ele continua sendo o Secret `kumi-license`.

## Consequências

- Quebra: claims da licença, `issue-byoc`, `registry-file`, `LICENSE_DEPLOYMENT_ID` no chart.
- O histórico existe desde a fase A, sem esperar o OpenBao.
- Clientes BYOC passam a ter pessoas no nosso Kagi, só para conta e licença.

## Como verificar

- `tenants.json` com um tenant a mais ou um limite maior: Kura e Nagare não sobem, e num reload mantêm o último arquivo bom.
- Token assinado pela chave reserva é aceito; por chave fora da lista, recusado.
- Registrar um token com produto fora do contrato é recusado.
- Um tenant `byoc` não abre loop no Kura nem no Nagare, e a trilha da conta dele é legível e tem retenção.
- A licença do nosso SaaS aparece na lista de vencimentos.
- O token de um cliente não lê a licença de outro.

## Perguntas abertas (só o dono decide)

1. **Clientes BYOC com login no nosso console?** Recomendo sim. A alternativa é só o canal privado.
2. **Um ou dois operadores para emitir?** Recomendo um.
3. **Carência de 30 dias e teto de 13 meses?** São números comerciais.
4. **Quem guarda a chave reserva offline?** Recomendo duas pessoas.

# 22: Chave de assinatura da licença e pacote do BYOC

- **Status:** Aceito em 2026-12-24 (proposto em 2026-12-17, KUM-123). A chave existe e a pública está embutida na `kumi-license`. Pendente: a chave de reserva (`39`, seção 3), a assinatura pelo Kanri com o Transit e o OpenBao em produção
- **Data:** 2026-12-17
- **Base:** ADR 04 seção 6 (licença), ADR 09 seção 5 (pacote do BYOC), ADR 12 (`kumi_dev`), ADR 13 seção 9 (`tenants.json`), ADR 21 (registro por arquivo no BYOC)
- **Completa:** o "Pendente" da `kumi-license` e a linha "Emissão de licença no Kanri" do ADR 13 seção 10
- **Ajustado por:** `39` (segunda chave embutida, registro no Kanri antes do Transit, `LICENSE_DEPLOYMENT_ID` sai; a seção 5 muda: o hash do `tenants.json` entra na licença, e suspender passa a exigir a chave).

## Contexto

O que existe no código (lido nesta sessão):

- `libs/kumi-license/go/license`: formato JWS ES256 (`typ: kumi-license+jwt`, `kid` = thumbprint RFC 7638), `Issue(ctx, Signer, License)`, `Verifier`, `Checker` e `trusted_keys.json` embutido por `go:embed`, **vazio** quando este ADR foi escrito. Com o arquivo vazio, `NewVerifier` falha e nenhum produto pode ligar o `Checker` fora do `kumi_dev` (ADR 12).
- `libs/kumi-license/cmd/kumi-license`: uma CLI que já assina, com a chave vinda de `LICENSE_SIGNING_KEY` (PEM na variável de ambiente) ou da porta `kumi-keys` (`local`, `vault`, `aws`). O binário compilado (15 MB) estava commitado.
- `libs/kumi-tenancy/go/registry`: o `FileFeed` lê o `tenants.json` do BYOC (`TENANCY_FEED=file`, `TENANCY_FEED_FILE`, padrão `/etc/kumi/tenancy/tenants.json`), uma lista JSON de `registry.Record`. Ninguém gera esse arquivo hoje.
- O Kanri é Go e vai emitir licenças no SaaS (`POST /v1/licenses`, `kanri:licenses:issue`), assinando pela porta `kumi-keys` (ADR 04).

Falta decidir a chave (algoritmo, onde vive, rotação e revogação), como o pacote do BYOC é emitido e instalado, e onde fica a ferramenta.

## Decisões

### 1. Algoritmo: ES256 (ECDSA P-256 com SHA-256)

| Opção | A favor | Contra | Veredito |
|---|---|---|---|
| **ES256** | Já é o formato verificado pela `kumi-license`; a porta `kumi-keys` só aceita ES256 (ADR-0032); Vault/OpenBao Transit, KMS, HSM e YubiKey (PIV) suportam P-256; verificação na stdlib | Assinatura não determinística: depende de um bom gerador aleatório (o do Go e o do Transit são) | **Escolhida** |
| Ed25519 | Determinística, chaves e código menores | A porta `kumi-keys` não tem Ed25519; um segundo `alg` no verificador abre a pergunta de qual aceitar; ganho real nenhum para um arquivo emitido poucas vezes | Rejeitada |
| RSA-PSS 3072 | Suporte universal | Chave pública e assinatura muito maiores; nada a ganhar sobre P-256 | Rejeitada |

**Formato da chave.** A privada é uma chave EC P-256 em PKCS#8 (ou SEC 1) PEM quando está fora de um cofre, ou uma chave `ecdsa-p256` do Transit. A pública vai em `trusted_keys.json` como `{"kid","kty":"EC","crv":"P-256","x","y"}`, com o `kid` igual ao thumbprint RFC 7638 (a lib recusa uma entrada em que o `kid` não bate com a chave). O `kid` não depende de onde a chave mora: a mesma chave importada no Transit mantém o `kid`.

### 2. Onde a chave privada vive

| Opção | Contra | Veredito |
|---|---|---|
| Arquivo no repositório, no chart ou no `KEYS_LOCAL_DIR` (chave em texto no disco) | Qualquer cópia do disco ou backup leva a chave | Rejeitada para a chave real; o provedor `local` fica só para testes |
| Variável de ambiente `LICENSE_SIGNING_KEY` (o que a CLI fazia) | A variável vaza para processos filhos, para `ps eww` e para o histórico do shell se for escrita à mão | Rejeitada; sai da CLI |
| AWS KMS | Não é self-hosted; prende a chave raiz da Kumi a uma conta de nuvem | Rejeitada; o fator `awskms` sai da CLI (e o SDK da AWS com ele) |
| HSM ou YubiKey por PKCS#11 | cgo e driver nativo na CLI; o Kanri precisa assinar sem uma pessoa com o token na mão | Rejeitada na v1 |
| **Agora: chave gerada offline, guardada cifrada em PKCS#8 com `openssl` ou com `age` (senha no gerenciador de senhas), entregue à CLI só pela entrada padrão** | Depende de disciplina de quem opera; a chave fica em memória do processo durante a assinatura | **Escolhida para a fase 1** |
| **Depois: a mesma chave importada no OpenBao/Vault Transit, não exportável, assinando pela porta `kumi-keys`** | Exige o OpenBao no ar para emitir (não para verificar) | **Escolhida para o Kanri** |

Fase 1 (até o Kanri emitir):

- A chave é gerada por `openssl` e vai direto, por pipe, para a cifra: `openssl pkcs8 -topk8 -v2 aes-256-cbc` (a usada na chave `v1`, sem instalar nada) ou `age -p`, que deriva a senha com scrypt e resiste melhor a força bruta. Com o `openssl` do macOS, a senha tem de ser longa e aleatória. O texto aberto da chave nunca é gravado. O arquivo cifrado fica fora de qualquer repositório, com uma cópia num segundo meio (pendrive cifrado ou cofre do gerenciador de senhas). A senha fica no gerenciador de senhas.
- A CLI recebe a chave com `-key-stdin`: `age -d … | kumi-license issue-byoc -key-stdin …`. Ela não lê arquivo de chave, não aceita a chave por argumento, não grava a chave e não a escreve em log nem em mensagem de erro (os erros do parser não carregam bytes da chave).

Fase 2 (Kanri): a chave é importada no Transit (`transit/keys/kumi-license/import`, BYOK) como `ecdsa-p256`, `exportable=false`, `allow_plaintext_backup=false`. O `kid` não muda, então nenhuma release é necessária. O Kanri e a CLI assinam com `KEYS_PROVIDER=vault` e o anel `kumi-license` (`LICENSE_SIGNING_RING`). A cópia cifrada da fase 1 continua guardada offline como recuperação de desastre: perder a chave obriga uma release com chave nova **e** a atualização de todo cliente BYOC, o que é bem mais caro do que manter um backup cifrado.

### 3. Rotação: mais de uma chave confiável, e quem assina escolhe qual

O verificador aceita qualquer `kid` de `trusted_keys.json`. Uma release antiga só confia nas chaves que ela embute, e um cliente BYOC atualiza quando quer. Por isso:

1. **Pré-publicar.** A chave nova (`v2`) é gerada e só a pública entra em `trusted_keys.json`, ao lado da antiga, numa release.
2. **Continuar assinando com a antiga** para todo cliente cuja versão instalada ainda não conhece a `v2`. Uma licença assinada com uma chave que a release do cliente não conhece é recusada: na releitura o `Checker` mantém a anterior, mas na próxima partida o produto não sobe. A CLI tem `-kid` para escolher a versão do anel (no Transit) e `verify -trusted-keys <arquivo da release do cliente>` para conferir antes de entregar.
3. **Trocar o padrão** para a `v2` quando todas as versões com suporte a conhecerem.
4. **Retirar a `v1`** de `trusted_keys.json` só depois que a última licença assinada com ela vencer ou for reemitida com a `v2`.

Sem a escolha do `kid`, a rotação forçaria todo cliente a atualizar antes de renovar, ou derrubaria o produto na partida. Com o Transit, a `v2` é um `rotate` do anel; na fase 1, é outro arquivo cifrado.

### 4. Revogação

- **Chave comprometida:** uma release tira o `kid` de `trusted_keys.json`, e todas as licenças são reemitidas com a chave nova **antes** da release (passo 2 da rotação ao contrário: a licença nova primeiro, a imagem depois). Um cliente que não atualiza continua aceitando licenças forjadas com a chave velha. Isso é aceito: o cliente BYOC tem o binário e poderia tirar a verificação de qualquer jeito. A licença é um controle contratual, não DRM (ADR 04: "quem garante é o contrato"). A assinatura impede que um terceiro ou um descuido produza uma licença que pareça nossa.
- **Uma licença só:** não há revogação individual offline, e uma lista de licenças revogadas embutida no binário teria o mesmo alcance que a troca de chave, com mais um arquivo a manter. Ela é rejeitada. O que limita uma licença é o `expires_at` (contratos de até um ano) e o `deployment_id` (`LICENSE_DEPLOYMENT_ID` no chart).

### 5. Licença e arquivo de tenant: dois arquivos, um pacote, um comando

| Opção | Contra | Veredito |
|---|---|---|
| Um arquivo só, com o registro do tenant dentro do payload assinado | Suspender um tenant ("troca do arquivo", `09` seção 5) passaria a exigir a chave de assinatura; a licença do SaaS não tem tenant; o `FileFeed` e o `Checker` teriam que ler o mesmo arquivo com formatos misturados | Rejeitada |
| `tenants.json` com assinatura própria | Sem ganho: o `09` já mostrou que adulterar o arquivo só mexe no que a licença permite | Rejeitada |
| **Dois arquivos (`license.jwt` e `tenants.json`) gerados juntos pelo mesmo comando, com os mesmos produtos** | O cliente pode editar o `tenants.json`; isso só afeta a própria instalação dele | **Escolhida** |

O `tenants.json` é a lista que o `registry.ReadFile` aceita, com um registro:

- `tenant_id`: obrigatório na emissão. Ele precisa ser o mesmo em toda renovação, porque é a coluna `tid` dos dados (ADR 21) e o `TENANCY_TENANT_ID` do Kagi. A CLI não gera um tenant novo sozinha, para uma renovação não trocar o tenant por engano;
- `version`: o instante da emissão em segundos Unix, sempre crescente sem que ninguém guarde contador;
- `status`: `active` por padrão, ou `suspended`/`closed` (`-tenant-status`);
- `products`: os mesmos da licença, cada um com o direito padrão (sem `rate` e sem `resource_limits`: no BYOC sem plano, não há limite, ADR 04);
- `updated_at`: o instante da emissão.

A CLI lê de volta o `tenants.json` que escreveu, pelo `registry.ReadFile`, antes de terminar. O arquivo que sai é, por construção, um que a `kumi-tenancy` aceita.

### 6. Como o cliente recebe e instala

- Entrega: os dois arquivos, por canal privado (o mesmo do contrato), mais o resumo que a CLI imprime (`license_id`, `tenant_id`, `kid`, validade). Não há segredo no pacote: a licença é pública por natureza (só a assinatura importa) e o `tenants.json` não tem credencial.
- Instalação: um Secret do Kubernetes com as duas chaves, montado pelo chart em dois volumes com `items` (não `subPath`, para o Secret atualizar sem reinício): `/etc/kumi/license/license.jwt` (`LICENSE_FILE`) e `/etc/kumi/tenancy/tenants.json` (`TENANCY_FEED_FILE`).

  ```bash
  kubectl create secret generic kumi-license --from-file=license.jwt --from-file=tenants.json
  ```

- Renovação ou suspensão: troca do Secret (`kubectl create secret … --dry-run=client -o yaml | kubectl apply -f -`). A licença é relida em até `LICENSE_CHECK_EVERY` e o registro em até `TENANCY_FEED_RELOAD_EVERY`, sem reinício.
- Os valores do chart (nome do Secret, os dois volumes, `LICENSE_DEPLOYMENT_ID`) ficam para o card dos charts, junto com o `TENANCY_FEED=file` que o ADR 21 já pede.

### 7. Onde fica a emissão e o comando

| Opção | Contra | Veredito |
|---|---|---|
| CLI em `libs/kumi-license/cmd` (como estava) | A emissão do BYOC compõe duas libs (licença e registro de tenants); a lib carregaria um binário e as dependências do `kumi-keys` e da `kumi-tenancy` num repositório de bibliotecas | Rejeitada |
| Uma lib nova de emissão usada pelo Kanri e pela CLI | Quase nada para pôr nela: assinar já é `license.Issue` e o registro já é `registry.Record`; uma terceira lib só embrulharia as duas | Rejeitada |
| **CLI em `tools/kumi-license`**; a lógica reaproveitável continua nas libs (`license.Issue`, `license.BuildTrustedKey`, `registry.Record`, `registry.ReadFile`) | O Kanri repete a montagem de um registro (o ADR 13 seção 9 já faz isso no `registry-file`) | **Escolhida** |

Os binários de operação e desenvolvimento ficam em `tools` (`dev-issuer`, `kumi-apitools`). O Kanri assina com o mesmo `license.Issue` e o próprio adaptador `kumi-keys`, sem importar a CLI.

Comandos (`go build -o .bin/kumi-license .` em `tools/kumi-license`):

```bash
openssl pkcs8 -in license-signing-v1.p8 | kumi-license public-key -key-stdin
```

```bash
openssl pkcs8 -in license-signing-v1.p8 | kumi-license issue-byoc -key-stdin \
  -customer acme -deployment-id acme-prod -tenant-id 019400d2-5c1e-7a00-8000-000000000001 \
  -products kura,nagare -expires-at 2027-12-31T00:00:00Z -out-dir ./acme-prod
```

```bash
openssl pkcs8 -in license-signing-v1.p8 | kumi-license issue -key-stdin \
  -customer acme -deployment-id acme-saas -products kura -expires-at 2027-12-31T00:00:00Z -out license.jwt
```

```bash
kumi-license write-tenants -tenant-id 019400d2-5c1e-7a00-8000-000000000001 -products kura,nagare -tenant-status suspended -out tenants.json
```

```bash
kumi-license verify -file ./acme-prod/license.jwt [-trusted-keys keys.json]
```

- Fonte da chave: `-key-stdin` (fase 1) ou `KEYS_PROVIDER=vault` com `KEYS_VAULT_*`, anel `LICENSE_SIGNING_RING` (padrão `kumi-license`) e `-kid` opcional (padrão: a versão mais nova). Sem nenhuma das duas, a CLI recusa.
- `issue-byoc` grava `license.jwt` e `tenants.json` com permissão `0600` e imprime o resumo em JSON.
- `verify` confere assinatura e datas e **falha** com a licença vencida ou ainda não válida, para ninguém entregar um arquivo que o produto não aceita.
- Logs em `slog` (JSON no stderr), só com `license_id`, `tenant_id`, `kid` e caminhos.

## Ataque à escolha

1. **"A chave privada na memória da CLI é o mesmo risco de um arquivo."** Não. O arquivo some com um backup ou com um disco esquecido. A memória vive o tempo de uma assinatura, e o texto aberto nunca toca o disco. Quem tem acesso ao processo da máquina de quem emite já tem a senha da chave. Na fase 2, nem a memória: a chave fica no Transit.
2. **"Por que não ir direto para o Transit?"** Não existe OpenBao no ambiente hoje, e subir um cofre só para assinar meia dúzia de licenças por ano é mais infraestrutura para operar do que risco a reduzir. O caminho de importação mantém o `kid`, então começar offline não cria dívida de release.
3. **"Sem revogação individual, uma licença vazada vale até vencer."** Vale para o `deployment_id` dela, e o binário do cliente já está na mão dele. A licença limita o uso legítimo, não um adversário com o binário (ADR 04).
4. **"Um `tenants.json` sem assinatura deixa o cliente se dar mais limites."** No BYOC não há limite de plano para tirar (sem `rate` e sem `resource_limits`), e o produto só sobe se estiver na licença assinada.
5. **"Exigir `-tenant-id` é atrito."** É o atrito certo: um `tid` novo numa renovação deixaria os dados do cliente invisíveis para o RLS. Quem emite guarda o `tid` com o contrato.
6. **"A escolha do `kid` deixa alguém assinar com uma chave retirada."** Só se a chave ainda estiver no anel ou no cofre; retirar do `trusted_keys.json` vem junto com desabilitar a versão no Transit (`min_encryption_version`) ou apagar o arquivo cifrado.

## Consequências

- `libs/kumi-license/cmd/kumi-license` sai (com o binário commitado). A lib fica só com o formato, a verificação e o `Checker`.
- `tools/kumi-license` é um módulo novo, com `replace` para as libs como o Kanri. Ele entra no `GO_TOOLS` do `tools/Makefile`.
- `LICENSE_SIGNING_KEY` e o provedor `aws` saem da CLI.
- `trusted_keys.json` tem uma chave desde 2026-12-18, então os binários de produção ligam o `Checker`. Falta a segunda, de reserva: até ela existir, perder a primeira deixa a Kumi sem como emitir licença que as versões já instaladas aceitem.

## Para depois

- Chart: Secret `kumi-license`, os dois volumes e `LICENSE_DEPLOYMENT_ID` (card dos charts, junto com o `TENANCY_FEED=file` do ADR 21).
- Kanri: `POST /v1/licenses` com o pacote do BYOC; aí a rota `registry-file` do ADR 13 seção 9 pode sair. **Nota (2026-12-22):** o `39` tirou a rota `registry-file`: o `tenants.json` sai no pacote da licença, junto com o `license.jwt`.
- OpenBao com o Transit e a importação da chave (fase 2).

## Como verificar

```bash
cd tools/kumi-license && GOPRIVATE='github.com/kumi-blocks/*' GOWORK=off GOFLAGS=-mod=mod go test -race -count=1 ./...
```

Os testes geram as chaves no próprio teste e cobrem: licença emitida pela CLI aceita pelo `Verifier` e pelo `Checker`; alterada, assinada por chave não confiável e vencida recusadas (a vencida com `KUMI-0017`); `tenants.json` lido pelo `FileFeed` da `kumi-tenancy`; escolha da versão do anel por `-kid`.

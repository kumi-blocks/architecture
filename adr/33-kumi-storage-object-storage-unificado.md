# 33: `kumi-storage`, uma porta única de object storage, e os primeiros usos

- **Status:** Aceito em 2026-12-18, com as respostas no fim
- **Data:** 2026-12-18
- **Base:** ADRs 07, 09 (BYOC sem plano de controle), 21, 22, 23 (seções 6, 8, 10 e 14), 25, 31 (o Kagi é dono do código; dado da Kumi é coluna) e 32 (resposta 6: a marca aparece dentro do console); a porta `kumi-keys` como modelo de lib com provedores; o código do branch `kum-129-mado` (`kiroku`, `kagi`, `mado`, `libs`); o card KUM-44 do Kura.
- **Ajusta:** `23` seção 10 (um bucket só com object lock para arquivo e exportação; `minio-go` direto no Kiroku); `32` resposta 6 e a página Marca do Mado (o logo deixa de ser uma URL digitada e passa a ser um arquivo enviado).
- **Não muda:** o formato do arquivo mensal e do manifesto, a cadeia, o `/verify`, as rotas de exportação do Kiroku e o proxy genérico do Mado.
- **Emenda (2026-12-24, ADR 44):** o logo de um tenant encerrado sai na remoção coordenada pelo Kanri. O relógio próprio do Kagi (`KAGI_TENANT_PURGE_AFTER`) e o fato `tenant.purged` da nota do fim deixam de existir quando ela for implementada. A resposta 2 não muda.

## Contexto

### O que existe hoje (lido no código)

1. **Só o Kiroku fala com object storage**, e por conta própria. `kiroku/internal/audit/domain/ports.go` declara `ObjectStore` (`PutLocked`, `Put`, `Open`, `Remove`) e `adapters/objectstore/minio.go` o implementa com `minio-go`: `CheckObjectLock` recusa um bucket sem lock, `PutLocked` grava em `COMPLIANCE` com `RetainUntilDate`, `Remove` apaga a versão corrente. A configuração é `KIROKU_OBJECT_*` com chave estática (`credentials.NewStaticV4`), sem a cadeia de credenciais da nuvem.
2. **Arquivo e exportação dividem o mesmo bucket com lock.** O arquivo mensal vai para `<tenant>/change/<aaaa-mm>.ndjson.gz` em `COMPLIANCE`; a exportação vai para `exports/<tenant>/<id>` com `Put` comum e é apagada em 7 dias. Num bucket com object lock, qualquer retenção padrão configurada pelo operador também prende as exportações, e o expurgo delas falha.
3. **O Mado não tem storage.** A página Marca (`web/src/routes/settings/BrandSection.tsx`) pede `logo_url` e `logo_dark_url` como URLs `https://` digitadas. O CSP do console (`internal/platform/httpkit/httpkit.go`) abre `img-src 'self' data: https:` para isso: qualquer host da internet pode servir imagem para dentro do console.
4. **A marca mora no Kagi.** `GET/PUT /v1/branding` (`kagi/identity/httpapi/settings.go`) guarda as URLs nos campos `Logo`, `LogoDark`, `Favicon` e `FormBackgroundUrl` da `Application` do console no Casdoor (`adapters/directory/settings.go`). O Kagi só confere o padrão `^https://`; nunca vê a imagem.
5. **Não há lib de storage.** `libs` tem `kumi-keys` (porta com provedores `local`, `vault` e `aws`, fábricas passadas ao `Open`, módulo do SDK da AWS à parte), `kumi-store`, `kumi-runtime` e `kumi-testkit` (Postgres, Redpanda, tenants, token; sem MinIO).
6. **O Kura vai precisar.** O KUM-44 ("Particionamento e arquivo no S3") tira partições antigas de transações e operations do Postgres para object storage, com consulta sob demanda.

### Forças

- **Nuvem da Kumi só self-hosted:** S3 compatível servido por nós (MinIO ou Ceph RGW). **BYOC:** o cliente traz AWS, Azure ou GCP e quer usar o storage gerenciado da nuvem dele, com a identidade de workload dela, sem chave estática.
- **Cada produto financeiro é vendido sozinho;** Kagi, Kanri, Mado e Kiroku são plataforma. Um BYOC só com o Kura não pode ganhar um bucket obrigatório por causa da marca do console.
- **A trilha precisa ser WORM** (ADR 23): ninguém, nem o dono da conta, apaga um arquivo antes do prazo. Cada nuvem faz isso de um jeito.
- **Isolamento por tenant** é lógico no SaaS (ADR 07 e 21); o isolamento físico é a instalação dedicada, o mesmo artefato do BYOC (ADR 09).
- Sem cliente em produção: nomes de variável e de bucket mudam sem apelido (a regra do ajuste de renomes da `32`).

## Decisão 1: a lib

### Opções

| Opção | Contra |
|---|---|
| A. Cada serviço com seu adaptador, como o Kiroku hoje | Três serviços escrevendo o mesmo mapeamento de lock, credenciais e erros para três nuvens; o Kagi e o Kura copiariam o `minio.go` |
| **B. `kumi-storage` em `libs`, no molde da `kumi-keys`: porta pequena, um módulo por SDK, fábricas no `Open`, conformidade única (recomendada)** | Uma lib a mais para versionar; a porta precisa caber no menor denominador das três nuvens |
| C. Uma abstração pronta (`gocloud.dev/blob`) | Não cobre object lock, retenção por objeto nem legal hold; teríamos de furar a abstração justo no que a auditoria precisa, e ela traz os três SDKs de uma vez |
| D. Só S3: Azure e GCS pelo gateway S3 de terceiros | Azure Blob não fala S3; gateway é mais um serviço para o cliente operar e não traduz imutabilidade |

### Decisão: B

**Módulos**, como a `kumi-keys`:

| Módulo | Conteúdo | Dependências |
|---|---|---|
| `github.com/kumi-blocks/libs/kumi-storage/go` | pacote `storage` (porta, config, erros, chaves por tenant, validação), `storagetest` (fake em memória com lock e queda simulada), `localfs` | só a biblioteca padrão |
| `.../go/s3` | AWS S3, MinIO, Ceph RGW | `minio-go` (Apache 2.0, já usado no Kiroku; fala S3 da AWS com IRSA e o S3 do Ceph) |
| `.../go/azblob` | Azure Blob Storage | `azure-sdk-for-go` (`azblob`, `azidentity`) |
| `.../go/gcs` | Google Cloud Storage | `cloud.google.com/go/storage` |
| `kumi-storage/conformance` | a suíte que todo backend passa | `storage`, `kumi-testkit` |

Uso: `storage.Open(ctx, cfg, s3.Factory{}, azblob.Factory{}, gcs.Factory{})` devolve um `Client`; `client.OpenBucket(ctx, nome)` devolve um `Bucket`. Um provedor por processo; um processo pode abrir vários buckets.

**A porta.** Só o que tem consumidor ou o que o KUM-44 pede (Decisão 6):

```go
type Bucket interface {
    Put(ctx context.Context, key string, body io.Reader, opts PutOptions) (ObjectInfo, error)
    Open(ctx context.Context, key string, opts OpenOptions) (io.ReadCloser, ObjectInfo, error)
    Stat(ctx context.Context, key string) (ObjectInfo, error)
    Delete(ctx context.Context, key string) error
    List(ctx context.Context, prefix, cursor string, limit int) (ListPage, error)
    SignGetURL(ctx context.Context, key string, ttl time.Duration, opts SignOptions) (string, error)
    SignPutURL(ctx context.Context, key string, ttl time.Duration, opts SignOptions) (string, error)
    SetLegalHold(ctx context.Context, key string, on bool) error
    CheckBucket(ctx context.Context, req BucketRequirements) error
}
```

- `PutOptions`: `ContentType`, `Size` (`-1` faz upload em partes sem tamanho conhecido), `SHA256` (conferido pelo backend quando ele suporta, senão pela lib ao ler), `Metadata`, `IfAbsent` (criação condicional: `If-None-Match: *` no S3 e no Azure, `ifGenerationMatch=0` no GCS), `Retention *Retention{Until time.Time}` e `LegalHold bool`.
- **Retenção só em modo compliance.** `GOVERNANCE` (S3) e a política `Unlocked` (Azure, GCS) podem ser contornadas por quem tem a permissão; nenhum consumidor quer isso. A porta não oferece.
- `OpenOptions{Offset, Length}`: leitura por faixa, para o KUM-44 ler um pedaço de um arquivo grande.
- `Delete` apaga a versão corrente de verdade (no S3 versionado, com o `VersionID`, como o `Remove` de hoje), nunca deixa só um marcador. Objeto sob retenção ou legal hold responde `ErrLocked`.
- `CheckBucket(BucketRequirements{Lock, Encryption})` roda na subida e no `/readyz`: o bucket existe, tem lock quando pedido e cifra em repouso. Substitui o `CheckObjectLock`.
- `SignGetURL` e `SignPutURL` entram porque as três nuvens os dão e a conformidade os prova, mas **nenhum uso desta ADR os chama** (Decisões 4 e 5 servem pelo produto). Usar URL assinada exige que o navegador alcance o storage, o que no BYOC não é garantido; cada consumidor decide no seu ADR.
- **Erros**, como a `kumi-keys`: `ErrNotFound`, `ErrExists` (falha do `IfAbsent`), `ErrLocked`, `ErrUnavailable` (rede, `429`, `5xx`: falhe sem fallback), `ErrRejected`. Use `errors.Is`.
- **Nomes de método** começam com verbo; interfaces da lib seguem a convenção Go da `kumi-keys` (`Signer`, `Cipher`), sem prefixo.

**Cifra em repouso.**

| Opção | Contra |
|---|---|
| **SSE do provedor, exigida e conferida pelo `CheckBucket`; chave gerenciada pelo cliente (SSE-KMS, CMK do Azure, CMEK do GCS) é configuração do bucket, fora da lib (recomendada)** | A chave é por bucket, não por tenant; quem tem a chave da conta lê tudo |
| Cifra no cliente com `kumi-keys`, envelope por tenant | Quebra URL assinada e leitura por faixa; perder a chave é perder o arquivo de 5 anos; e o apagamento por chave (crypto-shredding) daria a quem administra a chave um jeito de destruir uma trilha que o object lock existe para proteger |

**Decisão:** SSE do provedor. No S3, `STORAGE_S3_SSE=s3|kms` e `STORAGE_S3_KMS_KEY_ID` opcional; Azure e GCS cifram sempre e a CMK/CMEK é do bucket. `STORAGE_REQUIRE_ENCRYPTION` vale `true`; o stack local, com MinIO sem KMS, põe `false`. Cifra por tenant fica para quando houver um dado que precise (a pergunta 2 pode trazê-lo).

**Configuração**, no estilo da `kumi-keys` (o segredo só por variável de ambiente; credencial da nuvem pela cadeia padrão do SDK):

| Variável | Descrição |
|---|---|
| `STORAGE_PROVIDER` | `s3`, `azure`, `gcs` ou `local` |
| `STORAGE_S3_ENDPOINT`, `STORAGE_S3_REGION`, `STORAGE_S3_SECURE`, `STORAGE_S3_PATH_STYLE` | S3 da AWS, MinIO ou Ceph |
| `STORAGE_S3_ACCESS_KEY`, `STORAGE_S3_SECRET_KEY` | só MinIO e Ceph; na AWS, IRSA ou perfil da instância |
| `STORAGE_AZURE_ACCOUNT_URL` | conta do Azure; credencial por `DefaultAzureCredential` (workload identity). `STORAGE_AZURE_ACCOUNT_KEY` só para o Azurite |
| `STORAGE_GCS_PROJECT` | projeto; credencial por ADC (workload identity). `STORAGE_GCS_ENDPOINT` só para o emulador |
| `STORAGE_LOCAL_DIR` | diretório do `localfs` |
| `STORAGE_REQUIRE_ENCRYPTION` | padrão `true` |
| `<SERVIÇO>_<USO>_BUCKET` | o nome do bucket (container no Azure) de cada uso; vazio desliga o uso |

**`localfs` é só para desenvolvimento e teste de unidade.** Grava arquivos e um `.meta.json` ao lado; guarda a retenção e recusa `Delete` antes do prazo, mas `CheckBucket` com `Lock: true` falha sempre: não é WORM, e o Kiroku nunca arquiva nele. O chart não oferece `local`.

## Decisão 2: isolamento por tenant e buckets

### Opções

| Opção | Contra |
|---|---|
| A. Um bucket por tenant | O Kanri precisaria de credencial de nuvem para criar bucket com lock a cada tenant; cota de buckets por conta; políticas e lock configurados N vezes; no BYOC, de um tenant só, não muda nada |
| **B. Um bucket por uso (classe de dado), prefixo `<tid>/` por tenant, imposto pela lib (recomendada)** | O isolamento é lógico: um bug que monta a chave errada leria outro tenant. A lib fecha isso no tipo, abaixo |
| C. Um bucket só para tudo | Lock e expiração são propriedades do bucket (sintoma 2 do contexto); misturar WORM com arquivo temporário não funciona |

### Decisão: B

- **Um bucket por uso**, porque lock, expiração e acesso são do bucket:

| Uso | Variável | Lock | Expiração no bucket |
|---|---|---|---|
| Arquivo da trilha (Kiroku) | `KIROKU_ARCHIVE_BUCKET` | sim, compliance por objeto | não (a retenção é por objeto) |
| Exportações (Kiroku) | `KIROKU_EXPORTS_BUCKET` | não | regra de ciclo de vida de 8 dias, como rede de segurança do expurgo de 7 |
| Marca (Kagi) | `KAGI_BRANDING_BUCKET` | não | não |
| Arquivo do Kura (KUM-44, depois) | definido no ADR do KUM-44 | a decidir lá | a decidir lá |

- **Prefixo por tenant imposto no tipo.** `storage.ScopeToTenant(bucket, tid)` devolve um `Bucket` que prefixa toda chave com `<tid>/`, limita o `List` ao prefixo e recusa chave vazia, com `..`, `/` no início ou caractere de controle. Os serviços só usam o `Bucket` com escopo; o `Bucket` cru fica para jobs de manutenção. Um teste de isolamento na conformidade prova que um escopo não lê, lista nem apaga o outro.
- **Metadados em todo objeto:** `kumi-tenant`, `kumi-class` (o uso da tabela acima) e `kumi-sha256`. Servem a auditoria do bucket e a classificação (Decisão 3 e pergunta 1).
- **Quem cria bucket.** Em produção, ninguém pelo código: a credencial do serviço não tem permissão de criar bucket nem de mudar lock, só de ler e gravar objetos nos seus buckets. No SaaS, a infra os cria; no BYOC, o cliente, pelo exemplo de Terraform que vai com o chart (bucket, lock, cifra, ciclo de vida e a identidade de workload por serviço). O `CheckBucket` recusa a subida se o bucket não bate. No stack local, um passo `mc mb --with-lock` cria os buckets do MinIO.
- **Credencial por serviço:** Kiroku só nos buckets dele, Kagi só no da marca. O isolamento entre tenants é da lib; o isolamento entre serviços é do IAM.

### WORM em cada nuvem

| Necessidade | S3 da AWS, MinIO, Ceph RGW | Azure Blob | GCS | `localfs` |
|---|---|---|---|---|
| Bucket apto | Object Lock ligado na criação (liga o versionamento) | conta com versionamento e container com imutabilidade por versão | bucket com object retention ligado | nunca apto |
| Retenção por objeto (compliance) | `COMPLIANCE` + `RetainUntilDate` | política de imutabilidade do blob em modo `Locked` | retenção do objeto em modo `Locked` | só simulada |
| Legal hold | `LegalHold ON/OFF` | legal hold do blob | hold temporário | simulado |
| Apagar depois do prazo | `DELETE` com `VersionID` | apagar o blob e a versão | apagar a geração | apagar o arquivo |
| O que o `CheckBucket` lê | `GetObjectLockConfiguration` | propriedade de imutabilidade por versão do container | `objectRetention.mode` do bucket | — |

O Ceph RGW tem Object Lock compatível com a API do S3; a conformidade roda contra ele antes de ele ser opção de produção (pergunta 3).

## Decisão 3: o Kiroku na lib

- `domain.ObjectStore` fica, porque é a porta do domínio do Kiroku, mas ganha dois donos: `ArchiveStore` (`PutLocked`, `Open`, `CheckLock`) e `ExportStore` (`Put`, `Open`, `Remove`). O adaptador `adapters/objectstore` passa a ser uma camada fina sobre `storage.Bucket` com escopo de tenant; `minio.go` sai.
- **O comportamento do lock não muda:** `PutLocked` grava com `Retention{Until: archive_years}` e `IfAbsent` (um arquivo do mês nunca é sobrescrito; repetir o job depois de uma falha entre os dois objetos confere o hash e segue); a linha em `archives` só depois dos dois objetos; o worker de arquivo não sobe sem `CheckBucket(Lock: true, Encryption: true)`.
- **Exportações saem do bucket com lock** para `KIROKU_EXPORTS_BUCKET`, chave `<tid>/<export_id>`. O expurgo de 7 dias continua no job; a regra de ciclo de vida é a rede.
- **Configuração:** `KIROKU_OBJECT_*` sai, sem apelido; entram `STORAGE_*`, `KIROKU_ARCHIVE_BUCKET` e `KIROKU_EXPORTS_BUCKET`. Sem `KIROKU_ARCHIVE_BUCKET`, vale o que a ADR 23 seção 14 diz (sem arquivo, sem expurgo de mudanças); sem `KIROKU_EXPORTS_BUCKET`, `POST /exports` responde `409` com código próprio e o console esconde o botão.
- **A entrega continua pelo produto:** `GET /kiroku/v1/exports/{id}/content` lê do bucket e transmite, passando pelo proxy do Mado, que já copia a resposta em fluxo. Assim o download fica sob o token, o escopo e a trilha de acesso (`x-kumi-audit: sensitive`), e o navegador não precisa alcançar o storage do cliente.

## Decisão 4: o logo da organização

### 4.1 Quem guarda

| Opção | Contra |
|---|---|
| A. O BFF do Mado recebe o arquivo, grava no storage e manda a URL ao Kagi | O Mado passa a ter dado de produto e um bucket; a regra de imagem fica fora de quem é dono da marca; um cliente que usa a API do Kagi sem o console não envia logo |
| **B. O Kagi recebe, sanitiza e guarda; o Mado só repassa pelo proxy genérico (recomendada)** | O Kagi ganha a dependência de storage (opcional: sem bucket, sem upload) |
| C. O Kagi guarda os bytes no Postgres (coluna `bytea`) | Sem bucket algum, o que é bom para o BYOC; mas põe binário no banco de identidade, cresce o backup dele e não se reaproveita para favicon, fundo ou outros arquivos da marca |

**Decisão: B.** A marca é do Kagi (`32`, `31`): o escopo `kagi:branding:write`, o fato `branding.updated` na trilha e a `GET /v1/branding` já estão lá. A C é a alternativa honesta; perde porque a lib existe de qualquer jeito e a marca vai ganhar mais arquivos.

### 4.2 A API

- `PUT /v1/branding/logo/{variant}` (`variant` = `light` ou `dark`), corpo = a imagem crua com `Content-Type`, escopo `kagi:branding:write`, step-up como o resto de `kagi:branding:write`. `DELETE` na mesma rota volta ao nome sem logo. As duas gravam o fato `branding.updated` com o `sha256` antes e depois.
- `GET /v1/branding/logo/{variant}`: qualquer token de tenant utilizável, como o `GET /v1/branding`. Responde a imagem já sanitizada.
- `GET /v1/branding` troca `logo_url` e `logo_dark_url` por `logo` e `logo_dark`, cada um `{version, content_type, width, height}` ou ausente. `version` é o `sha256` do arquivo.
- **No modelo do Casdoor (ADR 31, dado da Kumi é coluna):** colunas `logo_object` e `logo_dark_object` em `Application`, com a chave do objeto. Os campos `Logo` e `LogoDark` do Casdoor deixam de ser escritos pela `/v1`; eles só serviam às páginas hospedadas, que saem na fase B da `30`.
- **Sem `KAGI_BRANDING_BUCKET`** o `PUT` responde `409` com código próprio, o `GET /v1/branding` informa que o upload está desligado, e o console mostra só o nome. Um BYOC só com o Kura não precisa de bucket.

### 4.3 Limites e sanitização

| Regra | Valor |
|---|---|
| Tipos aceitos | PNG, JPEG e WebP, pelo conteúdo (assinatura do arquivo), não pelo `Content-Type` |
| SVG | **recusado**. SVG é documento: script, `foreignObject`, referência externa e entidades XML. Sanitizar SVG é uma corrida que já perdeu muitas vezes, e o ganho (nitidez) não paga |
| Tamanho do upload | 512 KiB (o proxy do Mado aceita 1 MiB) |
| Dimensões | lidas com `image.DecodeConfig` **antes** de decodificar: de 32×32 a 1024×1024, no máximo 1 milhão de pixels (barra a bomba de descompressão) |
| Reencode | decodifica e grava de novo em PNG: tira EXIF (inclusive localização), perfis, chunks extras e qualquer poliglota |
| Chave | `<tid>/logo/<variant>-<sha256>.png`, gravada com `IfAbsent`; a anterior é apagada depois que a coluna aponta para a nova |
| Resposta do `GET` | `Content-Type: image/png`, `X-Content-Type-Options: nosniff`, `Content-Disposition: inline`, `Content-Security-Policy: default-src 'none'`, `ETag` = versão, `Cache-Control: private, max-age=31536000, immutable` |

### 4.4 De onde o console lê

| Opção | Contra |
|---|---|
| Bucket público ou URL pública | Um bucket público por instalação; no BYOC muitos clientes proíbem por política; a URL vaza fora da sessão |
| URL assinada | Vence (o cache quebra a cada emissão); o navegador precisa alcançar o storage; o CSP teria de listar o host do storage de cada instalação |
| **Pelo proxy do BFF: `<img src="/api/kagi/v1/branding/logo/light?v=<version>">` (recomendada)** | Cada primeira carga passa pelo BFF e pelo Kagi; o `immutable` com a versão na URL faz isso acontecer uma vez por logo |

**Decisão: proxy do BFF.** O proxy já põe o token da sessão, só repassa operação declarada no contrato do Kagi e copia o corpo em fluxo. A rota entra no contrato do Kagi e, portanto, no catálogo do Mado.

**No Mado:** a página Marca troca os campos de URL por upload (arrastar ou escolher, prévia local, erro por tipo, tamanho e dimensão vindo do Kagi). O CSP do console fecha `img-src` para `'self' data:`, sem `https:`. As URLs externas saem, sem apelido: não há cliente.

## Decisão 5: classificação dos itens da auditoria

**O que a ADR 23 define.** A única classificação é a dos **campos** (seção 8): por agregado, cada campo é pessoal ou não pessoal (`internal/audit/domain/fields.go`), e agregado desconhecido trata tudo como pessoal. Ela decide o que entra na entrada (valores dos não pessoais, só o nome dos pessoais) **antes** de gravar, então o arquivo mensal já sai com a classificação aplicada e não precisa de nada do storage. A ADR 23 não define classificação de **objetos** nem de entradas (sensibilidade, rótulo, categoria de retenção).

**O que esta ADR já dá**, sem esperar a pergunta: todo objeto leva `kumi-class` e `kumi-tenant` nos metadados, e a classe decide o bucket e, com ele, lock e expiração. Se "classificação" for um rótulo por entrada que muda prazo ou acesso, isso vira outro ADR do Kiroku (pergunta 1).

## Decisão 6: o que o Kura vai precisar (KUM-44)

Sem desenhar o arquivo do Kura, a lib precisa oferecer, e a conformidade provar:

- upload em partes de arquivo grande sem tamanho conhecido (`Size: -1`), com SHA-256 conferido;
- leitura por faixa (`OpenOptions`), para ler só o pedaço de um arquivo colunar;
- `List` por prefixo com cursor, para achar os arquivos de um período;
- `IfAbsent`, para um job de arquivo repetido não sobrescrever;
- retenção compliance e legal hold, se o ADR do KUM-44 decidir que o arquivo do razão é WORM.

Tudo isso está na porta da Decisão 1.

## Decisão 7: testes

| Nível | O quê |
|---|---|
| Unidade | `storage` (chaves, escopo de tenant, config, erros) e `storagetest`; sanitização do logo no Kagi com arquivos de ataque (SVG renomeado, PNG com EXIF de localização, bomba de descompressão, poliglota); comandos do Kiroku com o fake |
| Conformidade | `kumi-storage/conformance`: uma suíte, rodada contra cada backend. Cada backend declara as capacidades que o ambiente tem (`Lock`, `LegalHold`, `SignedURL`, `Range`); o teste que exige uma capacidade ausente pula com o motivo escrito |
| Integração (`-tags integration`) | Testcontainers: **MinIO** com `--with-lock` (S3 completo, inclusive lock e legal hold); **Azurite** (Azure: operações básicas, condicionais, faixa e SAS); **fake-gcs-server** (GCS: operações básicas e faixa). O que cada emulador cobre de imutabilidade e URL assinada é conferido no card; onde não cobre, o teste pula pela capacidade |
| Nuvem real | job manual ou noturno, ligado por `STORAGE_TEST_AWS_*`, `STORAGE_TEST_AZURE_*`, `STORAGE_TEST_GCS_*`, que roda a conformidade inteira, inclusive lock, contra uma conta de teste de cada nuvem. É o único lugar onde o WORM do Azure e do GCS é provado |
| Consumidores | Kiroku: o `archive_test.go` continua com MinIO e ganha o caso "exportação em bucket sem lock"; Kagi: upload, leitura, troca e remoção do logo contra MinIO; Mado: teste do SPA da página Marca e o e2e passando o logo pelo proxy |

`kumi-testkit` ganha `miniotest` (MinIO com bucket com lock, credenciais e `Configure(t)` que preenche `STORAGE_*`), porque Kiroku, Kagi e a própria `kumi-storage` o repetiriam; `azuritetest` e `gcstest` ficam dentro da `kumi-storage` até um segundo usuário aparecer, pela regra do testkit.

## Plano por fases

| Fase | Entrega | Tamanho |
|---|---|---|
| 1 | `kumi-storage/go` (porta, config, erros, escopo de tenant, `storagetest`, `localfs`), `go/s3`, a conformidade e `miniotest`; stack local com os buckets | M (cerca de 1 semana) |
| 2 | Kiroku na lib: `ArchiveStore` e `ExportStore`, dois buckets, `STORAGE_*` no lugar de `KIROKU_OBJECT_*`, chart e README | S (2 a 3 dias) |
| 3 | Logo: rotas do Kagi, colunas `logo_object` e `logo_dark_object`, sanitização, `KAGI_BRANDING_BUCKET`; página Marca com upload no Mado e o CSP fechado | M (cerca de 1 semana) |
| 4 | `go/azblob` e `go/gcs`, com Azurite, fake-gcs-server e o job de nuvem real; exemplo de Terraform dos buckets por nuvem no chart do BYOC | M (cerca de 1,5 semana) |
| 5 | KUM-44 no Kura, com o próprio ADR, sobre a lib | fora desta ADR |

As fases 2 e 3 são independentes entre si e podem andar em paralelo depois da 1. A 4 entra junto, logo depois da 1 (resposta 4).

## Trade-offs

- **Uma porta para três nuvens vs. o melhor de cada uma:** a porta perde recursos próprios (tiers, inventário, replicação), que são configuração do bucket e não do código. Ganhamos um mapeamento de WORM escrito e testado uma vez.
- **Bucket por uso com prefixo vs. bucket por tenant:** isolamento lógico, fechado no tipo e provado em teste, contra provisionar bucket por tenant com credencial de nuvem no Kanri. O isolamento físico continua sendo a instalação dedicada.
- **Proxy vs. URL assinada:** cada imagem e cada download passam pelo BFF e pelo produto; em troca, nenhum storage fica exposto ao navegador, o CSP fecha e o download entra na trilha.
- **SSE do provedor vs. cifra por tenant:** perdemos o apagamento por chave; mantemos URL assinada, leitura por faixa e um arquivo WORM que nenhuma chave destrói.

## Ataque à escolha

- **"`minio-go` contra a AWS é estranho; o SDK oficial é o natural."** O `minio-go` fala S3 da AWS, inclusive object lock e IRSA (`credentials.NewIAM`), e é o que já funciona no Kiroku; um SDK só para S3, MinIO e Ceph. Se a AWS lançar algo que ele não tem e precisarmos, o módulo `go/s3` troca por dentro sem mudar a porta.
- **"Um bug na montagem da chave vaza um tenant para outro."** O serviço nunca monta o prefixo: recebe um `Bucket` com escopo, e o teste de isolamento da conformidade roda em todo backend.
- **"Recusar SVG vai irritar o cliente."** É a escolha de quem já viu XSS por SVG; PNG de 1024×1024 basta para um logo de cabeçalho. Se virar pedido, a saída é rasterizar no servidor, nunca servir o SVG.
- **"O Kagi ganha mais uma dependência de infra."** Opcional: sem `KAGI_BRANDING_BUCKET`, o Kagi sobe igual e o console mostra o nome.
- **"Azurite e fake-gcs-server não provam imutabilidade."** Por isso o job de nuvem real; e o Kiroku só aceita arquivar depois que o `CheckBucket` confirma o lock na conta do cliente, na subida.

## Consequências

- **Fica mais fácil:** um novo uso de arquivo num serviço é um bucket e uma variável; o BYOC em Azure ou GCP usa o storage da nuvem dele com identidade de workload; o console deixa de carregar imagem de qualquer host.
- **Fica mais difícil:** uma capacidade nova de storage tem de entrar na porta e passar nos três backends.
- **A revisitar:** cifra por tenant, se a pergunta 2 trouxer um dado que precise ser apagado antes do prazo; o uso de URL assinada, se o download de exportações grandes pesar no BFF; o arquivo do Kura no ADR do KUM-44.

## Perguntas abertas (só o dono responde)

1. **Classificação dos itens da auditoria:** a ADR 23 só classifica campos (pessoal ou não pessoal) e já aplica isso antes de gravar. "Guardar os itens com a classificação" quer dizer (a) só isso, e o storage não precisa de mais nada; (b) um rótulo de sensibilidade por entrada ou por objeto (por exemplo público, interno, confidencial, pessoal) que muda prazo, acesso ou quem exporta; ou (c) outra coisa? Recomendação: (a) agora, com `kumi-class` nos metadados; se for (b), um ADR próprio do Kiroku define os rótulos e o efeito de cada um.
2. **Arquivo da trilha depois do encerramento do tenant:** a ADR 09 apaga os dados do tenant 90 dias depois do encerramento; o arquivo da ADR 23 fica 5 anos em compliance e não pode ser apagado antes. Recomendação: o arquivo fica até o fim da retenção, com base em obrigação legal, e o encerramento apaga todo o resto e registra que o arquivo continua. A alternativa é cifra por tenant e apagar a chave, o que abre mão do WORM de verdade.
3. **S3 self-hosted da nuvem da Kumi:** MinIO (o que já usamos no stack e no teste) ou Ceph RGW (via Rook) em produção? Recomendação: Ceph RGW em produção, pela maturidade em operação de longo prazo e pelo object lock compatível; MinIO no stack local e nos testes. Vale conferir antes as mudanças recentes na distribuição da edição comunitária do MinIO. A lib não muda com a escolha.
4. **Azure e GCS agora ou no primeiro BYOC:** construir a fase 4 logo depois das fases 2 e 3, ou só quando houver o primeiro contrato BYOC naquela nuvem? Recomendação: a porta e a conformidade já nascem pensadas para as três (fase 1); o Azure entra na fase 4 logo depois; o GCS espera o primeiro cliente, porque o emulador cobre pouco e o custo de manter sem uso é real.

## Respostas (2026-12-18)

1. **Classificação:** só por campo, como a ADR 23 já faz. Não há rótulo de sensibilidade por item.
2. **Tenant encerrado:** o arquivo da trilha fica travado até o fim do prazo legal; o resto do tenant sai em 90 dias. A chave do tenant não é apagada para tornar o arquivo ilegível.
3. **S3 da nuvem da Kumi:** usamos o S3 gerenciado (AWS) em produção, não um S3 self-hosted. MinIO fica só no ambiente local e nos testes. Isso abre uma exceção à regra de só infra self-hosted, para o object storage.
4. **Azure e GCS:** os dois entram já, logo depois da fase 1, com Azurite e fake-gcs-server nos testes.

> Nota (2026-12-18): o Kagi apaga os arquivos `<tid>/logo/` de um tenant encerrado depois de `KAGI_TENANT_PURGE_AFTER` (90 dias), com `tenant.purged` na trilha, e reporta o bucket de marca como degradado (aviso no log e o gauge `kagi.branding_bucket.up`) sem derrubar o `/readyz`. É o único expurgo por tenant que existe: o dos dados nos produtos fica para um ADR próprio.

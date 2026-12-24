# 35: Segredos de um ambiente da Kumi, gerados no cluster no dev e vindos da nuvem do cliente no BYOC

- **Status:** Aceito em 2026-12-24 (proposto em 2026-12-18, KUM-129, fase 3). A decisão vale para os dois casos, mas só o dev e o local estão implementados
- **Implementado (2026-12-24):** o chart `kumi-secrets`, usado pelo dev e pelo local.
- **Não implementado nem testado:** o BYOC. Não há Terraform de exemplo, nenhuma instalação usou o gerenciador de segredos de uma nuvem, e quatro serviços não têm a fábrica `aws` (ver Consequências).
- **Data:** 2026-12-18
- **Base:** ADR 00 (só infra self-hosted), 09 seção 5 (BYOC sem plano de controle), 22 (pacote da licença), 33 (buckets e credencial por serviço); a porta `kumi-keys` (`local`, `vault`, `aws`); o que cada serviço lê, no branch `kum-129-mado`; o stack local em `.run/stack`
- **Ajustado por:** `42` seção 3 (um serviço prova quem é com chave própria, no lugar de segredo partilhado) e `47` (entram a CA interna e os certificados, que são do cert-manager, as senhas do Kafka e os tokens do Collector)
- **Substitui:** o Vault do dev com o External Secrets e o `bootstrap/` do `kumi-gitops` antigo (`vault-init`, `dev-values`, tokens por serviço)

## Contexto

### O que um ambiente precisa

| Segredo | Quem usa | Forma |
|---|---|---|
| Senha de cada role do Postgres (dono, app, jobs, e o `kagi_engine`) | os sete serviços e o `kumi-provision` | texto; entra na URL, então só hexadecimal |
| Superusuário do Postgres | CloudNativePG e o `kumi-provision` | `kubernetes.io/basic-auth` |
| Senha dos dois operadores da configuração | Kagi (`KAGI_BOOTSTRAP_ADMIN_PASSWORD`, `KAGI_BOOTSTRAP_SECOND_OPERATOR_PASSWORD`) | texto |
| Anéis de assinatura `kumi-access`, `kumi-access-id-token`, `mado-client`, `kanri-client`, `kiroku-checkpoint` | Kagi, Mado, Kanri, Kiroku | EC P-256 em PKCS#8 PEM |
| Chaves de cifra `kagi-cipher`, `mado-sessions`, `nagare-webhook-secrets` | Kagi, Mado, Nagare | 32 bytes em base64 |
| Chave de cifra `kura-holders`, com a entrega 30 (`48`) | Kura | 32 bytes em base64 |
| Credencial de object storage por serviço | Kagi, Kiroku | par de chaves S3 (só onde não há identidade de workload) |
| Licença e `tenants.json` | Kura, Mamori, Nagare | não é segredo (ADR 22) |

### O que havia

O dev guardava tudo num Vault do próprio cluster (raft num volume local), lido pelo External Secrets Operator (ESO) por um `ExternalSecret` por Secret (25 arquivos). Subir um cluster novo pedia, à mão: `vault-init` (a chave Shamir ia para um Secret, lida por um unsealer só de dev), `dev-values` (gravar os valores no Vault), um token de Vault por serviço, uma deploy key e um token do GHCR.

### Forças

- **Nenhum passo manual** além da credencial inicial da nuvem do cliente, e o ambiente tem que poder ser derrubado e recriado.
- **Segredo nunca no git:** o `kumi-gitops` é público.
- **Chave de cifra não pode mudar debaixo de dado vivo:** o que o Kagi, o Mado e o Nagare cifraram fica ilegível com outra chave.
- **BYOC:** o cliente quer o gerenciador de segredos e o KMS da nuvem dele, e o chart não pode ter dois caminhos.
- **Pouca memória:** o dev cabe num nó pequeno e o teste local roda num k3d de 8 GB.

## Opções

| Opção | Passo manual | Ao recriar o cluster | BYOC | Custo | Segurança |
|---|---|---|---|---|---|
| A. Vault ou OpenBao no cluster, com ESO (o que havia) | init e unseal; automatizar exige auto-unseal num KMS ou guardar a chave de unseal num Secret ao lado do cofre | o raft some com o cluster: tudo é perdido do mesmo jeito | o cliente opera um Vault ou mapeia o dele | cerca de 300 MiB (Vault, ESO, unsealer) | a chave de unseal num Secret não protege mais que um Secret |
| B. Só os geradores do ESO (`Password`) | nenhum | regenerados | ESO em todo cliente | cerca de 100 MiB | bom, mas não geram EC P-256 em PKCS#8: os anéis precisariam de outro mecanismo |
| **C. Um Job da Kumi que cria o que falta e nunca muda o que existe (`kumi-secrets`)** | nenhum | regenerados junto com o banco, que também é novo | o mesmo nome de Secret vem de outra fonte | zero em repouso (um Job) | os valores nunca saem do cluster; o Job só pode criar e completar os Secrets listados |
| D. Sealed Secrets ou SOPS | cifrar cada valor à mão; a chave privada precisa ir para cada cluster novo | só se alguém restaurar a chave | cerimônia de chave por cliente | pequeno | texto cifrado num repositório público |
| E. Gerenciador de segredos da nuvem pelo ESO | o IAM, que é a credencial inicial | sobrevive | nativo | cerca de 100 MiB | o melhor |

## Decisão

**Os charts só citam Secrets pelo nome.** Cada serviço lê suas senhas por `secretKeyRef` (o chart monta a URL), seus anéis de um Secret montado no `KEYS_LOCAL_DIR` e suas variáveis por `envFromSecrets`. Quem preenche os Secrets muda por ambiente; o chart não.

**Dev e local: opção C, o chart `kumi-secrets`.** Um hook (pre-install e pre-upgrade, que o Argo CD roda como `PreSync`) com dois containers:

1. `alpine/openssl` gera, num `emptyDir` em memória, um candidato para cada chave listada nos values: `password` (48 hexadecimais), `ec-p256` (PKCS#8 PEM), `aes256` (32 bytes em base64) ou um valor fixo, que passa por base64 até o arquivo e por isso chega intacto, com qualquer caractere;
2. `alpine/k8s` cria o Secret que não existe e acrescenta a chave que falta, por `kubectl create` e por um merge patch só com as chaves ausentes (também num Secret que existe vazio). Uma chave que já existe, mesmo vazia, nunca é tocada: um sync não rota nada.

Um ConfigMap `kumi-secrets-spec` (a lista, sem valores) é aplicado depois do Job: é ele que deixa o app fora de sync quando a lista muda, e então o Argo CD roda o Job de novo. O Role do Job só pode `create` Secrets e `get`/`patch` os nomes listados. A licença do dev (pública, ADR 22) entra pelo mesmo chart como Secret comum, vinda dos values.

Ao recriar o cluster, os segredos e o Postgres morrem juntos e nascem juntos, então nada fica órfão. O `kumi-provision` aplica `ALTER ROLE ... PASSWORD` a cada sync, então uma senha nova também converge um banco que tenha sobrevivido.

**BYOC de produção: opção E.** O `kumi-secrets` fica com `generated: {}`. O cliente preenche os mesmos nomes de Secret a partir do gerenciador da nuvem dele (ESO com AWS Secrets Manager, GCP Secret Manager ou Azure Key Vault), criados pelo Terraform de exemplo que vai com o chart. **As chaves de cifra e assinatura não ficam no Kubernetes:** `keys.provider: aws` (KMS) ou `vault` (o Transit do cliente). O banco gerenciado vive mais que o cluster, e só esses provedores rotacionam.

## Ataque à escolha

1. **"Um Secret do Kubernetes não é um cofre."** No dev, o Vault que havia guardava a chave de unseal num Secret do mesmo cluster: quem lê Secrets já lia o cofre. A opção C não piora nada e tira 300 MiB e quatro passos manuais. Em produção, o segredo vem da nuvem do cliente.
2. **"Recriar o cluster gera chaves novas, e os dados cifrados ficam ilegíveis."** No dev o banco é recriado junto; não há dado cifrado sobrevivente. No BYOC a chave fica no KMS, fora do cluster.
3. **"O Job pode sobrescrever uma senha em uso."** O script só escreve chaves ausentes. A RBAC não impede: `patch` nos nomes listados poderia trocar uma chave, então a garantia é o script, que está no chart e passa por revisão; a RBAC limita o raio aos Secrets da lista e tira `update`, `delete` e `list`.
4. **"`helm lookup` faria o mesmo sem Job."** O Argo CD renderiza com `helm template`, sem acesso ao cluster; o `lookup` volta vazio e regeneraria tudo a cada sync.
5. **"E se alguém apagar um Secret?"** O próximo sync do `kumi-secrets` (um sync pedido, ou qualquer mudança na lista, que o ConfigMap `kumi-secrets-spec` reflete) recria com valor novo. A senha de role converge pelo `kumi-provision`; uma chave de cifra nova perde o dado cifrado com a antiga, o mesmo que apagar a chave de um KMS. No dev isso é aceito; no BYOC a chave não está no cluster.

## Consequências

- As senhas entram nas URLs de conexão sem codificação, então só podem ter `A-Z a-z 0-9 . _ ~ -`. O gerador produz hexadecimal; um Secret do cliente fora disso faz o `kumi-provision` falhar com a mensagem do role, antes de qualquer serviço tentar conectar. Ler a senha à parte da URL é mudança de código nos serviços.

- O `kumi-gitops` perde o Vault, o ESO, o unsealer, os 25 `ExternalSecret` e o `bootstrap/` de passos manuais.
- `environments/<env>/kumi-secrets.yaml` é a lista de todo segredo do ambiente.
- Com o provedor `local`, o Kagi não rotaciona as chaves de acesso: o worker de rotação registra erro. Rotação exige `vault` ou `aws` (ver as perguntas).
- Só o Kagi tem a fábrica `aws` do `kumi-keys`. O Kanri, o Mado, o Nagare e o Kiroku não têm: na AWS, hoje só o `vault` serve para eles. O Kura entra na lista quando ganhar chave própria (ADR 43, entrega 3.5). É mudança de código nos serviços.

## Perguntas abertas (só o dono decide)

1. **Licença do dev:** commitar o `license.jwt` do dev no `kumi-gitops` público (recomendado; a ADR 22 diz que a licença é pública e o `deployment_id` a prende ao dev), ou guardá-la fora do git, o que vira um passo manual a cada ambiente novo.
2. **Rotação no dev:** aceitar que o dev não rotaciona as chaves do Kagi (recomendado agora), ou subir um OpenBao com Transit só para isso.
3. **Fábrica `aws` do `kumi-keys` no Kanri, no Mado, no Nagare e no Kiroku:** adicionar (recomendado, para o BYOC na AWS sem Vault).

# Contexto comum: decisões de borda e controle de acesso

Este arquivo é a base comum de quatro sessões paralelas. Cada uma decide um tema e escreve sua decisão nesta pasta.

## Cenários que toda decisão precisa servir
1. SaaS multi-tenant na nossa nuvem, com vários produtos.
2. BYOC (nuvem do cliente) com dois ou mais produtos.
3. BYOC com um produto só, tipicamente só o Ledger (Kura). O cliente pode ter o próprio gateway, WAF e IdP.

## Requisitos do usuário
- Seguro, correto e performático.
- Cada validação feita uma única vez, num único dono, de forma consistente. Sem validar a mesma coisa duas vezes.
- O código do produto não pode ter dois modos ("com gateway" e "sem gateway"). Evitar padrões repetidos e caminhos alternativos.
- O cliente que leva só o Ledger não deve carregar peças sem sentido para ele.
- Sem dependência que exija cadastro, conta ou SaaS externo. Só libs e infra self-hosted (Postgres, Valkey, Redpanda, OTel, Grafana/Tempo/Loki, Vault).

## Estado atual (pode ser mudado; é ponto de partida, não decisão)
- Produtos em Go. Kura (ledger) já valida JWT por JWKS, exige escopo e isola por tenant (lib `kumi-auth`).
- Identidade: fork do Casdoor (v4.29.0, Apache-2.0) com Kagi fino em Go por cima. Tokens ES256, chaves pela porta `kumi-keys` (local, Vault Transit, KMS).
- Torii: gateway próprio (Go) que hoje faz roteamento e checagens de tenant. ADR-0034 (Proposed) propôs gerar a tabela de rotas da borda a partir do OpenAPI de cada produto.
- Hashira: plano de controle (tenants, planos).
- ADRs em `docs/adr/` (0027 catálogo, 0031 Casdoor, 0032 chaves, 0034 rotas da borda). Código em `~/projects/professional/kumi-blocks/{kura,nagare,libs}`.

## Evidência de mercado já levantada
- Lerian (estudo em `~/Downloads/Lerian - Estudo dos Produtos`, ver `07 - Plataforma`): sem gateway, um host por produto. Cada produto chama o Access Manager (`POST /v1/authorize`) por requisição. O middleware lê o JWT sem verificar assinatura. Auth desligada por padrão (`AUTH_REQUIRED`). Rate limit e licença duplicados por produto. No BYOC tudo roda no cluster do cliente, o Access Manager é opcional. Licença validada em `license.lerian.io` (ou arquivo assinado). Agente de lifecycle da Lerian no cluster do cliente.
- Formance (multi-módulo, SaaS e self-hosted): gateway próprio (Traefik) com prefixo por módulo (`/api/ledger`), Auth central OAuth2 (EE). O JWT é validado no gateway por plugin e também em cada módulo. Planos ficam no control plane da cloud.
- SaaS puro (Stripe, Modern Treasury, Unit, Pismo, Mambu): borda própria com rate limit e limites por org; tenant na credencial; escopos por recurso.
- Produto único self-hosted (TigerBeetle, Blnk, Fineract): sem gateway; auth no produto ou delegada ao cliente.

## Proposta em discussão (ponto de partida para atacar, não para aceitar)
- Emissor do token decide uma vez: identidade, tenant ativo, plano inclui o produto (só emite `aud` e escopos contratados). Token curto.
- Produto verifica uma vez: assinatura local (JWKS em cache), `aud`, escopo da operação (mapa gerado do OpenAPI), tenant só do token, rate limit em memória, licença na partida.
- Cota medida de forma assíncrona pelo plano de controle, com corte por evento.
- Borda (nossa ou do cliente) só TLS, roteamento por prefixo e proteção por IP; não abre o token.
- Revogação e suspensão empurradas por evento para uma lista em memória nos produtos.

## Temas e arquivos
- `01-borda.md`: gateway por cenário, e se é código nosso ou configuração de Traefik/Envoy.
- `02-validacao-unica.md`: o dono de cada validação, sem repetição, sem dois modos no produto.
- `03-seguranca-do-token.md`: modelo de ameaças do token e mitigações.
- `04-planos-cotas-licenca.md`: planos, cotas, rate limit, medição e licença.

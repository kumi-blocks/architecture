# 38: Documentação publicada a partir da develop

- **Status:** Aceito em 2026-12-19
- **Data:** 2026-12-19
- **Base:** ADR 10 (contrato gerado do código, gates de drift, lint e quebra, repo de docs que o serviço alimenta), ADR 33 e 22 (BYOC)
- **Revê:** ADR 10 na seção 7 (workflow, nome do repo, versionamento), na D1 (App de publicação) e na decisão "publicação só no release"

## Contexto

O ADR 10 publicava o contrato só no merge do PR `Release X.Y.Z` na `main`. Nenhum repositório da `kumi-blocks` tem `main`: todos têm só a `develop`, que é a branch padrão e é o que os ambientes rodam. A publicação nunca dispararia, e as chamadas `@main` ao `tools` não resolviam.

Também ficaram para trás:

- o job `docs` da `release-pipeline.yml`, que clonava `kumi-labs/kumi-api-docs` e rodava o modelo antigo (o repo de docs buscando cada bloco na tag);
- o repo de docs só existia na org antiga, com o `docsgen` desse modelo;
- o Kagi serve a API na raiz do próprio host (`auth.kumi.dev/v1/...`), e o `publish.sh` e o `check.sh` exigiam um prefixo `/<nome>`.

A documentação passa a ter também páginas escritas à mão (visão geral, arquitetura, fluxos, diagramas) ao lado da referência gerada, no mesmo site Mintlify.

## Decisão

### 1. Publicar no push para a develop

- O PR do serviço para a `develop` só confere: export, drift, vacuum e oasdiff contra o contrato publicado. Um PR nunca publica.
- O push na `develop` (o merge de um PR) publica, e uma execução manual na `develop` republica. O job de publicação só roda nesses dois eventos, na `publish-branch` (padrão `develop`).
- **Só publica o que mudou.** O `publish.sh` compara o contrato exportado, normalizado, com o publicado. Igual, com título e prefixo iguais, não escreve nada e não abre PR.
- **Um PR por serviço**, no branch `openapi/<serviço>`, refeito a partir da `develop` do repo de docs a cada publicação e atualizado se já está aberto. Dois merges antes de o PR entrar viram um PR só, com o contrato mais novo.
- **Rótulo:** a entrada do changelog é `<data> · <sha curto>`, com a versão do contrato (`info.version`, a linha `/v1`) e o repositório de origem. O corpo é o `oasdiff changelog` contra o publicado. Sem release, não há outro número a usar.
- **Quebra:** o gate fica no PR do serviço, contra o contrato da branch base do PR (o que a `develop` serve). Comparar com o publicado faria o PR seguinte a uma quebra aceita falhar até o PR de docs entrar. O rótulo `api-breaking` no PR deixa a quebra passar. No push, o merge já aconteceu: a publicação compara com o publicado, não bloqueia e marca a entrada como quebra de compatibilidade.
- **Reverter fecha o PR.** Quando a `develop` do serviço volta a servir o contrato publicado, a publicação fecha o PR `openapi/<serviço>` aberto e apaga o branch, para ele não publicar um contrato que ninguém serve.
- **A execução mais nova vence.** Uma execução cujo commit já não é a ponta da `develop` não publica: a seguinte publica.
- A release (ADR-0028) não publica nada. Se um dia a produção ficar atrás da `develop` o bastante para importar, uma segunda versão do site, alimentada pela release, é outro ADR.
- **O site de produção sai da `main` do `kumi-api-docs`.** O contrato entra pela `develop` do repo de docs, que o Mintlify mostra só como preview. A versão publicada é a `main`, que avança quando a `develop` do repo de docs entra nela.

### 2. Dono de cada arquivo no `kumi-blocks/kumi-api-docs`

| Caminho | Quem escreve |
|---|---|
| `services/<serviço>/openapi.yaml`, `service.yaml`, `changelog.mdx` | só o `publish.sh` |
| `docs.json`, `erros.mdx`, `services/<serviço>/errors.mdx` | só o `scripts/build-nav.sh` |
| `docs.base.json`, `index.mdx`, `visao-geral/`, `implantacao/`, `arquitetura/<área>/` | pessoas |

- O `docs.json` é gerado e commitado, porque o Mintlify publica o repositório como está. O `build-nav.sh` parte do `docs.base.json` e só **acrescenta** uma aba por serviço, sem mexer nas abas da base. A base lista o `erros` onde quiser, e o script falha se ela não listar.
- O `build-nav.sh` e o `check.sh` vivem só no repo de docs, com os testes deles. O `tools` deixa de ter o esqueleto: o gerador que o pipe roda é o mesmo que o CI de docs confere.
- O workflow commita `services/<serviço>`, `docs.json` e `erros.mdx`. Antes, o `erros.mdx` regenerado ficava de fora.

### 3. Kagi e Mado

- **Kagi publica, na raiz do host.** `route-prefix: /` quer dizer que o serviço é dono da raiz do próprio host. O `check.sh` exige então um `servers[].url` sem caminho e reprova outro serviço no mesmo host (origem e prefixo únicos entre serviços). O Kagi ganha o comando `kagi-openapi`, que imprime o `ExportSpec()`.
- **Mado não publica.** O `/bff` é o backend privado do console: sem `servers`, sem escopos, sessão por cookie, muda com a SPA. Publicar seria prometer um contrato a terceiros. O teste de drift dele continua; a arquitetura dele está nas páginas escritas à mão.

### 4. Autenticação

> **Atualização (2026-12-24):** não há um App só de docs. Um único GitHub App da org serve o CI (nota no ADR 10), e cada job pede um token restrito aos repositórios em que escreve. São seis os serviços que publicam, com o Mamori.

Um GitHub App de docs, instalado só no `kumi-api-docs`, com `contents` e `pull-requests` de escrita. O token é pedido só no job de publicação, só para o repo de docs, e vive só em variável de ambiente. O job de conferência não usa segredo: o repo de docs é público, e o contrato publicado é lido com o token do próprio job.

Substitui a D1 do ADR 10 (reusar o App de release): o motivo dela era publicar dentro da release. Agora cada push na `develop` de cinco repositórios publicaria com um App que cria tags e releases.

### 5. Referências

- `uses: kumi-blocks/tools/...@develop` em todo chamador, e `tools-ref` e `docs-branch` com padrão `develop`. Uma tag do `tools` entra quando o `tools` tiver releases.
- O job `docs` e a entrada `docs-block` saem da `release-pipeline.yml`.

## Alternativas rejeitadas

| Alternativa | Por quê |
|---|---|
| Manter a publicação só na release e criar a `main` | nada é publicado até existir um processo de release; criar a `main` só para isso é contornar o problema |
| Publicar na tag | nenhum serviço tem tag hoje |
| Um PR por merge (`openapi/<serviço>-<sha>`) | um PR por merge, e corrida na ordem dos merges |
| Uma entrada por merge, mesmo sem mudança | o changelog fica cheio de entradas vazias |
| `route-prefix: /v1` no Kagi | passa na regra por acaso, mente sobre a borda e quebra no `/v2` |
| Mover o Kagi para `/kagi` na borda | muda o issuer e as URLs de login por causa da documentação |
| `docs.json` editado à mão com marcadores | dois escritores no mesmo arquivo |
| Scripts de docs no `tools`, consumidos pelo repo de docs numa versão fixa | o pipe e o CI de docs podem discordar |
| Token pessoal (PAT) | preso a uma pessoa, expira, e o PR sai em nome dela |

## Consequências

- O site mostra o contrato da `develop`, que é o que os ambientes rodam.
- O primeiro conteúdo do `kumi-api-docs` saiu do mesmo `publish.sh`, a partir do contrato commitado de cada serviço, que o teste de drift garante igual ao que o código serve. O primeiro merge de cada serviço com o pipe não muda nada se o contrato for o mesmo.
- Dois PRs de docs de serviços diferentes que mudam o mesmo código compartilhado (um `KUMI-*`) ou a navegação conflitam no `erros.mdx` ou no `docs.json`, que os dois regeneram. Depois que o primeiro entra, uma execução manual do `openapi` do segundo serviço refaz o branch sobre a `develop` e resolve; a próxima mudança de contrato dele também.
- O Actions está ligado, e o fluxo já rodou: os PRs `openapi/*` do `kumi-api-docs` são abertos pelo `kumi-blocks[bot]` e entram desde 2026-12-22.
- O `kumi-api-docs` ainda não tem a `main`, só a `develop`. Pela regra acima, o site de produção não tem de onde sair até ela ser criada.

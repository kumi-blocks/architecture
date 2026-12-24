# 46: Política de rede: tudo negado, e uma lista só de quem fala com quem

- **Status:** Aceito em 2026-12-24
- **Implementado e testado (2026-12-24):** o ambiente local, com o k3s, que aplica a política com o kube-router embutido.
- **Não testado:** o BYOC, outro CNI (Calico, Cilium, AWS VPC CNI) e um banco, um Kafka ou um object storage gerenciados.
- **Data:** 2026-12-24
- **Base:** ADR 01 (o produto não confia na rede), 35 (segredos), 36 (Postgres), 42 (quem pode chamar)
- **Responde:** à pergunta 3 do `36`, na seção "Papel de banco do Kanri e do Mado"

## Contexto

Os charts tinham uma política de entrada por serviço, desligada em todos os ambientes, e nenhuma de saída. Medido no ambiente local: um pod qualquer, até de outro namespace, abria conexão com o Postgres, o Kafka, o object storage, o Kanri e o Collector.

- **O Kafka não tem autenticação hoje.** Quem o alcança publica no tópico do registro de tenants e no da trilha de acesso.
- **O Collector também não tem,** e o que ele recebe vira entrada da trilha.
- **O Nagare chama endereços que o cliente escolhe.** O código já recusa endereço privado; falta uma segunda barreira, que não dependa dele.

A rede não substitui a autenticação: o `01` continua valendo, e a mensageria autenticada é outra entrega. A política reduz quem consegue tentar.

## Decisão 1: onde a lista mora

| Opção | Contra | Veredito |
|---|---|---|
| Uma política em cada chart de serviço (o que havia) | O fluxo tem duas pontas em dois charts, e elas divergem: o Kanri já precisava lembrar do Kagi. O Postgres e o Redpanda não têm chart nosso onde pôr a deles. O job de migração roda antes da política do próprio chart | rejeitada, e removida |
| Service mesh com mTLS | Prova a identidade de cada pod, mas põe um proxy ou agente em cada nó e uma PKI para operar | rejeitada. A cifra entre pods vem do TLS no próprio serviço (`47`); a malha volta se um cliente exigir identidade por pod |
| Política do CNI (Cilium, Calico), com nome de host e L7 | Prende o BYOC a um CNI | rejeitada |
| **Um chart `kumi-network`, com `NetworkPolicy` padrão e uma linha por fluxo** | Um fluxo novo muda outro chart além do serviço | **escolhida** |

Cada linha tem origem, destino e portas, e gera a saída de um lado e a entrada do outro. As duas pontas não têm como divergir. O chart entra antes de qualquer pod. No Argo CD, ele também cria os namespaces; no Helm puro não, porque o Helm recusa um namespace que já existe. Remover o chart nunca apaga o namespace, que tem os volumes do banco.

## Decisão 2: o que fica aberto

Nos namespaces `kumi` e `kumi-observability`, tudo é negado, entrada e saída. Todo pod só tem o DNS. O resto é a lista de `flows` do chart:

| De | Para |
|---|---|
| Gateway | Kagi, Mado e as APIs do Kura, do Mamori, do Nagare e do Kiroku. O Kanri não |
| Mado | A API de cada serviço e o Postgres. Nem Kafka nem arquivos |
| Serviços | O Kagi (chaves), o Postgres, o Kafka e o Collector |
| Kagi | O JWKS do Kanri e do Mado, os arquivos, o email e a internet na 443, para os provedores de login dos clientes |
| Kiroku | Os arquivos |
| **Nagare** | **A internet, só em endereço público e nas portas que ele aceita num endpoint (443 e 1024 em diante)** |
| Postgres | Os arquivos (backup) e a API do Kubernetes, que a instância do CloudNativePG usa |
| Collector | O Kafka, o Grafana e as métricas do Postgres |

**A saída do Nagare.** Os endereços excluídos são os mesmos que o código dele recusa: redes privadas, link-local (onde fica o serviço de metadados da nuvem) e reservadas. Se o código falhar, a rede barra. Um cliente cujos pods, nós ou bancos têm endereço **público** precisa somá-los à exclusão: a política não os reconhece sozinha.

**Kura e Mamori.** O Kura ainda não chama o Mamori (`43`). A entrega que ligar os dois acrescenta a linha; sem ela, a chamada falha.

**Serviço gerenciado.** O ambiente troca o seletor de pods por um bloco de endereços, só naquele destino.

## Decisão 3: provar que a política vale

Um CNI que não implementa `NetworkPolicy` a aceita e a ignora. Testar só que os serviços funcionam passaria do mesmo jeito.

`local/network-test.sh`, no `kumi-gitops`, faz 34 tentativas de conexão. Para cada porta fechada há alguém que a abre, então um destino fora do ar também reprova.

| | Sem a política | Com a política |
|---|---|---|
| Fluxos da lista | 11 de 11 abertos | 11 de 11 abertos |
| Todo o resto | **0 de 23 fechados** | **23 de 23 fechados** |

Cobre um pod estranho no mesmo namespace e em outro, o Mado sem acesso ao Kafka, e o Nagare alcançando um endereço público e não o privado da mesma máquina. O ambiente também subiu do zero com a política: todos os apps saudáveis, os consumidores do Kafka sem atraso, as métricas chegando, um backup concluído e uma restauração feita.

O BYOC roda o mesmo teste na instalação, sem a parte da internet, que usa o Docker local.

## Um pod nasce antes da regra dele

O Kubernetes não garante que a regra já exista quando o pod começa. No k3s, a primeira conexão é recusada por um instante. Os jobs de migração criavam um pod novo a cada falha, e cada um caía no mesmo instante: **a migração do Kanri e a do Mado nunca passavam**.

| Opção | Contra | Veredito |
|---|---|---|
| Repetir no mesmo pod (`restartPolicy: OnFailure`) | Testado: ao esgotar as tentativas, o Job apaga o pod, e o log da falha vai junto. Sobra só `BackoffLimitExceeded` | rejeitada |
| Cada serviço repete a conexão ao migrar | O mesmo código em seis serviços | rejeitada |
| **Um passo antes, no `kumi-common`, que espera o Postgres responder** | Uma imagem a mais (`postgres:18-alpine`) no job; `migrations.waitImage` a troca | **escolhida** |

O pod que falha fica, com o log. Testado com uma migração que falha de verdade: os pods das tentativas continuam lá, e `kubectl logs` mostra a causa. As seis migrações passam na primeira tentativa.

## Papel de banco do Kanri e do Mado

Os dois rodavam como donos das próprias tabelas: uma injeção de SQL poderia apagá-las ou mudar a versão das migrações. Agora são como os outros:

- `kanri_owner` e `mado_owner` só migram. `kanri_app` e `mado_app` rodam o serviço, com `SELECT`, `INSERT`, `UPDATE` e `DELETE` nas linhas, e nada na tabela de versões.
- A migração dá as permissões e recusa um papel superusuário, com `BYPASSRLS` ou que herde o dono.
- **Sem parada:** o papel novo nasce ao lado do antigo, a migração dá as permissões, e só o pod novo o usa. O pod velho segue como dono até sair.

**RLS no Kanri: não agora.** Ele é o plano de controle, e quase toda operação dele atravessa os tenants (listar, publicar o registro, conferir o tópico). Com RLS, essas operações precisariam de um papel que a ignora, e a proteção sobraria só para as licenças. Se quisermos essa parte, a proposta vem com alternativas num ADR próprio.

## Ataque à escolha

1. **"Quem cria um pod no namespace escolhe o rótulo e fura a política."** Sim. Criar pod ali já dá acesso aos Secrets. A política protege de um pod invadido, não de quem administra o cluster.
2. **"O Kagi com a internet aberta na 443 é um caminho de saída."** É. Os provedores de login são de cada cliente, e a lista muda sem deploy. Fechar por nome pede um proxy de saída, que só se paga com um cliente que o exija.
3. **"A API do Kubernetes está aberta para toda rede privada na 443."** Só para o Postgres e o job de segredos, e porque o endereço dela muda por cluster. Um ambiente que o conhece estreita `api-server`.
4. **"Os namespaces dos operadores ficaram de fora."** Argo CD, cert-manager, CloudNativePG e Envoy Gateway são charts de terceiros. Um pod deles invadido não alcança o banco pela rede, fora o do CloudNativePG, mas já controla o cluster por outros meios.

5. **"Um serviço invadido que está na lista ainda faz estrago."** Faz. O Kafka segue sem autenticação: quem tem o fluxo `events` publica em qualquer tópico, o do registro de tenants inclusive. Isso fecha com a mensageria autenticada (entrega 11), não com a rede.

## Consequências

- **Fica mais fácil:** responder a um cliente quem fala com quem, com um arquivo e um teste.
- **Fica mais difícil:** toda integração nova precisa de uma linha em `flows`. O sintoma de esquecê-la é conexão recusada ou tempo esgotado.
- **Removido:** o bloco `networkPolicy` dos charts de serviço e do `kumi-objectstore`. Nenhum ambiente ligava o dos serviços.
- **Pendente:** a mensageria autenticada, decidida no `47` e ainda não feita, e o teste num CNI de nuvem.

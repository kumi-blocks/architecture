# 47: Cifra em trânsito e no disco: TLS em toda conexão, sem malha, e o Kafka com senha e permissão por serviço

- **Status:** Aceito em 2026-12-24. Feita a 28a (borda e Postgres)
- **Testado antes de escrever (2026-12-24):** num Redpanda 26.3.2 em container, TLS com SCRAM-SHA-512, permissão por prefixo de tópico, troca do certificado sem reiniciar e a porta administrativa com TLS e senha. Custo do TLS em Go, num laço local. O resto é leitura de código e de documentação
- **Testado no k3d (2026-12-24, 28a, `local/tls-test.sh` no `kumi-gitops`):** Postgres sem TLS é recusado, com outra CA ou outro nome o cliente não conecta, o Kura e o Kagi não sobem com outra CA, e a porta 80 redireciona e ainda emite o certificado, com o Pebble no lugar do Let's Encrypt
- **Não testado:** nada em nuvem, nem com um Postgres gerenciado. Cada entrega traz o próprio teste
- **Data:** 2026-12-24
- **Base:** ADR 01 (o produto não confia na rede), 03 (DPoP), 08 (eventos), 35 (segredos), 36 (Postgres), 37 (observabilidade), 42 (quem pode chamar), 45 (backup), 46 (política de rede)
- **Ajusta:** `08`, `35`, `36`, `37` e `46`, na seção "O que muda nos outros ADRs"
- **Fora daqui:** a cifra de CPF e CNPJ dentro do banco e dos eventos (`48`)

## Contexto

O dono pediu que dado sigiloso ande e fique cifrado. Lido no código e nos charts:

| Trecho | Hoje | O que passa |
|---|---|---|
| Navegador e cliente até a borda | HTTPS, mas a porta 80 serve as mesmas rotas, sem redirecionar | Senha, token, CPF |
| Borda até os serviços | HTTP | O mesmo |
| Mado até o Kagi | HTTP. O `30` já exigia TLS | A senha de quem entra |
| Mado até os produtos, e serviços até o Kagi | HTTP | Token com DPoP, dados de titular, e as chaves públicas que validam todo token |
| Serviços até o Kafka | Sem TLS e **sem senha** | Todo evento, com CPF e nome |
| Serviços até o Collector | Sem TLS e sem senha | Logs, traces e o registro de quem leu o quê, que vira a trilha |
| Serviços até o Postgres | `sslmode=require`: cifra, mas aceita qualquer certificado. O servidor também aceita conexão sem TLS | Tudo |
| Kagi até o servidor de e-mail | STARTTLS só se o servidor oferecer. O tipo `SUBMAIL` nem confere o certificado | Link de convite e de senha nova |
| Discos | Nada exige cifra, e nada confere | Tudo |

O DPoP e a política de rede reduzem o dano, mas não cifram. Quem lê o tráfego não reusa um token com DPoP, mas lê a resposta. Quem responde no lugar do Kagi entrega a própria chave pública e assina o token que quiser.

As resoluções [BCB 448](https://www.normasbrasil.com.br/norma/resolucao-448-2025_488304.html) e [CMN 5.274](https://www.normasbrasil.com.br/norma/resolucao-5274-2025_488277.html), de 18/12/2025, põem mecanismos de criptografia e gestão de certificados entre os controles mínimos das instituições autorizadas, que são os nossos clientes. O texto não separa trânsito de repouso. É leitura nossa, não parecer.

## Decisão 1: TLS entre os serviços

O `46` rejeitou a malha por falta de quem pedisse cifra entre pods. O pedido chegou, então a comparação foi refeita com ele.

| Opção | A favor | Contra | Veredito |
|---|---|---|---|
| **A. TLS no próprio serviço, certificado do cert-manager** | Cifra de processo a processo, até no mesmo nó. O cliente confere com quem fala. Vale igual para um Postgres ou Kafka gerenciado. O cert-manager já está no ambiente (`45`) | Mexe nas libs e na configuração de todo serviço. Uma CA interna para cuidar | **escolhida** |
| B. Malha (Istio ambient, Linkerd) | Nenhuma linha de código. Prova qual pod chama. Troca certificado sozinha | Um agente por nó ou proxy por pod e um plano de controle, em cada cliente, operados por uma pessoa. Não cobre banco e Kafka fora do cluster. O `01` recusa impor peça obrigatória ao BYOC | rejeitada |
| C. Cifra no CNI (Cilium, Calico) ou na nuvem | Nenhuma linha de código | O Cilium [não cifra entre pods do mesmo nó](https://docs.cilium.io/en/stable/security/network/encryption-wireguard/), e no local e em cliente pequeno há um nó só. A cifra é entre nós: não prova qual serviço responde. Prende o BYOC a um CNI, o que o `46` recusou. Na AWS, a cifra automática [depende do tipo da máquina](https://docs.aws.amazon.com/eks/latest/best-practices/network-security.html) | rejeitada como resposta; o cliente pode somar |
| D. mTLS em cada serviço | Prova também quem chama | Quem chama já se prova por token e DPoP (`03`, `42`). Seria uma segunda identidade, com um certificado por cliente para emitir e trocar | rejeitada agora |

**A malha custa mais do que resolve aqui.** Num [estudo com 3.200 requisições por segundo](https://arxiv.org/html/2411.02267v1), o p99 subiu 0,03 s com o Istio ambient e 0,08 s com o Linkerd, sobre uma base de 0,22 s, com 0,15 a 0,24 CPU a mais por ponta. Mas o motivo principal não é a latência: a malha não alcança o serviço gerenciado, então o TLS no cliente do Postgres e do Kafka seria feito de qualquer jeito. Sobraria só o HTTP, que é uma mudança pequena nas libs.

**A escolha não fecha a porta.** Um cliente que já tem malha a usa por cima.

**O `46` precisa mudar** na linha da malha: ela não volta mais por "cifra entre pods", que este ADR entrega. Volta se um cliente exigir **identidade por pod**. A lista `flows` não muda: as portas continuam as mesmas.

### Como fica

- **Servidor:** a `kumi-runtime` serve TLS 1.3 na mesma porta quando recebe `HTTP_TLS_CERT_FILE` e `HTTP_TLS_KEY_FILE`. O Kagi tem servidor próprio e recebe a mesma peça. TLS da biblioteca padrão do Go; nosso é só reler o arquivo.
- **Certificado novo sem reiniciar:** o servidor relê o arquivo a cada minuto e o usa na conexão seguinte. Um arquivo inválido não derruba o atual: gera log e métrica.
- **Cliente:** toda chamada interna usa o transporte da lib, que confia **só** na CA interna, não nas públicas. Entram o leitor de chaves (JWKS), o `serviceclient`, o Mado, o Kanri e o Kagi.
- **Borda até o serviço:** o Envoy cifra de novo com [`BackendTLSPolicy`](https://gateway.envoyproxy.io/docs/tasks/security/backend-tls), que confere a CA e o nome.
- **Sem volta para HTTP:** com `KUMI_REQUIRE_TLS=true`, um serviço recusa iniciar com URL interna `http://`, Kafka sem TLS e senha ou Postgres sem `verify-full`. O `kumi-common` passa a pôr essa variável em todo pod **no mesmo commit da virada**, sem opção nos values. Antes disso ela não existe em lugar nenhum, e os serviços que já sabem falar TLS seguem como hoje.
- **Onde vale:** em todo cluster, **inclusive no k3d do `local/up.sh`**, que é o único ambiente que temos e o lugar onde isto é testado: TLS interno, senha do Kafka e token do Collector ficam ligados nele. Só fica de fora o processo solto na máquina de quem desenvolve (`make run`, com `KUMI_ENV=local`, que nenhum pod usa).
- **A porta de administração (8081) segue em HTTP.** Só o kubelet a usa, a política do `46` a fecha para o resto, e ela não leva dado de cliente. As métricas do Postgres (9187), idem.

### A CA e os certificados

| | |
|---|---|
| CA interna | Criada pelo cert-manager em cada ambiente, 10 anos, troca só manual. O cliente BYOC pode apontar o emissor dele |
| Certificado de serviço | ECDSA P-256, 90 dias, renovado aos 60 |
| Quem confia | ConfigMap `kumi-ca-bundle`, nos dois namespaces, criado pelo job do chart `kumi-ca`, com toda CA de `versions`. Só a `active` assina |

**Trocar a CA tem ordem**, porque quem só confia na antiga recusa o certificado da nova: soma a nova em `versions` e reinicia os pods em rodízio; torna-a `active` e renova os certificados; tira a antiga e reinicia de novo. Não há parada. É raro, então o cliente lê a CA só ao iniciar, e não criamos recarga a quente para ela.

**`trust-manager` fica de fora por ora.** Ele distribuiria o bundle, mas [a própria documentação](https://cert-manager.io/docs/trust/trust-manager) manda copiar a raiz à mão antes de trocá-la, que é o passo que importa, e [o recurso dele está para ser substituído](https://cert-manager.io/announcements/2025/09/05/trust-manager-clusterbundle-future). Volta quando houver mais de uma CA ou mais namespaces.

## Decisão 2: Kafka com senha e permissão por serviço

| Opção | Contra | Veredito |
|---|---|---|
| Certificado de cliente (mTLS) | Uma identidade por certificado, com troca em todo cliente. Cada Kafka gerenciado faz de um jeito | rejeitada |
| Token do Kagi (OAUTHBEARER) | [Pago no Redpanda](https://docs.redpanda.com/current/get-started/licensing/overview). O Kagi publica no Kafka e dependeria de si mesmo para entrar | rejeitada, como no `08` |
| **TLS com usuário e senha (SCRAM-SHA-512), e ACL por usuário** | Uma senha por serviço para guardar e trocar | **escolhida** |

SCRAM, ACL e TLS não estão na lista de recursos pagos do Redpanda. O Amazon MSK também [aceita SCRAM](https://docs.aws.amazon.com/msk/latest/developerguide/msk-password-howitworks.html) e liga o TLS junto. A variante SHA-512 no MSK precisa ser confirmada na instalação.

O Mado não usa o Kafka. Tudo é negado até uma linha abrir. `R` lê, `W` escreve, `C` cria.

| Usuário | Próprio | Dos outros (só `R`) | Grupos |
|---|---|---|---|
| `kagi` | `R W kagi.` | `kiroku.settings.v1` | nenhum |
| `kanri` | `R W C kanri.` | `kagi.access.v1`, `kagi.key.v1`, `kiroku.settings.v1`, e `<serviço>.erasure.v1` dos cinco (`44`) | nenhum hoje; o dos relatórios de remoção, com `.retry` e `.dlq` |
| `kura` | `R W kura.`, `core-kura-projector.` | comuns | `core-kura-projector` |
| `mamori` | `W mamori.` | comuns | nenhum |
| `nagare` | `W nagare.`, `R W platform-nagare-ingest.` | comuns, e só os tópicos do catálogo de webhooks | `platform-nagare-ingest` |
| `kiroku` | `R W C kiroku.`, `kiroku-access.`, `kiroku-directory.` | comuns, os tópicos que ele ingere, `kagi.actor.v1`, `kumi.access.v1` | `kiroku`, `kiroku-access`, `kiroku-directory` |
| `collector` | `W kumi.access.v1` | nenhum | nenhum |
| `provision`, `restore` | administração, só enquanto o job ou a restauração roda | | |

Comuns: `kanri.tenant.v1`, `kagi.access.v1`, `kagi.key.v1`, `kiroku.settings.v1`. No `kanri.tenant.v1`, também `DescribeConfigs`: o serviço confere que o tópico é compactado, e só `R` não mostra isso. O **Nagare não lê `kura.holder.v1`**: ele não entrega evento de titular, e agora não consegue. A tabela saiu do código; a entrega a confere contra o que cada serviço de fato abre.

- **Onde mora:** uma lista em `kumi-provision`, ao lado da de tópicos. O job cria usuários e ACLs e remove a ACL que saiu da lista. No Kafka gerenciado, a mesma lista é o que o cliente aplica.
- **Trocar a senha sem parada:** cada serviço tem dois usuários possíveis, `kura-a` e `kura-b`, com as mesmas ACLs. Cria o outro, troca o Secret, reinicia em rodízio, apaga o antigo.
- **Configuração:** uma peça só na lib monta as opções do cliente Kafka (`KAFKA_TLS_CA_FILE`, `KAFKA_SASL_USER`, `KAFKA_SASL_PASSWORD_FILE`). Hoje há cerca de dez lugares que abrem conexão, cada um por si.

**Remoção de dados (`44`).** Cada serviço confirma em `<serviço>.erasure.v1`, que cai no próprio prefixo: só ele escreve, só o Kanri lê. É a regra "aceita a resposta só do tópico daquele serviço", agora imposta pelo broker. O consumidor do Kanri ainda não existe; quem o criar acrescenta o grupo aqui. Os tombstones de `kiroku.settings.v1`, `kanri.tenant.v1` e `kagi.actor.v1` são de quem é dono do tópico.

**Kura e Mamori (`43`, 3.5).** Falam por HTTP e a fila fica no banco do Kura. Não entra ACL nenhuma.

**Verificado num Redpanda real:** sem senha, recusado. O usuário do Kura escreve em `kura.` e recebe `TOPIC_AUTHORIZATION_FAILED` em `kanri.tenant.v1`, para escrever e para ler. Trocado o arquivo do certificado, o broker passou a servir o novo em até 6 segundos, sem reiniciar. Falta repetir com o Secret montado no cluster.

### O Redpanda por dentro

Quem alcança a porta administrativa cria usuário e desliga a autenticação. Sem fechá-la, o resto desta decisão não vale.

| Porta | Hoje | Passa a |
|---|---|---|
| Administrativa (9644) | HTTP sem senha. O `46` só a abre para o próprio Redpanda e o job dele | TLS, e senha com `admin_api_require_auth`. Usa os mesmos usuários SCRAM |
| Entre brokers (33145) | Sem TLS | mTLS: aqui não há senha, então só o certificado prova que o outro lado é um broker |

Testado com um broker: com a senha exigida, usuários e configuração respondem 403 a um anônimo e 200 ao administrador, e HTTP não conecta. **Prontidão e métricas seguem abertas**, por desenho do Redpanda; não levam dado de cliente. A porta entre brokers só foi vista subir com mTLS: precisa de um teste com três brokers, que a 11b faz. No Kafka gerenciado, as duas são do provedor.

### Telemetria

O Collector passa a exigir TLS e um token por serviço, com o [`bearertokenauth`](https://github.com/open-telemetry/opentelemetry-collector-contrib/blob/main/extension/bearertokenauthextension/README.md). O arquivo aceita vários tokens, então dá para revogar um só. Os serviços usam as variáveis padrão do OpenTelemetry.

**Limite:** o token prova que é um serviço da casa, não qual. Um serviço invadido ainda pode mandar um registro de leitura em nome de outro. Fechar isso pede publicar o acesso direto no Kafka, que o `23` recusou para manter o Kafka fora da leitura. O risco fica aceito e escrito.

## Decisão 3: borda, Postgres e e-mail

**Borda.** A porta 80 só redireciona (301) e responde ao desafio do certificado, cuja rota é mais específica e vence a do redirecionamento. As rotas dos serviços passam a apontar só para a porta 443. HSTS começa em **um dia** e sobe para um ano com o primeiro domínio de produção estável, sem `preload`. Até lá, dá para desfazer em um dia. TLS 1.2 no mínimo para fora. O redirecionamento não protege quem mandou um token na porta 80: ele já passou em claro. Por isso a documentação da API só mostra `https`.

**Postgres.** Duas pontas, porque cada uma sozinha falha:

| | Cluster | Gerenciado |
|---|---|---|
| O cliente confere o servidor | `verify-full` com a CA interna | `verify-full` com a CA da nuvem |
| O servidor recusa quem vem sem TLS | `hostnossl all all all reject` | [`rds.force_ssl=1`](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/PostgreSQL.Concepts.General.SSL.html), padrão no RDS desde o Postgres 15 |

O CloudNativePG [aceita o certificado do cert-manager](https://cloudnative-pg.io/docs/1.28/certificates) e recarrega sem parar. Vale para serviços, jobs, restauração e o motor do Kagi, que usa outro driver.

**E-mail.** O `starttls` passa a ser obrigatório: sem ele, o envio falha com erro claro. A biblioteca atual do Kagi (`casdoor/gomail`) não tem como exigir; só tenta.

| Opção | Contra | Veredito |
|---|---|---|
| Só aceitar TLS direto na porta 465 | Há provedor que só oferece a 587 | rejeitada |
| Alterar o `gomail` | Mais um fork para manter | rejeitada |
| **Trocar por [`wneessen/go-mail`](https://github.com/wneessen/go-mail)** | Refaz o envio, que é pequeno. Ainda está em 0.x (0.8.2, de novembro) | **escolhida** |

O contrato da `/v1` não muda de forma, muda de efeito: um tenant com servidor sem TLS deixa de enviar. Sai também o `InsecureSkipVerify` do tipo `SUBMAIL`, e o endereço de SMS passa a exigir `https`.

## Decisão 4: disco cifrado

| Opção | Contra | Veredito |
|---|---|---|
| Cifrar no Postgres (TDE) | O Postgres da comunidade não tem | rejeitada |
| Cifrar o disco no nó (LUKS), por nós | Chave e desbloqueio por nossa conta, em cada cliente | rejeitada |
| **Exigir a cifra do provedor e conferir na instalação** | Confiamos na nuvem do cliente, como em todo o resto | **escolhida** |

Protege contra disco, snapshot e cópia que saem da nuvem. **Não protege de quem entra no banco:** para isso existe o `48`.

| Item | Exigência | Como a instalação prova (AWS) |
|---|---|---|
| Postgres | Volume cifrado, com cópias | `StorageEncrypted` da instância |
| Kafka | Volume cifrado | Volumes do cluster com `Encrypted` |
| Volumes do cluster | `StorageClass` cifrada e escrita no values, nunca a padrão | Todo volume em uso com `Encrypted` |
| Secrets do Kubernetes | Cifra na API do cluster | [EKS 1.28 ou mais novo](https://docs.aws.amazon.com/eks/latest/userguide/envelope-encryption.html) já cifra |
| Arquivos e cópias | Já exigido | A `kumi-storage` confere ao iniciar (`33`) |

Um script no `kumi-gitops`, só de leitura e com a credencial de quem instala, faz essas perguntas e gera o relatório que fica com o cliente. Falhou um item, a instalação não termina. **Conferir antes de pôr dado:** no RDS, [não dá para ligar a cifra depois](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Overview.Encryption.html); é preciso criar outra instância. A AWS vem primeiro; outra nuvem ganha a versão dela com o primeiro cliente que a use. O ambiente local fica isento: a cifra ali é a do disco da máquina de quem desenvolve.

## Ataque à escolha

1. **"A CA interna no cluster é um segredo que assina qualquer nome."** Sim. Quem lê aquele Secret já lê todos os outros do namespace. No BYOC com exigência maior, o emissor é o do cliente e a chave não entra no cluster.
2. **"Certificado vencido derruba tudo de uma vez."** É o risco novo mais sério. Renova com 30 dias de folga, cada serviço publica a data de vencimento do certificado **que está servindo**, e o alerta dispara com 20 dias.
3. **"Ligar o TLS de uma vez quebra o que estiver no ar."** Hoje não há produção. A virada é um commit no `kumi-gitops`, depois que todo serviço já sabe falar TLS, e desfazer é reverter. Se um cliente entrar antes, a virada precisa de duas portas ao mesmo tempo, e o plano muda.
4. **"O arquivo local e o e-mail de teste seguem sem TLS."** Só existem no dev e no local. O critério da entrega 11 diz "todo o tráfego", e deve dizer "todo o tráfego de produção".

## Quanto custa

Medido num container de 4 CPUs, cliente e servidor na mesma máquina, corpo de 1 KB, com o TLS padrão do Go. Vale como ordem de grandeza, não como promessa:

| | p50 | p95 | p99 |
|---|---|---|---|
| HTTP, conexão mantida (20.000 pedidos, mediana de 3) | 37 µs | 65 µs | 86 µs |
| TLS 1.3, conexão mantida | 51 µs | 74 µs | 95 µs |
| HTTP, conexão nova (3.000) | 0,12 ms | 0,15 ms | 0,24 ms |
| TLS 1.3, conexão nova, certificado RSA de teste | 1,58 ms | 1,92 ms | 2,04 ms |

Com conexão mantida, o custo é de cerca de 10 a 15 µs por salto. O que pesa é abrir conexão, então o que se vigia é o reuso.

**Medir em cada entrega:** a carga do Kura (`make test-load`) com e sem TLS no Kafka, três execuções alternadas de cada; a mesma carga passando pela porta HTTP, que o teste atual não cobre; e o login pelo Mado, que tem mais saltos. Sempre p50, p95, p99, vazão, CPU e conexões abertas por segundo. **Limite:** se o p99 do lançamento subir mais que 5% além da variação entre execuções iguais, a entrega para até achar a causa.

## O que quebra, e para quem

| Mudança | Afeta |
|---|---|
| URLs internas viram `https` | Variáveis de todos os serviços, e as origens aceitas pelo DPoP (`AUTH_DPOP_ORIGINS`), no mesmo commit |
| Kafka exige senha | Todos os serviços, o Collector, `kumi-provision` e `restore/events.sh` |
| Collector exige token | Todos os serviços |
| Postgres exige TLS conferido | Serviços, jobs e quem usa `psql` à mão |
| Porta 80 só redireciona | Nenhum cliente hoje. O local segue em HTTP |
| E-mail exige TLS | Tenant com servidor próprio sem TLS. Nenhum hoje |

Nenhum evento, dado gravado ou contrato público muda de forma.

## Entregas

Os números são os do roadmap. Cada linha é uma thread por repositório de cada vez.

| Ordem | Entrega | Repositórios | Espera | Pronto quando |
|---|---|---|---|---|
| 1 | 28a: borda, Postgres | `kumi-helm`, `kumi-gitops` | O `46` na `develop` | A porta 80 só redireciona e ainda emite certificado; conexão sem TLS ao Postgres é recusada; com outra CA o serviço não conecta |
| 2 | 11a: cliente Kafka e servidor e cliente TLS nas libs | `libs` | Vez na fila das libs | Testes com Redpanda real, com TLS, senha errada e ACL; certificado trocado em uso sem reiniciar |
| 3 | Serviços sobem a versão das libs | os seis serviços e o Mado | 11a, e a fila de cada repositório | Sem as variáveis novas, tudo funciona como antes; com elas, fala TLS. Nenhum serviço recusa iniciar ainda |
| 4 | 11b: Kafka e telemetria | `kumi-helm`, `kumi-gitops` | 3 | Um teste como o `network-test.sh` prova: sem senha, recusado; cada usuário abre só o que a tabela diz; Collector sem token recusa; a porta administrativa recusa sem senha; três brokers conversam por mTLS |
| 5 | 29: TLS entre serviços | `kumi-helm`, `kumi-gitops` | 11b | Login, lançamento, webhook e trilha funcionam; captura de tráfego sem texto legível; certificado renovado em uso sem reiniciar; troca de CA ensaiada sem erro. A recusa de iniciar liga aqui, para tudo: uma chave só. Antes, o próprio broker e o próprio Postgres já recusam |
| À parte | 28b: e-mail | `kagi` | A entrega 6 sair do Kagi | Servidor sem STARTTLS: erro claro e nada enviado |
| À parte | 28c: conferência do disco | `kumi-gitops` | Nada | O script reprova um volume sem cifra. Exige uma conta de nuvem para testar |

A 28a não toca em Go, então começa já. As linhas de `flows` não mudam em nenhuma.

## O que muda nos outros ADRs

- **`08`:** a autenticação do Kafka que ele adiou passa a ser esta.
- **`35`:** entram a CA, as senhas do Kafka e os tokens do Collector.
- **`36`:** `sslmode=require` vira `verify-full`, e o servidor recusa conexão sem TLS.
- **`37`:** o Collector passa a exigir TLS e token.
- **`46`:** a malha volta por identidade de pod, não por cifra. A pendência "mensageria autenticada" aponta para cá.

## O que dá para rever

**Recusar a instalação de um cliente sem disco cifrado**, sem exceção, porque ligar depois exige migrar o banco. O dono pode mudar isso até o primeiro cliente.

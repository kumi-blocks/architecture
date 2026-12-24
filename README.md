# Kumi: arquitetura

Decisões de arquitetura da Kumi depois do reset. Cada arquivo em `adr/` é um ADR, em português.

| ADR | Tema |
|---|---|
| [00](adr/00-contexto.md) | Contexto comum e requisitos |
| [01](adr/01-borda.md) | Borda em cada cenário |
| [02](adr/02-validacao-unica.md) | Dono de cada validação |
| [03](adr/03-seguranca-do-token.md) | Modelo de ameaças do token |
| [04](adr/04-planos-cotas-licenca.md) | Planos, cotas, rate limit e licença |
| [05](adr/05-decisoes-aprovadas.md) | Decisões aprovadas de borda e acesso |
| [06](adr/06-kagi-e-o-fork.md) | Kagi como fork do Casdoor |
| [07](adr/07-dados-isolamento-por-tenant.md) | Isolamento dos dados por tenant (RLS) |
| [08](adr/08-eventos-e-streaming.md) | Eventos e streaming |
| [09](adr/09-plano-de-controle.md) | Plano de controle (Kanri) |
| [10](adr/10-documentacao-de-api.md) | Documentação de API |
| [11](adr/11-indices-em-tabelas-particionadas-do-kura.md) | Índices nas tabelas particionadas do Kura |
| [12](adr/12-nagare-piloto-api-gerada-rate-limit-licenca.md) | Nagare: piloto da API gerada, rate limit e licença |
| [13](adr/13-kanri-e-registro-de-tenants.md) | Kanri e o registro de tenants nos produtos |
| [14](adr/14-kagi-v1-completa-e-binario-enxuto.md) | Kagi: `/v1` completa e binário enxuto |
| [15](adr/15-kumi-events-implementacao-do-08.md) | Implementação do 08 na `kumi-events` |
| [16](adr/16-seguranca-do-token-rotacao-audiencia-dpop-mfa.md) | Rotação, audiência por recurso, DPoP e MFA nos escopos de dinheiro |
| [18](adr/18-nagare-leitura-por-cursor-recuperacao-e-reentrega.md) | Nagare: leitura por cursor, recuperação, reentrega e desligamento automático |
| [19](adr/19-kagi-paginas-de-login-sem-o-casdoor.md) | Kagi: páginas de login da Kumi, sem nada do Casdoor (substituída pela 30, menos o `built-in` fechado e o Swagger) |
| [20](adr/20-kura-api-gerada-rate-limit-licenca.md) | Kura: API gerada do código, rate limit e licença |
| [21](adr/21-fim-do-hashira-tenants-pelo-kanri-e-rls-nos-produtos.md) | Fim do Hashira: tenants pelo Kanri e RLS nos produtos |
| [22](adr/22-chave-da-licenca-e-pacote-do-byoc.md) | Chave de assinatura da licença e pacote do BYOC |
| [23](adr/23-kiroku-trilha-de-auditoria-do-cliente.md) | Kiroku, a trilha de auditoria do cliente |
| [24](adr/24-mado-console-web.md) | Mado, o console web |
| [25](adr/25-correcoes-do-kiroku-revogacao-ator-de-app-produto-contratado.md) | Correções achadas no Kiroku: revogação, ator de app, produto contratado e rota |
| [26](adr/26-profiles-do-tenant-e-profiles-da-plataforma.md) | Profiles do tenant no Kagi e profiles só da plataforma |
| [27](adr/27-quem-e-a-pessoa-no-token-e-na-trilha.md) | Quem é a pessoa, no token e na trilha de auditoria |
| [28](adr/28-como-a-pessoa-chega-ao-login-do-tenant.md) | Como a pessoa chega ao login do seu tenant (substituída pela 30) |
| [29](adr/29-onboarding-das-pessoas-de-um-cliente.md) | Onboarding das pessoas de um cliente |
| [30](adr/30-login-no-console-pela-api-do-kagi.md) | Login no console pela API do Kagi |
| [31](adr/31-kagi-construido-sobre-o-casdoor.md) | O Kagi construído sobre o Casdoor |
| [32](adr/32-escopos-perfis-e-areas-do-console.md) | Escopos, profiles e áreas do console |
| [33](adr/33-kumi-storage-object-storage-unificado.md) | `kumi-storage`: object storage unificado, e o arquivo do Kiroku e o logo no console |
| [34](adr/34-login-no-console-pelo-sso-do-tenant.md) | Login no console pelo SSO do tenant, fase C da 30 |
| [35](adr/35-segredos-do-ambiente.md) | Segredos do ambiente: gerados no cluster no dev, da nuvem do cliente no BYOC |
| [36](adr/36-postgres-do-ambiente.md) | Postgres do ambiente: CloudNativePG no dev, gerenciado no BYOC, um Job para roles e bancos |
| [37](adr/37-observabilidade-do-ambiente.md) | Observabilidade do ambiente: OTLP para um Collector, LGTM num pod no dev |
| [38](adr/38-documentacao-publicada-a-partir-da-develop.md) | Documentação publicada a partir da develop: um PR por serviço no `kumi-api-docs`, só quando o contrato muda |
| [39](adr/39-licenca-emitida-e-guardada-pelo-kanri.md) | Licença emitida, renovada e guardada pelo Kanri; o formato continua JWS ES256 |
| [40](adr/40-mfa-recente-imposta-pela-api.md) | MFA recente em contrato, planos e licenças, imposta pela API |
| [41](adr/41-nagare-e-kiroku-sao-extensoes.md) | Nagare e Kiroku são extensões que o cliente liga e desliga |
| [42](adr/42-padrao-unico-de-acesso.md) | Um padrão único de acesso: cada escopo diz quem pode chamar e sobre o tenant de quem |
| [43](adr/43-mamori-controle-de-transacoes.md) | Mamori, controle de transações: regras, limites com reserva por HTTP e revisão com o dinheiro reservado |
| [44](adr/44-remocao-dos-dados-de-um-tenant-encerrado.md) | Remoção dos dados de um tenant encerrado: o Kanri ordena, cada serviço simula, apaga e confirma, e duas pessoas aprovam |
| [45](adr/45-backup-e-restauracao-do-postgres.md) | Backup e restauração do Postgres: cópias travadas por 30 dias, perda de até 5 minutos, retorno em até 1 hora, e o que fazer com os eventos |
| [46](adr/46-politica-de-rede.md) | Política de rede: tudo negado, uma lista só de quem fala com quem e um teste que prova que ela vale |
| [47](adr/47-cifra-em-transito-e-disco.md) | Cifra em trânsito e no disco: TLS em cada serviço, sem malha, Kafka com senha e permissão por serviço, e disco cifrado conferido na instalação |
| [48](adr/48-cifra-de-cpf-e-cnpj.md) | CPF e CNPJ cifrados no Kura, com índice cego para achar e não repetir (proposto) |

Os ADRs anteriores ao reset ficam como histórico no workspace antigo e não valem mais onde estes os contrariam.

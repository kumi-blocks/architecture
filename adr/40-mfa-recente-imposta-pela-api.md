# 40: MFA recente em contrato, planos e licenças, imposta pela API

- **Status:** Aceito em 2026-12-22 (KUM-136)
- **Data:** 2026-12-22
- **Base:** ADR 16 (amr e DPoP; item 5 do "para depois"), 26, 32 (marcas dos escopos e MFA opcional), 09 seção 6, [RFC 9470](https://www.rfc-editor.org/rfc/rfc9470)
- **Ajusta:** `16` (o `auth_time` sai do "para depois"), `32` (a marca `step_up` passa a valer na API; nova marca `fresh_mfa`), `09` seção 6 (app não escreve contrato nem plano), `13` (`KANRI-0003` sai)

## Contexto

O pedido: mudar um contrato ou um plano também deve pedir o segundo fator. Verificado no código:

- **Só marcar o escopo com `step_up` não pediria nada.** O Mado pergunta "esta sessão entrou com MFA?" (`call_product.go`), a sessão dura até 8 h, e o tenant da plataforma não pode desligar o MFA (`kagi/kagi/identity/command/settings.go`). Todo operador já passa.
- **A API ignora a marca.** A `kumi-auth` só exige MFA nos escopos de dinheiro. No Kanri, só suspender, reativar, pedir e aprovar fechamento conferem (`requireMFA`). Criar tenant, mudar contrato e escrever plano não conferem nada: um token válido fora do console passa.
- O mesmo vale para `kura:limits:write`, `kura:fees:write`, `kiroku:exports:write` e `kiroku:settings:write`: a marca só existe no console. No Kagi, `users:write`, `users:mfa`, `apps:write` e `keys:write` são marcados, e os comandos não conferem.
- O token não diz **quando** foi o segundo fator. O Kagi põe `auth_time` na emissão do login e o **perde no refresh** (`token_oauth_util.go:601`). Como o Mado obtém os tokens de produto por refresh, o claim nunca chega a um produto.

## Opções

| Opção | Veredito |
|---|---|
| Só marcar `step_up` | Não pede nada a um operador |
| Impor no Mado | Um `curl` com o token passa |
| Conferir em cada comando | Foi assim que as rotas ficaram para trás |
| **Marca no contrato, imposta pela `kumi-auth`** | **Escolhida.** Uma regra só, no lugar que já autoriza a rota |
| MFA recente em todo `step_up` | Vários logins por dia no trabalho comum |
| Rota no Kagi que confirma só o código, sem novo login | Melhor uso, mas é superfície nova de autenticação. Fica para depois, se o novo login incomodar |

## Decisão

**Duas marcas**, lidas do `x-kumi-scopes` do contrato por `NewRoutePolicyFromOpenAPI` e impostas em `Authorize`:

| Marca | Pessoa | Token de app | Tenant com MFA opcional |
|---|---|---|---|
| `step_up` | `amr` com `mfa` | passa | dispensada |
| `fresh_mfa` (nova) | `amr` com `mfa` **e** `auth_time` de até 10 min | recusado (403) | **não dispensa** |

- Falha de pessoa: `401` com `insufficient_user_authentication` e `max_age=600`. Sem `auth_time`, não é recente. A folga de relógio da `kumi-auth` (30 s) vale também aqui.
- App recusado: `403` `KUMI-0004`, sem desafio, porque um novo login não resolve.
- Uma marca desconhecida no contrato impede o serviço de subir: um erro de digitação não abre o escopo.
- **Kagi:** o refresh copia o `auth_time` **original**, como já copia o `amr`; nunca o renova. No login do console, o código sai depois do segundo fator, então o `auth_time` é o momento dele.
- **MFA opcional não dispensa `fresh_mfa`.** Hoje, com o MFA desligado no tenant, o login termina no primeiro fator, e com SSO o provedor pode responder sozinho com a sessão que já tem: um "login recente" não provaria nada. O login pedido pelo desafio passa a exigir o segundo fator (e a cadastrá-lo, se faltar) mesmo nesse tenant. O acesso de emergência do ADR 34 já funciona assim (`moveToSecondFactor`).
- **Mado:** já converte esse 401 em novo login. Passa a respeitá-lo também com MFA opcional quando vier `max_age`, a avisar antes de enviar, e a guardar o formulário para a volta. Não decide mais sozinho.
- O `requireMFA` do Kanri sai. `checkStepUp` do Kagi fica e passa a ser chamado nos quatro escopos que faltam, porque o Kagi monta a política de rotas sem o contrato (`router.go`). A resposta dele continua `403` `KAGI-0012`.

| Escopo | Marca |
|---|---|
| `kanri:tenants:write` (criar tenant, mudar contrato), `kanri:plans:write` | `fresh_mfa` |
| `kanri:tenants:lifecycle` | `fresh_mfa` (hoje: MFA do login) |
| `kanri:licenses:issue`, `kanri:extensions:write` (novos) | `fresh_mfa` |
| `kanri:registry:write` (republica o mesmo estado) e leituras | nenhuma |
| Os quatro do Kura e do Kiroku e os quatro do Kagi | `step_up`, agora de verdade |
| Dinheiro | não muda: DPoP e MFA do login |

**Tokens de app.** Não têm segundo fator a mostrar. Deixam de criar tenant e de escrever contrato e plano, o que muda o ADR 09 seção 6. Não achei script no workspace que faça isso.

**Teste de conformidade por produto:** toda rota com marca responde o desafio (no Kagi, `KAGI-0012`). Uma marca que a API ignora não passa no CI.

## Consequências

- São dez minutos de janela, não um código por alteração. Uma sessão recém-aberta muda vários planos sem novo pedido.
- Quebra: `KANRI-0003` (403) vira 401 com desafio, e o código não é reaproveitado; apps perdem as rotas acima.
- **Ordem obrigatória:** Kagi (guardar `auth_time` e aceitar `fresh_mfa` no catálogo), depois Mado (respeitar `max_age`), depois as marcas no Kanri, e por fim o catálogo do Kagi gerado de novo. Ao contrário, todo operador fica de fora, ou a geração do catálogo recusa a marca.
- Com SSO, o provedor pode reaproveitar a sessão dele; o fator recente é sempre o TOTP do Kagi.

## Como verificar

- Token com `auth_time` de 11 min: 401 com `max_age=600`; de 9 min: passa.
- Dois refreshes seguidos mantêm o mesmo `auth_time`.
- Token de app em `PUT` de contrato: 403.
- Num tenant com MFA opcional e SSO, desligar o Kiroku pede o TOTP.
- No console, mudar contrato com sessão de 1 h leva ao login e volta com o formulário preenchido.

## Decisões do dono (2026-12-22)

1. Janela de **10 minutos**.
2. **Nenhuma** automação escreve planos ou contratos.

# Decisões aprovadas: borda e controle de acesso

Aprovadas em bloco pelo usuário em 2026-12-17. Os ADRs `01` a `04` passam a Aceito, com estas escolhas:

1. **Torii descontinuado.** A borda só faz transporte (TLS, roteamento por prefixo, normalização do caminho, proteção por IP e conexões) e nunca abre o token. SaaS: Envoy Gateway configurado pela Gateway API. BYOC com 2+ produtos: o gateway do cliente, e o nosso pacote sobe um só se ele não tiver. BYOC só com o Ledger: nenhum gateway nosso.
2. **Emissor no BYOC só com o Ledger:** o Kagi e o Casdoor vão junto, com o IdP do cliente federado por dentro. O produto aceita um formato de token só, e o perfil `external` sai da `kumi-auth`.
3. **Prefixo:** cada produto serve sob o próprio prefixo (`/kura/v1/...`, com escopos `kura:*`) em todo cenário, e a borda não corta nada.
4. **Cota:** nos planos pagos, a cota estoura e o excedente é cobrado (`soft`). Trial e gratuito têm corte duro (`hard`), por evento, em segundos.
5. **Rate limit:** no produto, depois de verificar o token. Exato com Valkey no SaaS, em memória no BYOC.
6. **Licença** em todo cenário, inclusive no SaaS: arquivo assinado verificado offline, na partida e a cada hora. Licença vencida bloqueia operações administrativas e upgrades, nunca o caminho do dinheiro.
7. **Usuário federado:** os escopos que movem dinheiro exigem MFA comprovado (`acr`/`amr`). **Ajustado pelo `32` (mudança de 2026-12-18):** o `tenant-admin` pode desligar o segundo fator das pessoas do tenant, e então o dinheiro passa sem ele. O DPoP continua sempre obrigatório.
8. **Console:** BFF, e o token nunca fica no navegador.
9. **Chave de assinatura no SaaS:** uma só, num KMS que não deixa exportar. Chave por tenant fica para depois.
10. **Suspensão:** também desativa a organização no Casdoor, só como efeito na identidade (impede tokens novos). Quem recusa as requisições é o produto, pelo registro do tenant.

Ficam abertas as questões comerciais (unidade cobrável do Kura, preço do BYOC fixo ou por volume), que não bloqueiam a arquitetura.

## Correções de código que saíram do modelo de ameaças (`03`)
- O verificador da `kumi-auth` deve conferir `typ`, e o id token não pode sair assinado com a mesma chave do access token.
- O `tid` deve ser amarrado à organização dona da aplicação (`kumi/claims.go`).
- Desligar no fork do Casdoor os grants que a Kumi não usa (`token-exchange`, `jwt-bearer`, `device_code`, registro dinâmico de cliente).
- O verificador deve aceitar só ES256 (hoje aceita EdDSA).
- O watcher de revogação e o registro do tenant devem segurar a prontidão da réplica.

## ADRs antigos a revisar
ADR-0014 (rate limit no Torii), ADR-0027 (seções 1, 2, 4, 5 e 11.6; licença e Valkey), ADR-0030 (o `api` em passthrough), ADR-0034 (superado sem ser implementado).

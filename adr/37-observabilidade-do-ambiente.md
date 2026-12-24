# 37: Observabilidade de um ambiente da Kumi: OTLP para um Collector, e o LGTM num pod só no dev

- **Status:** Aceito em 2026-12-24 (proposto em 2026-12-18, KUM-129, fase 3) e implementado no Collector e no chart `kumi-lgtm`. Pendente: painéis e alertas da Kumi, a autenticação da telemetria (decidida pelo `47`: TLS e um token por serviço) e as perguntas do fim
- **Data:** 2026-12-18
- **Base:** ADR 00 (só self-hosted), 23 (trilha de acesso do Kiroku pelo Collector), 09 seção 5 (BYOC); a lib `kumi-observability`; `kiroku/deploy/otel-collector/access-pipeline.yaml`; o stack local em `.run/stack`
- **Substitui:** o Prometheus, o Loki e o Tempo separados que o `kumi-gitops` antigo previa e nunca subiu

## Contexto

### O que os serviços emitem

- Os sete serviços mandam **traces, métricas e logs por OTLP/HTTP** para `OTEL_EXPORTER_OTLP_ENDPOINT`. Nenhum expõe `/metrics` para raspagem.
- O Kiroku lê o tópico `kumi.access.v1`, que **só o Collector escreve**: os registros de log com `kumi.audit=access` saem por um pipeline à parte, com `acks=all` e fila sem limite de tempo (ADR 23). Sem o Collector, o Kiroku não recebe a trilha de acesso.

### Forças

- **Mínimo:** o dev e o teste local rodam num nó pequeno; o dono quer ver métricas, logs e traces, não operar um stack.
- **BYOC:** o cliente quase sempre tem o próprio Datadog, Grafana Cloud, Elastic ou um LGTM dele; o que a Kumi entrega tem que se ligar nisso sem mudar código.
- **Nada manual:** datasources e painéis provisionados.

## Opções

| Opção | Memória | Peças | Persistência | Veredito |
|---|---|---|---|---|
| kube-prometheus-stack, Loki, Tempo e Grafana, cada um no seu chart | 2 a 3 GiB | cinco charts, raspagem por ServiceMonitor que os serviços nem expõem | sim | rejeitada para o dev: o peso não paga nada que o dono use |
| SigNoz ou Uptrace | 2 GiB ou mais (ClickHouse) | um produto a mais | sim | rejeitada: outro banco para operar |
| **OpenTelemetry Collector e `grafana/otel-lgtm`** | cerca de 1 GiB (o LGTM) e 64 MiB (o Collector) | dois | não, por padrão (liga um PVC nos values) | **escolhida para o dev** |
| Só o Collector, exportando para o destino do cliente | 64 MiB | um | do cliente | **escolhida para o BYOC** |

## Decisão

1. **Os serviços só conhecem o Collector.** `global.otel.endpoint` aponta para `otel-collector.kumi-observability:4318` em todo chart. Trocar o destino é mudar a config do Collector, nunca os serviços.
2. **O Collector é o chart oficial (`opentelemetry-collector`, imagem contrib)** com dois grupos de pipeline: traces, métricas e logs para o destino de observabilidade; e o `logs/kumi-access`, que filtra `kumi.audit=access` e escreve em `kumi.access.v1` no Redpanda. O segundo é **obrigatório em todo ambiente** que tenha o Kiroku, inclusive no BYOC.
3. **No dev, o destino é o chart `kumi-lgtm`:** um Deployment do `grafana/otel-lgtm` (Grafana, Prometheus, Loki, Tempo e Pyroscope num container, datasources prontos), sem Ingress; acesso por `kubectl port-forward`. Sem persistência por padrão: o dev é recriável.
4. **No BYOC, o `kumi-lgtm` fica desligado** e o exportador do Collector aponta para o destino do cliente (OTLP, Datadog, etc.).

## Ataque à escolha

1. **"O `otel-lgtm` é para desenvolvimento, não produção."** É exatamente o uso: o dev. Produção é do cliente.
2. **"Sem persistência, um restart perde a história."** No dev isso é aceito; `persistence.enabled: true` liga um PVC se o dono quiser.
3. **"O Collector vira ponto único."** Ele já era, pela ADR 23, para a trilha de acesso. Com a fila habilitada e `acks=all`, uma queda do Redpanda segura os registros na memória; uma queda do Collector perde o que estava em voo, o mesmo risco aceito na ADR 23.

## Consequências

- O `kumi-gitops` tem dois apps de observabilidade (`otel-collector`, `kumi-lgtm`), no namespace `kumi-observability`.
- Painéis da Kumi, quando existirem, entram no `kumi-lgtm` como ConfigMap provisionado.
- O Kanri, o Kura, o Nagare e o Kiroku não precisam de mudança.

## Perguntas abertas (só o dono decide)

1. **Grafana do dev exposto pelo gateway** (`grafana.<domínio>`, com login) ou só por `port-forward` (recomendado agora, sem TLS no dev).
2. **Retenção no dev:** sem disco (recomendado) ou um PVC de alguns GiB.

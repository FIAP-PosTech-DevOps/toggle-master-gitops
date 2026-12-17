# Observabilidade (Fase 4)

Stack de monitoramento do ToggleMaster, gerenciada pelo ArgoCD como o resto do cluster.

```
serviços --OTLP--> otel-gateway --traces------------> New Relic (APM, Service Map)
                       |  \------spanmetrics-------> Prometheus --> Grafana (dashboard, alertas)
                       |--métricas----------------> Prometheus + New Relic
otel-agent --logs-->   |--logs--------------------> Loki ------> Grafana
(DaemonSet)            \--logs--------------------> New Relic (logs ligados ao trace)

Grafana --alerta critical--> PagerDuty + Slack
        --self_healing-----> GitHub repository_dispatch --> self-healing.yml --> kubectl rollout restart
```

Guia completo (contas, ordem de deploy, roteiro do vídeo, justificativas): `toggle-master-infra/docs/fase4-observabilidade.md`.
O que fazer quando um alerta dispara: [RUNBOOK.md](RUNBOOK.md).

## Estrutura

```
observability/
├── values/                         values dos charts Helm (iguais nos 3 ambientes)
│   ├── kube-prometheus-stack.yaml  Prometheus, Grafana, kube-state-metrics, node-exporter
│   ├── loki.yaml                   Loki monolítico com PVC
│   ├── otel-gateway.yaml           OTel Collector central: pipelines e roteamento
│   ├── otel-agent.yaml             OTel Collector por nó: logs dos contêineres
│   └── <ambiente>/                 o que muda por ambiente (nome do ambiente, retenção)
├── config/                         Kustomize (Application observability-config)
│   ├── externalsecrets.yaml        chaves do New Relic, PagerDuty, Slack, GitHub e admin do Grafana
│   ├── dashboards/                 dashboard "ToggleMaster — Saúde do Ecossistema"
│   └── alerting/                   regras, contact points, políticas e templates do Grafana
└── RUNBOOK.md
```

As Applications ficam em `clusters/<ambiente>/observability.yaml`, num AppProject próprio (`observability`): a stack precisa de recursos de cluster (CRDs, ClusterRoles, DaemonSet com hostPath) que o projeto dos serviços não permite.

| Application | Chart | Versão |
|---|---|---|
| `observability-config` | (Kustomize, `observability/config`) | — |
| `kube-prometheus-stack` | prometheus-community/kube-prometheus-stack | 96.4.0 |
| `loki` | grafana/loki | 6.55.0 |
| `otel-gateway` | open-telemetry/opentelemetry-collector | 0.185.0 |
| `otel-agent` | open-telemetry/opentelemetry-collector | 0.185.0 |

## Acesso

```bash
kubectl -n observability port-forward svc/grafana 3000:80
kubectl -n observability get secret grafana-admin -o jsonpath='{.data.admin-password}' | base64 -d; echo
# http://localhost:3000  usuário: admin
```

Grafana não tem disco (PVC): dashboards, datasources e alertas vêm deste repositório. Mudança feita na interface some no próximo restart. Para mudar, edite aqui e faça o PR.

## Convenções

- **Métricas de aplicação** vêm do connector `spanmetrics`: `traces_span_metrics_calls_total` e `traces_span_metrics_duration_milliseconds_bucket`, com os rótulos `service_name`, `span_kind`, `status_code`, `http_route`, `http_request_method`, `http_response_status_code` e `deployment_environment_name`.
- **Logs** no Loki têm os labels `k8s_namespace_name`, `k8s_pod_name`, `k8s_container_name` e `service_name`. Linhas de requisição trazem `trace_id=<32 hex>`.
- **Alertas**: `severity=critical` vai para PagerDuty + Slack; `warning` só para o Slack; `self_healing=enabled` dispara a remediação automática (rótulos `namespace`, `deployment` e `remediation` dizem o que reiniciar).
- **Segredos** nunca no Git: OpenBao → External Secrets. Valores gravados por `toggle-master-infra/scripts/openbao-bootstrap.sh`.

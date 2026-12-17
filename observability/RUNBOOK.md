# Runbook — alertas do ToggleMaster

Cada alerta do Grafana aponta para uma seção deste arquivo (`runbook_url`).
Regras em [`config/alerting/rules.yaml`](config/alerting/rules.yaml).

Acesso rápido:

```bash
kubectl -n observability port-forward svc/grafana 3000:80        # Grafana
kubectl -n observability port-forward svc/kps-prometheus 9090    # Prometheus
```

New Relic: *APM & Services* → serviço → *Distributed tracing* (filtre por `error = true`).

---

## auth-service-5xx

**Regra:** mais de 5% das requisições ao auth-service com 5xx no último minuto (`for: 1m`).
**Severidade:** critical (PagerDuty + Slack). **Self-healing: sim** (`rollout restart`).

**Impacto:** flag-service e targeting-service validam toda chave no auth-service. Com o auth falhando, eles respondem 401 e o `/evaluate` responde 502. Os clientes deixam de receber flags.

**O que já aconteceu sozinho:** o workflow `self-healing` (toggle-master-infra → Actions) reiniciou o Deployment. Confira o run: o resumo diz se reiniciou, se pulou por cooldown ou se o rollout falhou.

**Se o alerta continua disparando depois do restart:**
1. O restart não resolve a causa. O cooldown de 10 min impede um segundo restart automático: agora é com o plantão.
2. Logs do auth no Grafana (Explore → Loki): `{k8s_namespace_name="auth-service"} |~ "(?i)erro|falha"`.
3. Banco: os spans `postgresql` do auth no New Relic mostram erro de conexão ou lentidão? Veja o RDS no console da AWS.
4. Falha injetada? `./scripts/demo-fase4.sh <ambiente> chaos status` (toggle-master-infra). Se `true`, desligue com `chaos off`.
5. Deploy recente? `kubectl -n auth-service rollout history deployment/auth-service`. Rollback = `git revert` do commit de deploy no repositório GitOps.

---

## evaluation-service-5xx

**Regra:** mais de 5% de 5xx no `/evaluate` por 2 min. **Severidade:** critical. **Self-healing: não.**

Por que não reinicia: o evaluation-service quase sempre é a vítima. Ele responde 502 quando flag-service ou targeting-service falham, e reiniciá-lo não muda nada (nem reduz o problema que o HPA tentou compensar no incidente que motivou esta fase).

**Diagnóstico pelo trace (2 min):**
1. New Relic → evaluation-service → *Distributed tracing* → um trace com erro.
2. Desça na cascata até o span vermelho **mais profundo**: é a causa. Exemplos:
   - `GET /validate` do auth-service com 500 → ver [auth-service-5xx](#auth-service-5xx);
   - `GET /flags/{name}` com 401 → chave de serviço inválida (SERVICE_API_KEY no OpenBao × hash no banco do auth);
   - span do Redis com erro → ElastiCache;
   - span do flag-service com erro de `postgresql` → RDS do flag-service.
3. Copie o `trace_id` e veja os logs do mesmo request em todos os serviços: Loki `{service_name=~".+"} |= "<trace_id>"`.

---

## evaluation-service-latencia

**Regra:** p95 do `/evaluate` acima de 500 ms por 5 min. **Severidade:** warning (só Slack).

1. Dashboard → painel *Réplicas evaluation (HPA)*: subiu sem aumento de req/s? Os pods estão gastando CPU com algo que não é tráfego (o padrão do incidente do enunciado).
2. New Relic → traces lentos do evaluation → qual span domina a duração (Redis, flag-service, targeting-service)?
3. Cache: muitos `Cache MISS` nos logs (`{k8s_namespace_name="evaluation-service"} |= "Cache MISS"`) indicam Redis fora ou TTL expirando em massa.

---

## Demonstração controlada (vídeo)

```bash
cd toggle-master-infra
./scripts/demo-fase4.sh develop trafego 900      # terminal 1
./scripts/demo-fase4.sh develop acompanhar       # terminal 2
./scripts/demo-fase4.sh develop chaos on         # terminal 3
```

Sequência esperada: 5xx sobe no dashboard → regra *Firing* (~1–2 min) → incidente no PagerDuty e mensagem no Slack → run do `self-healing` no GitHub → pod novo no terminal 2 → 5xx volta a zero → alerta *Normal*. `chaos status` passa a `false`: o estado da falha morreu com o pod antigo.

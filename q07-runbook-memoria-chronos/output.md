# Output: Claude Opus 5.5

# Runbook: Chronos API, alto uso de memória

| Campo | Valor |
|---|---|
| **Alerta** | `[CRITICAL] High memory usage on Chronos API pods (>85% for 10min)` |
| **Severidade** | SEV-2 (escala para SEV-1 se houver erro para cliente, ver §4) |
| **Serviço** | chronos-api (EKS, ns `production`) |
| **Dono** | SRE (Lorraine Baines) · Escalação: `@chronos-core` |
| **Última revisão** | 2026-12-07 |
| **Meta de MTTR** | < 15 min |

## Árvore de decisão (resumo)

```
Alerta disparou
 ├─ 1. Triagem (≤5 min): houve deploy nas últimas 24h?
 │     ├─ SIM e memória subiu depois do deploy ──► 3B Rollback via Argo CD
 │     └─ NÃO ──► 2. Diagnóstico
 ├─ 2. Diagnóstico (≤5 min)
 │     ├─ 1–2 pods afetados ──► 3A Restart dos pods afetados
 │     ├─ Todos os pods subindo juntos ──► checar dependências (2.4)
 │     │     ├─ Ledger/SQS degradados ──► ESCALAR (§4)
 │     │     └─ Dependências OK ──► 3A + ESCALAR se voltar em < 30 min
 │     └─ OOMKilled em loop ──► ESCALAR imediatamente (§4)
 └─ 5. Encerrar quando os critérios de §5 forem atendidos
```

## 0. Preparação (uma vez por plantão)

```bash
export NS=production
export SEL=app=chronos-api
kubectl config current-context   # confirmar que é o cluster de PRODUÇÃO
```

Abra no Slack `#oncall-chronos` e poste: `:eyes: Assumindo alerta de memória do Chronos — <seu nome>`.

## 1. Triagem (alvo: 5 min)

**1.1. Confirmar o alerta e ver o escopo**

```bash
kubectl top pods -n $NS -l $SEL --sort-by=memory
kubectl get pods -n $NS -l $SEL -o wide
```

- **Resultado esperado:** lista de pods com memória. Identifique **quantos** estão acima de 85% do limit.
- **Se `kubectl top` falhar** (metrics-server), use o dashboard do Chronos no Grafana (painel "Memory by pod").

**1.2. Ver o limit configurado (para calcular %)**

```bash
kubectl get deploy chronos-api -n $NS \
  -o jsonpath='{.spec.template.spec.containers[0].resources}{"\n"}'
```

**1.3. Correlacionar com deploy recente**

```bash
argocd app history chronos-api | tail -5
kubectl rollout history deploy/chronos-api -n $NS | tail -5
```

- **Resultado esperado:** data e versão do último deploy.
- **Se houve deploy < 24h e a memória começou a subir depois dele → vá para 3B.** Senão, siga para 2.

## 2. Diagnóstico (alvo: 5 min)

**2.1. Restarts e OOMKilled**

```bash
kubectl get pods -n $NS -l $SEL \
  -o custom-columns=POD:.metadata.name,RESTARTS:.status.containerStatuses[0].restartCount,LAST:.status.containerStatuses[0].lastState.terminated.reason
```

- **Se aparecer `OOMKilled` em ≥ 2 pods na última hora → escalar já (§4)** e seguir mitigando.

**2.2. Padrão: um pod ou todos?**

Grafana → painel "Memory by pod", últimas 6h.

- **Um ou dois pods crescendo em rampa** → provável leak local → **3A**.
- **Todos subindo juntos** → carga ou dependência → **2.3 e 2.4**.

**2.3. Logs de erro do pod mais afetado**

```bash
POD=$(kubectl top pods -n $NS -l $SEL --sort-by=memory --no-headers | head -1 | awk '{print $1}')
kubectl logs -n $NS $POD --since=30m | grep -Ei 'error|timeout|pool|exhausted|retry' | tail -50
```

- **Atenção a:** `connection pool exhausted`, `timeout`, retries em massa. Indicam acúmulo de requests em memória.

**2.4. Saúde das dependências**

```bash
# Reactor: profundidade e idade da fila SQS
QURL=$(aws sqs get-queue-url --queue-name chronos-transactions --query QueueUrl --output text)
aws sqs get-queue-attributes --queue-url "$QURL" \
  --attribute-names ApproximateNumberOfMessages ApproximateNumberOfMessagesNotVisible

# Ledger: status da instância RDS
aws rds describe-db-instances --query "DBInstances[?contains(DBInstanceIdentifier,'ledger')].[DBInstanceIdentifier,DBInstanceStatus]" --output table
```

- **Resultado esperado:** fila estável (sem crescimento contínuo) e RDS `available`.
- **Se a fila cresce sem parar ou o RDS não está `available` → escalar (§4).** Reiniciar pods não resolve.

## 3. Mitigação

**3A. Restart controlado dos pods afetados** (leak local, dependências OK)

```bash
# Um pod por vez; aguarde o novo ficar Ready antes do próximo
kubectl delete pod -n $NS <POD_AFETADO>
kubectl wait -n $NS --for=condition=Ready pod -l $SEL --timeout=120s
kubectl top pods -n $NS -l $SEL --sort-by=memory
```

- Nunca derrube mais de 1 pod por vez (o mínimo do HPA é 4).
- **Se todos os pods estiverem afetados:** `kubectl rollout restart deploy/chronos-api -n $NS` e
  acompanhe com `kubectl rollout status deploy/chronos-api -n $NS`.
- **Resultado esperado:** memória dos novos pods < 60% em 5 min.

**3B. Rollback via Argo CD** (correlacionado a deploy)

```bash
argocd app history chronos-api                    # anote o ID da revisão anterior estável
argocd app rollback chronos-api <ID_ANTERIOR>
argocd app wait chronos-api --health --timeout 300
```

- O rollback desativa o auto-sync. Avise em `#oncall-chronos` e no PR da versão problemática.
- **Resultado esperado:** app `Healthy` e memória estável por 15 min.

## 4. Critérios de escalação para `@chronos-core`

Escalar **imediatamente** se **qualquer** um for verdadeiro:

| # | Critério |
|---|---|
| E1 | Taxa de erro 5xx do Chronos > 1% por mais de 5 min |
| E2 | `OOMKilled` em ≥ 2 pods na última hora |
| E3 | Fila SQS crescendo continuamente por > 10 min, ou RDS do Ledger fora de `available` |
| E4 | Memória volta a > 85% em < 30 min após a mitigação |
| E5 | 15 min desde o início do incidente sem mitigação efetiva |
| E6 | Rollback (3B) falhou ou o app não fica `Healthy` em 5 min |

Mensagem modelo:

```
@chronos-core Escalando alerta de memória do Chronos. Critério: E<n>.
Início: <hora UTC> | Pods afetados: <n>/<total> | Ações feitas: <3A/3B> | Dashboard: <link>
```

SLA de resposta: 15 min (horário comercial) e 30 min (fora). Sem resposta no SLA → ligar para o
on-call secundário da escala.

## 5. Critério de encerramento

Encerre **somente** quando **todos** forem verdadeiros:

- [ ] Memória de todos os pods < 75% do limit por **30 min consecutivos**
- [ ] Zero `OOMKilled` e zero restarts novos nesse período
- [ ] Erro 5xx no baseline (< 0,5%) e p99 de latência no baseline
- [ ] Alerta resolvido no Beacon

Poste em `#oncall-chronos`: causa provável, ação tomada, horário de início e fim.

## 6. Pós-incidente (para matar a recorrência)

- Registre no ticket: horário, pods afetados, ação (3A/3B), métricas antes e depois e versão em produção.
- Se foi **3A**, anexe um heap dump ou profile antes do restart na próxima ocorrência (pedir ao `@chronos-core` o procedimento).
- Com 4 ocorrências por semana, isto é um **problema**, não um incidente: abra item de causa raiz
  (leak? limit subdimensionado? pool de conexões?) com prazo definido.
- Avalie um alerta preditivo (tendência de memória) e o ajuste de `resources.limits` com base no p95 real.

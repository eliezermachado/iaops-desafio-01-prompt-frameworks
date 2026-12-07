# Output: Claude Opus 5.5

# Postmortem técnico preliminar: chronos-api, 2026-04-24

> ## Decisão recomendada
> **Rollback imediato para v2.47.0 (Opção A).** As evidências apontam para uma regressão de
> **gerenciamento de conexões introduzida na v2.48.0**, não para falta de capacidade. Escalar o
> RDS/pool (Opção B) **aumenta** a pressão sobre o Ledger, que já está a 240/250 conexões.
> Tempo estimado para efeito: 5–10 min.

## 1. Linha do tempo (UTC)

| Hora | Evento | Fonte |
|---|---|---|
| 04-23 18:42 | Deploy v2.48.0 (novo pool, psycopg 3.2.0, timeout 5s→2s, endpoint batch) | Argo CD |
| 04-24 13:30 | Baseline: p99 420 ms, 1.200 req/s, erro 0,2% | Beacon |
| 13:45 → 14:00 | Tráfego +48% (1.780 req/s); p99 dobra (780 ms); erro 0,8% | Beacon |
| 14:10 | **Ponto de inflexão:** p99 2.400 ms, erro 4,5% com só +18% de tráfego | Beacon |
| 14:19:48 | `connection pool exhausted (max=20, active=20, waiting=147)` | Log pod |
| 14:19:49 | Timeouts de 2.000 ms; falha em `POST /v2/transactions/batch` | Log pod |
| 14:19:51 | Circuit breaker do ledger-client **OPEN** (87% de falha) | Log pod |
| 14:19:52 | Falha de publish no Reactor → backlog na fila | Log pod |
| 14:20 | p99 8.100 ms, erro 11,7%; fila em 50.127 msgs (+800/min) | Beacon / SQS |

O deploy foi ~19h antes do incidente. A regressão ficou latente até o **pico de tráfego** expor o limite.

## 2. O que as contas mostram

- **12 pods × pool de 20 = 240 conexões = exatamente as 240/250 ativas no RDS.** O pool de cada pod
  está no teto e o RDS também. Não há folga em nenhum dos lados.
- **O HPA piorou o quadro:** cada pod novo acrescenta até 20 conexões. Escalar pods (já no máximo, 12)
  só redistribui a mesma escassez de conexões.
- **CPU 62% e memória 71%:** os pods não estão saturados de compute. Eles estão **esperando conexão**
  (waiting=147 em um único pod).
- **Erro × tráfego:** de 14:00 a 14:20 o tráfego subiu +49% e a taxa de erro subiu **~15x**.
  Crescimento não linear é a assinatura de exaustão de recurso, não de carga proporcional.

## 3. Hipóteses

| # | Hipótese | A favor | Contra | Confiança |
|---|---|---|---|---|
| H1 | **Novo pool da v2.48.0 retém ou vaza conexões** (não devolve, ou não reusa) | Pool exausto com 20/20 ativos; `connection reset by peer`; mudança de biblioteca na v2.48.0 | Sem dado de conexões idle vs ativas por pod | **Alta** |
| H2 | **Timeout de 2s gera tempestade de retry**: queries que levavam 2–5s agora falham e são reenviadas, multiplicando a carga | `query timeout after 2000ms`; p99 já em 780 ms antes do colapso | Não temos a taxa de retries | **Alta** (agravante) |
| H3 | **Endpoint `/v2/transactions/batch` segura conexões por muito tempo** (lotes grandes) | É o handler que aparece falhando | Sem distribuição de tráfego por endpoint | Média |
| H4 | **psycopg 3.2.0** muda comportamento de conexão/prepared statements | Bump no mesmo deploy | Sem erro específico de driver no log | Baixa |
| H5 | **Falta pura de capacidade** no RDS | 240/250 conexões | CPU e memória folgadas nos pods; não temos CPU/IO do RDS; o colapso é não linear | Baixa |

**Dado faltante crítico:** CPU, IOPS e latência de query do RDS (CloudWatch/Performance Insights).
Se o RDS estiver com CPU > 90%, H5 ganha peso, mas ainda assim o rollback é a ação de menor risco.

## 4. Opções

| | A. Rollback v2.48.0 → v2.47.0 | B. Scaling emergencial (RDS + pool) |
|---|---|---|
| **Efeito esperado** | Volta pool, timeout (5s) e driver conhecidos; elimina H1–H4 de uma vez | Mais conexões disponíveis por pod e no RDS |
| **Tempo para efeito** | 5–10 min (Argo CD + rolling) | 15–30 min+ (mudança de `max_connections` pode exigir reboot ou failover do RDS) |
| **Risco** | Perde o endpoint `/v2/transactions/batch` (clientes que já o usam recebem 404) | Reboot do RDS **durante o pico**; mais conexões num banco já sob pressão |
| **Se a hipótese estiver errada** | Se for H5, a latência continua alta e partimos para B com uma variável a menos | Se for H1/H2, um pool maior só **adia** a exaustão e aumenta o raio de impacto no Ledger |
| **Reversível?** | Sim (re-sync para v2.48.0) | Parcialmente (failover/reboot já aconteceu) |

## 5. Ação imediata recomendada: rollback

```bash
argocd app history chronos-api                  # identificar a revisão da v2.47.0
argocd app rollback chronos-api <ID_v2.47.0>
argocd app wait chronos-api --health --timeout 600
kubectl rollout status deploy/chronos-api -n production
```

**Critérios de sucesso (em até 15 min após o rollout):**
- Taxa de erro < 1% e p99 < 1.000 ms
- Conexões ativas no RDS < 200/250
- Circuit breaker do ledger-client em CLOSED
- Fila `chronos-transactions` parando de crescer (derivada ≤ 0)

**Abortar e seguir para B** se, 10 min após o rollout completo, o erro continuar > 5% **e** o RDS
mostrar CPU/IO saturados (H5 confirmada).

## 6. Mitigações complementares e pós-incidente

**Durante o incidente**
- Comunicar aos consumidores do `/v2/transactions/batch` que o endpoint está indisponível temporariamente.
- **Reactor:** não aumentar consumidores enquanto o Ledger não estabilizar (evita outra onda de
  conexões). Depois, drenar o backlog de ~50k msgs com consumo controlado. Estimativa: 30–60 min.
- Confirmar que as mensagens com falha de publish (14:19:52) estão em retry ou DLQ, sem perda.

**Pós-incidente (action items)**
1. Reproduzir em staging com carga de pico: novo pool + timeout 2s + endpoint batch, isolando cada mudança.
2. Introduzir **RDS Proxy** (ou PgBouncer) para desacoplar o nº de pods do nº de conexões no banco.
3. Regra de capacidade: `HPA max × pool por pod ≤ 80% de max_connections`, validada no CI.
4. Separar mudanças de alto risco: driver, pool e timeout não devem ir no mesmo release que feature nova.
5. Canary com análise automática (Argo Rollouts) usando erro e saturação de pool como métricas de abort.
6. Alertas preditivos: `pool waiting > 0 por 2 min` e `conexões RDS > 80%`.

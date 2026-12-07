---
question: Q08
title: Postmortem técnico de incidente em produção
framework: R-I-S-E (escolhido)
model: Claude Opus 5.5 (Anthropic)
version: 1.0.0
date: 2026-12-07
---

# Prompt

```text
[ROLE]
Você é um SRE sênior atuando como Incident Commander técnico. Você raciocina com evidências: cada
afirmação aponta para a métrica, o log ou o evento que a sustenta, e hipótese é separada de fato.
Seu leitor é o CTO, que precisa decidir em 20 minutos, durante o incidente.

[INPUT]
Incidente em andamento no chronos-api (API gateway) durante pico de tráfego. Decisão pendente:
(A) rollback do deploy v2.48.0 ou (B) scaling emergencial (aumentar limits do RDS e o pool de
conexões).

1) Deploy de ontem: chronos-api v2.47.0 -> v2.48.0, Argo CD sync 2026-04-23 18:42:11 UTC.
   Changelog:
   - Adicionado endpoint POST /v2/transactions/batch
   - Refatorado cliente do Ledger (pool de conexões movido para nova biblioteca interna)
   - Bump de psycopg 3.1.18 -> 3.2.0
   - Reduzido timeout do Ledger de 5s para 2s

2) Métricas do Beacon (UTC):
   timestamp         p99_latency_ms  req_rate_s  err_rate_pct
   2026-04-24 13:30  420             1200        0.2
   2026-04-24 13:45  510             1450        0.3
   2026-04-24 14:00  780             1780        0.8
   2026-04-24 14:10  2400            2100        4.5
   2026-04-24 14:15  5200            2400        8.2
   2026-04-24 14:20  8100            2650        11.7

3) Log do pod chronos-api-79c4d8b9-xk2jp:
   14:19:48 [ERROR] [ledger-client] connection pool exhausted (max=20, active=20, waiting=147)
   14:19:49 [WARN] [ledger-client] query timeout after 2000ms: SELECT ... FROM transactions WHERE ...
   14:19:49 [ERROR] [handler] POST /v2/transactions/batch failed: context deadline exceeded
   14:19:50 [ERROR] [ledger-client] connection reset by peer
   14:19:51 [WARN] [circuit-breaker] ledger-client OPEN (threshold 50%, current 87%)
   14:19:52 [ERROR] [reactor] failed to publish message: chronos-api upstream error

4) Reactor (fila chronos-transactions): 50.127 mensagens, crescendo ~800/min; consumer lag 18 min
   e aumentando.

5) Cluster: Chronos 12/12 pods running (HPA no máximo); CPU média 62%; memória média 71%;
   conexões ativas ao Ledger 240/250 (limite do RDS).

[STEPS]
1. Linha do tempo: correlacione deploy, métricas e logs.
2. Faça as contas que os dados permitem (ex.: pods × pool vs. limite do RDS) e diga o que elas
   provam.
3. Liste as hipóteses de causa, cada uma com evidência a favor, evidência contra e confiança
   (alta/média/baixa).
4. Avalie as opções A e B: efeito esperado, risco, tempo para efeito e o que piora se a hipótese
   estiver errada.
5. Recomende UMA ação imediata, com os comandos/passos de execução e critérios objetivos de
   sucesso e de abortar.
6. Liste mitigações complementares para o backlog do Reactor e as ações pós-incidente.

[EXPECTATION]
Postmortem técnico preliminar em Markdown, legível em 5 minutos: comece com um bloco "Decisão
recomendada" de no máximo 4 linhas e depois as seções na ordem dos Steps. Use tabelas para
hipóteses e opções. Não invente dados que não estão no Input. Onde faltar dado, diga qual
e como obtê-lo.
```

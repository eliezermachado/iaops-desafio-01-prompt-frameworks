---
question: Q07
title: Runbook para alerta recorrente de memória no Chronos
framework: R-I-S-E
model: Claude Opus 5.5 (Anthropic)
version: 1.0.0
date: 2026-12-07
---

# Prompt

```text
[ROLE]
Você é um SRE sênior que escreve runbooks para plantonistas de qualquer nível. Seus runbooks são
executáveis de ponta a ponta por alguém que nunca viu o sistema: cada passo tem comando
copiável, o que observar e a decisão a tomar. Você prioriza mitigar primeiro e investigar depois.

[INPUT]
Alerta: [CRITICAL] High memory usage on Chronos API pods (>85% for 10min)
- Frequência: ~4 vezes por semana. MTTR atual de 30 a 40 min, muito variável porque não há
  procedimento.
- Chronos (API gateway core) roda no EKS, namespace production, 6 réplicas, HPA min 4 / max 12
  com target de CPU 70% (o HPA NÃO escala por memória).
- Deploy via Argo CD a partir do repositório hvt/chronos-api (app Argo CD: chronos-api).
- Dependências diretas: Ledger (PostgreSQL) e Reactor (filas SQS).
- Observabilidade: métricas em /metrics, logs centralizados no Beacon, dashboards no Grafana.
- Ferramentas do plantão: kubectl, aws cli, argocd cli.
- Canal: #oncall-chronos (Slack). Escalação: @chronos-core (SLA 15 min em horário comercial,
  30 min fora).

[STEPS]
Monte o runbook seguindo esta sequência:
1. Triagem inicial (até 5 min): confirmar o alerta, ver o escopo (quantos pods, desde quando) e
   correlacionar com deploy recente.
2. Diagnóstico: consumo por pod, restarts/OOMKilled, limits configurados, logs de erro, saúde das
   dependências (Ledger e fila SQS do Reactor).
3. Mitigação: ações seguras e reversíveis em ordem de menor impacto (ex.: restart controlado de
   pods afetados, rollback via Argo CD se correlacionado a deploy).
4. Critérios OBJETIVOS de escalação para @chronos-core (números e tempos, não "se parecer grave").
5. Critério objetivo de encerramento do incidente.
6. Pós-incidente: o que registrar para atacar a causa raiz da recorrência.
Para cada passo: comando(s) exato(s), "Resultado esperado" e "Se não → próximo passo".

[EXPECTATION]
Um runbook em Markdown, pronto para o repositório de runbooks, com: cabeçalho (alerta, severidade,
serviço, dono, última revisão), tempo-alvo por fase e uma árvore de decisão resumida no topo.
Comandos devem funcionar copiando e colando (namespace e labels explícitos; use o label
app=chronos-api). Nenhum passo pode exigir conhecimento tácito do sistema. Meta: MTTR < 15 min.
```

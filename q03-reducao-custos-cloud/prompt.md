---
question: Q03
title: Relatório de redução de custos cloud
framework: T-A-G
model: Claude Opus 5.5 (Anthropic)
version: 1.0.0
date: 2026-12-07
---

# Prompt

```text
[TASK]
Analise o breakdown de custos AWS do último mês (CSV abaixo) e produza um relatório executivo
de oportunidades de redução de custo para a CEO, que tem perfil de negócio e não técnico.

servico,categoria,custo_mensal_usd,uso_medio_pct,observacao
EC2 reservada,compute,4200,72,contrato de 1 ano
EC2 on-demand,compute,8200,45,workloads variaveis
EKS,compute,6700,58,3 clusters
RDS PostgreSQL,databases,8200,62,multi-AZ
ElastiCache Redis,databases,2100,40,cluster de producao
S3 Standard,storage,3100,,5 buckets principais
EBS gp3,storage,1600,68,volumes de producao
CloudWatch Logs,observability,2800,,retencao de 90 dias
CloudWatch Metrics,observability,900,,
Data Transfer Out,network,1900,,trafego entre regioes
NAT Gateway,network,1200,,3 gateways ativos
Lambda,compute,900,30,~12M invocacoes/mes

[ACTION]
1. Calcule o custo mensal total e o valor absoluto que corresponde a 15% dele. Mostre a conta.
2. Para cada linha, avalie se há oportunidade real considerando custo, uso médio e observação.
   Campos vazios de uso_medio_pct significam "dado não disponível": declare a premissa usada.
3. Para cada oportunidade, estime: economia mensal em USD (faixa conservadora), % da conta total,
   esforço de implementação (baixo, médio, alto) e riscos ou pré-requisitos.
4. Descarte explicitamente o que NÃO deve ser mexido e diga por quê (ex.: o que já está otimizado
   ou o que degradaria SLA).
5. Ordene por impacto e monte um plano em ondas (quick wins primeiro) mostrando o % acumulado
   após cada onda.
6. Não invente dados ausentes do CSV. Quando estimar, explicite a premissa.

[GOAL]
Atingir a meta da diretoria de 15% de redução no custo cloud até o fim do trimestre, SEM degradar
SLA. O relatório deve permitir que a CEO decida em uma reunião quais iniciativas aprovar. Termine
com uma frase objetiva dizendo se a meta é alcançável e com quais ondas.

Formato: Markdown, com resumo executivo (até 5 linhas) no topo, depois a tabela priorizada, depois
o plano em ondas, depois as premissas.
```

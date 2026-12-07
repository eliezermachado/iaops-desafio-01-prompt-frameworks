# Output: Claude Opus 5.5

## Resumo executivo

- **Conta mensal atual:** US$ 41.800. **Meta de 15%:** US$ 6.270/mês.
- Foram identificadas **US$ 9.300/mês (~22%)** em oportunidades, com estimativas conservadoras.
- **Os quick wins (onda 1) entregam ~12%** sem mudança de arquitetura.
- **A meta é atingida na onda 2 (~18%)**, com compromisso de Savings Plans em compute.
- Nenhuma iniciativa recomendada reduz redundância de produção (multi-AZ e HA mantidos).

**Conta:** 4.200 + 8.200 + 6.700 + 8.200 + 2.100 + 3.100 + 1.600 + 2.800 + 900 + 1.900 + 1.200 + 900
= **41.800**. 15% × 41.800 = **6.270**.

## Oportunidades priorizadas por impacto

| # | Serviço | Oportunidade | Economia/mês (USD) | % da conta | Esforço | Riscos / pré-requisitos |
|---|---|---|---:|---:|---|---|
| 1 | EC2 on-demand (8.200, 45%) | Rightsizing + Compute Savings Plan 1 ano sobre a baseline estável | ~2.460 | 5,9% | Médio | Compromisso de 1 ano; medir a baseline com Compute Optimizer antes |
| 2 | RDS PostgreSQL (8.200, 62%) | Reserved Instance 1 ano (mantendo multi-AZ) | ~2.050 | 4,9% | Baixo | Classe de instância estável por 12 meses; sem impacto em SLA |
| 3 | EKS (6.700, 58%) | Spot em node groups stateless + consolidação (Karpenter) + ajuste de requests | ~1.340 | 3,2% | Alto | Workloads precisam tolerar interrupção; PDBs obrigatórios |
| 4 | CloudWatch Logs (2.800) | Reduzir ingestão (log level, filtros), classe Infrequent Access para logs frios, retenção 30d + export S3 | ~840 | 2,0% | Baixo | Validar retenção exigida por compliance (Strickland) |
| 5 | S3 Standard (3.100) | Intelligent-Tiering / lifecycle para classes frias | ~775 | 1,9% | Baixo | Sem dado de padrão de acesso; começar pelos buckets de log e backup |
| 6 | ElastiCache Redis (2.100, 40%) | Downsize de nó + reserved nodes | ~735 | 1,8% | Médio | Testar hit rate e memória de pico antes do downsize |
| 7 | NAT Gateway (1.200, 3 GW) | VPC Gateway Endpoints (S3/DynamoDB) para reduzir data processing | ~300 | 0,7% | Baixo | Manter 3 NAT em prod (1 por AZ) por HA |
| 8 | Data Transfer Out (1.900) | Revisar tráfego entre regiões (réplicas, chamadas cross-region) | ~285 | 0,7% | Alto | Exige análise de arquitetura; risco em DR |
| 9 | CloudWatch Metrics (900) | Remover métricas custom sem uso / alta cardinalidade | ~180 | 0,4% | Baixo | Alinhar com dashboards e alertas do Beacon |
| 10 | Lambda (900, 30%) | Migrar para arm64 (Graviton) + tuning de memória | ~180 | 0,4% | Baixo | Validar dependências nativas em arm64 |
| 11 | EBS gp3 (1.600, 68%) | Remover volumes órfãos e snapshots antigos | ~160 | 0,4% | Baixo | Inventário antes de apagar |
| | | **Total identificado** | **~9.305** | **22,3%** | | |

### O que não mexer

- **EC2 reservada (4.200, 72%):** já está sob contrato de 1 ano e com bom uso. Não há ganho no curto prazo.
- **Multi-AZ do RDS:** remover reduziria custo, mas quebra a premissa de não degradar SLA.
- **NAT por AZ em produção:** consolidar gateways cria um ponto único de falha.

## Plano em ondas

| Onda | Prazo | Iniciativas | Economia/mês | % acumulado |
|---|---|---|---:|---:|
| 1 (quick wins) | Semanas 1–4 | #2 RDS RI, #4 Logs, #5 S3, #6 Redis, #9 Metrics, #11 EBS, #7 NAT endpoints | ~5.040 | **12,1%** |
| 2 | Semanas 4–8 | #1 EC2 rightsizing + Savings Plan, #10 Lambda arm64 | ~2.640 | **18,4%** ✅ |
| 3 | Trimestre seguinte | #3 EKS Spot/Karpenter, #8 Data Transfer | ~1.625 | 22,3% |

## Premissas

- Os percentuais de economia são faixas conservadoras de mercado (RI/SP de 1 ano sem upfront ≈ 25–30%)
  e precisam ser validados no Cost Explorer e no Compute Optimizer.
- Para linhas sem `uso_medio_pct`, a economia vem do padrão de uso típico do serviço, não de dado do CSV.
- O custo de CloudWatch Logs é dominado por ingestão, não por armazenamento: reduzir retenção sozinho
  gera pouco ganho.

**Conclusão:** a meta de 15% é **alcançável no trimestre com as ondas 1 e 2 (~18%)**, sem tocar em
redundância de produção. A onda 3 fica como margem de segurança.

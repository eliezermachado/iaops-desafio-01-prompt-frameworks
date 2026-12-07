# Output: Claude Opus 5.5

## 1. Query

```sql
-- Relatório mensal de transações completadas por categoria
-- Janela fixa: 2025-10-24 00:00 até 2026-04-24 23:59:59 (America/Sao_Paulo)
-- Data de referência: created_at

SELECT
    to_char(
        date_trunc('month', t.created_at AT TIME ZONE 'America/Sao_Paulo'),
        'YYYY-MM'
    )                                          AS mes,
    t.category                                 AS categoria,
    COUNT(*)                                   AS qtd_transacoes,
    ROUND(SUM(t.amount_cents) / 100.0, 2)      AS volume_total_brl
FROM transactions AS t
WHERE t.status = 'completed'
  -- Filtro sargable direto na coluna: usa idx_transactions_created_at.
  -- timestamp local AT TIME ZONE 'America/Sao_Paulo' => timestamptz no fuso correto
  AND t.created_at >= (TIMESTAMP '2025-10-24 00:00:00' AT TIME ZONE 'America/Sao_Paulo')
  AND t.created_at <  (TIMESTAMP '2026-04-25 00:00:00' AT TIME ZONE 'America/Sao_Paulo')
GROUP BY 1, 2
ORDER BY mes ASC, categoria ASC;
```

## 2. Premissas e pontos de atenção

- **Meses parciais:** `2025-10` (só a partir do dia 24) e `2026-04` (até o dia 24) têm menos dias
  que os demais. Na apresentação, eles não devem ser comparados diretamente com meses cheios.
  Alternativa: usar a janela `2025-11-01` a `2026-04-30` (6 meses fechados) se o objetivo for tendência.
- **Sinal dos valores:** `refund` e `credit_adjustment` entram com o sinal gravado em `amount_cents`.
  Se refunds forem gravados como positivos, o volume dessa categoria representa saídas, não receita.
- **Fuso horário:** o agrupamento mensal usa `America/Sao_Paulo`. Transações perto da meia-noite UTC
  do último dia do mês caem no mês local correto.
- **Sem JOIN:** `customers` não é necessário para as métricas pedidas. Segmentar por `segment` ou
  `country` exigiria o JOIN.

---
question: Q04
title: Relatório mensal de transações do Ledger
framework: T-A-G
model: Claude Opus 5.5 (Anthropic)
version: 1.0.0
date: 2026-12-07
---

# Prompt

```text
[TASK]
Escreva uma query SQL para PostgreSQL 14+ que gere o relatório mensal de transações do Ledger dos
últimos 6 meses, agrupado por mês e por categoria. Schema relevante:

CREATE TABLE transactions (
  id BIGSERIAL PRIMARY KEY,
  customer_id BIGINT NOT NULL REFERENCES customers(id),
  category VARCHAR(32) NOT NULL,
  amount_cents BIGINT NOT NULL,
  status VARCHAR(16) NOT NULL,
  payment_method VARCHAR(16),
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  completed_at TIMESTAMPTZ
);
CREATE INDEX idx_transactions_created_at ON transactions(created_at);
CREATE INDEX idx_transactions_status ON transactions(status);
CREATE INDEX idx_transactions_category ON transactions(category);

CREATE TABLE customers (
  id BIGSERIAL PRIMARY KEY,
  segment VARCHAR(16) NOT NULL,
  country CHAR(2) NOT NULL,
  signup_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

Categorias atuais: subscription, one_time, refund, credit_adjustment.

[ACTION]
1. Filtre apenas status = 'completed'.
2. Recorte: últimos 6 meses corridos a partir de 2026-04-24, ou seja, de 2025-10-24 00:00 até
   2026-04-24 23:59:59 inclusive, no fuso America/Sao_Paulo. Use a data fixa, NÃO use NOW()
   nem CURRENT_DATE (o relatório precisa ser reproduzível).
3. Use created_at como data de referência da transação.
4. Agrupe por mês no formato YYYY-MM (no fuso America/Sao_Paulo) e por categoria.
5. Métricas por linha: quantidade de transações e volume total em reais (amount_cents / 100) com
   2 casas decimais, mantendo o sinal original dos valores.
6. Ordene por mês crescente e depois por categoria crescente.
7. Escreva o filtro de data direto sobre a coluna (sargable), para o índice de created_at ser
   utilizável. Não faça JOIN com customers se ele não for necessário.

[GOAL]
A PM (Jennifer) vai colar o resultado direto em uma apresentação para a CEO sobre crescimento de
transações por categoria. Os nomes das colunas devem ser autoexplicativos em português, os números
devem ser exatos e a query deve rodar igual amanhã.

Entregue: (1) a query em bloco ```sql``` comentada; (2) até 4 bullets de premissas e pontos de
atenção para interpretar o resultado (ex.: meses parciais).
```

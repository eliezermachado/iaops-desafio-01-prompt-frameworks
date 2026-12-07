# Q04: Relatório mensal de transações do Ledger · T-A-G

- **Prompt:** [prompt.md](prompt.md)
- **Output:** [output.md](output.md) (Claude Opus 5.5)
- **Output comparativo:** _pendente: reexecutar em GPT/Gemini e salvar em `output-<modelo>.md`_

## Modelo

**Claude Opus 5.5 (Anthropic):** SQL com fuso horário e janela de data é onde modelos costumam errar
em silêncio (`NOW()`, `BETWEEN` com timestamp). Escolhi um modelo forte em semântica de PostgreSQL.

## Justificativa (T-A-G)

- **Task:** "query SQL para PostgreSQL 14+ (...) últimos 6 meses por mês e categoria", com o schema
  completo colado para o modelo não inventar colunas.
- **Action:** 7 regras objetivas que fecham as ambiguidades do enunciado: o que são "6 meses corridos"
  (datas exatas), fuso, coluna de referência (`created_at`), conversão de centavos, ordenação, filtro
  sargable e sem JOIN desnecessário.
- **Goal:** resultado que a PM cola direto na apresentação para a CEO, com colunas autoexplicativas,
  números exatos e reprodutibilidade (por isso a data fixa em vez de `NOW()`).

## Avaliação do output

- ✅ Filtro com limite superior exclusivo (`< 2026-04-25`): não perde transações do dia 24 depois das 00:00.
- ✅ Conversão de fuso aplicada **ao literal**, não à coluna. O índice continua utilizável.
- ✅ O modelo levantou o problema dos **meses parciais**, que o enunciado não menciona e que
  distorceria o gráfico da CEO.
- ⚠️ O que eu faria diferente: confirmar com o time de dados se o crescimento deve ser medido por
  `created_at` ou `completed_at`. Na v2 isso vira parâmetro explícito do prompt.

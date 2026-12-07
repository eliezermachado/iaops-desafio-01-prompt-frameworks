# Q03: Relatório de redução de custos cloud · T-A-G

- **Prompt:** [prompt.md](prompt.md)
- **Output:** [output.md](output.md) (Claude Opus 5.5)
- **Output comparativo:** _pendente: reexecutar em GPT/Gemini e salvar em `output-<modelo>.md`_

## Modelo

**Claude Opus 5.5 (Anthropic):** a tarefa mistura aritmética sobre o CSV com julgamento de FinOps.
Escolhi um modelo forte em raciocínio quantitativo e em declarar premissas.

## Justificativa (T-A-G)

- **Task:** "analisar o breakdown (...) e produzir um relatório executivo para a CEO". Define o
  insumo (CSV colado), o entregável e o público, que não é técnico.
- **Action:** 6 passos concretos: calcular total e 15%, avaliar linha a linha, estimar
  economia/%/esforço/risco, descartar o que não mexer, montar ondas e não inventar dados.
- **Goal:** meta de 15% **sem degradar SLA** e uma decisão em uma reunião. É o Goal que faz o modelo
  descartar a remoção do multi-AZ e terminar com o veredito.

## Avaliação do output

- ✅ A conta bate: total US$ 41.800, meta US$ 6.270. O plano em ondas mostra % acumulado.
- ✅ Incluiu a seção "O que não mexer", que só aparece por causa da restrição de SLA no Goal.
- ⚠️ A primeira versão do output trazia no resumo números de ondas (~11% / ~17%) diferentes dos
  da tabela (12,1% / 18,4%). Corrigi na revisão. Na v2 do prompt eu incluiria a regra "o resumo deve
  usar exatamente os números da tabela de ondas".
- ⚠️ As estimativas de economia são faixas de mercado, não dados do cliente. Vale comparar com o
  output do segundo provider para ver se ele "inventa" precisão.

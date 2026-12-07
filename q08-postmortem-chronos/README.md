# Q08: Postmortem técnico de incidente · Framework escolhido: R-I-S-E

- **Prompt:** [prompt.md](prompt.md)
- **Output:** [output.md](output.md)

## Modelo

**Claude Opus 5.5 (Anthropic):** a decisão depende de correlacionar 5 fontes e fazer a conta certa
(12 pods × 20 = 240). Escolhi o modelo com melhor raciocínio causal e menor tendência a recomendar
"mais capacidade" por reflexo.

## Por que R-I-S-E

O cenário tem três características que definem o framework:

1. **Muito Input heterogêneo** (changelog, série de métricas, logs, fila, estado do cluster). O
   R-I-S-E é o único dos cinco com um componente dedicado a **dados de entrada**.
2. **O raciocínio precisa de ordem** (timeline → contas → hipóteses → opções → decisão). Os **Steps**
   forçam o modelo a provar antes de recomendar, o que reduz o viés de "escalar recurso".
3. **Leitor e prazo definidos** (CTO, 20 min). A **Expectation** fixa um bloco de decisão de 4 linhas
   no topo, tabelas e a proibição de inventar dados.

No prompt: **Role** = SRE Incident Commander orientado a evidência · **Input** = os 5 artefatos
colados sem edição · **Steps** = 6 etapas analíticas · **Expectation** = formato, ordem, leitor e
regra de não inventar.

## Comparação com outros frameworks

| Framework | O que se ganharia | O que se perderia |
|---|---|---|
| **T-A-G** | Foco forte na meta ("decidir entre rollback e scaling"). Prompt mais curto e rápido de escrever sob pressão | Sem Role, o tom de evidência se perde. Sem componente de Input, os artefatos viram "contexto solto" dentro da Task. Sem Steps explícitos, o modelo tende a pular direto para a recomendação, e a conta 12×20=240 pode não aparecer |
| **C-A-R-E** | O **Example** permitiria impor o template oficial de postmortem da empresa (ótimo para o postmortem **final**, pós-incidente) | Exige um exemplo pronto, que não existe nos 20 minutos disponíveis. E o Example ancora a **forma**, não a **análise**: o modelo copia a estrutura do exemplo e não guia o raciocínio causal |
| **R-T-F** | Role e Format bem controlados; saída padronizada | A Task única concentraria dados + análise + decisão num bloco só. Para um problema multi-fonte, é o que mais aumenta o risco de o modelo ignorar um artefato |

**Conclusão:** para o postmortem **durante** o incidente, o R-I-S-E é o melhor encaixe. Para o
postmortem **final** (blameless, dias depois), eu migraria para C-A-R-E usando o template oficial
como Example.

## Avaliação do output

- ✅ Fez a conta decisiva (12 × 20 = 240 = conexões no RDS) e concluiu que scaling **piora** o cenário.
- ✅ Separou fato de hipótese e listou o **dado faltante** (CPU/IO do RDS) em vez de assumir.
- ✅ Definiu critérios de abortar o rollback, o que evita ficar preso numa única hipótese.
- ⚠️ O que eu faria diferente: pedir no Input a distribuição de tráfego por endpoint. Ela confirmaria
  ou descartaria a H3 (endpoint batch).

# Q07: Runbook para alerta recorrente · R-I-S-E

- **Prompt:** [prompt.md](prompt.md)
- **Output:** [output.md](output.md)

## Modelo

**Claude Opus 5.5 (Anthropic):** runbook longo e procedural, com dezenas de comandos. Exige
consistência do início ao fim (mesmas variáveis e labels) e boa noção operacional de K8s e AWS.

## Justificativa (R-I-S-E)

- **Role:** "SRE sênior que escreve runbooks para plantonistas de qualquer nível (...) mitigar primeiro".
  Define o leitor-alvo e a filosofia de resposta.
- **Input:** todo o ambiente do enunciado, mais um detalhe que mudou o output: **o HPA não escala
  por memória**. Por isso o runbook não sugere "esperar o HPA".
- **Steps:** as 6 fases na ordem (triagem → diagnóstico → mitigação → escalação → encerramento →
  pós-incidente), com o contrato de cada passo: comando, resultado esperado e "se não".
- **Expectation:** formato pronto para o repositório (cabeçalho, árvore de decisão, tempo por fase),
  comandos copiáveis e meta de MTTR < 15 min, que vira o critério E5 de escalação.

## Avaliação do output

- ✅ Critérios de escalação numéricos (E1–E6), referenciáveis na mensagem padrão.
- ✅ Tratou a recorrência (4x/semana) como problema e não só como incidente, na seção 6.
- ⚠️ O que eu faria diferente: o nome da fila SQS (`chronos-transactions`) veio do cenário da Q08.
  O enunciado da Q07 não o informa. Na v2 o nome entra no Input para não depender de inferência.

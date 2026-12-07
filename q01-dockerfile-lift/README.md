# Q01: Dockerfile para o Lift · R-T-F

- **Prompt:** [prompt.md](prompt.md)
- **Output:** [output.md](output.md)

## Modelo

**Claude Opus 5.5 (Anthropic):** bom em seguir restrições numeradas e formatos rígidos de saída,
o que importa quando o entregável é um arquivo de infraestrutura que vai direto para o pipeline.

## Justificativa (R-T-F)

- **Role:** "Platform Engineer sênior, especialista em containers e segurança de supply chain".
  Esse papel puxa os critérios do padrão de produção (imagem mínima, não-root, reprodutibilidade)
  sem que eu precise listar todos eles.
- **Task:** traz o contexto completo do projeto (estrutura, dependências, porta, comando, variáveis)
  e 8 requisitos verificáveis, o que deixa pouco espaço para suposições do modelo.
- **Format:** define a ordem e o tipo de cada bloco (Dockerfile → .dockerignore → tabela → premissas).
  Isso torna o output fácil de copiar e de revisar em PR.

## Avaliação do output

- ✅ Cumpriu os 8 requisitos e ainda adicionou `--graceful-timeout`, que conversa com o
  `terminationGracePeriodSeconds` do pod.
- ✅ Tomou uma decisão consciente de **não** colocar `HEALTHCHECK` e explicou por quê (premissa).
- ⚠️ O que eu faria diferente: pedir explicitamente o pin por **digest** e um passo de scan
  (Trivy/Grype) no pipeline. O modelo só citou o digest em comentário.

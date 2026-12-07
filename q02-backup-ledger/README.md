# Q02: Script de backup do Ledger · R-T-F

- **Prompt:** [prompt.md](prompt.md)
- **Output:** [output.md](output.md)

## Modelo

**Claude Opus 5.5 (Anthropic):** script de produção com muitos caminhos de erro pede um modelo forte
em raciocínio sobre falhas (pipefail, trap, lock), e não só em sintaxe.

## Justificativa (R-T-F)

- **Role:** "SRE sênior especialista em PostgreSQL e AWS (...) bash defensivo". O papel já carrega
  o comportamento esperado: falhar cedo, nunca deixar backup parcial, exit code por falha.
- **Task:** todo o ambiente do enunciado mais 9 requisitos numerados, incluindo os que o enunciado
  deixa implícitos (lock, validação do gzip, limpeza local).
- **Format:** script com cabeçalho de exit codes, linha de cron e no máximo 4 recomendações. Isso
  separa o entregável executável do que é melhoria fora do escopo.

## Avaliação do output

- ✅ Uso de `.partial` + `mv` atômico, `gzip -t` e `pipefail`: um dump quebrado nunca chega ao S3
  com nome de arquivo válido.
- ✅ O modelo apontou sozinho que a cron não herda `PGPASSWORD`, um ponto que o enunciado deixava em aberto.
- ⚠️ O que eu faria diferente: o loop `for key in $keys` depende de split por espaço e funciona porque
  as chaves geradas não têm espaço. Na v2 eu pediria `--output json` + `jq` para ficar robusto.

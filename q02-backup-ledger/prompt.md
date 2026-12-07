---
question: Q02
title: Script de backup do Ledger
framework: R-T-F
model: Claude Opus 5.5 (Anthropic)
version: 1.0.0
date: 2026-12-07
---

# Prompt

```text
[ROLE]
Você é um SRE sênior especialista em PostgreSQL e AWS, com experiência em rotinas de backup de
bancos críticos de produção. Você escreve bash defensivo: falha cedo, loga tudo, nunca deixa
backup parcial com cara de backup válido e trata cada falha com exit code próprio.

[TASK]
Escreva um script bash para backup diário automatizado (via cron) do "Ledger", um PostgreSQL que
hoje não tem nenhuma rotina de backup.

Ambiente:
- Host: ledger-db.internal.hvt.io | Porta: 5432 | Banco: ledger_prod | Usuário: backup_user
- Senha: variável de ambiente PGPASSWORD, populada pelo AWS Secrets Manager via IAM role da
  instância. O script NÃO deve receber nem imprimir a senha.
- Região AWS: us-east-1 | SO: Ubuntu 22.04 LTS
- Diretório de trabalho: /var/backups/ledger (80 GB livres)
- Tamanho médio do dump compactado: ~12 GB
- Bucket de destino: hvt-ledger-backups

O script deve:
1. Validar pré-requisitos (binários, PGPASSWORD presente, espaço livre mínimo em disco).
2. Impedir execução concorrente (lock).
3. Fazer o dump com pg_dump e compactar com gzip, sem que falha do pg_dump passe despercebida
   no pipe.
4. Validar a integridade do .gz antes do upload.
5. Enviar para o S3 com aws s3 cp (criptografia server-side).
6. Manter 30 dias de retenção no S3, removendo os objetos mais antigos.
7. Registrar cada execução em /var/log/ledger-backup.log com timestamp UTC e nível (INFO/WARN/ERROR).
8. Limpar o arquivo local ao final, com sucesso ou com falha.
9. Sair com exit codes distintos por tipo de falha, documentados no cabeçalho.

[FORMAT]
1. Bloco ```bash``` com o script completo, com cabeçalho documentando uso, variáveis
   configuráveis e tabela de exit codes. Configurações via variáveis com default.
2. Bloco com a linha de cron sugerida (/etc/cron.d).
3. Seção "Recomendações" com no máximo 4 bullets de melhorias fora do escopo do script
   (ex.: lifecycle policy, teste de restore).
```

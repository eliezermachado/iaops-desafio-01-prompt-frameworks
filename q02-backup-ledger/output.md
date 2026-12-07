# Output: Claude Opus 5.5

## 1. Script

```bash
#!/usr/bin/env bash
#
# ledger-backup.sh - Backup diário do Ledger (PostgreSQL) para o S3
#
# Uso:        /usr/local/bin/ledger-backup.sh
# Requisitos: pg_dump (mesma major do servidor), gzip, aws cli v2, flock, df
# Senha:      PGPASSWORD no ambiente (Secrets Manager via IAM role). Nunca é logada.
#
# Variáveis configuráveis (default entre parênteses):
#   DB_HOST (ledger-db.internal.hvt.io)  DB_PORT (5432)  DB_NAME (ledger_prod)
#   DB_USER (backup_user)  S3_BUCKET (hvt-ledger-backups)  S3_PREFIX (daily)
#   AWS_REGION (us-east-1)  WORK_DIR (/var/backups/ledger)
#   LOG_FILE (/var/log/ledger-backup.log)  RETENTION_DAYS (30)  MIN_FREE_GB (30)
#
# Exit codes:
#   0  sucesso
#   1  erro inesperado (trap ERR)
#   10 dependência ausente
#   11 variável obrigatória ausente (PGPASSWORD)
#   12 espaço em disco insuficiente
#   20 falha no pg_dump/gzip ou arquivo corrompido
#   30 falha no upload para o S3
#   40 backup OK, mas falha na limpeza de retenção
#   50 outra execução em andamento (lock)

set -Eeuo pipefail
umask 077

readonly DB_HOST="${DB_HOST:-ledger-db.internal.hvt.io}"
readonly DB_PORT="${DB_PORT:-5432}"
readonly DB_NAME="${DB_NAME:-ledger_prod}"
readonly DB_USER="${DB_USER:-backup_user}"
readonly S3_BUCKET="${S3_BUCKET:-hvt-ledger-backups}"
readonly S3_PREFIX="${S3_PREFIX:-daily}"
readonly AWS_REGION="${AWS_REGION:-us-east-1}"
readonly WORK_DIR="${WORK_DIR:-/var/backups/ledger}"
readonly LOG_FILE="${LOG_FILE:-/var/log/ledger-backup.log}"
readonly RETENTION_DAYS="${RETENTION_DAYS:-30}"
readonly MIN_FREE_GB="${MIN_FREE_GB:-30}"
readonly LOCK_FILE="/var/lock/ledger-backup.lock"

readonly E_DEPS=10 E_ENV=11 E_SPACE=12 E_DUMP=20 E_UPLOAD=30 E_RETENTION=40 E_LOCK=50

readonly TS="$(date -u +%Y%m%dT%H%M%SZ)"
readonly DUMP_FILE="${WORK_DIR}/${DB_NAME}_${TS}.sql.gz"
readonly START_EPOCH="$(date +%s)"

log() { printf '%s [%-5s] %s\n' "$(date -u +%Y-%m-%dT%H:%M:%SZ)" "$1" "$2" | tee -a "$LOG_FILE" >&2; }
die() { log ERROR "$2 (exit $1)"; exit "$1"; }

cleanup() { rm -f -- "$DUMP_FILE" "${DUMP_FILE}.partial"; }
trap cleanup EXIT
trap 'log ERROR "falha inesperada na linha ${LINENO}: ${BASH_COMMAND}"; exit 1' ERR

check_deps() {
  local cmd
  for cmd in pg_dump gzip aws flock df; do
    command -v "$cmd" >/dev/null 2>&1 || die "$E_DEPS" "dependência ausente: ${cmd}"
  done
  [[ -n "${PGPASSWORD:-}" ]] || die "$E_ENV" "PGPASSWORD não definida no ambiente"
  export PGPASSWORD
}

check_space() {
  mkdir -p -- "$WORK_DIR"
  local avail_gb
  avail_gb="$(df -BG --output=avail -- "$WORK_DIR" | tail -n1 | tr -dc '0-9')"
  (( avail_gb >= MIN_FREE_GB )) \
    || die "$E_SPACE" "espaço livre ${avail_gb}G < mínimo ${MIN_FREE_GB}G em ${WORK_DIR}"
  log INFO "espaço livre em ${WORK_DIR}: ${avail_gb}G"
}

acquire_lock() {
  exec 9>"$LOCK_FILE"
  flock -n 9 || die "$E_LOCK" "outra execução em andamento (${LOCK_FILE})"
}

run_dump() {
  log INFO "iniciando pg_dump de ${DB_NAME}@${DB_HOST}:${DB_PORT}"
  # pipefail garante que falha do pg_dump derrube o pipeline, mesmo com gzip OK
  if ! pg_dump --host="$DB_HOST" --port="$DB_PORT" --username="$DB_USER" \
               --dbname="$DB_NAME" --no-password --no-owner --no-privileges \
       | gzip -6 > "${DUMP_FILE}.partial"; then
    die "$E_DUMP" "pg_dump/gzip falhou"
  fi
  gzip -t -- "${DUMP_FILE}.partial" || die "$E_DUMP" "arquivo gzip corrompido"
  mv -- "${DUMP_FILE}.partial" "$DUMP_FILE"
  log INFO "dump concluído: $(du -h -- "$DUMP_FILE" | cut -f1)"
}

upload() {
  local key="${S3_PREFIX}/$(basename -- "$DUMP_FILE")"
  log INFO "enviando para s3://${S3_BUCKET}/${key}"
  aws s3 cp -- "$DUMP_FILE" "s3://${S3_BUCKET}/${key}" \
      --region "$AWS_REGION" --sse AES256 --only-show-errors \
    || die "$E_UPLOAD" "falha no upload para s3://${S3_BUCKET}/${key}"
  log INFO "upload concluído"
}

apply_retention() {
  local cutoff keys key removed=0
  cutoff="$(date -u -d "-${RETENTION_DAYS} days" +%Y-%m-%dT%H:%M:%SZ)"
  log INFO "aplicando retenção de ${RETENTION_DAYS} dias (corte: ${cutoff})"

  if ! keys="$(aws s3api list-objects-v2 --bucket "$S3_BUCKET" --prefix "${S3_PREFIX}/" \
                 --region "$AWS_REGION" \
                 --query "Contents[?LastModified<'${cutoff}'].Key" --output text)"; then
    log WARN "não foi possível listar objetos para retenção"
    return 1
  fi

  for key in $keys; do
    [[ "$key" == "None" ]] && continue
    if aws s3 rm "s3://${S3_BUCKET}/${key}" --region "$AWS_REGION" --only-show-errors; then
      log INFO "removido: ${key}"; removed=$((removed + 1))
    else
      log WARN "falha ao remover: ${key}"; return 1
    fi
  done
  log INFO "retenção aplicada: ${removed} objeto(s) removido(s)"
}

main() {
  touch -- "$LOG_FILE"
  log INFO "===== início do backup ${TS} ====="
  acquire_lock
  check_deps
  check_space
  run_dump
  upload
  if ! apply_retention; then
    die "$E_RETENTION" "backup OK, mas a retenção falhou. Verificar manualmente"
  fi
  log INFO "===== backup concluído em $(( $(date +%s) - START_EPOCH ))s ====="
}

main "$@"
```

## 2. Cron

```cron
# /etc/cron.d/ledger-backup — diário às 03:30 UTC (baixa carga)
SHELL=/bin/bash
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
30 3 * * * root /usr/local/bin/ledger-backup.sh >/dev/null 2>&1
```

> A cron não herda PGPASSWORD. Use um wrapper que busque a senha no Secrets Manager
> (`aws secretsmanager get-secret-value`) e exporte a variável antes de chamar o script.

## 3. Recomendações

- **Lifecycle policy no bucket** (`Expiration: 30 days` no prefixo `daily/`) como fonte de verdade
  da retenção. O passo do script vira só uma salvaguarda.
- **Teste de restore automatizado** semanal em instância efêmera. Backup que nunca foi restaurado
  não é backup.
- **`pg_dump --format=custom`** em vez de plain + gzip: já vem compactado e permite restore seletivo
  e paralelo com `pg_restore -j`.
- **Alerta de ausência:** métrica ou heartbeat (ex.: CloudWatch, healthchecks.io) que dispara quando
  o backup **não** roda, e não só quando ele falha.

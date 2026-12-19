```bash
#!/usr/bin/env bash
# ledger-backup.sh - backup diário do PostgreSQL Ledger -> S3 (retenção 30 dias)
# Requer no ambiente: PGPASSWORD (injetada via Secrets Manager; nunca gravada aqui).

set -Eeuo pipefail
umask 077              # arquivos de backup legíveis só pelo dono
export LC_ALL=C        # comparação de strings determinística na retenção

# ----------------------------- Configuração ---------------------------------
readonly DB_HOST="ledger-db.internal.hvt.io"
readonly DB_PORT="5432"
readonly DB_NAME="ledger_prod"
readonly DB_USER="backup_user"
readonly AWS_REGION="us-east-1"
readonly S3_BUCKET="hvt-ledger-backups"
readonly S3_PREFIX="ledger"
readonly WORKDIR="/var/backups/ledger"
readonly LOG_FILE="/var/log/ledger-backup.log"
readonly LOCK_FILE="/var/lock/ledger-backup.lock"
readonly RETENTION_DAYS=30
readonly MIN_FREE_BYTES=$((25 * 1024 * 1024 * 1024))   # dump ~12 GB + folga
readonly MIN_DUMP_BYTES=$((1024 * 1024 * 1024))        # abaixo disso = suspeito
readonly DUMP_TIMEOUT="6h"
# ----------------------------------------------------------------------------

TS="$(date -u +%Y%m%dT%H%M%SZ)"
readonly TS
readonly BASENAME="${DB_NAME}_${TS}.sql.gz"
readonly TMP_FILE="${WORKDIR}/${BASENAME}.partial"   # nome inequívoco de incompleto
readonly FINAL_FILE="${WORKDIR}/${BASENAME}"
readonly S3_KEY="${S3_PREFIX}/${BASENAME}"
readonly KEY_RE="^${S3_PREFIX}/${DB_NAME}_([0-9]{8}T[0-9]{6}Z)\.sql\.gz$"

log() {
  local level=$1; shift
  printf '%s [%s] %s\n' "$(date -u +%Y-%m-%dT%H:%M:%SZ)" "$level" "$*" >>"$LOG_FILE"
}
die() {
  local code=$1; shift
  log ERROR "$*"
  exit "$code"
}

# Log precisa ser gravável antes de qualquer coisa
if ! { : >>"$LOG_FILE"; } 2>/dev/null; then
  echo "não foi possível gravar em $LOG_FILE" >&2
  exit 3
fi

# Evita execuções concorrentes (lock liberado pelo kernel mesmo em crash/kill -9)
exec 9>"$LOCK_FILE"
if ! flock -n 9; then
  log ERROR "outra execução em andamento; abortando"
  exit 2
fi

# Traps só depois do lock: uma execução barrada nunca apaga arquivos da outra
cleanup() {
  local rc=$?
  trap - ERR
  rm -f -- "$TMP_FILE" "$FINAL_FILE"   # nunca deixa dump local, nem em erro
  if ((rc == 0)); then log INFO "execução finalizada (exit 0)"
  else log ERROR "execução finalizada com falha (exit ${rc})"; fi
}
trap cleanup EXIT
trap 'die 1 "erro inesperado na linha ${LINENO}"' ERR

log INFO "início: ${DB_NAME}@${DB_HOST} -> s3://${S3_BUCKET}/${S3_KEY}"

# --------------------------- Pré-requisitos ---------------------------------
[[ -n "${PGPASSWORD:-}" ]] || die 3 "PGPASSWORD não definida no ambiente"
for cmd in pg_dump gzip aws flock timeout; do
  command -v "$cmd" >/dev/null 2>&1 || die 3 "comando ausente: ${cmd}"
done
[[ -d "$WORKDIR" && -w "$WORKDIR" ]] || die 3 "diretório de trabalho inválido: ${WORKDIR}"

# Restos de execuções mortas por SIGKILL/queda de energia (trap não roda nesses casos)
find "$WORKDIR" -maxdepth 1 -type f \( -name '*.partial' -o -name "${DB_NAME}_*.sql.gz" \) -delete

avail="$(df --output=avail -B1 "$WORKDIR" | tail -n 1 | tr -d ' ')"
((avail >= MIN_FREE_BYTES)) || die 3 "espaço livre insuficiente: ${avail} bytes"

# ------------------------------- Dump ---------------------------------------
# Streaming pg_dump | gzip: só o arquivo compactado toca o disco.
# pipefail faz falha do pg_dump (não só do gzip) derrubar o pipeline.
export PGCONNECT_TIMEOUT=30
if ! timeout "$DUMP_TIMEOUT" pg_dump --host "$DB_HOST" --port "$DB_PORT" \
      --username "$DB_USER" --dbname "$DB_NAME" --no-password 2>>"$LOG_FILE" \
      | gzip -c >"$TMP_FILE"; then
  die 4 "pg_dump/gzip falhou"
fi

# ------------------------------ Validação -----------------------------------
size="$(stat -c %s "$TMP_FILE")"
((size >= MIN_DUMP_BYTES)) || die 5 "dump menor que o mínimo esperado (${size} bytes)"

# Uma só leitura: gzip -dc valida CRC/integridade e o tail confirma que o dump
# terminou (o pg_dump só escreve este rodapé ao concluir com sucesso).
if ! gzip -dc "$TMP_FILE" | tail -n 20 | grep -q 'PostgreSQL database dump complete'; then
  die 5 "validação falhou: arquivo corrompido ou dump truncado"
fi

# Só agora o arquivo ganha cara de backup válido (rename atômico, mesmo filesystem)
mv -- "$TMP_FILE" "$FINAL_FILE"
log INFO "dump validado: ${BASENAME} (${size} bytes)"

# ------------------------------- Upload -------------------------------------
aws s3 cp "$FINAL_FILE" "s3://${S3_BUCKET}/${S3_KEY}" \
  --region "$AWS_REGION" --only-show-errors 2>>"$LOG_FILE" \
  || die 6 "upload para o S3 falhou; retenção NÃO executada"

remote_size="$(aws s3api head-object --bucket "$S3_BUCKET" --key "$S3_KEY" \
  --region "$AWS_REGION" --query ContentLength --output text 2>>"$LOG_FILE")" \
  || die 6 "não foi possível confirmar o objeto no S3; retenção NÃO executada"

if [[ "$remote_size" != "$size" ]]; then
  aws s3 rm "s3://${S3_BUCKET}/${S3_KEY}" --region "$AWS_REGION" --only-show-errors || true
  die 6 "tamanho remoto (${remote_size}) difere do local (${size}); objeto removido"
fi
log INFO "upload confirmado no S3"

# ------------------------------ Retenção ------------------------------------
# Só chega aqui com upload verificado. Idade vem do timestamp no nome da chave
# e só chaves no padrão deste script são candidatas (nada alheio é apagado).
retention_failed=0
cutoff="$(date -u -d "${RETENTION_DAYS} days ago" +%Y%m%dT%H%M%SZ)"

if keys="$(aws s3api list-objects-v2 --bucket "$S3_BUCKET" --prefix "${S3_PREFIX}/" \
    --region "$AWS_REGION" --query 'Contents[].Key' --output text 2>>"$LOG_FILE")"; then
  while IFS= read -r key; do
    [[ $key =~ $KEY_RE ]] || continue
    [[ $key != "$S3_KEY" ]] || continue
    if [[ "${BASH_REMATCH[1]}" < "$cutoff" ]]; then
      if aws s3 rm "s3://${S3_BUCKET}/${key}" --region "$AWS_REGION" \
          --only-show-errors 2>>"$LOG_FILE"; then
        log INFO "removido por retenção: ${key}"
      else
        log ERROR "falha ao remover ${key}"
        retention_failed=1
      fi
    fi
  done < <(printf '%s' "$keys" | tr '\t' '\n')
else
  log ERROR "falha ao listar objetos para retenção"
  retention_failed=1
fi

((retention_failed == 0)) || die 7 "backup OK, mas a retenção falhou"
log INFO "backup concluído com sucesso"
exit 0
```

```cron
# /etc/cron.d/ledger-backup — todo dia às 02:00 (horário do servidor)
0 2 * * * root /usr/local/bin/ledger-backup.sh
```

| Exit code | Significado |
|---|---|
| 0 | Backup validado, enviado ao S3 e retenção aplicada com sucesso |
| 1 | Erro inesperado (qualquer comando não tratado que falhou) |
| 2 | Outra execução já em andamento (lock ocupado) |
| 3 | Pré-requisito ausente: `PGPASSWORD`, comando, log/diretório inválido ou espaço em disco insuficiente |
| 4 | `pg_dump` ou `gzip` falhou, ou o dump estourou o timeout |
| 5 | Validação falhou: dump abaixo do tamanho mínimo, corrompido ou truncado (nada é enviado) |
| 6 | Upload ou confirmação no S3 falhou (retenção não executada) |
| 7 | Backup enviado com sucesso, mas a retenção falhou (backups antigos ficaram no S3) |

## Premissas e pontos de atenção

1. **`PGPASSWORD` no cron:** o cron não herda variáveis de ambiente. O mecanismo que busca o segredo no Secrets Manager e o exporta para o processo (wrapper ou ambiente do serviço) precisa existir fora deste script. Sem ele, o script sai com 3.
2. **Permissões IAM:** a role da instância precisa de `s3:PutObject`, `s3:GetObject` (para o `head-object`), `s3:ListBucket` e `s3:DeleteObject` no prefixo `ledger/`. Recomendo também uma lifecycle rule no bucket com `AbortIncompleteMultipartUpload`, para limpar uploads interrompidos que o script não vê.
3. **Formato e validação:** o dump é SQL puro (`-Fp`) com gzip, então o restore é feito com `psql`, sem `pg_restore` paralelo. A validação lê o arquivo inteiro uma vez, o que soma alguns minutos à janela. `MIN_DUMP_BYTES` (1 GiB) e `MIN_FREE_BYTES` (25 GiB) são valores iniciais e devem ser ajustados ao histórico real.
4. **Monitoramento:** o script não envia alertas. A SRE deve alertar em qualquer exit diferente de 0 (o 7 não perde dados, mas exige ação) e ausência de entrada recente no log. Um restore de teste periódico continua necessário, porque a validação garante integridade do arquivo, não restaurabilidade.

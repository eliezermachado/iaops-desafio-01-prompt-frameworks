# Output: Claude Opus 5.5

## 1. Dockerfile

```dockerfile
# syntax=docker/dockerfile:1.7

############################
# Stage 1: builder
############################
# Tag fixa: build reprodutível. Em produção, fixar também por digest (@sha256:...).
FROM python:3.12-slim-bookworm AS builder

ENV PIP_NO_CACHE_DIR=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1

WORKDIR /build

# Só o requirements.txt primeiro: a camada de dependências é reaproveitada
# enquanto o arquivo não mudar, mesmo que o código mude.
COPY requirements.txt .

# Virtualenv isolado em /opt/venv, que será copiado inteiro para o runtime.
# psycopg2-binary já traz wheel com libpq, então não precisamos de gcc/libpq-dev.
RUN python -m venv /opt/venv \
 && /opt/venv/bin/pip install --no-cache-dir -r requirements.txt

############################
# Stage 2: runtime
############################
FROM python:3.12-slim-bookworm AS runtime

LABEL org.opencontainers.image.title="lift-api" \
      org.opencontainers.image.description="Lift - API Python/Flask (Hill Valley Tech)" \
      org.opencontainers.image.vendor="Hill Valley Tech" \
      org.opencontainers.image.source="https://github.com/hvt/lift"

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PATH="/opt/venv/bin:${PATH}"

# Usuário não-root com UID/GID numérico fixo. O K8s consegue validar
# runAsNonRoot só quando o USER é numérico.
RUN groupadd --system --gid 10001 app \
 && useradd --system --uid 10001 --gid app --no-create-home --shell /usr/sbin/nologin app

WORKDIR /app

# Dependências vindas do builder (sem toolchain de build no runtime)
COPY --from=builder /opt/venv /opt/venv

# Somente o código necessário em runtime. tests/ fica de fora.
COPY --chown=app:app app.py ./
COPY --chown=app:app lib/ ./lib/

USER 10001

EXPOSE 8080

# DATABASE_URL e API_KEY NÃO são definidas aqui: vêm do Secret do Kubernetes.
# Formato exec: o gunicorn vira PID 1 e recebe SIGTERM direto no rolling update.
CMD ["gunicorn", "--bind", "0.0.0.0:8080", "--workers", "4", \
     "--access-logfile", "-", "--error-logfile", "-", \
     "--graceful-timeout", "30", "app:app"]
```

## 2. .dockerignore

```gitignore
# VCS e IDE
.git
.gitignore
.vscode/
.idea/

# Testes e artefatos de dev
tests/
.pytest_cache/
.coverage
htmlcov/

# Python
__pycache__/
*.pyc
*.pyo
.venv/
venv/

# Segredos locais. Nunca vão para a imagem.
.env
.env.*

# Build/CI
Dockerfile*
.dockerignore
docker-compose*.yml
```

## 3. Boas práticas aplicadas

| Boa prática | Onde aparece | Por quê |
|---|---|---|
| Multi-stage | `builder` → `runtime` | Imagem final sem pip cache nem artefatos de build |
| Base slim com tag fixa | `python:3.12-slim-bookworm` | Superfície de ataque menor e build reprodutível |
| Cache de camadas | `COPY requirements.txt` antes do código | Rebuild rápido quando só o código muda |
| Virtualenv isolado | `/opt/venv` | Cópia limpa entre stages, sem poluir o Python do sistema |
| Não-root numérico | `USER 10001` | Compatível com `runAsNonRoot` e PSA `restricted` |
| Sem segredos na imagem | Sem `ENV DATABASE_URL/API_KEY` | Segredos injetados em runtime via Secret |
| Contexto enxuto | `.dockerignore` | Exclui `tests/`, `.git` e `.env` do contexto e da imagem |
| CMD exec form | `CMD ["gunicorn", ...]` | Sinais (SIGTERM) chegam ao processo, shutdown gracioso |
| Logs em stdout | `--access-logfile -` | Coleta padrão pelo runtime de containers |
| Metadados OCI | `LABEL org.opencontainers...` | Rastreabilidade da imagem no registry |

## 4. Premissas

- Não incluí `HEALTHCHECK` no Dockerfile: no Kubernetes ele é ignorado, e a saúde do pod deve ser
  definida por `livenessProbe`/`readinessProbe` no manifest. Isso pressupõe um endpoint `/health`
  na aplicação.
- Python 3.12 é compatível com todas as versões fixadas no `requirements.txt`.
- `--workers 4` foi mantido conforme o enunciado. No K8s, o ideal é ajustar ao `resources.limits.cpu`
  do pod (ex.: `2 * vCPU + 1`).

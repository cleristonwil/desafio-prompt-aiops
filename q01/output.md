```Dockerfile
# syntax=docker/dockerfile:1

# Versão fixa do Python (idealmente fixar também o digest sha256 da imagem em CI)
ARG PYTHON_VERSION=3.12

############################
# Stage 1: builder
############################
FROM python:${PYTHON_VERSION}-slim-bookworm AS builder

# Evita .pyc e buffering; desativa cache/versão check do pip
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1

# Venv isolado: será copiado inteiro para a imagem final
RUN python -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"

WORKDIR /build

# Copia só o requirements antes do código: maximiza cache de camadas
COPY requirements.txt .

# Instala dependências (psycopg2-binary traz as libs do Postgres, sem compilador)
RUN pip install -r requirements.txt

############################
# Stage 2: runtime
############################
FROM python:${PYTHON_VERSION}-slim-bookworm AS runtime

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PATH="/opt/venv/bin:$PATH"

# Usuário não-root com UID numérico (exigido para o runAsNonRoot verificar o usuário)
RUN groupadd --system --gid 10001 app \
 && useradd  --system --uid 10001 --gid app --no-create-home \
             --home-dir /app --shell /usr/sbin/nologin app

WORKDIR /app

# Só as dependências já instaladas: sem pip cache, sem toolchain de build
COPY --from=builder /opt/venv /opt/venv

# Copia apenas o código de runtime (tests/ fica fora; reforçado pelo .dockerignore)
COPY --chown=app:app app.py ./
COPY --chown=app:app lib/ ./lib/

# UID numérico: o kubelet não consegue validar nomes simbólicos com runAsNonRoot
USER 10001:10001

# Documenta a porta (>1024, não exige privilégio)
EXPOSE 8080

# DATABASE_URL e API_KEY NÃO são definidas aqui: virão de Secret/env do Kubernetes

# Forma exec (JSON): gunicorn é PID 1 e recebe SIGTERM direto do kubelet
CMD ["gunicorn", "--bind", "0.0.0.0:8080", "--workers", "4", "app:app"]
```

```.dockerignore
# VCS e metadados
.git
.gitignore
.github

# Testes e caches
tests/
**/__pycache__/
*.py[cod]
.pytest_cache/
.coverage
htmlcov/

# Ambientes virtuais
.venv/
venv/

# Segredos e configuração local (nunca devem entrar na imagem)
.env
.env.*
*.pem
*.key

# Docker e documentação
Dockerfile*
.dockerignore
docker-compose*.yml
*.md

# IDE / SO
.vscode/
.idea/
.DS_Store
```

- Multi-stage build: o runtime não carrega pip, cache nem ferramentas de build, reduzindo tamanho e superfície de ataque.
- Base `slim` com versão fixa: imagem menor e builds reproduzíveis, sem `latest`.
- Ordem de camadas (requirements antes do código): o cache de dependências só é invalidado quando elas mudam.
- Usuário não-root com UID numérico (10001): atende ao `runAsNonRoot`, que exige UID numérico para validar.
- Segredos fora da imagem: sem `ENV`/`ARG` para `DATABASE_URL` e `API_KEY`, que chegam por Secret em runtime.
- Testes excluídos: `COPY` seletivo (só `app.py` e `lib/`) mais `.dockerignore`, com dupla proteção.
- `.dockerignore` rigoroso: reduz o contexto de build e evita vazamento de `.env`, chaves e `.git`.
- `CMD` em forma exec: gunicorn é PID 1 e recebe sinais para desligamento gracioso.

## Premissas e pontos de atenção

1. Premissa: `app.py` e `lib/` são os únicos arquivos necessários em runtime. Se o app ler outros arquivos (templates, estáticos), eles precisam de `COPY` adicional. Confirme também que `lib/` é importável, ou seja, que há `__init__.py` ou que ele funciona como namespace package.
2. Ponto de atenção: Flask 3.0.0, requests 2.31.0 e gunicorn 21.2.0 têm CVEs conhecidos. Atualize para versões corrigidas e rode um scanner (Trivy, Grype) no CI. Fixe também a imagem base por digest.
3. Ponto de atenção: no Kubernetes, use `readOnlyRootFilesystem: true`, `allowPrivilegeEscalation: false` e `capabilities.drop: [ALL]` no `securityContext`. O gunicorn grava heartbeats em `/tmp`, então monte um `emptyDir` ali. Sem probes de health, o K8s só detecta falha pelo processo; se quiser probes, use um `tcpSocket` na porta 8080.

# Deploy com Docker e Docker Compose

Este guia cobre os padrões recomendados para fazer deploy do NexaFlow e de serviços gerenciados por ele usando Docker e Docker Compose.

---

## Sumário

- [Arquitetura com Docker](#arquitetura-com-docker)
- [Imagens Oficiais](#imagens-oficiais)
- [Docker Compose para Produção](#docker-compose-para-produção)
- [Variáveis de Ambiente e Secrets](#variáveis-de-ambiente-e-secrets)
- [Volumes e Persistência](#volumes-e-persistência)
- [Health Checks](#health-checks)
- [Atualizando o NexaFlow](#atualizando-o-nexaflow)
- [Monitoramento com Compose](#monitoramento-com-compose)

---

## Arquitetura com Docker

Um deployment típico do NexaFlow com Docker Compose tem os seguintes serviços:

```
                      ┌─────────────────────────────────────┐
                      │         Docker Host                  │
                      │                                      │
     Internet ───────►│  nexaflow-edge (porta 80/443)       │
                      │           │                          │
                      │  nexaflow-control-plane (porta 8080) │
                      │           │                          │
                      │  nexaflow-core                       │
                      │      │    │                          │
                      │  workers  scheduler                  │
                      │           │                          │
                      │  postgres    redis                   │
                      └─────────────────────────────────────┘
```

---

## Imagens Oficiais

Todas as imagens são publicadas no Docker Hub (`nexaflow/`) e no GitHub Container Registry (`ghcr.io/nexaflow/`).

| Imagem | Descrição |
|---|---|
| `nexaflow/core` | Motor de execução de pipelines |
| `nexaflow/control-plane` | Interface web e API |
| `nexaflow/edge` | Gateway de API (proxy) |
| `nexaflow/worker` | Worker de processamento (sem porta exposta) |
| `nexaflow/cli` | CLI em container para uso em CI/CD |

### Tags Disponíveis

| Tag | Descrição |
|---|---|
| `latest` | Última versão estável |
| `3.14.2` | Versão específica (recomendado para produção) |
| `3.14` | Última patch da minor version |
| `3` | Última patch da major version |
| `edge` | Build do branch `main` (instável) |

> **Produção**: sempre use tags de versão específicas (`3.14.2`), nunca `latest`.

---

## Docker Compose para Produção

```yaml
# docker-compose.yml
version: "3.9"

x-nexaflow-common: &nexaflow-common
  image: nexaflow/core:3.14.2
  restart: unless-stopped
  env_file: .env
  networks:
    - nexaflow-internal
  depends_on:
    postgres:
      condition: service_healthy
    redis:
      condition: service_healthy
  logging:
    driver: "json-file"
    options:
      max-size: "100m"
      max-file: "5"

services:
  # ──────────────────────────────────────────
  # Banco de Dados
  # ──────────────────────────────────────────
  postgres:
    image: postgres:16-alpine
    restart: unless-stopped
    environment:
      POSTGRES_DB: nexaflow
      POSTGRES_USER: nexaflow
      POSTGRES_PASSWORD_FILE: /run/secrets/postgres-password
    volumes:
      - postgres-data:/var/lib/postgresql/data
      - type: tmpfs
        target: /dev/shm
        tmpfs:
          size: 268435456  # 256MB
    secrets:
      - postgres-password
    networks:
      - nexaflow-internal
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U nexaflow -d nexaflow"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 30s
    deploy:
      resources:
        limits:
          memory: 4G
        reservations:
          memory: 1G

  # ──────────────────────────────────────────
  # Cache e Filas
  # ──────────────────────────────────────────
  redis:
    image: redis:7-alpine
    restart: unless-stopped
    command: >
      redis-server
      --requirepass-file /run/secrets/redis-password
      --maxmemory 1gb
      --maxmemory-policy allkeys-lru
      --save 900 1
      --save 300 10
      --appendonly yes
    volumes:
      - redis-data:/data
    secrets:
      - redis-password
    networks:
      - nexaflow-internal
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5

  # ──────────────────────────────────────────
  # NexaFlow Core (Motor de Execução)
  # ──────────────────────────────────────────
  nexaflow-core:
    <<: *nexaflow-common
    image: nexaflow/core:3.14.2
    environment:
      NEXAFLOW_CORE_WORKERS: "8"
      NEXAFLOW_CORE_QUEUE_POLL_INTERVAL: "500ms"
    healthcheck:
      test: ["CMD", "/usr/local/bin/nexaflow-healthcheck", "core"]
      interval: 15s
      timeout: 10s
      retries: 3
      start_period: 60s

  # ──────────────────────────────────────────
  # NexaFlow Workers
  # ──────────────────────────────────────────
  nexaflow-worker:
    <<: *nexaflow-common
    image: nexaflow/worker:3.14.2
    deploy:
      replicas: 3
      resources:
        limits:
          cpus: "2.0"
          memory: 2G
        reservations:
          cpus: "0.5"
          memory: 512M
    environment:
      NEXAFLOW_WORKER_CONCURRENCY: "4"

  # ──────────────────────────────────────────
  # NexaFlow Control Plane (UI + API)
  # ──────────────────────────────────────────
  nexaflow-control-plane:
    <<: *nexaflow-common
    image: nexaflow/control-plane:3.14.2
    ports:
      - "8080:8080"
    environment:
      NEXAFLOW_CONTROL_PLANE_ADDRESS: "0.0.0.0:8080"
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/healthz"]
      interval: 15s
      timeout: 10s
      retries: 3

  # ──────────────────────────────────────────
  # NexaFlow Edge (Gateway)
  # ──────────────────────────────────────────
  nexaflow-edge:
    image: nexaflow/edge:3.14.2
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./tls:/etc/nexaflow/tls:ro
      - edge-cache:/var/cache/nexaflow-edge
    env_file: .env
    networks:
      - nexaflow-internal
      - nexaflow-external
    depends_on:
      nexaflow-control-plane:
        condition: service_healthy
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost/healthz"]
      interval: 15s
      timeout: 10s
      retries: 3

# ──────────────────────────────────────────
# Volumes Nomeados
# ──────────────────────────────────────────
volumes:
  postgres-data:
    driver: local
  redis-data:
    driver: local
  edge-cache:
    driver: local

# ──────────────────────────────────────────
# Redes
# ──────────────────────────────────────────
networks:
  nexaflow-internal:
    internal: true  # Sem acesso externo
  nexaflow-external:
    driver: bridge

# ──────────────────────────────────────────
# Docker Secrets
# ──────────────────────────────────────────
secrets:
  postgres-password:
    file: ./secrets/postgres-password.txt
  redis-password:
    file: ./secrets/redis-password.txt
  nexaflow-secret-key:
    file: ./secrets/nexaflow-secret-key.txt
```

---

## Variáveis de Ambiente e Secrets

Crie o arquivo `.env` com as configurações:

```dotenv
# .env

# ── Identificação ──────────────────────────
NEXAFLOW_ENVIRONMENT=production
NEXAFLOW_LOG_LEVEL=info
NEXAFLOW_LOG_FORMAT=json

# ── Banco de Dados ─────────────────────────
NEXAFLOW_DATABASE_HOST=postgres
NEXAFLOW_DATABASE_PORT=5432
NEXAFLOW_DATABASE_NAME=nexaflow
NEXAFLOW_DATABASE_USER=nexaflow
NEXAFLOW_DATABASE_SSL_MODE=disable

# ── Redis ──────────────────────────────────
NEXAFLOW_REDIS_ADDRESS=redis:6379

# ── Segurança ──────────────────────────────
NEXAFLOW_SECRET_KEY_FILE=/run/secrets/nexaflow-secret-key

# ── Control Plane ──────────────────────────
NEXAFLOW_CONTROL_PLANE_CORS_ORIGINS=https://nexaflow.seudominio.com
```

Crie os arquivos de secrets:

```bash
mkdir -p secrets
echo "$(openssl rand -hex 32)" > secrets/postgres-password.txt
echo "$(openssl rand -hex 32)" > secrets/redis-password.txt
echo "$(openssl rand -hex 32)" > secrets/nexaflow-secret-key.txt
chmod 600 secrets/*.txt
```

> Nunca comite a pasta `secrets/` no Git! Adicione ao `.gitignore`.

---

## Health Checks

Todos os serviços NexaFlow expõem endpoints de health check:

| Endpoint | Serviço | Descrição |
|---|---|---|
| `GET /healthz` | Todos | Verificação básica de liveness |
| `GET /readyz` | Todos | Verificação de readiness (conexões ok) |
| `GET /metrics` | Todos | Métricas Prometheus |

---

## Atualizando o NexaFlow

Para atualizar com zero-downtime usando Docker Compose:

```bash
# 1. Atualize as versões no .env ou docker-compose.yml
# 2. Faça pull das novas imagens
docker compose pull

# 3. Execute migrações de banco (se autoMigrate=false)
docker compose run --rm nexaflow-core nexaflow db migrate up

# 4. Reinicie os serviços um por vez
docker compose up -d --no-deps nexaflow-core
docker compose up -d --no-deps nexaflow-worker
docker compose up -d --no-deps nexaflow-control-plane
docker compose up -d --no-deps nexaflow-edge
```

---

## Monitoramento com Compose

Adicione uma stack de monitoramento ao seu `docker-compose.yml`:

```yaml
  prometheus:
    image: prom/prometheus:v2.50.0
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - prometheus-data:/prometheus
    networks:
      - nexaflow-internal

  grafana:
    image: grafana/grafana:10.2.0
    ports:
      - "3000:3000"
    volumes:
      - grafana-data:/var/lib/grafana
      - ./grafana/dashboards:/var/lib/grafana/dashboards:ro
    networks:
      - nexaflow-internal
    environment:
      GF_SECURITY_ADMIN_PASSWORD_FILE: /run/secrets/grafana-password
```

Dashboards prontos para Grafana estão disponíveis em [github.com/nexaflow/grafana-dashboards](https://github.com/nexaflow/grafana-dashboards).

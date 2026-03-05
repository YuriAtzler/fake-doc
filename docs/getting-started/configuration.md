# Configuração

Este documento descreve todas as opções de configuração do NexaFlow, incluindo variáveis de ambiente, arquivos de configuração e ajustes de performance.

---

## Sumário

- [Arquivo de Configuração Principal](#arquivo-de-configuração-principal)
- [Variáveis de Ambiente](#variáveis-de-ambiente)
- [Configuração do NexaFlow Core](#configuração-do-nexaflow-core)
- [Configuração do Control Plane](#configuração-do-control-plane)
- [Configuração do NexaFlow Edge](#configuração-do-nexaflow-edge)
- [Configuração de Banco de Dados](#configuração-de-banco-de-dados)
- [Configuração de Observabilidade](#configuração-de-observabilidade)
- [Configuração de Segurança](#configuração-de-segurança)
- [Ajuste de Performance](#ajuste-de-performance)

---

## Arquivo de Configuração Principal

O NexaFlow pode ser configurado via arquivo `nexaflow.yaml` (localizado em `/etc/nexaflow/` em instalações bare metal ou montado como ConfigMap em Kubernetes) ou via variáveis de ambiente.

Variáveis de ambiente têm precedência sobre o arquivo de configuração.

```yaml
# nexaflow.yaml — Exemplo completo comentado

# Configurações globais compartilhadas
global:
  # Nível de log: trace, debug, info, warn, error
  logLevel: info
  # Formato de log: json (produção) ou text (desenvolvimento)
  logFormat: json
  # Ambiente: development, staging, production
  environment: production
  # Fuso horário para agendamentos cron
  timezone: "America/Sao_Paulo"

# Configuração do banco de dados PostgreSQL
database:
  host: postgres.nexaflow-system.svc.cluster.local
  port: 5432
  name: nexaflow
  user: nexaflow
  # Recomendado: use secrets para a senha
  passwordFile: /run/secrets/postgres-password
  sslMode: require
  maxOpenConns: 50
  maxIdleConns: 10
  connMaxLifetime: 1h

# Configuração do Redis
redis:
  address: redis.nexaflow-system.svc.cluster.local:6379
  db: 0
  passwordFile: /run/secrets/redis-password
  tls: true
  poolSize: 20
  readTimeout: 3s
  writeTimeout: 3s

# Configuração do Core (motor de execução)
core:
  workers: 8
  queuePollInterval: 1s
  maxPipelineDuration: 24h
  shutdownGracePeriod: 30s

# Configuração do Control Plane
controlPlane:
  address: "0.0.0.0:8080"
  tlsAddress: "0.0.0.0:8443"
  sessionSecret: /run/secrets/session-secret
  corsOrigins:
    - "https://nexaflow.seudominio.com"

# Configuração do Edge (gateway)
edge:
  address: "0.0.0.0:80"
  tlsAddress: "0.0.0.0:443"
  readTimeout: 30s
  writeTimeout: 30s
  idleTimeout: 120s
```

---

## Variáveis de Ambiente

Toda opção do arquivo de configuração pode ser sobrescrita via variável de ambiente, seguindo o padrão `NEXAFLOW_<SEÇÃO>_<CAMPO>` em letras maiúsculas com underscores.

### Variáveis Globais

| Variável | Padrão | Descrição |
|---|---|---|
| `NEXAFLOW_LOG_LEVEL` | `info` | Nível de log global |
| `NEXAFLOW_LOG_FORMAT` | `json` | Formato dos logs |
| `NEXAFLOW_ENVIRONMENT` | `production` | Nome do ambiente |
| `NEXAFLOW_SECRET_KEY` | — | **Obrigatório.** Chave de criptografia (mín. 32 chars) |
| `NEXAFLOW_TIMEZONE` | `UTC` | Fuso horário para cron |

### Banco de Dados

| Variável | Padrão | Descrição |
|---|---|---|
| `NEXAFLOW_DATABASE_HOST` | `localhost` | Host do PostgreSQL |
| `NEXAFLOW_DATABASE_PORT` | `5432` | Porta do PostgreSQL |
| `NEXAFLOW_DATABASE_NAME` | `nexaflow` | Nome do banco |
| `NEXAFLOW_DATABASE_USER` | `nexaflow` | Usuário do banco |
| `NEXAFLOW_DATABASE_PASSWORD` | — | Senha do banco |
| `NEXAFLOW_DATABASE_SSL_MODE` | `require` | Modo SSL: `disable`, `require`, `verify-full` |
| `NEXAFLOW_DATABASE_MAX_OPEN_CONNS` | `50` | Pool máximo de conexões |

### Redis

| Variável | Padrão | Descrição |
|---|---|---|
| `NEXAFLOW_REDIS_ADDRESS` | `localhost:6379` | Endereço do Redis |
| `NEXAFLOW_REDIS_PASSWORD` | — | Senha do Redis |
| `NEXAFLOW_REDIS_DB` | `0` | Número do banco Redis |
| `NEXAFLOW_REDIS_TLS` | `false` | Habilitar TLS |

---

## Configuração do NexaFlow Core

O Core é o motor de execução responsável por processar pipelines.

```yaml
core:
  # Número de workers goroutines para processar steps
  # Recomendado: 2x o número de vCPUs disponíveis
  workers: 16

  # Intervalo de polling da fila de steps pendentes
  queuePollInterval: 500ms

  # Duração máxima de um pipeline antes de ser cancelado por timeout
  maxPipelineDuration: 12h

  # Período de graceful shutdown ao receber SIGTERM
  shutdownGracePeriod: 60s

  # Configuração de retry global (pode ser sobrescrito por pipeline)
  defaultRetry:
    attempts: 3
    backoff: exponential
    initialDelay: 1s
    maxDelay: 5m
    jitter: true

  # Número máximo de execuções simultâneas por pipeline
  maxConcurrentRuns: 100

  # Configuração do garbage collector de runs antigos
  gc:
    enabled: true
    retentionDays: 90
    runInterval: 1h
```

---

## Configuração do Control Plane

```yaml
controlPlane:
  # Endereço de escuta (HTTP)
  address: "0.0.0.0:8080"

  # Endereço TLS (HTTPS)
  tlsAddress: "0.0.0.0:8443"

  # Caminhos para certificados TLS (se não usar cert-manager)
  tls:
    certFile: /etc/nexaflow/tls/tls.crt
    keyFile: /etc/nexaflow/tls/tls.key

  # Origens permitidas para requisições CORS
  corsOrigins:
    - "https://nexaflow.seudominio.com"

  # Configuração de sessão
  session:
    secretFile: /run/secrets/session-secret
    duration: 24h
    secureCookie: true

  # Número máximo de resultados por página na API
  maxPageSize: 200

  # Configuração de rate limiting da API
  rateLimit:
    enabled: true
    requestsPerMinute: 1000
    burstSize: 200

  # Configuração de auditoria
  audit:
    enabled: true
    # Destino: postgres, elasticsearch, stdout
    backend: postgres
    retentionDays: 365
```

---

## Configuração do NexaFlow Edge

```yaml
edge:
  address: "0.0.0.0:80"
  tlsAddress: "0.0.0.0:443"

  # Timeouts de conexão HTTP
  readTimeout: 30s
  writeTimeout: 60s
  idleTimeout: 120s
  readHeaderTimeout: 10s

  # Circuit breaker global
  circuitBreaker:
    enabled: true
    strategy: count-based
    failureThreshold: 10
    successThreshold: 5
    timeout: 30s

  # Rate limiting por IP de origem
  rateLimit:
    enabled: true
    algorithm: token-bucket
    requestsPerSecond: 100
    burst: 200
    keyExtractor: ip

  # Configuração de cache de resposta
  cache:
    enabled: true
    ttl: 60s
    maxSize: 1gb
    varyHeaders:
      - Accept-Encoding
      - Authorization

  # Compressão de respostas
  compression:
    enabled: true
    level: 6  # 1-9
    minLength: 1024  # bytes
```

---

## Configuração de Banco de Dados

### Pool de Conexões

Para cargas de trabalho intensas, ajuste o pool de conexões do PostgreSQL:

```yaml
database:
  # Total de conexões abertas simultaneamente
  maxOpenConns: 100
  # Conexões mantidas ociosas no pool
  maxIdleConns: 20
  # Tempo de vida máximo de uma conexão
  connMaxLifetime: 30m
  # Tempo máximo aguardando uma conexão do pool
  connMaxIdleTime: 5m
```

> **Atenção**: Certifique-se de que `max_connections` no PostgreSQL seja maior que `maxOpenConns * número_de_instâncias_do_nexaflow`.

### PostgreSQL Externo

Se você já tem um PostgreSQL gerenciado (AWS RDS, Cloud SQL, etc.), configure:

```yaml
database:
  host: meu-banco.us-east-1.rds.amazonaws.com
  port: 5432
  name: nexaflow_prod
  user: nexaflow_app
  password: ${NEXAFLOW_DATABASE_PASSWORD}
  sslMode: verify-full
  sslRootCert: /etc/ssl/rds-ca.pem
```

---

## Configuração de Observabilidade

```yaml
observability:
  # Métricas Prometheus
  metrics:
    enabled: true
    address: "0.0.0.0:9090"
    path: /metrics
    # Labels adicionais incluídas em todas as métricas
    extraLabels:
      region: us-east-1
      cluster: prod-01

  # Rastreamento distribuído via OpenTelemetry
  tracing:
    enabled: true
    exporter: otlp
    endpoint: otel-collector:4317
    protocol: grpc
    # Amostragem: 1.0 = 100%, 0.1 = 10%
    samplingRatio: 0.1
    serviceName: nexaflow-core

  # Profiling contínuo
  profiling:
    enabled: false
    endpoint: pyroscope:4040
```

---

## Configuração de Segurança

```yaml
security:
  # Algoritmo de hash de senhas: argon2id (recomendado) ou bcrypt
  passwordHashAlgorithm: argon2id

  # Configuração do JWT
  jwt:
    algorithm: RS256
    privateKeyFile: /run/secrets/jwt-private-key
    publicKeyFile: /run/secrets/jwt-public-key
    accessTokenTTL: 15m
    refreshTokenTTL: 7d

  # Integração com provedor OIDC (ex: Keycloak, Okta, Auth0)
  oidc:
    enabled: true
    issuer: https://auth.seudominio.com/realms/nexaflow
    clientId: nexaflow-control-plane
    clientSecretFile: /run/secrets/oidc-client-secret
    scopes:
      - openid
      - email
      - profile
      - groups

  # Configuração de RBAC
  rbac:
    enabled: true
    defaultRole: viewer
    # Sincronização de grupos do OIDC para roles do NexaFlow
    groupMapping:
      "nexaflow-admins": admin
      "nexaflow-ops": operator
      "nexaflow-devs": developer
```

---

## Ajuste de Performance

### Recomendações por Carga

| Carga | Workers | `maxOpenConns` | Redis `poolSize` |
|---|---|---|---|
| Baixa (<100 pipelines/min) | 4 | 20 | 10 |
| Média (100-1000/min) | 8-16 | 50 | 20 |
| Alta (1000-10000/min) | 32-64 | 100 | 50 |
| Muito Alta (>10000/min) | 128+ | 200+ | 100+ |

### Configurações de Sistema Operacional

Para instalações bare metal, ajuste os limites do sistema:

```bash
# /etc/security/limits.conf
nexaflow soft nofile 65536
nexaflow hard nofile 65536
nexaflow soft nproc  65536
nexaflow hard nproc  65536

# /etc/sysctl.conf
net.core.somaxconn = 65536
net.ipv4.tcp_max_syn_backlog = 65536
net.ipv4.ip_local_port_range = 10000 65535
vm.overcommit_memory = 1
```

Apply changes: `sudo sysctl -p`

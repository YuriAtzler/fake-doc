# Banco de Dados — Visão Geral

O NexaFlow usa o PostgreSQL como banco de dados principal para persistência de estado. Este documento descreve a arquitetura de banco de dados, estratégias de gerenciamento de conexões e integrações disponíveis.

---

## Sumário

- [Arquitetura de Banco de Dados](#arquitetura-de-banco-de-dados)
- [Schemas e Responsabilidades](#schemas-e-responsabilidades)
- [Gerenciamento de Conexões](#gerenciamento-de-conexões)
- [Alta Disponibilidade](#alta-disponibilidade)
- [Backup e Recuperação](#backup-e-recuperação)
- [Integrações com Bancos Externos](#integrações-com-bancos-externos)
- [Monitoramento](#monitoramento)

---

## Arquitetura de Banco de Dados

O NexaFlow mantém **um único banco de dados PostgreSQL** com esquemas separados por componente. Esta abordagem simplifica operações e permite transações ACID entre componentes quando necessário.

```
PostgreSQL: nexaflow_db
├── schema: core          (Motor de execução — pipelines, runs, steps)
├── schema: control_plane (Usuários, namespaces, configurações, RBAC)
├── schema: edge          (Rotas, rate limits, circuit breakers)
├── schema: audit         (Log de auditoria imutável)
└── schema: scheduler     (Jobs agendados, histórico de execução)
```

### Tamanho Estimado de Dados

A taxa de crescimento do banco depende principalmente do volume de pipelines executados:

| Pipelines/dia | Crescimento estimado/mês | Retenção recomendada |
|---|---|---|
| < 10.000 | ~500 MB | 6 meses |
| 10.000 – 100.000 | ~5 GB | 3 meses |
| 100.000 – 1.000.000 | ~50 GB | 1 mês |
| > 1.000.000 | ~500 GB | 2 semanas |

Configure a retenção de logs e runs em [Configuração do Core](../../getting-started/configuration.md#configuração-do-nexaflow-core).

---

## Schemas e Responsabilidades

### Schema `core`

Contém as tabelas centrais do motor de execução:

| Tabela | Descrição |
|---|---|
| `pipelines` | Definição e metadados de pipelines |
| `pipeline_versions` | Histórico de versões de cada pipeline |
| `runs` | Cada execução de um pipeline |
| `run_steps` | Estado de cada step em uma execução |
| `run_logs` | Logs estruturados por step |
| `queues` | Filas de mensagens internas |
| `queue_messages` | Mensagens pendentes e processadas |

### Schema `control_plane`

| Tabela | Descrição |
|---|---|
| `users` | Usuários da plataforma |
| `organizations` | Organizações (multi-tenancy) |
| `namespaces` | Espaços de trabalho isolados |
| `roles` | Roles de RBAC |
| `role_bindings` | Associações usuário→role→namespace |
| `api_keys` | API Keys emitidas |
| `service_accounts` | Contas de serviço |
| `secrets` | Referências a secrets (não o valor) |
| `settings` | Configurações por namespace e global |

### Schema `audit`

A tabela `audit_events` usa o tipo `append-only` (sem UPDATE/DELETE via políticas de row security), garantindo a integridade do log de auditoria.

---

## Gerenciamento de Conexões

### Pool de Conexões Interno

O NexaFlow usa um pool de conexões interno (`pgxpool`) com configuração exposta via variáveis de ambiente. Consulte a [Referência de Variáveis de Ambiente](../../reference/environment-variables.md).

Para ambientes de alta carga, considere usar **PgBouncer** ou **pgpool-II** como proxy de conexão entre o NexaFlow e o PostgreSQL:

```
[NexaFlow Core (N instâncias)]
        ↓
[PgBouncer — transaction pooling]
        ↓
[PostgreSQL Primary]
        ↓
[PostgreSQL Replicas (read-only queries)]
```

Configuração de exemplo para PgBouncer:

```ini
# pgbouncer.ini
[databases]
nexaflow = host=postgres-primary port=5432 dbname=nexaflow_db

[pgbouncer]
pool_mode = transaction
max_client_conn = 1000
default_pool_size = 50
reserve_pool_size = 10
server_tls_sslmode = verify-full
auth_type = md5
```

### Read Replicas

Para distribuir a carga de leitura (relatórios, logs, auditoria), configure um read replica:

```yaml
database:
  primary:
    host: postgres-primary.internal
    port: 5432
  readReplica:
    host: postgres-replica.internal
    port: 5432
    # Queries de leitura são automaticamente roteadas para a replica
    routeReadQueries: true
    # Tolerância de lag de replicação antes de redirecionar para primary
    maxReplicationLagMs: 5000
```

---

## Alta Disponibilidade

### PostgreSQL com Patroni (Recomendado para Produção)

Para failover automático, recomendamos **Patroni** com **etcd** como DCS (Distributed Configuration Store):

```
Instância 1 (Primary)  ←──→  etcd cluster (3 nodes)
Instância 2 (Replica)  ←──→
Instância 3 (Replica)  ←──→

HAProxy (VIP) → direciona escrita para Primary, leitura para Replicas
```

Guia de configuração detalhado: [docs/guides/deployment/postgres-ha.md](../deployment/postgres-ha.md).

### AWS RDS / Aurora PostgreSQL

Para instalações na AWS, recomendamos **Aurora PostgreSQL** por:
- Failover automático em < 30 segundos.
- Storage auto-scaling até 128 TB.
- Até 15 réplicas de leitura.
- Backups contínuos com recuperação point-in-time.

```yaml
database:
  host: meu-cluster.cluster-xyz.us-east-1.rds.amazonaws.com
  port: 5432
  name: nexaflow
  user: nexaflow_app
  sslMode: verify-full
  sslRootCert: /etc/ssl/rds-combined-ca-bundle.pem
  # Opcional: endpoint de leitura do Aurora
  readReplica:
    host: meu-cluster.cluster-ro-xyz.us-east-1.rds.amazonaws.com
    routeReadQueries: true
```

---

## Backup e Recuperação

### Backup Automático

O NexaFlow inclui um operador de backup integrado que usa `pg_dump` por padrão:

```yaml
backup:
  enabled: true
  schedule: "0 2 * * *"   # Todo dia às 2h
  retention: 30             # Manter últimos 30 backups
  destination:
    type: s3
    bucket: minha-empresa-nexaflow-backups
    prefix: nexaflow/postgres
    region: us-east-1
  encryption:
    enabled: true
    kmsKeyId: arn:aws:kms:us-east-1:123456789:key/abc-def
```

### Restaurando um Backup

```bash
# Listar backups disponíveis
nexaflow backup list

# Restaurar um backup específico (cria uma instância de recuperação)
nexaflow backup restore backup-20260301-020000 \
  --target-db nexaflow_restore \
  --confirm

# Após validar, promover como banco principal
nexaflow backup promote nexaflow_restore
```

### Recuperação Point-in-Time

Se estiver usando WAL archiving ou AWS Aurora:

```bash
nexaflow backup restore \
  --point-in-time "2026-03-04T15:30:00Z" \
  --target-db nexaflow_pitr
```

---

## Integrações com Bancos Externos

Seus serviços gerenciados pelo NexaFlow podem se conectar a qualquer banco de dados externo. O NexaFlow gerencia as credenciais via o sistema de secrets:

```bash
# Registrar credenciais de banco externo como secret
nexaflow secret create db-producao \
  --namespace meu-projeto \
  --type database \
  --data '{"host": "meu-db.internal", "port": 5432, "user": "app", "password": "***"}'
```

No pipeline, referencie o secret:

```yaml
steps:
  - id: salvar-resultado
    service: meu-servico
    action: save
    secrets:
      - name: db-producao
        mount: DB_CONNECTION
```

O NexaFlow injeta as credenciais como variável de ambiente `DB_CONNECTION_HOST`, `DB_CONNECTION_PORT`, etc.

---

## Monitoramento

### Métricas Prometheus Disponíveis

| Métrica | Tipo | Descrição |
|---|---|---|
| `nexaflow_db_connections_active` | Gauge | Conexões ativas no pool |
| `nexaflow_db_connections_idle` | Gauge | Conexões ociosas no pool |
| `nexaflow_db_query_duration_seconds` | Histogram | Duração das queries por tipo |
| `nexaflow_db_query_errors_total` | Counter | Total de erros por tipo de query |
| `nexaflow_db_transactions_total` | Counter | Transações por resultado (commit/rollback) |

### Alertas Recomendados

```yaml
# prometheus-alerts.yaml
groups:
  - name: nexaflow-database
    rules:
      - alert: NexaFlowDatabaseConnectionPoolExhausted
        expr: nexaflow_db_connections_active / nexaflow_db_connections_max > 0.9
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "Pool de conexões do banco de dados quase esgotado"

      - alert: NexaFlowDatabaseSlowQueries
        expr: histogram_quantile(0.99, nexaflow_db_query_duration_seconds_bucket) > 5
        for: 10m
        labels:
          severity: warning
        annotations:
          summary: "Queries lentas detectadas (P99 > 5s)"
```

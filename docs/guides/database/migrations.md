# Migrações de Banco de Dados

O NexaFlow gerencia seu próprio schema de banco de dados através de migrações versionadas. Este guia explica como as migrações funcionam, como criar migrações para seus serviços e como gerenciar o ciclo de vida do schema em produção.

---

## Sumário

- [Como Funciona o Sistema de Migrações](#como-funciona-o-sistema-de-migrações)
- [Migrações do NexaFlow (Internas)](#migrações-do-nexaflow-internas)
- [Migrações dos Seus Serviços](#migrações-dos-seus-serviços)
- [Estratégias de Migração Zero-Downtime](#estratégias-de-migração-zero-downtime)
- [Rollback de Migrações](#rollback-de-migrações)
- [Boas Práticas](#boas-práticas)

---

## Como Funciona o Sistema de Migrações

O NexaFlow usa a biblioteca [golang-migrate](https://github.com/golang-migrate/migrate) internamente para gerenciar migrações SQL. Cada migração consiste em dois arquivos:

- `{versão}_{descrição}.up.sql` — Aplica a mudança.
- `{versão}_{descrição}.down.sql` — Reverte a mudança.

A versão é um número inteiro de 14 dígitos no formato `YYYYMMDDHHMMSS` (timestamp Unix).

```
migrations/
├── 20250901120000_initial_schema.up.sql
├── 20250901120000_initial_schema.down.sql
├── 20250915093000_add_pipeline_labels.up.sql
├── 20250915093000_add_pipeline_labels.down.sql
└── 20251105140000_audit_table.up.sql
    20251105140000_audit_table.down.sql
```

O estado atual das migrações aplicadas é rastreado na tabela `schema_migrations`.

---

## Migrações do NexaFlow (Internas)

### Execução Automática no Startup

Por padrão, o NexaFlow executa migrações pendentes automaticamente ao iniciar:

```yaml
database:
  autoMigrate: true   # Padrão: true
```

Para ambientes de produção onde você prefere controle manual:

```yaml
database:
  autoMigrate: false
```

Neste caso, execute migrações explicitamente antes de iniciar a nova versão:

```bash
nexaflow db migrate up
```

### Verificando o Status das Migrações

```bash
nexaflow db migrate status
```

```
Banco: nexaflow_db (postgres://nexaflow-prod:5432)

Migração                                  Aplicada Em          Status
─────────────────────────────────────────────────────────────────────
20250901120000_initial_schema             2025-09-01 12:05:33  ✓ aplicada
20250915093000_add_pipeline_labels        2025-09-15 09:35:12  ✓ aplicada
20251105140000_audit_table                2025-11-05 14:03:55  ✓ aplicada
20260122150000_edge_v2_schema             2026-01-22 16:20:01  ✓ aplicada
20260228110000_multi_region_support       pendente
```

### Aplicando Migrações

```bash
# Aplicar todas as migrações pendentes
nexaflow db migrate up

# Aplicar apenas 1 migração por vez
nexaflow db migrate up --steps 1

# Aplicar até uma versão específica
nexaflow db migrate up --to 20260228110000
```

---

## Migrações dos Seus Serviços

Se suas aplicações gerenciadas pelo NexaFlow também precisam de migrações de banco de dados, o NexaFlow pode orquestrar esse processo como parte do ciclo de deploy.

### Definindo Comandos de Migração no Serviço

```yaml
# service.yaml
apiVersion: nexaflow.io/v3
kind: Service
metadata:
  name: minha-api
  namespace: producao

spec:
  image: minha-org/minha-api:v2.5.0
  port: 3000

  lifecycle:
    # Executado antes de cada deploy da nova versão
    preDeploy:
      command: ["node", "scripts/migrate.js", "up"]
      timeout: 5m
      # Se falhar, o deploy é cancelado
      failOnError: true

    # Executado após rollback
    postRollback:
      command: ["node", "scripts/migrate.js", "down", "--steps", "1"]
      timeout: 5m
```

### Usando o Plugin de Migração Nativo

O NexaFlow oferece integração nativa com as principais ferramentas de migração:

```yaml
spec:
  migrations:
    enabled: true
    tool: flyway    # flyway | liquibase | golang-migrate | prisma | alembic | rails
    configFile: /app/flyway.conf
    secretRef: db-producao  # Secret com credenciais do banco da aplicação
    # A migração é executada automaticamente antes de cada deploy
    runOnDeploy: true
    timeout: 10m
```

#### Ferramentas Suportadas

| Ferramenta | Linguagens | Configuração |
|---|---|---|
| Flyway | Java, Kotlin, Scala | `flyway.conf` |
| Liquibase | JVM | `liquibase.properties` |
| golang-migrate | Go | Diretório de arquivos SQL |
| Prisma Migrate | Node.js/TypeScript | `schema.prisma` |
| Alembic | Python (SQLAlchemy) | `alembic.ini` |
| Rails Migrations | Ruby | `db/migrate/*.rb` |
| Goose | Go | Diretório de arquivos SQL |

---

## Estratégias de Migração Zero-Downtime

Para sistemas que requerem alta disponibilidade, siga estas estratégias ao realizar migrações de schema:

### Expand-Contract (Recomendada)

Divide alterações incompatíveis em 3 releases:

**Release N (Expand)**:
- Adiciona a nova coluna/tabela como opcional.
- A aplicação escreve para a estrutura antiga E nova.

**Release N+1 (Migrate)**:
- Migra os dados existentes para o novo formato.
- A aplicação lê preferencialmente da nova estrutura.

**Release N+2 (Contract)**:
- Remove a estrutura antiga.
- A aplicação usa apenas a nova estrutura.

**Exemplo — Renomeando coluna `user_name` para `username`:**

```sql
-- Release N: Expand
ALTER TABLE users ADD COLUMN username VARCHAR(255);
-- Application: writes to both user_name and username

-- Release N+1: Migrate data
UPDATE users SET username = user_name WHERE username IS NULL;
ALTER TABLE users ALTER COLUMN username SET NOT NULL;
-- Application: reads username, writes to both

-- Release N+2: Contract
ALTER TABLE users DROP COLUMN user_name;
-- Application: uses only username
```

### Migrações Compatíveis vs Incompatíveis

| Operação | Compatível com Zero-Downtime |
|---|---|
| Adicionar coluna nullable | ✓ Sim |
| Adicionar coluna com default | ✓ Sim |
| Adicionar tabela | ✓ Sim |
| Adicionar índice (CONCURRENTLY) | ✓ Sim |
| Remover coluna | ✗ Não — use Expand-Contract |
| Renomear coluna | ✗ Não — use Expand-Contract |
| Alterar tipo de coluna | ✗ Não — use Expand-Contract |
| Adicionar constraint NOT NULL | ✗ Não — adicione com CHECK primeiro |

### Adicionando Índices sem Travamento

```sql
-- Em vez de (trava a tabela):
CREATE INDEX idx_runs_pipeline_id ON runs(pipeline_id);

-- Use CONCURRENTLY (não trava):
CREATE INDEX CONCURRENTLY idx_runs_pipeline_id ON runs(pipeline_id);
```

> **Nota**: `CREATE INDEX CONCURRENTLY` não pode ser executado dentro de uma transação. Configure sua ferramenta de migração para executar fora de transação quando necessário.

---

## Rollback de Migrações

### Rollback das Migrações do NexaFlow

```bash
# Reverter a última migração aplicada
nexaflow db migrate down --steps 1

# Reverter até uma versão específica
nexaflow db migrate down --to 20260122150000

# Ver o SQL que seria executado (dry-run)
nexaflow db migrate down --steps 1 --dry-run
```

> **Atenção**: Nem toda migração é reversível. Migrações que deletam dados (`DROP TABLE`, `DROP COLUMN`, `DELETE`) geralmente não têm `down.sql` significativo. Sempre faça backup antes de reverter.

### Rollback com Backup Automático

Configure backups automáticos antes de cada migração:

```yaml
database:
  migration:
    backupBeforeMigrate: true
    backupDestination: s3://meus-backups/pre-migration/
```

---

## Boas Práticas

### ✓ Faça

- **Teste migrações em staging** com uma cópia dos dados de produção antes de aplicar em prod.
- **Use transações** nas migrações sempre que possível para garantir atomicidade.
- **Adicione migrações de `down`** para facilitar rollbacks durante o desenvolvimento.
- **Documente cada migração** com um comentário descrevendo o motivo da mudança.
- **Monitore o tempo de execução** — migrações longas podem causar timeouts de conexão.

### ✗ Evite

- **Nunca edite uma migração já aplicada** em qualquer ambiente compartilhado.
- **Evite migrações que travem tabelas grandes** em produção — use operações não-bloqueantes.
- **Não execute migrações manualmente** sem registrá-las no sistema de versionamento.
- **Não misture DDL e DML** em uma mesma migração quando possível — separe em duas.

### Template de Migração

```sql
-- migrations/20260305120000_add_pipeline_tags.up.sql
-- Adiciona suporte a tags em pipelines para facilitar filtragem e organização.
-- Relacionado: NEP-0042, PR #1337

BEGIN;

ALTER TABLE core.pipelines
  ADD COLUMN tags JSONB NOT NULL DEFAULT '[]'::jsonb;

CREATE INDEX CONCURRENTLY idx_pipelines_tags
  ON core.pipelines USING GIN (tags);

COMMENT ON COLUMN core.pipelines.tags IS 'Array de tags para classificação do pipeline';

COMMIT;
```

```sql
-- migrations/20260305120000_add_pipeline_tags.down.sql
BEGIN;

DROP INDEX IF EXISTS core.idx_pipelines_tags;
ALTER TABLE core.pipelines DROP COLUMN IF EXISTS tags;

COMMIT;
```

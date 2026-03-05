# REST API — Endpoints

Referência completa de todos os endpoints da REST API v3 do NexaFlow.

> URL base: `https://nexaflow.empresa.com/api/v3`

---

## Sumário

- [Pipelines](#pipelines)
- [Pipeline Runs](#pipeline-runs)
- [Serviços](#serviços)
- [Namespaces](#namespaces)
- [Filas](#filas)
- [Secrets](#secrets)
- [Usuários](#usuários)

---

## Pipelines

### Listar pipelines

```http
GET /pipelines
```

**Query Parameters:**

| Parâmetro | Tipo | Descrição |
|---|---|---|
| `namespace` | string | Filtrar por namespace |
| `status` | `active`\|`disabled`\|`archived` | Filtrar por status |
| `search` | string | Busca textual no nome e descrição |
| `labels.<key>` | string | Filtrar por label |
| `limit` | integer | Itens por página (padrão: 20, máx: 200) |
| `cursor` | string | Cursor de paginação |

**Exemplo de resposta:**

```json
{
  "data": [
    {
      "id": "pip_01HXYZ...",
      "name": "processar-pedidos",
      "namespace": "producao",
      "description": "Pipeline de processamento de pedidos de e-commerce",
      "status": "active",
      "version": 3,
      "labels": {
        "team": "backend",
        "env": "production"
      },
      "stats": {
        "totalRuns": 15234,
        "successRate": 99.7,
        "avgDurationMs": 623,
        "lastRunAt": "2026-03-05T10:30:00Z",
        "lastRunStatus": "succeeded"
      },
      "createdAt": "2025-10-01T09:00:00Z",
      "updatedAt": "2026-02-15T14:23:11Z"
    }
  ],
  "pagination": {
    "total": 47,
    "limit": 20,
    "hasNextPage": true,
    "nextCursor": "eyJpZCI6InBpcF8wMUhaIn0="
  }
}
```

---

### Obter pipeline

```http
GET /pipelines/{name}?namespace={namespace}
```

**Path Parameters:**

| Parâmetro | Tipo | Descrição |
|---|---|---|
| `name` | string | Nome do pipeline |

**Query Parameters:**

| Parâmetro | Tipo | Descrição |
|---|---|---|
| `namespace` | string | **Obrigatório.** Namespace do pipeline |
| `version` | integer | Versão específica (padrão: latest) |

---

### Criar pipeline

```http
POST /pipelines
```

**Body (application/yaml ou application/json):**

```yaml
apiVersion: nexaflow.io/v3
kind: Pipeline
metadata:
  name: meu-pipeline
  namespace: meu-projeto
spec:
  description: "Descrição do pipeline"
  steps:
    - id: step-1
      name: "Primeiro Step"
      service: meu-servico
      action: processar
      timeout: 30s
```

**Resposta:** `201 Created` com o objeto do pipeline criado.

---

### Atualizar pipeline

```http
PUT /pipelines/{name}
```

Substitui completamente a definição do pipeline. Uma nova versão é criada automaticamente.

```http
PATCH /pipelines/{name}
```

Atualiza campos específicos (labels, descrição, status). Não cria nova versão.

---

### Deletar pipeline

```http
DELETE /pipelines/{name}?namespace={namespace}
```

> **Atenção**: Pipelines com execuções ativas não podem ser deletados. Use `?force=true` para cancelar execuções em andamento antes de deletar.

---

### Executar pipeline

```http
POST /pipelines/{name}/runs
```

**Body:**

```json
{
  "namespace": "producao",
  "input": {
    "pedido_id": "PED-001",
    "cliente_id": "CLT-42"
  },
  "labels": {
    "triggered-by": "manual"
  },
  "options": {
    "timeout": "10m",
    "priority": "high"
  }
}
```

**Resposta:**

```json
{
  "runId": "run_01HXYZ...",
  "pipelineName": "processar-pedidos",
  "namespace": "producao",
  "status": "queued",
  "startedAt": null,
  "createdAt": "2026-03-05T10:35:00Z"
}
```

---

### Validar pipeline

```http
POST /pipelines/validate
```

Valida a sintaxe e a semântica de uma definição de pipeline sem persistir.

**Body:** Definição completa do pipeline (YAML ou JSON).

**Resposta:**

```json
{
  "valid": false,
  "errors": [
    {
      "path": "spec.steps[2].dependsOn[0]",
      "code": "STEP_REFERENCE_NOT_FOUND",
      "message": "Step 'step-inexistente' referenciado em 'dependsOn' não existe neste pipeline"
    }
  ],
  "warnings": [
    {
      "path": "spec.steps[0]",
      "code": "NO_RETRY_CONFIGURED",
      "message": "Step sem retry configurado pode causar falhas não recuperáveis"
    }
  ]
}
```

---

## Pipeline Runs

### Listar execuções

```http
GET /runs
```

**Query Parameters:**

| Parâmetro | Tipo | Descrição |
|---|---|---|
| `pipeline` | string | Filtrar por pipeline |
| `namespace` | string | Filtrar por namespace |
| `status` | string | `queued`, `running`, `succeeded`, `failed`, `cancelled`, `timeout` |
| `triggeredBy` | string | `manual`, `queue`, `schedule`, `api` |
| `createdAfter` | ISO 8601 | Data de início mínima |
| `createdBefore` | ISO 8601 | Data de início máxima |

---

### Obter execução

```http
GET /runs/{runId}
```

**Resposta:**

```json
{
  "id": "run_01HXYZ...",
  "pipelineName": "processar-pedidos",
  "pipelineVersion": 3,
  "namespace": "producao",
  "status": "succeeded",
  "input": { "pedido_id": "PED-001" },
  "output": { "resultado": "processado", "frete": 15.90 },
  "startedAt": "2026-03-05T10:35:01Z",
  "finishedAt": "2026-03-05T10:35:01Z",
  "durationMs": 623,
  "steps": [
    {
      "id": "validar",
      "status": "succeeded",
      "startedAt": "2026-03-05T10:35:01.050Z",
      "finishedAt": "2026-03-05T10:35:01.098Z",
      "durationMs": 48,
      "attempts": 1
    },
    {
      "id": "enriquecer",
      "status": "succeeded",
      "startedAt": "2026-03-05T10:35:01.100Z",
      "finishedAt": "2026-03-05T10:35:01.412Z",
      "durationMs": 312,
      "attempts": 1
    }
  ],
  "triggeredBy": "api",
  "labels": { "triggered-by": "manual" }
}
```

---

### Obter logs de execução

```http
GET /runs/{runId}/logs
```

**Query Parameters:**

| Parâmetro | Tipo | Descrição |
|---|---|---|
| `stepId` | string | Filtrar logs de um step específico |
| `level` | `trace`\|`debug`\|`info`\|`warn`\|`error` | Nível mínimo de log |
| `since` | ISO 8601 | Logs após este timestamp |
| `limit` | integer | Número de linhas (padrão: 1000) |

---

### Cancelar execução

```http
POST /runs/{runId}/cancel
```

Cancela uma execução em andamento. Steps já iniciados podem continuar até atingir seu timeout individual.

---

### Reiniciar execução (retry)

```http
POST /runs/{runId}/retry
```

**Body (opcional):**

```json
{
  "fromStep": "enriquecer",
  "input": null
}
```

Se `fromStep` for especificado, o pipeline reinicia a partir desse step, reutilizando os outputs dos steps anteriores bem-sucedidos.

---

## Serviços

### Listar serviços

```http
GET /services?namespace={namespace}
```

### Registrar serviço

```http
POST /services
```

```json
{
  "name": "minha-api",
  "namespace": "meu-projeto",
  "image": "minha-org/minha-api:v1.0.0",
  "port": 3000,
  "replicas": 2,
  "resources": {
    "cpu": "500m",
    "memory": "512Mi"
  },
  "healthCheck": {
    "path": "/health",
    "intervalSeconds": 15,
    "timeoutSeconds": 5
  }
}
```

### Fazer deploy de nova versão

```http
POST /services/{name}/deploy
```

```json
{
  "namespace": "producao",
  "image": "minha-org/minha-api:v1.1.0",
  "strategy": "rolling",
  "annotations": {
    "nexaflow.io/git-sha": "abc1234",
    "nexaflow.io/deployed-by": "github-actions"
  }
}
```

### Escalar serviço

```http
PATCH /services/{name}/scale
```

```json
{
  "namespace": "producao",
  "replicas": 5
}
```

---

## Namespaces

### Listar namespaces

```http
GET /namespaces
```

### Criar namespace

```http
POST /namespaces
```

```json
{
  "name": "meu-projeto",
  "description": "Ambiente de desenvolvimento do time X",
  "labels": {
    "team": "backend",
    "cost-center": "CC-001"
  },
  "resourceQuota": {
    "maxPipelines": 50,
    "maxServices": 20,
    "maxConcurrentRuns": 100
  }
}
```

---

## Filas

### Publicar mensagem

```http
POST /queues/{name}/messages
```

```json
{
  "namespace": "producao",
  "data": {
    "evento": "novo_pedido",
    "payload": { "pedido_id": "PED-003" }
  },
  "metadata": {
    "contentType": "application/json",
    "priority": 5,
    "ttlSeconds": 3600
  }
}
```

### Obter métricas da fila

```http
GET /queues/{name}/stats?namespace={namespace}
```

```json
{
  "name": "pedidos-entrada",
  "namespace": "producao",
  "depth": 142,
  "processingRate": 23.5,
  "avgWaitTimeMs": 1234,
  "oldestMessageAge": "00:01:45",
  "consumers": 3
}
```

---

## Secrets

### Criar secret

```http
POST /secrets
```

```json
{
  "name": "api-key-stripe",
  "namespace": "producao",
  "type": "opaque",
  "data": {
    "STRIPE_SECRET_KEY": "sk_live_..."
  },
  "description": "Chave da API do Stripe para pagamentos"
}
```

> Os valores são criptografados em repouso. O valor nunca é retornado após a criação.

### Listar secrets (sem valores)

```http
GET /secrets?namespace={namespace}
```

---

## Usuários

### Listar usuários

```http
GET /users
```

Requer role `admin` ou `operator`.

### Convidar usuário

```http
POST /users/invite
```

```json
{
  "email": "novo@empresa.com",
  "name": "João Silva",
  "role": "developer",
  "namespaces": ["meu-projeto", "staging"]
}
```

### Atualizar role de usuário

```http
PATCH /users/{userId}/role
```

```json
{
  "role": "operator"
}
```

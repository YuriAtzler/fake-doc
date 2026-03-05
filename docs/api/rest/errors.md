# REST API — Erros

Referência completa de todos os códigos de erro da API REST v3 do NexaFlow, com descrições, causas comuns e como resolvê-los.

---

## Formato de Erro

Todos os erros seguem o formato JSON abaixo:

```json
{
  "error": {
    "code": "CODIGO_DO_ERRO",
    "message": "Mensagem legível por humanos descrevendo o problema",
    "details": {},
    "requestId": "req_01HXYZ...",
    "documentation": "https://docs.nexaflow.io/api/errors#CODIGO_DO_ERRO"
  }
}
```

O campo `details` contém informações adicionais específicas de cada tipo de erro.

---

## Erros 4xx — Erros do Cliente

### 400 Bad Request

#### `INVALID_JSON`
O corpo da requisição não é um JSON válido.

```json
{
  "error": {
    "code": "INVALID_JSON",
    "message": "O corpo da requisição não é um JSON válido",
    "details": {
      "offset": 142,
      "context": "...\"name\": invalid_value..."
    }
  }
}
```

**Solução**: Verifique a sintaxe do JSON enviado.

---

#### `INVALID_YAML`
O corpo da requisição contém YAML inválido.

```json
{
  "error": {
    "code": "INVALID_YAML",
    "message": "Erro de parsing YAML na linha 15: indentação inválida",
    "details": {
      "line": 15,
      "column": 4,
      "snippet": "    steps:\n      - id: step"
    }
  }
}
```

---

#### `VALIDATION_ERROR`
O schema do recurso enviado é inválido. `details.violations` lista todos os campos inválidos.

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "A definição do pipeline contém erros de validação",
    "details": {
      "violations": [
        {
          "field": "spec.steps[0].timeout",
          "code": "INVALID_DURATION",
          "message": "Formato de duração inválido. Use formatos como '30s', '5m', '2h'"
        },
        {
          "field": "spec.steps[1].dependsOn[0]",
          "code": "STEP_NOT_FOUND",
          "message": "Step 'step-inexistente' referenciado em dependsOn não existe"
        }
      ]
    }
  }
}
```

---

#### `MISSING_REQUIRED_PARAMETER`
Um parâmetro obrigatório não foi fornecido.

```json
{
  "error": {
    "code": "MISSING_REQUIRED_PARAMETER",
    "message": "Parâmetro obrigatório 'namespace' não foi fornecido",
    "details": {
      "parameter": "namespace",
      "location": "query"
    }
  }
}
```

---

#### `INVALID_PARAMETER_VALUE`
Um parâmetro foi fornecido com valor inválido.

```json
{
  "error": {
    "code": "INVALID_PARAMETER_VALUE",
    "message": "Valor inválido para o parâmetro 'limit'",
    "details": {
      "parameter": "limit",
      "value": "999999",
      "constraint": "Deve ser um inteiro entre 1 e 200"
    }
  }
}
```

---

### 401 Unauthorized

#### `MISSING_TOKEN`
Nenhum token de autenticação foi fornecido.

```json
{
  "error": {
    "code": "MISSING_TOKEN",
    "message": "Autenticação necessária. Forneça um Bearer token no header Authorization"
  }
}
```

---

#### `INVALID_TOKEN`
O token fornecido é inválido ou malformado.

---

#### `TOKEN_EXPIRED`
O token de acesso expirou. Use o refresh token para obter um novo.

```json
{
  "error": {
    "code": "TOKEN_EXPIRED",
    "message": "O token de acesso expirou",
    "details": {
      "expiredAt": "2026-03-05T10:20:00Z",
      "refreshEndpoint": "/api/v3/auth/refresh"
    }
  }
}
```

**Solução**: Faça uma requisição `POST /api/v3/auth/refresh` com o refresh token.

---

#### `TOKEN_REVOKED`
O token foi revogado manualmente antes de expirar.

---

#### `INVALID_API_KEY`
A API Key fornecida não existe, foi desativada ou expirou.

```json
{
  "error": {
    "code": "INVALID_API_KEY",
    "message": "A API Key fornecida é inválida ou expirou",
    "details": {
      "hint": "Verifique se a chave está correta e não foi revogada"
    }
  }
}
```

---

### 403 Forbidden

#### `INSUFFICIENT_PERMISSIONS`
O token é válido, mas o usuário não tem permissão para a ação solicitada.

```json
{
  "error": {
    "code": "INSUFFICIENT_PERMISSIONS",
    "message": "Permissão negada: 'pipeline:delete' no namespace 'producao'",
    "details": {
      "action": "pipeline:delete",
      "resource": "pipeline",
      "resourceName": "processar-pedidos",
      "namespace": "producao",
      "requiredRole": "developer",
      "userRole": "viewer"
    }
  }
}
```

---

#### `NAMESPACE_ACCESS_DENIED`
O usuário não tem acesso ao namespace especificado.

---

### 404 Not Found

#### `PIPELINE_NOT_FOUND`

```json
{
  "error": {
    "code": "PIPELINE_NOT_FOUND",
    "message": "Pipeline 'processar-pedidos' não encontrado no namespace 'producao'",
    "details": {
      "name": "processar-pedidos",
      "namespace": "producao"
    }
  }
}
```

---

#### `RUN_NOT_FOUND`
A execução especificada não existe.

#### `SERVICE_NOT_FOUND`
O serviço especificado não existe.

#### `NAMESPACE_NOT_FOUND`
O namespace especificado não existe.

#### `SECRET_NOT_FOUND`
O secret especificado não existe ou o usuário não tem permissão para visualizá-lo.

---

### 409 Conflict

#### `PIPELINE_ALREADY_EXISTS`
Já existe um pipeline com o mesmo nome no namespace.

```json
{
  "error": {
    "code": "PIPELINE_ALREADY_EXISTS",
    "message": "Já existe um pipeline chamado 'processar-pedidos' no namespace 'producao'",
    "details": {
      "existingId": "pip_01HXYZ...",
      "createdAt": "2025-10-01T09:00:00Z",
      "hint": "Use PUT para atualizar o pipeline existente"
    }
  }
}
```

---

#### `SERVICE_ALREADY_EXISTS`
Já existe um serviço com o mesmo nome.

#### `NAMESPACE_ALREADY_EXISTS`
Já existe um namespace com o mesmo nome.

---

#### `PIPELINE_HAS_ACTIVE_RUNS`
O pipeline não pode ser deletado porque possui execuções em andamento.

```json
{
  "error": {
    "code": "PIPELINE_HAS_ACTIVE_RUNS",
    "message": "O pipeline possui 3 execuções ativas e não pode ser deletado",
    "details": {
      "activeRunIds": ["run_01A...", "run_01B...", "run_01C..."],
      "hint": "Aguarde as execuções finalizarem ou use ?force=true para cancelá-las"
    }
  }
}
```

---

#### `OPTIMISTIC_LOCK_CONFLICT`
O recurso foi modificado por outra requisição desde que foi lido. Use o ETag para controle de concorrência.

```json
{
  "error": {
    "code": "OPTIMISTIC_LOCK_CONFLICT",
    "message": "O recurso foi modificado por outra requisição. Tente novamente.",
    "details": {
      "currentVersion": "5",
      "yourVersion": "3",
      "hint": "Leia o recurso novamente antes de atualizar"
    }
  }
}
```

---

### 422 Unprocessable Entity

#### `CIRCULAR_DEPENDENCY`
O pipeline contém dependências circulares entre steps (é um grafo com ciclo, não um DAG).

```json
{
  "error": {
    "code": "CIRCULAR_DEPENDENCY",
    "message": "Dependência circular detectada no pipeline",
    "details": {
      "cycle": ["step-a", "step-b", "step-c", "step-a"]
    }
  }
}
```

---

#### `SERVICE_NOT_ACCESSIBLE`
Um serviço referenciado no pipeline existe mas não está acessível (sem réplicas ativas).

---

#### `RESOURCE_QUOTA_EXCEEDED`
O namespace atingiu o limite de recursos configurado.

```json
{
  "error": {
    "code": "RESOURCE_QUOTA_EXCEEDED",
    "message": "O namespace 'meu-projeto' atingiu o limite máximo de pipelines",
    "details": {
      "resource": "pipelines",
      "current": 50,
      "limit": 50,
      "hint": "Contate um administrador para aumentar a quota ou delete pipelines não utilizados"
    }
  }
}
```

---

### 429 Too Many Requests

#### `RATE_LIMIT_EXCEEDED`

```json
{
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "Limite de requisições excedido",
    "details": {
      "limit": 1000,
      "window": "60s",
      "resetAt": "2026-03-05T10:36:00Z",
      "retryAfter": 42
    }
  }
}
```

---

## Erros 5xx — Erros do Servidor

### 500 Internal Server Error

#### `INTERNAL_ERROR`
Erro interno não esperado. O `requestId` pode ser usado para consultar os logs do suporte.

```json
{
  "error": {
    "code": "INTERNAL_ERROR",
    "message": "Ocorreu um erro interno inesperado",
    "details": {
      "requestId": "req_01HXYZ...",
      "hint": "Se o problema persistir, contate o suporte com este requestId"
    }
  }
}
```

---

### 503 Service Unavailable

#### `SERVICE_UNAVAILABLE`
O sistema está em manutenção ou com sobrecarga temporária.

```json
{
  "error": {
    "code": "SERVICE_UNAVAILABLE",
    "message": "O serviço está temporariamente indisponível",
    "details": {
      "retryAfter": 30,
      "maintenanceWindow": {
        "start": "2026-03-05T02:00:00Z",
        "end": "2026-03-05T03:00:00Z"
      }
    }
  }
}
```

---

## Lidando com Erros no Cliente

### Estratégia de Retry Recomendada

```typescript
async function apiRequest(url: string, options: RequestInit, maxRetries = 3) {
  for (let attempt = 1; attempt <= maxRetries; attempt++) {
    const response = await fetch(url, options);

    if (response.ok) return response.json();

    const error = await response.json();

    // Não tentar novamente para erros 4xx (exceto 429)
    if (response.status >= 400 && response.status < 500 && response.status !== 429) {
      throw new NexaFlowAPIError(error);
    }

    // Para 429 e 5xx, usar o Retry-After ou backoff exponencial
    if (attempt < maxRetries) {
      const retryAfter = response.headers.get("Retry-After");
      const delay = retryAfter
        ? parseInt(retryAfter) * 1000
        : Math.min(1000 * 2 ** (attempt - 1), 30000);

      await new Promise(resolve => setTimeout(resolve, delay));
    } else {
      throw new NexaFlowAPIError(error);
    }
  }
}
```

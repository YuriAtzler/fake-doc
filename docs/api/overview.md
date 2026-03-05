# API — Visão Geral

O NexaFlow expõe duas interfaces de API principais: uma **REST API** para operações CRUD e gerenciamento de recursos, e uma **GraphQL API** para consultas flexíveis e subscriptions em tempo real.

---

## Sumário

- [Endpoints Base](#endpoints-base)
- [Autenticação](#autenticação)
- [Versionamento da API](#versionamento-da-api)
- [Paginação](#paginação)
- [Filtros e Ordenação](#filtros-e-ordenação)
- [Rate Limiting](#rate-limiting)
- [Erros](#erros)
- [OpenAPI / Swagger](#openapi--swagger)
- [SDKs Disponíveis](#sdks-disponíveis)

---

## Endpoints Base

| API | URL | Descrição |
|---|---|---|
| REST v3 | `https://nexaflow.empresa.com/api/v3` | API REST principal |
| GraphQL | `https://nexaflow.empresa.com/graphql` | API GraphQL |
| WebSocket | `wss://nexaflow.empresa.com/ws` | Eventos em tempo real |
| Métricas | `https://nexaflow.empresa.com/metrics` | Prometheus metrics |
| Healthcheck | `https://nexaflow.empresa.com/healthz` | Status da plataforma |

---

## Autenticação

Todas as requisições à API requerem autenticação via Bearer Token no header `Authorization`:

```http
Authorization: Bearer <token>
```

O token pode ser obtido de três formas:

### 1. Login de Usuário

```bash
curl -X POST https://nexaflow.empresa.com/api/v3/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email": "dev@empresa.com", "password": "senha"}'
```

**Resposta:**
```json
{
  "accessToken": "eyJhbGciOiJSUzI1NiJ9...",
  "refreshToken": "eyJhbGciOiJSUzI1NiJ9...",
  "expiresIn": 900,
  "tokenType": "Bearer"
}
```

### 2. Client Credentials (Service Account)

```bash
curl -X POST https://nexaflow.empresa.com/api/v3/auth/token \
  -d "grant_type=client_credentials" \
  -d "client_id=sa_01HXYZ..." \
  -d "client_secret=sa_secret_..."
```

### 3. API Key Direta

API Keys podem ser usadas diretamente como Bearer Token sem troca por JWT.

---

## Versionamento da API

A API usa versionamento por prefixo de URL. A versão atual é `v3`. A versão `v2` está em modo de depreciação e será removida na versão 4.0 do NexaFlow.

| Versão | Status | Suporte até |
|---|---|---|
| v3 | Estável (atual) | Indefinido |
| v2 | Depreciada | NexaFlow 4.0 |
| v1 | Removida | — |

Ao usar endpoints depreciados, a resposta inclui o header:
```
Deprecation: true
Sunset: Sat, 01 Jan 2027 00:00:00 GMT
Link: <https://docs.nexaflow.io/migration/v2-to-v3>; rel="deprecation"
```

---

## Paginação

Todos os endpoints de listagem usam paginação baseada em cursor:

**Parâmetros de query:**

| Parâmetro | Tipo | Padrão | Descrição |
|---|---|---|---|
| `limit` | integer | `20` | Itens por página (máx: 200) |
| `cursor` | string | — | Cursor da próxima página (opaco) |
| `direction` | `asc`\|`desc` | `desc` | Direção da ordenação |

**Exemplo:**

```bash
curl "https://nexaflow.empresa.com/api/v3/pipelines?limit=50&cursor=eyJpZCI6IjEyMyJ9"
```

**Resposta:**
```json
{
  "data": [...],
  "pagination": {
    "total": 342,
    "limit": 50,
    "hasNextPage": true,
    "hasPreviousPage": true,
    "nextCursor": "eyJpZCI6IjE3MyJ9",
    "previousCursor": "eyJpZCI6IjcyIn0="
  }
}
```

---

## Filtros e Ordenação

A maioria dos endpoints de listagem suporta filtros via query string:

```bash
# Filtrar pipelines por namespace e status
GET /api/v3/pipelines?namespace=producao&status=active&labels.env=production

# Filtrar runs por intervalo de tempo
GET /api/v3/runs?createdAfter=2026-03-01T00:00:00Z&createdBefore=2026-03-05T00:00:00Z

# Ordenar por campo específico
GET /api/v3/pipelines?sort=createdAt&direction=asc
```

### Filtros Avançados (LQL)

Para consultas mais complexas, use a **NexaFlow Query Language (NQL)**:

```bash
GET /api/v3/runs?nql=pipeline.name%3D"processar-pedidos" AND status IN ["failed","timeout"] AND duration > 30000
```

Sintaxe NQL:
- Comparadores: `=`, `!=`, `>`, `>=`, `<`, `<=`, `IN`, `NOT IN`, `CONTAINS`, `STARTS_WITH`
- Operadores lógicos: `AND`, `OR`, `NOT`
- Tipos: strings (`"texto"`), números (`42`), arrays (`[1, 2, 3]`), booleanos (`true/false`)

---

## Rate Limiting

A API aplica rate limiting por token de autenticação:

| Tipo | Limite Padrão | Burst |
|---|---|---|
| Usuário autenticado | 1000 req/min | 200 |
| API Key | 5000 req/min | 500 |
| Service Account | 10000 req/min | 1000 |

Headers de rate limit são incluídos em todas as respostas:

```http
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 847
X-RateLimit-Reset: 1741132860
X-RateLimit-Policy: "1000;w=60"
```

Ao exceder o limite, a API retorna `429 Too Many Requests` com o header `Retry-After`.

---

## Erros

A API usa um formato padronizado para erros:

```json
{
  "error": {
    "code": "PIPELINE_NOT_FOUND",
    "message": "Pipeline 'processar-pedidos' não encontrado no namespace 'producao'",
    "details": {
      "resource": "pipeline",
      "name": "processar-pedidos",
      "namespace": "producao"
    },
    "requestId": "req_01HXYZ...",
    "documentation": "https://docs.nexaflow.io/api/errors#PIPELINE_NOT_FOUND"
  }
}
```

### Códigos HTTP Utilizados

| Código | Situação |
|---|---|
| `200 OK` | Sucesso |
| `201 Created` | Recurso criado |
| `204 No Content` | Sucesso sem corpo (DELETE) |
| `400 Bad Request` | Parâmetros inválidos |
| `401 Unauthorized` | Token ausente ou inválido |
| `403 Forbidden` | Sem permissão para o recurso |
| `404 Not Found` | Recurso não encontrado |
| `409 Conflict` | Conflito (ex: nome já existe) |
| `422 Unprocessable Entity` | Validação de schema falhou |
| `429 Too Many Requests` | Rate limit excedido |
| `500 Internal Server Error` | Erro interno |
| `503 Service Unavailable` | Manutenção ou sobrecarga |

Consulte a [referência completa de erros](./rest/errors.md).

---

## OpenAPI / Swagger

A especificação OpenAPI 3.1 da REST API está disponível em:

- **JSON**: `GET /api/v3/openapi.json`
- **YAML**: `GET /api/v3/openapi.yaml`
- **Swagger UI**: `https://nexaflow.empresa.com/api/v3/docs`
- **Redoc**: `https://nexaflow.empresa.com/api/v3/redoc`

Para download da spec:

```bash
curl https://nexaflow.empresa.com/api/v3/openapi.json \
  -o nexaflow-openapi.json
```

---

## SDKs Disponíveis

| Linguagem | Pacote | Versão |
|---|---|---|
| JavaScript/TypeScript | `@nexaflow/sdk` (npm) | `3.14.2` |
| Python | `nexaflow-sdk` (PyPI) | `3.14.2` |
| Go | `github.com/nexaflow/nexaflow-go` | `v3.14.2` |
| Java | `io.nexaflow:nexaflow-sdk` (Maven) | `3.14.2` |
| Rust | `nexaflow` (crates.io) | `0.1.0` |

Consulte a documentação de cada SDK em [docs/reference/sdk/](../reference/sdk/).

# Autorização e RBAC

O NexaFlow utiliza um sistema de controle de acesso baseado em roles (RBAC — Role-Based Access Control) para gerenciar permissões de usuários, API Keys e serviços sobre os recursos da plataforma.

---

## Sumário

- [Conceitos Fundamentais](#conceitos-fundamentais)
- [Roles Embutidas](#roles-embutidas)
- [Permissões por Recurso](#permissões-por-recurso)
- [Roles Customizadas](#roles-customizadas)
- [Escopos de Namespace](#escopos-de-namespace)
- [Service Accounts](#service-accounts)
- [Políticas de Atributo (ABAC)](#políticas-de-atributo-abac)
- [Exemplos Práticos](#exemplos-práticos)

---

## Conceitos Fundamentais

O modelo RBAC do NexaFlow é composto por quatro elementos:

1. **Subject (Sujeito)**: Quem solicita acesso. Pode ser um `User`, `ApiKey` ou `ServiceAccount`.
2. **Role**: Conjunto nomeado de permissões.
3. **Resource (Recurso)**: O que está sendo acessado: `pipeline`, `service`, `namespace`, `user`, etc.
4. **Action (Ação)**: O que está sendo feito: `create`, `read`, `update`, `delete`, `run`, `deploy`.

Uma **binding** associa um sujeito a uma role, opcionalmente restringida a um namespace.

```
User "dev@empresa.com" → Role "developer" → Namespace "meu-projeto"
```

---

## Roles Embutidas

O NexaFlow vem com 5 roles embutidas que cobrem a maioria dos cenários:

### `admin`

Acesso total a todos os recursos em todos os namespaces, incluindo gerenciamento de usuários e configurações do sistema.

> Use com extrema parcimônia. Nunca atribua a contas de serviço.

### `operator`

Gerencia a infraestrutura da plataforma: serviços, gateways, configurações de sistema. Não gerencia usuários ou billing. Ideal para equipes de SRE/Platform Engineering.

### `developer`

Cria e executa pipelines e serviços dentro de namespaces autorizados. Não pode modificar configurações de sistema ou gerenciar usuários. Role padrão para membros de times de engenharia.

### `viewer`

Acesso somente leitura a todos os recursos dos namespaces autorizados. Útil para stakeholders, Product Managers e auditores.

### `deployer`

Role especializada para sistemas de CI/CD. Pode fazer deploy de serviços e executar pipelines, mas não pode criar ou deletar recursos.

---

## Permissões por Recurso

A tabela abaixo detalha as permissões de cada role embutida:

| Recurso | Ação | admin | operator | developer | viewer | deployer |
|---|---|:---:|:---:|:---:|:---:|:---:|
| `pipeline` | create | ✓ | ✗ | ✓ | ✗ | ✗ |
| `pipeline` | read | ✓ | ✓ | ✓ | ✓ | ✓ |
| `pipeline` | update | ✓ | ✗ | ✓ | ✗ | ✗ |
| `pipeline` | delete | ✓ | ✗ | ✓ | ✗ | ✗ |
| `pipeline` | run | ✓ | ✓ | ✓ | ✗ | ✓ |
| `service` | create | ✓ | ✓ | ✓ | ✗ | ✗ |
| `service` | deploy | ✓ | ✓ | ✓ | ✗ | ✓ |
| `service` | delete | ✓ | ✓ | ✗ | ✗ | ✗ |
| `namespace` | create | ✓ | ✓ | ✗ | ✗ | ✗ |
| `namespace` | delete | ✓ | ✗ | ✗ | ✗ | ✗ |
| `user` | create | ✓ | ✗ | ✗ | ✗ | ✗ |
| `user` | read | ✓ | ✓ | ✗ | ✗ | ✗ |
| `apikey` | create | ✓ | ✓ | ✓ | ✗ | ✗ |
| `secret` | create | ✓ | ✓ | ✓ | ✗ | ✗ |
| `secret` | read | ✓ | ✓ | ✗ | ✗ | ✗ |
| `audit` | read | ✓ | ✓ | ✗ | ✗ | ✗ |
| `settings` | update | ✓ | ✗ | ✗ | ✗ | ✗ |

---

## Roles Customizadas

Para casos que as roles embutidas não cobrem, você pode criar roles customizadas.

### Definição via YAML

```yaml
apiVersion: nexaflow.io/v3
kind: Role
metadata:
  name: pipeline-runner-readonly
  namespace: producao
  description: "Pode executar pipelines existentes mas não modificá-los"

spec:
  rules:
    - resources: ["pipeline", "pipeline/logs", "pipeline/runs"]
      actions: ["read", "run"]
    - resources: ["service"]
      actions: ["read"]
    - resources: ["queue"]
      actions: ["read", "publish"]
```

```bash
nexaflow role apply -f minha-role.yaml
```

### Listando Roles

```bash
nexaflow role list
nexaflow role list --namespace producao
nexaflow role describe pipeline-runner-readonly --namespace producao
```

---

## Escopos de Namespace

Roles podem ser atribuídas em dois escopos:

### Escopo Global

O usuário tem a role em **todos** os namespaces, incluindo os criados no futuro:

```bash
nexaflow role bind \
  --user dev@empresa.com \
  --role developer \
  --scope global
```

### Escopo de Namespace

O usuário tem a role apenas no(s) namespace(s) especificado(s):

```bash
nexaflow role bind \
  --user dev@empresa.com \
  --role developer \
  --namespace projeto-alpha \
  --namespace projeto-beta
```

### Verificando as Permissões de um Usuário

```bash
# Listar todas as role bindings de um usuário
nexaflow user permissions --email dev@empresa.com

# Verificar se um usuário pode executar uma ação específica
nexaflow auth check \
  --user dev@empresa.com \
  --resource pipeline \
  --action run \
  --namespace projeto-alpha
```

Saída:
```
✓ dev@empresa.com pode executar "pipeline:run" no namespace "projeto-alpha"
  Via: Role "developer" (binding: rb-01HXYZ..., escopo: namespace)
```

---

## Service Accounts

Service Accounts são identidades para processos automatizados — bots, sistemas de CI/CD, serviços que precisam interagir com a API NexaFlow.

### Criando uma Service Account

```bash
nexaflow serviceaccount create \
  --name deploy-bot \
  --namespace producao \
  --role deployer \
  --description "Usado pelo GitHub Actions para deploys de produção"
```

```bash
# Gerar credenciais para a service account
nexaflow serviceaccount get-credentials deploy-bot --namespace producao
```

```yaml
# Saída (salve em um secret seguro!)
serviceAccount: deploy-bot
namespace: producao
credentials:
  clientId: sa_01HXYZ...
  clientSecret: sa_secret_abc123...
  tokenEndpoint: https://nexaflow.empresa.com/api/v3/auth/token
```

### Exemplo de Uso em GitHub Actions

```yaml
# .github/workflows/deploy.yml
name: Deploy para Produção

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Autenticar no NexaFlow
        run: |
          TOKEN=$(curl -s -X POST \
            "${{ vars.NEXAFLOW_ENDPOINT }}/api/v3/auth/token" \
            -d "grant_type=client_credentials" \
            -d "client_id=${{ secrets.NEXAFLOW_CLIENT_ID }}" \
            -d "client_secret=${{ secrets.NEXAFLOW_CLIENT_SECRET }}" \
            | jq -r .access_token)
          echo "NEXAFLOW_TOKEN=$TOKEN" >> $GITHUB_ENV

      - name: Deploy do Serviço
        run: |
          curl -X POST \
            "${{ vars.NEXAFLOW_ENDPOINT }}/api/v3/services/meu-servico/deploy" \
            -H "Authorization: Bearer $NEXAFLOW_TOKEN" \
            -d '{"image": "minha-org/meu-servico:${{ github.sha }}"}'
```

---

## Políticas de Atributo (ABAC)

Para controle de acesso mais granular baseado em atributos do recurso (ABAC), use `PolicyRules`:

```yaml
apiVersion: nexaflow.io/v3
kind: PolicyRule
metadata:
  name: restricao-producao
  namespace: producao

spec:
  # Aplica a todos os usuários com role developer
  subjects:
    - kind: Role
      name: developer

  rules:
    # Developers não podem deletar pipelines marcados como "critical"
    - effect: deny
      resources: ["pipeline"]
      actions: ["delete"]
      conditions:
        - attribute: "resource.labels.critical"
          operator: equals
          value: "true"

    # Developers não podem executar pipelines fora do horário comercial
    - effect: deny
      resources: ["pipeline"]
      actions: ["run"]
      conditions:
        - attribute: "request.time.hour"
          operator: notIn
          value: [8, 9, 10, 11, 12, 13, 14, 15, 16, 17]
```

---

## Exemplos Práticos

### Cenário 1: Time de Engenharia com Acesso Restrito a Dev/Staging

```bash
# Time de backend: developer em dev e staging
nexaflow role bind --group "time-backend" --role developer --namespace dev --namespace staging

# Apenas tech leads têm acesso a produção
nexaflow role bind --group "tech-leads-backend" --role developer --namespace producao

# SREs têm acesso de operator em tudo
nexaflow role bind --group "sre" --role operator --scope global
```

### Cenário 2: Acesso de Auditoria para Compliance

```bash
# Criar role customizada de auditoria
cat <<EOF | nexaflow role apply -f -
apiVersion: nexaflow.io/v3
kind: Role
metadata:
  name: auditor
spec:
  rules:
    - resources: ["*"]
      actions: ["read"]
    - resources: ["audit"]
      actions: ["read", "export"]
EOF

# Atribuir ao time de compliance
nexaflow role bind --group "compliance" --role auditor --scope global
```

### Cenário 3: Isolamento Total entre Times

```bash
# Time A: acesso apenas ao namespace deles
nexaflow role bind --group "time-a" --role developer --namespace time-a-workspace

# Time B: acesso apenas ao namespace deles
nexaflow role bind --group "time-b" --role developer --namespace time-b-workspace

# Plataforma: operator em tudo
nexaflow role bind --group "platform" --role operator --scope global
```

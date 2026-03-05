# CI/CD — Integração e Entrega Contínua

Este guia descreve como integrar o NexaFlow nos seus pipelines de CI/CD para automatizar deploys, validação de configurações e execução de testes de integração.

---

## Sumário

- [Visão Geral do Fluxo](#visão-geral-do-fluxo)
- [GitHub Actions](#github-actions)
- [GitLab CI/CD](#gitlab-cicd)
- [Jenkins](#jenkins)
- [ArgoCD (GitOps)](#argocd-gitops)
- [Boas Práticas](#boas-práticas)

---

## Visão Geral do Fluxo

Um pipeline CI/CD típico com NexaFlow segue este fluxo:

```
1. Push de código  →  2. Testes (unit, integration)
                   →  3. Build da imagem Docker
                   →  4. Validação da config NexaFlow
                   →  5. Deploy em Staging
                   →  6. Testes E2E e smoke tests
                   →  7. Aprovação manual (opcional)
                   →  8. Deploy em Produção
                   →  9. Monitoramento pós-deploy
```

---

## GitHub Actions

### Workflow Completo de Deploy

```yaml
# .github/workflows/deploy.yml
name: Build, Test e Deploy

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}
  NEXAFLOW_ENDPOINT: ${{ vars.NEXAFLOW_STAGING_ENDPOINT }}

jobs:
  # ──────────────────────────────────────────
  # 1. Testes
  # ──────────────────────────────────────────
  test:
    name: Testes
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_PASSWORD: testpassword
          POSTGRES_DB: testdb
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5

    steps:
      - uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: "22"
          cache: "npm"

      - name: Instalar dependências
        run: npm ci

      - name: Testes unitários
        run: npm run test:unit -- --coverage

      - name: Testes de integração
        run: npm run test:integration
        env:
          DATABASE_URL: postgresql://postgres:testpassword@localhost:5432/testdb

      - name: Upload de cobertura
        uses: codecov/codecov-action@v4
        with:
          token: ${{ secrets.CODECOV_TOKEN }}

  # ──────────────────────────────────────────
  # 2. Build da Imagem
  # ──────────────────────────────────────────
  build:
    name: Build
    needs: test
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    outputs:
      image-tag: ${{ steps.meta.outputs.version }}

    steps:
      - uses: actions/checkout@v4

      - name: Setup Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Login no Container Registry
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Extrair metadados da imagem
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
          tags: |
            type=ref,event=branch
            type=ref,event=pr
            type=semver,pattern={{version}}
            type=sha,prefix=,format=short

      - name: Build e Push
        uses: docker/build-push-action@v5
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
          provenance: true
          sbom: true

  # ──────────────────────────────────────────
  # 3. Validar Config NexaFlow
  # ──────────────────────────────────────────
  validate-config:
    name: Validar Config NexaFlow
    needs: build
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: Instalar NexaFlow CLI
        run: |
          curl -fsSL https://releases.nexaflow.io/install-cli.sh | bash
          nexaflow version

      - name: Autenticar na CLI
        run: nexaflow auth login --api-key ${{ secrets.NEXAFLOW_API_KEY }}
        env:
          NEXAFLOW_ENDPOINT: ${{ vars.NEXAFLOW_STAGING_ENDPOINT }}

      - name: Validar definições de pipelines
        run: |
          for file in nexaflow/pipelines/*.yaml; do
            echo "Validando $file..."
            nexaflow pipeline validate -f "$file"
          done

      - name: Validar definições de serviços
        run: |
          for file in nexaflow/services/*.yaml; do
            nexaflow service validate -f "$file"
          done

  # ──────────────────────────────────────────
  # 4. Deploy em Staging
  # ──────────────────────────────────────────
  deploy-staging:
    name: Deploy Staging
    needs: [build, validate-config]
    runs-on: ubuntu-latest
    environment: staging
    if: github.ref == 'refs/heads/main'

    steps:
      - uses: actions/checkout@v4

      - name: Instalar NexaFlow CLI
        run: curl -fsSL https://releases.nexaflow.io/install-cli.sh | bash

      - name: Autenticar
        run: nexaflow auth login --api-key ${{ secrets.NEXAFLOW_STAGING_API_KEY }}
        env:
          NEXAFLOW_ENDPOINT: ${{ vars.NEXAFLOW_STAGING_ENDPOINT }}

      - name: Atualizar imagem do serviço
        run: |
          nexaflow service deploy minha-api \
            --namespace staging \
            --image ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:${{ needs.build.outputs.image-tag }} \
            --wait \
            --timeout 5m

      - name: Aplicar atualizações de pipeline
        run: |
          nexaflow pipeline apply -f nexaflow/pipelines/ \
            --namespace staging

      - name: Smoke Tests
        run: |
          nexaflow pipeline run smoke-test \
            --namespace staging \
            --wait \
            --timeout 2m

  # ──────────────────────────────────────────
  # 5. Deploy em Produção (com aprovação)
  # ──────────────────────────────────────────
  deploy-production:
    name: Deploy Produção
    needs: deploy-staging
    runs-on: ubuntu-latest
    environment: production   # Requer aprovação manual no GitHub
    if: github.ref == 'refs/heads/main'

    steps:
      - uses: actions/checkout@v4

      - name: Instalar NexaFlow CLI
        run: curl -fsSL https://releases.nexaflow.io/install-cli.sh | bash

      - name: Autenticar
        run: nexaflow auth login --api-key ${{ secrets.NEXAFLOW_PROD_API_KEY }}
        env:
          NEXAFLOW_ENDPOINT: ${{ vars.NEXAFLOW_PROD_ENDPOINT }}

      - name: Deploy Canary (10% do tráfego)
        run: |
          nexaflow service deploy minha-api \
            --namespace producao \
            --image ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:${{ needs.build.outputs.image-tag }} \
            --strategy canary \
            --canary-weight 10 \
            --wait

      - name: Monitorar canary por 5 minutos
        run: |
          nexaflow service monitor minha-api \
            --namespace producao \
            --duration 5m \
            --fail-on-error-rate 1.0

      - name: Promover para 100%
        run: |
          nexaflow service promote minha-api \
            --namespace producao \
            --confirm
```

---

## GitLab CI/CD

```yaml
# .gitlab-ci.yml
stages:
  - test
  - build
  - validate
  - deploy-staging
  - deploy-production

variables:
  NEXAFLOW_VERSION: "3.14.2"
  NEXAFLOW_CLI_URL: "https://releases.nexaflow.io/${NEXAFLOW_VERSION}/nexaflow-cli-linux-amd64"

.install-cli: &install-cli
  before_script:
    - curl -fsSL ${NEXAFLOW_CLI_URL} -o /usr/local/bin/nexaflow
    - chmod +x /usr/local/bin/nexaflow
    - nexaflow auth login --api-key $NEXAFLOW_API_KEY

test:unit:
  stage: test
  image: node:22-alpine
  script:
    - npm ci
    - npm run test:unit -- --coverage
  coverage: '/Lines\s*:\s*(\d+\.?\d*)%/'
  artifacts:
    reports:
      coverage_report:
        coverage_format: cobertura
        path: coverage/cobertura-coverage.xml

build:image:
  stage: build
  image: docker:24-dind
  services:
    - docker:24-dind
  script:
    - docker build -t $CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA .
    - docker push $CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA

validate:nexaflow:
  stage: validate
  <<: *install-cli
  script:
    - nexaflow pipeline validate -f nexaflow/pipelines/ --recursive
    - nexaflow service validate -f nexaflow/services/ --recursive

deploy:staging:
  stage: deploy-staging
  <<: *install-cli
  environment:
    name: staging
    url: https://staging.nexaflow.empresa.com
  script:
    - |
      nexaflow service deploy minha-api \
        --namespace staging \
        --image $CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA \
        --wait
  only:
    - main

deploy:production:
  stage: deploy-production
  <<: *install-cli
  environment:
    name: production
    url: https://nexaflow.empresa.com
  script:
    - |
      nexaflow service deploy minha-api \
        --namespace producao \
        --image $CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA \
        --strategy canary \
        --canary-weight 10 \
        --wait
  when: manual
  only:
    - main
```

---

## ArgoCD (GitOps)

Para uma abordagem GitOps, use o ArgoCD para sincronizar o estado do NexaFlow a partir do repositório Git:

```yaml
# argocd-application.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: nexaflow-pipelines
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/empresa/nexaflow-configs.git
    targetRevision: HEAD
    path: environments/production/nexaflow
  destination:
    server: https://kubernetes.default.svc
    namespace: nexaflow-system
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
    retry:
      limit: 5
      backoff:
        duration: 5s
        maxDuration: 3m
        factor: 2
```

O NexaFlow detecta automaticamente pipelines aplicados via kubectl/ArgoCD e os importa para o banco de dados.

---

## Boas Práticas

### Ambientes

- **development**: Deploy automático a cada push para qualquer branch.
- **staging**: Deploy automático ao fazer merge para `main`.
- **production**: Deploy manual com aprovação obrigatória; use canary ou blue/green.

### Segurança

- Crie Service Accounts separadas para cada ambiente (`deploy-bot-staging`, `deploy-bot-prod`).
- Use a role `deployer` (não `developer` ou `admin`) para API Keys de CI/CD.
- Rotacione as API Keys de CI/CD a cada 90 dias.
- Armazene secrets de CI/CD no vault do seu provedor (GitHub Secrets, GitLab Variables, HashiCorp Vault).

### Rastreabilidade

- Sempre passe o SHA do commit como tag da imagem Docker.
- Use a annotation `nexaflow.io/deployed-by` nos deploys para rastreabilidade:

```bash
nexaflow service deploy minha-api \
  --annotation "nexaflow.io/deployed-by=github-actions" \
  --annotation "nexaflow.io/git-sha=${{ github.sha }}" \
  --annotation "nexaflow.io/git-actor=${{ github.actor }}"
```

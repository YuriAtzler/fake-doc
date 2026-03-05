# Deploy com Kubernetes

Este guia cobre o deployment completo do NexaFlow em clusters Kubernetes usando Helm, incluindo configurações de alta disponibilidade, auto-scaling e estratégias de atualização.

---

## Sumário

- [Pré-requisitos](#pré-requisitos)
- [Instalação com Helm](#instalação-com-helm)
- [Configuração de Alta Disponibilidade](#configuração-de-alta-disponibilidade)
- [Auto-scaling](#auto-scaling)
- [Ingress e TLS](#ingress-e-tls)
- [Gerenciamento de Secrets](#gerenciamento-de-secrets)
- [Atualizações Zero-Downtime](#atualizações-zero-downtime)
- [Configurações Avançadas](#configurações-avançadas)

---

## Pré-requisitos

Antes de instalar o NexaFlow no Kubernetes, certifique-se de ter:

- Cluster Kubernetes 1.27+
- Helm 3.12+
- `kubectl` configurado com acesso ao cluster
- **cert-manager** v1.12+ (para TLS automático)
- **metrics-server** v0.6+ (para HPA)
- Um Ingress Controller (nginx, traefik, AWS ALB, etc.)
- StorageClass com suporte a `ReadWriteOnce`

Verifique os pré-requisitos:

```bash
kubectl version --short
helm version --short
kubectl get pods -n cert-manager
kubectl get pods -n kube-system -l k8s-app=metrics-server
```

---

## Instalação com Helm

### Passo 1: Adicionar o repositório

```bash
helm repo add nexaflow https://charts.nexaflow.io
helm repo update
helm search repo nexaflow/nexaflow --versions | head -10
```

### Passo 2: Criar namespace e secrets

```bash
kubectl create namespace nexaflow-system

# Secret principal do NexaFlow
kubectl create secret generic nexaflow-credentials \
  --namespace nexaflow-system \
  --from-literal=secret-key="$(openssl rand -hex 32)" \
  --from-literal=admin-email="admin@empresa.com" \
  --from-literal=admin-password="$(openssl rand -base64 24)"

# Secret do banco de dados
kubectl create secret generic nexaflow-database \
  --namespace nexaflow-system \
  --from-literal=postgres-password="$(openssl rand -hex 24)" \
  --from-literal=redis-password="$(openssl rand -hex 24)"
```

### Passo 3: Criar o arquivo values.yaml

```yaml
# values.yaml — configuração de produção

global:
  domain: nexaflow.empresa.com
  imagePullPolicy: IfNotPresent
  environment: production
  logLevel: info

# ──────────────────────────────────────────────
# NexaFlow Core
# ──────────────────────────────────────────────
core:
  replicas: 2

  image:
    repository: nexaflow/core
    tag: "3.14.2"

  resources:
    requests:
      cpu: "500m"
      memory: "512Mi"
    limits:
      cpu: "2"
      memory: "2Gi"

  config:
    workers: 8
    queuePollInterval: "500ms"
    maxPipelineDuration: "24h"

  affinity:
    podAntiAffinity:
      preferredDuringSchedulingIgnoredDuringExecution:
        - weight: 100
          podAffinityTerm:
            labelSelector:
              matchLabels:
                app.kubernetes.io/component: core
            topologyKey: kubernetes.io/hostname

# ──────────────────────────────────────────────
# NexaFlow Workers
# ──────────────────────────────────────────────
workers:
  replicas: 3

  image:
    repository: nexaflow/worker
    tag: "3.14.2"

  resources:
    requests:
      cpu: "250m"
      memory: "256Mi"
    limits:
      cpu: "2"
      memory: "2Gi"

  # HPA configurado separadamente
  autoscaling:
    enabled: true
    minReplicas: 2
    maxReplicas: 20
    targetCPUUtilizationPercentage: 70
    targetMemoryUtilizationPercentage: 80

# ──────────────────────────────────────────────
# Control Plane
# ──────────────────────────────────────────────
controlPlane:
  replicas: 2

  image:
    repository: nexaflow/control-plane
    tag: "3.14.2"

  resources:
    requests:
      cpu: "250m"
      memory: "256Mi"
    limits:
      cpu: "1"
      memory: "1Gi"

  service:
    type: ClusterIP
    port: 8080

# ──────────────────────────────────────────────
# NexaFlow Edge
# ──────────────────────────────────────────────
edge:
  replicas: 3

  image:
    repository: nexaflow/edge
    tag: "3.14.2"

  resources:
    requests:
      cpu: "100m"
      memory: "128Mi"
    limits:
      cpu: "500m"
      memory: "512Mi"

  service:
    type: ClusterIP
    port: 80

  autoscaling:
    enabled: true
    minReplicas: 3
    maxReplicas: 10
    targetCPUUtilizationPercentage: 60

# ──────────────────────────────────────────────
# Banco de Dados (PostgreSQL via Bitnami)
# ──────────────────────────────────────────────
postgresql:
  enabled: true   # false se usar PostgreSQL externo

  auth:
    existingSecret: nexaflow-database
    secretKeys:
      adminPasswordKey: postgres-password

  primary:
    persistence:
      enabled: true
      storageClass: "standard-ssd"
      size: 100Gi

    resources:
      requests:
        cpu: "500m"
        memory: "1Gi"
      limits:
        cpu: "2"
        memory: "4Gi"

  readReplicas:
    replicaCount: 1

# ──────────────────────────────────────────────
# Redis (via Bitnami)
# ──────────────────────────────────────────────
redis:
  enabled: true

  auth:
    existingSecret: nexaflow-database
    existingSecretPasswordKey: redis-password

  master:
    persistence:
      enabled: true
      size: 20Gi

  replica:
    replicaCount: 1

# ──────────────────────────────────────────────
# Ingress
# ──────────────────────────────────────────────
ingress:
  enabled: true
  className: nginx
  annotations:
    cert-manager.io/cluster-issuer: "letsencrypt-prod"
    nginx.ingress.kubernetes.io/proxy-body-size: "50m"
    nginx.ingress.kubernetes.io/proxy-read-timeout: "600"
  hosts:
    - host: nexaflow.empresa.com
      paths:
        - path: /
          pathType: Prefix
  tls:
    - secretName: nexaflow-tls
      hosts:
        - nexaflow.empresa.com

# ──────────────────────────────────────────────
# Monitoramento
# ──────────────────────────────────────────────
monitoring:
  serviceMonitor:
    enabled: true     # Requer Prometheus Operator
    namespace: monitoring
    interval: 30s
  
  prometheusRule:
    enabled: true

  grafanaDashboard:
    enabled: true
    namespace: monitoring
```

### Passo 4: Instalar o chart

```bash
helm install nexaflow nexaflow/nexaflow \
  --namespace nexaflow-system \
  --values values.yaml \
  --wait \
  --timeout 15m
```

---

## Configuração de Alta Disponibilidade

Para garantir alta disponibilidade, distribua os pods entre zonas de disponibilidade:

```yaml
# topology-spread.yaml — aplique como patch nos componentes críticos
affinity:
  podAntiAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
      - labelSelector:
          matchLabels:
            app.kubernetes.io/name: nexaflow-core
        topologyKey: topology.kubernetes.io/zone

topologySpreadConstraints:
  - maxSkew: 1
    topologyKey: topology.kubernetes.io/zone
    whenUnsatisfiable: DoNotSchedule
    labelSelector:
      matchLabels:
        app.kubernetes.io/name: nexaflow-core
```

### PodDisruptionBudget

O chart Helm cria PDBs automaticamente. Para verificar:

```bash
kubectl get pdb -n nexaflow-system
```

```
NAME                        MIN AVAILABLE   MAX UNAVAILABLE   ALLOWED DISRUPTIONS
nexaflow-core-pdb           1               N/A               1
nexaflow-control-plane-pdb  1               N/A               1
nexaflow-edge-pdb           2               N/A               1
```

---

## Auto-scaling

### HPA (Horizontal Pod Autoscaler)

O HPA é criado automaticamente quando `autoscaling.enabled: true`. Para verificar:

```bash
kubectl get hpa -n nexaflow-system
kubectl describe hpa nexaflow-workers -n nexaflow-system
```

### KEDA (Kubernetes Event-Driven Autoscaling)

Para escalonamento baseado no tamanho das filas do Redis, use KEDA:

```yaml
# keda-scaledobject.yaml
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: nexaflow-workers-queue-scaler
  namespace: nexaflow-system
spec:
  scaleTargetRef:
    name: nexaflow-workers
  minReplicaCount: 2
  maxReplicaCount: 50
  triggers:
    - type: redis
      metadata:
        address: nexaflow-redis-master:6379
        listName: nexaflow:queue:steps:pending
        listLength: "10"
        passwordFromEnv: REDIS_PASSWORD
```

---

## Ingress e TLS

### cert-manager com Let's Encrypt

```yaml
# clusterissuer.yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    email: ops@empresa.com
    privateKeySecretRef:
      name: letsencrypt-prod-key
    solvers:
      - http01:
          ingress:
            class: nginx
```

```bash
kubectl apply -f clusterissuer.yaml
```

---

## Gerenciamento de Secrets

### External Secrets Operator (Recomendado)

Para sincronizar secrets de AWS Secrets Manager, GCP Secret Manager ou HashiCorp Vault:

```yaml
# external-secret.yaml
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: nexaflow-credentials
  namespace: nexaflow-system
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: aws-secrets-manager
    kind: ClusterSecretStore
  target:
    name: nexaflow-credentials
    creationPolicy: Owner
  data:
    - secretKey: secret-key
      remoteRef:
        key: nexaflow/prod/credentials
        property: secret-key
    - secretKey: admin-password
      remoteRef:
        key: nexaflow/prod/credentials
        property: admin-password
```

---

## Atualizações Zero-Downtime

```bash
# Atualizar para nova versão
helm upgrade nexaflow nexaflow/nexaflow \
  --namespace nexaflow-system \
  --values values.yaml \
  --set core.image.tag=3.14.2 \
  --set workers.image.tag=3.14.2 \
  --set controlPlane.image.tag=3.14.2 \
  --set edge.image.tag=3.14.2 \
  --atomic \           # Reverte automaticamente se o upgrade falhar
  --cleanup-on-fail \
  --timeout 10m

# Verificar status do upgrade
helm history nexaflow -n nexaflow-system

# Rollback se necessário
helm rollback nexaflow 1 --namespace nexaflow-system
```

A estratégia de update padrão é `RollingUpdate` com:
- `maxSurge: 1`
- `maxUnavailable: 0`

Isso garante que novos pods sejam iniciados e validados antes de terminar os antigos.

---

## Configurações Avançadas

### Node Selectors e Taints

Para isolar os workers em nodes dedicados:

```yaml
workers:
  nodeSelector:
    nexaflow/role: worker
  tolerations:
    - key: nexaflow/dedicated
      operator: Equal
      value: worker
      effect: NoSchedule
```

### Profiles de Resource para Ambientes Diferentes

Use arquivos de values separados por ambiente:

```bash
# Desenvolvimento (recursos reduzidos)
helm upgrade --install nexaflow nexaflow/nexaflow \
  -f values-base.yaml \
  -f values-dev.yaml \
  --namespace nexaflow-dev

# Produção
helm upgrade --install nexaflow nexaflow/nexaflow \
  -f values-base.yaml \
  -f values-prod.yaml \
  --namespace nexaflow-system
```

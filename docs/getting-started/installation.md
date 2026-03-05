# Instalação

Este guia cobre todas as formas suportadas de instalar e executar o NexaFlow em diferentes ambientes.

---

## Sumário

- [Pré-requisitos](#pré-requisitos)
- [Instalação Local com Docker Compose](#instalação-local-com-docker-compose)
- [Instalação em Kubernetes com Helm](#instalação-em-kubernetes-com-helm)
- [Instalação Manual (Bare Metal)](#instalação-manual-bare-metal)
- [Instalação da CLI](#instalação-da-cli)
- [Verificando a Instalação](#verificando-a-instalação)
- [Próximos Passos](#próximos-passos)

---

## Pré-requisitos

Antes de instalar o NexaFlow, verifique se o seu ambiente atende aos requisitos mínimos.

### Hardware Recomendado (Produção)

| Componente | Mínimo | Recomendado |
|---|---|---|
| CPU | 4 vCPUs | 8+ vCPUs |
| Memória RAM | 8 GB | 16+ GB |
| Armazenamento | 50 GB SSD | 200+ GB NVMe |
| Rede | 1 Gbps | 10 Gbps |

### Software Necessário

| Dependência | Versão Mínima | Observação |
|---|---|---|
| Docker Engine | 24.0.0 | Ou containerd 1.7+ |
| Docker Compose | 2.20.0 | Apenas para instalação local |
| Kubernetes | 1.27 | Apenas para instalação K8s |
| Helm | 3.12.0 | Apenas para instalação K8s |
| PostgreSQL | 14.0 | Pode ser externo |
| Redis | 7.0.0 | Pode ser externo |
| cert-manager | 1.12+ | Apenas em K8s, para TLS automático |

### Portas Necessárias

Certifique-se de que as seguintes portas estão disponíveis no servidor:

| Porta | Protocolo | Componente | Descrição |
|---|---|---|---|
| 8080 | TCP | Control Plane | Interface web e API HTTP |
| 8443 | TCP | Control Plane | API HTTPS (produção) |
| 9000 | TCP | NexaFlow Core | API interna do motor |
| 9090 | TCP | Prometheus | Métricas (opcional) |
| 4317 | TCP | OTel Collector | Traces OTLP gRPC |
| 4318 | TCP | OTel Collector | Traces OTLP HTTP |
| 5432 | TCP | PostgreSQL | Banco de dados |
| 6379 | TCP | Redis | Cache e filas |

---

## Instalação Local com Docker Compose

Esta é a forma mais rápida de colocar o NexaFlow em funcionamento em uma máquina local para desenvolvimento ou avaliação.

### Passo 1: Clone o repositório de exemplos

```bash
git clone https://github.com/nexaflow/nexaflow-quickstart.git
cd nexaflow-quickstart
```

### Passo 2: Configure as variáveis de ambiente

```bash
cp .env.example .env
```

Edite o arquivo `.env` e configure ao menos:

```dotenv
NEXAFLOW_SECRET_KEY=sua-chave-secreta-aqui   # Mínimo 32 caracteres
NEXAFLOW_ADMIN_EMAIL=admin@seudominio.com
NEXAFLOW_ADMIN_PASSWORD=senha-forte-aqui
POSTGRES_PASSWORD=senha-do-banco
```

> **Aviso**: Nunca use as credenciais padrão em ambientes expostos à internet.

### Passo 3: Inicie os containers

```bash
docker compose up -d
```

O comando iniciará os seguintes serviços:
- `nexaflow-core` — Motor de execução
- `nexaflow-control-plane` — Interface e API
- `nexaflow-edge` — Gateway de API
- `nexaflow-worker` — Workers de processamento (3 réplicas)
- `postgres` — Banco de dados PostgreSQL
- `redis` — Cache e filas de mensagens
- `otel-collector` — Coletor OpenTelemetry

### Passo 4: Aguarde a inicialização

```bash
docker compose ps
docker compose logs -f nexaflow-control-plane
```

Aguarde a mensagem `NexaFlow Control Plane started on :8080` nos logs. Isso pode levar de 30 a 60 segundos na primeira execução, pois as migrações de banco de dados são executadas automaticamente.

### Passo 5: Acesse o painel

Abra `http://localhost:8080` no navegador e faça login com as credenciais configuradas no `.env`.

---

## Instalação em Kubernetes com Helm

### Passo 1: Adicione o repositório Helm

```bash
helm repo add nexaflow https://charts.nexaflow.io
helm repo update
```

### Passo 2: Crie o namespace

```bash
kubectl create namespace nexaflow-system
```

### Passo 3: Configure os secrets

```bash
kubectl create secret generic nexaflow-secrets \
  --namespace nexaflow-system \
  --from-literal=secret-key='sua-chave-secreta-aqui' \
  --from-literal=admin-password='senha-do-admin' \
  --from-literal=postgres-password='senha-do-banco' \
  --from-literal=redis-password='senha-do-redis'
```

### Passo 4: Crie o arquivo de valores

Crie um arquivo `values.yaml` com a configuração desejada:

```yaml
global:
  domain: nexaflow.seudominio.com
  tls:
    enabled: true
    certManager: true

core:
  replicas: 2
  resources:
    requests:
      cpu: "500m"
      memory: "512Mi"
    limits:
      cpu: "2000m"
      memory: "2Gi"

edge:
  replicas: 3
  resources:
    requests:
      cpu: "250m"
      memory: "256Mi"

controlPlane:
  replicas: 2

postgresql:
  enabled: true
  primary:
    persistence:
      size: 50Gi

redis:
  enabled: true
  master:
    persistence:
      size: 10Gi

persistence:
  storageClass: "fast-ssd"
```

### Passo 5: Instale o chart

```bash
helm install nexaflow nexaflow/nexaflow \
  --namespace nexaflow-system \
  --values values.yaml \
  --wait \
  --timeout 10m
```

### Passo 6: Verifique o status

```bash
kubectl get pods -n nexaflow-system
kubectl get ingress -n nexaflow-system
```

Todos os pods devem estar no estado `Running` após alguns minutos.

---

## Instalação Manual (Bare Metal)

Para ambientes sem Docker ou Kubernetes, é possível instalar os componentes do NexaFlow diretamente.

### Download dos Binários

```bash
# Defina a versão desejada
NEXAFLOW_VERSION="3.14.2"
OS="linux"
ARCH="amd64"

# Baixe o pacote
curl -fsSL "https://releases.nexaflow.io/${NEXAFLOW_VERSION}/nexaflow-${OS}-${ARCH}.tar.gz" \
  -o nexaflow.tar.gz

# Verifique o checksum
curl -fsSL "https://releases.nexaflow.io/${NEXAFLOW_VERSION}/checksums.txt" | sha256sum --check --ignore-missing

# Extraia
tar -xzf nexaflow.tar.gz
sudo mv nexaflow-* /usr/local/bin/
```

### Configuração como Serviço (systemd)

```bash
# Crie o arquivo de serviço para o Core
sudo cat > /etc/systemd/system/nexaflow-core.service << EOF
[Unit]
Description=NexaFlow Core Engine
After=network.target postgresql.service redis.service
Requires=postgresql.service redis.service

[Service]
Type=notify
User=nexaflow
Group=nexaflow
ExecStart=/usr/local/bin/nexaflow-core serve
EnvironmentFile=/etc/nexaflow/core.env
Restart=on-failure
RestartSec=5s
LimitNOFILE=65536

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now nexaflow-core
```

---

## Instalação da CLI

A CLI `nexaflow` é necessária para interagir com a plataforma a partir do terminal.

### Linux/macOS

```bash
curl -fsSL https://releases.nexaflow.io/install-cli.sh | bash
```

Ou manualmente:

```bash
NEXAFLOW_VERSION="3.14.2"
curl -fsSL "https://releases.nexaflow.io/${NEXAFLOW_VERSION}/nexaflow-cli-linux-amd64" \
  -o /usr/local/bin/nexaflow
chmod +x /usr/local/bin/nexaflow
```

### macOS com Homebrew

```bash
brew tap nexaflow/tap
brew install nexaflow
```

### Windows com Scoop

```powershell
scoop bucket add nexaflow https://github.com/nexaflow/scoop-bucket.git
scoop install nexaflow
```

### Configurando a CLI

```bash
nexaflow config set endpoint https://nexaflow.seudominio.com
nexaflow auth login
```

---

## Verificando a Instalação

Execute os seguintes comandos para verificar se a instalação está correta:

```bash
# Verifica a versão da CLI
nexaflow version

# Verifica a conexão com o servidor
nexaflow status

# Lista os serviços registrados
nexaflow service list

# Executa um pipeline de teste
nexaflow pipeline run --example hello-world
```

A saída esperada do `nexaflow status`:

```
NexaFlow Control Plane: healthy (v3.14.2)
NexaFlow Core:          healthy (v3.14.2) — 3 workers ativos
NexaFlow Edge:          healthy (v3.14.2) — 99.98% uptime
PostgreSQL:             connected (14.11)
Redis:                  connected (7.2.4)
```

---

## Próximos Passos

- [Quickstart: Seu primeiro pipeline](./quickstart.md)
- [Configuração avançada](./configuration.md)
- [Guia de autenticação](../guides/authentication.md)

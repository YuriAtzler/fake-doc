# NexaFlow

> Plataforma de orquestração de microsserviços de próxima geração

[![Build Status](https://ci.nexaflow.io/badge/main)](https://ci.nexaflow.io)
[![Version](https://img.shields.io/badge/version-3.14.2-blue)](https://github.com/nexaflow/nexaflow)
[![License](https://img.shields.io/badge/license-Apache%202.0-green)](./LICENSE)
[![Docs](https://img.shields.io/badge/docs-latest-brightgreen)](https://docs.nexaflow.io)

NexaFlow é uma plataforma open-source para orquestração de microsserviços, pipelines de dados em tempo real e automação de infraestrutura. Projetada para equipes que precisam de escalabilidade, observabilidade e resiliência em ambientes de produção de alta demanda.

---

## Sumário

- [Visão Geral](#visão-geral)
- [Funcionalidades Principais](#funcionalidades-principais)
- [Início Rápido](#início-rápido)
- [Estrutura da Documentação](#estrutura-da-documentação)
- [Requisitos](#requisitos)
- [Instalação](#instalação)
- [Contribuindo](#contribuindo)
- [Suporte](#suporte)
- [Licença](#licença)

---

## Visão Geral

NexaFlow foi criado para resolver o problema de complexidade crescente em arquiteturas distribuídas modernas. Ao combinar um motor de orquestração baseado em grafos acíclicos dirigidos (DAGs), roteamento inteligente de mensagens e um plano de controle centralizado, o NexaFlow permite que equipes de engenharia operem sistemas distribuídos com a mesma facilidade de um monolito, sem abrir mão das vantagens da arquitetura de microsserviços.

A plataforma é composta por três camadas principais:

1. **NexaFlow Core** — O motor de execução que gerencia o ciclo de vida de serviços, filas e pipelines.
2. **NexaFlow Control Plane** — Interface de administração e observabilidade com suporte a multi-tenancy.
3. **NexaFlow Edge** — Gateway de API com capacidades de load balancing, rate limiting e circuit breaking.

---

## Funcionalidades Principais

- **Orquestração via DAGs**: Defina fluxos de trabalho complexos com dependências entre serviços usando YAML ou a SDK oficial.
- **Service Mesh Integrado**: Sidecar proxy baseado em Envoy com mTLS automático entre serviços.
- **Observabilidade Out-of-the-box**: Métricas Prometheus, rastreamento distribuído via OpenTelemetry e logs estruturados.
- **Auto-scaling Inteligente**: Escalonamento horizontal e vertical baseado em métricas customizáveis e previsão de carga.
- **Multi-cloud e Híbrido**: Suporte nativo para AWS, GCP, Azure e ambientes on-premise.
- **GitOps Ready**: Sincronização automática de estado desejado a partir de repositórios Git.
- **Segurança por Design**: RBAC granular, auditoria de ações, secrets management via HashiCorp Vault ou AWS Secrets Manager.
- **SDK Multi-linguagem**: Suporte oficial para JavaScript/TypeScript, Python, Go, Java e Rust.

---

## Início Rápido

### Com Docker Compose

```bash
# Clone o repositório de exemplos
git clone https://github.com/nexaflow/nexaflow-quickstart.git
cd nexaflow-quickstart

# Inicie o ambiente local
docker compose up -d

# Verifique o status
nexaflow status
```

Acesse o painel em `http://localhost:8080` com as credenciais padrão `admin / nexaflow`.

### Com Kubernetes (Helm)

```bash
helm repo add nexaflow https://charts.nexaflow.io
helm repo update

helm install nexaflow nexaflow/nexaflow \
  --namespace nexaflow-system \
  --create-namespace \
  --set global.domain=nexaflow.meudominio.com
```

---

## Estrutura da Documentação

```
docs/
├── getting-started/        # Instalação, configuração e primeiros passos
│   ├── installation.md
│   ├── quickstart.md
│   └── configuration.md
├── guides/                 # Guias temáticos aprofundados
│   ├── authentication.md
│   ├── authorization.md
│   ├── database/
│   └── deployment/
├── api/                    # Referência completa da API
│   ├── rest/
│   └── graphql/
├── reference/              # Referência de CLI, variáveis e SDKs
│   ├── cli.md
│   ├── environment-variables.md
│   └── sdk/
└── troubleshooting/        # Erros comuns e FAQ
    ├── common-errors.md
    └── faq.md
```

---

## Requisitos

| Componente | Versão Mínima |
|---|---|
| Docker | 24.0+ |
| Kubernetes | 1.27+ |
| Helm | 3.12+ |
| PostgreSQL | 14+ |
| Redis | 7.0+ |

---

## Instalação

Consulte o guia completo em [docs/getting-started/installation.md](./docs/getting-started/installation.md).

---

## Contribuindo

Contribuições são bem-vindas! Leia o [CONTRIBUTING.md](./CONTRIBUTING.md) para entender o processo de desenvolvimento, padrões de código e como abrir pull requests.

---

## Suporte

- **Documentação**: [docs.nexaflow.io](https://docs.nexaflow.io)
- **Comunidade Discord**: [discord.nexaflow.io](https://discord.nexaflow.io)
- **Issues**: [github.com/nexaflow/nexaflow/issues](https://github.com/nexaflow/nexaflow/issues)
- **Suporte Enterprise**: support@nexaflow.io

---

## Licença

NexaFlow é distribuído sob a licença [Apache 2.0](./LICENSE).

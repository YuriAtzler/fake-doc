# Guia de Contribuição

Obrigado por dedicar seu tempo para contribuir com o NexaFlow! Este documento explica tudo o que você precisa saber para contribuir de forma eficiente e alinhada com as práticas do projeto.

---

## Sumário

- [Código de Conduta](#código-de-conduta)
- [Como Posso Contribuir?](#como-posso-contribuir)
- [Ambiente de Desenvolvimento](#ambiente-de-desenvolvimento)
- [Padrões de Código](#padrões-de-código)
- [Fluxo de Pull Request](#fluxo-de-pull-request)
- [Processo de Release](#processo-de-release)
- [Reconhecimento](#reconhecimento)

---

## Código de Conduta

Este projeto adota o [Contributor Covenant](https://www.contributor-covenant.org/) v2.1 como Código de Conduta. Ao participar, você concorda em respeitar seus termos. Comportamentos inaceitáveis podem ser reportados para conduct@nexaflow.io.

---

## Como Posso Contribuir?

### Reportando Bugs

Antes de abrir um bug, por favor:

1. Verifique se o bug já foi reportado na [lista de issues](https://github.com/nexaflow/nexaflow/issues).
2. Certifique-se de utilizar a versão mais recente do NexaFlow.
3. Colete informações relevantes: versão do sistema operacional, versão do NexaFlow, logs relevantes e passos para reproduzir.

Use o template de **Bug Report** ao criar a issue. Inclua:

- **Comportamento esperado**: O que você esperava que acontecesse.
- **Comportamento atual**: O que realmente aconteceu.
- **Passos para reproduzir**: Sequência mínima de ações para reproduzir o bug.
- **Contexto adicional**: Logs, screenshots, configurações relevantes.

### Sugerindo Melhorias

Para solicitar novas funcionalidades, abra uma issue usando o template **Feature Request**. Descreva:

- O problema que a funcionalidade resolve.
- A solução proposta.
- Alternativas consideradas.

Funcionalidades de grande impacto passam pelo processo de **NexaFlow Enhancement Proposal (NEP)**, descrito em `docs/dev/nep-process.md`.

### Contribuindo com Código

1. Procure por issues com as labels `good first issue` ou `help wanted`.
2. Comente na issue que deseja trabalhar nela para evitar trabalho duplicado.
3. Faça fork do repositório e crie uma branch a partir de `main`.
4. Implemente sua mudança seguindo os padrões descritos abaixo.
5. Abra um Pull Request.

### Contribuindo com Documentação

A documentação fica em `docs/` com arquivos Markdown. Para contribuir:

1. Edite ou crie arquivos `.md` no diretório correspondente.
2. Execute `nexaflow docs preview` para verificar a renderização local.
3. Abra um Pull Request com o prefixo `docs:` no título.

---

## Ambiente de Desenvolvimento

### Pré-requisitos

- **Go** 1.23+
- **Node.js** 22 LTS
- **Docker** 24+
- **kubectl** 1.30+
- **Helm** 3.14+
- **Make**

### Configuração Inicial

```bash
# Faça fork e clone o repositório
git clone https://github.com/SEU_USUARIO/nexaflow.git
cd nexaflow

# Instale dependências de desenvolvimento
make dev-setup

# Configure o ambiente local (inicia PostgreSQL e Redis via Docker)
make dev-start

# Compile o projeto
make build

# Execute os testes unitários
make test

# Execute os testes de integração (requer Docker)
make test-integration
```

### Estrutura do Repositório

```
nexaflow/
├── cmd/                    # Entrypoints dos binários (core, edge, ctl)
├── internal/               # Código interno não exportado
│   ├── engine/             # Motor de execução de pipelines
│   ├── scheduler/          # Agendador de tarefas
│   ├── proxy/              # NexaFlow Edge (gateway)
│   └── controlplane/       # API do Control Plane
├── pkg/                    # Pacotes públicos exportados
│   ├── client/             # Client HTTP para a API
│   ├── types/              # Definições de tipos e schemas
│   └── util/               # Utilitários gerais
├── api/                    # Definições de API (OpenAPI, Proto)
├── charts/                 # Helm charts
├── deploy/                 # Manifestos de deploy (Docker Compose, K8s)
├── docs/                   # Documentação
├── scripts/                # Scripts de build e CI
└── tests/                  # Testes de integração e e2e
```

---

## Padrões de Código

### Go

- Siga as [Go Code Review Comments](https://github.com/golang/go/wiki/CodeReviewComments).
- Todo código deve passar no `golangci-lint` com a configuração em `.golangci.yml`.
- Escreva testes unitários para toda nova função pública. Cobertura mínima: 80%.
- Use erros com `fmt.Errorf("contexto: %w", err)` para wrapping.
- Prefira `context.Context` como primeiro argumento em funções que fazem I/O.

```go
// Correto
func (s *Service) GetPipeline(ctx context.Context, id string) (*Pipeline, error) {
    // ...
}

// Incorreto
func (s *Service) GetPipeline(id string) (*Pipeline, error) {
    // ...
}
```

### TypeScript (SDK e UI)

- Use o `eslint` com a configuração do projeto.
- Prefira `interface` sobre `type` para objetos públicos.
- Todas as funções assíncronas devem ter tratamento de erro explícito.
- Siga o padrão de nomenclatura `camelCase` para variáveis e `PascalCase` para tipos.

### Mensagens de Commit

Siga a especificação [Conventional Commits](https://www.conventionalcommits.org/):

```
<tipo>(<escopo>): <descrição curta>

[corpo opcional]

[rodapé(s) opcional(is)]
```

**Tipos válidos**: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `perf`, `ci`.

**Exemplos**:
```
feat(engine): adiciona suporte a step timeout por pipeline
fix(edge): corrige race condition no circuit breaker
docs(api): atualiza exemplos do endpoint /pipelines
```

---

## Fluxo de Pull Request

1. **Crie uma branch** com nome descritivo: `feat/nome-da-funcionalidade` ou `fix/descricao-do-bug`.
2. **Implemente e teste** sua mudança.
3. **Execute o linter**: `make lint`
4. **Execute os testes**: `make test`
5. **Abra o PR** contra a branch `main`. Preencha o template completamente.
6. **Aguarde a revisão**: Pelo menos 1 aprovação de um maintainer é necessária. PRs com impacto no motor de execução exigem 2 aprovações.
7. **Resolva os comentários**: Responda ou implemente cada feedback.
8. **Merge**: Maintainers fazem o merge usando `Squash and Merge`.

### Critérios de Aprovação

- [ ] O código segue os padrões do projeto.
- [ ] Testes foram adicionados/atualizados.
- [ ] CI passou em todos os checks (lint, testes, build).
- [ ] Documentação foi atualizada se necessário.
- [ ] Não há regressões de performance em benchmarks relevantes.

---

## Processo de Release

O NexaFlow usa um ciclo de release mensal para versões minor, com patches lançados conforme necessário.

1. **Feature Freeze**: 1 semana antes do release, apenas bugfixes são aceitos.
2. **Release Candidate (RC)**: Uma RC é publicada e testada pela comunidade por 3-5 dias.
3. **Release**: A tag de versão é criada e os artefatos (binários, imagens Docker, Helm chart) são publicados automaticamente pelo pipeline de CI/CD.

A branch `main` sempre reflete o estado do próximo release. Patches de segurança podem ser lançados fora do ciclo normal.

---

## Reconhecimento

Todos os contribuidores são listados automaticamente no arquivo `CONTRIBUTORS.md` a partir do histórico de commits. Contribuidores regulares podem ser convidados para se tornar **Maintainers**, com permissão de revisão e merge.

Agradecemos a cada pessoa que dedicou seu tempo para tornar o NexaFlow melhor!

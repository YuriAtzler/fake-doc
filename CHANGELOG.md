# Changelog

Todas as mudanças notáveis deste projeto serão documentadas neste arquivo.

O formato é baseado em [Keep a Changelog](https://keepachangelog.com/pt-BR/1.0.0/),
e este projeto adere ao [Semantic Versioning](https://semver.org/lang/pt-BR/).

---

## [3.14.2] - 2026-02-28

### Corrigido
- Corrigido vazamento de goroutines no componente `edge-proxy` ao receber conexões WebSocket interrompidas abruptamente.
- Resolvido problema de deadlock no scheduler quando múltiplos pipelines com dependências circulares eram submetidos simultaneamente.
- Corrigido bug onde tokens de autenticação OIDC não eram invalidados corretamente ao revogar sessões via API.
- Ajustado comportamento do auto-scaler que gerava oscilações ("flapping") excessivas em workloads com padrão de uso irregular.

### Segurança
- Atualizada dependência `golang.org/x/net` para `v0.35.0` (CVE-2025-22871).
- Reforçada validação de entradas no endpoint `/api/v3/pipelines` para prevenir injeção de YAML malicioso.

---

## [3.14.1] - 2026-02-10

### Corrigido
- Corrigido crash do Control Plane ao processar eventos de reconciliação quando o cluster Kubernetes estava em estado degradado.
- Resolvido problema onde métricas de latência do `nexaflow-core` eram reportadas incorretamente para o Prometheus quando o sistema de clock do host estava dessincronizado.
- Corrigido o comando `nexaflow pipeline validate` que retornava falso-positivo para pipelines com steps condicionais aninhados.

---

## [3.14.0] - 2026-01-22

### Adicionado
- **Suporte a pipelines multi-região**: Agora é possível definir `region_affinity` em steps individuais de um pipeline, permitindo que partes do fluxo executem em regiões geográficas diferentes.
- **NexaFlow Edge v2**: Novo motor de gateway com suporte a HTTP/3 (QUIC), redução de 40% na latência P99 em relação à versão anterior.
- **Integração com AWS EventBridge**: Novo conector nativo para consumo e publicação de eventos no EventBridge.
- **Dashboard de Custos**: Painel de visualização de custo por pipeline, serviço e namespace no Control Plane.
- **SDK para Rust**: Lançamento oficial do `nexaflow-rs` v0.1.0. Consulte [docs/reference/sdk/rust.md](./docs/reference/sdk/rust.md).
- Novo comando `nexaflow debug attach` para inspecionar o estado interno de um pipeline em execução em tempo real.
- Suporte a `startupProbe` e `readinessGate` na spec de serviços NexaFlow, alinhando com padrões Kubernetes.

### Modificado
- **BREAKING**: O campo `timeout_seconds` na definição de pipelines foi renomeado para `timeout`. Pipelines antigos continuam funcionando com aviso de depreciação até a v4.0.
- A interface de usuário do Control Plane foi redesenhada com novo sistema de design. Suporte a temas claro/escuro.
- O algoritmo de retry exponential backoff agora usa jitter completo por padrão, reduzindo thundering herd em serviços com alto volume.
- Performance do motor de execução melhorada em ~25% para pipelines com mais de 500 steps.

### Depreciado
- O endpoint `/api/v2/services` será removido na versão 4.0. Migre para `/api/v3/services`.
- O parâmetro `--legacy-auth` da CLI será removido na versão 4.0.

### Corrigido
- Corrigido problema de memória onde o Control Plane acumulava referências de pipelines finalizados sem liberá-las.
- Resolvida condição de corrida no reconciliador de secrets que podia causar redeploy desnecessário de serviços.

---

## [3.13.5] - 2025-12-18

### Corrigido
- Corrigido parsing de variáveis de ambiente com caracteres especiais (`=`, `%`, `$`) no arquivo `.nexaflow.env`.
- Resolvido problema onde o exportador de métricas OTel travava ao perder conexão com o coletor OTLP.

### Segurança
- Rotação automática de certificados TLS internos agora funciona corretamente em ambientes com múltiplos nodes de Control Plane.

---

## [3.13.0] - 2025-11-05

### Adicionado
- **Circuit Breaker configurável por rota** no NexaFlow Edge, com suporte a estratégias `count-based` e `time-based`.
- **Auditoria de Ações**: Todos os eventos de mutação na API agora geram registros de auditoria persistidos e consultáveis via `nexaflow audit log`.
- Suporte a `canary deployments` nativos com controle de percentual de tráfego por versão de serviço.
- Nova seção de `Cost Optimization Tips` no dashboard do Control Plane.
- Suporte a autenticação com GitHub Apps além de GitHub OAuth 2.0.

### Modificado
- **BREAKING**: Permissões de RBAC foram reestruturadas. Consulte o [Guia de Migração 3.12→3.13](./docs/guides/migration/v3.12-to-v3.13.md).
- O tempo mínimo de intervalo de health check foi reduzido de 5s para 1s.

---

## [3.12.0] - 2025-09-12

### Adicionado
- Suporte inicial a **WebAssembly (WASM)** para execução de steps sandboxed.
- Integração nativa com **HashiCorp Vault** para gerenciamento de secrets.
- Novo tipo de recurso `NexaSchedule` para execução de pipelines baseados em expressões cron.

---

## Versões Anteriores

Para o histórico completo de versões anteriores à 3.12.0, consulte o arquivo [CHANGELOG-legacy.md](./CHANGELOG-legacy.md).

# Quickstart: Seu Primeiro Pipeline

Este guia te leva de zero a um pipeline funcional no NexaFlow em menos de 10 minutos. Assumimos que você já completou a [instalação](./installation.md).

---

## O que Vamos Construir

Criaremos um pipeline de processamento de dados que:
1. Consome mensagens de uma fila de entrada.
2. Valida e transforma os dados recebidos.
3. Enriquece os dados consultando uma API externa.
4. Persiste o resultado em um banco de dados.
5. Publica uma notificação ao final de cada processamento.

Este é um padrão clássico de ETL (Extract, Transform, Load) e serve como base para a maioria dos casos de uso reais.

---

## Passo 1: Conectar ao NexaFlow

Certifique-se de que a CLI está configurada:

```bash
nexaflow auth login --endpoint http://localhost:8080
```

Você verá o prompt:
```
Email: admin@nexaflow.local
Password: ****
✓ Autenticado com sucesso como admin@nexaflow.local
```

---

## Passo 2: Criar um Namespace

Namespaces isolam recursos entre equipes ou projetos.

```bash
nexaflow namespace create meu-projeto \
  --description "Meu primeiro projeto NexaFlow"
```

Defina o namespace como padrão para os próximos comandos:

```bash
nexaflow config set namespace meu-projeto
```

---

## Passo 3: Registrar um Serviço

Um **serviço** no NexaFlow é qualquer aplicação que executa steps de um pipeline. Vamos registrar um serviço de exemplo:

```bash
nexaflow service register \
  --name processador-de-eventos \
  --image nexaflow/example-processor:latest \
  --port 3000
```

Verifique se o serviço está rodando:

```bash
nexaflow service status processador-de-eventos
```

```
Nome:    processador-de-eventos
Imagem:  nexaflow/example-processor:latest
Status:  Running
Réplicas: 1/1
Porta:   3000
Health:  ✓ OK
```

---

## Passo 4: Definir o Pipeline

Crie um arquivo `pipeline.yaml` com a definição do fluxo:

```yaml
apiVersion: nexaflow.io/v3
kind: Pipeline
metadata:
  name: processar-pedidos
  namespace: meu-projeto
  labels:
    team: backend
    env: development

spec:
  description: "Pipeline de processamento de pedidos de e-commerce"
  timeout: 5m
  
  triggers:
    - type: queue
      queue: pedidos-entrada
      batchSize: 10
      maxConcurrency: 5

  steps:
    - id: validar
      name: "Validar Pedido"
      service: processador-de-eventos
      action: validate
      input:
        schema: "schemas/pedido-v2.json"
      timeout: 10s
      retry:
        attempts: 3
        backoff: exponential
        maxDelay: 30s

    - id: enriquecer
      name: "Enriquecer com Dados do Cliente"
      service: processador-de-eventos
      action: enrich
      dependsOn: [validar]
      input:
        apiEndpoint: "https://api.clientes.internal/v1/perfil"
        timeout: 5s
      timeout: 15s
      retry:
        attempts: 2
        backoff: linear

    - id: calcular-frete
      name: "Calcular Frete"
      service: processador-de-eventos
      action: calculate-shipping
      dependsOn: [enriquecer]
      timeout: 10s

    - id: persistir
      name: "Persistir Pedido Processado"
      service: processador-de-eventos
      action: save
      dependsOn: [calcular-frete]
      input:
        table: pedidos_processados
      timeout: 10s

    - id: notificar
      name: "Enviar Notificação"
      service: processador-de-eventos
      action: notify
      dependsOn: [persistir]
      input:
        channel: email
        template: confirmacao-pedido
      timeout: 5s
      # Falha aqui não cancela o pipeline
      continueOnError: true

  onSuccess:
    - action: incrementMetric
      metric: pedidos.processados.sucesso

  onFailure:
    - action: sendAlert
      channel: slack
      severity: warning
```

---

## Passo 5: Aplicar o Pipeline

```bash
nexaflow pipeline apply -f pipeline.yaml
```

```
✓ Pipeline "processar-pedidos" criado no namespace "meu-projeto"
```

Valide a configuração:

```bash
nexaflow pipeline validate -f pipeline.yaml
```

```
✓ Schema válido
✓ Serviços referenciados existem e estão acessíveis
✓ Dependências entre steps não formam ciclos
✓ Triggers configurados corretamente
Pipeline "processar-pedidos" é válido.
```

---

## Passo 6: Executar o Pipeline Manualmente

Para testar sem precisar de uma mensagem na fila, execute o pipeline diretamente com dados de exemplo:

```bash
nexaflow pipeline run processar-pedidos \
  --input '{"pedido_id": "PED-001", "cliente_id": "CLT-42", "itens": [{"sku": "PROD-001", "qtd": 2}]}'
```

Acompanhe a execução em tempo real:

```bash
nexaflow pipeline logs processar-pedidos --run-id <run-id> --follow
```

Exemplo de saída:

```
[10:32:01] Pipeline processar-pedidos iniciado (run: rn-7f3a2b1c)
[10:32:01] ▶ Step "validar" iniciado
[10:32:01] ✓ Step "validar" concluído em 48ms
[10:32:01] ▶ Step "enriquecer" iniciado
[10:32:02] ✓ Step "enriquecer" concluído em 312ms
[10:32:02] ▶ Step "calcular-frete" iniciado
[10:32:02] ✓ Step "calcular-frete" concluído em 87ms
[10:32:02] ▶ Step "persistir" iniciado
[10:32:02] ✓ Step "persistir" concluído em 23ms
[10:32:02] ▶ Step "notificar" iniciado
[10:32:03] ✓ Step "notificar" concluído em 156ms
[10:32:03] ✓ Pipeline concluído com sucesso em 626ms
```

---

## Passo 7: Visualizar no Painel

Acesse o Control Plane em `http://localhost:8080` e navegue até **Pipelines > processar-pedidos**. Você verá:

- **Grafo de Execução**: Visualização do DAG com o status de cada step.
- **Histórico de Runs**: Todas as execuções com métricas de duração e taxa de sucesso.
- **Logs**: Logs agregados de todos os steps.
- **Métricas**: Throughput, latência e taxa de erro ao longo do tempo.

---

## Passo 8: Ativar o Trigger de Fila

Para que o pipeline passe a consumir eventos automaticamente:

```bash
nexaflow pipeline enable processar-pedidos
```

Envie uma mensagem de teste para a fila:

```bash
nexaflow queue publish pedidos-entrada \
  --data '{"pedido_id": "PED-002", "cliente_id": "CLT-99", "itens": [{"sku": "PROD-007", "qtd": 1}]}'
```

O pipeline será acionado automaticamente em segundos.

---

## Resumo

Você acabou de:

- Criar um namespace isolado para seu projeto.
- Registrar um serviço no NexaFlow.
- Definir um pipeline multi-step com dependências, retry e tratamento de erros.
- Executar e monitorar o pipeline.
- Ativar o consumo automático de eventos.

---

## Próximos Passos

- [Configuração Avançada](./configuration.md) — Variáveis de ambiente, segredos e ajustes de performance.
- [Guia de Autenticação e RBAC](../guides/authentication.md) — Controle de acesso granular.
- [Guia de Banco de Dados](../guides/database/overview.md) — Integrações e migrações.
- [Referência de Pipeline YAML](../reference/pipeline-spec.md) — Todas as opções disponíveis.

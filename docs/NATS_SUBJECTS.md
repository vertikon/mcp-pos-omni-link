# NATS Subjects Documentation

Este documento descreve todos os subjects NATS utilizados no MCP-HULK para comunicação entre serviços.

## Visão Geral

O MCP-HULK utiliza NATS JetStream para comunicação assíncrona entre componentes. Os subjects seguem o padrão hierárquico do NATS.

## Convenções de Nomenclatura

- **Formato:** `mcp-pos-omni-link.<componente>.<ação>.<recurso>`
- **Exemplo:** `mcp-pos-omni-link.state.update.mcp`
- **Wildcards:** `*` para qualquer palavra, `>` para qualquer sufixo

## Subjects por Componente

### State Management (B3)

#### Estado de MCPs
- `mcp-pos-omni-link.state.mcp.create` - Criação de novo MCP
- `mcp-pos-omni-link.state.mcp.update` - Atualização de MCP existente
- `mcp-pos-omni-link.state.mcp.delete` - Exclusão de MCP
- `mcp-pos-omni-link.state.mcp.snapshot` - Criação de snapshot de estado

#### Eventos de Estado
- `mcp-pos-omni-link.state.events.>` - Todos os eventos de estado
- `mcp-pos-omni-link.state.events.mcp` - Eventos relacionados a MCPs
- `mcp-pos-omni-link.state.events.template` - Eventos relacionados a templates
- `mcp-pos-omni-link.state.events.deployment` - Eventos relacionados a deployments

#### Cache
- `mcp-pos-omni-link.state.cache.invalidate` - Invalidação de cache
- `mcp-pos-omni-link.state.cache.update` - Atualização de cache

### MCP Protocol (B2)

#### Operações MCP
- `mcp-pos-omni-link.mcp.generate` - Geração de projeto MCP
- `mcp-pos-omni-link.mcp.validate` - Validação de projeto MCP
- `mcp-pos-omni-link.mcp.deploy` - Deploy de projeto MCP
- `mcp-pos-omni-link.mcp.status` - Status de operações MCP

#### Handlers
- `mcp-pos-omni-link.mcp.handlers.>` - Todos os handlers MCP
- `mcp-pos-omni-link.mcp.handlers.tools` - Handlers de tools
- `mcp-pos-omni-link.mcp.handlers.resources` - Handlers de resources

### AI Layer (B6)

#### Operações de IA
- `mcp-pos-omni-link.ai.chat` - Requisições de chat
- `mcp-pos-omni-link.ai.rag` - Operações de RAG
- `mcp-pos-omni-link.ai.memory` - Operações de memória
- `mcp-pos-omni-link.ai.finetune` - Operações de fine-tuning

#### Modelos
- `mcp-pos-omni-link.ai.models.>` - Operações com modelos
- `mcp-pos-omni-link.ai.models.load` - Carregamento de modelo
- `mcp-pos-omni-link.ai.models.unload` - Descarregamento de modelo

### Infrastructure (B7)

#### Mensageria
- `mcp-pos-omni-link.infrastructure.messaging.>` - Mensagens de infraestrutura
- `mcp-pos-omni-link.infrastructure.storage.>` - Operações de storage
- `mcp-pos-omni-link.infrastructure.compute.>` - Operações de compute

### Services Layer (B15)

#### Orquestração
- `mcp-pos-omni-link.services.orchestration.>` - Operações de orquestração
- `mcp-pos-omni-link.services.workflows.>` - Workflows de serviços

### Monitoring (B14)

#### Métricas
- `mcp-pos-omni-link.monitoring.metrics.>` - Publicação de métricas
- `mcp-pos-omni-link.monitoring.alerts` - Alertas do sistema

#### Health Checks
- `mcp-pos-omni-link.monitoring.health.>` - Health checks de componentes

## Padrões de Uso

### Request/Response
Para operações síncronas, use o padrão request/reply do NATS:
- **Request:** `mcp-pos-omni-link.<componente>.<ação>`
- **Reply:** `_INBOX.<unique-id>`

### Pub/Sub
Para eventos assíncronos:
- **Publisher:** Publica em `mcp-pos-omni-link.<componente>.<evento>`
- **Subscriber:** Subscreve em `mcp-pos-omni-link.<componente>.<evento>` ou `mcp-pos-omni-link.<componente>.>` para múltiplos eventos

### JetStream
Para garantia de entrega e persistência:
- **Stream:** `MCP_HULK_STREAM`
- **Consumer:** `mcp-pos-omni-link-consumer-<componente>`

## Exemplos de Uso

### Publicar Evento de Criação de MCP
```go
nc.Publish("mcp-pos-omni-link.state.mcp.create", data)
```

### Subscrever a Todos os Eventos de Estado
```go
nc.Subscribe("mcp-pos-omni-link.state.events.>", handler)
```

### Request/Response para Validação
```go
msg, err := nc.Request("mcp-pos-omni-link.mcp.validate", data, timeout)
```

## Segurança

- Todos os subjects são prefixados com `mcp-pos-omni-link.` para evitar conflitos
- Use autenticação NATS para proteger os subjects
- Considere usar JetStream para operações críticas que requerem garantia de entrega

## Manutenção

Este documento deve ser atualizado sempre que novos subjects forem adicionados ao sistema.

**Última atualização:** 2025-11-18


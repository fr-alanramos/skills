---
name: write-fr-doc
description: Generate structured PT-BR service/API docs (technical terms in EN) via code analysis + user interview. Focus on the "why". Trigger when the user asks to document a project, create a README, or mentions "documentação", "README", or "docs".
---

# Write FR Doc

Generate clear, objective documentation for services and APIs, focusing on the "why" (why it exists, why this decision) rather than the "how". The documentation must be readable by new developers and by AIs performing future maintenance.

> **Output language:** Portuguese (clean, objective) with technical terms in English. These instructions are in English for AI comprehension; the generated docs follow the language rules in Phase 3.

## Workflow

### Phase 1: Automated Analysis

Scan the source code to extract technical information:

**Search for:**
- **Routes/endpoints**: controllers, handlers, route files (grep for `router`, `handler`, `@Get`, `@Post`, `app.get`, etc.)
- **Dependencies**: DB connections, queues, external services (grep for `postgres`, `redis`, `kafka`, `rabbitmq`, `grpc`)
- **Workers/consumers**: async processors (grep for `consumer`, `worker`, `listener`, `@Subscribe`)
- **Cron jobs**: schedulers (grep for `cron`, `schedule`, `@Scheduled`)
- **gRPC**: `.proto` files (glob for `**/*.proto`)
- **Observability**: metrics, structured logs, tracing (grep for `prometheus`, `metrics`, `zerolog`, `opentelemetry`)
- **Setup**: `docker-compose.yml`, `Makefile`, `.env.example`, dev scripts

**Read key files:**
- `package.json`, `go.mod`, `Cargo.toml`, `pom.xml` (dependencies)
- Existing `README.md` (prior context)
- Directory structure (architecture)

### Phase 2: Interview

Ask the user what the code does not reveal:

1. **Overview**: What business problem does this service solve? (1-2 sentences)
2. **Main flow**: Describe the end-to-end flow in natural language
3. **Business rules**: Non-obvious behaviors, limits, timeouts, retries, idempotency
4. **Maintainers**: Who owns this service? (@handles)
5. **Status**: `em migração` | `estável` | `depreciado`
6. **Migration strategy** (if applicable): Context, approach, compatibility

### Phase 3: Generation

Assemble the documentation by adapting the template:

**Adaptation rules:**
- Remove non-applicable sections (e.g., "gRPC" if it doesn't use gRPC)
- Add extra sections if relevant (e.g., "Autenticação", "Rate Limiting")
- Fill in only confirmed information — do not invent data
- Use `[TODO: descrever X]` for missing information the user must complete

**Writing rules:**
- **Language**: Clean, objective Portuguese with technical terms in English (e.g., "endpoint", "worker", "cache", "retry")
- **Focus on the "why"**: Explain why the service exists, why it uses this technology, why this architectural decision
- **Avoid**: "Este serviço é responsável por..." → prefer "Processa pedidos de recarga..."
- **Be specific**: "PostgreSQL (banco principal)" instead of "banco de dados"
- **Code**: Do not include inline code — reference files (e.g., "veja `src/handlers/order.go`")

**Output:**
- If `README.md` does not exist at the root: create it directly
- If `README.md` already exists: ask the user whether to overwrite or save elsewhere (e.g., `docs/README.md`)

### Phase 4: Detailed Docs (Optional)

For complex flows (>5-7 steps or with sub-flows), create separate docs in `docs/`:

**When to create:**
- Flow has more than 5-7 distinct steps
- There are sub-flows or important conditional branches
- Complex business rules that would clutter the README
- Multiple actors/systems involved

**Naming:** `docs/<workflow-name>.md` in kebab-case English (e.g., `docs/create-order.md`, `docs/payment-reconciliation.md`)

See [WORKFLOW_TEMPLATE.md](WORKFLOW_TEMPLATE.md) for the full workflow doc template.

**In the main README:** Reference the detailed docs in the "Fluxo de Negócio" section:

```md
## Fluxo de Negócio

Visão geral dos principais fluxos do serviço:

- **Criação de pedido**: Validação, persistência e publicação de eventos → veja [docs/create-order.md](docs/create-order.md)
- **Reconciliação de pagamentos**: Processamento assíncrono de confirmações → veja [docs/payment-reconciliation.md](docs/payment-reconciliation.md)
```

## Templates

- [DOCUMENTATION_TEMPLATE.md](DOCUMENTATION_TEMPLATE.md) — Main README template (PT-BR output)
- [WORKFLOW_TEMPLATE.md](WORKFLOW_TEMPLATE.md) — Detailed workflow docs template (PT-BR output)

## Quality Checklist

Before delivering, verify:

- [ ] Visão Geral is understandable by someone who has never seen the code
- [ ] Fluxo de Negócio describes the full path step by step
- [ ] Dependências Externas lists all services/databases/queues
- [ ] Rotas documented (even if summarized, with reference to OpenAPI)
- [ ] Workers/Cron Jobs explain retry, DLQ, idempotency
- [ ] Observabilidade covers logs, metrics, and tracing
- [ ] "Como Rodar Localmente" works (tested commands)
- [ ] Non-applicable sections were removed (not marked as "N/A")
- [ ] Correct Portuguese, technical terms in English
- [ ] Focus on the "why" rather than the "how"
- [ ] Complex flows (>5-7 steps) have separate docs in `docs/`
- [ ] Detailed docs include a mermaid diagram and are referenced in the README

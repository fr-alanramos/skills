---
name: write-fr-doc
description: Gera documentação de serviços/APIs seguindo template estruturado em português com termos técnicos em inglês. Analisa código-fonte automaticamente e entrevista o usuário para extrair contexto de negócio. Use quando o usuário pedir para documentar um projeto, criar README, escrever documentação de serviço/API, ou mencionar "documentação", "README", "docs".
---

# Write FR Doc

Gera documentação clara e objetiva para serviços e APIs, focando no "why" (por que existe, por que essa decisão) ao invés do "how". A documentação deve ser legível por desenvolvedores novos e por IAs.

## Workflow

### Fase 1: Análise Automática

Escaneie o código-fonte para extrair informações técnicas:

**Busque por:**
- **Rotas/endpoints**: controllers, handlers, arquivos de rota (grep por `router`, `handler`, `@Get`, `@Post`, `app.get`, etc.)
- **Dependências**: conexões de banco, filas, serviços externos (grep por `postgres`, `redis`, `kafka`, `rabbitmq`, `grpc`)
- **Workers/consumers**: processadores assíncronos (grep por `consumer`, `worker`, `listener`, `@Subscribe`)
- **Cron jobs**: agendamentos (grep por `cron`, `schedule`, `@Scheduled`)
- **gRPC**: arquivos `.proto` (glob por `**/*.proto`)
- **Observabilidade**: métricas, logs estruturados, tracing (grep por `prometheus`, `metrics`, `zerolog`, `opentelemetry`)
- **Setup**: `docker-compose.yml`, `Makefile`, `.env.example`, scripts de desenvolvimento

**Leia arquivos-chave:**
- `package.json`, `go.mod`, `Cargo.toml`, `pom.xml` (dependências)
- `README.md` existente (contexto prévio)
- Estrutura de diretórios (arquitetura)

### Fase 2: Entrevista

Pergunte ao usuário o que o código não revela:

1. **Visão geral**: Qual problema de negócio esse serviço resolve? (1-2 frases)
2. **Fluxo principal**: Descreva o fluxo de ponta a ponta em linguagem natural
3. **Regras de negócio**: Comportamentos não óbvios, limites, timeouts, retries, idempotência
4. **Responsáveis**: Quem mantém esse serviço? (@handles)
5. **Status**: `em migração` | `estável` | `depreciado`
6. **Estratégia de migração** (se aplicável): Contexto, abordagem, compatibilidade

### Fase 3: Geração

Monte a documentação adaptando o template:

**Regras de adaptação:**
- Remova seções não aplicáveis (ex: "gRPC" se não usa gRPC)
- Adicione seções extras se relevante (ex: "Autenticação", "Rate Limiting")
- Preencha apenas com informações confirmadas — não invente dados
- Use `[TODO: descrever X]` para informações faltantes que o usuário deve completar

**Regras de escrita:**
- **Idioma**: Português limpo e objetivo, termos técnicos em inglês (ex: "endpoint", "worker", "cache", "retry")
- **Foco no "why"**: Explique por que o serviço existe, por que usa essa tecnologia, por que essa decisão de arquitetura
- **Evite**: "Este serviço é responsável por..." → prefira "Processa pedidos de recarga..."
- **Seja específico**: "PostgreSQL (banco principal)" ao invés de "banco de dados"
- **Código**: Não inclua código inline — referencie arquivos (ex: "veja `src/handlers/order.go`")

**Output:**
- Se `README.md` não existe na raiz: crie diretamente
- Se `README.md` já existe: pergunte ao usuário se quer sobrescrever ou salvar em outro local (ex: `docs/README.md`)

### Fase 4: Docs Detalhados (Opcional)

Para fluxos complexos (>5-7 passos ou com sub-fluxos), crie docs separados em `docs/`:

**Quando criar:**
- Fluxo tem mais de 5-7 passos distintos
- Há sub-fluxos ou branches condicionais importantes
- Regras de negócio complexas que poluiriam o README
- Múltiplos atores/sistemas envolvidos

**Nomenclatura:** `docs/<workflow-name>.md` em kebab-case inglês (ex: `docs/create-order.md`, `docs/payment-reconciliation.md`)

Veja [WORKFLOW_TEMPLATE.md](WORKFLOW_TEMPLATE.md) para o template completo de workflows.

**No README principal:** Referencie os docs detalhados na seção "Fluxo de Negócio":

```md
## Fluxo de Negócio

Visão geral dos principais fluxos do serviço:

- **Criação de pedido**: Validação, persistência e publicação de eventos → veja [docs/create-order.md](docs/create-order.md)
- **Reconciliação de pagamentos**: Processamento assíncrono de confirmações → veja [docs/payment-reconciliation.md](docs/payment-reconciliation.md)
```

## Templates

- [DOCUMENTATION_TEMPLATE.md](DOCUMENTATION_TEMPLATE.md) — Template do README principal
- [WORKFLOW_TEMPLATE.md](WORKFLOW_TEMPLATE.md) — Template para docs de workflows detalhados

## Checklist de Qualidade

Antes de entregar, verifique:

- [ ] Visão Geral compreensível por quem nunca viu o código
- [ ] Fluxo de Negócio descreve o caminho completo passo a passo
- [ ] Dependências Externas lista todos os serviços/bancos/filas
- [ ] Rotas documentadas (mesmo que resumidas, com referência ao OpenAPI)
- [ ] Workers/Cron Jobs explicam retry, DLQ, idempotência
- [ ] Observabilidade cobre logs, métricas e tracing
- [ ] "Como Rodar Localmente" funciona (comandos testados)
- [ ] Seções não aplicáveis foram removidas (não marcadas como "N/A")
- [ ] Português correto, termos técnicos em inglês
- [ ] Foco no "why" ao invés do "how"
- [ ] Fluxos complexos (>5-7 passos) têm docs separados em `docs/`
- [ ] Docs detalhados incluem diagrama mermaid e são referenciados no README

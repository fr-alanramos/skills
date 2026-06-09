# [Nome do Serviço]

> **Versão:** 1.0.0
> **Status:** `em migração` | `estável` | `depreciado`
> **Tipo:** `REST API` | `Worker` | `gRPC` | `Cron Job`
> **Responsáveis:** @dev1, @dev2

---

## Visão Geral

Descrição objetiva do que esse serviço faz e qual problema de negócio ele resolve. Deve ser compreensível por desenvolvedores que nunca viram o código, e por IAs que estejam sendo usadas para dar manutenção futuramente.

**Exemplo:** _"Responsável por processar pedidos de recarga de crédito, validar os dados financeiros e publicar eventos de confirmação na fila de downstream."_

---

## Fluxo de Negócio

Descreva o fluxo de ponta a ponta em linguagem natural, passo a passo.

1. O cliente envia uma requisição com os dados de X.
2. O serviço valida Y e Z.
3. Caso a validação passe, consulta o banco de dados para verificar W.
4. Publica o evento `nome.do.evento` na fila/tópico `nome-da-fila`.
5. Retorna resposta de sucesso ao cliente.

> **Regras de negócio importantes:**
>
> - Regra 1: descreva aqui qualquer comportamento não óbvio.
> - Regra 2: limites, timeouts, retries, idempotência, etc.

---

## Dependências Externas

| Dependência       | Tipo               | Uso                                    |
| ----------------- | ------------------ | -------------------------------------- |
| `postgres-main`   | PostgreSQL         | Leitura/escrita de pedidos             |
| `redis-cache`     | Redis              | Cache de sessão                        |
| `payments.events` | Kafka (consumidor) | Eventos de pagamento recebidos         |
| `orders.created`  | Kafka (produtor)   | Eventos publicados ao confirmar pedido |
| `payment-service` | gRPC               | Validação de pagamento                 |

---

## Rotas

> O contrato completo de cada rota (body, headers, responses) está documentado no **OpenAPI/Swagger** gerado pelo serviço, disponível em `/swagger` (ou `docs/openapi.yaml`).

| Método  | Rota                    | Descrição                  |
| ------- | ----------------------- | -------------------------- |
| `POST`  | `/v2/orders`            | Cria um novo pedido        |
| `GET`   | `/v2/orders/:id`        | Consulta um pedido pelo ID |
| `PATCH` | `/v2/orders/:id/cancel` | Cancela um pedido pendente |

---

## Workers e Cron Jobs

> Remova a subseção que não se aplicar.

### Workers

#### `payments.events` (Kafka)

**Consumer group:** `orders-service-consumer`
**Retry:** 3 tentativas com backoff exponencial — DLQ: `payments.events.dlq`

O worker escuta eventos de pagamento e atualiza o status do pedido correspondente. Em caso de evento desconhecido, a mensagem é ignorada sem erro.

---

#### `[nome do worker]` ([sistema])

Descrição do worker.

---

### Cron Jobs

#### Reconciliação de pedidos pendentes

**Expressão:** `0 2 * * *` _(todo dia às 02:00 UTC)_
**Timeout:** 10 minutos | **Idempotente:** sim

Varre pedidos com status `pending` há mais de 24h e os marca como `expired`, disparando o evento `order.expired` para notificação do cliente.

---

## gRPC

> O serviço expõe uma interface gRPC. Os arquivos `.proto` estão em `proto/`.

| Service            | Descrição                                        |
| ------------------ | ------------------------------------------------ |
| `OrderService`     | Criação e consulta de pedidos via gRPC           |
| `ReconcileService` | Trigger manual de reconciliação para uso interno |

---

## Estratégia de Migração

> Remova esta seção se o serviço não estiver em processo de migração.

### Contexto

Descreva o que existia antes, o que mudou e por quê a refatoração foi necessária.

### Abordagem

**Tipo:** `Rota nova (breaking change)` | `Feature flag` | `Rollout gradual` | `Shadow mode`

Descreva a estratégia. Exemplo: a rota `/v1/orders` é mantida para clientes legados enquanto os novos já usam `/v2/orders`. A migração ocorre sob demanda, coordenada com o time de negócio.

### Compatibilidade

| Versão/Rota       | Status    | Clientes             | Descontinuação prevista |
| ----------------- | --------- | -------------------- | ----------------------- |
| `POST /v1/orders` | ⚠️ Legado | Cliente A, Cliente B | 2024-06-01              |
| `POST /v2/orders` | ✅ Atual  | Clientes novos       | —                       |

### Diferenças entre versões

| Aspecto                  | V1 (legado)                     | V2 (atual)             |
| ------------------------ | ------------------------------- | ---------------------- |
| Autenticação             | API Key no header               | Bearer JWT             |
| Identificador do cliente | `client_code` (string)          | UUID padrão            |
| Formato de erro          | HTTP 200 com `"success": false` | HTTP 4xx/5xx semântico |

---

## Observabilidade

**Logs:** Estruturado em JSON via `zerolog`. Campos padrão: `trace_id`, `service`, `level`, `message`.

**Métricas** (Prometheus em `/metrics`):

| Métrica                              | Tipo      | Descrição                |
| ------------------------------------ | --------- | ------------------------ |
| `orders_created_total`               | Counter   | Total de pedidos criados |
| `orders_processing_duration_seconds` | Histogram | Tempo de processamento   |

**Tracing:** OpenTelemetry exportado para Jaeger/Tempo. Span root: `orders.create`.

---

## Configuração

Todas as variáveis de ambiente podem ser definidas em `.env` (veja `.env.example`). A tabela abaixo indica quais variáveis são utilizadas por cada workload do Makefile.

> **Escopo dos workloads:** apenas targets que executam o projeto com argumentos ou jobs distintos (ex.: `server`, `requeue`, `migrate-up`). Comandos de geração (mocks, SQL, proto, etc.) e utilitários (lint, test) são omitidos.

| Variável                | Padrão                       | Descrição                                                          | `server` | `requeue` | `migrate-up` |
| ----------------------- | ---------------------------- | ------------------------------------------------------------------ | :------: | :-------: | :----------: |
| `APP_ENV`               | `development`                | Ambiente de execução (`development`, `staging`, `production`)      |    ✓     |     ✓     |      ✓       |
| `APP_PORT`              | `8080`                       | Porta HTTP do serviço                                              |    ✓     |     -     |      -       |
| `APP_HOST`              | `0.0.0.0`                    | Host de bind do servidor                                           |    ✓     |     -     |      -       |
| `LOG_LEVEL`             | `info`                       | Nível de log (`debug`, `info`, `warn`, `error`)                    |    ✓     |     ✓     |      -       |
| `DATABASE_URL`          | —                            | Connection string do PostgreSQL                                    |    ✓     |     ✓     |      ✓       |
| `DATABASE_MAX_CONNS`    | `10`                         | Máximo de conexões no pool do banco                                |    ✓     |     ✓     |      -       |
| `REDIS_URL`             | `redis://localhost:6379`     | Connection string do Redis                                         |    ✓     |     ✓     |      -       |
| `KAFKA_BROKERS`         | —                            | Lista de brokers Kafka separados por vírgula                       |    ✓     |     ✓     |      -       |
| `KAFKA_CONSUMER_GROUP`  | `service-consumer`           | Consumer group dos workers Kafka                                   |    ✓     |     ✓     |      -       |
| `OTEL_EXPORTER_ENDPOINT`| —                            | Endpoint do collector OpenTelemetry                                |    ✓     |     ✓     |      -       |

> **Legenda:** `✓` = workload utiliza a variável; `-` = não aplicável.

> Adicione ou remova colunas de workload conforme os targets de execução do `Makefile` do projeto.

---

## Como Rodar Localmente

```bash
# Subir dependências
docker compose up -d

# Copiar variáveis de ambiente
cp .env.example .env

# Rodar o serviço
go run ./cmd/server

# Testes
go test ./... -v
```

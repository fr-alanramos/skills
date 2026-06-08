# [Nome do Workflow]

> **Contexto:** [1-2 frases sobre quando/por que esse fluxo existe]
> **Trigger:** [O que inicia esse fluxo — ex: requisição HTTP, evento Kafka, cron job]
> **Atores:** [Sistemas/serviços envolvidos]

---

## Fluxo

```mermaid
graph TD
    A[Início] --> B{Validação}
    B -->|OK| C[Processamento]
    B -->|Falha| D[Erro]
    C --> E[Fim]
```

---

## Passo a Passo

1. **Passo 1**: Descrição do que acontece
   - Detalhe técnico relevante se necessário
2. **Passo 2**: Descrição do que acontece
   - Sub-passo se necessário
3. **Passo 3**: Descrição do que acontece

---

## Regras de Negócio

- Regra específica desse fluxo
- Edge cases e comportamentos não óbvios
- Limites, timeouts, retries

---

## Tratamento de Erros

| Cenário de Erro         | Ação                          |
| ----------------------- | ----------------------------- |
| Validação falha         | Retorna 400 com detalhes      |
| Timeout no serviço X    | Retry com backoff (3x)        |
| Mensagem inválida       | Envia para DLQ                |

---

## Exemplos

### Cenário 1: [Nome do cenário]

Descrição breve do cenário e resultado esperado.

### Cenário 2: [Nome do cenário]

Descrição breve do cenário e resultado esperado.

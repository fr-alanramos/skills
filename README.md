# Repositório de Skills para Agentes

Repositório de habilidades (skills) para agentes de IA.

## Instalação

Clone este repositório no diretório `~/.agents`:

```bash
git clone <url-do-repo> ~/.agents
```

O agente carrega automaticamente as skills a partir deste caminho. Após o clone, as skills ficam disponíveis imediatamente.

> Caso o diretório `~/.agents` já exista, faça backup antes de clonar ou clone em outro local e configure o caminho no seu agente.

## Skills

### Ponytail

Modo de desenvolvimento preguiçoso: a solução mais simples que funciona. YAGNI, stdlib antes de código custom, uma linha antes de cinquenta. Níveis: `lite`, `full` (padrão), `ultra`.

| Skill               | Descrição                                                                                                                                                                                                                  |
| ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **ponytail**        | Força a solução mais curta que funciona. Questiona se a tarefa precisa existir, prioriza stdlib e features nativas antes de dependências. Ativo em qualquer tarefa de código.                                             |
| **ponytail-review** | Code review focado em over-engineering. Uma linha por achado: localização, o que cortar, o que substitui. Complementa review de correção — caça só complexidade desnecessária.                                              |
| **ponytail-audit**  | Auditoria de over-engineering em todo o repositório. Lista ranqueada do que deletar, simplificar ou trocar por stdlib/native. Relatório único, não aplica correções.                                                        |
| **ponytail-debt**   | Coleta comentários `ponytail:` do código em um ledger de dívida técnica deliberada — atalhos marcados com teto e caminho de upgrade, para não virarem "depois nunca".                                                      |
| **ponytail-gain**   | Scoreboard de impacto medido: menos código, menos custo, mais velocidade (medianas de benchmark). Exibição única, não persistente.                                                                                          |
| **ponytail-help**   | Cartão de referência rápida para todos os modos, skills e comandos do ecossistema ponytail. Exibição única, não persistente.                                                                                                 |

### Desenvolvimento

| Skill                      | Descrição                                                                                                                                                                                                                                  |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **golang-fr**              | Boas práticas Go: código limpo, concorrência (goroutines, channels, context, sync), generics, gRPC básico, testes (stdlib, testify, mockery) e layout de Clean Architecture (`internal/`).                                                 |
| **tdd**                    | Desenvolvimento orientado a testes com ciclo red-green-refactor. Foco em testes de integração via interfaces públicas, fatias verticais (um teste → uma implementação → repete).                                                           |
| **code-review**            | Review de mudanças desde um ponto fixo (commit, branch, tag ou merge-base) em dois eixos — **Standards** (código segue os padrões do repo?) e **Spec** (código corresponde à issue/PRD?). Sub-agentes paralelos, resultado lado a lado.    |
| **logging-best-practices** | Boas práticas de logging com foco em **wide events** (canonical log lines): um evento rico em contexto por requisição por serviço. Permite debugging e analytics poderosos. Inclui regras de estrutura, contexto, wide events e pitfalls. |

### Design & Decisões

| Skill                             | Descrição                                                                                                                                                                                                                                  |
| --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **grill-me**                      | Entrevista implacável sobre seu plano ou design. Explora cada ramo da árvore de decisão até haver entendimento compartilhado. Perguntas uma a uma.                                                                                         |
| **grill-with-docs**               | Igual ao grill-me, mas confronta seu plano contra o domínio do projeto (CONTEXT.md, ADRs) e atualiza documentação conforme decisões se cristalizam.                                                                                        |
| **grilling**                      | Entrevista implacável sobre plano ou design para stress-test antes de construir. Percorre cada ramo da árvore de decisão, uma pergunta por vez, com resposta recomendada. Dispara em frases com "grill".                                   |
| **improve-codebase-architecture** | Encontra oportunidades de aprofundamento arquitetural — refatorações que transformam módulos rasos em profundos. Usa linguagem de domínio do projeto para nomear seams.                                                                    |
| **domain-modeling**               | Constrói e afia o modelo de domínio do projeto. Desafia termos, inventa cenários de borda e escreve glossário (`CONTEXT.md`) e decisões (`docs/adr/`) assim que cristalizam. Disciplina ativa — muda o modelo, não só consome vocabulário. |

### OpenSpec — Workflow de Mudanças

**[OpenSpec](https://github.com/Fission-AI/OpenSpec)** é um workflow spec-driven para agentes de IA. A ideia é que cada mudança no código seja precedida por uma proposta com artefatos estruturados: `proposal.md` (o quê e porquê), `design.md` (como), `specs/` (especificações detalhadas) e `tasks.md` (passos de implementação). O CLI gerencia o ciclo de vida: explorar → propor → implementar → arquivar.

| Skill                       | Descrição                                                                                                                                                    |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **openspec-explore**        | Modo exploração — parceiro de pensamento para explorar ideias, investigar problemas e clarificar requisitos. Sem código, só raciocínio.                      |
| **openspec-propose**        | Propõe uma nova mudança com todos os artefatos gerados de uma vez: `proposal.md` (o quê e porquê), `design.md` (como), `tasks.md` (passos de implementação). |
| **openspec-apply-change**   | Implementa tarefas de uma mudança OpenSpec existente, seguindo `tasks.md`.                                                                                   |
| **openspec-archive-change** | Finaliza e arquiva uma mudança concluída no workflow experimental.                                                                                           |

> As skills OpenSpec requerem o CLI `openspec` instalado. Instale com `npm install -g @fission-ai/openspec` (consulte o [repositório oficial](https://github.com/Fission-AI/OpenSpec)).

### Ensino & Documentação

| Skill             | Descrição                                                                                                                                                                          |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **teach**         | Ensina ao usuário uma nova skill ou conceito dentro do workspace. Stateful e multi-sessão: mantém `MISSION.md`, materiais de referência e registro de aprendizado.                 |
| **write-a-skill** | Cria novas skills de agente com estrutura adequada, progressive disclosure e recursos bundled (scripts, referências, templates).                                                   |
| **write-fr-doc**  | Gera documentação estruturada de serviços/APIs em PT-BR (termos técnicos em EN) via análise de código + entrevista com o usuário. Foco no "why". Dispara ao documentar projeto, criar README, ou mencionar "documentação", "README", "docs". |

---

## Estrutura do Repositório

```
├── skills/
│   ├── ponytail/                      → SKILL.md
│   ├── ponytail-audit/                → SKILL.md
│   ├── ponytail-debt/                 → SKILL.md
│   ├── ponytail-gain/                 → SKILL.md
│   ├── ponytail-help/                 → SKILL.md
│   ├── ponytail-review/               → SKILL.md
│   ├── code-review/                   → SKILL.md
│   ├── domain-modeling/               → SKILL.md + ADR-FORMAT.md + CONTEXT-FORMAT.md
│   ├── golang-fr/                     → SKILL.md + references/
│   ├── grill-me/                      → SKILL.md
│   ├── grill-with-docs/               → SKILL.md
│   ├── grilling/                      → SKILL.md
│   ├── improve-codebase-architecture/ → SKILL.md + DEEPENING.md + INTERFACE-DESIGN.md + LANGUAGE.md
│   ├── logging-best-practices/        → SKILL.md + rules/ (context.md, pitfalls.md, structure.md, wide-events.md)
│   ├── openspec-apply-change/         → SKILL.md
│   ├── openspec-archive-change/       → SKILL.md
│   ├── openspec-explore/              → SKILL.md
│   ├── openspec-propose/              → SKILL.md
│   ├── tdd/                           → SKILL.md + tests.md + mocking.md
│   ├── teach/                         → SKILL.md + *-FORMAT.md (MISSION/GLOSSARY/LEARNING-RECORD/RESOURCES)
│   ├── write-a-skill/                 → SKILL.md
│   └── write-fr-doc/                  → SKILL.md + DOCUMENTATION_TEMPLATE.md + WORKFLOW_TEMPLATE.md
├── .skill-lock.json
└── README.md
```

## Uso

As skills são carregadas automaticamente pelo agente quando o contexto da conversa corresponde à descrição da skill. Você também pode invocá-las explicitamente com comandos como `/ponytail`, `/grill-me`, `/tdd`, `/teach`, etc.

Para ajuda rápida sobre os modos ponytail: `/ponytail-help`

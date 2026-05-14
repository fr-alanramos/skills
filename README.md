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

### Comunicação

| Skill              | Descrição                                                                                                                                                                               |
| ------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **caveman**        | Modo de comunicação ultra-comprimido. Reduz uso de tokens em ~75% mantendo precisão técnica. Níveis: `lite`, `full` (padrão), `ultra`, `wenyan-lite`, `wenyan-full`, `wenyan-ultra`.    |
| **caveman-commit** | Gerador de mensagens de commit ultra-enxutas no formato [Conventional Commits](https://www.conventionalcommits.org/). Assunto ≤50 caracteres. Corpo só quando o "porquê" não for óbvio. |
| **caveman-help**   | Cartão de referência rápida para todos os modos, skills e comandos do ecossistema caveman. Exibição única, não persistente.                                                             |
| **caveman-review** | Comentários de code review ultra-comprimidos. Uma linha por achado: localização, problema, correção. Corta ruído e preserva o sinal acionável.                                          |

### Desenvolvimento

| Skill         | Descrição                                                                                                                                                                                  |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **golang-fr** | Boas práticas Go: código limpo, concorrência (goroutines, channels, context, sync), generics, gRPC básico, testes (stdlib, testify, mockery) e layout de Clean Architecture (`internal/`). |
| **tdd**       | Desenvolvimento orientado a testes com ciclo red-green-refactor. Foco em testes de integração via interfaces públicas, fatias verticais (um teste → uma implementação → repete).           |

### Design & Decisões

| Skill                             | Descrição                                                                                                                                                               |
| --------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **grill-me**                      | Entrevista implacável sobre seu plano ou design. Explora cada ramo da árvore de decisão até haver entendimento compartilhado. Perguntas uma a uma.                      |
| **grill-with-docs**               | Igual ao grill-me, mas confronta seu plano contra o domínio do projeto (CONTEXT.md, ADRs) e atualiza documentação conforme decisões se cristalizam.                     |
| **improve-codebase-architecture** | Encontra oportunidades de aprofundamento arquitetural — refatorações que transformam módulos rasos em profundos. Usa linguagem de domínio do projeto para nomear seams. |

### OpenSpec — Workflow de Mudanças

**[OpenSpec](https://github.com/Fission-AI/OpenSpec)** é um workflow spec-driven para agentes de IA. A ideia é que cada mudança no código seja precedida por uma proposta com artefatos estruturados: `proposal.md` (o quê e porquê), `design.md` (como), `specs/` (especificações detalhadas) e `tasks.md` (passos de implementação). O CLI gerencia o ciclo de vida: explorar → propor → implementar → arquivar.

| Skill                       | Descrição                                                                                                                                                    |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **openspec-explore**        | Modo exploração — parceiro de pensamento para explorar ideias, investigar problemas e clarificar requisitos. Sem código, só raciocínio.                      |
| **openspec-propose**        | Propõe uma nova mudança com todos os artefatos gerados de uma vez: `proposal.md` (o quê e porquê), `design.md` (como), `tasks.md` (passos de implementação). |
| **openspec-apply-change**   | Implementa tarefas de uma mudança OpenSpec existente, seguindo `tasks.md`.                                                                                   |
| **openspec-archive-change** | Finaliza e arquiva uma mudança concluída no workflow experimental.                                                                                           |

> As skills OpenSpec requerem o CLI `openspec` instalado. Instale com `npm install -g @fission-ai/openspec` (consulte o [repositório oficial](https://github.com/Fission-AI/OpenSpec)).

---

## Estrutura do Repositório

```
├── skills/
│   ├── caveman/              → SKILL.md
│   ├── caveman-commit/       → SKILL.md
│   ├── caveman-help/         → SKILL.md
│   ├── caveman-review/       → SKILL.md
│   ├── golang-fr/            → SKILL.md + references/
│   ├── grill-me/             → SKILL.md
│   ├── grill-with-docs/      → SKILL.md
│   ├── improve-codebase-architecture/ → SKILL.md + LANGUAGE.md
│   ├── openspec-explore/     → SKILL.md
│   ├── openspec-propose/     → SKILL.md
│   ├── openspec-apply-change/ → SKILL.md
│   ├── openspec-archive-change/ → SKILL.md
│   └── tdd/                  → SKILL.md + tests.md + mocking.md
├── .skill-lock.json
└── README.md
```

## Uso

As skills são carregadas automaticamente pelo agente quando o contexto da conversa corresponde à descrição da skill. Você também pode invocá-las explicitamente com comandos como `/caveman`, `/grill-me`, `/tdd`, etc.

Para ajuda rápida sobre os modos caveman: `/caveman-help`

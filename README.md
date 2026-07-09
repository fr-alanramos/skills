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

| Skill           | Descrição                                                                                                                                                                                                                               |
| --------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **golang-fr**   | Boas práticas Go: código limpo, concorrência (goroutines, channels, context, sync), generics, gRPC básico, testes (stdlib, testify, mockery) e layout de Clean Architecture (`internal/`).                                              |
| **tdd**         | Desenvolvimento orientado a testes com ciclo red-green-refactor. Foco em testes de integração via interfaces públicas, fatias verticais (um teste → uma implementação → repete).                                                        |
| **code-review**                | Review de mudanças desde um ponto fixo (commit, branch, tag ou merge-base) em dois eixos — **Standards** (código segue os padrões do repo?) e **Spec** (código corresponde à issue/PRD?). Sub-agentes paralelos, resultado lado a lado. |
| **logging-best-practices**     | Boas práticas de logging com foco em **wide events** (canonical log lines): um evento rico em contexto por requisição por serviço. Permite debugging e analytics poderosos. Inclui regras de estrutura, contexto, wide events e pitfalls. |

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

## Uso

As skills são carregadas automaticamente pelo agente quando o contexto da conversa corresponde à descrição da skill. Você também pode invocá-las explicitamente com comandos como `/caveman`, `/grill-me`, `/tdd`, `/teach`, etc.

Para ajuda rápida sobre os modos caveman: `/caveman-help`

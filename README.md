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

### Engineering Workflow — [Matt Pocock](https://github.com/mattpocock/skills)

Workflow de engenharia orientado a issues: planejar, especificar, quebrar em tickets, triar, implementar e repassar entre sessões de agente. Rode `/setup-skills` uma vez por repositório antes das demais — configura issue tracker, labels de triage e layout de docs de domínio.

| Skill                         | Descrição                                                                                                                                                                                                                       |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **setup-skills**              | Configura o repositório para as engineering skills: issue tracker (GitHub, GitLab ou markdown local), vocabulário de labels de triage e layout de `CONTEXT.md`/ADRs. Rode uma vez antes das demais.                              |
| **wayfinder**                 | Planeja um bloco de trabalho grande — maior que uma sessão de agente — como mapa de tickets de decisão no issue tracker. Resolve um ticket por vez até o caminho até o destino ficar claro.                                     |
| **to-spec**                   | Transforma a conversa atual em spec e publica no issue tracker. Síntese do que já foi discutido — sem entrevista.                                                                                                               |
| **to-tickets**                | Quebra plano, spec ou conversa em tickets tracer-bullet (fatias verticais), cada um declarando dependências de bloqueio. Publica no tracker configurado.                                                                          |
| **triage**                    | Move issues (e PRs externos, quando configurado) por uma máquina de estados de triage: categorizar, verificar, grill se necessário, escrever briefs prontos para agente.                                                        |
| **implement**                 | Implementa trabalho descrito em spec ou tickets. Usa `/tdd` nos seams acordados, roda checks, `/code-review` ao final e commita na branch atual.                                                                                |
| **handoff**                   | Compacta a conversa atual em documento de handoff para outro agente continuar. Referencia artefatos existentes em vez de duplicar conteúdo.                                                                                     |
| **prototype**                 | Protótipo descartável para responder uma pergunta de design — sanity-check de state model/lógica ou exploração de UI.                                                                                                          |
| **research**                  | Investiga uma pergunta contra fontes primárias confiáveis e captura achados em Markdown no repo. Delega leitura a um agente em background.                                                                                      |
| **diagnosing-bugs**           | Loop de diagnóstico para bugs difíceis e regressões de performance. Constrói feedback loop apertado, bisecta hipóteses, instrumenta. Dispara em "diagnose", "debug this" ou relatos de falha/lentidão.                          |
| **resolving-merge-conflicts** | Resolve conflitos de merge/rebase em andamento. Entende intent de cada lado pelas fontes primárias, preserva ambos quando possível, roda checks e finaliza sem `--abort`.                                                       |

#### Fluxo principal

Rode `/setup-skills` uma vez por repositório antes de qualquer fluxo abaixo.

O autor define dois caminhos equivalentes a partir da fase de planejamento — escolha conforme o tamanho e a clareza do trabalho:

**Trabalho grande, com decisões ainda nebulosas** — o destino não cabe numa sessão e o caminho ainda não está claro:

```
wayfinder → to-spec → to-tickets → implement → code-review
```

**Plano ou design a afiar, com docs de domínio junto** — você já tem uma direção, mas precisa stress-testar decisões e cristalizar glossário/ADRs antes de especificar:

```
grill-with-docs → to-spec → to-tickets → implement → code-review
```

| Etapa | O que acontece |
| ----- | -------------- |
| **wayfinder** ou **grill-with-docs** | Planeja decisões (wayfinder) ou afia o design e atualiza docs de domínio (grill-with-docs). |
| **to-spec** | Sintetiza a conversa em spec e publica no issue tracker. |
| **to-tickets** | Quebra a spec em tickets tracer-bullet com dependências de bloqueio. |
| **implement** | Implementa ticket a ticket; usa `/tdd` nos seams acordados. |
| **code-review** | Review final em dois eixos — Standards e Spec. |

As demais skills do bloco (`triage`, `handoff`, `prototype`, `research`, `diagnosing-bugs`, `resolving-merge-conflicts`) entram quando o contexto pede — triagem de issues, repasse entre sessões, validação de design, pesquisa ou correção de bugs — mas não fazem parte do fluxo linear acima.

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
| **codebase-design**               | Vocabulário compartilhado para projetar módulos profundos (deep modules): muito comportamento atrás de interface pequena, em seam limpo e testável. Usado ao desenhar interfaces, achar oportunidades de deepening ou decidir onde cortar. |
| **grill-me**                      | Entrevista implacável sobre seu plano ou design. Explora cada ramo da árvore de decisão até haver entendimento compartilhado. Perguntas uma a uma.                                                                                         |
| **grill-with-docs**               | Igual ao grill-me, mas confronta seu plano contra o domínio do projeto (CONTEXT.md, ADRs) e atualiza documentação conforme decisões se cristalizam.                                                                                        |
| **grilling**                      | Entrevista implacável sobre plano ou design para stress-test antes de construir. Percorre cada ramo da árvore de decisão, uma pergunta por vez, com resposta recomendada. Dispara em frases com "grill".                                   |
| **improve-codebase-architecture** | Escaneia o codebase por oportunidades de deepening, apresenta relatório HTML visual e faz grill sobre a que você escolher.                                                                                                                 |
| **domain-modeling**               | Constrói e afia o modelo de domínio do projeto. Desafia termos, inventa cenários de borda e escreve glossário (`CONTEXT.md`) e decisões (`docs/adr/`) assim que cristalizam. Disciplina ativa — muda o modelo, não só consome vocabulário. |

### Ensino & Documentação

| Skill                     | Descrição                                                                                                                                                                          |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **teach**                 | Ensina ao usuário uma nova skill ou conceito dentro do workspace. Stateful e multi-sessão: mantém `MISSION.md`, materiais de referência e registro de aprendizado.                 |
| **write-a-skill**         | Cria novas skills de agente com estrutura adequada, progressive disclosure e recursos bundled (scripts, referências, templates).                                                   |
| **writing-great-skills**  | Referência para escrever e editar skills bem — vocabulário e princípios que tornam uma skill previsível (model-invoked vs user-invoked, context load, etc.).                         |
| **write-fr-doc**          | Gera documentação estruturada de serviços/APIs em PT-BR (termos técnicos em EN) via análise de código + entrevista com o usuário. Foco no "why". Dispara ao documentar projeto, criar README, ou mencionar "documentação", "README", "docs". |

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
│   ├── setup-skills/                  → SKILL.md + issue-tracker-*.md, triage-labels.md, domain.md + agents/
│   ├── wayfinder/                     → SKILL.md + agents/
│   ├── to-spec/                       → SKILL.md + agents/
│   ├── to-tickets/                    → SKILL.md + agents/
│   ├── triage/                        → SKILL.md + AGENT-BRIEF.md, OUT-OF-SCOPE.md + agents/
│   ├── implement/                     → SKILL.md + agents/
│   ├── handoff/                       → SKILL.md + agents/
│   ├── prototype/                     → SKILL.md + LOGIC.md, UI.md + agents/
│   ├── research/                      → SKILL.md + agents/
│   ├── diagnosing-bugs/               → SKILL.md + scripts/ + agents/
│   ├── resolving-merge-conflicts/     → SKILL.md + agents/
│   ├── codebase-design/               → SKILL.md + DEEPENING.md, DESIGN-IT-TWICE.md + agents/
│   ├── code-review/                   → SKILL.md + agents/
│   ├── domain-modeling/               → SKILL.md + ADR-FORMAT.md, CONTEXT-FORMAT.md + agents/
│   ├── golang-fr/                     → SKILL.md + references/
│   ├── grill-me/                      → SKILL.md + agents/
│   ├── grill-with-docs/               → SKILL.md + agents/
│   ├── grilling/                      → SKILL.md + agents/
│   ├── improve-codebase-architecture/ → SKILL.md + HTML-REPORT.md + agents/
│   ├── logging-best-practices/        → SKILL.md + rules/ (context.md, pitfalls.md, structure.md, wide-events.md)
│   ├── tdd/                           → SKILL.md + tests.md, mocking.md + agents/
│   ├── teach/                         → SKILL.md + *-FORMAT.md (MISSION/GLOSSARY/LEARNING-RECORD/RESOURCES) + agents/
│   ├── write-a-skill/                 → SKILL.md
│   ├── writing-great-skills/          → SKILL.md + GLOSSARY.md + agents/
│   └── write-fr-doc/                  → SKILL.md + DOCUMENTATION_TEMPLATE.md, WORKFLOW_TEMPLATE.md
├── .skill-lock.json
└── README.md
```

## Uso

As skills são carregadas automaticamente pelo agente quando o contexto da conversa corresponde à descrição da skill. Você também pode invocá-las explicitamente com comandos como `/ponytail`, `/setup-skills`, `/implement`, `/wayfinder`, `/tdd`, etc.

Para ajuda rápida sobre os modos ponytail: `/ponytail-help`

Para configurar o workflow de engineering pela primeira vez em um repositório: `/setup-skills`

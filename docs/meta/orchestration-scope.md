Orchestration Scope — starter-kit-n8n

Propósito
Definir limites, responsabilidades e handoffs entre papéis de IA (Planejador vs. Executor) na orquestração de automações n8n.

Papéis e Responsabilidades
- Planejador (ex.: Claude)
  - Define objetivos, fases, critérios de aceite e artefatos em `plans/`
  - Mantém documentação viva em `docs/`
- Executor (ex.: Codex/GPT)
  - Implementa mudanças no código e na estrutura
  - Garante lint, scripts, versionamento e PRs

Handoffs
1. Planejador cria/atualiza plano em `plans/`
2. Executor implementa fase 1
3. Revisão e retroalimentação no `docs/`

Diretrizes
- Escopo incremental por fases
- Evitar lock-in de ferramentas
- Reutilizar templates e padrões



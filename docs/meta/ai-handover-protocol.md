# Protocolo de Handover para Nova IA

Guia para qualquer agente/IA assumir o projeto com segurança e continuidade.

## 1) Contexto Rápido
- Leia `README.md` e `.rules/stack-requirements.md`.
- Verifique templates em `templates/`.
- Consulte registros recentes em `docs/meta/execution-registry.md` e Supabase `execution_registry`.

## 2) Ambiente
- Variáveis em `.env.example` (adapte para sua instância).
- Credenciais sensíveis devem ser criadas no n8n (Credentials), não commitadas.

## 3) Processos
- Planejamento: crie um plano em `plans/` usando `templates/plan-macro-template.md`.
- Execução: detalhe nodes com `templates/plan-execution-template.md`.
- Observabilidade: cada workflow deve registrar execuções (run_id correlacionado).

## 4) Segurança e Risco
- Nunca exponha tokens/PII em logs.
- Valide assinaturas de webhooks e use idempotência.
- Tenha rollback: versão anterior do workflow deve permanecer disponível.

## 5) Critérios de Pronto
- Workflows versionados e publicados.
- Testes de ponta-a-ponta com dados de exemplo.
- Registro na tabela `execution_registry` ativo.

## 6) Entrega
- Atualize `plans/` com status e lições.
- Abra backlog de melhorias em `docs/meta/` ou issue tracker.


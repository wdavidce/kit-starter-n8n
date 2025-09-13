---
alwaysApply: true
description: Plan Macro Template - Modelo padrão para planejamento macro de projetos N8N
id: PLAN-XXX
title: Plano Macro — <nome do projeto>
createdAt: <YYYY-MM-DD>
author: <nome ou email>
status: draft
methodology: starter-kit-n8n
agents_selected:
  - backend-database-integration.md
  - backend-api-endpoint.md
  - feature-crud.md
  - real-time-notifications.md
  - integration-external-api.md
  - global-state-management.md
---

# 🎯 Plano Macro - Padrão Universal

## ✅ OBRIGATÓRIO - Use Sempre

- **Metadados completos** → ID, título, autor, status e metodologia
- **Agentes selecionados** → Lista de agentes especializados para execução
- **Escopo definido** → Objetivos, inclusões e exclusões claras
- **Stack oficial** → Componentes padronizados da stack
- **Workflows conceituais** → Fluxos principais documentados
- **Requisitos estruturados** → Funcionais e não-funcionais
- **Cronograma realista** → Marcos e entregas planejadas

## ❌ PROIBIDO - Nunca Use

- Planos sem metadados → Impossibilita rastreamento
- Escopo vago ou ambiguo → Gera expectativas incorretas
- Stack não padronizada → Inconsistência de implementação
- Workflows sem documentação → Dificulta manutenção
- Requisitos incompletos → Especificação inadequada
- Cronograma irreal → Expectativas não atendíveis

## 🔧 COMO FAZER - Step by Step

### 1️⃣ Escopo
- Objetivos principais:
  - <objetivo 1>
  - <objetivo 2>
- Incluído: <itens de escopo incluídos>
- Excluído: <itens fora do escopo>

### 2️⃣ Stack Oficial
- Ver `docs/meta/stack-definition.md` e `.rules/stack-requirements.md`.
- Componentes: Kommo, WooCommerce, Bling, Melhor Envio, Avisos API, Supabase, n8n.
- Observabilidade: `docs/meta/execution-registry.md` (Supabase `execution_registry`).

### 3️⃣ Workflows Conceituais
- Pedido E2E: Woo → Normalização → ERP (Bling) → Logística (Melhor Envio) → Avisos API → Registro execução.
- CRM Sync: Kommo → Normalização → Supabase (contatos/negócios) → Avisos API.
- Auto-Aprendizado: Execuções → Métricas → Agregador → Backlog de melhorias (ver `.rules/auto-learning.md`).

### 4️⃣ Requisitos
- Funcionais: <listar>
- Não-funcionais: performance, segurança (webhooks + HMAC), idempotência, retry, observabilidade.

## Riscos e Mitigações
- <risco 1> → <mitigação>
- <risco 2> → <mitigação>

## Entregáveis
- Workflows n8n e JSONs exportáveis.
- Planos de execução detalhados (ver referências abaixo).
- Documentação: integrações e regras.

## Referências para Execução
- Template Execução: `templates/plan-execution-template.md`
- Template Workflow JSON: `templates/workflow-json-template.json`
- Template Integração: `templates/integration-template.md`
- Regras de nodes/integrações: `.rules/node-specifications.md`, `.rules/integration-patterns.md`

## Cronograma e Marcos
- Marco 1: <descrição> — <data>
- Marco 2: <descrição> — <data>

### 5️⃣ Riscos e Mitigações
- **<risco 1>** → <mitigação>
- **<risco 2>** → <mitigação>

### 6️⃣ Entregáveis e Referências
- **Workflows n8n** → JSONs exportáveis
- **Planos detalhados** → Execução documentada
- **Templates** → Modelos reutilizáveis
- **Documentação** → Integrações e regras

### 7️⃣ Rollback e Comunicação
- **Rollback** → Versões anteriores mantidas para retorno rápido
- **Comunicação** → Canais internos/cliente e status em `plans/`

## 📋 CHECKLIST - Validação

- [ ] Frontmatter com alwaysApply: true presente
- [ ] Emojis visuais em todos os títulos principais
- [ ] Metadados completos (ID, título, autor, status, metodologia)
- [ ] Agentes especializados selecionados e listados
- [ ] Escopo bem definido (objetivos, inclusões, exclusões)
- [ ] Stack oficial documentada e referenciada
- [ ] Workflows conceituais mapeados
- [ ] Requisitos funcionais e não-funcionais especificados
- [ ] Riscos identificados com mitigações
- [ ] Entregáveis e referências documentados
- [ ] Cronograma com marcos realistas
- [ ] Estratégia de rollback e comunicação definida

## 🚀 EXEMPLOS PRÁTICOS

### ✅ CORRETO - Plano Macro Estruturado

```yaml
---
id: PLAN-001
title: 🛍️ Sistema E-commerce Integrado — WooCommerce → ERP → Logística
createdAt: 2024-01-15
author: João Silva (joao@empresa.com)
status: draft
methodology: starter-kit-n8n
agents_selected:
  - backend-database-integration.md
  - integration-external-api.md
  - real-time-notifications.md
---
```

#### Escopo Bem Definido
- **Objetivos principais**:
  - Automatizar fluxo de pedidos WooCommerce → Bling ERP
  - Integrar logística com Melhor Envio
  - Notificações automáticas para clientes
- **Incluído**: Webhook seguro, retry automático, telemetria
- **Excluído**: Interface administrativa customizada

#### Stack Oficial Aplicada
- **N8N**: Engine principal de workflows
- **WooCommerce**: E-commerce (webhooks)
- **Bling**: ERP para gestão de pedidos
- **Melhor Envio**: Logística e rastreamento
- **Supabase**: Database e telemetria

### ❌ INCORRETO - Plano Macro Inadequado

```yaml
---
title: Sistema
author: Desenvolvedor
---
```

#### Problemas Identificados
- ❌ Metadados incompletos (sem ID, data, status)
- ❌ Título genérico sem contexto
- ❌ Autor sem identificação adequada
- ❌ Metodologia não especificada
- ❌ Agentes não selecionados
- ❌ Escopo não definido

**RESULTADO ESPERADO**: Qualquer IA que ler este documento criará planos macro estruturados, viáveis e alinhados com a metodologia starter-kit-n8n automaticamente.

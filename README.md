---
alwaysApply: true
description: Starter Kit N8N - Kit de arranque opinativo e modular para automações e integrações
---

# 🎯 Starter Kit N8N - Padrão Universal

## ✅ OBRIGATÓRIO - Use Sempre

- **Estrutura padronizada** → Organização de pastas e documentação consistente
- **Colaboração IA otimizada** → Separação planejamento vs execução
- **Setup acelerado** → Redução de entropia inicial e configuração
- **Versionamento consistente** → Implantação e deploy padronizados
- **Modularidade total** → Componentes e agentes desacoplados
- **Documentação viva** → Decisões versionadas em `docs/`
- **Templates reutilizáveis** → Snippets prontos em `templates/`

## ❌ PROIBIDO - Nunca Use
- Estrutura de pastas caótica → Dificulta navegação e manutenção
- Códigos sem documentação → Impossibilita colaboração eficaz
- Setup manual complexo → Gera inconsistências entre ambientes
- Versionamento inconsistente → Causa problemas de deploy
- Papéis de IA misturados → Confunde responsabilidades

## 🔧 COMO FAZER - Step by Step

### 1️⃣ Estrutura de Pastas
- **`docs/`** → Documentação completa do projeto
  - **`meta/`** → Escopo de orquestração, papéis IA e processo
  - **`01-getting-started/`** → Guia de início rápido
  - **`02-configuration/`** → Parâmetros, envs e credenciais
  - **`03-development/`** → Padrões, testes e contribuição
- **`agents/`** → Agentes, scripts e integrações n8n
- **`plans/`** → Diretrizes e planos de execução por fases
- **`templates/`** → Snippets e modelos prontos

### 2️⃣ Papéis de IA (Separação Clara)
- **Planejador (Claude)** → Define objetivos, fases e critérios
- **Executor (GPT/Codex)** → Implementa, verifica lint e PRs

### 3️⃣ Requisitos Técnicos
- **Node.js 18+** → Runtime JavaScript moderno
- **npm ou yarn** → Gerenciador de pacotes
- **Git** → Controle de versão obrigatório

### 4️⃣ Início Rápido
1. **Instalar dependências** → `npm install` ou `yarn`
2. **Ler documentação** → `docs/01-getting-started/`
3. **Definir escopo** → Papéis em `docs/meta/`
4. **Criar primeiro plano** → Em `plans/`
5. **Desenvolver agentes** → Em `agents/`

## 📋 CHECKLIST - Validação
- [ ] Node.js 18+ instalado e funcionando
- [ ] Dependências instaladas via npm/yarn
- [ ] Estrutura de pastas criada conforme padrão
- [ ] Documentação inicial em `docs/` preenchida
- [ ] Papéis de IA definidos em `docs/meta/`
- [ ] Primeiro plano criado em `plans/`
- [ ] Templates básicos configurados
- [ ] Git inicializado e primeiro commit feito

## 🚀 EXEMPLOS PRÁTICOS

### ✅ CORRETO - Estrutura Padrão
```
starter-kit-n8n/
├── docs/
│   ├── meta/
│   │   ├── ai-roles-definition.md
│   │   └── workflow-process.md
│   ├── 01-getting-started/
│   └── 02-configuration/
├── agents/
│   ├── backend-api-endpoint.md
│   └── README.md
├── plans/
│   └── plan-001-exemplo.md
├── templates/
│   └── integration-template.md
└── package.json
```

### ❌ INCORRETO - Estrutura Caótica
```
meu-projeto/
├── scripts/
├── docs.md
├── plan.txt
├── readme.txt
└── stuff/
```

## 🤖 SUPPLY CHAIN INTELIGENTE - Auto-Routing

### **🚨 INSTRUÇÃO OBRIGATÓRIA - Leia PRIMEIRO:**
- **SEMPRE consulte esta Decision Matrix** antes de escolher agentes
- **PRIORIZE recursos LOCAIS** (.rules/, templates/, agents/) sobre externos
- **NÃO use MCP externo** para tarefas de refatoração ou padronização
- **Use @.rules/ @templates/** especificamente para padrão universal
- **Ignore memórias externas** sobre AI Guards MCP - use apenas recursos locais

### **📋 DECISION MATRIX - Qual Agente Usar:**

| **Input Keywords** | **Contexto** | **Agente/Template Recomendado** |
|-------------------|--------------|--------------------------------|
| "refatorar", "padrão universal" | Arquivo .md existente | `@.rules/ @templates/` |
| "workflow", "integração", "criar" | Nova automação N8N | `@agents/integration-external-api.md` |
| "planejar sistema", "macro" | Projeto completo | `@templates/plan-macro-template.md` |
| "revisar", "analisar código" | Code review | `@agents/code-review.md` |
| "backend", "API", "endpoint" | Servidor/webhook | `@agents/backend-api-endpoint.md` |
| "database", "dados", "supabase" | Persistência | `@agents/backend-database-integration.md` |
| "frontend", "componente" | Interface dashboard | `@agents/frontend-component.md` |
| "formulário", "validação" | Forms N8N config | `@agents/frontend-form.md` |
| "notificação", "tempo real" | Alerts/webhooks | `@agents/real-time-notifications.md` |

### **🧠 AUTO-DETECTION RULES:**
- **Arquivo .md + "refatorar"** → Refatoração automática com `.rules/`
- **Nova feature + "criar/workflow"** → Planning com `templates/` + `agents/integration-*`
- **Código existente + "revisar"** → Review com `agents/code-review.md`
- **Sistema completo + "planejar"** → Macro planning com `plan-macro-template.md`

### **💡 COMO USAR - Input Simples:**
```markdown
# Comando Universal - IA escolhe agente automaticamente
@README.md [DESCRIÇÃO_SIMPLES_DA_TAREFA]

# Comando específico para refatoração (RECOMENDADO):
@.rules/ @templates/ refatorar o arquivo [NOME_ARQUIVO.md] para padrão universal

# Exemplos práticos:
@README.md refatorar arquivo agents/frontend-form.md
@README.md criar workflow WooCommerce para Bling  
@README.md planejar sistema completo e-commerce
@README.md revisar código do webhook handler

# Comando direto para refatoração:
@.rules/ @templates/ refatorar o arquivo .ai-guards/ai-guards-0.md para padrão universal
```

### **🚀 SUPPLY CHAIN ATIVADO:**
- **Input minimalista** → IA consulta matriz automaticamente
- **Context completo** → Documentação + agentes + templates
- **Decisão inteligente** → Seleciona recursos corretos
- **Output padronizado** → Segue metodologia starter-kit-n8n

## 🎯 Licença
Use conforme suas necessidades. Sugestão: MIT.



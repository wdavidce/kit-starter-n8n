---
alwaysApply: true
description: AI Roles Definition - Definição de papéis para colaboração entre IAs no projeto
---

# 🎯 AI Roles Definition - Padrão Universal

## ✅ OBRIGATÓRIO - Use Sempre

- **Planejador (Strategy AI)** → Define objetivos, escopo e roadmap
- **Executor (Delivery AI)** → Implementa soluções técnicas n8n
- **Separação clara** → Responsabilidades bem definidas
- **Comunicação assíncrona** → PRs e issues estruturados
- **Revisões por fase** → Validação antes de prosseguir

## ❌ PROIBIDO - Nunca Use

- Papéis misturados → Confusão de responsabilidades
- Comunicação direta → Usar sempre PRs/issues
- Implementação sem plano → Código desorganizado
- Revisões longas → Manter feedback ágil

## 🔧 COMO FAZER - Step by Step

### 1️⃣ Planejador (Strategy AI)

#### **Responsabilidades**
- **Definir objetivos** → Escopo e critérios de aceite claros
- **Criar roadmap** → Fases e entregas estruturadas
- **Produzir documentação** → Planos em `plans/` e meta em `docs/meta/`
- **Validar qualidade** → Review de conformidade com padrões

#### **Entregáveis**
- **Plans** → Documentos detalhados em `plans/`
- **Meta documentation** → Escopo e processo em `docs/meta/`
- **Acceptance criteria** → Definição clara de "pronto"

### 2️⃣ Executor (Delivery AI)

#### **Responsabilidades**
- **Implementação técnica** → Workflows n8n funcionais
- **Integração Node.js** → APIs e frontend quando necessário
- **Qualidade de código** → Lints, testes e padrões
- **Observabilidade** → Logs, métricas e monitoramento

#### **Entregáveis**
- **Workflows n8n** → Implementações funcionais
- **Código auxiliar** → Scripts de suporte quando necessário
- **Documentação técnica** → Como configurar e usar

### 3️⃣ Colaboração e Comunicação

#### **Processo de Trabalho**
1. **Planejador** cria plano detalhado
2. **Executor** implementa conforme especificação
3. **Review conjunto** valida entrega
4. **Iteração** para ajustes se necessário

#### **Comunicação Padrão**
- **PRs estruturados** → Context completo e validação
- **Issues organizados** → Rastreamento de problemas
- **Reviews ágeis** → Feedback rápido e objetivo

## 📋 CHECKLIST - Validação

- [ ] **Papéis bem definidos** e sem sobreposição
- [ ] **Planejador** criou documentação completa
- [ ] **Executor** implementou conforme especificação
- [ ] **Comunicação** usando PRs/issues estruturados
- [ ] **Reviews** realizadas em cada fase
- [ ] **Qualidade** validada antes de prosseguir

## 🚀 EXEMPLOS PRÁTICOS

### ✅ CORRETO - Colaboração Estruturada

#### **Planejador Define Escopo**
```markdown
# Plan: WooCommerce to Bling Integration

## Objetivo
Sincronizar pedidos do WooCommerce com ERP Bling

## Critérios de Aceite
- [ ] Webhook recebe pedidos do WooCommerce
- [ ] Validação de dados obrigatória
- [ ] Transformação para formato Bling
- [ ] Retry automático em falhas
- [ ] Logs estruturados para auditoria

## Entregáveis
1. Workflow n8n funcional
2. Documentação de configuração
3. Testes de integração
```

#### **Executor Implementa Solução**
```markdown
# PR: Implementação WooCommerce-Bling Integration

## Context
Implementação conforme plan-ecom-001-exec-woo-to-bling.md

## Entregáveis
- ✅ Webhook n8n configurado
- ✅ Validação Zod implementada
- ✅ Transformação de dados funcionando
- ✅ Retry com backoff exponencial
- ✅ Logs para Supabase

## Validação
Testado com pedidos reais do WooCommerce
```

### ❌ INCORRETO - Papéis Confusos

#### **Problemas Identificados**
- ❌ **Executor** definindo escopo (papel do Planejador)
- ❌ **Planejador** implementando código (papel do Executor)
- ❌ **Comunicação direta** sem PRs estruturados
- ❌ **Reviews longos** sem foco específico

**RESULTADO ESPERADO**: Colaboração eficiente entre IAs com responsabilidades claras e entregas de qualidade.

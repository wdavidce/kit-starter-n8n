---
alwaysApply: true
description: AI Agent Instructions - Guias especializados para implementação de workflows n8n
---

# 🎯 AI Agent Instructions - Padrão Universal

## ✅ OBRIGATÓRIO - Use Sempre

- **Agentes especializados** → Um guia por tipo de implementação
- **Context completo** → Projetos n8n com escopo bem definido
- **Templates funcionais** → Código real e funcionando
- **Padrões consistentes** → Seguir estrutura universal
- **Validação obrigatória** → Checklist em cada guia
- **Documentação viva** → Atualizações baseadas em uso

## ❌ PROIBIDO - Nunca Use

- Instruções genéricas → Cada agente deve ser específico
- Código teórico → Sempre usar exemplos reais
- Padrões inconsistentes → Seguir template universal
- Referências quebradas → Manter links atualizados

## 🔧 COMO FAZER - Step by Step

### 1️⃣ Arquitetura n8n Orientada

#### **Estrutura de Workflows**
- **Webhook Triggers** → Endpoints para receber dados
- **Function/Code Nodes** → Lógica de transformação e validação
- **HTTP Request Nodes** → Integrações com APIs externas
- **Supabase Nodes** → Persistência e consulta de dados

#### **Integração Frontend**
- **Dashboard web** → Monitoramento de workflows
- **Formulários de configuração** → Setup de credenciais e parâmetros
- **Real-time monitoring** → Status de execuções

### 2️⃣ Sistema de Estados

#### **Estados do Projeto**
- **Workflow State** → Status de execução (idle, running, success, error)
- **Integration State** → Cursores incrementais e versões
- **UI State** → Tema, notificações, configurações da interface

### 3️⃣ Como Usar os Agentes

#### **Processo de Implementação**
1. **Identifique o tipo de tarefa** → Backend API, Frontend Component, etc.
2. **Leia o agente correspondente** → Context completo em `.agents/xxx.md`
3. **Adapte para n8n** → Mapeie conceitos Next.js para nodes n8n
4. **Implemente seguindo padrões** → Validação, error handling, observabilidade

## 📋 CHECKLIST - Validação

- [ ] **Agent especializado** selecionado conforme tarefa
- [ ] **Context completo** copiado do arquivo correspondente
- [ ] **Adaptação n8n** feita quando necessário
- [ ] **Padrões universais** seguidos na implementação
- [ ] **Validação obrigatória** implementada
- [ ] **Error handling** estruturado
- [ ] **Observabilidade** configurada
- [ ] **Documentação** atualizada

## 🚀 EXEMPLOS PRÁTICOS

### ✅ CORRETO - Uso de Agente Especializado

#### **Solicitação Para Backend API**
```markdown
@agents/backend-api-endpoint.md

## Requisitos Específicos
- Endpoint: `/api/woocommerce/webhook/order-created`
- Validação: Zod schema para pedidos WooCommerce
- Integração: Supabase para persistir pedidos
- HMAC: Validação de assinatura WooCommerce
- Response: JSON padronizado com success/error
```

#### **Implementação Frontend Component**
```markdown
@agents/frontend-component.md

## Requisitos Específicos
- Componente: WorkflowDashboard
- Props: workflowIds[], onExecute, onPause
- API: Integração com n8n REST API
- Real-time: Status updates via polling
- UI: Cards responsivos com status indicators
```

### ❌ INCORRETO - Solicitação Genérica

#### **Problemas Identificados**
```markdown
// ❌ INCORRETO - Muito vago
Crie um componente para mostrar workflows.

// ❌ INCORRETO - Sem context específico
Faça uma API para integração.

// ❌ INCORRETO - Sem padrões definidos
Implemente um formulário de configuração.
```

#### **Falhas na Solicitação**
- ❌ **Sem agente específico** referenciado
- ❌ **Context insuficiente** para implementação
- ❌ **Sem padrões definidos** do projeto
- ❌ **Requisitos vagos** e incompletos

## 🎯 Guias Disponíveis por Categoria

### **🔧 Backend & APIs**
- **[backend-api-endpoint.md](./backend-api-endpoint.md)** → Endpoints seguros para n8n
- **[backend-database-integration.md](./backend-database-integration.md)** → Supabase integration

### **🎨 Frontend & UI**
- **[frontend-component.md](./frontend-component.md)** → Componentes React para n8n
- **[frontend-form.md](./frontend-form.md)** → Formulários de configuração
- **[frontend-page.md](./frontend-page.md)** → Páginas de dashboard

### **🔄 Integrações**
- **[integration-external-api.md](./integration-external-api.md)** → APIs externas
- **[real-time-notifications.md](./real-time-notifications.md)** → Notificações

### **🔍 Qualidade & Review**
- **[code-review.md](./code-review.md)** → Revisão de compliance

**RESULTADO ESPERADO**: Qualquer IA que usar estes agentes criará implementações n8n profissionais, consistentes e bem documentadas automaticamente.
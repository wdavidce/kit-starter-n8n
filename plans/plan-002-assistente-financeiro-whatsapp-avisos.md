---
alwaysApply: true
description: Plano Macro - Assistente Financeiro N8N com integração WhatsApp via Avisos API
id: PLAN-002
title: 🤖💰 Assistente Financeiro WhatsApp — N8N + Avisos API
createdAt: 2025-09-12
author: AI Assistant (planejamento)
status: draft
methodology: starter-kit-n8n
agents_selected:
  - integration-external-api.md
  - real-time-notifications.md
  - backend-api-endpoint.md
  - backend-database-integration.md
  - feature-crud.md
---

# 🎯 Plano Macro - Assistente Financeiro WhatsApp

## ✅ OBRIGATÓRIO - Use Sempre

- **Metadados completos** → ID, título, autor, status e metodologia ✅
- **Agentes selecionados** → Lista de agentes especializados para execução ✅
- **Escopo definido** → Objetivos, inclusões e exclusões claras ✅
- **Stack oficial** → Componentes padronizados da stack ✅
- **Workflows conceituais** → Fluxos principais documentados ✅
- **Requisitos estruturados** → Funcionais e não-funcionais ✅
- **Cronograma realista** → Marcos e entregas planejadas ✅

## ❌ PROIBIDO - Nunca Use

- Planos sem metadados → Impossibilita rastreamento ❌
- Escopo vago ou ambíguo → Gera expectativas incorretas ❌
- Stack não padronizada → Inconsistência de implementação ❌
- Workflows sem documentação → Dificulta manutenção ❌
- Requisitos incompletos → Especificação inadequada ❌
- Cronograma irreal → Expectativas não atendíveis ❌

## 🔧 COMO FAZER - Step by Step

### 1️⃣ Escopo

#### **Objetivos Principais**
- **Assistente Financeiro Inteligente** → Bot WhatsApp para consultas e gestão financeira
- **Integração Avisos API** → Notificações automáticas via WhatsApp
- **Workflows N8N** → Automação completa de processos financeiros
- **Base de Dados Supabase** → Armazenamento seguro de dados financeiros
- **Análise e Relatórios** → Insights automáticos sobre finanças pessoais

#### **Incluído no Escopo**
- ✅ **Bot WhatsApp** via Avisos API para interação com usuários
- ✅ **Gestão de Receitas/Despesas** com categorização automática
- ✅ **Lembretes e Alertas** para vencimentos e metas
- ✅ **Relatórios Automáticos** mensais/semanais via WhatsApp
- ✅ **Integração Bancária** (via Open Finance/APIs bancárias)
- ✅ **Dashboard Web** para configuração e visualização avançada
- ✅ **Backup e Sincronização** de dados financeiros
- ✅ **Autenticação Segura** via WhatsApp + PIN/Senha

#### **Excluído do Escopo**
- ❌ Interface mobile nativa (apenas WhatsApp + Dashboard web)
- ❌ Integração com cartões de crédito físicos
- ❌ Funcionalidades de investimento/trading
- ❌ Múltiplas contas por usuário (v1 = 1 conta por pessoa)
- ❌ Relatórios em PDF complexos (apenas mensagens WhatsApp)

### 2️⃣ Stack Oficial

#### **Componentes Principais**
- **N8N** → Engine principal de workflows e automação
- **Avisos API** → Integração WhatsApp para comunicação bidirecional
- **Supabase** → Database PostgreSQL + Auth + Real-time + Storage
- **Node.js/TypeScript** → Backend APIs quando necessário
- **Next.js 15.3.3** → Dashboard web para configuração avançada
- **TanStack Query** → Gerenciamento de estado server-side
- **Zustand** → Estado local da aplicação web

#### **Integrações Externas**
- **Open Finance APIs** → Dados bancários (Banco Central do Brasil)
- **APIs Bancárias** → Nubank, Inter, Itaú (quando disponível)
- **Serasa/SPC** → Consulta de CPF e score (opcional)

#### **Observabilidade**
- **Execution Registry** → Logs estruturados em Supabase (`execution_registry`)
- **Error Tracking** → Monitoramento de falhas em tempo real
- **Metrics Dashboard** → Acompanhamento de performance dos workflows

### 3️⃣ Workflows Conceituais

#### **🔄 Fluxo Principal - Assistente Financeiro**

```mermaid
graph TD
    A[WhatsApp User] -->|Mensagem| B[Avisos API]
    B --> C[N8N Webhook Trigger]
    C --> D[Processamento NLP]
    D --> E{Tipo de Comando}
    
    E -->|Adicionar Gasto| F[Workflow: Adicionar Despesa]
    E -->|Consultar Saldo| G[Workflow: Consultar Saldo]
    E -->|Gerar Relatório| H[Workflow: Gerar Relatório]
    E -->|Configurar Lembrete| I[Workflow: Configurar Lembrete]
    
    F --> J[Validar Dados]
    G --> K[Consultar Supabase]
    H --> L[Processar Dados]
    I --> M[Agendar Cron Job]
    
    J --> N[Salvar no Supabase]
    K --> O[Formatar Resposta]
    L --> P[Gerar Relatório]
    M --> Q[Confirmar Agendamento]
    
    N --> R[Resposta via Avisos API]
    O --> R
    P --> R
    Q --> R
    
    R --> S[WhatsApp User]
```

#### **💰 Workflow: Adicionar Despesa/Receita**
1. **Input via WhatsApp** → "Gastei R$ 50 no supermercado"
2. **NLP Processing** → Extrair valor, categoria, descrição
3. **Validação** → Verificar formato e dados obrigatórios
4. **Categorização** → Auto-classificar ou solicitar confirmação
5. **Persistência** → Salvar em Supabase com timestamp
6. **Confirmação** → Resposta via WhatsApp com resumo
7. **Trigger Análise** → Verificar metas e alertas

#### **📊 Workflow: Relatório Automático**
1. **Cron Trigger** → Execução agendada (semanal/mensal)
2. **Consulta Dados** → Buscar transações do período
3. **Processamento** → Calcular totais, categorias, tendências
4. **Geração Relatório** → Formatar mensagem WhatsApp
5. **Envio** → Avisos API para usuário
6. **Registro** → Log da execução no execution_registry

#### **🔔 Workflow: Lembretes e Alertas**
1. **Cron Trigger** → Verificação diária de vencimentos
2. **Query Supabase** → Buscar contas a vencer
3. **Filtro Critérios** → Verificar preferências do usuário
4. **Formatação** → Criar mensagem personalizada
5. **Envio WhatsApp** → Via Avisos API
6. **Confirmação** → Aguardar resposta opcional

#### **🏦 Workflow: Integração Bancária**
1. **Webhook Bancário** → Recebimento de notificação de transação
2. **Autenticação** → Validar origem e assinatura
3. **Normalização** → Padronizar formato de dados
4. **Categorização** → Classificar automaticamente
5. **Persistência** → Salvar em Supabase
6. **Notificação** → Informar usuário via WhatsApp
7. **Análise** → Trigger de verificação de metas/orçamento

### 4️⃣ Requisitos

#### **Funcionais**
- **RF001** → Bot deve responder comandos em linguagem natural (português)
- **RF002** → Registro de despesas/receitas via mensagem WhatsApp
- **RF003** → Consulta de saldo e extrato via comando
- **RF004** → Categorização automática de transações
- **RF005** → Geração de relatórios mensais/semanais automáticos
- **RF006** → Configuração de lembretes para vencimentos
- **RF007** → Alertas para gastos acima do orçamento
- **RF008** → Integração com APIs bancárias (Open Finance)
- **RF009** → Dashboard web para configuração avançada
- **RF010** → Backup automático de dados financeiros

#### **Não-Funcionais**
- **RNF001** → **Performance** → Resposta em < 3 segundos para comandos simples
- **RNF002** → **Segurança** → Criptografia end-to-end para dados sensíveis
- **RNF003** → **HMAC** → Validação de assinatura em todos os webhooks
- **RNF004** → **Idempotência** → Evitar duplicação de transações
- **RNF005** → **Retry** → Reenvio automático em falhas temporárias
- **RNF006** → **Observabilidade** → Logs estruturados para todas as operações
- **RNF007** → **Disponibilidade** → 99.5% uptime (máx 3.6h offline/mês)
- **RNF008** → **Backup** → Backup diário automático de dados
- **RNF009** → **Escalabilidade** → Suporte a 1000+ usuários simultâneos
- **RNF010** → **Compliance** → Conformidade com LGPD

### 5️⃣ Modelo de Dados (Supabase)

#### **Tabela: users**
```sql
CREATE TABLE users (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  whatsapp_number TEXT UNIQUE NOT NULL,
  name TEXT NOT NULL,
  cpf TEXT UNIQUE,
  email TEXT,
  timezone TEXT DEFAULT 'America/Sao_Paulo',
  language TEXT DEFAULT 'pt-BR',
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

#### **Tabela: financial_accounts**
```sql
CREATE TABLE financial_accounts (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  bank_code TEXT,
  account_type TEXT CHECK (account_type IN ('checking', 'savings', 'investment')),
  account_name TEXT NOT NULL,
  current_balance DECIMAL(15,2) DEFAULT 0,
  currency TEXT DEFAULT 'BRL',
  is_active BOOLEAN DEFAULT TRUE,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

#### **Tabela: transactions**
```sql
CREATE TABLE transactions (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  account_id UUID REFERENCES financial_accounts(id),
  transaction_type TEXT CHECK (transaction_type IN ('income', 'expense', 'transfer')),
  amount DECIMAL(15,2) NOT NULL,
  category TEXT NOT NULL,
  description TEXT,
  transaction_date DATE NOT NULL,
  created_via TEXT DEFAULT 'whatsapp' CHECK (created_via IN ('whatsapp', 'web', 'bank_api', 'import')),
  bank_transaction_id TEXT UNIQUE, -- Para evitar duplicatas de APIs bancárias
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

#### **Tabela: categories**
```sql
CREATE TABLE categories (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  name TEXT NOT NULL,
  category_type TEXT CHECK (category_type IN ('income', 'expense')),
  color TEXT DEFAULT '#6366f1',
  icon TEXT DEFAULT '💰',
  is_default BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

#### **Tabela: budgets**
```sql
CREATE TABLE budgets (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  category TEXT NOT NULL,
  amount_limit DECIMAL(15,2) NOT NULL,
  period TEXT CHECK (period IN ('weekly', 'monthly', 'yearly')),
  start_date DATE NOT NULL,
  end_date DATE,
  is_active BOOLEAN DEFAULT TRUE,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

#### **Tabela: reminders**
```sql
CREATE TABLE reminders (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  title TEXT NOT NULL,
  description TEXT,
  reminder_type TEXT CHECK (reminder_type IN ('bill_due', 'budget_alert', 'savings_goal', 'custom')),
  due_date DATE,
  amount DECIMAL(15,2),
  recurrence TEXT CHECK (recurrence IN ('none', 'daily', 'weekly', 'monthly', 'yearly')),
  is_active BOOLEAN DEFAULT TRUE,
  last_notified_at TIMESTAMP WITH TIME ZONE,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

#### **Tabela: reports**
```sql
CREATE TABLE reports (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  report_type TEXT CHECK (report_type IN ('weekly', 'monthly', 'yearly', 'custom')),
  period_start DATE NOT NULL,
  period_end DATE NOT NULL,
  total_income DECIMAL(15,2) DEFAULT 0,
  total_expenses DECIMAL(15,2) DEFAULT 0,
  net_balance DECIMAL(15,2) DEFAULT 0,
  top_categories JSONB,
  generated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  sent_via_whatsapp BOOLEAN DEFAULT FALSE
);
```

### 6️⃣ Agentes Especializados Selecionados

#### **integration-external-api.md** 
- **Uso**: Integração com Avisos API e APIs bancárias
- **Responsabilidade**: Webhooks seguros, retry logic, autenticação

#### **real-time-notifications.md**
- **Uso**: Sistema de notificações em tempo real via WhatsApp
- **Responsabilidade**: Alertas, lembretes, confirmações

#### **backend-api-endpoint.md**
- **Uso**: APIs auxiliares para dashboard web
- **Responsabilidade**: Endpoints seguros para CRUD de dados

#### **backend-database-integration.md**
- **Uso**: Integração completa com Supabase
- **Responsabilidade**: Queries otimizadas, RLS, migrations

#### **feature-crud.md**
- **Uso**: Operações CRUD para transações, categorias, orçamentos
- **Responsabilidade**: Validação, persistência, business logic

## Riscos e Mitigações

### **🔒 Segurança e Privacidade**
- **Risco**: Exposição de dados financeiros sensíveis
- **Mitigação**: Criptografia end-to-end, RLS no Supabase, HMAC em webhooks

### **📱 Dependência da Avisos API**
- **Risco**: Instabilidade ou mudanças na API do WhatsApp
- **Mitigação**: Implementar fallback via SMS, monitoramento proativo

### **🏦 Limitações das APIs Bancárias**
- **Risco**: Nem todos os bancos têm APIs abertas
- **Mitigação**: Entrada manual via WhatsApp, parcerias futuras

### **🤖 Precisão do NLP**
- **Risco**: Bot não entender comandos complexos
- **Mitigação**: Menu de comandos padronizados, fallback para atendimento

### **⚡ Performance e Escalabilidade**
- **Risco**: Lentidão com muitos usuários simultâneos
- **Mitigação**: Cache inteligente, otimização de queries, scaling horizontal

## Entregáveis

### **Workflows N8N**
- ✅ **Workflow Principal** → Processamento de mensagens WhatsApp
- ✅ **Workflow CRUD** → Operações de dados financeiros
- ✅ **Workflow Relatórios** → Geração automática de relatórios
- ✅ **Workflow Lembretes** → Sistema de alertas e notificações
- ✅ **Workflow Integração** → Conexão com APIs bancárias

### **Planos de Execução Detalhados**
- 📋 **Plan-002-Exec-001** → Configuração inicial e autenticação
- 📋 **Plan-002-Exec-002** → Implementação do bot WhatsApp básico
- 📋 **Plan-002-Exec-003** → Sistema de transações e categorias
- 📋 **Plan-002-Exec-004** → Relatórios e análises automáticas
- 📋 **Plan-002-Exec-005** → Integração bancária e observabilidade

### **Documentação**
- 📚 **Setup Guide** → Como configurar e instalar
- 📚 **User Manual** → Comandos disponíveis no WhatsApp
- 📚 **API Documentation** → Endpoints e integrações
- 📚 **Admin Guide** → Dashboard web e configurações

### **Templates Reutilizáveis**
- 🔧 **Workflow Templates** → Modelos para novas funcionalidades
- 🔧 **Integration Templates** → Padrões para novas APIs
- 🔧 **Notification Templates** → Modelos de mensagens WhatsApp

## Referências para Execução

- **Template Execução**: `templates/plan-execution-template.md`
- **Template Workflow JSON**: `templates/workflow-json-template.json`
- **Template Integração**: `templates/integration-template.md`
- **Avisos API Patterns**: `docs/integration-patterns/avisos-api-patterns.md`
- **Supabase Patterns**: `docs/integration-patterns/supabase-patterns.md`
- **Node Specifications**: `.rules/node-specifications.md`
- **Integration Patterns**: `.rules/integration-patterns.md`

## Cronograma e Marcos

### **🎯 Marco 1: Fundação** — *Semana 1-2*
- ✅ Configuração do ambiente N8N
- ✅ Setup do Supabase com tabelas principais
- ✅ Integração básica com Avisos API
- ✅ Webhook de teste funcionando

### **🤖 Marco 2: Bot Básico** — *Semana 3-4*
- ✅ Processamento de comandos simples
- ✅ Adicionar/listar despesas via WhatsApp
- ✅ Sistema de autenticação por WhatsApp
- ✅ Validação e error handling

### **💰 Marco 3: Funcionalidades Core** — *Semana 5-6*
- ✅ CRUD completo de transações
- ✅ Sistema de categorização
- ✅ Relatórios básicos (semanal/mensal)
- ✅ Dashboard web para configuração

### **📊 Marco 4: Análises e Alertas** — *Semana 7-8*
- ✅ Sistema de orçamentos e metas
- ✅ Lembretes automáticos
- ✅ Relatórios avançados com insights
- ✅ Notificações proativas

### **🏦 Marco 5: Integração Bancária** — *Semana 9-10*
- ✅ Conexão com APIs bancárias
- ✅ Sincronização automática de transações
- ✅ Monitoramento e observabilidade
- ✅ Testes de stress e performance

### **🚀 Marco 6: Produção** — *Semana 11-12*
- ✅ Deploy em ambiente de produção
- ✅ Documentação completa
- ✅ Treinamento e onboarding
- ✅ Monitoramento e métricas ativas

## Rollback e Comunicação

### **🔄 Estratégia de Rollback**
- **Versionamento** → Cada workflow mantém versão anterior
- **Feature Flags** → Desabilitação rápida de funcionalidades
- **Database Migrations** → Scripts de rollback para mudanças de schema
- **Backup Automático** → Snapshots diários da configuração N8N

### **📢 Comunicação**
- **Status Updates** → Atualizações regulares em `plans/`
- **Issue Tracking** → GitHub Issues para bugs e melhorias
- **Documentation** → Changelog mantido atualizado
- **User Communication** → Avisos via WhatsApp para maintenance

## 📋 CHECKLIST - Validação

- ✅ Frontmatter com alwaysApply: true presente
- ✅ Emojis visuais em todos os títulos principais
- ✅ Metadados completos (ID, título, autor, status, metodologia)
- ✅ Agentes especializados selecionados e listados
- ✅ Escopo bem definido (objetivos, inclusões, exclusões)
- ✅ Stack oficial documentada e referenciada
- ✅ Workflows conceituais mapeados
- ✅ Requisitos funcionais e não-funcionais especificados
- ✅ Modelo de dados estruturado
- ✅ Riscos identificados com mitigações
- ✅ Entregáveis e referências documentados
- ✅ Cronograma com marcos realistas
- ✅ Estratégia de rollback e comunicação definida

## 🚀 RESULTADO ESPERADO

**Assistente Financeiro Inteligente** completo e funcional, integrado ao WhatsApp via Avisos API, permitindo que usuários gerenciem suas finanças pessoais de forma natural e automatizada, com relatórios automáticos, alertas inteligentes e integração bancária opcional.

**Metodologia**: Este plano segue rigorosamente os padrões `starter-kit-n8n` com separação clara entre planejamento e execução, utilizando agentes especializados e templates reutilizáveis.

---

## 📝 Próximos Passos

1. **Aprovação do Plano** → Review e validação das especificações
2. **Criação dos Planos de Execução** → Detalhamento técnico por marco
3. **Setup do Ambiente** → Configuração inicial do N8N + Supabase
4. **Desenvolvimento Iterativo** → Implementação por fases conforme cronograma

**Status**: 📋 Pronto para execução após aprovação

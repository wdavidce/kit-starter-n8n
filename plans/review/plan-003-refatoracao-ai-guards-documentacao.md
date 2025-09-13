---
alwaysApply: true
description: Refatoração do arquivo ai-guards copy.md para padrão oficial starter-kit-n8n
methodology: starter-kit-n8n
---

# 🎯 Refatoração AI Guards Documentation - Padrão Universal

## ✅ OBRIGATÓRIO - Use Sempre

- **Padrão visual harmonizado** → Seguir REFERENCIA-PADRAO-OURO.md
- **Frontmatter completo** → `alwaysApply: true` + description específica
- **Estrutura padronizada** → Seções ✅ ❌ 🔧 📋 🚀 obrigatórias
- **Conteúdo especializado** → Adaptação para contexto n8n
- **Agentes especializados** → Code Review + Feature CRUD + Documentation

## ❌ PROIBIDO - Nunca Use

- Estrutura caótica → Perde identidade visual do projeto
- Conteúdo genérico → Deve ser específico para starter-kit-n8n
- Sem frontmatter → IA pode ignorar o arquivo
- Mistura de metodologias → Focar apenas no padrão oficial

## 🔧 COMO FAZER - Step by Step

### 1️⃣ Análise da Situação Atual

#### **Problemas Identificados no ai-guards copy.md:**
- **Estrutura inconsistente** → Falta harmonização visual
- **Conteúdo duplicado** → Informações repetidas desnecessariamente
- **Metodologia mista** → Combina AI Guards original + adaptação local
- **Falta de contexto n8n** → Não está focado no domínio específico
- **Sem padrão universal** → Não segue REFERENCIA-PADRAO-OURO.md

#### **Objetivos da Refatoração:**
- **Padronização visual** → Aplicar estrutura universal
- **Foco em n8n** → Adaptar para workflows e automações
- **Clareza metodológica** → Definir processo starter-kit-n8n
- **Documentação viva** → Manter atualizado e útil

### 2️⃣ Agentes Especializados Identificados

#### **@agents/code-review.md** → Compliance e Padrões
- **Responsabilidade**: Validar conformidade com padrões
- **Aplicação**: Verificar estrutura, nomenclatura e organização
- **Output**: Checklist de compliance completo

#### **@agents/feature-crud.md** → Implementação Estruturada
- **Responsabilidade**: Estruturação de documentação complexa
- **Aplicação**: Organizar seções e fluxo de informações
- **Output**: Documento estruturado e navegável

#### **@.rules/REFERENCIA-PADRAO-OURO.md** → Harmonização Visual
- **Responsabilidade**: Padrão visual universal
- **Aplicação**: Frontmatter, títulos, seções padronizadas
- **Output**: Documento visualmente harmonizado

### 3️⃣ Estrutura de Refatoração

#### **Nova Estrutura Proposta:**
```markdown
---
alwaysApply: true
description: Metodologia AI Guards adaptada para starter-kit-n8n
methodology: starter-kit-n8n
---

# 🛡️ AI Guards Methodology - Padrão Universal

## ✅ OBRIGATÓRIO - Use Sempre
## ❌ PROIBIDO - Nunca Use  
## 🔧 COMO FAZER - Step by Step
## 📋 CHECKLIST - Validação
## 🚀 EXEMPLOS PRÁTICOS
```

#### **Seções Especializadas:**
1. **Filosofia Core** → Adaptada para n8n workflows
2. **Processo Estruturado** → 4 fases específicas para automações
3. **Integração MCP** → Contexto n8n + AI assistance
4. **Guards do Sistema** → Adaptados para workflows
5. **Comandos Principais** → Específicos para starter-kit-n8n

### 4️⃣ Adaptações para Contexto N8N

#### **Mapeamento de Conceitos:**
- **"Code"** → **"Workflows"** (n8n automation flows)
- **"API endpoints"** → **"Webhook triggers"** (n8n webhook nodes)
- **"Database"** → **"Supabase integration"** (n8n database nodes)
- **"Validation"** → **"Function nodes"** (n8n code validation)
- **"Deployment"** → **"Workflow activation"** (n8n workflow publishing)

#### **Terminologia Específica:**
- **Workflow State** → Status de execução (idle, running, success, error)
- **Integration Patterns** → Padrões de conexão entre sistemas
- **Node Configuration** → Configuração de nodes n8n
- **Trigger Events** → Eventos que iniciam workflows

## 📋 CHECKLIST - Validação

### **Estrutura e Organização**
- [ ] **Frontmatter presente** com `alwaysApply: true`
- [ ] **Título padronizado** com emoji 🛡️
- [ ] **Seções obrigatórias** (✅ ❌ 🔧 📋 🚀) implementadas
- [ ] **Harmonização visual** aplicada conforme REFERENCIA-PADRAO-OURO.md
- [ ] **Subtítulos estruturados** com #### **Nome da Seção**

### **Conteúdo Especializado**
- [ ] **Contexto n8n** presente em todas as seções
- [ ] **Metodologia starter-kit-n8n** claramente definida
- [ ] **Agentes especializados** referenciados corretamente
- [ ] **Exemplos práticos** com workflows n8n
- [ ] **Terminologia consistente** (workflows, nodes, triggers)

### **Qualidade e Compliance**
- [ ] **Code review** aplicado conforme agents/code-review.md
- [ ] **Estrutura CRUD** implementada conforme agents/feature-crud.md
- [ ] **Padrão visual** seguindo REFERENCIA-PADRAO-OURO.md
- [ ] **Links funcionais** e referências atualizadas
- [ ] **Navegação clara** entre seções

### **Validação Final**
- [ ] **Leitura fluida** por qualquer pessoa (técnica ou leiga)
- [ ] **Informações encontradas rapidamente** (estrutura previsível)
- [ ] **Exemplos funcionais** (não apenas teoria)
- [ ] **Consistência visual** em todo o documento
- [ ] **Contexto específico** para starter-kit-n8n

## 🚀 EXEMPLOS PRÁTICOS

### ✅ CORRETO - Refatoração Bem Estruturada

#### **Seção de Processo Estruturado**
```markdown
## 🔧 COMO FAZER - Step by Step

### 1️⃣ PLAN (Planejamento de Workflow)

#### **Template Consistente com seções obrigatórias:**
- **Workflow Scope** → Escopo detalhado da automação
- **Integration Requirements** → APIs e sistemas envolvidos
- **Performance Requirements** → SLA e throughput esperado
- **Security Guidelines** → Autenticação e validação de dados
- **Threat Model** → Modelo de ameaças para workflows
- **Execution Plan** → Steps de implementação do workflow

### 2️⃣ REVIEW (Revisão de Workflow)

#### **AI-Assisted Workflow Review integrado**
- **Validation Rules** aplicadas automaticamente
- **Security Checks** baseados no Threat Model
- **Integration Testing** para validar conectores
```

#### **Adaptação para N8N**
- ✅ **Terminologia específica** (workflow, nodes, triggers)
- ✅ **Contexto n8n** presente em todos os exemplos
- ✅ **Estrutura visual** harmonizada
- ✅ **Exemplos práticos** com workflows reais

### ❌ INCORRETO - Refatoração Mal Estruturada

#### **Problemas Identificados**
```markdown
# AI Guards

This document explains the methodology...

## Process
1. Plan
2. Review  
3. Execute
4. Verify

## Commands
- ai-guards init
- ai-guards plan
```

#### **Falhas Estruturais**
- ❌ **Sem frontmatter** (`alwaysApply: true`)
- ❌ **Título sem emoji** e sem "Padrão Universal"
- ❌ **Seções incompletas** (falta ✅ ❌ 🔧 📋 🚀)
- ❌ **Sem harmonização visual** (sem **negrito**, sem ####)
- ❌ **Contexto genérico** (não específico para n8n)
- ❌ **Sem exemplos práticos** (apenas teoria)

## 🎯 RESULTADO ESPERADO

### **Documento Final Deve Ter:**
1. **Identidade visual clara** → Emoji 🛡️ + "Padrão Universal"
2. **Estrutura previsível** → Seções ✅ ❌ 🔧 📋 🚀 padronizadas
3. **Contexto específico** → Focado em workflows n8n
4. **Navegação intuitiva** → Informações facilmente encontradas
5. **Exemplos funcionais** → Casos práticos com workflows reais
6. **Compliance total** → Seguindo todos os padrões do projeto

### **Benefícios da Refatoração:**
- ✅ **Padronização visual** → Consistência com resto do projeto
- ✅ **Foco específico** → Contexto n8n em todas as seções
- ✅ **Navegação melhorada** → Estrutura previsível e clara
- ✅ **Exemplos práticos** → Casos reais de uso
- ✅ **Manutenibilidade** → Fácil de atualizar e expandir

---

**🎯 ESTE PLANO GARANTE** que a refatoração do ai-guards copy.md resulte em um documento profissional, harmonizado e específico para o contexto starter-kit-n8n, seguindo todos os padrões estabelecidos no projeto.

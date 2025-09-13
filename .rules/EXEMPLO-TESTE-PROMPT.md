---
alwaysApply: true
description: Exemplo de Teste do Prompt Global - Análise do plan-ecom-001-exec-woo-to-bling.md
---

# 🎯 TESTE PRÁTICO DO PROMPT GLOBAL

## 📋 COMANDO TESTADO

```
@.rules/ @README.md @templates/ @agents/ @docs/meta/
TAREFA: Analisar o arquivo plan-ecom-001-exec-woo-to-bling.md e identificar gaps ou otimizações

Analise automaticamente a documentação e:
1. Identifique os melhores agentes especializados
2. Determine o tipo de plano necessário (macro/execução)
3. Execute conforme metodologia starter-kit-n8n
4. Aplique padrões visuais obrigatórios
```

## 🧠 ANÁLISE AUTOMÁTICA DETECTADA

### **Cenário Identificado:** C (Gap Analysis)
- **Keywords detectadas**: "analisar", "gaps", "otimizações"
- **Tipo de arquivo**: Plano de execução existente
- **Complexidade**: Média (workflow específico WooCommerce → Bling)

### **Agentes Selecionados Automaticamente:**
1. **`code-review.md`** → Análise de conformidade com padrões
2. **`integration-external-api.md`** → Expertise WooCommerce + Bling
3. **`backend-database-integration.md`** → Supabase e telemetria

### **Template Aplicado:** `plan-execution-template.md` (refatoração)

## 🔍 GAPS IDENTIFICADOS

### **❌ Problemas Estruturais:**

#### **1️⃣ Falta Template Universal**
- ❌ **Sem frontmatter** com `alwaysApply: true`
- ❌ **Título sem padrão** (falta "Padrão Universal")
- ❌ **Seções incompletas** (falta ✅ ❌ 🔧 📋 🚀)

#### **2️⃣ Harmonização Visual Ausente**
- ❌ **Sem destaques em negrito** nos termos-chave
- ❌ **Subtítulos sem estrutura** #### 
- ❌ **Steps sem numeração visual** (1️⃣, 2️⃣, 3️⃣)

#### **3️⃣ Conteúdo Técnico Incompleto**
- ❌ **Checklist de validação** ausente
- ❌ **Exemplos práticos** faltando
- ❌ **Anti-padrões não documentados**

### **⚡ Gaps Técnicos N8N:**

#### **1️⃣ Observabilidade Limitada**
- ❌ **Métricas específicas** não definidas (latência, throughput)
- ❌ **Alertas automáticos** não configurados
- ❌ **Dashboard monitoring** não mencionado

#### **2️⃣ Error Handling Incompleto**
- ❌ **Cenários de falha** específicos não mapeados
- ❌ **Rollback strategy** não definida
- ❌ **Circuit breaker** não implementado

#### **3️⃣ Performance e Scaling**
- ❌ **Rate limiting** específico por API não configurado
- ❌ **Batch processing** para múltiplos pedidos não considerado
- ❌ **Load testing** não planejado

## 🚀 OTIMIZAÇÕES RECOMENDADAS

### **🔧 Melhorias Estruturais:**

#### **1️⃣ Aplicar Template Universal**
```markdown
---
alwaysApply: true
description: Execução WooCommerce → Bling - Workflow completo com NFe e telemetria
---

# 🎯 Execução WooCommerce → Bling - Padrão Universal

## ✅ OBRIGATÓRIO - Use Sempre
- **Webhook seguro** → HMAC validation obrigatória
- **Idempotência** → Chaves determinísticas configuradas
```

#### **2️⃣ Adicionar Seções Obrigatórias**
- **✅ OBRIGATÓRIO** → Práticas essenciais
- **❌ PROIBIDO** → Anti-padrões que causam falhas
- **📋 CHECKLIST** → Validação pré-deploy
- **🚀 EXEMPLOS** → Casos de teste práticos

### **⚙️ Melhorias Técnicas:**

#### **1️⃣ Observabilidade Avançada**
```javascript
// Adicionar ao Function - Registry
const metrics = {
  workflow_latency: Date.now() - startTime,
  api_calls_count: { woo: 1, bling: 2, avisos: 1 },
  success_rate: calculateSuccessRate(),
  error_codes: collectErrorCodes()
};
```

#### **2️⃣ Error Handling Robusto**
```markdown
### **Cenários de Falha Mapeados:**
- **WooCommerce webhook down** → Retry exponential + DLQ
- **Bling API 429** → Rate limiting + queue
- **NFe timeout** → Async polling + notification
- **Supabase connection** → Local cache + sync later
```

#### **3️⃣ Performance Otimizada**
```markdown
### **Configuração de Performance:**
- **Timeout escalonado**: Webhook 5s → Bling 20s → NFe 60s
- **Batch size**: Máx 10 pedidos simultâneos
- **Rate limits**: Woo 60/min, Bling 100/min, Avisos 200/min
```

## 📊 PLANO DE IMPLEMENTAÇÃO

### **Fase 1: Refatoração Estrutural (1 dia)**
1. **Aplicar template universal** completo
2. **Adicionar harmonização visual** 
3. **Criar checklist validação**
4. **Documentar exemplos práticos**

### **Fase 2: Melhorias Técnicas (2-3 dias)**
1. **Implementar métricas avançadas**
2. **Configurar error handling robusto**
3. **Otimizar performance e scaling**
4. **Adicionar monitoring dashboard**

### **Fase 3: Validação e Deploy (1 dia)**
1. **Testes de carga**
2. **Validação checklist completo**
3. **Deploy com rollback preparado**
4. **Documentação final atualizada**

## 🎯 RESULTADO ESPERADO

### **Antes vs Depois:**

| **ANTES (Atual)** | **DEPOIS (Otimizado)** |
|-------------------|------------------------|
| ❌ Estrutura básica | ✅ **Template universal aplicado** |
| ❌ Sem harmonização | ✅ **Padrões visuais profissionais** |
| ❌ Observabilidade limitada | ✅ **Métricas e alertas completos** |
| ❌ Error handling básico | ✅ **Cenários de falha mapeados** |
| ❌ Performance não otimizada | ✅ **Scaling e rate limiting** |

**🚀 IMPACTO:** Workflow passará de "funcional" para "enterprise-grade" com observabilidade, robustez e performance otimizada!

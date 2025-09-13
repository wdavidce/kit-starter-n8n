---
alwaysApply: true
description: Sistema de Auto-Aprendizado - Evolução de fluxos baseada em dados de execução e métricas
---

# 🎯 Sistema de Auto-Aprendizado - Padrão Universal

## ✅ OBRIGATÓRIO - Use Sempre

- **Telemetria padronizada** → Capturar dados de cada execução automaticamente
- **Aprendizado com erros** → Análise de falhas recorrentes e sugestões de correção
- **Priorização inteligente** → Backlog orientado por impacto (frequência x severidade)
- **Registro estruturado** → Tabela `execution_registry` no Supabase
- **DLQ para falhas** → Fila `dead_letter_queue` com payload e metadados
- **Estado incremental** → Tabela `integrations_state` com cursores e versões

## ❌ PROIBIDO - Nunca Use
- Execuções sem telemetria → Impossibilita aprendizado e melhoria
- Erros sem registro estruturado → Perde oportunidade de evolução
- Melhorias sem priorização → Esforço desperdiçado em baixo impacto
- Estados não persistidos → Perde contexto entre execuções

## 🔧 COMO FAZER - Step by Step

### 1️⃣ Loop de Aprendizado Automático
1. **Execução envia métrica** → Consolidada para `execution_registry`
2. **Erro crítico registrado** → Item para `dead_letter_queue` com metadados
3. **Workflow Aprendizado** → Roda 1x/hora agregando métricas
4. **Ações priorizadas** → Gera plano com `templates/plan-macro-template.md`

### 2️⃣ Métricas Base Automáticas
- **Taxa de sucesso** → Por workflow/versão monitorada
- **Performance** → Tempo médio e p95 de execução
- **Top erros** → Ranking code/message e nós com falhas
- **Retries** → Acionados e efetividade medida

### 3️⃣ Implementação N8N
- **Node HTTP → Supabase** → REST API para inserir registros
- **Node Function** → Consolidar contagem de nós e duração
- **Workflow Aggregator** → Relatório via Avisos API

## 📋 CHECKLIST - Validação
- [ ] Tabela `execution_registry` criada no Supabase
- [ ] Tabela `dead_letter_queue` configurada
- [ ] Tabela `integrations_state` funcionando
- [ ] Workflow de aprendizado agendado
- [ ] Métricas base sendo capturadas
- [ ] Templates de plano configurados
- [ ] Testes sintéticos agendados
- [ ] Versionamento semântico nos workflows

## 🚀 EXEMPLOS PRÁTICOS

### ✅ CORRETO - Registro de Execução
```json
{
  "plan_id": "ecom-001-v1.2.0",
  "run_id": "run_2024_001_abc123",
  "workflow": "WooCommerce-to-Bling",
  "status": "success",
  "duration_ms": 2350,
  "nodes_executed": 8,
  "items_processed": 15,
  "timestamp": "2024-01-15T10:30:00Z"
}
```

### ❌ INCORRETO - Sem estrutura
```json
{
  "workflow": "integration",
  "success": true,
  "time": "10:30"
}
```


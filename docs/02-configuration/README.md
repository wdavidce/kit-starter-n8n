---
alwaysApply: true
description: Configuration - Configuração de variáveis de ambiente, credenciais e parâmetros
---

# 🎯 Configuration - Padrão Universal

## ✅ OBRIGATÓRIO - Use Sempre

- **Variáveis de ambiente** → `.env` para credenciais e endpoints
- **Credenciais seguras** → Nunca commitar segredos no repositório
- **Configs centralizadas** → scripts/package.json quando possível
- **Templates utilizados** → Usar modelos em `templates/`
- **Valores padrão seguros** → Configurações que não exponham dados
- **Dependências documentadas** → Todas as dependências externas catalogadas

## ❌ PROIBIDO - Nunca Use

- Segredos em código → Credenciais hardcoded
- Commits com .env → Vazamento de informações sensíveis
- Configs duplicadas → Inconsistência entre ambientes
- Documentação desatualizada → Dependências não catalogadas

## 🔧 COMO FAZER - Step by Step

### 1️⃣ Variáveis de Ambiente
- **Configure `.env`** → Para credenciais e endpoints
- **Use .env.example** → Template sem valores sensíveis

### 2️⃣ Parâmetros
- **Centralize configs** → Em scripts/package.json
- **Utilize templates** → Modelos prontos em `templates/`

### 3️⃣ Boas Práticas
- **Valores padrão seguros** → Configurações que não exponham dados
- **Documente dependências** → Catalogue todas as dependências externas

## 📋 CHECKLIST - Validação

- [ ] Arquivo .env configurado corretamente
- [ ] .env.example atualizado sem segredos
- [ ] Credenciais nunca commitadas
- [ ] Templates utilizados adequadamente
- [ ] Dependências externas documentadas
- [ ] Valores padrão seguros implementados

## 🚀 EXEMPLOS PRÁTICOS

### ✅ CORRETO - Configuração Segura

```bash
# .env.example
N8N_HOST=localhost
N8N_PORT=5678
SUPABASE_URL=https://your-project.supabase.co
SUPABASE_ANON_KEY=your_anon_key
```

### ❌ INCORRETO - Configuração Insegura

```bash
# ❌ NUNCA FAÇA ISTO
# .env commitado com valores reais
SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI...
API_SECRET=prod_sk_1234567890abcdef
```



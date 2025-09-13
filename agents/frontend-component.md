---
alwaysApply: true
description: Frontend Component Guide - Interface web para monitoramento e controle de workflows n8n
---

# 🎯 Frontend Component Guide - Padrão Universal

## ✅ OBRIGATÓRIO - Use Sempre

- **TypeScript strict** → Interfaces claras para props e estados
- **Tailwind CSS** → Styling responsivo e dark mode
- **n8n API integration** → Conectar com workflows e execuções
- **Real-time updates** → WebSocket ou polling para status
- **Error boundaries** → Tratamento de falhas gracioso
- **Loading states** → Skeleton loaders e spinners
- **Internationalization** → Suporte pt-BR e en

## ❌ PROIBIDO - Nunca Use

- Props sem tipagem → Usar interfaces TypeScript sempre
- Styling inline → Tailwind CSS é obrigatório
- Dados hardcoded → Consumir APIs n8n dinamicamente
- Estados sem loading → UX confusa e bugs
- Texto hardcoded → Usar next-intl para traduções
- Componentes sem acessibilidade → ARIA labels obrigatórios

## 🔧 COMO FAZER - Step by Step

### 1️⃣ Estrutura Base do Componente

#### **Component Structure**
```typescript
"use client";

import { FC, useState, useEffect } from 'react';
import { useTranslations } from 'next-intl';
import { cn } from '@/lib/utils';

interface N8nWorkflowCardProps {
  workflowId: string;
  name: string;
  status: 'active' | 'inactive' | 'error';
  lastExecution?: string;
  className?: string;
  onExecute?: (workflowId: string) => void;
}

export const N8nWorkflowCard: FC<N8nWorkflowCardProps> = ({
  workflowId,
  name,
  status,
  lastExecution,
  className,
  onExecute
}) => {
  const t = useTranslations('workflows');
  const [isExecuting, setIsExecuting] = useState(false);
  
  return (
    <div className={cn(
      "rounded-[10px] bg-white p-6 shadow-1 dark:bg-gray-dark",
      "border border-stroke dark:border-dark-3",
      className
    )}>
      {/* Component content */}
    </div>
  );
};
```

### 2️⃣ N8N API Integration

#### **Custom Hook para N8N**
```typescript
// hooks/useN8nWorkflows.ts
import { useState, useEffect } from 'react';

interface N8nWorkflow {
  id: string;
  name: string;
  active: boolean;
  tags: string[];
  createdAt: string;
  updatedAt: string;
}

export const useN8nWorkflows = () => {
  const [workflows, setWorkflows] = useState<N8nWorkflow[]>([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    const fetchWorkflows = async () => {
      try {
        const response = await fetch('/api/n8n/workflows', {
          headers: {
            'Authorization': `Bearer ${process.env.N8N_API_KEY}`,
            'Content-Type': 'application/json'
          }
        });
        
        if (!response.ok) throw new Error('Failed to fetch workflows');
        
        const data = await response.json();
        setWorkflows(data.data || []);
      } catch (err) {
        setError(err instanceof Error ? err.message : 'Unknown error');
      } finally {
        setLoading(false);
      }
    };

    fetchWorkflows();
  }, []);

  return { workflows, loading, error };
};
```

#### **Real-time Status Updates**
```typescript
// hooks/useWorkflowStatus.ts
import { useState, useEffect } from 'react';

export const useWorkflowStatus = (workflowId: string) => {
  const [status, setStatus] = useState<'idle' | 'running' | 'success' | 'error'>('idle');
  const [lastExecution, setLastExecution] = useState<string | null>(null);

  useEffect(() => {
    // Polling a cada 5 segundos
    const interval = setInterval(async () => {
      try {
        const response = await fetch(`/api/n8n/workflows/${workflowId}/executions`);
        const data = await response.json();
        
        if (data.data && data.data.length > 0) {
          const latest = data.data[0];
          setStatus(latest.finished ? 'success' : latest.stoppedAt ? 'error' : 'running');
          setLastExecution(latest.startedAt);
        }
      } catch (error) {
        console.error('Error fetching execution status:', error);
      }
    }, 5000);

    return () => clearInterval(interval);
  }, [workflowId]);

  return { status, lastExecution };
};
```

### 3️⃣ Styling e Tema

#### **Tailwind Patterns para N8N**
```typescript
// Status indicators
const statusStyles = {
  active: "bg-green-100 text-green-800 dark:bg-green-900 dark:text-green-200",
  inactive: "bg-gray-100 text-gray-800 dark:bg-gray-700 dark:text-gray-200",
  error: "bg-red-100 text-red-800 dark:bg-red-900 dark:text-red-200",
  running: "bg-blue-100 text-blue-800 dark:bg-blue-900 dark:text-blue-200"
};

// Card containers
const cardStyle = cn(
  "rounded-[10px] bg-white p-6 shadow-1 dark:bg-gray-dark",
  "border border-stroke dark:border-dark-3",
  "transition-all duration-200 hover:shadow-md"
);

// Action buttons
const buttonStyle = cn(
  "rounded-md px-4 py-2 text-sm font-medium",
  "bg-primary text-white hover:bg-opacity-90",
  "disabled:opacity-50 disabled:cursor-not-allowed",
  "focus:outline-none focus:ring-2 focus:ring-primary focus:ring-offset-2"
);
```

#### **Responsive Design Pattern**
```typescript
<div className={cn(
  // Layout base
  "grid gap-4",
  // Responsive columns
  "grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4",
  // Spacing
  "p-4 sm:p-6 lg:p-8"
)}>
```

### 4️⃣ Estados e Loading

#### **Loading States Implementation**
```typescript
import { Skeleton } from '@/components/ui/skeleton';

const WorkflowSkeleton = () => (
  <div className="rounded-[10px] bg-white p-6 shadow-1 dark:bg-gray-dark">
    <Skeleton className="h-6 w-3/4 mb-4" />
    <Skeleton className="h-4 w-full mb-2" />
    <Skeleton className="h-4 w-2/3 mb-4" />
    <Skeleton className="h-8 w-24" />
  </div>
);

// No componente principal
if (loading) {
  return (
    <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4">
      {Array.from({ length: 6 }).map((_, i) => (
        <WorkflowSkeleton key={i} />
      ))}
    </div>
  );
}
```

#### **Error Boundary Pattern**
```typescript
import { AlertCircle } from 'lucide-react';

const ErrorDisplay = ({ error, onRetry }: { error: string; onRetry: () => void }) => (
  <div className="flex flex-col items-center justify-center p-8 text-center">
    <AlertCircle className="h-12 w-12 text-red-500 mb-4" />
    <h3 className="text-lg font-semibold text-gray-900 dark:text-white mb-2">
      {t('error.title')}
    </h3>
    <p className="text-gray-600 dark:text-gray-400 mb-4">{error}</p>
    <button onClick={onRetry} className={buttonStyle}>
      {t('error.retry')}
    </button>
  </div>
);
```

## 📋 CHECKLIST - Validação

- [ ] **TypeScript interfaces** definidas para todas as props
- [ ] **Tailwind CSS** usado para styling responsivo
- [ ] **Dark mode support** implementado
- [ ] **N8N API integration** funcionando
- [ ] **Loading states** com skeleton loaders
- [ ] **Error boundaries** implementados
- [ ] **Internationalization** com next-intl
- [ ] **Accessibility** com ARIA labels
- [ ] **Real-time updates** configurados
- [ ] **Performance optimized** com memo quando necessário
- [ ] **Responsive design** mobile-first
- [ ] **Semantic HTML** estruturado

## 🚀 EXEMPLOS PRÁTICOS

### ✅ CORRETO - Componente N8N Completo

#### **Workflow Dashboard Component**
```typescript
"use client";

import { FC } from 'react';
import { useTranslations } from 'next-intl';
import { Play, Pause, AlertCircle, CheckCircle } from 'lucide-react';
import { cn } from '@/lib/utils';
import { useN8nWorkflows, useWorkflowStatus } from '@/hooks/n8n';

interface WorkflowDashboardProps {
  className?: string;
}

export const WorkflowDashboard: FC<WorkflowDashboardProps> = ({ className }) => {
  const t = useTranslations('workflows');
  const { workflows, loading, error } = useN8nWorkflows();

  if (loading) return <WorkflowSkeleton />;
  if (error) return <ErrorDisplay error={error} onRetry={() => window.location.reload()} />;

  return (
    <div className={cn("space-y-6", className)}>
      <div className="flex items-center justify-between">
        <h1 className="text-2xl font-bold text-gray-900 dark:text-white">
          {t('dashboard.title')}
        </h1>
        <div className="text-sm text-gray-500 dark:text-gray-400">
          {t('dashboard.totalWorkflows', { count: workflows.length })}
        </div>
      </div>

      <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-6">
        {workflows.map((workflow) => (
          <WorkflowCard 
            key={workflow.id} 
            workflow={workflow}
            onExecute={(id) => executeWorkflow(id)}
          />
        ))}
      </div>
    </div>
  );
};

const WorkflowCard: FC<{ workflow: N8nWorkflow; onExecute: (id: string) => void }> = ({ 
  workflow, 
  onExecute 
}) => {
  const t = useTranslations('workflows');
  const { status, lastExecution } = useWorkflowStatus(workflow.id);
  
  const StatusIcon = {
    active: CheckCircle,
    inactive: Pause,
    error: AlertCircle,
    running: Play
  }[status];

  return (
    <div className={cn(
      "rounded-[10px] bg-white p-6 shadow-1 dark:bg-gray-dark",
      "border border-stroke dark:border-dark-3",
      "transition-all duration-200 hover:shadow-md"
    )}>
      <div className="flex items-start justify-between mb-4">
        <h3 className="text-lg font-semibold text-gray-900 dark:text-white line-clamp-2">
          {workflow.name}
        </h3>
        <StatusIcon className={cn(
          "h-5 w-5 flex-shrink-0",
          status === 'active' && "text-green-500",
          status === 'inactive' && "text-gray-400",
          status === 'error' && "text-red-500",
          status === 'running' && "text-blue-500 animate-pulse"
        )} />
      </div>

      <div className="space-y-2 mb-4">
        <div className="flex items-center justify-between text-sm">
          <span className="text-gray-500 dark:text-gray-400">{t('card.status')}</span>
          <span className={cn(
            "px-2 py-1 rounded-full text-xs font-medium",
            statusStyles[status]
          )}>
            {t(`status.${status}`)}
          </span>
        </div>
        
        {lastExecution && (
          <div className="flex items-center justify-between text-sm">
            <span className="text-gray-500 dark:text-gray-400">{t('card.lastExecution')}</span>
            <span className="text-gray-700 dark:text-gray-300">
              {new Date(lastExecution).toLocaleDateString()}
            </span>
          </div>
        )}
      </div>

      <button
        onClick={() => onExecute(workflow.id)}
        disabled={status === 'running'}
        className={cn(
          "w-full rounded-md px-4 py-2 text-sm font-medium",
          "bg-primary text-white hover:bg-opacity-90",
          "disabled:opacity-50 disabled:cursor-not-allowed",
          "focus:outline-none focus:ring-2 focus:ring-primary focus:ring-offset-2",
          "transition-colors duration-200"
        )}
        aria-label={t('card.executeWorkflow', { name: workflow.name })}
      >
        {status === 'running' ? t('card.executing') : t('card.execute')}
      </button>
    </div>
  );
};
```

### ❌ INCORRETO - Componente Sem Padrão

#### **Problemas Identificados**
```typescript
// ❌ INCORRETO - Múltiplas falhas
export function BadWorkflowCard(props: any) {  // Props sem tipagem
  return (
    <div style={{ padding: '20px', backgroundColor: 'white' }}>  {/* Styling inline */}
      <h3>Workflow Name</h3>  {/* Texto hardcoded */}
      <button onClick={() => fetch('/api/execute')}>  {/* Sem loading/error handling */}
        Execute  {/* Sem tradução */}
      </button>
    </div>
  );  // Sem acessibilidade, sem dark mode, sem responsividade
}
```

#### **Falhas Críticas**
- ❌ **Props sem tipagem** (usa `any`)
- ❌ **Styling inline** ao invés de Tailwind
- ❌ **Texto hardcoded** sem internacionalização
- ❌ **Sem loading states** ou error handling
- ❌ **Sem acessibilidade** (ARIA labels)
- ❌ **Sem dark mode** support
- ❌ **Não responsivo** para mobile

**RESULTADO ESPERADO**: Qualquer IA que ler este documento criará componentes React modernos, acessíveis e integrados com n8n automaticamente.
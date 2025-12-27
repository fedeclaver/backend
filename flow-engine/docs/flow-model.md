# Modelo de Datos del Flujo

Este documento define el schema completo de un **Flow** en FlowEngine.

---

## 📋 Schema Completo de un Flow

```typescript
interface Flow {
  // Identificación
  id: string;                    // Unique identifier
  name: string;                  // Human-readable name
  version: string;               // Semantic versioning (1.0.0)
  description?: string;          // Optional description

  // Estructura
  startNodeId: string;           // ID del nodo inicial
  nodes: Node[];                 // Array de nodos
  edges: Edge[];                 // Array de conexiones

  // Metadata
  metadata: {
    author: string;
    createdAt: string;           // ISO 8601 timestamp
    updatedAt: string;
    tags?: string[];             // Categorización
    category?: string;           // 'ecommerce' | 'ticketing' | 'linktree' | etc
  };

  // Configuración global
  config?: {
    timeout?: number;            // Max execution time (seconds)
    maxDepth?: number;           // Max nodes to traverse
    locale?: string;             // 'es' | 'en' | etc
    allowCycles?: boolean;       // Allow loops in flow
  };
}
```

---

## 🎯 Schema de Node

### Base Node (Todos los nodos extienden esto)

```typescript
interface BaseNode {
  id: string;                    // Unique within flow
  type: NodeType;                // Tipo de nodo
  name?: string;                 // Optional label
  description?: string;          // Documentation
  config: object;                // Configuración específica del tipo
  metadata?: {
    position?: { x: number; y: number };  // Para UI visual
    color?: string;
    icon?: string;
  };
}

type NodeType =
  | 'linktree'
  | 'form'
  | 'chatbot'
  | 'action'
  | 'human'
  | 'decision'
  | 'end';
```

---

### 1. Linktree Node

```typescript
interface LinktreeNode extends BaseNode {
  type: 'linktree';
  config: {
    title: string;
    description?: string;
    options: LinktreeOption[];
    displayStyle?: 'buttons' | 'list' | 'grid';
    allowMultiSelect?: boolean;  // Para selección múltiple
  };
}

interface LinktreeOption {
  id: string;
  label: string;
  description?: string;
  icon?: string;                 // Emoji or icon identifier
  targetEdgeId: string;          // Edge a seguir si se selecciona
  disabled?: boolean;
  metadata?: object;             // Data adicional
}
```

**Ejemplo JSON:**
```json
{
  "id": "node_main_menu",
  "type": "linktree",
  "name": "Menú Principal",
  "config": {
    "title": "¿Qué te gustaría hacer?",
    "description": "Selecciona una opción del menú",
    "displayStyle": "buttons",
    "options": [
      {
        "id": "opt_order",
        "label": "Hacer un pedido",
        "icon": "🛒",
        "targetEdgeId": "edge_to_order"
      },
      {
        "id": "opt_track",
        "label": "Rastrear pedido",
        "icon": "📦",
        "targetEdgeId": "edge_to_tracking"
      },
      {
        "id": "opt_support",
        "label": "Soporte",
        "icon": "💬",
        "targetEdgeId": "edge_to_support"
      }
    ]
  }
}
```

---

### 2. Form Node

```typescript
interface FormNode extends BaseNode {
  type: 'form';
  config: {
    title: string;
    description?: string;
    fields: FormField[];
    submitLabel?: string;        // Default: "Enviar"
    cancelLabel?: string;
    cancelEdgeId?: string;       // Edge si usuario cancela
  };
}

interface FormField {
  id: string;
  label: string;
  type: FieldType;
  required: boolean;
  defaultValue?: any;
  placeholder?: string;
  helpText?: string;
  validation?: FieldValidation;
  conditional?: {               // Mostrar campo condicionalmente
    dependsOn: string;          // ID de otro field
    condition: string;          // Expression
  };
}

type FieldType =
  | 'text'
  | 'email'
  | 'phone'
  | 'number'
  | 'textarea'
  | 'select'
  | 'multiselect'
  | 'radio'
  | 'checkbox'
  | 'date'
  | 'time'
  | 'file';

interface FieldValidation {
  minLength?: number;
  maxLength?: number;
  min?: number;                 // Para numbers/dates
  max?: number;
  pattern?: string;             // Regex
  customMessage?: string;       // Error message
  options?: string[];           // Para select/radio
}
```

**Ejemplo JSON:**
```json
{
  "id": "node_order_form",
  "type": "form",
  "name": "Formulario de Pedido",
  "config": {
    "title": "Completa los datos de tu pedido",
    "submitLabel": "Confirmar pedido",
    "fields": [
      {
        "id": "field_name",
        "label": "Nombre completo",
        "type": "text",
        "required": true,
        "validation": {
          "minLength": 3,
          "maxLength": 100,
          "pattern": "^[a-zA-ZáéíóúÁÉÍÓÚñÑ\\s]+$"
        }
      },
      {
        "id": "field_email",
        "label": "Email",
        "type": "email",
        "required": true
      },
      {
        "id": "field_phone",
        "label": "Teléfono",
        "type": "phone",
        "required": true,
        "placeholder": "+54 11 1234-5678",
        "validation": {
          "pattern": "^\\+?[0-9\\s-]{10,}$"
        }
      },
      {
        "id": "field_delivery",
        "label": "Tipo de entrega",
        "type": "radio",
        "required": true,
        "validation": {
          "options": ["delivery", "pickup"]
        }
      },
      {
        "id": "field_address",
        "label": "Dirección de entrega",
        "type": "text",
        "required": true,
        "conditional": {
          "dependsOn": "field_delivery",
          "condition": "{{field_delivery}} === 'delivery'"
        }
      }
    ]
  }
}
```

---

### 3. Chatbot Node

```typescript
interface ChatbotNode extends BaseNode {
  type: 'chatbot';
  config: {
    message: string;
    responseType: 'single_choice' | 'multiple_choice' | 'free_text';
    options?: ChatbotOption[];   // Para choice types
    allowCustomInput?: boolean;  // Permitir texto libre además de opciones
    validation?: {
      pattern?: string;
      minLength?: number;
      maxLength?: number;
    };
    placeholder?: string;
  };
}

interface ChatbotOption {
  id: string;
  label: string;
  value: any;
  targetEdgeId?: string;        // Si cada opción lleva a nodo diferente
}
```

**Ejemplo JSON:**
```json
{
  "id": "node_ask_size",
  "type": "chatbot",
  "name": "Pregunta: Tamaño",
  "config": {
    "message": "¿Qué tamaño de pizza deseas?",
    "responseType": "single_choice",
    "options": [
      {
        "id": "size_small",
        "label": "Pequeña (25cm)",
        "value": "small"
      },
      {
        "id": "size_medium",
        "label": "Mediana (30cm)",
        "value": "medium"
      },
      {
        "id": "size_large",
        "label": "Grande (40cm)",
        "value": "large"
      }
    ]
  }
}
```

---

### 4. Action Node

```typescript
interface ActionNode extends BaseNode {
  type: 'action';
  config: {
    actionType: string;          // Handler identifier
    params: Record<string, any>; // Parámetros con templating
    onSuccess?: string;          // EdgeId si success
    onError?: string;            // EdgeId si error
    retryPolicy?: {
      maxRetries: number;
      backoff: 'fixed' | 'exponential';
      delayMs?: number;
    };
    timeout?: number;            // Timeout específico (ms)
  };
}
```

**Ejemplo JSON:**
```json
{
  "id": "node_create_order",
  "type": "action",
  "name": "Crear Orden en DB",
  "config": {
    "actionType": "create_database_record",
    "params": {
      "table": "orders",
      "data": {
        "customerName": "{{context.field_name}}",
        "email": "{{context.field_email}}",
        "phone": "{{context.field_phone}}",
        "items": "{{context.selectedItems}}",
        "total": "{{context.calculatedTotal}}",
        "status": "pending"
      }
    },
    "onSuccess": "edge_to_confirmation",
    "onError": "edge_to_error",
    "retryPolicy": {
      "maxRetries": 3,
      "backoff": "exponential"
    }
  }
}
```

---

### 5. Human Node

```typescript
interface HumanNode extends BaseNode {
  type: 'human';
  config: {
    assignToGroup: string;       // Group ID
    priority: 'low' | 'medium' | 'high' | 'urgent';
    title: string;
    description?: string;
    sla?: {
      responseTime: number;      // Seconds
      escalateToGroup?: string;  // Group si se pasa SLA
    };
    allowedActions: HumanAction[];
    contextToShow?: string[];    // Context keys a mostrar al humano
  };
}

interface HumanAction {
  id: string;
  label: string;
  type: 'approve' | 'reject' | 'custom';
  targetEdgeId: string;
  requireComment?: boolean;
}
```

**Ejemplo JSON:**
```json
{
  "id": "node_manual_review",
  "type": "human",
  "name": "Revisión Manual",
  "config": {
    "assignToGroup": "fraud_team",
    "priority": "high",
    "title": "Orden de alto monto requiere aprobación",
    "description": "Revisar datos del cliente y orden antes de aprobar",
    "sla": {
      "responseTime": 1800,
      "escalateToGroup": "fraud_supervisors"
    },
    "allowedActions": [
      {
        "id": "approve",
        "label": "Aprobar orden",
        "type": "approve",
        "targetEdgeId": "edge_approved"
      },
      {
        "id": "reject",
        "label": "Rechazar orden",
        "type": "reject",
        "targetEdgeId": "edge_rejected",
        "requireComment": true
      },
      {
        "id": "request_docs",
        "label": "Solicitar documentación",
        "type": "custom",
        "targetEdgeId": "edge_request_docs"
      }
    ],
    "contextToShow": ["field_name", "field_email", "calculatedTotal"]
  }
}
```

---

### 6. Decision Node

```typescript
interface DecisionNode extends BaseNode {
  type: 'decision';
  config: {
    conditions: DecisionCondition[];
    defaultEdgeId: string;       // Fallback si ninguna condición cumple
    evaluationMode?: 'first_match' | 'all_matches';
  };
}

interface DecisionCondition {
  id: string;
  expression: string;            // Condición evaluable
  targetEdgeId: string;
  description?: string;          // Para documentación
}
```

**Ejemplo JSON:**
```json
{
  "id": "node_check_total",
  "type": "decision",
  "name": "Decisión: Validar Monto",
  "config": {
    "evaluationMode": "first_match",
    "conditions": [
      {
        "id": "cond_high_value",
        "expression": "{{context.calculatedTotal}} > 10000",
        "targetEdgeId": "edge_to_manual_review",
        "description": "Montos > $10000 requieren aprobación"
      },
      {
        "id": "cond_medium_value",
        "expression": "{{context.calculatedTotal}} > 5000",
        "targetEdgeId": "edge_to_automated_verification",
        "description": "Montos $5000-$10000 verificación automática"
      }
    ],
    "defaultEdgeId": "edge_to_auto_approve"
  }
}
```

---

### 7. End Node

```typescript
interface EndNode extends BaseNode {
  type: 'end';
  config: {
    status: 'completed' | 'cancelled' | 'failed';
    message?: string;            // Mensaje final al usuario
    finalActions?: ActionConfig[]; // Acciones finales
    metadata?: Record<string, any>;
  };
}
```

**Ejemplo JSON:**
```json
{
  "id": "node_end_success",
  "type": "end",
  "name": "Fin Exitoso",
  "config": {
    "status": "completed",
    "message": "¡Pedido confirmado! Número de orden: {{context.orderId}}",
    "finalActions": [
      {
        "actionType": "send_email",
        "params": {
          "to": "{{context.field_email}}",
          "template": "order_confirmation",
          "data": {
            "orderNumber": "{{context.orderId}}",
            "total": "{{context.calculatedTotal}}"
          }
        }
      }
    ]
  }
}
```

---

## 🔗 Schema de Edge

```typescript
interface Edge {
  id: string;
  sourceNodeId: string;
  targetNodeId: string;
  label?: string;                // Para UI
  condition?: EdgeCondition;     // Opcional: condición para tomar este edge
  priority?: number;             // Para resolver múltiples edges del mismo nodo
  metadata?: {
    color?: string;
    style?: 'solid' | 'dashed' | 'dotted';
  };
}

interface EdgeCondition {
  expression: string;            // "{{context.total}} > 100"
  operator?: string;             // 'equals' | 'greaterThan' | 'lessThan' | etc
  value?: any;                   // Valor a comparar (legacy)
}
```

**Ejemplo JSON:**
```json
{
  "id": "edge_to_manual_review",
  "sourceNodeId": "node_check_total",
  "targetNodeId": "node_manual_review",
  "label": "Total > $10000",
  "condition": {
    "expression": "{{context.calculatedTotal}} > 10000"
  },
  "metadata": {
    "color": "red",
    "style": "dashed"
  }
}
```

---

## 📊 Ejemplo Visual del Modelo

```
┌─────────────────┐
│  START NODE     │
│  (Linktree)     │
└────────┬────────┘
         │ edge_to_form
         ▼
┌─────────────────┐
│   FORM NODE     │
│ (Datos pedido)  │
└────────┬────────┘
         │ (auto)
         ▼
┌─────────────────┐
│  ACTION NODE    │
│ (Calcular $)    │
└────────┬────────┘
         │ (auto)
         ▼
┌─────────────────┐
│ DECISION NODE   │
│  (Check monto)  │
└────┬──────┬─────┘
     │      │
     │      └─────────────┐
     │ > $10k            │ < $10k
     ▼                   ▼
┌─────────────┐    ┌─────────────┐
│ HUMAN NODE  │    │ ACTION NODE │
│ (Aprobación)│    │ (Crear orden)│
└──────┬──────┘    └──────┬──────┘
       │                  │
       │ approved         │
       └─────────┬────────┘
                 ▼
         ┌──────────────┐
         │   END NODE   │
         │  (Success)   │
         └──────────────┘
```

---

## ✅ Validaciones del Modelo

Al crear/modificar un Flow, validar:

### Integridad Referencial
- ✅ `startNodeId` existe en `nodes`
- ✅ Todos los `sourceNodeId` y `targetNodeId` de edges existen
- ✅ Todos los `targetEdgeId` en opciones/acciones existen

### Estructura del Grafo
- ✅ Hay al menos un camino desde `startNodeId` a un `EndNode`
- ✅ No hay nodos huérfanos (sin entrada ni salida, excepto start/end)
- ✅ Si `allowCycles: false`, detectar y prevenir ciclos

### Configuraciones
- ✅ Cada nodo tiene config válido según su tipo
- ✅ Expresiones en condiciones son válidas
- ✅ ActionTypes referenciados existen
- ✅ Groups referenciados existen

### Límites
- ✅ Max nodes: 1000 (prevenir flujos masivos)
- ✅ Max edges: 2000
- ✅ Max depth: 100 (prevenir recursión infinita)

---

## 🔄 Versionado de Flujos

Cuando se modifica un Flow con instancias activas:

1. **No modificar el original** - Crear nueva versión
2. **Mantener versión anterior** - Instancias en curso la siguen usando
3. **Nuevas instancias** - Usan la nueva versión
4. **Migración opcional** - Migrar instancias a nueva versión con cuidado

```json
{
  "id": "flow_pizza_order",
  "version": "2.0.0",
  "previousVersion": "1.0.0",
  "changeLog": "Agregado paso de validación de stock"
}
```

---

**Última actualización**: 2025-12-27
**Propósito**: Definir schema de datos para implementación de FlowEngine

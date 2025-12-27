# models/ - Modelos de Datos

Esta carpeta contiene las definiciones de modelos y schemas de validación.

## 🎯 Responsabilidad

Los modelos definen:
- Estructura de datos
- Schemas de validación
- Tipos TypeScript/JSDoc
- Valores por defecto

## 📁 Archivos a Crear

```
/models
 ├── Flow.js          # Modelo de Flow
 ├── Instance.js      # Modelo de Instance
 ├── Node.js          # Modelos de diferentes tipos de nodos
 ├── Edge.js          # Modelo de Edge
 ├── Group.js         # Modelo de Group
 ├── Action.js        # Modelo de Action
 └── index.js         # Exporta todos los modelos
```

---

## 📝 Ejemplo: Flow.js

Usar **Zod** para validación (recomendado) o **Joi**.

```javascript
const { z } = require('zod');

// Schema de Node base
const BaseNodeSchema = z.object({
  id: z.string(),
  type: z.enum([
    'linktree',
    'form',
    'chatbot',
    'action',
    'human',
    'decision',
    'end'
  ]),
  name: z.string().optional(),
  description: z.string().optional(),
  config: z.object({}), // Se valida específicamente según type
  metadata: z.object({
    position: z.object({
      x: z.number(),
      y: z.number()
    }).optional(),
    color: z.string().optional(),
    icon: z.string().optional()
  }).optional()
});

// Schema de Edge
const EdgeSchema = z.object({
  id: z.string(),
  sourceNodeId: z.string(),
  targetNodeId: z.string(),
  label: z.string().optional(),
  condition: z.object({
    expression: z.string()
  }).optional(),
  priority: z.number().optional(),
  metadata: z.object({}).optional()
});

// Schema de Flow completo
const FlowSchema = z.object({
  id: z.string(),
  name: z.string(),
  version: z.string().regex(/^\d+\.\d+\.\d+$/), // Semantic versioning
  description: z.string().optional(),
  startNodeId: z.string(),
  nodes: z.array(BaseNodeSchema).min(1),
  edges: z.array(EdgeSchema),
  metadata: z.object({
    author: z.string(),
    createdAt: z.string().datetime(),
    updatedAt: z.string().datetime(),
    tags: z.array(z.string()).optional(),
    category: z.string().optional()
  }),
  config: z.object({
    timeout: z.number().optional(),
    maxDepth: z.number().optional(),
    locale: z.string().optional(),
    allowCycles: z.boolean().optional()
  }).optional()
});

// Validación específica por tipo de nodo
const LinktreeNodeSchema = BaseNodeSchema.extend({
  type: z.literal('linktree'),
  config: z.object({
    title: z.string(),
    description: z.string().optional(),
    options: z.array(z.object({
      id: z.string(),
      label: z.string(),
      description: z.string().optional(),
      icon: z.string().optional(),
      targetEdgeId: z.string(),
      disabled: z.boolean().optional(),
      metadata: z.object({}).optional()
    })).min(1),
    displayStyle: z.enum(['buttons', 'list', 'grid']).optional(),
    allowMultiSelect: z.boolean().optional()
  })
});

const FormNodeSchema = BaseNodeSchema.extend({
  type: z.literal('form'),
  config: z.object({
    title: z.string(),
    description: z.string().optional(),
    fields: z.array(z.object({
      id: z.string(),
      label: z.string(),
      type: z.enum([
        'text', 'email', 'phone', 'number',
        'textarea', 'select', 'multiselect',
        'radio', 'checkbox', 'date', 'time', 'file'
      ]),
      required: z.boolean(),
      defaultValue: z.any().optional(),
      placeholder: z.string().optional(),
      helpText: z.string().optional(),
      validation: z.object({
        minLength: z.number().optional(),
        maxLength: z.number().optional(),
        min: z.number().optional(),
        max: z.number().optional(),
        pattern: z.string().optional(),
        customMessage: z.string().optional(),
        options: z.array(z.string()).optional()
      }).optional(),
      conditional: z.object({
        dependsOn: z.string(),
        condition: z.string()
      }).optional()
    })).min(1),
    submitLabel: z.string().optional(),
    cancelLabel: z.string().optional(),
    cancelEdgeId: z.string().optional()
  })
});

// ... Schemas para otros tipos de nodos

module.exports = {
  FlowSchema,
  BaseNodeSchema,
  EdgeSchema,
  LinktreeNodeSchema,
  FormNodeSchema
  // ... exportar todos los schemas
};
```

---

## 📝 Ejemplo: Instance.js

```javascript
const { z } = require('zod');

const HistoryEntrySchema = z.object({
  id: z.string(),
  timestamp: z.string().datetime(),
  nodeId: z.string(),
  action: z.enum([
    'node_entered',
    'node_exited',
    'user_input_received',
    'action_executed',
    'human_action_taken',
    'condition_evaluated',
    'error_occurred',
    'retry_attempted'
  ]),
  data: z.object({}).optional(),
  userId: z.string().optional(),
  duration: z.number().optional()
});

const InstanceSchema = z.object({
  id: z.string(),
  flowId: z.string(),
  flowVersion: z.string(),
  status: z.enum([
    'active',
    'waiting_user_input',
    'waiting_human_action',
    'completed',
    'cancelled',
    'error',
    'timeout'
  ]),
  currentNodeId: z.string(),
  previousNodeId: z.string().optional(),
  context: z.record(z.any()),
  history: z.array(HistoryEntrySchema),
  metadata: z.object({
    userId: z.string().optional(),
    startedAt: z.string().datetime(),
    updatedAt: z.string().datetime(),
    completedAt: z.string().datetime().optional(),
    assignedToGroup: z.string().optional(),
    assignedToUser: z.string().optional(),
    priority: z.enum(['low', 'medium', 'high', 'urgent']).optional(),
    tags: z.array(z.string()).optional()
  }),
  execution: z.object({
    depth: z.number(),
    startTime: z.string().datetime(),
    lastActivityAt: z.string().datetime(),
    timeoutAt: z.string().datetime().optional(),
    retryCount: z.number().optional()
  }),
  error: z.object({
    code: z.string(),
    message: z.string(),
    nodeId: z.string(),
    timestamp: z.string().datetime(),
    stack: z.string().optional()
  }).optional()
});

module.exports = {
  InstanceSchema,
  HistoryEntrySchema
};
```

---

## 📝 Ejemplo: Group.js

```javascript
const { z } = require('zod');

const GroupSchema = z.object({
  id: z.string(),
  name: z.string(),
  members: z.array(z.object({
    userId: z.string(),
    role: z.enum(['agent', 'supervisor', 'admin'])
  })),
  assignmentStrategy: z.enum([
    'round_robin',
    'load_balanced',
    'manual',
    'skill_based'
  ]),
  metadata: z.object({
    department: z.string().optional(),
    timezone: z.string().optional()
  }).optional()
});

module.exports = {
  GroupSchema
};
```

---

## 🏭 Factory Functions (Opcional)

Crear funciones helper para construir objetos:

```javascript
// Flow.js

/**
 * Crea una nueva instancia de Flow con valores por defecto
 */
function createFlow(data) {
  const now = new Date().toISOString();

  const flow = {
    ...data,
    metadata: {
      ...data.metadata,
      createdAt: data.metadata?.createdAt || now,
      updatedAt: data.metadata?.updatedAt || now
    },
    config: {
      timeout: 3600,
      maxDepth: 100,
      locale: 'es',
      allowCycles: false,
      ...data.config
    }
  };

  // Validar
  return FlowSchema.parse(flow);
}

/**
 * Crea una nueva instancia
 */
function createInstance(flowId, flowVersion, initialContext = {}) {
  const now = new Date().toISOString();
  const id = generateUUID();

  const instance = {
    id,
    flowId,
    flowVersion,
    status: 'active',
    currentNodeId: null, // Se setea al iniciar
    previousNodeId: null,
    context: initialContext,
    history: [],
    metadata: {
      startedAt: now,
      updatedAt: now
    },
    execution: {
      depth: 0,
      startTime: now,
      lastActivityAt: now
    }
  };

  return InstanceSchema.parse(instance);
}

module.exports = {
  FlowSchema,
  createFlow,
  createInstance
};
```

---

## 🔍 Validación de Datos

Siempre validar antes de guardar:

```javascript
// En un service
const { FlowSchema } = require('../models/Flow');

async function saveFlow(flowData) {
  try {
    // Validar
    const validatedFlow = FlowSchema.parse(flowData);

    // Guardar
    await storage.saveFlow(validatedFlow);

    return validatedFlow;

  } catch (error) {
    if (error.name === 'ZodError') {
      throw new ValidationError('Invalid flow data', error.errors);
    }
    throw error;
  }
}
```

---

## 📚 Documentación con JSDoc (Opcional)

Si no usas TypeScript, documentar con JSDoc:

```javascript
/**
 * @typedef {Object} Flow
 * @property {string} id - Unique identifier
 * @property {string} name - Flow name
 * @property {string} version - Semantic version
 * @property {string} description - Flow description
 * @property {string} startNodeId - ID of start node
 * @property {Node[]} nodes - Array of nodes
 * @property {Edge[]} edges - Array of edges
 * @property {object} metadata - Metadata
 * @property {object} config - Configuration
 */

/**
 * @typedef {Object} Instance
 * @property {string} id
 * @property {string} flowId
 * @property {'active'|'waiting_user_input'|'completed'} status
 * ... etc
 */
```

---

## 🔗 Referencias

- `/docs/flow-model.md` - Estructura completa de datos
- Zod documentation: https://zod.dev

---

**Última actualización**: 2025-12-27

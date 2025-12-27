# Modelo de Ejecución de FlowEngine

Este documento describe cómo el motor ejecuta flujos y gestiona instancias.

---

## 🎬 Conceptos de Ejecución

### Flow vs Instance

- **Flow**: Blueprint estático (plantilla)
- **Instance**: Ejecución concreta con estado propio

**Analogía**:
- Flow = Clase en programación
- Instance = Objeto instanciado

Una Flow puede tener miles de Instances ejecutándose simultáneamente.

---

## 📊 Schema de Instance

```typescript
interface Instance {
  // Identificación
  id: string;                    // UUID único
  flowId: string;                // Referencia al Flow
  flowVersion: string;           // Versión del Flow usado

  // Estado de ejecución
  status: InstanceStatus;
  currentNodeId: string;         // Nodo actual
  previousNodeId?: string;       // Nodo anterior

  // Datos acumulados
  context: Record<string, any>;  // Datos dinámicos del flujo

  // Historial completo
  history: HistoryEntry[];       // Log de todas las transiciones

  // Metadata
  metadata: {
    userId?: string;             // Usuario que inició
    startedAt: string;           // ISO timestamp
    updatedAt: string;
    completedAt?: string;
    assignedToGroup?: string;    // Si está en nodo Human
    assignedToUser?: string;     // Humano específico
    priority?: 'low' | 'medium' | 'high' | 'urgent';
    tags?: string[];
  };

  // Control de ejecución
  execution: {
    depth: number;               // Cantidad de nodos visitados
    startTime: string;
    lastActivityAt: string;
    timeoutAt?: string;          // Cuándo expira la instance
    retryCount?: number;         // Reintentos por errores
  };

  // Error handling
  error?: {
    code: string;
    message: string;
    nodeId: string;              // Dónde ocurrió
    timestamp: string;
    stack?: string;
  };
}

type InstanceStatus =
  | 'active'                     // Ejecutándose
  | 'waiting_user_input'         // Pausada esperando usuario
  | 'waiting_human_action'       // Asignada a grupo de trabajo
  | 'completed'                  // Finalizada exitosamente
  | 'cancelled'                  // Cancelada manualmente
  | 'error'                      // Error irrecuperable
  | 'timeout';                   // Expiró por timeout
```

---

## 📝 History Entry

Cada transición de nodo se registra:

```typescript
interface HistoryEntry {
  id: string;                    // UUID de la entrada
  timestamp: string;             // ISO timestamp
  nodeId: string;                // Nodo visitado
  action: HistoryAction;         // Qué pasó
  data?: Record<string, any>;    // Datos relevantes
  userId?: string;               // Si fue acción humana
  duration?: number;             // Tiempo en el nodo (ms)
}

type HistoryAction =
  | 'node_entered'               // Ingresó al nodo
  | 'node_exited'                // Salió del nodo
  | 'user_input_received'        // Usuario respondió
  | 'action_executed'            // Acción automática ejecutada
  | 'human_action_taken'         // Humano intervino
  | 'condition_evaluated'        // Decisión evaluada
  | 'error_occurred'             // Error en el nodo
  | 'retry_attempted';           // Reintento tras error
```

**Ejemplo**:
```json
{
  "id": "hist_001",
  "timestamp": "2025-01-15T10:00:00Z",
  "nodeId": "node_welcome",
  "action": "node_entered",
  "data": null
},
{
  "id": "hist_002",
  "timestamp": "2025-01-15T10:00:05Z",
  "nodeId": "node_welcome",
  "action": "node_exited",
  "duration": 5000
},
{
  "id": "hist_003",
  "timestamp": "2025-01-15T10:00:05Z",
  "nodeId": "node_menu",
  "action": "node_entered"
},
{
  "id": "hist_004",
  "timestamp": "2025-01-15T10:00:45Z",
  "nodeId": "node_menu",
  "action": "user_input_received",
  "data": {
    "selectedOption": "opt_order"
  }
}
```

---

## 🔄 Ciclo de Ejecución

### 1. Inicio de Instancia

```javascript
// Pseudocódigo
async function startInstance(flowId, initialContext = {}) {
  // 1. Cargar Flow
  const flow = await loadFlow(flowId);

  // 2. Validar Flow
  validateFlow(flow);

  // 3. Crear Instance
  const instance = {
    id: generateUUID(),
    flowId: flow.id,
    flowVersion: flow.version,
    status: 'active',
    currentNodeId: flow.startNodeId,
    context: initialContext,
    history: [],
    metadata: {
      startedAt: new Date().toISOString(),
      updatedAt: new Date().toISOString()
    },
    execution: {
      depth: 0,
      startTime: new Date().toISOString(),
      lastActivityAt: new Date().toISOString()
    }
  };

  // 4. Guardar Instance
  await saveInstance(instance);

  // 5. Ejecutar primer nodo
  await executeNode(instance);

  return instance;
}
```

---

### 2. Ejecución de Nodo

```javascript
async function executeNode(instance) {
  const flow = await loadFlow(instance.flowId);
  const node = flow.nodes.find(n => n.id === instance.currentNodeId);

  // Registrar entrada al nodo
  addHistoryEntry(instance, {
    action: 'node_entered',
    nodeId: node.id
  });

  // Incrementar depth
  instance.execution.depth++;

  // Validar límites
  if (instance.execution.depth > flow.config.maxDepth) {
    throw new Error('Max depth exceeded');
  }

  // Ejecutar según tipo de nodo
  switch (node.type) {
    case 'linktree':
      await handleLinktreeNode(instance, node);
      break;
    case 'form':
      await handleFormNode(instance, node);
      break;
    case 'chatbot':
      await handleChatbotNode(instance, node);
      break;
    case 'action':
      await handleActionNode(instance, node);
      break;
    case 'human':
      await handleHumanNode(instance, node);
      break;
    case 'decision':
      await handleDecisionNode(instance, node);
      break;
    case 'end':
      await handleEndNode(instance, node);
      break;
  }

  // Guardar cambios
  await saveInstance(instance);
}
```

---

### 3. Handlers por Tipo de Nodo

#### Linktree / Form / Chatbot (Interactivos)

```javascript
async function handleLinktreeNode(instance, node) {
  // Estos nodos PAUSAN la ejecución
  instance.status = 'waiting_user_input';

  // NO navegan automáticamente
  // Esperan que el usuario envíe input via API
}
```

#### Action (Automático)

```javascript
async function handleActionNode(instance, node) {
  try {
    // Obtener handler de la acción
    const handler = getActionHandler(node.config.actionType);

    // Resolver parámetros con templating
    const params = resolveTemplateParams(node.config.params, instance.context);

    // Ejecutar acción
    const result = await handler(params, instance.context);

    // Actualizar context con resultado
    instance.context[`${node.id}_result`] = result;

    // Registrar en history
    addHistoryEntry(instance, {
      action: 'action_executed',
      nodeId: node.id,
      data: { actionType: node.config.actionType, result }
    });

    // Navegar al siguiente nodo (success)
    const nextEdgeId = node.config.onSuccess;
    await navigateToNextNode(instance, nextEdgeId);

  } catch (error) {
    // Manejar error
    await handleActionError(instance, node, error);
  }
}
```

#### Human (Derivación)

```javascript
async function handleHumanNode(instance, node) {
  // Cambiar estado
  instance.status = 'waiting_human_action';

  // Asignar a grupo
  instance.metadata.assignedToGroup = node.config.assignToGroup;
  instance.metadata.priority = node.config.priority;

  // Calcular SLA
  if (node.config.sla) {
    const timeoutAt = new Date();
    timeoutAt.setSeconds(timeoutAt.getSeconds() + node.config.sla.responseTime);
    instance.execution.timeoutAt = timeoutAt.toISOString();
  }

  // Registrar
  addHistoryEntry(instance, {
    action: 'node_entered',
    nodeId: node.id,
    data: { assignedToGroup: node.config.assignToGroup }
  });

  // NO navega - espera acción humana
}
```

#### Decision (Condicional)

```javascript
async function handleDecisionNode(instance, node) {
  let targetEdgeId = node.config.defaultEdgeId;

  // Evaluar condiciones en orden
  for (const condition of node.config.conditions) {
    const result = evaluateExpression(condition.expression, instance.context);

    if (result === true) {
      targetEdgeId = condition.targetEdgeId;

      addHistoryEntry(instance, {
        action: 'condition_evaluated',
        nodeId: node.id,
        data: {
          conditionId: condition.id,
          expression: condition.expression,
          result: true
        }
      });

      break;
    }
  }

  // Navegar según condición
  await navigateToNextNode(instance, targetEdgeId);
}
```

#### End (Finalización)

```javascript
async function handleEndNode(instance, node) {
  // Ejecutar acciones finales si hay
  if (node.config.finalActions) {
    for (const action of node.config.finalActions) {
      const handler = getActionHandler(action.actionType);
      const params = resolveTemplateParams(action.params, instance.context);
      await handler(params, instance.context);
    }
  }

  // Finalizar instancia
  instance.status = node.config.status; // 'completed' | 'cancelled' | 'failed'
  instance.metadata.completedAt = new Date().toISOString();

  addHistoryEntry(instance, {
    action: 'node_entered',
    nodeId: node.id,
    data: { finalStatus: instance.status }
  });
}
```

---

### 4. Navegación entre Nodos

```javascript
async function navigateToNextNode(instance, edgeId) {
  const flow = await loadFlow(instance.flowId);
  const edge = flow.edges.find(e => e.id === edgeId);

  if (!edge) {
    throw new Error(`Edge ${edgeId} not found`);
  }

  // Evaluar condición del edge si existe
  if (edge.condition) {
    const conditionMet = evaluateExpression(
      edge.condition.expression,
      instance.context
    );

    if (!conditionMet) {
      // Condición no cumplida - buscar edge alternativo o error
      throw new Error(`Edge condition not met: ${edge.id}`);
    }
  }

  // Registrar salida del nodo actual
  addHistoryEntry(instance, {
    action: 'node_exited',
    nodeId: instance.currentNodeId
  });

  // Actualizar nodo actual
  instance.previousNodeId = instance.currentNodeId;
  instance.currentNodeId = edge.targetNodeId;
  instance.metadata.updatedAt = new Date().toISOString();
  instance.execution.lastActivityAt = new Date().toISOString();

  // Continuar ejecución en el nuevo nodo
  await executeNode(instance);
}
```

---

### 5. Recibir Input del Usuario

```javascript
// Endpoint: POST /instances/:id/input
async function receiveUserInput(instanceId, inputData) {
  const instance = await loadInstance(instanceId);

  // Validar estado
  if (instance.status !== 'waiting_user_input') {
    throw new Error('Instance is not waiting for user input');
  }

  const flow = await loadFlow(instance.flowId);
  const node = flow.nodes.find(n => n.id === instance.currentNodeId);

  // Validar input según tipo de nodo
  if (node.type === 'form') {
    validateFormInput(node.config, inputData);
  }

  // Guardar input en context
  Object.assign(instance.context, inputData);

  // Registrar
  addHistoryEntry(instance, {
    action: 'user_input_received',
    nodeId: node.id,
    data: inputData
  });

  // Determinar siguiente nodo
  let nextEdgeId;

  if (node.type === 'linktree') {
    // El input debe incluir la opción seleccionada
    const option = node.config.options.find(o => o.id === inputData.selectedOption);
    nextEdgeId = option.targetEdgeId;
  } else if (node.type === 'form' || node.type === 'chatbot') {
    // Buscar edge automático (sin condición o primer edge del nodo)
    nextEdgeId = findDefaultEdgeFromNode(flow, node.id);
  }

  // Cambiar estado y navegar
  instance.status = 'active';
  await navigateToNextNode(instance, nextEdgeId);

  return instance;
}
```

---

### 6. Intervención Humana

```javascript
// Endpoint: POST /instances/:id/human-action
async function receiveHumanAction(instanceId, actionId, userId, comment) {
  const instance = await loadInstance(instanceId);

  // Validar estado
  if (instance.status !== 'waiting_human_action') {
    throw new Error('Instance is not waiting for human action');
  }

  const flow = await loadFlow(instance.flowId);
  const node = flow.nodes.find(n => n.id === instance.currentNodeId);

  // Validar que la acción sea permitida
  const allowedAction = node.config.allowedActions.find(a => a.id === actionId);
  if (!allowedAction) {
    throw new Error(`Action ${actionId} not allowed in this node`);
  }

  // Registrar acción humana
  addHistoryEntry(instance, {
    action: 'human_action_taken',
    nodeId: node.id,
    userId,
    data: {
      actionId,
      actionLabel: allowedAction.label,
      comment
    }
  });

  // Guardar comentario en context si existe
  if (comment) {
    instance.context[`${node.id}_human_comment`] = comment;
  }

  // Limpiar asignación
  delete instance.metadata.assignedToGroup;
  delete instance.metadata.assignedToUser;

  // Navegar según la acción tomada
  instance.status = 'active';
  await navigateToNextNode(instance, allowedAction.targetEdgeId);

  return instance;
}
```

---

## 🛡️ Manejo de Errores

### Estrategias de Retry

```javascript
async function handleActionError(instance, node, error) {
  const retryPolicy = node.config.retryPolicy;

  if (!retryPolicy || instance.execution.retryCount >= retryPolicy.maxRetries) {
    // No hay retry o se agotaron los intentos

    addHistoryEntry(instance, {
      action: 'error_occurred',
      nodeId: node.id,
      data: {
        error: error.message,
        retriesExhausted: true
      }
    });

    // Navegar a edge de error si existe
    if (node.config.onError) {
      await navigateToNextNode(instance, node.config.onError);
    } else {
      // Error irrecuperable
      instance.status = 'error';
      instance.error = {
        code: 'ACTION_FAILED',
        message: error.message,
        nodeId: node.id,
        timestamp: new Date().toISOString()
      };
    }
  } else {
    // Reintentar
    instance.execution.retryCount = (instance.execution.retryCount || 0) + 1;

    addHistoryEntry(instance, {
      action: 'retry_attempted',
      nodeId: node.id,
      data: {
        attempt: instance.execution.retryCount,
        maxRetries: retryPolicy.maxRetries
      }
    });

    // Calcular delay
    const delay = calculateBackoffDelay(
      instance.execution.retryCount,
      retryPolicy
    );

    // Esperar y reintentar
    await sleep(delay);
    await executeNode(instance);
  }
}
```

---

## ⏱️ Timeouts y SLA

```javascript
// Job periódico que chequea timeouts
async function checkTimeouts() {
  const now = new Date();

  // Buscar instancias con timeout vencido
  const instances = await findInstancesWithExpiredTimeout(now);

  for (const instance of instances) {
    const flow = await loadFlow(instance.flowId);
    const node = flow.nodes.find(n => n.id === instance.currentNodeId);

    if (node.type === 'human' && node.config.sla?.escalateToGroup) {
      // Escalar a otro grupo
      instance.metadata.assignedToGroup = node.config.sla.escalateToGroup;
      instance.metadata.priority = 'urgent';

      // Resetear timeout
      const newTimeout = new Date();
      newTimeout.setSeconds(newTimeout.getSeconds() + node.config.sla.responseTime);
      instance.execution.timeoutAt = newTimeout.toISOString();

      addHistoryEntry(instance, {
        action: 'sla_escalated',
        nodeId: node.id,
        data: {
          escalatedTo: node.config.sla.escalateToGroup
        }
      });

    } else {
      // Timeout global - marcar como timeout
      instance.status = 'timeout';
      instance.metadata.completedAt = new Date().toISOString();
    }

    await saveInstance(instance);
  }
}
```

---

## 🔍 Expression Engine

Para evaluar expresiones dinámicas:

```javascript
function evaluateExpression(expression, context) {
  // Reemplazar variables del context
  // "{{context.total}} > 100" → "500 > 100"

  const resolved = expression.replace(/\{\{([^}]+)\}\}/g, (match, path) => {
    return getValueFromPath(context, path);
  });

  // Evaluar de forma segura (sin eval directo)
  // Usar librería como expr-eval, jexl, o filtrex

  return safeEvaluate(resolved);
}

function resolveTemplateParams(params, context) {
  const resolved = {};

  for (const [key, value] of Object.entries(params)) {
    if (typeof value === 'string' && value.includes('{{')) {
      resolved[key] = value.replace(/\{\{([^}]+)\}\}/g, (match, path) => {
        return getValueFromPath(context, path);
      });
    } else if (typeof value === 'object') {
      resolved[key] = resolveTemplateParams(value, context);
    } else {
      resolved[key] = value;
    }
  }

  return resolved;
}
```

---

## 📊 Diagrama de Estados

```
                  START
                    │
                    ▼
              ┌──────────┐
              │  ACTIVE  │◄─────────┐
              └─────┬────┘          │
                    │               │
        ┌───────────┼───────────┐   │
        │           │           │   │
        ▼           ▼           ▼   │
┌───────────┐ ┌──────────┐ ┌─────────────────┐
│ WAITING   │ │ WAITING  │ │    COMPLETED    │
│   USER    │ │  HUMAN   │ └─────────────────┘
│   INPUT   │ │  ACTION  │
└─────┬─────┘ └────┬─────┘
      │            │
      │ input      │ action
      │ received   │ taken
      └────────┬───┘
               │
               └──────────────────┘ (vuelve a ACTIVE)

      ┌─────────────────┐
      │     ERROR       │
      └─────────────────┘
           ▲
           │ (desde cualquier estado)

      ┌─────────────────┐
      │   CANCELLED     │
      └─────────────────┘
           ▲
           │ (acción manual)

      ┌─────────────────┐
      │    TIMEOUT      │
      └─────────────────┘
           ▲
           │ (desde WAITING_*)
```

---

## 🎯 Principios de Implementación

1. **Stateless Engine**: El motor no guarda estado en memoria. Lee instance, procesa, guarda.

2. **Atomic Updates**: Cada transición es una transacción atómica.

3. **Idempotencia**: Ejecutar el mismo nodo dos veces debe ser seguro (o detectado).

4. **Auditabilidad**: Todo se registra en history.

5. **Resiliencia**: Errores no deben dejar instancias en estado inconsistente.

6. **Performance**: Ejecutar nodos automáticos (Action, Decision) sin pausas innecesarias.

---

**Última actualización**: 2025-12-27
**Propósito**: Guiar implementación del motor de ejecución de FlowEngine

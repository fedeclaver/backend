# services/ - Servicios y Lógica de Negocio

Esta carpeta contiene toda la lógica core de FlowEngine.

## 🎯 Responsabilidad

Los servicios contienen:
- Lógica de negocio
- Orchestración de operaciones
- Validaciones complejas
- Interacción con storage

## 📁 Archivos a Crear

```
/services
 ├── execution-engine.js        # CORE: Motor de ejecución
 ├── flow.service.js            # CRUD y validación de flows
 ├── instance.service.js        # Gestión de instancias
 ├── expression.service.js      # Evaluación de expresiones
 ├── validation.service.js      # Validación de flows
 ├── node-handlers/             # Handlers por tipo de nodo
 │   ├── linktree.handler.js
 │   ├── form.handler.js
 │   ├── chatbot.handler.js
 │   ├── action.handler.js
 │   ├── human.handler.js
 │   ├── decision.handler.js
 │   └── end.handler.js
 └── storage/                   # Capa de persistencia
     ├── storage.interface.js   # Interface abstracta
     ├── json-storage.js        # Implementación JSON
     └── db-storage.js          # Implementación DB (futuro)
```

---

## 🔧 execution-engine.js

Este es el archivo más importante del sistema.

### Responsabilidades

- Iniciar instancias de flows
- Navegar el grafo de nodos
- Ejecutar handlers de nodos
- Gestionar transiciones
- Registrar history
- Manejar errores y retries

### Funciones Principales

```javascript
/**
 * Inicia una nueva instancia de un flow
 * @param {string} flowId - ID del flow
 * @param {object} initialContext - Contexto inicial
 * @returns {Promise<Instance>}
 */
async function startInstance(flowId, initialContext = {})

/**
 * Ejecuta un nodo de la instancia
 * @param {Instance} instance
 * @returns {Promise<Instance>}
 */
async function executeNode(instance)

/**
 * Navega al siguiente nodo
 * @param {Instance} instance
 * @param {string} edgeId
 * @returns {Promise<Instance>}
 */
async function navigateToNextNode(instance, edgeId)

/**
 * Procesa input del usuario
 * @param {string} instanceId
 * @param {object} inputData
 * @returns {Promise<Instance>}
 */
async function receiveUserInput(instanceId, inputData)

/**
 * Procesa acción humana
 * @param {string} instanceId
 * @param {string} actionId
 * @param {string} userId
 * @param {string} comment
 * @returns {Promise<Instance>}
 */
async function receiveHumanAction(instanceId, actionId, userId, comment)

/**
 * Cancela una instancia
 * @param {string} instanceId
 * @param {string} reason
 * @returns {Promise<Instance>}
 */
async function cancelInstance(instanceId, reason)
```

### Pseudocódigo del Motor

```javascript
async function executeNode(instance) {
  // 1. Cargar flow
  const flow = await storage.getFlow(instance.flowId);

  // 2. Obtener nodo actual
  const node = flow.nodes.find(n => n.id === instance.currentNodeId);

  // 3. Registrar entrada al nodo
  addHistoryEntry(instance, {
    action: 'node_entered',
    nodeId: node.id
  });

  // 4. Incrementar depth
  instance.execution.depth++;

  // 5. Validar límites
  if (instance.execution.depth > flow.config.maxDepth) {
    throw new Error('Max depth exceeded');
  }

  // 6. Obtener handler del nodo
  const handler = getNodeHandler(node.type);

  // 7. Ejecutar handler
  await handler.handle(instance, node);

  // 8. Guardar cambios
  await storage.saveInstance(instance);

  return instance;
}
```

---

## 🔀 node-handlers/

Cada tipo de nodo tiene su handler.

### Interface de Handler

```javascript
// Base handler interface
class NodeHandler {
  /**
   * Maneja la ejecución del nodo
   * @param {Instance} instance
   * @param {Node} node
   * @returns {Promise<void>}
   */
  async handle(instance, node) {
    throw new Error('Not implemented');
  }
}
```

### Ejemplo: linktree.handler.js

```javascript
class LinktreeHandler extends NodeHandler {
  async handle(instance, node) {
    // Los nodos interactivos pausan la ejecución
    instance.status = 'waiting_user_input';

    // NO navegan automáticamente
    // Esperan receiveUserInput()
  }
}
```

### Ejemplo: action.handler.js

```javascript
class ActionHandler extends NodeHandler {
  async handle(instance, node) {
    try {
      // Obtener action handler
      const actionHandler = getActionHandler(node.config.actionType);

      // Resolver parámetros (templating)
      const params = resolveTemplateParams(
        node.config.params,
        instance.context
      );

      // Ejecutar acción
      const result = await actionHandler(params, instance.context);

      // Guardar resultado en context
      instance.context[`${node.id}_result`] = result;

      // Registrar
      addHistoryEntry(instance, {
        action: 'action_executed',
        nodeId: node.id,
        data: { actionType: node.config.actionType }
      });

      // Navegar (success)
      await navigateToNextNode(instance, node.config.onSuccess);

    } catch (error) {
      await handleActionError(instance, node, error);
    }
  }
}
```

---

## 💾 storage/

Capa de persistencia abstracta.

### storage.interface.js

```javascript
/**
 * Interface abstracta de storage
 * Permite cambiar implementación sin tocar el core
 */
class StorageInterface {
  // Flows
  async getFlow(flowId) {}
  async listFlows(filters) {}
  async saveFlow(flow) {}
  async deleteFlow(flowId) {}

  // Instances
  async getInstance(instanceId) {}
  async listInstances(filters) {}
  async saveInstance(instance) {}
  async deleteInstance(instanceId) {}

  // Groups
  async getGroup(groupId) {}
  async listGroups() {}
  async saveGroup(group) {}
}
```

### json-storage.js

```javascript
/**
 * Implementación de storage en JSON
 * Para MVP / desarrollo
 */
class JSONStorage extends StorageInterface {
  constructor(dataDir = './data') {
    this.dataDir = dataDir;
    this.flowsFile = path.join(dataDir, 'flows.json');
    this.instancesFile = path.join(dataDir, 'instances.json');
  }

  async getFlow(flowId) {
    const flows = await this._readFlows();
    return flows.find(f => f.id === flowId);
  }

  async saveFlow(flow) {
    const flows = await this._readFlows();
    const index = flows.findIndex(f => f.id === flow.id);

    if (index >= 0) {
      flows[index] = flow;
    } else {
      flows.push(flow);
    }

    await this._writeFlows(flows);
  }

  async _readFlows() {
    // Leer archivo JSON
    const data = await fs.readFile(this.flowsFile, 'utf8');
    return JSON.parse(data);
  }

  async _writeFlows(flows) {
    // Escribir archivo JSON
    await fs.writeFile(
      this.flowsFile,
      JSON.stringify(flows, null, 2)
    );
  }
}
```

---

## 🧮 expression.service.js

Servicio para evaluar expresiones dinámicas.

```javascript
/**
 * Evalúa una expresión con el context
 * @param {string} expression - "{{context.total}} > 100"
 * @param {object} context - Datos de la instancia
 * @returns {boolean|any}
 */
function evaluateExpression(expression, context) {
  // 1. Reemplazar variables
  const resolved = expression.replace(/\{\{([^}]+)\}\}/g, (match, path) => {
    return getValueFromPath(context, path);
  });

  // 2. Evaluar de forma segura
  // USAR LIBRERÍA: expr-eval, jexl, filtrex
  // NUNCA usar eval() directo

  return safeEvaluate(resolved);
}

/**
 * Resuelve template params reemplazando variables
 * @param {object} params
 * @param {object} context
 * @returns {object}
 */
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

## ✅ validation.service.js

Servicio para validar integridad de flows.

```javascript
/**
 * Valida la estructura completa de un flow
 * @param {Flow} flow
 * @returns {object} { valid: boolean, errors: [] }
 */
function validateFlow(flow) {
  const errors = [];

  // Validar que startNodeId existe
  if (!flow.nodes.find(n => n.id === flow.startNodeId)) {
    errors.push({
      type: 'missing_start_node',
      message: `Start node '${flow.startNodeId}' not found`
    });
  }

  // Validar edges
  for (const edge of flow.edges) {
    const sourceExists = flow.nodes.find(n => n.id === edge.sourceNodeId);
    const targetExists = flow.nodes.find(n => n.id === edge.targetNodeId);

    if (!sourceExists) {
      errors.push({
        type: 'missing_edge_source',
        edgeId: edge.id,
        message: `Source node '${edge.sourceNodeId}' not found`
      });
    }

    if (!targetExists) {
      errors.push({
        type: 'missing_edge_target',
        edgeId: edge.id,
        message: `Target node '${edge.targetNodeId}' not found`
      });
    }
  }

  // Validar que hay al menos un End node
  const hasEndNode = flow.nodes.some(n => n.type === 'end');
  if (!hasEndNode) {
    errors.push({
      type: 'no_end_node',
      message: 'Flow must have at least one end node'
    });
  }

  // Detectar ciclos (si allowCycles: false)
  if (!flow.config?.allowCycles) {
    const cycles = detectCycles(flow);
    if (cycles.length > 0) {
      errors.push({
        type: 'circular_dependency',
        cycles,
        message: 'Circular dependencies detected'
      });
    }
  }

  return {
    valid: errors.length === 0,
    errors
  };
}
```

---

## 🔗 Referencias

- `/docs/execution-model.md` - Modelo de ejecución completo
- `/docs/flow-model.md` - Estructura de datos

---

**Última actualización**: 2025-12-27

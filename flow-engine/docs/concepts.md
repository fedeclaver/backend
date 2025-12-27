# Conceptos Fundamentales de FlowEngine

Este documento define en detalle los conceptos clave del sistema. Lee esto antes de implementar cualquier código.

---

## 📐 Flow (Flujo)

### Definición
Un **Flow** es la plantilla o blueprint que define un proceso completo. Es un grafo dirigido compuesto por nodos (cards) conectados por aristas (edges).

### Características
- **Inmutable**: Una vez que hay instancias ejecutándose, el flow no debe modificarse (se debe versionar)
- **Reutilizable**: Múltiples instancias pueden ejecutarse del mismo flow simultáneamente
- **Validable**: Debe validarse su integridad antes de permitir ejecución
- **Versionable**: Cambios al flow crean nuevas versiones

### Estructura Básica
```json
{
  "id": "flow_001",
  "name": "Pedido de Pizza",
  "version": "1.0.0",
  "startNodeId": "node_welcome",
  "nodes": [...],
  "edges": [...],
  "metadata": {
    "author": "admin",
    "createdAt": "2025-01-15T10:00:00Z",
    "description": "Flujo completo para pedidos de pizza"
  }
}
```

### Validaciones Requeridas
- ✅ Debe tener al menos un nodo de tipo "start" o un `startNodeId` definido
- ✅ Todos los edges deben apuntar a nodos existentes
- ✅ No debe haber nodos huérfanos (sin entrada ni salida, excepto start/end)
- ✅ Debe tener al menos un camino hacia un nodo "end"
- ✅ Detectar ciclos infinitos potenciales

---

## 🎯 Node (Nodo / Card)

### Definición
Un **Node** representa un paso o acción en el flujo. Es la unidad mínima de lógica ejecutable.

### Tipos de Nodos

#### 1. **Linktree**
Muestra una lista de opciones (botones/enlaces) al usuario.

```json
{
  "id": "node_menu",
  "type": "linktree",
  "config": {
    "title": "¿Qué deseas hacer?",
    "description": "Selecciona una opción",
    "options": [
      {
        "id": "opt_order",
        "label": "Hacer un pedido",
        "icon": "🍕",
        "targetEdgeId": "edge_to_order"
      },
      {
        "id": "opt_track",
        "label": "Rastrear mi pedido",
        "icon": "📦",
        "targetEdgeId": "edge_to_tracking"
      }
    ]
  }
}
```

**Comportamiento**:
- Pausa la ejecución del flujo
- Espera input del usuario (selección de opción)
- Navega según el `targetEdgeId` de la opción seleccionada

---

#### 2. **Form**
Muestra un formulario con campos a completar.

```json
{
  "id": "node_address_form",
  "type": "form",
  "config": {
    "title": "Datos de entrega",
    "fields": [
      {
        "id": "field_address",
        "label": "Dirección",
        "type": "text",
        "required": true,
        "validation": {
          "minLength": 10,
          "pattern": "^[a-zA-Z0-9\\s,.-]+$"
        }
      },
      {
        "id": "field_phone",
        "label": "Teléfono",
        "type": "phone",
        "required": true,
        "validation": {
          "pattern": "^\\+?[0-9]{10,15}$"
        }
      },
      {
        "id": "field_notes",
        "label": "Notas adicionales",
        "type": "textarea",
        "required": false
      }
    ],
    "submitLabel": "Continuar"
  }
}
```

**Comportamiento**:
- Pausa la ejecución
- Valida inputs según reglas definidas
- Guarda respuestas en el `context` de la instancia
- Continúa al siguiente nodo tras submit exitoso

---

#### 3. **Chatbot**
Pregunta conversacional con opciones de respuesta.

```json
{
  "id": "node_ask_size",
  "type": "chatbot",
  "config": {
    "message": "¿Qué tamaño de pizza deseas?",
    "responseType": "single_choice",
    "options": [
      { "id": "small", "label": "Pequeña", "value": "small" },
      { "id": "medium", "label": "Mediana", "value": "medium" },
      { "id": "large", "label": "Grande", "value": "large" }
    ],
    "allowCustomInput": false
  }
}
```

**Comportamiento**:
- Similar a Linktree pero con estilo conversacional
- Puede permitir input libre con `allowCustomInput: true`
- Guarda respuesta en context

---

#### 4. **Action**
Ejecuta una acción automática sin intervención del usuario.

```json
{
  "id": "node_create_order",
  "type": "action",
  "config": {
    "actionType": "create_order",
    "params": {
      "product": "{{context.selectedProduct}}",
      "quantity": "{{context.quantity}}",
      "address": "{{context.address}}"
    },
    "onSuccess": "edge_to_confirmation",
    "onError": "edge_to_error_handler"
  }
}
```

**Comportamiento**:
- Se ejecuta automáticamente al llegar al nodo
- NO pausa la ejecución (a menos que falle)
- Puede modificar el context
- Navega según resultado (success/error)

**Acciones Comunes**:
- `send_email`: Enviar email
- `send_sms`: Enviar SMS
- `create_record`: Crear registro en DB
- `call_api`: Llamar API externa
- `calculate`: Realizar cálculos
- `assign_to_group`: Asignar a grupo de trabajo

---

#### 5. **Human**
Derivación a un humano o grupo de trabajo.

```json
{
  "id": "node_agent_review",
  "type": "human",
  "config": {
    "assignToGroup": "support_agents",
    "priority": "high",
    "message": "Un ticket requiere revisión manual",
    "sla": {
      "responseTime": 3600,
      "unit": "seconds"
    },
    "allowedActions": [
      { "id": "approve", "label": "Aprobar", "nextEdge": "edge_approved" },
      { "id": "reject", "label": "Rechazar", "nextEdge": "edge_rejected" },
      { "id": "request_info", "label": "Pedir más info", "nextEdge": "edge_more_info" }
    ]
  }
}
```

**Comportamiento**:
- Pausa la instancia indefinidamente
- Asigna la instancia a un grupo de trabajo
- Espera acción humana
- Resume el flujo según la acción tomada

---

#### 6. **Decision**
Bifurcación lógica basada en condiciones.

```json
{
  "id": "node_check_amount",
  "type": "decision",
  "config": {
    "conditions": [
      {
        "expression": "{{context.total}} > 100",
        "targetEdge": "edge_high_value"
      },
      {
        "expression": "{{context.total}} >= 50 && {{context.total}} <= 100",
        "targetEdge": "edge_medium_value"
      }
    ],
    "defaultEdge": "edge_low_value"
  }
}
```

**Comportamiento**:
- Evalúa condiciones en orden
- Navega según la primera condición que sea verdadera
- Si ninguna es verdadera, usa `defaultEdge`
- NO pausa la ejecución

---

#### 7. **End**
Nodo terminal del flujo.

```json
{
  "id": "node_end_success",
  "type": "end",
  "config": {
    "status": "completed",
    "message": "¡Pedido confirmado! Recibirás un email de confirmación.",
    "finalActions": [
      {
        "actionType": "send_email",
        "params": { "template": "order_confirmation" }
      }
    ]
  }
}
```

**Comportamiento**:
- Marca la instancia como finalizada
- Ejecuta acciones finales opcionales
- Libera recursos

---

## 🔗 Edge (Arista)

### Definición
Una **Edge** es la conexión entre dos nodos. Define la navegación del flujo.

### Estructura
```json
{
  "id": "edge_001",
  "sourceNodeId": "node_menu",
  "targetNodeId": "node_order_form",
  "label": "Opción: Hacer pedido",
  "condition": null
}
```

### Edges Condicionales
```json
{
  "id": "edge_discount",
  "sourceNodeId": "node_calculate_total",
  "targetNodeId": "node_apply_discount",
  "condition": {
    "expression": "{{context.total}} > 100",
    "operator": "greaterThan",
    "value": 100
  }
}
```

---

## 🎬 Instance (Instancia)

### Definición
Una **Instance** es una ejecución concreta de un Flow. Cada vez que se inicia un flujo, se crea una nueva instancia.

### Estructura
```json
{
  "id": "instance_12345",
  "flowId": "flow_001",
  "flowVersion": "1.0.0",
  "status": "active",
  "currentNodeId": "node_address_form",
  "context": {
    "selectedProduct": "Margherita",
    "size": "large",
    "quantity": 2
  },
  "history": [
    {
      "nodeId": "node_welcome",
      "timestamp": "2025-01-15T10:00:00Z",
      "action": "entered"
    },
    {
      "nodeId": "node_menu",
      "timestamp": "2025-01-15T10:00:05Z",
      "action": "entered"
    },
    {
      "nodeId": "node_menu",
      "timestamp": "2025-01-15T10:00:15Z",
      "action": "user_selected",
      "data": { "option": "opt_order" }
    }
  ],
  "metadata": {
    "userId": "user_789",
    "startedAt": "2025-01-15T10:00:00Z",
    "updatedAt": "2025-01-15T10:00:15Z"
  }
}
```

### Estados de Instancia

- **`active`**: Ejecutándose normalmente
- **`waiting_user_input`**: Pausada esperando respuesta del usuario (Form, Chatbot)
- **`waiting_human_action`**: Asignada a grupo de trabajo, esperando intervención humana
- **`completed`**: Finalizada exitosamente
- **`cancelled`**: Cancelada manualmente
- **`error`**: Error en ejecución que no pudo recuperarse

### Context (Contexto)

El **context** es el estado acumulado de la instancia. Contiene:
- Respuestas de formularios
- Resultados de acciones
- Variables calculadas
- Cualquier dato que el flujo necesite guardar

**Importante**: El context es mutable y crece durante la ejecución.

### History (Historial)

El **history** registra cada transición de nodo. Útil para:
- Debugging
- Auditoría
- Analytics
- Reproducir ejecuciones

---

## ⚙️ Action (Acción)

### Definición
Una **Action** es una operación ejecutable que puede ocurrir en un nodo de tipo `action` o como parte de otros nodos.

### Tipos de Acciones

#### **Acciones Automáticas**
Se ejecutan sin intervención:
- `send_email`
- `send_sms`
- `call_webhook`
- `create_database_record`
- `update_database_record`
- `calculate`
- `log`

#### **Acciones Manuales**
Requieren intervención humana:
- `approve`
- `reject`
- `assign`
- `comment`

### Estructura de una Acción
```json
{
  "actionType": "send_email",
  "params": {
    "to": "{{context.userEmail}}",
    "subject": "Confirmación de pedido",
    "template": "order_confirmation",
    "data": {
      "orderNumber": "{{context.orderId}}",
      "total": "{{context.total}}"
    }
  },
  "retryPolicy": {
    "maxRetries": 3,
    "backoff": "exponential"
  }
}
```

### Implementación de Acciones

Cada acción es un **handler** independiente:

```javascript
// Ejemplo conceptual (NO implementar aún)
const actionHandlers = {
  send_email: async (params, context) => {
    // Lógica para enviar email
    await emailService.send(params);
    return { success: true };
  },

  create_order: async (params, context) => {
    // Lógica para crear orden
    const order = await db.orders.create(params);
    return { success: true, orderId: order.id };
  }
};
```

---

## 👥 Group (Grupo de Trabajo)

### Definición
Un **Group** es un conjunto de usuarios que pueden intervenir en instancias pausadas en nodos de tipo `human`.

### Estructura
```json
{
  "id": "group_support",
  "name": "Equipo de Soporte",
  "members": [
    { "userId": "user_001", "role": "agent" },
    { "userId": "user_002", "role": "agent" },
    { "userId": "user_003", "role": "supervisor" }
  ],
  "assignmentStrategy": "round_robin",
  "metadata": {
    "department": "customer_support",
    "timezone": "America/Buenos_Aires"
  }
}
```

### Estrategias de Asignación

- **`round_robin`**: Asignar en rotación
- **`load_balanced`**: Asignar al menos ocupado
- **`manual`**: Asignación manual por supervisor
- **`skill_based`**: Según habilidades/categorías

---

## 🔄 Lifecycle (Ciclo de Vida)

### Creación de Instancia
```
Usuario/Sistema → POST /instances { flowId }
                → Engine crea instance
                → Inicia en startNodeId
                → Devuelve instanceId
```

### Navegación del Flujo
```
Engine → Lee currentNodeId
       → Ejecuta lógica del nodo
       → Actualiza context (si aplica)
       → Determina siguiente nodo (via edge)
       → Actualiza currentNodeId
       → Registra en history
       → Guarda instance
       → Si es nodo terminal → Finaliza
       → Si requiere input → Pausa
       → Si es automático → Continúa
```

### Input del Usuario
```
Usuario → POST /instances/{id}/input { data }
        → Engine valida input
        → Actualiza context
        → Resume navegación
```

### Intervención Humana
```
Instancia pausada en nodo Human
       → Asignada a grupo
       → Humano ve instancia pendiente
       → Humano ejecuta acción permitida
       → Engine registra acción
       → Resume flujo según acción tomada
```

---

## 🧮 Expression Engine (Motor de Expresiones)

Para evaluar condiciones y variables dinámicas, el sistema usa un **expression engine**.

### Sintaxis
```javascript
// Variables de context
"{{context.total}}"
"{{context.user.email}}"

// Operaciones
"{{context.price * context.quantity}}"

// Condiciones
"{{context.total}} > 100"
"{{context.status}} === 'approved'"
"{{context.items.length}} >= 3"
```

### Funciones Permitidas
```javascript
// Matemáticas
"{{round(context.total, 2)}}"
"{{max(context.price1, context.price2)}}"

// Strings
"{{uppercase(context.name)}}"
"{{concat(context.firstName, ' ', context.lastName)}}"

// Fechas
"{{now()}}"
"{{addDays(context.orderDate, 7)}}"
```

---

## 🔐 Seguridad y Validación

### Validación de Flujos
Antes de ejecutar, validar:
- ✅ Integridad referencial (edges apuntan a nodos existentes)
- ✅ No hay nodos sin salida (excepto End)
- ✅ Hay al menos un camino a End
- ✅ Expresiones son válidas
- ✅ Acciones existen y tienen params requeridos

### Validación de Inputs
- ✅ Sanitizar todos los inputs de usuario
- ✅ Validar tipos de datos
- ✅ Validar rangos y formatos
- ✅ Prevenir inyección de código en expresiones

### Límites de Ejecución
- ✅ Max depth: Límite de nodos visitados (prevenir loops)
- ✅ Timeout: Límite de tiempo de ejecución
- ✅ Max context size: Límite de tamaño del context

---

## 📊 Observabilidad

### Logging
Cada transición debe loguearse:
```json
{
  "timestamp": "2025-01-15T10:00:15Z",
  "instanceId": "instance_12345",
  "event": "node_transition",
  "fromNode": "node_menu",
  "toNode": "node_order_form",
  "trigger": "user_input",
  "data": { "selectedOption": "opt_order" }
}
```

### Métricas
- Tiempo promedio de ejecución por flujo
- Tasa de completación
- Nodos con más abandono
- Errores por tipo de acción

---

**Última actualización**: 2025-12-27
**Propósito**: Definir conceptos fundamentales para guiar implementación

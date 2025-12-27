# API Routes - FlowEngine

Este documento define todas las rutas REST de la API de FlowEngine.

---

## 📋 Convenciones

- **Base URL**: `/api/v1`
- **Formato**: JSON
- **Autenticación**: Bearer token (JWT)
- **Versionado**: En la URL (`/v1`)

---

## 🔀 Grupos de Endpoints

### 1. Flows (Gestión de Flujos)
### 2. Instances (Ejecución de Flujos)
### 3. Actions (Gestión de Acciones)
### 4. Groups (Grupos de Trabajo)
### 5. Admin (Administración)

---

## 1. 🔀 FLOWS

### GET /flows
Listar todos los flows disponibles

**Autenticación**: Requerida
**Permisos**: `flows:read`

**Query params**:
- `page` (number): Página (default: 1)
- `limit` (number): Items por página (default: 20)
- `category` (string): Filtrar por categoría
- `status` (string): `active` | `draft` | `archived`

---

### GET /flows/:flowId
Obtener un flow específico

**Autenticación**: Requerida
**Permisos**: `flows:read`

**Path params**:
- `flowId` (string): ID del flow

---

### POST /flows
Crear un nuevo flow

**Autenticación**: Requerida
**Permisos**: `flows:create`

**Body**: Flow object (ver /api/contracts.md)

---

### PUT /flows/:flowId
Actualizar un flow existente

**Autenticación**: Requerida
**Permisos**: `flows:update`

**Path params**:
- `flowId` (string): ID del flow

**Body**: Flow object parcial o completo

**Nota**: Si hay instancias activas, se crea nueva versión

---

### DELETE /flows/:flowId
Eliminar un flow (soft delete)

**Autenticación**: Requerida
**Permisos**: `flows:delete`

**Path params**:
- `flowId` (string): ID del flow

**Nota**: Solo se puede eliminar si no hay instancias activas

---

### POST /flows/:flowId/validate
Validar la integridad de un flow

**Autenticación**: Requerida
**Permisos**: `flows:read`

**Path params**:
- `flowId` (string): ID del flow

**Response**: Lista de errores de validación (si los hay)

---

### POST /flows/:flowId/duplicate
Duplicar un flow existente

**Autenticación**: Requerida
**Permisos**: `flows:create`

**Path params**:
- `flowId` (string): ID del flow a duplicar

**Body**:
```json
{
  "newName": "string",
  "newId": "string (opcional)"
}
```

---

## 2. 🎬 INSTANCES

### GET /instances
Listar instancias (con filtros)

**Autenticación**: Requerida
**Permisos**: `instances:read`

**Query params**:
- `flowId` (string): Filtrar por flow
- `status` (string): Filtrar por estado
- `userId` (string): Filtrar por usuario
- `assignedToGroup` (string): Filtrar por grupo asignado
- `page` (number): Página
- `limit` (number): Items por página
- `sortBy` (string): Campo de ordenamiento
- `sortOrder` (string): `asc` | `desc`

---

### GET /instances/:instanceId
Obtener una instancia específica

**Autenticación**: Requerida
**Permisos**: `instances:read` o ser owner de la instancia

**Path params**:
- `instanceId` (string): ID de la instancia

---

### POST /instances
Crear nueva instancia (iniciar flujo)

**Autenticación**: Requerida
**Permisos**: `instances:create`

**Body**:
```json
{
  "flowId": "string",
  "initialContext": {
    "key": "value"
  },
  "metadata": {
    "userId": "string (opcional)",
    "tags": ["string"]
  }
}
```

---

### POST /instances/:instanceId/input
Enviar input del usuario a instancia pausada

**Autenticación**: Requerida
**Permisos**: `instances:update` o ser owner

**Path params**:
- `instanceId` (string): ID de la instancia

**Body**:
```json
{
  "data": {
    "field_name": "value",
    "selectedOption": "opt_id"
  }
}
```

**Validaciones**:
- La instancia debe estar en estado `waiting_user_input`
- El input debe cumplir las validaciones del nodo actual

---

### POST /instances/:instanceId/human-action
Ejecutar acción humana en instancia asignada

**Autenticación**: Requerida
**Permisos**: `instances:human_action` y pertenecer al grupo asignado

**Path params**:
- `instanceId` (string): ID de la instancia

**Body**:
```json
{
  "actionId": "string",
  "comment": "string (opcional)",
  "userId": "string"
}
```

**Validaciones**:
- La instancia debe estar en estado `waiting_human_action`
- El usuario debe pertenecer al grupo asignado
- La acción debe estar en la lista de `allowedActions` del nodo

---

### POST /instances/:instanceId/cancel
Cancelar una instancia en ejecución

**Autenticación**: Requerida
**Permisos**: `instances:cancel` o ser owner

**Path params**:
- `instanceId` (string): ID de la instancia

**Body**:
```json
{
  "reason": "string"
}
```

---

### GET /instances/:instanceId/history
Obtener historial completo de una instancia

**Autenticación**: Requerida
**Permisos**: `instances:read` o ser owner

**Path params**:
- `instanceId` (string): ID de la instancia

**Query params**:
- `limit` (number): Límite de entradas (default: 100)
- `offset` (number): Offset para paginación

---

### GET /instances/:instanceId/context
Obtener contexto actual de una instancia

**Autenticación**: Requerida
**Permisos**: `instances:read` o ser owner

**Path params**:
- `instanceId` (string): ID de la instancia

---

### PUT /instances/:instanceId/context
Modificar contexto de una instancia (admin)

**Autenticación**: Requerida
**Permisos**: `instances:admin`

**Path params**:
- `instanceId` (string): ID de la instancia

**Body**:
```json
{
  "context": {
    "key": "new_value"
  },
  "merge": true
}
```

**Nota**: Operación peligrosa, solo para debugging

---

### POST /instances/:instanceId/resume
Reanudar instancia en error o pausada

**Autenticación**: Requerida
**Permisos**: `instances:admin`

**Path params**:
- `instanceId` (string): ID de la instancia

---

## 3. ⚙️ ACTIONS

### GET /actions
Listar handlers de acciones disponibles

**Autenticación**: Requerida
**Permisos**: `actions:read`

**Response**: Lista de action types registrados con sus schemas

---

### GET /actions/:actionType
Obtener schema de un action type

**Autenticación**: Requerida
**Permisos**: `actions:read`

**Path params**:
- `actionType` (string): Tipo de acción

---

### POST /actions/:actionType/test
Probar ejecución de una acción (sandbox)

**Autenticación**: Requerida
**Permisos**: `actions:test`

**Path params**:
- `actionType` (string): Tipo de acción

**Body**:
```json
{
  "params": {
    "key": "value"
  },
  "context": {
    "key": "value"
  }
}
```

**Nota**: Se ejecuta en modo sandbox sin efectos reales

---

## 4. 👥 GROUPS

### GET /groups
Listar grupos de trabajo

**Autenticación**: Requerida
**Permisos**: `groups:read`

---

### GET /groups/:groupId
Obtener grupo específico

**Autenticación**: Requerida
**Permisos**: `groups:read`

**Path params**:
- `groupId` (string): ID del grupo

---

### POST /groups
Crear grupo de trabajo

**Autenticación**: Requerida
**Permisos**: `groups:create`

**Body**:
```json
{
  "id": "string",
  "name": "string",
  "members": [
    {
      "userId": "string",
      "role": "agent | supervisor"
    }
  ],
  "assignmentStrategy": "round_robin | load_balanced | manual",
  "metadata": {}
}
```

---

### PUT /groups/:groupId
Actualizar grupo de trabajo

**Autenticación**: Requerida
**Permisos**: `groups:update`

---

### DELETE /groups/:groupId
Eliminar grupo de trabajo

**Autenticación**: Requerida
**Permisos**: `groups:delete`

---

### GET /groups/:groupId/instances
Obtener instancias asignadas a un grupo

**Autenticación**: Requerida
**Permisos**: `groups:read` y pertenecer al grupo

**Path params**:
- `groupId` (string): ID del grupo

**Query params**:
- `status` (string): Filtrar por estado
- `priority` (string): Filtrar por prioridad

---

## 5. 🔧 ADMIN

### GET /admin/stats
Obtener estadísticas generales del sistema

**Autenticación**: Requerida
**Permisos**: `admin:read`

**Response**:
```json
{
  "totalFlows": 0,
  "totalInstances": 0,
  "activeInstances": 0,
  "completedInstances": 0,
  "errorInstances": 0,
  "instancesByStatus": {},
  "instancesByFlow": {}
}
```

---

### GET /admin/instances/stuck
Listar instancias "trabadas" (posibles bugs)

**Autenticación**: Requerida
**Permisos**: `admin:read`

**Query params**:
- `threshold` (number): Minutos sin actividad (default: 60)

---

### POST /admin/instances/:instanceId/force-transition
Forzar transición de nodo (debugging)

**Autenticación**: Requerida
**Permisos**: `admin:debug`

**Path params**:
- `instanceId` (string): ID de la instancia

**Body**:
```json
{
  "targetNodeId": "string",
  "reason": "string"
}
```

**PELIGRO**: Puede dejar instancia en estado inconsistente

---

### GET /admin/logs
Obtener logs del sistema

**Autenticación**: Requerida
**Permisos**: `admin:logs`

**Query params**:
- `level` (string): `error | warn | info | debug`
- `instanceId` (string): Filtrar por instancia
- `from` (timestamp): Desde
- `to` (timestamp): Hasta
- `limit` (number): Límite

---

## 🔐 Autenticación

### POST /auth/login
Login de usuario

**Autenticación**: No requerida

**Body**:
```json
{
  "email": "string",
  "password": "string"
}
```

**Response**:
```json
{
  "token": "string (JWT)",
  "user": {
    "id": "string",
    "email": "string",
    "roles": ["string"]
  }
}
```

---

### POST /auth/refresh
Refrescar token

**Autenticación**: Token expirado aceptado

**Body**:
```json
{
  "refreshToken": "string"
}
```

---

### POST /auth/logout
Logout

**Autenticación**: Requerida

---

## 📊 Webhooks (Opcional)

### POST /webhooks
Registrar webhook

**Autenticación**: Requerida
**Permisos**: `webhooks:create`

**Body**:
```json
{
  "url": "string",
  "events": ["instance.completed", "instance.error"],
  "secret": "string"
}
```

---

### GET /webhooks
Listar webhooks registrados

**Autenticación**: Requerida
**Permisos**: `webhooks:read`

---

### DELETE /webhooks/:webhookId
Eliminar webhook

**Autenticación**: Requerida
**Permisos**: `webhooks:delete`

---

## 🔔 Eventos de Webhook

Eventos disponibles:
- `instance.created`
- `instance.completed`
- `instance.cancelled`
- `instance.error`
- `instance.waiting_user_input`
- `instance.waiting_human_action`
- `instance.human_action_taken`
- `instance.sla_breached`

---

## 📝 Notas de Implementación

1. **Rate Limiting**: Aplicar rate limiting por usuario/IP
2. **CORS**: Configurar CORS según necesidad
3. **Validación**: Validar todos los inputs con schemas
4. **Errores**: Usar códigos HTTP estándar y mensajes claros
5. **Logs**: Loguear todas las operaciones críticas
6. **Auditoría**: Registrar quién hace qué y cuándo

---

**Última actualización**: 2025-12-27
**Propósito**: Definir rutas REST de FlowEngine

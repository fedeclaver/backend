# API Contracts - FlowEngine

Este documento define los contratos (request/response) de cada endpoint de la API.

---

## 📋 Estructura General de Respuestas

### Success Response

```json
{
  "success": true,
  "data": { },
  "meta": {
    "timestamp": "2025-01-15T10:00:00Z",
    "version": "1.0.0"
  }
}
```

### Error Response

```json
{
  "success": false,
  "error": {
    "code": "ERROR_CODE",
    "message": "Human-readable error message",
    "details": { }
  },
  "meta": {
    "timestamp": "2025-01-15T10:00:00Z",
    "version": "1.0.0"
  }
}
```

### Códigos de Error Comunes

| Código | HTTP | Descripción |
|--------|------|-------------|
| `VALIDATION_ERROR` | 400 | Input inválido |
| `UNAUTHORIZED` | 401 | No autenticado |
| `FORBIDDEN` | 403 | Sin permisos |
| `NOT_FOUND` | 404 | Recurso no encontrado |
| `CONFLICT` | 409 | Conflicto (ej: flow ya existe) |
| `INTERNAL_ERROR` | 500 | Error del servidor |
| `FLOW_INVALID` | 400 | Flow no pasa validación |
| `INSTANCE_NOT_READY` | 400 | Instance en estado incorrecto |
| `ACTION_NOT_ALLOWED` | 403 | Acción no permitida en nodo |

---

## 1. FLOWS

### POST /flows

**Request**:
```json
{
  "id": "flow_pizza_order",
  "name": "Pedido de Pizza",
  "version": "1.0.0",
  "description": "Flujo completo de pedido de pizzas",
  "startNodeId": "node_welcome",
  "nodes": [
    {
      "id": "node_welcome",
      "type": "linktree",
      "name": "Bienvenida",
      "config": {
        "title": "¡Bienvenido!",
        "options": [
          {
            "id": "opt_order",
            "label": "Hacer pedido",
            "targetEdgeId": "edge_to_form"
          }
        ]
      }
    },
    {
      "id": "node_end",
      "type": "end",
      "config": {
        "status": "completed",
        "message": "¡Gracias!"
      }
    }
  ],
  "edges": [
    {
      "id": "edge_to_form",
      "sourceNodeId": "node_welcome",
      "targetNodeId": "node_end"
    }
  ],
  "metadata": {
    "author": "admin",
    "tags": ["ecommerce", "pizza"],
    "category": "ecommerce"
  },
  "config": {
    "timeout": 3600,
    "maxDepth": 100,
    "locale": "es",
    "allowCycles": false
  }
}
```

**Response** (201 Created):
```json
{
  "success": true,
  "data": {
    "flow": {
      "id": "flow_pizza_order",
      "name": "Pedido de Pizza",
      "version": "1.0.0",
      "createdAt": "2025-01-15T10:00:00Z",
      "updatedAt": "2025-01-15T10:00:00Z",
      "...": "..."
    }
  },
  "meta": {
    "timestamp": "2025-01-15T10:00:00Z",
    "version": "1.0.0"
  }
}
```

**Error** (400 Bad Request):
```json
{
  "success": false,
  "error": {
    "code": "FLOW_INVALID",
    "message": "Flow validation failed",
    "details": {
      "errors": [
        {
          "field": "startNodeId",
          "message": "Node 'node_welcome' not found in nodes array"
        },
        {
          "field": "edges[0].targetNodeId",
          "message": "Target node 'node_missing' does not exist"
        }
      ]
    }
  }
}
```

---

### GET /flows/:flowId

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "flow": {
      "id": "flow_pizza_order",
      "name": "Pedido de Pizza",
      "version": "1.0.0",
      "description": "...",
      "startNodeId": "node_welcome",
      "nodes": [...],
      "edges": [...],
      "metadata": {
        "author": "admin",
        "createdAt": "2025-01-15T10:00:00Z",
        "updatedAt": "2025-01-15T10:00:00Z",
        "tags": ["ecommerce"],
        "category": "ecommerce"
      },
      "config": {...},
      "stats": {
        "totalInstances": 150,
        "activeInstances": 12,
        "completedInstances": 138
      }
    }
  }
}
```

---

### GET /flows

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "flows": [
      {
        "id": "flow_pizza_order",
        "name": "Pedido de Pizza",
        "version": "1.0.0",
        "category": "ecommerce",
        "status": "active",
        "createdAt": "2025-01-15T10:00:00Z",
        "stats": {
          "totalInstances": 150
        }
      }
    ],
    "pagination": {
      "page": 1,
      "limit": 20,
      "total": 45,
      "pages": 3
    }
  }
}
```

---

### POST /flows/:flowId/validate

**Response** (200 OK - Valid):
```json
{
  "success": true,
  "data": {
    "valid": true,
    "message": "Flow is valid"
  }
}
```

**Response** (200 OK - Invalid):
```json
{
  "success": true,
  "data": {
    "valid": false,
    "errors": [
      {
        "type": "orphan_node",
        "nodeId": "node_xyz",
        "message": "Node has no incoming edges and is not the start node"
      },
      {
        "type": "missing_edge_target",
        "edgeId": "edge_123",
        "targetNodeId": "node_missing",
        "message": "Edge points to non-existent node"
      },
      {
        "type": "circular_dependency",
        "path": ["node_a", "node_b", "node_c", "node_a"],
        "message": "Circular dependency detected"
      }
    ]
  }
}
```

---

## 2. INSTANCES

### POST /instances

**Request**:
```json
{
  "flowId": "flow_pizza_order",
  "initialContext": {
    "userId": "user_123",
    "referrer": "facebook_ad"
  },
  "metadata": {
    "tags": ["premium_customer"],
    "source": "web"
  }
}
```

**Response** (201 Created):
```json
{
  "success": true,
  "data": {
    "instance": {
      "id": "inst_abc123",
      "flowId": "flow_pizza_order",
      "flowVersion": "1.0.0",
      "status": "waiting_user_input",
      "currentNodeId": "node_welcome",
      "previousNodeId": null,
      "context": {
        "userId": "user_123",
        "referrer": "facebook_ad"
      },
      "history": [
        {
          "id": "hist_001",
          "timestamp": "2025-01-15T10:00:00Z",
          "nodeId": "node_welcome",
          "action": "node_entered",
          "data": null
        }
      ],
      "metadata": {
        "startedAt": "2025-01-15T10:00:00Z",
        "updatedAt": "2025-01-15T10:00:00Z",
        "tags": ["premium_customer"],
        "source": "web"
      },
      "execution": {
        "depth": 1,
        "startTime": "2025-01-15T10:00:00Z",
        "lastActivityAt": "2025-01-15T10:00:00Z"
      }
    }
  }
}
```

---

### GET /instances/:instanceId

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "instance": {
      "id": "inst_abc123",
      "flowId": "flow_pizza_order",
      "flowVersion": "1.0.0",
      "status": "waiting_user_input",
      "currentNodeId": "node_customer_form",
      "previousNodeId": "node_welcome",
      "context": {
        "userId": "user_123",
        "selectedOption": "opt_order",
        "field_name": "Juan Pérez"
      },
      "history": [...],
      "metadata": {
        "startedAt": "2025-01-15T10:00:00Z",
        "updatedAt": "2025-01-15T10:05:30Z"
      },
      "execution": {
        "depth": 3,
        "startTime": "2025-01-15T10:00:00Z",
        "lastActivityAt": "2025-01-15T10:05:30Z"
      },
      "currentNode": {
        "id": "node_customer_form",
        "type": "form",
        "config": {
          "title": "Ingresa tus datos",
          "fields": [...]
        }
      }
    }
  }
}
```

---

### POST /instances/:instanceId/input

**Request**:
```json
{
  "data": {
    "field_name": "Juan Pérez",
    "field_email": "juan@example.com",
    "field_phone": "+54 9 11 1234-5678"
  }
}
```

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "instance": {
      "id": "inst_abc123",
      "status": "active",
      "currentNodeId": "node_calculate_total",
      "context": {
        "userId": "user_123",
        "field_name": "Juan Pérez",
        "field_email": "juan@example.com",
        "field_phone": "+54 9 11 1234-5678"
      },
      "updatedAt": "2025-01-15T10:06:00Z"
    },
    "message": "Input received, flow continuing..."
  }
}
```

**Error** (400 Bad Request - Validation):
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Input validation failed",
    "details": {
      "errors": [
        {
          "field": "field_email",
          "message": "Invalid email format"
        },
        {
          "field": "field_phone",
          "message": "Phone number must match pattern: ^\\+?[0-9\\s-]{10,}$"
        }
      ]
    }
  }
}
```

**Error** (400 Bad Request - Wrong State):
```json
{
  "success": false,
  "error": {
    "code": "INSTANCE_NOT_READY",
    "message": "Instance is not waiting for user input",
    "details": {
      "currentStatus": "waiting_human_action",
      "expectedStatus": "waiting_user_input"
    }
  }
}
```

---

### POST /instances/:instanceId/human-action

**Request**:
```json
{
  "actionId": "approve",
  "comment": "Pedido aprobado, datos validados correctamente.",
  "userId": "agent_456"
}
```

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "instance": {
      "id": "inst_abc123",
      "status": "active",
      "currentNodeId": "node_create_order",
      "metadata": {
        "assignedToGroup": null,
        "assignedToUser": null,
        "updatedAt": "2025-01-15T10:20:00Z"
      },
      "context": {
        "node_manual_review_human_comment": "Pedido aprobado, datos validados correctamente."
      }
    },
    "message": "Action 'approve' executed, flow continuing..."
  }
}
```

**Error** (403 Forbidden):
```json
{
  "success": false,
  "error": {
    "code": "ACTION_NOT_ALLOWED",
    "message": "Action 'approve' is not allowed in current node",
    "details": {
      "currentNodeId": "node_manual_review",
      "allowedActions": ["approve", "reject", "request_info"]
    }
  }
}
```

---

### GET /instances/:instanceId/history

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "history": [
      {
        "id": "hist_001",
        "timestamp": "2025-01-15T10:00:00Z",
        "nodeId": "node_welcome",
        "action": "node_entered",
        "data": null,
        "duration": null
      },
      {
        "id": "hist_002",
        "timestamp": "2025-01-15T10:00:05Z",
        "nodeId": "node_welcome",
        "action": "user_input_received",
        "data": {
          "selectedOption": "opt_order"
        }
      },
      {
        "id": "hist_003",
        "timestamp": "2025-01-15T10:00:05Z",
        "nodeId": "node_welcome",
        "action": "node_exited",
        "duration": 5000
      },
      {
        "id": "hist_004",
        "timestamp": "2025-01-15T10:00:05Z",
        "nodeId": "node_customer_form",
        "action": "node_entered"
      }
    ],
    "pagination": {
      "limit": 100,
      "offset": 0,
      "total": 15
    }
  }
}
```

---

### GET /instances

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "instances": [
      {
        "id": "inst_abc123",
        "flowId": "flow_pizza_order",
        "flowName": "Pedido de Pizza",
        "status": "waiting_human_action",
        "currentNodeId": "node_manual_review",
        "metadata": {
          "userId": "user_123",
          "assignedToGroup": "fraud_team",
          "priority": "high",
          "startedAt": "2025-01-15T10:00:00Z",
          "updatedAt": "2025-01-15T10:15:00Z"
        },
        "execution": {
          "depth": 8,
          "lastActivityAt": "2025-01-15T10:15:00Z"
        }
      }
    ],
    "pagination": {
      "page": 1,
      "limit": 20,
      "total": 150,
      "pages": 8
    },
    "summary": {
      "active": 5,
      "waiting_user_input": 20,
      "waiting_human_action": 3,
      "completed": 120,
      "error": 2
    }
  }
}
```

---

### POST /instances/:instanceId/cancel

**Request**:
```json
{
  "reason": "Usuario solicitó cancelación del pedido"
}
```

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "instance": {
      "id": "inst_abc123",
      "status": "cancelled",
      "metadata": {
        "completedAt": "2025-01-15T10:30:00Z",
        "cancellationReason": "Usuario solicitó cancelación del pedido"
      }
    },
    "message": "Instance cancelled successfully"
  }
}
```

---

## 3. ACTIONS

### GET /actions

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "actions": [
      {
        "actionType": "send_email",
        "description": "Send email via SMTP",
        "schema": {
          "params": {
            "to": "string (required)",
            "subject": "string (required)",
            "template": "string (optional)",
            "body": "string (optional)",
            "data": "object (optional)"
          }
        }
      },
      {
        "actionType": "create_database_record",
        "description": "Create record in database",
        "schema": {
          "params": {
            "table": "string (required)",
            "data": "object (required)"
          }
        }
      },
      {
        "actionType": "send_sms",
        "description": "Send SMS via provider",
        "schema": {
          "params": {
            "to": "string (required)",
            "message": "string (required)"
          }
        }
      }
    ]
  }
}
```

---

### POST /actions/:actionType/test

**Request**:
```json
{
  "params": {
    "to": "test@example.com",
    "subject": "Test Email",
    "body": "This is a test"
  },
  "context": {
    "userName": "Juan Pérez"
  }
}
```

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "result": {
      "success": true,
      "message": "Email would be sent to: test@example.com",
      "sandbox": true
    },
    "resolvedParams": {
      "to": "test@example.com",
      "subject": "Test Email",
      "body": "This is a test"
    }
  }
}
```

---

## 4. GROUPS

### POST /groups

**Request**:
```json
{
  "id": "support_l1",
  "name": "Soporte Primera Línea",
  "members": [
    {
      "userId": "agent_001",
      "role": "agent"
    },
    {
      "userId": "agent_002",
      "role": "agent"
    },
    {
      "userId": "supervisor_001",
      "role": "supervisor"
    }
  ],
  "assignmentStrategy": "round_robin",
  "metadata": {
    "department": "customer_support",
    "timezone": "America/Buenos_Aires"
  }
}
```

**Response** (201 Created):
```json
{
  "success": true,
  "data": {
    "group": {
      "id": "support_l1",
      "name": "Soporte Primera Línea",
      "members": [...],
      "assignmentStrategy": "round_robin",
      "metadata": {...},
      "createdAt": "2025-01-15T10:00:00Z",
      "updatedAt": "2025-01-15T10:00:00Z"
    }
  }
}
```

---

### GET /groups/:groupId/instances

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "instances": [
      {
        "id": "inst_abc123",
        "flowName": "Pedido de Pizza",
        "currentNodeId": "node_manual_review",
        "priority": "high",
        "metadata": {
          "assignedToGroup": "support_l1",
          "assignedToUser": null,
          "startedAt": "2025-01-15T10:00:00Z",
          "slaExpiresAt": "2025-01-15T10:30:00Z"
        },
        "context": {
          "field_name": "Juan Pérez",
          "field_subject": "Problema técnico"
        }
      }
    ],
    "summary": {
      "total": 15,
      "unassigned": 10,
      "assigned": 5,
      "urgent": 2,
      "high": 5,
      "normal": 8
    }
  }
}
```

---

## 5. ADMIN

### GET /admin/stats

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "stats": {
      "totalFlows": 12,
      "totalInstances": 1547,
      "activeInstances": 45,
      "completedInstances": 1480,
      "errorInstances": 22,
      "instancesByStatus": {
        "active": 5,
        "waiting_user_input": 25,
        "waiting_human_action": 15,
        "completed": 1480,
        "cancelled": 15,
        "error": 22,
        "timeout": 5
      },
      "instancesByFlow": {
        "flow_pizza_order": 856,
        "flow_ticket_support": 691
      },
      "averageCompletionTime": 320,
      "last24h": {
        "created": 150,
        "completed": 145,
        "errors": 5
      }
    }
  }
}
```

---

### GET /admin/instances/stuck

**Response** (200 OK):
```json
{
  "success": true,
  "data": {
    "instances": [
      {
        "id": "inst_xyz789",
        "flowId": "flow_pizza_order",
        "status": "active",
        "currentNodeId": "node_calculate_total",
        "execution": {
          "depth": 15,
          "lastActivityAt": "2025-01-14T10:00:00Z"
        },
        "issue": "No activity for 24 hours",
        "suggestion": "Check action handler for 'calculate_total'"
      }
    ]
  }
}
```

---

## 6. WEBHOOKS

### POST /webhooks

**Request**:
```json
{
  "url": "https://my-app.com/webhooks/flowengine",
  "events": [
    "instance.completed",
    "instance.error",
    "instance.waiting_human_action"
  ],
  "secret": "my_webhook_secret_123",
  "active": true
}
```

**Response** (201 Created):
```json
{
  "success": true,
  "data": {
    "webhook": {
      "id": "webhook_abc123",
      "url": "https://my-app.com/webhooks/flowengine",
      "events": ["instance.completed", "instance.error", "instance.waiting_human_action"],
      "active": true,
      "createdAt": "2025-01-15T10:00:00Z"
    }
  }
}
```

---

### Webhook Payload (Ejemplo)

Cuando ocurre un evento, FlowEngine envía:

**POST** a la URL registrada

**Headers**:
```
Content-Type: application/json
X-FlowEngine-Signature: sha256=...
X-FlowEngine-Event: instance.completed
```

**Body**:
```json
{
  "event": "instance.completed",
  "timestamp": "2025-01-15T10:00:00Z",
  "data": {
    "instanceId": "inst_abc123",
    "flowId": "flow_pizza_order",
    "status": "completed",
    "context": {
      "orderId": "ORD-12345",
      "total": 2700
    },
    "metadata": {
      "userId": "user_123",
      "startedAt": "2025-01-15T09:45:00Z",
      "completedAt": "2025-01-15T10:00:00Z"
    }
  }
}
```

---

## 📝 Notas de Implementación

### Paginación
Todos los endpoints de listado soportan:
- `page`: Número de página (default: 1)
- `limit`: Items por página (default: 20, max: 100)

### Ordenamiento
Endpoints de listado soportan:
- `sortBy`: Campo de ordenamiento
- `sortOrder`: `asc` | `desc`

### Filtrado
Usar query params para filtrar:
- `/instances?status=active&flowId=flow_pizza_order`

### Validación
Todos los inputs deben ser validados con schemas (Zod, Joi, etc.)

### Rate Limiting
Headers de rate limit en todas las respuestas:
```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1705320000
```

---

**Última actualización**: 2025-12-27
**Propósito**: Definir contratos de API de FlowEngine

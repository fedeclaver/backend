# Caso de Uso: Sistema de Ticketing / Soporte

Este documento describe cómo usar FlowEngine para construir un sistema de tickets de soporte con derivación a grupos de trabajo.

---

## 🎯 Objetivo

Crear un flujo completo de soporte que permita:
- Capturar tickets de usuarios
- Categorizar automáticamente
- Derivar a grupos especializados
- Escalar según prioridad y SLA
- Registrar resoluciones
- Enviar notificaciones

---

## 📊 Flujo Visual

```
START (Bienvenida)
    │
    ▼
LINKTREE (Tipo de problema)
    │
    ├─► Problema técnico
    ├─► Pregunta sobre producto
    ├─► Reclamo
    └─► Otro
         │
         ▼
FORM (Descripción del problema)
    │
    ▼
ACTION (Categorizar automáticamente)
    │
    ▼
DECISION (Determinar prioridad)
    │
    ├─► Crítica → HUMAN (Soporte L3)
    ├─► Alta → HUMAN (Soporte L2)
    └─► Normal → HUMAN (Soporte L1)
         │
         │ (Agente interviene)
         ▼
DECISION (Acción del agente)
    │
    ├─► Resuelto → ACTION (Cerrar ticket) → END
    ├─► Requiere info → CHATBOT (Solicitar info adicional)
    └─► Escalar → HUMAN (Nivel superior)
```

---

## 🔧 Configuración del Flujo

### 1. Nodo de Bienvenida

```json
{
  "id": "node_welcome",
  "type": "linktree",
  "name": "Bienvenida",
  "config": {
    "title": "Centro de Soporte",
    "description": "¿En qué podemos ayudarte hoy?",
    "options": [
      {
        "id": "type_technical",
        "label": "Problema técnico",
        "icon": "⚙️",
        "targetEdgeId": "edge_to_technical"
      },
      {
        "id": "type_product",
        "label": "Pregunta sobre producto",
        "icon": "📦",
        "targetEdgeId": "edge_to_product_question"
      },
      {
        "id": "type_billing",
        "label": "Consulta de facturación",
        "icon": "💳",
        "targetEdgeId": "edge_to_billing"
      },
      {
        "id": "type_complaint",
        "label": "Reclamo",
        "icon": "⚠️",
        "targetEdgeId": "edge_to_complaint"
      },
      {
        "id": "type_other",
        "label": "Otro",
        "icon": "💬",
        "targetEdgeId": "edge_to_other"
      }
    ]
  }
}
```

---

### 2. Formulario de Ticket (Problema Técnico)

```json
{
  "id": "node_technical_form",
  "type": "form",
  "name": "Formulario Técnico",
  "config": {
    "title": "Cuéntanos sobre el problema técnico",
    "submitLabel": "Enviar ticket",
    "fields": [
      {
        "id": "field_name",
        "label": "Tu nombre",
        "type": "text",
        "required": true
      },
      {
        "id": "field_email",
        "label": "Email de contacto",
        "type": "email",
        "required": true
      },
      {
        "id": "field_subject",
        "label": "Asunto",
        "type": "text",
        "required": true,
        "placeholder": "Resumen breve del problema",
        "validation": {
          "minLength": 10,
          "maxLength": 100
        }
      },
      {
        "id": "field_description",
        "label": "Descripción detallada",
        "type": "textarea",
        "required": true,
        "placeholder": "Describe el problema con el mayor detalle posible",
        "validation": {
          "minLength": 20,
          "maxLength": 2000
        }
      },
      {
        "id": "field_product",
        "label": "Producto afectado",
        "type": "select",
        "required": true,
        "validation": {
          "options": ["app_mobile", "app_web", "api", "dashboard", "otro"]
        }
      },
      {
        "id": "field_severity",
        "label": "¿Qué tan urgente es?",
        "type": "radio",
        "required": true,
        "validation": {
          "options": ["critical", "high", "medium", "low"]
        }
      },
      {
        "id": "field_attachment",
        "label": "Captura de pantalla (opcional)",
        "type": "file",
        "required": false,
        "helpText": "Formatos aceptados: PNG, JPG, PDF"
      }
    ]
  }
}
```

---

### 3. Acción: Crear Ticket en Base de Datos

```json
{
  "id": "node_create_ticket",
  "type": "action",
  "name": "Crear Ticket",
  "config": {
    "actionType": "create_database_record",
    "params": {
      "table": "tickets",
      "data": {
        "ticketNumber": "{{generateTicketNumber()}}",
        "type": "{{context.ticketType}}",
        "customerName": "{{context.field_name}}",
        "email": "{{context.field_email}}",
        "subject": "{{context.field_subject}}",
        "description": "{{context.field_description}}",
        "product": "{{context.field_product}}",
        "severity": "{{context.field_severity}}",
        "status": "open",
        "priority": null,
        "assignedGroup": null,
        "assignedAgent": null,
        "createdAt": "{{now()}}",
        "updatedAt": "{{now()}}"
      }
    },
    "onSuccess": "edge_to_categorize",
    "onError": "edge_to_error"
  }
}
```

**Handler conceptual**:
```javascript
async function generateTicketNumber() {
  const timestamp = Date.now();
  const random = Math.floor(Math.random() * 1000);
  return `TKT-${timestamp}-${random}`;
}
```

---

### 4. Acción: Categorizar Automáticamente

```json
{
  "id": "node_auto_categorize",
  "type": "action",
  "name": "Categorizar Ticket",
  "config": {
    "actionType": "categorize_ticket",
    "params": {
      "subject": "{{context.field_subject}}",
      "description": "{{context.field_description}}",
      "type": "{{context.ticketType}}",
      "product": "{{context.field_product}}"
    },
    "onSuccess": "edge_to_determine_priority",
    "onError": "edge_to_manual_categorization"
  }
}
```

**Handler conceptual**:
```javascript
async function categorize_ticket(params, context) {
  // Lógica de categorización (puede usar ML o reglas)
  const keywords = extractKeywords(params.description);

  let category = 'general';
  let suggestedGroup = 'support_l1';

  // Reglas de categorización
  if (keywords.includes('error') || keywords.includes('bug')) {
    category = 'technical_issue';
    suggestedGroup = 'tech_support';
  } else if (keywords.includes('pago') || keywords.includes('factura')) {
    category = 'billing';
    suggestedGroup = 'billing_team';
  } else if (keywords.includes('no funciona') || keywords.includes('caído')) {
    category = 'outage';
    suggestedGroup = 'tech_support_l3';
  }

  return {
    category,
    suggestedGroup
  };
}
```

---

### 5. Decisión: Determinar Prioridad

```json
{
  "id": "node_determine_priority",
  "type": "decision",
  "name": "Determinar Prioridad",
  "config": {
    "conditions": [
      {
        "id": "priority_critical",
        "expression": "{{context.field_severity}} === 'critical' || {{context.category}} === 'outage'",
        "targetEdgeId": "edge_to_l3_support",
        "description": "Problemas críticos van a L3"
      },
      {
        "id": "priority_high",
        "expression": "{{context.field_severity}} === 'high' || {{context.category}} === 'technical_issue'",
        "targetEdgeId": "edge_to_l2_support",
        "description": "Prioridad alta va a L2"
      },
      {
        "id": "priority_billing",
        "expression": "{{context.category}} === 'billing'",
        "targetEdgeId": "edge_to_billing_team",
        "description": "Facturación va a equipo especializado"
      }
    ],
    "defaultEdgeId": "edge_to_l1_support"
  }
}
```

---

### 6. Nodo Humano: Soporte L1 (Primera Línea)

```json
{
  "id": "node_support_l1",
  "type": "human",
  "name": "Soporte L1",
  "config": {
    "assignToGroup": "support_l1",
    "priority": "normal",
    "title": "Nuevo ticket asignado: {{context.field_subject}}",
    "description": "Ticket #{{context.ticketNumber}}",
    "sla": {
      "responseTime": 3600,
      "escalateToGroup": "support_l2"
    },
    "allowedActions": [
      {
        "id": "resolve",
        "label": "Resolver ticket",
        "type": "approve",
        "targetEdgeId": "edge_to_resolution_form",
        "requireComment": true
      },
      {
        "id": "request_info",
        "label": "Solicitar más información",
        "type": "custom",
        "targetEdgeId": "edge_to_request_info"
      },
      {
        "id": "escalate",
        "label": "Escalar a L2",
        "type": "custom",
        "targetEdgeId": "edge_to_l2_support",
        "requireComment": true
      },
      {
        "id": "close_duplicate",
        "label": "Cerrar (duplicado)",
        "type": "reject",
        "targetEdgeId": "edge_to_close_duplicate"
      }
    ],
    "contextToShow": [
      "ticketNumber",
      "field_name",
      "field_email",
      "field_subject",
      "field_description",
      "field_product",
      "field_severity",
      "category"
    ]
  }
}
```

---

### 7. Nodo Humano: Soporte L2 (Segunda Línea)

```json
{
  "id": "node_support_l2",
  "type": "human",
  "name": "Soporte L2",
  "config": {
    "assignToGroup": "support_l2",
    "priority": "high",
    "title": "Ticket escalado: {{context.field_subject}}",
    "description": "Ticket #{{context.ticketNumber}} - Escalado desde L1",
    "sla": {
      "responseTime": 1800,
      "escalateToGroup": "support_l3"
    },
    "allowedActions": [
      {
        "id": "resolve",
        "label": "Resolver ticket",
        "type": "approve",
        "targetEdgeId": "edge_to_resolution_form",
        "requireComment": true
      },
      {
        "id": "escalate_l3",
        "label": "Escalar a L3 (Ingeniería)",
        "type": "custom",
        "targetEdgeId": "edge_to_l3_support",
        "requireComment": true
      },
      {
        "id": "request_internal_help",
        "label": "Consultar con producto",
        "type": "custom",
        "targetEdgeId": "edge_to_product_team"
      }
    ],
    "contextToShow": [
      "ticketNumber",
      "field_name",
      "field_email",
      "field_subject",
      "field_description",
      "category",
      "escalationHistory"
    ]
  }
}
```

---

### 8. Nodo Humano: Soporte L3 (Ingeniería)

```json
{
  "id": "node_support_l3",
  "type": "human",
  "name": "Soporte L3 - Ingeniería",
  "config": {
    "assignToGroup": "engineering",
    "priority": "urgent",
    "title": "Problema crítico: {{context.field_subject}}",
    "description": "Ticket #{{context.ticketNumber}} - CRÍTICO",
    "sla": {
      "responseTime": 900
    },
    "allowedActions": [
      {
        "id": "resolve",
        "label": "Problema resuelto",
        "type": "approve",
        "targetEdgeId": "edge_to_resolution_form",
        "requireComment": true
      },
      {
        "id": "create_bug",
        "label": "Crear bug en sistema",
        "type": "custom",
        "targetEdgeId": "edge_to_create_bug"
      },
      {
        "id": "workaround",
        "label": "Aplicar workaround temporal",
        "type": "custom",
        "targetEdgeId": "edge_to_workaround"
      }
    ],
    "contextToShow": [
      "ticketNumber",
      "field_subject",
      "field_description",
      "field_product",
      "category",
      "escalationHistory",
      "internalNotes"
    ]
  }
}
```

---

### 9. Chatbot: Solicitar Información Adicional

```json
{
  "id": "node_request_info",
  "type": "chatbot",
  "name": "Solicitar Info Adicional",
  "config": {
    "message": "El agente de soporte necesita más información:\n\n{{context.agentRequest}}\n\nPor favor, proporciona los detalles solicitados.",
    "responseType": "free_text",
    "validation": {
      "minLength": 10,
      "maxLength": 1000
    }
  }
}
```

---

### 10. Acción: Notificar al Usuario (Info Recibida)

```json
{
  "id": "node_notify_info_received",
  "type": "action",
  "name": "Notificar Info Recibida",
  "config": {
    "actionType": "send_email",
    "params": {
      "to": "{{context.assignedAgentEmail}}",
      "subject": "Info adicional recibida - Ticket #{{context.ticketNumber}}",
      "template": "agent_notification",
      "data": {
        "ticketNumber": "{{context.ticketNumber}}",
        "customerResponse": "{{context.additionalInfo}}"
      }
    },
    "onSuccess": "edge_back_to_agent",
    "onError": "edge_back_to_agent"
  }
}
```

---

### 11. Formulario de Resolución

```json
{
  "id": "node_resolution_form",
  "type": "form",
  "name": "Formulario de Resolución",
  "config": {
    "title": "Detalles de la resolución",
    "submitLabel": "Cerrar ticket",
    "fields": [
      {
        "id": "field_resolution",
        "label": "Descripción de la solución",
        "type": "textarea",
        "required": true,
        "validation": {
          "minLength": 20
        }
      },
      {
        "id": "field_resolution_category",
        "label": "Tipo de resolución",
        "type": "select",
        "required": true,
        "validation": {
          "options": [
            "fixed",
            "workaround",
            "user_error",
            "not_reproducible",
            "feature_request",
            "duplicate"
          ]
        }
      },
      {
        "id": "field_time_spent",
        "label": "Tiempo invertido (minutos)",
        "type": "number",
        "required": true,
        "validation": {
          "min": 1,
          "max": 999
        }
      }
    ]
  }
}
```

---

### 12. Acción: Cerrar Ticket

```json
{
  "id": "node_close_ticket",
  "type": "action",
  "name": "Cerrar Ticket",
  "config": {
    "actionType": "update_database_record",
    "params": {
      "table": "tickets",
      "where": {
        "ticketNumber": "{{context.ticketNumber}}"
      },
      "data": {
        "status": "closed",
        "resolution": "{{context.field_resolution}}",
        "resolutionCategory": "{{context.field_resolution_category}}",
        "timeSpent": "{{context.field_time_spent}}",
        "resolvedBy": "{{context.agentUserId}}",
        "resolvedAt": "{{now()}}",
        "updatedAt": "{{now()}}"
      }
    },
    "onSuccess": "edge_to_send_closure_email",
    "onError": "edge_to_error"
  }
}
```

---

### 13. Acción: Enviar Email de Cierre

```json
{
  "id": "node_send_closure_email",
  "type": "action",
  "name": "Email de Cierre",
  "config": {
    "actionType": "send_email",
    "params": {
      "to": "{{context.field_email}}",
      "subject": "Ticket #{{context.ticketNumber}} resuelto",
      "template": "ticket_closed",
      "data": {
        "customerName": "{{context.field_name}}",
        "ticketNumber": "{{context.ticketNumber}}",
        "subject": "{{context.field_subject}}",
        "resolution": "{{context.field_resolution}}",
        "resolutionCategory": "{{context.field_resolution_category}}"
      }
    },
    "retryPolicy": {
      "maxRetries": 3,
      "backoff": "exponential"
    },
    "onSuccess": "edge_to_satisfaction_survey",
    "onError": "edge_to_end"
  }
}
```

---

### 14. Chatbot: Encuesta de Satisfacción

```json
{
  "id": "node_satisfaction_survey",
  "type": "chatbot",
  "name": "Encuesta de Satisfacción",
  "config": {
    "message": "¿Cómo calificarías la resolución de tu ticket?",
    "responseType": "single_choice",
    "options": [
      { "id": "very_satisfied", "label": "Muy satisfecho 😊", "value": 5 },
      { "id": "satisfied", "label": "Satisfecho 🙂", "value": 4 },
      { "id": "neutral", "label": "Neutral 😐", "value": 3 },
      { "id": "dissatisfied", "label": "Insatisfecho 😞", "value": 2 },
      { "id": "very_dissatisfied", "label": "Muy insatisfecho 😡", "value": 1 }
    ],
    "allowCustomInput": false
  }
}
```

---

### 15. Acción: Registrar Feedback

```json
{
  "id": "node_save_feedback",
  "type": "action",
  "name": "Guardar Feedback",
  "config": {
    "actionType": "create_database_record",
    "params": {
      "table": "ticket_feedback",
      "data": {
        "ticketNumber": "{{context.ticketNumber}}",
        "rating": "{{context.satisfactionRating}}",
        "createdAt": "{{now()}}"
      }
    },
    "onSuccess": "edge_to_end",
    "onError": "edge_to_end"
  }
}
```

---

### 16. Nodo Final: Ticket Cerrado

```json
{
  "id": "node_end_success",
  "type": "end",
  "name": "Ticket Cerrado",
  "config": {
    "status": "completed",
    "message": "Gracias por contactarnos. Tu ticket #{{context.ticketNumber}} ha sido resuelto.\n\n¡Que tengas un excelente día!",
    "finalActions": []
  }
}
```

---

## 📊 Contexto Acumulado durante el Flujo

```javascript
{
  // Datos del ticket
  "ticketNumber": "TKT-1705320000-456",
  "ticketType": "technical",

  // Datos del usuario
  "field_name": "María González",
  "field_email": "maria@example.com",
  "field_subject": "Error al iniciar sesión",
  "field_description": "Al intentar iniciar sesión aparece 'Error 500'...",
  "field_product": "app_mobile",
  "field_severity": "high",

  // Categorización
  "category": "technical_issue",
  "suggestedGroup": "tech_support",

  // Asignación
  "assignedGroup": "support_l2",
  "assignedAgentEmail": "agent@company.com",
  "agentUserId": "agent_123",

  // Escalamiento
  "escalationHistory": [
    { "from": "support_l1", "to": "support_l2", "reason": "Requiere conocimiento técnico", "timestamp": "..." }
  ],

  // Resolución
  "field_resolution": "Error de configuración en el servidor. Se reinició el servicio.",
  "field_resolution_category": "fixed",
  "field_time_spent": 45,

  // Satisfacción
  "satisfactionRating": 5
}
```

---

## 📈 Métricas del Sistema de Tickets

Datos a trackear:
- **SLA Compliance**: % de tickets resueltos dentro del SLA
- **First Response Time**: Tiempo hasta primera respuesta
- **Resolution Time**: Tiempo total de resolución
- **Escalation Rate**: % de tickets escalados
- **Customer Satisfaction**: Rating promedio
- **Tickets por Categoría**: Distribución de tipos de problemas
- **Agent Performance**: Tickets resueltos por agente
- **Reopen Rate**: % de tickets reabiertos

---

## 🔄 Flujos Adicionales

### 1. Reapertura de Ticket

Si el usuario no quedó satisfecho con la resolución, puede reabrirse:

```json
{
  "id": "node_ask_reopen",
  "type": "chatbot",
  "name": "¿Reabrir Ticket?",
  "config": {
    "message": "¿El problema fue resuelto completamente?",
    "responseType": "single_choice",
    "options": [
      {
        "id": "yes",
        "label": "Sí, está resuelto",
        "targetEdgeId": "edge_to_end"
      },
      {
        "id": "no",
        "label": "No, sigue el problema",
        "targetEdgeId": "edge_to_reopen"
      }
    ]
  }
}
```

---

### 2. Escalamiento Automático por SLA

Job que corre periódicamente:

```javascript
async function checkSLABreaches() {
  const now = new Date();
  const instances = await findInstancesWithExpiredSLA(now);

  for (const instance of instances) {
    const node = getCurrentNode(instance);

    if (node.config.sla?.escalateToGroup) {
      // Escalar automáticamente
      await escalateTicket(instance, node.config.sla.escalateToGroup);
    }
  }
}
```

---

## 🎨 Interfaz para Agentes

Los agentes necesitan ver:
- Lista de tickets asignados a su grupo
- Detalle completo del ticket
- Historial de interacciones
- Acciones permitidas (botones de acción)
- Campo de comentarios internos

**Mockup conceptual**:
```
┌─────────────────────────────────────────┐
│ Ticket #TKT-1705320000-456              │
│ Estado: Asignado a ti                   │
│ Prioridad: Alta                         │
│ SLA: 25 min restantes                   │
├─────────────────────────────────────────┤
│ Cliente: María González                 │
│ Email: maria@example.com                │
│ Asunto: Error al iniciar sesión         │
│                                         │
│ Descripción:                            │
│ Al intentar iniciar sesión aparece...   │
│                                         │
│ Producto: App Mobile                    │
│ Categoría: Technical Issue              │
├─────────────────────────────────────────┤
│ Historial:                              │
│ • Creado: 15/01 10:00                   │
│ • Asignado a L1: 15/01 10:05            │
│ • Escalado a L2: 15/01 10:30            │
├─────────────────────────────────────────┤
│ Notas internas: [campo de texto]        │
├─────────────────────────────────────────┤
│ [Resolver] [Solicitar info] [Escalar]   │
└─────────────────────────────────────────┘
```

---

## 🔐 Permisos por Rol

- **Agente L1**: Puede resolver tickets básicos, solicitar info, escalar
- **Agente L2**: Puede resolver tickets avanzados, escalar a L3, consultar producto
- **Ingeniero L3**: Puede resolver críticos, crear bugs, aplicar workarounds
- **Supervisor**: Puede reasignar, modificar prioridades, ver métricas
- **Admin**: Acceso completo

---

**Última actualización**: 2025-12-27
**Caso de uso**: Sistema de Ticketing / Soporte con FlowEngine

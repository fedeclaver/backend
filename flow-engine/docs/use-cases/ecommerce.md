# Caso de Uso: Ecommerce de Pedidos

Este documento describe cómo usar FlowEngine para construir un sistema de pedidos tipo ecommerce o delivery.

---

## 🎯 Objetivo

Crear un flujo completo de pedidos que permita:
- Mostrar catálogo de productos
- Capturar datos del cliente
- Calcular totales y costos de envío
- Validar stock
- Procesar pedido
- Enviar confirmaciones
- Derivar a revisión manual si es necesario

---

## 📊 Flujo Visual

```
START (Bienvenida)
    │
    ▼
LINKTREE (Categorías de productos)
    │
    ├─► Pizza
    ├─► Empanadas
    └─► Bebidas
         │
         ▼
CHATBOT (Selección de producto)
    │
    ▼
CHATBOT (Cantidad)
    │
    ▼
DECISION (¿Agregar más productos?)
    │
    ├─► Sí → (vuelve a selección)
    └─► No → (continúa)
         │
         ▼
FORM (Datos del cliente)
    │
    ▼
CHATBOT (Método de entrega)
    │
    ├─► Delivery → FORM (Dirección)
    └─► Pickup → (continúa)
         │
         ▼
ACTION (Calcular total + envío)
    │
    ▼
DECISION (Validar monto)
    │
    ├─► > $10.000 → HUMAN (Revisión manual)
    └─► < $10.000 → ACTION (Verificar stock)
         │
         ▼
ACTION (Crear orden en DB)
    │
    ▼
ACTION (Enviar email confirmación)
    │
    ▼
ACTION (Enviar SMS)
    │
    ▼
END (Orden confirmada)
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
    "title": "¡Bienvenido a Pizzería Don Luigi!",
    "description": "Selecciona una categoría para comenzar tu pedido",
    "options": [
      {
        "id": "cat_pizzas",
        "label": "Pizzas",
        "icon": "🍕",
        "targetEdgeId": "edge_to_pizzas"
      },
      {
        "id": "cat_empanadas",
        "label": "Empanadas",
        "icon": "🥟",
        "targetEdgeId": "edge_to_empanadas"
      },
      {
        "id": "cat_bebidas",
        "label": "Bebidas",
        "icon": "🥤",
        "targetEdgeId": "edge_to_bebidas"
      }
    ]
  }
}
```

---

### 2. Selección de Producto (Chatbot)

```json
{
  "id": "node_select_pizza",
  "type": "chatbot",
  "name": "Seleccionar Pizza",
  "config": {
    "message": "¿Qué pizza deseas ordenar?",
    "responseType": "single_choice",
    "options": [
      {
        "id": "pizza_margherita",
        "label": "Margherita - $1200",
        "value": {
          "productId": "prod_001",
          "name": "Margherita",
          "price": 1200
        }
      },
      {
        "id": "pizza_napolitana",
        "label": "Napolitana - $1400",
        "value": {
          "productId": "prod_002",
          "name": "Napolitana",
          "price": 1400
        }
      },
      {
        "id": "pizza_calabresa",
        "label": "Calabresa - $1600",
        "value": {
          "productId": "prod_003",
          "name": "Calabresa",
          "price": 1600
        }
      }
    ]
  }
}
```

---

### 3. Cantidad

```json
{
  "id": "node_quantity",
  "type": "chatbot",
  "name": "Cantidad",
  "config": {
    "message": "¿Cuántas unidades?",
    "responseType": "single_choice",
    "options": [
      { "id": "qty_1", "label": "1", "value": 1 },
      { "id": "qty_2", "label": "2", "value": 2 },
      { "id": "qty_3", "label": "3", "value": 3 },
      { "id": "qty_custom", "label": "Otra cantidad", "value": null }
    ],
    "allowCustomInput": true,
    "validation": {
      "pattern": "^[1-9][0-9]*$",
      "minLength": 1,
      "maxLength": 2
    }
  }
}
```

---

### 4. Acción: Agregar al Carrito

```json
{
  "id": "node_add_to_cart",
  "type": "action",
  "name": "Agregar al Carrito",
  "config": {
    "actionType": "add_to_cart",
    "params": {
      "product": "{{context.selectedProduct}}",
      "quantity": "{{context.quantity}}",
      "cart": "{{context.cart || []}}"
    },
    "onSuccess": "edge_to_ask_more",
    "onError": "edge_to_error"
  }
}
```

**Handler de `add_to_cart`**:
```javascript
// Conceptual - NO implementar aún
async function add_to_cart(params, context) {
  const cart = params.cart || [];
  const item = {
    product: params.product,
    quantity: params.quantity,
    subtotal: params.product.price * params.quantity
  };
  cart.push(item);

  // Actualizar context
  return { cart };
}
```

---

### 5. Decisión: ¿Agregar más productos?

```json
{
  "id": "node_ask_more",
  "type": "chatbot",
  "name": "¿Agregar más?",
  "config": {
    "message": "¿Deseas agregar más productos?",
    "responseType": "single_choice",
    "options": [
      {
        "id": "yes",
        "label": "Sí, agregar más",
        "value": true,
        "targetEdgeId": "edge_back_to_categories"
      },
      {
        "id": "no",
        "label": "No, continuar con el pedido",
        "value": false,
        "targetEdgeId": "edge_to_customer_form"
      }
    ]
  }
}
```

---

### 6. Formulario de Datos del Cliente

```json
{
  "id": "node_customer_form",
  "type": "form",
  "name": "Datos del Cliente",
  "config": {
    "title": "Ingresa tus datos",
    "submitLabel": "Continuar",
    "fields": [
      {
        "id": "field_name",
        "label": "Nombre completo",
        "type": "text",
        "required": true,
        "validation": {
          "minLength": 3,
          "maxLength": 100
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
        "placeholder": "+54 9 11 1234-5678",
        "validation": {
          "pattern": "^\\+?[0-9\\s-]{10,}$"
        }
      }
    ]
  }
}
```

---

### 7. Método de Entrega

```json
{
  "id": "node_delivery_method",
  "type": "chatbot",
  "name": "Método de Entrega",
  "config": {
    "message": "¿Cómo deseas recibir tu pedido?",
    "responseType": "single_choice",
    "options": [
      {
        "id": "delivery",
        "label": "Delivery a domicilio",
        "value": "delivery",
        "targetEdgeId": "edge_to_address_form"
      },
      {
        "id": "pickup",
        "label": "Retiro en local",
        "value": "pickup",
        "targetEdgeId": "edge_to_calculate_total"
      }
    ]
  }
}
```

---

### 8. Formulario de Dirección (Condicional)

```json
{
  "id": "node_address_form",
  "type": "form",
  "name": "Dirección de Entrega",
  "config": {
    "title": "¿Dónde te lo llevamos?",
    "fields": [
      {
        "id": "field_street",
        "label": "Calle y número",
        "type": "text",
        "required": true
      },
      {
        "id": "field_floor",
        "label": "Piso / Depto (opcional)",
        "type": "text",
        "required": false
      },
      {
        "id": "field_neighborhood",
        "label": "Barrio",
        "type": "text",
        "required": true
      },
      {
        "id": "field_city",
        "label": "Ciudad",
        "type": "text",
        "required": true,
        "defaultValue": "Buenos Aires"
      },
      {
        "id": "field_postal_code",
        "label": "Código Postal",
        "type": "text",
        "required": true,
        "validation": {
          "pattern": "^[0-9]{4}$"
        }
      },
      {
        "id": "field_notes",
        "label": "Indicaciones adicionales",
        "type": "textarea",
        "required": false,
        "placeholder": "Ej: Casa con portón verde, timbre de arriba"
      }
    ]
  }
}
```

---

### 9. Acción: Calcular Total

```json
{
  "id": "node_calculate_total",
  "type": "action",
  "name": "Calcular Total",
  "config": {
    "actionType": "calculate_order_total",
    "params": {
      "cart": "{{context.cart}}",
      "deliveryMethod": "{{context.deliveryMethod}}",
      "postalCode": "{{context.field_postal_code}}"
    },
    "onSuccess": "edge_to_validate_amount",
    "onError": "edge_to_error"
  }
}
```

**Handler**:
```javascript
async function calculate_order_total(params, context) {
  // Calcular subtotal
  const subtotal = params.cart.reduce((sum, item) => sum + item.subtotal, 0);

  // Calcular envío
  let shippingCost = 0;
  if (params.deliveryMethod === 'delivery') {
    shippingCost = calculateShippingCost(params.postalCode); // Lógica de envío
  }

  // Total
  const total = subtotal + shippingCost;

  return {
    subtotal,
    shippingCost,
    total
  };
}
```

---

### 10. Decisión: Validar Monto

```json
{
  "id": "node_validate_amount",
  "type": "decision",
  "name": "Validar Monto",
  "config": {
    "conditions": [
      {
        "id": "high_value",
        "expression": "{{context.total}} > 10000",
        "targetEdgeId": "edge_to_manual_review",
        "description": "Pedidos > $10.000 requieren revisión"
      }
    ],
    "defaultEdgeId": "edge_to_verify_stock"
  }
}
```

---

### 11. Nodo Humano: Revisión Manual

```json
{
  "id": "node_manual_review",
  "type": "human",
  "name": "Revisión Manual",
  "config": {
    "assignToGroup": "fraud_team",
    "priority": "high",
    "title": "Pedido de alto valor requiere aprobación",
    "description": "Revisar datos del cliente antes de procesar",
    "sla": {
      "responseTime": 1800,
      "escalateToGroup": "supervisors"
    },
    "allowedActions": [
      {
        "id": "approve",
        "label": "Aprobar pedido",
        "type": "approve",
        "targetEdgeId": "edge_to_verify_stock"
      },
      {
        "id": "reject",
        "label": "Rechazar pedido",
        "type": "reject",
        "targetEdgeId": "edge_to_rejected",
        "requireComment": true
      },
      {
        "id": "contact",
        "label": "Contactar cliente",
        "type": "custom",
        "targetEdgeId": "edge_to_contact_customer"
      }
    ],
    "contextToShow": [
      "field_name",
      "field_email",
      "field_phone",
      "cart",
      "total"
    ]
  }
}
```

---

### 12. Acción: Verificar Stock

```json
{
  "id": "node_verify_stock",
  "type": "action",
  "name": "Verificar Stock",
  "config": {
    "actionType": "check_stock",
    "params": {
      "cart": "{{context.cart}}"
    },
    "onSuccess": "edge_to_create_order",
    "onError": "edge_to_out_of_stock"
  }
}
```

---

### 13. Acción: Crear Orden en DB

```json
{
  "id": "node_create_order",
  "type": "action",
  "name": "Crear Orden",
  "config": {
    "actionType": "create_database_record",
    "params": {
      "table": "orders",
      "data": {
        "customerName": "{{context.field_name}}",
        "email": "{{context.field_email}}",
        "phone": "{{context.field_phone}}",
        "deliveryMethod": "{{context.deliveryMethod}}",
        "address": {
          "street": "{{context.field_street}}",
          "floor": "{{context.field_floor}}",
          "neighborhood": "{{context.field_neighborhood}}",
          "city": "{{context.field_city}}",
          "postalCode": "{{context.field_postal_code}}",
          "notes": "{{context.field_notes}}"
        },
        "items": "{{context.cart}}",
        "subtotal": "{{context.subtotal}}",
        "shippingCost": "{{context.shippingCost}}",
        "total": "{{context.total}}",
        "status": "pending",
        "createdAt": "{{now()}}"
      }
    },
    "onSuccess": "edge_to_send_email",
    "onError": "edge_to_error"
  }
}
```

---

### 14. Acción: Enviar Email de Confirmación

```json
{
  "id": "node_send_email",
  "type": "action",
  "name": "Enviar Email",
  "config": {
    "actionType": "send_email",
    "params": {
      "to": "{{context.field_email}}",
      "subject": "¡Pedido confirmado! #{{context.orderId}}",
      "template": "order_confirmation",
      "data": {
        "customerName": "{{context.field_name}}",
        "orderNumber": "{{context.orderId}}",
        "items": "{{context.cart}}",
        "total": "{{context.total}}",
        "deliveryMethod": "{{context.deliveryMethod}}",
        "estimatedTime": "45-60 minutos"
      }
    },
    "retryPolicy": {
      "maxRetries": 3,
      "backoff": "exponential"
    },
    "onSuccess": "edge_to_send_sms",
    "onError": "edge_to_end"
  }
}
```

---

### 15. Acción: Enviar SMS

```json
{
  "id": "node_send_sms",
  "type": "action",
  "name": "Enviar SMS",
  "config": {
    "actionType": "send_sms",
    "params": {
      "to": "{{context.field_phone}}",
      "message": "¡Pedido confirmado! Tu orden #{{context.orderId}} llegará en 45-60 min. Gracias por tu compra!"
    },
    "onSuccess": "edge_to_end",
    "onError": "edge_to_end"
  }
}
```

---

### 16. Nodo Final: Orden Confirmada

```json
{
  "id": "node_end_success",
  "type": "end",
  "name": "Pedido Confirmado",
  "config": {
    "status": "completed",
    "message": "¡Gracias por tu pedido! 🎉\n\nNúmero de orden: {{context.orderId}}\nTotal: ${{context.total}}\n\nRecibirás un email de confirmación en breve.",
    "finalActions": []
  }
}
```

---

## 🎨 Estados del Pedido

Durante la ejecución, el contexto acumula datos:

```javascript
{
  // Selección de productos
  "selectedProduct": { "productId": "prod_001", "name": "Margherita", "price": 1200 },
  "quantity": 2,
  "cart": [
    { "product": {...}, "quantity": 2, "subtotal": 2400 }
  ],

  // Datos del cliente
  "field_name": "Juan Pérez",
  "field_email": "juan@example.com",
  "field_phone": "+54 9 11 1234-5678",

  // Entrega
  "deliveryMethod": "delivery",
  "field_street": "Av. Corrientes 1234",
  "field_neighborhood": "Almagro",
  "field_city": "Buenos Aires",
  "field_postal_code": "1414",

  // Cálculos
  "subtotal": 2400,
  "shippingCost": 300,
  "total": 2700,

  // Orden creada
  "orderId": "ORD-20250115-001"
}
```

---

## 📊 Métricas y Analytics

Datos útiles a trackear:
- Tiempo promedio de pedido
- Tasa de abandono por nodo
- Productos más pedidos
- Ticket promedio
- Pedidos que requieren revisión manual (%)
- Tasa de aprobación vs rechazo

---

## 🔄 Extensiones Posibles

1. **Cupones de descuento**
   - Agregar nodo Form para código de cupón
   - Action para validar cupón
   - Modificar cálculo de total

2. **Métodos de pago**
   - Agregar Chatbot para seleccionar método
   - Integrar con pasarelas (MercadoPago, Stripe)

3. **Tracking del pedido**
   - Flujo separado para consultar estado
   - Actions para actualizar estado (cocina → envío → entregado)

4. **Programa de fidelidad**
   - Validar si cliente tiene puntos
   - Aplicar descuentos automáticos

---

**Última actualización**: 2025-12-27
**Caso de uso**: Ecommerce / Delivery con FlowEngine

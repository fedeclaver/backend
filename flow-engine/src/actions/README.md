# actions/ - Action Handlers

Esta carpeta contiene los handlers de acciones que se ejecutan en nodos de tipo `action`.

## 🎯 Responsabilidad

Los action handlers:
- Ejecutan operaciones concretas (enviar email, crear registro, etc)
- Son **extensibles** - agregar nuevos handlers no requiere modificar el core
- Reciben params y context, retornan resultado
- Pueden fallar y reintentarse

## 📁 Archivos a Crear

```
/actions
 ├── index.js                     # Registro de actions
 ├── email.actions.js             # send_email
 ├── sms.actions.js               # send_sms
 ├── database.actions.js          # create_record, update_record
 ├── http.actions.js              # call_api, call_webhook
 ├── calculation.actions.js       # calculate, format
 ├── logging.actions.js           # log
 └── custom/                      # Acciones custom del negocio
     ├── ecommerce.actions.js     # calculate_order_total, check_stock
     └── ticketing.actions.js     # categorize_ticket, assign_to_agent
```

---

## 🏗️ Estructura de un Action Handler

Cada handler es una función async:

```javascript
/**
 * @param {object} params - Parámetros configurados en el nodo (con templating resuelto)
 * @param {object} context - Context de la instancia
 * @returns {Promise<object>} - Resultado de la acción
 */
async function actionHandler(params, context) {
  // 1. Validar params
  // 2. Ejecutar lógica
  // 3. Retornar resultado
  // 4. Lanzar error si falla
}
```

---

## 📝 Ejemplo: email.actions.js

```javascript
const nodemailer = require('nodemailer');

/**
 * Envía un email via SMTP
 *
 * Params esperados:
 * - to: string (email destino)
 * - subject: string
 * - body: string (opcional)
 * - template: string (opcional, nombre del template)
 * - data: object (opcional, datos para el template)
 *
 * Returns:
 * - { success: true, messageId: string }
 */
async function send_email(params, context) {
  // Validar params requeridos
  if (!params.to) {
    throw new Error('send_email: "to" parameter is required');
  }
  if (!params.subject) {
    throw new Error('send_email: "subject" parameter is required');
  }

  // Configurar transporter (usar config de .env)
  const transporter = nodemailer.createTransport({
    host: process.env.SMTP_HOST,
    port: process.env.SMTP_PORT,
    auth: {
      user: process.env.SMTP_USER,
      pass: process.env.SMTP_PASS
    }
  });

  // Generar cuerpo del email
  let html;
  if (params.template) {
    // Renderizar template
    html = await renderEmailTemplate(params.template, params.data);
  } else {
    html = params.body || '';
  }

  // Enviar email
  try {
    const info = await transporter.sendMail({
      from: process.env.SMTP_FROM,
      to: params.to,
      subject: params.subject,
      html
    });

    console.log('Email sent:', info.messageId);

    return {
      success: true,
      messageId: info.messageId,
      to: params.to
    };

  } catch (error) {
    console.error('Error sending email:', error);
    throw new Error(`Failed to send email: ${error.message}`);
  }
}

/**
 * Helper: renderiza un template de email
 */
async function renderEmailTemplate(templateName, data) {
  // Cargar template desde /templates/email/{templateName}.html
  // Reemplazar variables con data
  // Usar librería como Handlebars, Pug, etc
  const template = await loadTemplate(templateName);
  return template(data);
}

module.exports = {
  send_email
};
```

---

## 📝 Ejemplo: database.actions.js

```javascript
/**
 * Crea un registro en la base de datos
 *
 * Params esperados:
 * - table: string (nombre de la tabla)
 * - data: object (datos a insertar)
 *
 * Returns:
 * - { success: true, id: string }
 */
async function create_database_record(params, context) {
  if (!params.table) {
    throw new Error('create_database_record: "table" is required');
  }
  if (!params.data) {
    throw new Error('create_database_record: "data" is required');
  }

  // Usar ORM o query builder (Sequelize, Knex, etc)
  const db = require('../db'); // Conexión a DB

  try {
    const result = await db(params.table).insert(params.data);

    return {
      success: true,
      id: result.id,
      table: params.table
    };

  } catch (error) {
    throw new Error(`Database insert failed: ${error.message}`);
  }
}

/**
 * Actualiza un registro en la base de datos
 *
 * Params esperados:
 * - table: string
 * - where: object (condiciones)
 * - data: object (datos a actualizar)
 *
 * Returns:
 * - { success: true, updated: number }
 */
async function update_database_record(params, context) {
  if (!params.table || !params.where || !params.data) {
    throw new Error('update_database_record: missing required params');
  }

  const db = require('../db');

  try {
    const result = await db(params.table)
      .where(params.where)
      .update(params.data);

    return {
      success: true,
      updated: result
    };

  } catch (error) {
    throw new Error(`Database update failed: ${error.message}`);
  }
}

module.exports = {
  create_database_record,
  update_database_record
};
```

---

## 📝 Ejemplo: http.actions.js

```javascript
const axios = require('axios');

/**
 * Llama a una API externa
 *
 * Params esperados:
 * - url: string
 * - method: string (GET, POST, etc)
 * - headers: object (opcional)
 * - body: object (opcional)
 * - timeout: number (opcional)
 *
 * Returns:
 * - { success: true, status: number, data: any }
 */
async function call_api(params, context) {
  if (!params.url) {
    throw new Error('call_api: "url" is required');
  }

  const method = params.method || 'GET';
  const timeout = params.timeout || 10000;

  try {
    const response = await axios({
      url: params.url,
      method,
      headers: params.headers || {},
      data: params.body,
      timeout
    });

    return {
      success: true,
      status: response.status,
      data: response.data
    };

  } catch (error) {
    if (error.response) {
      // API respondió con error
      throw new Error(
        `API error: ${error.response.status} ${error.response.statusText}`
      );
    } else {
      // Error de red
      throw new Error(`API request failed: ${error.message}`);
    }
  }
}

module.exports = {
  call_api
};
```

---

## 📝 Ejemplo: calculation.actions.js

```javascript
/**
 * Calcula total de orden (ecommerce)
 *
 * Params esperados:
 * - productPrice: number
 * - quantity: number
 * - deliveryMethod: string ('delivery' | 'pickup')
 * - postalCode: string (opcional)
 *
 * Returns:
 * - { subtotal, shippingCost, total }
 */
async function calculate_order_total(params, context) {
  const { productPrice, quantity, deliveryMethod, postalCode } = params;

  // Calcular subtotal
  const subtotal = productPrice * quantity;

  // Calcular costo de envío
  let shippingCost = 0;
  if (deliveryMethod === 'delivery') {
    shippingCost = calculateShippingCost(postalCode);
  }

  // Total
  const total = subtotal + shippingCost;

  return {
    subtotal,
    shippingCost,
    total
  };
}

/**
 * Helper: calcula costo de envío según código postal
 */
function calculateShippingCost(postalCode) {
  // Lógica de negocio
  // Puede consultar API externa, tabla de precios, etc

  // Ejemplo simplificado
  const firstDigit = parseInt(postalCode[0]);

  if (firstDigit <= 2) {
    return 500; // CABA
  } else if (firstDigit <= 5) {
    return 800; // GBA
  } else {
    return 1200; // Interior
  }
}

module.exports = {
  calculate_order_total
};
```

---

## 🔧 Registro de Actions (index.js)

```javascript
/**
 * Registro centralizado de todas las acciones
 */

const emailActions = require('./email.actions');
const smsActions = require('./sms.actions');
const databaseActions = require('./database.actions');
const httpActions = require('./http.actions');
const calculationActions = require('./calculation.actions');
const loggingActions = require('./logging.actions');

// Custom actions
const ecommerceActions = require('./custom/ecommerce.actions');
const ticketingActions = require('./custom/ticketing.actions');

/**
 * Mapa de action handlers
 */
const actionHandlers = {
  // Email
  send_email: emailActions.send_email,

  // SMS
  send_sms: smsActions.send_sms,

  // Database
  create_database_record: databaseActions.create_database_record,
  update_database_record: databaseActions.update_database_record,

  // HTTP
  call_api: httpActions.call_api,
  call_webhook: httpActions.call_webhook,

  // Calculations
  calculate: calculationActions.calculate,

  // Logging
  log: loggingActions.log,

  // Custom - Ecommerce
  calculate_order_total: ecommerceActions.calculate_order_total,
  check_stock: ecommerceActions.check_stock,

  // Custom - Ticketing
  categorize_ticket: ticketingActions.categorize_ticket,
  assign_to_agent: ticketingActions.assign_to_agent
};

/**
 * Obtiene un action handler
 * @param {string} actionType
 * @returns {Function}
 */
function getActionHandler(actionType) {
  const handler = actionHandlers[actionType];

  if (!handler) {
    throw new Error(`Action handler '${actionType}' not found`);
  }

  return handler;
}

/**
 * Lista todos los action types disponibles
 * @returns {string[]}
 */
function listActionTypes() {
  return Object.keys(actionHandlers);
}

/**
 * Registra un nuevo action handler (extensibilidad)
 * @param {string} actionType
 * @param {Function} handler
 */
function registerActionHandler(actionType, handler) {
  if (actionHandlers[actionType]) {
    console.warn(`Overwriting existing handler for '${actionType}'`);
  }

  actionHandlers[actionType] = handler;
}

module.exports = {
  getActionHandler,
  listActionTypes,
  registerActionHandler
};
```

---

## 🧪 Testing de Actions

Testear actions en aislamiento:

```javascript
// __tests__/actions/email.actions.test.js

const { send_email } = require('../../actions/email.actions');

describe('send_email action', () => {
  it('should send email successfully', async () => {
    const params = {
      to: 'test@example.com',
      subject: 'Test Email',
      body: '<p>This is a test</p>'
    };

    const context = {};

    const result = await send_email(params, context);

    expect(result.success).toBe(true);
    expect(result.to).toBe('test@example.com');
  });

  it('should throw error if "to" is missing', async () => {
    const params = {
      subject: 'Test'
    };

    await expect(send_email(params, {})).rejects.toThrow(
      'send_email: "to" parameter is required'
    );
  });
});
```

---

## 🔐 Seguridad

### Validación de Params

Siempre validar inputs:
```javascript
if (!params.url || typeof params.url !== 'string') {
  throw new Error('Invalid URL parameter');
}

// Validar URL es segura
if (!params.url.startsWith('https://')) {
  throw new Error('Only HTTPS URLs are allowed');
}
```

### Límites

Aplicar límites para prevenir abuso:
```javascript
// Timeout en llamadas HTTP
const timeout = Math.min(params.timeout || 10000, 30000); // Max 30s

// Limitar tamaño de archivos
if (params.fileSize > 10 * 1024 * 1024) { // 10MB
  throw new Error('File too large');
}
```

### Sanitización

Sanitizar datos antes de guardar:
```javascript
const sanitized = {
  email: sanitizeEmail(params.email),
  phone: sanitizePhone(params.phone)
};
```

---

## 📊 Observabilidad

Loguear todas las acciones:

```javascript
async function send_email(params, context) {
  console.log('[ACTION] send_email started', {
    to: params.to,
    subject: params.subject
  });

  try {
    const result = await sendEmailLogic(params);

    console.log('[ACTION] send_email completed', {
      messageId: result.messageId
    });

    return result;

  } catch (error) {
    console.error('[ACTION] send_email failed', {
      error: error.message,
      to: params.to
    });

    throw error;
  }
}
```

---

## 🔗 Referencias

- `/docs/concepts.md` - Concepto de Actions
- `/docs/execution-model.md` - Cómo se ejecutan las actions

---

**Última actualización**: 2025-12-27

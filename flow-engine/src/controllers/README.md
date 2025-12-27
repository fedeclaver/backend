# controllers/ - Controladores REST

Esta carpeta contiene los controladores que manejan los endpoints de la API REST.

## 🎯 Responsabilidad

Los controladores deben:
- Validar requests (usar schemas)
- Llamar a services
- Formatear responses
- Manejar errores de forma consistente

**NO deben**:
- Contener lógica de negocio
- Acceder directamente a la base de datos
- Ejecutar acciones complejas

## 📁 Archivos a Crear

```
/controllers
 ├── flows.controller.js        # CRUD de flows
 ├── instances.controller.js    # Gestión de instancias
 ├── actions.controller.js      # Listado y test de acciones
 ├── groups.controller.js       # Gestión de grupos
 ├── admin.controller.js        # Endpoints de admin
 └── webhooks.controller.js     # Gestión de webhooks (opcional)
```

## 📝 Ejemplo de Estructura

```javascript
// flows.controller.js

const flowService = require('../services/flow.service');
const { FlowSchema } = require('../models/Flow');

/**
 * GET /flows
 * Listar flows
 */
async function listFlows(req, res) {
  try {
    const { page = 1, limit = 20, category, status } = req.query;

    const result = await flowService.listFlows({
      page: parseInt(page),
      limit: parseInt(limit),
      category,
      status
    });

    res.json({
      success: true,
      data: result,
      meta: {
        timestamp: new Date().toISOString(),
        version: '1.0.0'
      }
    });

  } catch (error) {
    res.status(500).json({
      success: false,
      error: {
        code: 'INTERNAL_ERROR',
        message: error.message
      }
    });
  }
}

/**
 * POST /flows
 * Crear flow
 */
async function createFlow(req, res) {
  try {
    // Validar
    const validatedFlow = FlowSchema.parse(req.body);

    // Crear
    const flow = await flowService.createFlow(validatedFlow);

    res.status(201).json({
      success: true,
      data: { flow }
    });

  } catch (error) {
    if (error.name === 'ZodError') {
      return res.status(400).json({
        success: false,
        error: {
          code: 'VALIDATION_ERROR',
          message: 'Flow validation failed',
          details: error.errors
        }
      });
    }

    res.status(500).json({
      success: false,
      error: {
        code: 'INTERNAL_ERROR',
        message: error.message
      }
    });
  }
}

module.exports = {
  listFlows,
  createFlow,
  // ... otros métodos
};
```

## 🔐 Middleware

Aplicar middleware apropiado:
- **Autenticación**: Verificar JWT
- **Autorización**: Verificar permisos
- **Validación**: Validar body/query/params
- **Rate limiting**: Limitar requests

## 📊 Response Format

Siempre usar formato consistente:

**Success**:
```json
{
  "success": true,
  "data": { },
  "meta": {
    "timestamp": "...",
    "version": "1.0.0"
  }
}
```

**Error**:
```json
{
  "success": false,
  "error": {
    "code": "ERROR_CODE",
    "message": "...",
    "details": { }
  }
}
```

## 🔗 Referencias

- `/api/routes.md` - Definición de rutas
- `/api/contracts.md` - Contratos request/response

---

**Última actualización**: 2025-12-27

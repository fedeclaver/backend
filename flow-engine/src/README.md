# src/ - Código Fuente

Esta carpeta contendrá todo el código de implementación de FlowEngine.

## 📂 Estructura

```
/src
 ├── controllers/       # Controladores REST (endpoints)
 ├── services/          # Lógica de negocio del motor
 ├── models/            # Modelos de datos (Flow, Instance, etc)
 └── actions/           # Handlers de acciones (send_email, etc)
```

## 🚀 Orden de Implementación Recomendado

1. **models/** - Definir modelos de datos
2. **services/storage/** - Implementar storage layer (empezar con JSON)
3. **services/execution-engine.js** - Motor de ejecución core
4. **services/node-handlers/** - Handlers por tipo de nodo
5. **actions/** - Handlers de acciones
6. **controllers/** - Endpoints REST
7. **middleware/** - Validaciones, auth, etc
8. **tests/** - Tests unitarios e integración

## 📝 Notas Importantes

- **NO hardcodear reglas de negocio** - Todo debe ser configurable
- **Validar todos los inputs** - Usar schemas (Zod, Joi)
- **Loguear todas las operaciones críticas** - Para debugging
- **Código stateless** - El motor no mantiene estado en memoria
- **Testing exhaustivo** - Especialmente el motor de ejecución

## 🔗 Referencias

Antes de implementar, leer:
- `/docs/execution-model.md` - Cómo funciona el motor
- `/docs/flow-model.md` - Estructura de datos
- `/api/contracts.md` - Contratos de API
- `/data/flow-example.json` - Ejemplo de flujo

---

**Última actualización**: 2025-12-27

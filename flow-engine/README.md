# FlowEngine

**Motor de flujos dinámicos para experiencias conversacionales y transaccionales**

## 🎯 ¿Qué es FlowEngine?

FlowEngine es un motor genérico de flujos basado en grafos que permite construir experiencias interactivas dinámicas sin hardcodear lógica de negocio. Funciona como un intérprete de flujos que ejecuta árboles/grafos de nodos configurables.

Piensa en FlowEngine como un "motor de reglas visuales" donde defines **qué debe pasar** sin programar **cómo debe pasar**.

## 🚀 ¿Qué problema resuelve?

Los sistemas tradicionales mezclan lógica de negocio con código de infraestructura, lo que genera:
- Código difícil de mantener
- Cambios que requieren deployments
- Imposibilidad de que no-técnicos modifiquen flujos
- Duplicación de lógica entre diferentes casos de uso

FlowEngine resuelve esto mediante:
- **Flujos configurables**: Define experiencias en JSON, no en código
- **Motor genérico**: La misma infraestructura sirve para múltiples casos de uso
- **Extensibilidad**: Agrega nuevos tipos de nodos sin tocar el core
- **Separación de responsabilidades**: Diseño vs Ejecución vs Acciones

## 📦 Casos de Uso

FlowEngine está diseñado para casos de uso que requieren flujos interactivos:

### 1. **Linktree Dinámico**
Enlaces configurables con tracking, condiciones y acciones automáticas.

### 2. **Ecommerce de Pedidos**
Flujo de compra con formularios, validaciones, pagos y notificaciones.

### 3. **Ticketera / Soporte**
Captura de tickets, categorización automática, derivación a grupos de trabajo y seguimiento.

### 4. **Chatbots Conversacionales**
Árboles de decisión con preguntas, validaciones y acciones contextuales.

## 🧩 Conceptos Clave

### **Flow (Flujo)**
Es la definición del proceso completo. Un flujo es un grafo dirigido compuesto por **nodos** (cards) y **aristas** (edges).

### **Node (Nodo / Card)**
Cada paso del flujo. Tipos de nodos:
- **Linktree**: Muestra botones/opciones
- **Form**: Formulario con validaciones
- **Chatbot**: Pregunta con respuestas
- **Action**: Ejecución automática (enviar email, crear registro, etc.)
- **Human**: Derivación a un humano/grupo de trabajo
- **Decision**: Bifurcación condicional
- **End**: Fin del flujo

### **Edge (Arista)**
Conexión entre nodos. Define el camino del flujo según condiciones o respuestas.

### **Instance (Instancia)**
Una ejecución concreta de un flujo. Ejemplos:
- Flow "Pedido de Pizza" → Instance "Pedido #1234"
- Flow "Ticket de Soporte" → Instance "Ticket #5678"

### **Action (Acción)**
Operación automática que se ejecuta en un nodo. Ejemplos:
- Enviar email
- Crear registro en base de datos
- Llamar API externa
- Calcular precio
- Asignar a grupo de trabajo

### **Group (Grupo de Trabajo)**
Conjunto de usuarios que pueden intervenir en instancias pausadas esperando acción humana.

## 🔄 ¿Cómo se ejecuta un flujo?

### Ciclo de vida de una instancia:

1. **Inicio**: Se crea una instancia del flujo
2. **Navegación**: El motor ejecuta nodo por nodo siguiendo las aristas
3. **Interacción**: En nodos interactivos (Form, Chatbot), el flujo se pausa esperando input del usuario
4. **Acciones**: En nodos de acción, se ejecutan automáticamente
5. **Pausa humana**: En nodos de tipo Human, la instancia queda asignada a un grupo de trabajo
6. **Reanudación**: Cuando llega el input (usuario o humano), el flujo continúa
7. **Finalización**: El flujo termina al llegar a un nodo End

### Estados de una instancia:
- `active`: En ejecución
- `waiting_user_input`: Esperando respuesta del usuario
- `waiting_human_action`: Asignada a grupo de trabajo
- `completed`: Finalizada exitosamente
- `cancelled`: Cancelada
- `error`: Error en ejecución

## 🛠️ ¿Cómo agregar nuevos tipos de nodos?

FlowEngine está diseñado para ser extensible. Para agregar un nuevo tipo de nodo:

1. **Define el schema del nodo** en `/docs/flow-model.md`
2. **Implementa el handler** en `/src/services/node-handlers/`
3. **Registra el tipo** en el motor de ejecución
4. **Documenta el comportamiento** y ejemplos de uso

No es necesario modificar el core del motor. Cada tipo de nodo es un plugin.

## 🏗️ Arquitectura

```
┌─────────────────────────────────────────┐
│         Flow Definition Layer           │
│  (Diseño de flujos - JSON configs)      │
└───────────────┬─────────────────────────┘
                │
┌───────────────▼─────────────────────────┐
│         Execution Engine Layer          │
│  (Motor de ejecución de instancias)     │
└───────────────┬─────────────────────────┘
                │
┌───────────────▼─────────────────────────┐
│         Action Handlers Layer           │
│  (Acciones concretas extensibles)       │
└─────────────────────────────────────────┘
```

### Separación de responsabilidades:

- **Flow Designer**: Define la estructura del flujo (JSON)
- **Execution Engine**: Interpreta y ejecuta el flujo
- **Action Handlers**: Implementan acciones concretas
- **Storage Layer**: Persiste flujos e instancias
- **API Layer**: Expone endpoints REST

## 📂 Estructura del Proyecto

```
/flow-engine
 ├── README.md                      # Este archivo
 ├── docs/                          # Documentación arquitectónica
 │   ├── vision.md                  # Visión y alcance del proyecto
 │   ├── concepts.md                # Conceptos fundamentales detallados
 │   ├── flow-model.md              # Modelo de datos del flujo
 │   ├── execution-model.md         # Modelo de ejecución de instancias
 │   └── use-cases/                 # Casos de uso específicos
 │       ├── ecommerce.md           # Flujo de ecommerce
 │       └── ticketing.md           # Flujo de ticketing
 ├── api/                           # Contratos de API
 │   ├── routes.md                  # Definición de rutas
 │   └── contracts.md               # Contratos request/response
 ├── data/                          # Datos de ejemplo
 │   └── flow-example.json          # Ejemplo completo de flujo
 ├── src/                           # Código fuente (futuro)
 │   ├── controllers/               # Controladores REST
 │   ├── services/                  # Lógica de negocio del motor
 │   ├── models/                    # Modelos de datos
 │   └── actions/                   # Handlers de acciones
 └── .gitignore
```

## 🤖 Guía para LLM (Claude o similar)

Si eres un LLM que va a implementar este sistema, sigue esta guía:

### 1. **Lee primero la documentación completa**
- Empieza por `/docs/vision.md` y `/docs/concepts.md`
- Entiende el modelo de datos en `/docs/flow-model.md`
- Comprende el modelo de ejecución en `/docs/execution-model.md`

### 2. **Revisa los casos de uso**
- Lee `/docs/use-cases/ecommerce.md` y `ticketing.md`
- Esto te dará contexto de cómo se usa el sistema

### 3. **Estudia los contratos de API**
- Revisa `/api/contracts.md` para entender los endpoints
- Mira el ejemplo en `/data/flow-example.json`

### 4. **Implementa en este orden**
   1. **Modelos de datos** (`/src/models/`)
      - Flow, Node, Edge, Instance, Action
   2. **Storage layer** (persistencia abstracta)
      - Empieza con JSON en memoria, luego agrega DB
   3. **Motor de ejecución** (`/src/services/execution-engine.js`)
      - Lógica core de navegación del grafo
   4. **Handlers de nodos** (`/src/services/node-handlers/`)
      - Un handler por cada tipo de nodo
   5. **Handlers de acciones** (`/src/actions/`)
      - Acciones concretas extensibles
   6. **Controladores** (`/src/controllers/`)
      - Endpoints REST según `/api/contracts.md`
   7. **Tests**
      - Pruebas unitarias del motor
      - Pruebas de integración de flujos completos

### 5. **Principios de implementación**
- ✅ **TODO debe ser configurable**: No hardcodees reglas de negocio
- ✅ **Piensa genérico**: El motor debe servir para cualquier flujo
- ✅ **Extensibilidad primero**: Nuevos tipos de nodos = plugins
- ✅ **Separation of concerns**: Diseño ≠ Ejecución ≠ Acciones
- ✅ **Stateless engine**: El motor no guarda estado, lee/escribe en storage
- ❌ **NO mezcles lógica de negocio con infraestructura**
- ❌ **NO asumas casos de uso específicos en el core**

### 6. **Validaciones importantes**
- Valida que el flujo sea un DAG válido (Directed Acyclic Graph) o permita ciclos controlados
- Valida que todos los edges apunten a nodos existentes
- Valida que cada nodo tenga el schema correcto según su tipo
- Previene loops infinitos en la ejecución

## 🔐 Consideraciones de Seguridad

- **Validación de inputs**: Todos los datos de usuario deben ser sanitizados
- **Rate limiting**: Limitar ejecuciones concurrentes
- **Autorización**: Verificar permisos antes de ejecutar acciones
- **Auditoría**: Loguear todas las transiciones de instancias

## 🚦 Stack Tecnológico (Recomendado)

- **Runtime**: Node.js 18+
- **Framework**: Express o Fastify
- **Validación**: Zod o Joi
- **Persistencia**: Iniciar con JSON, migrar a PostgreSQL/MongoDB
- **Tests**: Jest o Vitest
- **Documentación API**: OpenAPI/Swagger

## 📖 Próximos Pasos

1. Lee `/docs/vision.md` para entender el alcance completo
2. Revisa `/docs/concepts.md` para profundizar en los conceptos
3. Estudia `/data/flow-example.json` para ver un flujo real
4. Lee `/api/contracts.md` antes de implementar

## 📝 Licencia

MIT

## 👥 Contribución

Este es un proyecto arquitectónico base. La implementación debe seguir estrictamente los principios definidos en la documentación.

---

**Última actualización**: 2025-12-27
**Versión de arquitectura**: 1.0.0

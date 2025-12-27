# Visión de FlowEngine

## 🎯 Propósito del Proyecto

FlowEngine nace de la necesidad de construir experiencias interactivas complejas sin tener que programar cada caso de uso desde cero. La visión es crear un **motor universal de flujos** que funcione como infraestructura compartida para múltiples aplicaciones.

## 🌟 Filosofía de Diseño

### 1. **Configuración sobre Código**
En lugar de escribir código para cada flujo, FlowEngine permite definir experiencias completas mediante archivos JSON. El motor interpreta estas definiciones y las ejecuta.

**Analogía**: Piensa en FlowEngine como un "intérprete de lenguaje de flujos", similar a cómo un browser interpreta HTML en lugar de requerir código compilado para cada página.

### 2. **Genérico por Diseño**
No es un sistema de ecommerce ni de ticketing. Es un motor que puede convertirse en cualquiera de esos sistemas mediante configuración.

**Principio**: Si necesitas agregar un `if` específico de negocio en el core, estás violando el diseño. Las reglas de negocio van en la configuración del flujo, no en el motor.

### 3. **Extensible sin Modificación**
Agregar nuevas capacidades (tipos de nodos, acciones, validaciones) no requiere modificar el core del motor. Todo se agrega como plugins/handlers.

**Patrón**: Open/Closed Principle - abierto a extensión, cerrado a modificación.

## 🚀 Casos de Uso Target

### **Primarios**

1. **Linktree Inteligente**
   - Enlaces dinámicos con reglas
   - Tracking de interacciones
   - Personalización por usuario
   - Acciones automáticas (leads, analytics)

2. **Ecommerce de Pedidos**
   - Catálogo dinámico
   - Formularios de pedido
   - Cálculo de precios
   - Estados de orden
   - Notificaciones automatizadas

3. **Ticketera de Soporte**
   - Captura de tickets
   - Categorización automática
   - Derivación a grupos de trabajo
   - Escalamiento según reglas
   - SLA tracking

### **Secundarios (Habilitados por el diseño)**

- Onboarding de usuarios
- Encuestas dinámicas
- Procesos de aprobación (workflows empresariales)
- Chatbots conversacionales
- Wizards de configuración

## 🏗️ Arquitectura Conceptual

```
┌─────────────────────────────────────────────────────┐
│                    Flow Designer                     │
│         (Interface para crear flujos JSON)           │
└──────────────────┬──────────────────────────────────┘
                   │ produce
                   ▼
         ┌─────────────────────┐
         │   Flow Definition   │
         │    (JSON File)      │
         └─────────┬───────────┘
                   │ es leída por
                   ▼
┌─────────────────────────────────────────────────────┐
│               FlowEngine Core                        │
│  ┌──────────────────────────────────────────────┐  │
│  │         Execution Engine                     │  │
│  │  (Interpreta y ejecuta el grafo)             │  │
│  └────────┬─────────────────────────────────────┘  │
│           │                                          │
│  ┌────────▼──────────┐    ┌──────────────────────┐ │
│  │  Node Handlers    │    │  Action Handlers     │ │
│  │  (Linktree,Form,  │    │  (Email,DB,API,      │ │
│  │   Chatbot,etc)    │    │   Calculations)      │ │
│  └───────────────────┘    └──────────────────────┘ │
└──────────────────┬──────────────────────────────────┘
                   │
                   ▼
         ┌─────────────────────┐
         │   Storage Layer     │
         │ (Flows + Instances) │
         └─────────────────────┘
```

## 🎭 Separación de Responsabilidades

### **Layer 1: Flow Definition (Diseño)**
- **Responsabilidad**: Definir QUÉ debe pasar
- **Formato**: JSON
- **Creado por**: Configuradores, administradores de negocio
- **Ejemplos**:
  - "Cuando usuario elige 'Pizza', mostrar formulario de dirección"
  - "Si total > $100, aplicar descuento del 10%"

### **Layer 2: Execution Engine (Motor)**
- **Responsabilidad**: Interpretar y ejecutar el flujo
- **Lógica**: Navegación del grafo, gestión de estado, transiciones
- **Características**:
  - Stateless (lee estado de storage, ejecuta, escribe)
  - Agnóstico de dominio
  - Validador de integridad del flujo

### **Layer 3: Action Handlers (Implementación)**
- **Responsabilidad**: Ejecutar acciones concretas
- **Lógica**: Integraciones con sistemas externos
- **Ejemplos**:
  - Handler de "send_email" → llama a servicio SMTP
  - Handler de "create_order" → inserta en DB
  - Handler de "calculate_shipping" → llama API de logística

### **Layer 4: Storage (Persistencia)**
- **Responsabilidad**: Guardar flujos e instancias
- **Implementación**: Abstracta (JSON, SQL, NoSQL)
- **Garantías**: Atomicidad, historial, auditoría

## 🔄 Ciclo de Vida Completo

### **1. Diseño del Flujo**
```
Administrador → Diseña flujo en UI
              → Exporta JSON
              → Valida estructura
              → Guarda en Storage
```

### **2. Ejecución de Instancia**
```
Usuario/Sistema → Inicia instancia de flujo
                → Engine lee definición
                → Navega nodo por nodo
                → Ejecuta acciones
                → Pausa en interacciones
                → Resume al recibir input
                → Finaliza en nodo End
```

### **3. Intervención Humana (opcional)**
```
Instancia pausada → Asignada a grupo
                  → Humano interviene
                  → Registra acción
                  → Flujo continúa automáticamente
```

## 🧩 Componentes Clave

### **Flow**
Plantilla del proceso. Inmutable una vez en uso (versionado).

### **Instance**
Ejecución específica del Flow. Mutable, con estado propio.

### **Context**
Datos acumulados durante la ejecución (respuestas, cálculos, variables).

### **Node**
Unidad mínima de lógica en el flujo.

### **Edge**
Conexión entre nodos con condiciones opcionales.

### **Action**
Operación ejecutable (automática o manual).

## 📊 Modelo Mental

Piensa en FlowEngine como:

```
Flujo = Programa (JavaScript)
Instancia = Ejecución del programa (proceso en runtime)
Nodo = Función
Edge = Llamada a función
Context = Variables en scope
Action = Side effect (API call, DB write)
```

## 🎯 Objetivos del Sistema

### **Funcionales**
- ✅ Ejecutar flujos complejos con múltiples bifurcaciones
- ✅ Soportar interacciones síncronas (formularios) y asíncronas (derivación a humanos)
- ✅ Mantener historial completo de ejecución
- ✅ Permitir pausar, reanudar, cancelar instancias
- ✅ Validar integridad de flujos antes de ejecutar

### **No Funcionales**
- ✅ **Extensibilidad**: Agregar nuevos tipos de nodos sin tocar el core
- ✅ **Rendimiento**: Ejecutar instancias concurrentes eficientemente
- ✅ **Resiliencia**: Recuperar instancias en caso de fallo
- ✅ **Observabilidad**: Loguear cada transición para debugging
- ✅ **Simplicidad**: API clara y predecible

## 🚫 Anti-Patrones a Evitar

### ❌ **Hardcodear lógica de negocio en el motor**
```javascript
// MAL ❌
if (flowType === 'ecommerce' && total > 100) {
  applyDiscount();
}

// BIEN ✅
// Esto va en la configuración del flujo como un nodo Decision
```

### ❌ **Asumir casos de uso específicos**
```javascript
// MAL ❌
class OrderFlowEngine extends FlowEngine {
  calculateTotal() { ... }
}

// BIEN ✅
// El motor es genérico, calculateTotal es una Action
```

### ❌ **Mezclar definición con ejecución**
```javascript
// MAL ❌
const flow = {
  nodes: [...],
  execute: function() { ... } // ❌ Lógica en la definición
}

// BIEN ✅
const flow = { nodes: [...] } // Solo datos
engine.execute(flow, instanceId) // Motor separado
```

## 🔮 Visión Futura

### **Fase 1: MVP (Actual)**
- Motor básico de ejecución
- Tipos de nodos esenciales (Linktree, Form, Action, Human)
- API REST
- Persistencia en JSON

### **Fase 2: Producción**
- UI de diseño de flujos (drag & drop)
- Persistencia en base de datos
- Versionado de flujos
- Analytics de ejecución
- Webhooks

### **Fase 3: Avanzado**
- Ejecución paralela de ramas
- Integración con sistemas externos (Zapier-like)
- Machine learning para optimización de flujos
- A/B testing de flujos
- Flujos colaborativos multi-usuario

## 💡 Inspiración

FlowEngine se inspira en:
- **Node-RED**: Flujos visuales para IoT
- **n8n / Zapier**: Automatización de workflows
- **BPMN**: Notación de procesos de negocio
- **State Machines**: Máquinas de estados finitos
- **React Flow**: Visualización de grafos

## 🎓 Aprendizajes Clave para el LLM Implementador

1. **El motor NO sabe de pizzas, tickets ni enlaces**: Solo sabe de nodos, edges e instancias.

2. **Toda bifurcación es una condición en un Edge**: No hay lógica de decisión hardcodeada.

3. **Las acciones son plugins**: Cada acción es un handler independiente que se registra.

4. **El estado es externo**: El motor lee, procesa, escribe. No mantiene estado en memoria.

5. **Validación estricta**: Validar flujos antes de ejecutar. Un flujo inválido nunca debe iniciar.

6. **Idempotencia**: Ejecutar el mismo nodo múltiples veces debe ser seguro (o controlado).

7. **Auditoría completa**: Cada transición se loguea para debugging y compliance.

---

**Última actualización**: 2025-12-27
**Autor**: Arquitecto de Software Senior
**Objetivo**: Guiar la implementación de un motor de flujos genérico y extensible

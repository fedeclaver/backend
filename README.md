# E-Commerce Backend API

Backend API REST para plataforma de e-commerce construido con Node.js y Express. Implementa arquitectura escalable con cluster mode para aprovechar múltiples CPUs.

## 🚀 Características

- **Escalabilidad**: Cluster mode con workers para máximo rendimiento
- **Arquitectura MVC**: Organización clara con controllers, services y DAOs
- **Autenticación**: JWT (JSON Web Tokens) para sesiones seguras
- **Base de datos**: MongoDB con Mongoose ODM
- **Email**: Sistema de notificaciones por email
- **Logging**: Log4js para trazabilidad y debugging
- **Vistas**: Templates con Handlebars

## 🛠️ Stack Tecnológico

- **Runtime**: Node.js
- **Framework**: Express.js
- **Base de datos**: MongoDB
- **Autenticación**: JWT
- **Template Engine**: Handlebars
- **Logging**: Log4js
- **Process Management**: Node.js Cluster

## 📦 Instalación
```bash
# Clonar repositorio
git clone https://github.com/fedeclaver/backend.git
cd backend

# Instalar dependencias
npm install

# Configurar variables de entorno
cp .env.example .env
# Editar .env con tus configuraciones

# Iniciar servidor
npm start
```

## ⚙️ Configuración

Crear archivo `.env` basado en `.env.example`:
```env
PORT=8080
MONGODB_URI=mongodb://localhost:27017/ecommerce
JWT_SECRET=your_secret_key
# ... otras configuraciones
```

## 🏗️ Estructura del Proyecto
```
├── controllers/     # Lógica de negocio
├── routes/         # Definición de rutas API
├── services/       # Servicios de aplicación
├── daos/          # Data Access Objects
├── middleware/    # Middlewares personalizados
├── models/        # Modelos de MongoDB
├── views/         # Templates Handlebars
├── public/        # Archivos estáticos
├── utils/         # Utilidades
├── config/        # Configuraciones
├── app.js         # Configuración cluster
└── server.js      # Servidor Express
```

## 🔌 API Endpoints

### Productos
- `GET /api/products` - Listar productos
- `POST /api/products` - Crear producto
- `PUT /api/products/:id` - Actualizar producto
- `DELETE /api/products/:id` - Eliminar producto

### Carrito
- `GET /api/cart` - Ver carrito
- `POST /api/cart` - Agregar al carrito
- `DELETE /api/cart/:id` - Eliminar del carrito

### Autenticación
- `POST /api/auth/login` - Iniciar sesión
- `POST /api/auth/register` - Registrar usuario

## 🚀 Modo Cluster

El servidor utiliza Node.js Cluster para aprovechar todos los núcleos CPU disponibles:
```bash
# Ejecutar en modo cluster (producción)
node app.js

# Ejecutar en modo fork (desarrollo)
node app.js fork
```

## 📝 Licencia

Este proyecto es de código abierto y está disponible bajo la [Licencia MIT](LICENSE).

## 👤 Autor

**Federico Claver**
- LinkedIn: [@fedeclaver](https://www.linkedin.com/in/carlos-federico-claver-8505522a/)
- GitHub: [@fedeclaver](https://github.com/fedeclaver)

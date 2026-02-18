# 🥩 Sistema POS San José Premium - Carnicería

<div align="center">
  <img src="frontend/src/assets/logo-san-jose-full.jpg" alt="San José Premium Logo" width="300"/>
  
  **Sistema de Punto de Venta Profesional para Carnicería**
  
  [![Node.js](https://img.shields.io/badge/Node.js-16+-green.svg)](https://nodejs.org/)
  [![React](https://img.shields.io/badge/React-19-blue.svg)](https://reactjs.org/)
  [![PostgreSQL](https://img.shields.io/badge/PostgreSQL-12+-blue.svg)](https://postgresql.org/)
  [![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
</div>

## 📋 Tabla de Contenidos

- [Descripción General](#-descripción-general)
- [Características Principales](#-características-principales)
- [Arquitectura del Sistema](#-arquitectura-del-sistema)
- [Tecnologías Utilizadas](#-tecnologías-utilizadas)
- [Instalación y Configuración](#-instalación-y-configuración)
- [Uso del Sistema](#-uso-del-sistema)
- [API Documentation](#-api-documentation)
- [Estructura del Proyecto](#-estructura-del-proyecto)
- [Contribución](#-contribución)
- [Licencia](#-licencia)

## 🎯 Descripción General

El **Sistema POS San José Premium** es una solución completa de punto de venta diseñada específicamente para carnicerías y negocios de productos cárnicos. El sistema integra funcionalidades avanzadas como lectura de códigos de barras EAN-13 de básculas DIBAL, gestión de inventario, facturación electrónica y control de ventas.

### 🎪 Características Destacadas

- **🏪 POS Completo**: Sistema de ventas con carrito inteligente y cálculos automáticos
- **⚖️ Integración con Báscula**: Soporte nativo para básculas DIBAL Gama 500 con códigos EAN-13
- **👥 Gestión de Clientes**: Clientes normales y con facturación electrónica
- **📦 Control de Inventario**: Productos por kilo y por unidad con categorización
- **👨‍💼 Gestión de Empleados**: Control de acceso y seguimiento de ventas por empleado
- **📊 Reportes y Estadísticas**: Dashboard con métricas de ventas en tiempo real
- **📱 Diseño Responsive**: Optimizado para tablets y dispositivos táctiles
- **🔒 Seguridad Avanzada**: Autenticación JWT y validaciones en tiempo real
- **🧾 Facturación Electrónica**: Integración con LaFactura.co para envío instantáneo

## 🏗️ Arquitectura del Sistema

```mermaid
graph TB
    A[Frontend React] --> B[API REST Node.js]
    B --> C[Base de Datos PostgreSQL]
    D[Báscula DIBAL] --> E[Códigos EAN-13]
    E --> A
    F[Sistema de Autenticación JWT] --> B
    G[Validaciones en Tiempo Real] --> A
    B --> H[LaFactura.co API]
    H --> I[DIAN Colombia]
    H --> J[Email Cliente]
```

### Componentes Principales

1. **Frontend (React + Bootstrap)**
   - Interfaz de usuario responsive
   - Componentes reutilizables
   - Estado global con Context API
   - Validaciones en tiempo real

2. **Backend (Node.js + Express)**
   - API RESTful
   - Autenticación JWT
   - Validaciones de negocio
   - Integración con báscula

3. **Base de Datos (PostgreSQL)**
   - Esquema normalizado
   - Soft deletes
   - Constraints de integridad
   - Índices optimizados

## 🛠️ Tecnologías Utilizadas

### Frontend
- **React 19** - Framework principal
- **Vite** - Build tool y dev server
- **Bootstrap 5** - Framework CSS
- **React Router DOM** - Navegación
- **Axios** - Cliente HTTP
- **React Hot Toast** - Notificaciones
- **Heroicons** - Iconografía

### Backend
- **Node.js 16+** - Runtime
- **Express 5** - Framework web
- **PostgreSQL** - Base de datos
- **JWT** - Autenticación
- **bcryptjs** - Encriptación
- **express-validator** - Validaciones
- **helmet** - Seguridad
- **cors** - CORS policy

### DevOps y Herramientas
- **nodemon** - Auto-reload en desarrollo
- **ESLint** - Linting
- **dotenv** - Variables de entorno
- **morgan** - Logging HTTP

## 🚀 Instalación y Configuración

### Prerrequisitos

- Node.js 16 o superior
- PostgreSQL 12 o superior
- npm o yarn
- Git

### 1. Clonar el Repositorio

```bash
git clone <url-del-repositorio>
cd proyecto
```

### 2. Configurar Backend

```bash
cd backend

# Instalar dependencias
npm install

# Configurar variables de entorno
cp .env.example .env
```

Editar `.env`:
```env
PORT=3001
NODE_ENV=development
DATABASE_URL=postgresql://usuario:password@localhost:5432/pos_carniceria
JWT_SECRET=tu_jwt_secret_muy_seguro_aqui
JWT_EXPIRES_IN=24h
FRONTEND_URL=http://localhost:3000
```

```bash
# Crear base de datos
createdb pos_carniceria

# Ejecutar esquema
psql pos_carniceria < database/schema.sql

# Iniciar servidor backend
npm run dev
```

### 3. Configurar Frontend

```bash
cd ../frontend

# Instalar dependencias
npm install

# Iniciar servidor frontend
npm run dev
```

### 4. Acceder al Sistema

- **Frontend**: http://localhost:3000
- **Backend API**: http://localhost:3001/api

## 📖 Uso del Sistema

### 🏪 Punto de Venta (POS)

1. **Seleccionar Empleado**: Obligatorio para cada venta
2. **Seleccionar Cliente**: Opcional (cliente ocasional por defecto)
3. **Agregar Productos**: 
   - Búsqueda por nombre
   - Escaneo de código de barras
   - Click directo en producto
4. **Procesar Venta**: Seleccionar método de pago y confirmar

### ⚖️ Integración con Báscula DIBAL

El sistema interpreta automáticamente códigos EAN-13 generados por básculas DIBAL:

**Formato del código**: `PPPPPPWWWWWWC`
- `PPPPPP`: PLU del producto (6 dígitos)
- `WWWWWW`: Peso en gramos (6 dígitos)
- `C`: Dígito de control

**Ejemplo**: `000001001500 7` = PLU 1, 1.5 kg

### 👥 Gestión de Clientes

- **Clientes Normales**: Nombre y teléfono
- **Clientes Electrónicos**: Razón social, NIT, email
- **Validación en Tiempo Real**: Previene duplicados
- **Soft Delete**: Eliminación lógica con posibilidad de restauración

### 📦 Gestión de Productos

- **Productos por Kilo**: Con PLU para báscula
- **Productos por Unidad**: Sin PLU
- **Categorización**: Organización por categorías
- **Precios Dinámicos**: Cálculo automático según peso

## 📚 API Documentation

### Endpoints Principales

#### Autenticación
```http
POST /api/auth/login
POST /api/auth/logout
GET  /api/auth/me
```

#### Productos
```http
GET    /api/products
POST   /api/products
PUT    /api/products/:id
DELETE /api/products/:id
GET    /api/products/search?q=term
```

#### Clientes
```http
GET    /api/clients
POST   /api/clients
PUT    /api/clients/:id
DELETE /api/clients/:id
GET    /api/clients/validate/phone?phone=123456789
```

#### Ventas
```http
GET    /api/sales
POST   /api/sales
GET    /api/sales/:id
PUT    /api/sales/:id/cancel
```

#### Escaneo
```http
POST   /api/scan/barcode
```

### Ejemplo de Uso - Crear Venta

```javascript
const saleData = {
  client_id: 1, // null para cliente ocasional
  employee_id: 1, // obligatorio
  items: [
    {
      product_id: 1,
      quantity: 1.5,
      unit_price: 15000,
      total_price: 22500
    }
  ],
  subtotal: 22500,
  tax_amount: 0, // Sin IVA para productos del campo
  total: 22500,
  payment_method: 'efectivo'
};

const response = await fetch('/api/sales', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': `Bearer ${token}`
  },
  body: JSON.stringify(saleData)
});
```

## 📁 Estructura del Proyecto

```
proyecto/
├── backend/                    # Servidor Node.js
│   ├── src/
│   │   ├── config/            # Configuración DB
│   │   ├── controllers/       # Lógica de negocio
│   │   ├── models/           # Modelos de datos
│   │   ├── routes/           # Rutas API
│   │   ├── middlewares/      # Middlewares
│   │   └── utils/            # Utilidades
│   ├── database/
│   │   └── schema.sql        # Esquema de BD
│   └── package.json
├── frontend/                  # Cliente React
│   ├── src/
│   │   ├── components/       # Componentes React
│   │   ├── pages/           # Páginas principales
│   │   ├── services/        # Servicios API
│   │   ├── context/         # Context API
│   │   └── styles/          # Estilos CSS
│   └── package.json
├── docs/                     # Documentación
├── README.md                 # Este archivo
└── LICENSE                   # Licencia
```

## 🔧 Configuración Avanzada

### Variables de Entorno

#### Backend (.env)
```env
# Servidor
PORT=3001
NODE_ENV=production

# Base de Datos
DATABASE_URL=postgresql://user:pass@localhost:5432/pos_db

# JWT
JWT_SECRET=super_secret_key_here
JWT_EXPIRES_IN=24h

# CORS
FRONTEND_URL=http://localhost:3000
```

#### Frontend (.env)
```env
VITE_API_URL=http://localhost:3001/api
VITE_APP_NAME=San José Premium POS
```

### Configuración de Producción

1. **Backend**:
   ```bash
   npm run build
   npm start
   ```

2. **Frontend**:
   ```bash
   npm run build
   # Servir archivos estáticos con nginx/apache
   ```

## 🌐 Despliegue en Render

### Backend (Web Service)

1. **Crear nuevo Web Service** en Render
2. **Conectar repositorio** de GitHub
3. **Configuración**:
   - **Build Command**: `cd backend && npm install`
   - **Start Command**: `cd backend && npm start`
   - **Environment**: Node
   - **Branch**: `main` (o tu rama de producción)

4. **Variables de entorno** (en Render Dashboard):
   ```env
   NODE_ENV=production
   PORT=3001
   DATABASE_URL=<tu_postgres_url_render>
   JWT_SECRET=<genera_un_secreto_seguro>
   FRONTEND_URL=<tu_frontend_url_render>
   FACTUS_API_BASE_URL=https://api.factusfacil.com
   FACTUS_CLIENT_ID=<tu_client_id>
   FACTUS_CLIENT_SECRET=<tu_client_secret>
   FACTUS_USERNAME=<tu_username>
   FACTUS_PASSWORD=<tu_password>
   EVOLUTION_API_URL=<opcional_si_hostas_whatsapp>
   EVOLUTION_API_KEY=<opcional>
   EVOLUTION_INSTANCE=<opcional>
   ```

5. **Base de datos PostgreSQL**:
   - Crear PostgreSQL Database en Render
   - Copiar `Internal Database URL` a `DATABASE_URL`
   - Ejecutar schema: `psql <DATABASE_URL> < backend/database/schema.sql`

### Frontend (Static Site)

1. **Crear nuevo Static Site** en Render
2. **Conectar repositorio** de GitHub
3. **Configuración**:
   - **Build Command**: `cd frontend && npm install && npm run build`
   - **Publish Directory**: `frontend/dist`
   - **Branch**: `main`

4. **Variable de entorno**:
   ```env
   VITE_API_URL=<tu_backend_url_render>/api
   ```

### Flujo de Despliegue Automático

1. **Push a GitHub**:
   ```bash
   git add .
   git commit -m "Deploy to production"
   git push origin main
   ```

2. **Auto-deploy**: Render detecta cambios y despliega automáticamente

### Verificación Post-Despliegue

- ✅ Backend: `<backend-url>/api/health`
- ✅ Frontend: Acceder a la URL del Static Site
- ✅ Base de datos: Verificar conexión en logs de Render
- ✅ CORS: Verificar que `FRONTEND_URL` esté correctamente configurada

### Consideraciones Importantes

1. **SSL/TLS**: Render proporciona HTTPS automáticamente
2. **PostgreSQL SSL**: Ya configurado en `backend/src/config/db.js`
3. **CORS**: Configurado para aceptar múltiples orígenes (separados por coma)
4. **WhatsApp (Evolution API)**: Opcional, puede desplegarse después como servicio separado
5. **Secrets**: NUNCA commitear archivos `.env` (ya protegidos en `.gitignore`)

### Solución de Problemas

- **Error de conexión DB**: Verificar `DATABASE_URL` y que SSL esté habilitado
- **CORS error**: Verificar que `FRONTEND_URL` incluya la URL correcta del frontend
- **Build failed**: Revisar logs en Render Dashboard
- **404 en rutas**: Verificar que `VITE_API_URL` apunte al backend correcto

## 🧪 Testing

```bash
# Backend tests
cd backend
npm test

# Frontend tests
cd frontend
npm test
```

## 📊 Monitoreo y Logs

- **Morgan**: Logging HTTP requests
- **Console logs**: Errores y debug info
- **Database logs**: PostgreSQL query logs

## 🔒 Seguridad

- **JWT Authentication**: Tokens seguros
- **Password Hashing**: bcryptjs
- **Input Validation**: express-validator
- **CORS Protection**: Configurado para frontend
- **Helmet**: Headers de seguridad
- **Rate Limiting**: Prevención de ataques

## 🚀 Próximas Funcionalidades

- [x] **Facturación Electrónica**: Integración con LaFactura.co ✅
- [ ] **Reportes Avanzados**: Gráficos y estadísticas detalladas
- [ ] **Modo Offline**: Funcionamiento sin conexión
- [ ] **Impresión de Tickets**: Integración con impresoras térmicas
- [ ] **App Móvil**: Aplicación nativa
- [ ] **Backup Automático**: Respaldos programados
- [ ] **Multi-tienda**: Soporte para múltiples sucursales

## 🤝 Contribución

1. Fork el proyecto
2. Crear rama feature (`git checkout -b feature/AmazingFeature`)
3. Commit cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abrir Pull Request

### Estándares de Código

- **ESLint**: Seguir configuración del proyecto
- **Commits**: Usar conventional commits
- **Testing**: Incluir tests para nuevas funcionalidades
- **Documentación**: Actualizar docs relevantes

## 📞 Soporte

Para soporte técnico o consultas:

- **Email**: soporte@sanjosepremium.com
- **Teléfono**: +57 (1) 234-5678
- **Horario**: Lunes a Viernes, 8:00 AM - 6:00 PM

## 📄 Licencia

Este proyecto está bajo la Licencia MIT. Ver el archivo [LICENSE](LICENSE) para más detalles.

---

<div align="center">
  <strong>🥩 San José Premium - Sistema POS Profesional</strong>
  <br>
  <em>Desarrollado con ❤️ para la industria cárnica</em>
</div>


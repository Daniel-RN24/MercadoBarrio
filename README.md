<p align="center">
  <img src="frontend/public/store-front.png" width="96" alt="Logo de MercadoBarrio">
</p>

<h1 align="center">MercadoBarrio</h1>

<p align="center">
  <strong>Directorio de tiendas de barrio e inventario para tenderos en una sola plataforma.</strong><br>
  Los vecinos encuentran tiendas y productos cerca de ellos; los tenderos controlan su inventario, sus ventas y sus horarios.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Node.js-20%2B-5FA04E?logo=nodedotjs&logoColor=white" alt="Node.js 20+">
  <img src="https://img.shields.io/badge/Express-5-000000?logo=express&logoColor=white" alt="Express 5">
  <img src="https://img.shields.io/badge/Prisma-6-2D3748?logo=prisma&logoColor=white" alt="Prisma 6">
  <img src="https://img.shields.io/badge/MariaDB-MySQL-003545?logo=mariadb&logoColor=white" alt="MariaDB / MySQL">
  <img src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black" alt="React 19">
  <img src="https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white" alt="Vite 8">
  <img src="https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white" alt="Tailwind CSS 4">
  <img src="https://img.shields.io/badge/daisyUI-5-5A0EF8?logo=daisyui&logoColor=white" alt="daisyUI 5">
</p>

<p align="center">
  <img src="docs/screenshots/01-inicio.png" alt="Página de inicio de MercadoBarrio" width="100%">
</p>

---

## Tabla de contenido

- [Propósito](#propósito)
- [¿Qué hace?](#qué-hace)
- [Roles y permisos](#roles-y-permisos)
- [Capturas de pantalla](#capturas-de-pantalla)
- [¿Cómo funciona?](#cómo-funciona)
- [Modelo de datos](#modelo-de-datos)
- [Tecnologías](#tecnologías)
- [Requisitos](#requisitos)
- [Instalación](#instalación)
- [Puesta en marcha](#puesta-en-marcha)
- [Usuarios de prueba](#usuarios-de-prueba)
- [Rutas principales](#rutas-principales)
- [Documentación de la API y diagramas](#documentación-de-la-api-y-diagramas)
- [Pruebas](#pruebas)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Comandos útiles](#comandos-útiles)
- [Historial del repositorio](#historial-del-repositorio)
- [Equipo](#equipo)

---

## Propósito

Las tiendas de barrio (abarrotes, fruvers, panaderías, papelerías, ferreterías…) son parte de la vida diaria de cualquier comunidad, pero casi nunca tienen presencia en internet ni una forma ordenada de llevar sus cuentas. El vecino no sabe qué tienda está abierta ni dónde conseguir un producto, y el tendero lleva el inventario y las ventas de memoria o en un cuaderno.

**MercadoBarrio** resuelve las dos cosas:

- El **vecino** consulta un directorio público de tiendas, las ve en un mapa, sabe cuáles están abiertas en este momento y busca productos con su precio y disponibilidad, sin necesidad de crear una cuenta.
- El **tendero** registra su tienda, publica su catálogo y lleva el inventario, las entradas y salidas de mercancía, las ventas y sus horarios de atención desde un panel propio.
- El **administrador** revisa y aprueba las tiendas nuevas, y mantiene los catálogos maestros de la plataforma.

## ¿Qué hace?

| Área | Funcionalidades |
|---|---|
| **Directorio público** | Página de inicio, listado paginado de tiendas con filtros por nombre, barrio, categoría y **"abierto ahora"** (calculado con la hora de Colombia), y ficha de cada tienda con su información, horarios, ubicación en el mapa y productos por categoría. |
| **Mapa de tiendas** | Mapa interactivo (Leaflet) con todas las tiendas que cumplen los filtros y una lista lateral de resultados. |
| **Búsqueda de productos** | Buscador público de productos de todas las tiendas activas, con filtros y paginación. |
| **Mi tienda** | El tendero registra su tienda (nombre, dirección, barrio, coordenadas, categoría, teléfono y foto). La tienda queda **pendiente de aprobación** y, una vez activa, el tendero puede pausarla o volver a mostrarla en el directorio público. |
| **Productos** | Catálogo con foto, precio, código de referencia, categoría, unidad de medida, stock inicial y **umbral de stock bajo**. Desactivación y restauración (borrado lógico). |
| **Inventario** | Estado de cada producto (`Normal`, `Critico` o `Agotado`), resumen de productos críticos y agotados, cambio del umbral de stock bajo por categoría y **línea de tiempo** de cada producto con todas sus entradas, salidas y ventas. |
| **Movimientos** | Entradas (con proveedor y costo unitario), salidas y ajustes de inventario. Los ajustes exigen un motivo. Un movimiento se puede cancelar y el stock se revierte. |
| **Ventas** | Registro de ventas con varios productos, validación de stock disponible y aviso de los productos que quedan en estado crítico o agotado. Una venta se puede cancelar **dentro de las 24 h siguientes**, indicando el motivo, y el stock se devuelve. |
| **Reportes** | Reporte de rotación de productos (entradas, salidas, nivel de rotación `Alta` / `Media` / `Baja` y sugerencia de compra) y exportación a **Excel** de ventas, ventas detalladas, movimientos y rotación. |
| **Dashboards** | **Tendero**: ventas e ingresos de hoy y del mes, variación frente al mes anterior, entradas y salidas, productos con stock bajo, productos más vendidos, ventas por día de la semana y actividad reciente. **Administrador**: totales de la plataforma, tiendas por estado, movimientos por tipo, tiendas con más ingresos y usuarios por rol. |
| **Horarios de atención** | Horarios por día de la semana para cada tienda, con activación y desactivación. Son la base del filtro "abierto ahora". |
| **Administración** | Usuarios, roles, tiendas (crear, editar, **aprobar o rechazar**, desactivar y restaurar), categorías de tienda, categorías de producto, unidades de medida y proveedores. |
| **Seguridad y cuentas** | Inicio de sesión con **JWT en una cookie `httpOnly`** (válida por 4 h), contraseñas cifradas con bcrypt, recuperación de contraseña por correo con token, edición del perfil y **registro de auditoría** de las acciones importantes. |

## Roles y permisos

Hay dos roles, que se crean con el *seeder* de roles. El visitante del directorio público no necesita cuenta.

| Rol | Nombre en la base | Qué puede hacer | A dónde llega al iniciar sesión |
|---|---|---|---|
| **Administrador** | `Admin` | Gestiona usuarios, roles, tiendas (incluida la aprobación), categorías de tienda y de producto, unidades de medida y proveedores. Ve el dashboard de la plataforma. | `/panel/admin` |
| **Tendero** | `Grocer` | Gestiona su propia tienda: productos, inventario, movimientos, ventas, horarios y reportes. Ve el dashboard de su tienda. | `/panel/tienda` |
| **Visitante** | — | Consulta el directorio, el mapa, la ficha de cada tienda y el buscador de productos. | — |

> En el backend los permisos se aplican con los middlewares de `backend/src/middlewares/authMiddleware.js`: `protect` (sesión válida), `IsAdmin`, `isGrocer` y `attachStore`, que carga la tienda del tendero para que solo vea y modifique sus propios datos.

## Capturas de pantalla

> Las capturas se tomaron con los datos de prueba de los *seeders*.

### Directorio público

**Inicio**

![Inicio](docs/screenshots/01-inicio.png)

| Directorio de tiendas | Ficha de la tienda |
|---|---|
| ![Directorio de tiendas](docs/screenshots/02-tiendas.png) | ![Ficha de la tienda](docs/screenshots/03-detalle-tienda.png) |

| Mapa de tiendas | Buscador de productos |
|---|---|
| ![Mapa de tiendas](docs/screenshots/04-mapa.png) | ![Buscador de productos](docs/screenshots/05-buscar-productos.png) |

### Acceso

<p align="center">
  <img src="docs/screenshots/06-login.png" alt="Inicio de sesión" width="70%">
</p>

### Panel del tendero

**Dashboard**

![Dashboard del tendero](docs/screenshots/10-dashboard-tendero.png)

| Mi tienda | Productos |
|---|---|
| ![Mi tienda](docs/screenshots/11-mi-tienda.png) | ![Productos](docs/screenshots/12-productos.png) |

| Nuevo producto | Inventario |
|---|---|
| ![Nuevo producto](docs/screenshots/13-producto-form.png) | ![Inventario](docs/screenshots/14-inventario.png) |

| Movimientos de inventario | Reporte de rotación |
|---|---|
| ![Movimientos](docs/screenshots/15-movimientos.png) | ![Reporte de rotación](docs/screenshots/16-reporte-rotacion.png) |

| Mis ventas | Registrar venta |
|---|---|
| ![Mis ventas](docs/screenshots/17-ventas.png) | ![Registrar venta](docs/screenshots/18-registrar-venta.png) |

**Horarios de atención**

![Horarios de atención](docs/screenshots/19-horarios.png)

### Administración

**Dashboard**

![Dashboard del administrador](docs/screenshots/20-dashboard-admin.png)

| Tiendas | Usuarios |
|---|---|
| ![Tiendas](docs/screenshots/21-admin-tiendas.png) | ![Usuarios](docs/screenshots/22-admin-usuarios.png) |

| Categorías de tienda | Categorías de producto |
|---|---|
| ![Categorías de tienda](docs/screenshots/23-admin-categorias-tienda.png) | ![Categorías de producto](docs/screenshots/24-admin-categorias-producto.png) |

| Unidades de medida | Roles |
|---|---|
| ![Unidades de medida](docs/screenshots/25-admin-unidades-medida.png) | ![Roles](docs/screenshots/26-admin-roles.png) |

**Proveedores**

![Proveedores](docs/screenshots/27-admin-proveedores.png)

## ¿Cómo funciona?

### Arquitectura

MercadoBarrio está dividido en dos aplicaciones dentro del mismo repositorio: una **API REST** con Express y Prisma, y una **SPA** con React. El frontend llama a la API con `fetch` y envía la cookie de sesión en cada petición (`credentials: "include"`).

```mermaid
flowchart LR
    U["Navegador<br/>React + React Router"] -->|"HTTP + cookie jwt"| A["API REST<br/>Express 5"]
    A -->|Prisma ORM| DB[("MariaDB / MySQL")]
    A -->|Nodemailer| M["Correo<br/>(Gmail)"]
    A -->|archivos estáticos| UP["backend/uploads<br/>fotos de tiendas y productos"]
    U -->|teselas| T["OpenStreetMap<br/>(mapa Leaflet)"]
    A -->|"/api-docs"| S["Swagger UI"]
```

### Ciclo de vida de una tienda

```mermaid
stateDiagram-v2
    [*] --> Pendiente: El tendero registra su tienda
    [*] --> Activo: El administrador la crea directamente
    Pendiente --> Activo: El administrador la aprueba
    Pendiente --> Rechazado: El administrador la rechaza
    Activo --> Inactivo: El administrador la desactiva
    Inactivo --> Activo: El administrador la restaura
```

Una tienda solo aparece en el directorio público cuando está **`Activo`** y además es **visible** (`is_visible`). El tendero puede pausar la visibilidad de su tienda sin que cambie su estado.

### Flujo de inventario y ventas

```mermaid
flowchart TD
    A["Producto creado<br/>con stock inicial"] --> B{"Operación"}
    B -->|"Entrada / Ajuste-Entrada"| C["Suma al stock"]
    B -->|"Salida / Ajuste-Salida"| D["Valida stock y resta"]
    B -->|Venta| E["Valida stock, resta y calcula el total"]
    C & D & E --> F{"¿stock ≤ umbral?"}
    F -->|"stock = 0"| G["Agotado"]
    F -->|sí| H["Critico"]
    F -->|no| I["Normal"]
    D -. cancelar .-> J["Se revierte el stock"]
    E -. "cancelar (máx. 24 h)" .-> J
```

Puntos clave de la implementación:

- **Transacciones**: las ventas, los movimientos y sus cancelaciones se ejecutan dentro de `prisma.$transaction`. Si un producto no tiene stock suficiente, toda la operación se revierte.
- **Stock**: el stock actual vive en `products.currentStock` y solo cambia por movimientos o ventas. Las salidas usan una condición `currentStock >= cantidad` para no dejar stock negativo.
- **"Abierto ahora"**: `backend/src/helpers/storeFilters.js` compara el día y la hora actuales de `America/Bogota` con los horarios activos de cada tienda.
- **Auditoría**: la creación y edición de tiendas, los cambios de visibilidad, la aprobación y el rechazo, entre otras acciones, se guardan en `audit_logs` con el valor anterior, el nuevo, el usuario y la IP.
- **Archivos**: las fotos se suben con Multer (solo `jpg`, `png` y `webp`, máximo 5 MB) a `backend/uploads/stores` y `backend/uploads/products`, y se sirven en `/uploads`.
- **Recuperación de contraseña**: `POST /api/auth/forgot-password` guarda un token en el usuario y envía un correo con el enlace a `/auth/cambiar-password/:token`. El token se borra después de usarlo.
- **Errores**: todos los módulos responden los errores con el mismo formato a través de `ErrorMiddleware.js`.

## Modelo de datos

```mermaid
erDiagram
    ROLES ||--o{ USERS : asigna
    USERS ||--o{ STORES : posee
    STORE_CATEGORIES ||--o{ STORES : clasifica
    STORES ||--o{ ATTENDANCE_SCHEDULES : tiene
    STORES ||--o{ PRODUCTS : vende
    PRODUCT_CATEGORIES ||--o{ PRODUCTS : clasifica
    UNITS_OF_MEASURE ||--o{ PRODUCTS : mide
    STORES ||--o{ MOVEMENTS : registra
    USERS ||--o{ MOVEMENTS : registra
    SUPPLIERS ||--o{ MOVEMENTS : abastece
    MOVEMENTS ||--o{ MOVEMENT_DETAILS : contiene
    PRODUCTS ||--o{ MOVEMENT_DETAILS : referencia
    STORES ||--o{ SALES : registra
    USERS ||--o{ SALES : registra
    SALES ||--o{ SALE_DETAILS : contiene
    PRODUCTS ||--o{ SALE_DETAILS : referencia
```

**Tabla de soporte:** `audit_logs` (registro de auditoría).

**Estados principales:**

| Entidad | Valores |
|---|---|
| Tienda | `Pendiente`, `Activo`, `Inactivo`, `Rechazado`, `Incompleto` |
| Movimiento (tipo) | `Entrada`, `Salida`, `Ajuste-Entrada`, `Ajuste-Salida` |
| Movimiento (estado) | `Activo`, `Cancelada` |
| Venta | `Completada`, `Cancelada` |
| Catálogos, usuarios, productos y horarios | `Activo`, `Inactivo` |

El esquema completo está en `backend/prisma/schema.prisma` y las migraciones en `backend/prisma/migrations/`.

## Tecnologías

| Capa | Tecnología |
|---|---|
| Backend | Node.js (ES Modules), **Express 5** |
| ORM y base de datos | **Prisma 6** con el adaptador `@prisma/adapter-mariadb`, MariaDB / MySQL |
| Autenticación | jsonwebtoken (JWT en cookie `httpOnly`), bcryptjs, cookie-parser |
| Archivos | Multer (fotos de tiendas y productos) |
| Correo | Nodemailer (Gmail) |
| Documentación de la API | swagger-jsdoc + swagger-ui-express, colección de Postman |
| Frontend | **React 19**, React Router 7, Vite 8 |
| Estilos | **Tailwind CSS 4** + **daisyUI 5** (tema `corporate`), React Icons |
| Mapas | Leaflet + React Leaflet (teselas de OpenStreetMap) |
| Gráficos | Recharts |
| Exportación | xlsx-js-style (reportes en Excel) |
| Calidad de código | ESLint (frontend) |

## Requisitos

| Herramienta | Versión |
|---|---|
| Node.js | **20.19+ o 22.12+** (lo exige Vite 8) y npm |
| MariaDB / MySQL | MariaDB 10.4+ o MySQL 8 (el MariaDB que trae XAMPP sirve) |
| Git | Cualquier versión reciente |
| Cuenta de Gmail | Opcional. Solo para enviar el correo de recuperación de contraseña (con una [contraseña de aplicación](https://support.google.com/accounts/answer/185833)) |

## Instalación

### 1. Clonar el repositorio

```bash
git clone https://github.com/Daniel-RN24/MercadoBarrio.git
cd MercadoBarrio
```

### 2. Instalar dependencias

Cada parte tiene sus propias dependencias:

```bash
cd backend
npm install      # también ejecuta "prisma generate"

cd ../frontend
npm install
```

### 3. Configurar el `.env` del backend

Crea el archivo `backend/.env` (no se sube al repositorio) con estas variables:

```dotenv
# Base de datos: mysql://USUARIO:CONTRASEÑA@HOST:PUERTO/BASE
DATABASE_URL="mysql://root:@localhost:3306/mercadobarrio"

# Servidor
PORT=5500
NODE_ENV=development
FRONTEND_URL=http://localhost:5173
BACKEND_URL=http://localhost:5500

# Firma de los tokens de sesión: usa un texto largo y aleatorio
JWT_SECRET=cambia-este-secreto

# Elementos por página
PUBLIC_PAGINATION_LIMIT=16   # directorio público
PAGINATION_LIMIT=8           # panel privado

# Correo de recuperación de contraseña (Gmail)
EMAIL_USER=tu-correo@gmail.com
EMAIL_PASS=tu-contraseña-de-aplicacion
```

> [!IMPORTANT]
> `FRONTEND_URL` debe coincidir exactamente con la URL del frontend: es el origen que acepta CORS y, si no coincide, el navegador bloquea las peticiones y la cookie de sesión no se envía.

### 4. Configurar el `.env` del frontend

Crea el archivo `frontend/.env`:

```dotenv
VITE_BACKEND_URL=http://localhost:5500
```

> [!NOTE]
> Si cambias una variable `VITE_*`, reinicia `npm run dev` para que Vite la tome.

### 5. Crear la base de datos

Crea una base de datos vacía con el nombre que pusiste en `DATABASE_URL` (desde phpMyAdmin, HeidiSQL o la consola):

```sql
CREATE DATABASE mercadobarrio CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

### 6. Ejecutar migraciones y cargar datos

Desde la carpeta `backend/`:

```bash
npx prisma migrate dev     # crea las tablas
npm run seed               # carga los datos de prueba
```

Los *seeders* crean los roles, 9 categorías de tienda, 12 categorías de producto, 7 unidades de medida, proveedores, usuarios de prueba, unas 15 tiendas en Cartago (Valle) con sus horarios, alrededor de 130 productos y un historial de movimientos y ventas de los últimos 7 meses para los dashboards.

> [!NOTE]
> Ejecuta `npm run seed` sobre una base recién migrada: el seeder de proveedores no se puede repetir (falla por correo duplicado). Para volver a empezar, usa `npx prisma migrate reset`, que vacía la base y vuelve a ejecutar los seeders. Las ventas y los movimientos se generan hacia atrás desde la fecha en que corres el seed; si pasan meses, los gráficos de "últimos 30 días" quedarán vacíos hasta que lo vuelvas a ejecutar.

> [!WARNING]
> `npx prisma migrate reset` **borra todas las tablas** de la base configurada antes de volver a crearlas.

## Puesta en marcha

MercadoBarrio necesita **dos procesos** en desarrollo, cada uno en su propia terminal:

| Proceso | Comando | Para qué sirve |
|---|---|---|
| API | `cd backend && npm run dev` | Levanta la API con recarga automática (nodemon) en <http://localhost:5500> |
| Frontend | `cd frontend && npm run dev` | Levanta Vite con recarga en caliente en <http://localhost:5173> |

Luego abre <http://localhost:5173>. El panel privado está en <http://localhost:5173/auth/login>; inicia sesión con alguno de los [usuarios de prueba](#usuarios-de-prueba).

### En producción

```bash
# Backend
cd backend
npm ci
npx prisma migrate deploy
npm start

# Frontend
cd frontend
npm ci
npm run build      # genera frontend/dist para servirlo como sitio estático
```

- Configura `NODE_ENV=production`: la cookie de sesión pasa a ser `secure` y `SameSite=None`, así que la API debe servirse por **HTTPS**.
- Actualiza `FRONTEND_URL`, `BACKEND_URL` y `VITE_BACKEND_URL` con los dominios reales antes de compilar el frontend.
- Conserva la carpeta `backend/uploads/` entre despliegues: ahí se guardan las fotos subidas.

## Usuarios de prueba

Los *seeders* crean estas cuentas, todas con la contraseña **`12345`**:

| Rol | Correo |
|---|---|
| Administrador | `admin@gmail.com` |
| Tendero | `grocer@gmail.com` |
| Tendero | `customer@gmail.com` |

> [!CAUTION]
> Son credenciales de demostración. No cargues estos *seeders* en un entorno de producción.

## Rutas principales

### Frontend

| Ruta | Acceso | Descripción |
|---|---|---|
| `/` | Público | Inicio |
| `/tiendas`, `/tiendas/:id` | Público | Directorio y ficha de la tienda |
| `/mapa` | Público | Mapa de tiendas |
| `/buscar` | Público | Buscador de productos |
| `/auth/login`, `/auth/olvide-password`, `/auth/cambiar-password/:token` | Público | Inicio de sesión y recuperación de contraseña |
| `/panel/tienda` | Tendero | Dashboard de la tienda |
| `/panel/mi-tienda`, `/panel/horarios-atencion` | Tendero | Datos de la tienda y horarios |
| `/panel/productos`, `/panel/productos/nuevo`, `/panel/productos/:id/editar` | Tendero | Productos |
| `/panel/inventario`, `/panel/movimientos`, `/panel/reportes/movimientos` | Tendero | Inventario, movimientos y reporte de rotación |
| `/panel/ventas`, `/panel/ventas/nueva` | Tendero | Ventas |
| `/panel/admin` | Admin | Dashboard de la plataforma |
| `/panel/admin/tiendas`, `/panel/admin/usuarios`, `/panel/admin/roles` | Admin | Tiendas, usuarios y roles |
| `/panel/admin/categorias-tienda`, `/panel/admin/categorias-producto`, `/panel/admin/unidades-medida`, `/panel/admin/proveedores` | Admin | Catálogos maestros |
| `/panel/perfil` | Autenticado | Perfil del usuario |

### API (`/api`)

| Prefijo | Acceso | Descripción |
|---|---|---|
| `/auth` | Público / Autenticado | Login, registro, logout, perfil y recuperación de contraseña |
| `/stores/public`, `/stores/public/map`, `/stores/public/:id` | Público | Directorio, mapa y ficha de tiendas |
| `/products/public/search`, `/product-categories/public/search` | Público | Búsqueda de productos |
| `/store-categories` (GET), `/product-categories` (GET) | Público | Catálogos para los filtros |
| `/stores/me`, `/stores/me/visibility` | Tendero | Su propia tienda |
| `/products`, `/products/inventory`, `/products/:id/timeline` | Tendero | Productos, inventario y línea de tiempo |
| `/movements`, `/movements/reporte-resumen` | Tendero | Movimientos y reporte de rotación |
| `/sales`, `/sales/report`, `/sales/detailed`, `/sale-details` | Tendero | Ventas y reportes |
| `/attendance-schedules` | Tendero | Horarios de atención |
| `/dashboard/store`, `/dashboard/store/charts` | Tendero | Dashboard de la tienda |
| `/stores`, `/stores/approve/:id`, `/stores/reject/:id` | Admin | Gestión y aprobación de tiendas |
| `/users`, `/roles` | Admin | Usuarios y roles |
| `/unit-measures`, `/suppliers` | Autenticado (escritura: Admin) | Unidades de medida y proveedores |
| `/dashboard/admin`, `/dashboard/admin/charts` | Admin | Dashboard de la plataforma |

Las fotos subidas se sirven en `/uploads/...` y la documentación interactiva en `/api-docs`.

## Documentación de la API y diagramas

- **Swagger UI**: con la API en marcha, abre <http://localhost:5500/api-docs>. La documentación de cada módulo está en su archivo `*.docs.js`.
- **Postman**: importa `backend/documentacion/MercadoBarrio.postman_collection.json`.
- **Diagramas** (en `backend/documentacion/`):

| Arquitectura | Componentes |
|---|---|
| ![Diagrama de arquitectura](backend/documentacion/diagrama_arquitectura/diagrama_de_arquitectura.png) | ![Diagrama de componentes](backend/documentacion/diagram_componentes/diagrama_de_componentes.png) |

**Diagramas de secuencia:**

| Buscar productos o tiendas | Gestionar productos |
|---|---|
| ![Buscar productos o tiendas](backend/documentacion/diagrama_secuencias/buscar_productos_o_tiendas.png) | ![Gestionar productos](backend/documentacion/diagrama_secuencias/gestionar_productos.png) |

| Gestionar inventario | Registro de movimientos |
|---|---|
| ![Gestionar inventario](backend/documentacion/diagrama_secuencias/gestionar_inventario.png) | ![Registro de movimientos](backend/documentacion/diagrama_secuencias/registro_de_movimientos.png) |

| Registro de ventas | Gestionar horarios |
|---|---|
| ![Registro de ventas](backend/documentacion/diagrama_secuencias/registro_de_ventas.png) | ![Gestionar horarios](backend/documentacion/diagrama_secuencias/gestionar_horarios.png) |

## Pruebas

El proyecto todavía no tiene una suite de pruebas automatizadas. Para probar la API puedes usar la colección de Postman o Swagger UI (ver la [sección anterior](#documentación-de-la-api-y-diagramas)), y para revisar el frontend:

```bash
cd frontend
npm run lint
```

## Estructura del proyecto

```text
MercadoBarrio/
├── backend/
│   ├── index.js                   # Punto de entrada: middlewares, rutas y Swagger
│   ├── prismaClient.js            # Cliente de Prisma con el adaptador de MariaDB
│   ├── prisma/
│   │   ├── schema.prisma          # Modelo de datos
│   │   ├── migrations/
│   │   ├── seeders/               # Un seeder por entidad
│   │   └── index.js               # Ejecuta todos los seeders en orden
│   ├── emails/                    # Correo de recuperación de contraseña
│   ├── src/
│   │   ├── config/                # Multer y Swagger
│   │   ├── helpers/               # Validaciones, filtros de tiendas, tokens…
│   │   ├── middlewares/           # Autenticación, roles y manejo de errores
│   │   └── Modules/               # Un módulo por recurso: *.routes.js, *.controller.js, *.docs.js
│   │       ├── Auth/  Usuarios/  Roles/
│   │       ├── Tiendas/  HorariosAtencion/  CategoriasTiendas/
│   │       ├── Productos/  CategoriasProductos/  UnidadesMedida/  Proveedores/
│   │       ├── Movimientos/  Ventas/  DetalleVenta/
│   │       └── Dashboard/
│   ├── uploads/                   # Fotos subidas (stores/, products/)
│   └── documentacion/             # Diagramas y colección de Postman
├── docs/screenshots/              # Capturas usadas en este README
└── frontend/
    ├── index.html
    ├── public/                    # Logo e imágenes del inicio
    └── src/
        ├── routes/router.jsx      # Rutas públicas, de autenticación y del panel
        ├── layouts/               # PublicLayout, AuthLayout, PrivateLayout
        ├── pages/
        │   ├── Publica/           # Inicio, Tiendas, TiendaDetalle, Mapa, BuscarProducto
        │   ├── Auth/              # Login, ForgotPassword, NuevaPassword
        │   ├── Privada/           # Panel del tendero y del administrador
        │   └── reportes/          # Reporte de rotación de movimientos
        ├── components/            # publica/, privada/, Mapa/, ui/
        ├── context/AuthProvider.jsx
        ├── hooks/                 # useAuth, useToast
        ├── helpers/               # Exportación a Excel y horarios de tienda
        └── config/fetchCliente.jsx  # Cliente HTTP hacia la API
```

## Comandos útiles

| Comando | Carpeta | Descripción |
|---|---|---|
| `npm run dev` | `backend/` | API con recarga automática (nodemon) |
| `npm start` | `backend/` | API sin recarga (producción) |
| `npx prisma migrate dev` | `backend/` | Aplica las migraciones pendientes en desarrollo |
| `npx prisma migrate reset` | `backend/` | Borra la base, la vuelve a crear y ejecuta los seeders |
| `npm run seed` | `backend/` | Carga los datos de prueba |
| `npx prisma studio` | `backend/` | Explorador visual de la base de datos |
| `npx prisma generate` | `backend/` | Regenera el cliente de Prisma después de cambiar el esquema |
| `npm run dev` | `frontend/` | Servidor de desarrollo de Vite |
| `npm run build` | `frontend/` | Compila el frontend para producción |
| `npm run preview` | `frontend/` | Sirve la compilación de producción en local |
| `npm run lint` | `frontend/` | Revisa el código con ESLint |

## Historial del repositorio

Este repositorio une los antiguos `MercadoBarrio-Backend` y `MercadoBarrio-Frontend` conservando todos sus commits de `main`. Para ver la historia completa de un archivo anterior a la unión, usa `--follow`:

```bash
git log --follow -- backend/index.js
```

## Equipo

Proyecto de grado del Tecnólogo en Análisis y Desarrollo de Software (SENA), presentado en **La Feria del Software**.

- **Daniel Ramírez Navarro** — [@Daniel-RN24](https://github.com/Daniel-RN24)
- **Mateo Hoyos Hernández** — [@plapers2](https://github.com/plapers2)

---

<p align="center">
  Hecho con 💙 para las tiendas de barrio.
</p>

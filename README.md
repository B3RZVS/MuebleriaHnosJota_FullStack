# Mueblería Hermanos Jota

Aplicación web full stack (MERN) para una mueblería: catálogo guardado en MongoDB, detalle de cada pieza, carrito de compras, pedidos con historial, formulario de contacto y cuentas de usuario con registro y login. Los administradores pueden dar de alta, editar y eliminar productos.

**Integrantes**

- P1 - Ramiro Berruezo (B3RZVS)
- P2 - Augusto Freire (Guss-dev-py)
- P3 - Agustin Rivero (AgussN1T)
- P4 - Ezequiel Monterichel (equiezel)

| | URL |
|---|---|
| **Frontend** (Netlify) | https://quiet-douhua-d3c51b.netlify.app/ |
| **API** (Render) | https://muebleriahnosjota-back.onrender.com |

> La API está en el plan gratuito de Render: si estuvo un rato sin uso, la primera petición puede tardar unos segundos mientras el servicio se "despierta".

---

## Tabla de contenidos

1. [Funcionalidades](#funcionalidades)
2. [Stack tecnológico](#stack-tecnológico)
3. [Estructura del proyecto](#estructura-del-proyecto)
4. [Requisitos](#requisitos)
5. [Instalación y ejecución local](#instalación-y-ejecución-local)
6. [Calidad de código](#calidad-de-código)
7. [Variables de entorno](#variables-de-entorno)
8. [API REST](#api-rest)
9. [Arquitectura y decisiones técnicas](#arquitectura-y-decisiones-técnicas)
10. [Despliegue](#despliegue)

---

## Funcionalidades

- Catálogo de productos con listado y vista de detalle (stock, especificaciones, materiales, medidas).
- Administración del catálogo para el rol `admin`: crear, editar y eliminar productos desde formularios. Los botones solo los ve un admin, y las rutas `/admin/*` piden iniciar sesión con ese rol.
- Carrito de compras: agregar, cambiar cantidad, quitar y vaciar, sin pasarse del stock. Se mantiene entre visitas mediante sesión y se vacía al cerrar sesión.
- Compra con sesión iniciada: "Finalizar compra" registra el pedido, descuenta el stock y vacía el carrito. Sin sesión, lleva a `/login` y después vuelve a la página donde estaba.
- Historial de compras en `/mis-pedidos`, del más nuevo al más viejo, con productos, cantidades y total.
- Formulario de contacto con validación en el servidor.
- Sesión con JWT: registro, login, persistencia al recargar, perfil y rutas privadas protegidas.
- Navegación SPA con rutas: `/`, `/productos`, `/productos/:id`, `/contacto`, `/login`, `/registro`, `/perfil`, `/mis-pedidos`, `/admin/crear-producto` y `/admin/editar-producto/:id`. Cualquier otra muestra una página 404.

## Stack tecnológico

| Capa | Tecnologías |
|---|---|
| **Backend** | Node.js, Express 5, Mongoose, MongoDB, `express-session`, `bcrypt`, `jsonwebtoken`, `cors`, `dotenv`, `http-errors` (ES Modules) |
| **Frontend** | React 19, TypeScript, Vite, React Router 7, TanStack Query 5, react-icons |
| **Calidad** | ESLint, Prettier, Husky, lint-staged, commitlint |
| **Despliegue** | Render (API), Netlify (frontend) y MongoDB Atlas (base de datos) |

## Estructura del proyecto

Monorepo con dos aplicaciones independientes, cada una con su propio `package.json`:

```
MuebleriaHnosJota_FullStack/
├── package.json                  # Husky, lint-staged y commitlint
├── commitlint.config.cjs         # Reglas de los mensajes de commit
├── .prettierrc                   # Formato del código
├── .husky/                       # Hooks de git
├── backend/
│   ├── server.js                 # Punto de entrada: carga .env y levanta el servidor
│   ├── .env.example              # Plantilla de variables de entorno
│   └── src/
│       ├── app.js                # Configuración de Express, CORS, sesión y rutas
│       ├── routes/               # Definición de endpoints (auth, productos, carrito, contacto, pedidos)
│       ├── controllers/          # Validan la entrada y arman la respuesta HTTP
│       ├── services/             # Lógica de negocio (registro, login, carrito, productos, pedidos)
│       ├── repositories/         # Acceso a datos (catálogo, carrito en sesión, consultas, usuarios, pedidos)
│       ├── middlewares/          # logger, sesión, token JWT, rol admin, validación de contacto, 404 y errores
│       ├── data/productos.js     # Datos iniciales para cargar el catálogo
│       ├── models/               # Esquemas Product, Consulta, User y Order de Mongoose
│       ├── utils/auth.utils.js   # Validación del mail y datos públicos del usuario
│       ├── config/database.js    # Conexión con MongoDB
│       └── scripts/              # Carga inicial del catálogo y asignación del rol admin
└── client/
    ├── .env.example              # Plantilla de variables de entorno
    ├── public/_redirects         # Fallback de la SPA para Netlify
    └── src/
        ├── views/                # Pantallas: Home, Productos, ProductoDetails, ProductoEdit, Login, Registro, Perfil, MisPedidos, NotFound
        ├── components/           # Navbar, Footer, ProductCard, ProductList, ProductoCreate, ImagenProducto, ContactForm, ProtectedRoute
        ├── auth/                 # Contexto de autenticación (AuthContext y useAuth)
        ├── cart/                 # Contexto, componentes, API y tipos del carrito
        ├── hooks/                # Hooks de React Query para productos, login, registro y avisos de navegación
        ├── services/             # Llamadas fetch a la API, pedidos incluidos (apiClient suma el token en las privadas)
        ├── types/                # Tipos de TypeScript
        └── utils/                # URL de la API, formato de precios y sesión guardada en el navegador
```

## Requisitos

- **Node.js 22 (desde 22.12) o 24.** Son las versiones que declara `engines` en el backend, y Render las usa para elegir con cuál correr. También cumplen lo que pide Vite 8 en el frontend.
- **npm** (incluido con Node).
- Git.

## Instalación y ejecución local

Hay que levantar **ambos servidores** en dos terminales distintas.

### 1. Clonar el repositorio

```bash
git clone https://github.com/B3RZVS/MuebleriaHnosJota_FullStack.git
cd MuebleriaHnosJota_FullStack
```

### 2. Backend (puerto 3000)

```bash
cd backend
npm install
cp .env.example .env      # en PowerShell: Copy-Item .env.example .env
# Completar MONGODB_URI en .env antes de iniciar el servidor
npm run seed:products     # carga el catálogo una vez, solo si la colección está vacía
npm run promote:admin -- correo@ejemplo.com   # opcional: asigna rol admin a un usuario
npm run dev               # con recarga automática (nodemon)
```

El mismo comando carga el catálogo en Atlas si `MONGODB_URI` apunta a esa base. Ejecutalo una sola vez por base vacía; si ya hay productos, el script termina con un error sin sobrescribirlos.

Para correrlo sin recarga automática: `npm start`.

Si todo salió bien, la consola muestra `Servidor escuchando en http://localhost:3000`. Podés comprobarlo abriendo http://localhost:3000/api/productos.

### 3. Frontend (puerto 5173)

En otra terminal, desde la raíz del repositorio:

```bash
cd client
npm install
npm run dev
```

Abrí http://localhost:5173. Sin configuración adicional, el cliente apunta a `http://localhost:3000`.

### Otros comandos del frontend

| Comando | Qué hace |
|---|---|
| `npm run build` | Chequea tipos (`tsc -b`) y genera el build de producción en `client/dist` |
| `npm run preview` | Sirve localmente el build generado |
| `npm run lint` | Ejecuta ESLint |
| `npm run format` | Ordena el código con Prettier |

## Calidad de código

Desde la raíz del repositorio:

```bash
npm install       # activa los hooks de git
npm run lint      # ESLint en backend y client
npm run format    # Prettier en backend y client
```

Cada commit pasa por Husky: lint-staged corre ESLint y Prettier sobre los archivos preparados, y commitlint controla que el mensaje siga Conventional Commits (por ejemplo `fix: corrige el total del carrito`).

## Variables de entorno

### Backend (`backend/.env`)

| Variable | Obligatoria | Descripción |
|---|---|---|
| `PORT` | No (default `3000`) | Puerto del servidor. Render lo inyecta automáticamente. |
| `CLIENT_ORIGIN` | No en local, **sí en producción** | Origen(es) del frontend autorizados por CORS, separados por coma. Sin `/` al final. Ej: `https://quiet-douhua-d3c51b.netlify.app` |
| `SESSION_SECRET` | **Sí si `NODE_ENV=production`** | Texto largo y secreto para firmar la cookie de sesión. |
| `JWT_SECRET` | **Sí** | Texto largo y secreto para firmar y verificar los JWT del login. |
| `MONGODB_URI` | **Sí** | URI de conexión a MongoDB. Mantenerla privada y no subir `.env` al repositorio. |
| `NODE_ENV` | En producción | Debe ser `production` para activar la cookie segura. |

Si `CLIENT_ORIGIN` no está definida, se permiten `http://localhost:5173` y `http://127.0.0.1:5173`.

### Frontend (`client/.env`)

Se copia desde `client/.env.example`.

| Variable | Obligatoria | Descripción |
|---|---|---|
| `VITE_API_URL` | No en local, **sí en producción** | URL base del backend, sin `/` al final. Por defecto `http://localhost:3000`. |

> Vite incorpora las variables `VITE_*` **durante el build**. Si cambiás `VITE_API_URL`, hay que volver a desplegar el frontend.

## API REST

Base URL: `http://localhost:3000` (local) o la URL de Render (producción).

### Autenticación

| Método | Ruta | Cuerpo | Descripción |
|---|---|---|---|
| `POST` | `/api/auth/registro` | `{ nombre, email, password }` | Crea el usuario y responde `201`. La contraseña se guarda hasheada. |
| `POST` | `/api/auth/login` | `{ email, password }` | Valida las credenciales y devuelve `{ mensaje, token, usuario }`. El token vence a las 24 horas. |
| `GET` | `/api/auth/perfil` | — | Devuelve `{ usuario }` de la sesión. Requiere `Authorization: Bearer <token>`; responde `401` si el token falta, es inválido o expiró. |

### Productos

| Método | Ruta | Descripción |
|---|---|---|
| `GET` | `/api/productos` | Lista todos los productos |
| `GET` | `/api/productos/:id` | Detalle de un producto (`400` si el id no es válido, `404` si no existe) |
| `POST` | `/api/productos` | Crea y persiste un producto (`201`); requiere `nombre` y `precio`, y devuelve `400` ante errores de validación |
| `PUT` | `/api/productos/:id` | Reemplaza el producto completo (`200`); `400` si el id o los datos no son válidos, `404` si no existe |
| `DELETE` | `/api/productos/:id` | Elimina el producto y lo devuelve (`200`); `400` si el id no es válido, `404` si no existe |

Los `GET` son públicos. Las rutas `POST`, `PUT` y `DELETE` requieren `Authorization: Bearer <token>` de un usuario con rol `admin`; si falta el token responden `401` y si el usuario no es admin, `403`.

Los productos devuelven un `id` de MongoDB como texto y los campos `nombre`, `descripcion`, `precio`, `stock` e `imagenUrl`. `destacado` y `especificaciones` son opcionales para mantener la interfaz actual. Los productos nuevos también traen `createdAt` y `updatedAt`.

El cuerpo de `POST` y `PUT` es un objeto JSON con `nombre` y `precio` obligatorios. También admite los campos opcionales `descripcion`, `stock`, `imagenUrl`, `destacado` y `especificaciones`; cualquier otro campo se ignora. En el `PUT`, el opcional que no se envía queda vacío.

Validaciones: `precio` no puede ser negativo, `stock` tiene que ser un entero mayor o igual a cero, `imagenUrl` una URL que empiece con `http` o `https`, y `especificaciones` un objeto con valores de texto.

### Carrito

El carrito pertenece a la sesión del visitante, por lo que las peticiones deben enviarse con cookies (`credentials: 'include'`). Todas las respuestas devuelven el carrito completo: `{ items, totalItems, total }`. Cada producto admite hasta 99 unidades y no puede pasar su stock (`400`). Si un producto se elimina del catálogo, sale solo del carrito.

| Método | Ruta | Cuerpo | Descripción |
|---|---|---|---|
| `GET` | `/api/carrito` | — | Obtiene el carrito actual |
| `POST` | `/api/carrito/items` | `{ productoId, cantidad? }` | Agrega un producto (cantidad por defecto: 1) |
| `PATCH` | `/api/carrito/items/:productoId` | `{ cantidad }` | Cambia la cantidad de un ítem |
| `DELETE` | `/api/carrito/items/:productoId` | — | Quita un ítem |
| `DELETE` | `/api/carrito` | — | Vacía el carrito |

### Pedidos

Las dos rutas requieren `Authorization: Bearer <token>`; sin token responden `401`.

| Método | Ruta | Cuerpo | Descripción |
|---|---|---|---|
| `POST` | `/api/pedidos` | `{ productos: [{ productoId, cantidad }] }` | Crea el pedido del usuario, descuenta el stock y responde `201` con el pedido. |
| `GET` | `/api/pedidos/mis-pedidos` | — | Lista los pedidos del usuario, del más nuevo al más viejo. |

Cada pedido tiene `id`, `usuario`, `productos` (con `producto`, `nombre`, `cantidad`, `precio` y `subtotal`), `total` y `fechaPedido`. El cliente manda solo ids y cantidades: precios, subtotales y total salen del catálogo. Si un producto viene repetido, se suman las cantidades.

Responde `400` si la lista está vacía, si un id no es válido o si una cantidad no es un entero mayor que cero; `404` si un producto no existe, y `409` si no alcanza el stock.

### Contacto

| Método | Ruta | Cuerpo | Descripción |
|---|---|---|---|
| `POST` | `/api/contacto` | `{ nombre, email, mensaje }` | Guarda la consulta en MongoDB y responde `201`. Nombre de al menos 3 caracteres, email válido y mensaje no vacío; si no, `400`. |

### Formato de errores

Los errores se devuelven como JSON: `{ "mensaje": "..." }`. Los de validación de Mongoose responden `400` y una clave repetida `409`. En errores `5xx` el mensaje es genérico para no exponer detalles internos.

## Arquitectura y decisiones técnicas

```mermaid
flowchart LR
    U[Navegador] -->|HTML / JS / CSS| N[Netlify<br/>React SPA]
    U -->|fetch + cookie de sesión + token JWT| R[Render<br/>API Express]
    R --> S[(Sesión<br/>carrito)]
    R --> P[(MongoDB Atlas<br/>productos, consultas, usuarios y pedidos)]
```

### Backend en capas

El backend separa responsabilidades en cuatro capas: **routes → controllers → services → repositories**.

- **Routes**: solo declaran qué ruta llama a qué controlador.
- **Controllers**: validan la entrada (tipos, cantidades) y traducen el resultado a HTTP.
- **Services**: contienen las reglas de negocio, como calcular subtotales y totales o verificar que el producto exista y tenga stock.
- **Repositories**: son el único lugar que sabe de dónde salen los datos.

Los errores llegan todos al mismo middleware, que traduce los de Mongoose a `400` o `409` y responde `{ mensaje }`.

Los productos, las consultas de contacto, los usuarios y los pedidos se persisten en MongoDB mediante Mongoose. La carga inicial del catálogo se ejecuta con `npm run seed:products` y solo se permite cuando la colección está vacía.

### Carrito en la sesión del servidor

El carrito se guarda en la sesión (`express-session`), así se puede armar sin tener cuenta. Los precios quedan bajo control del servidor: el cliente envía solo `productoId` y `cantidad`, y el backend calcula precios y totales a partir del catálogo.

Para comprar sí hace falta iniciar sesión. El pedido se crea con el token y queda guardado en MongoDB a nombre del usuario. Al cerrar sesión el carrito se vacía, para que la próxima persona que use el navegador no lo vea.

### Pedidos y stock

- El stock se descuenta producto por producto con una actualización que solo se aplica si `stock >= cantidad`. Si dos personas compran la última unidad al mismo tiempo, una recibe `409` y el stock no queda negativo.
- Si un descuento falla a mitad del pedido, se devuelve el stock que ya se había descontado y el pedido no se guarda.
- El pedido copia el nombre y el precio de cada producto. Si después se edita o se borra el producto, el historial no cambia.

### Cookies entre dominios distintos

Frontend (Netlify) y API (Render) están en dominios diferentes, así que la cookie de sesión es *cross-site*. Para que el navegador la envíe en producción:

- `sameSite: 'none'` y `secure: true` en la cookie.
- `proxy: true`, porque Render termina el HTTPS antes de llegar a Express.
- CORS con `credentials: true` y una lista explícita de orígenes (no `*`).
- `credentials: 'include'` en los `fetch` del carrito.
- En local se usa `sameSite: 'lax'` y `secure: false`, porque ahí no hay HTTPS.

### Seguridad básica

- La app **no arranca** en producción sin `SESSION_SECRET`.
- Los JWT se firman con `JWT_SECRET` y expiran a las 24 horas; las rutas privadas de la API se validan con un middleware.
- El alta, la edición y la baja de productos requieren rol `admin`; el registro crea usuarios con rol `cliente`.
- Crear y ver pedidos requiere token, y cada usuario ve solo los suyos.
- La cookie es `httpOnly` y expira a las 24 horas.
- Los errores 500 no revelan el mensaje original.
- Las entradas de productos, carrito, pedidos y formulario de contacto se validan en el servidor.
- El alta y la edición de productos solo toman los campos del esquema, así no se puede elegir el `_id`.

### Frontend

- **TanStack Query** gestiona la carga de productos, del perfil y de los pedidos (estados de carga, error y reintentos). Se configuró con un solo reintento para que los errores aparezcan rápido. Al editar o eliminar un producto vuelve a pedir el catálogo y el carrito, y después de una compra vuelve a pedir el catálogo y los pedidos, así el detalle muestra el stock nuevo.
- **Context API** maneja dos estados globales: la sesión (`AuthContext`) y el carrito (`CartContext`).
- La sesión (token y usuario) se guarda en `localStorage`. Al recargar, `AuthContext` valida el token con `GET /api/auth/perfil`: si la API responde `401` cierra la sesión, y si no hay respuesta la mantiene.
- `fetchConAuth` (`services/apiClient.ts`) agrega `Authorization: Bearer <token>` a las peticiones privadas. Si alguna recibe `401`, `AuthContext` cierra la sesión.
- `ProtectedRoute` protege `/perfil`, `/mis-pedidos` y las rutas `/admin/*`. Sin sesión manda a `/login`, y después del login vuelve a la página pedida. Con `soloAdmin`, a un usuario sin rol admin lo manda al inicio.
- "Finalizar compra" (`CartModal`) manda el carrito a `POST /api/pedidos` con el token y, si sale bien, lo vacía. `CartContext` también lo vacía cuando se cierra la sesión.
- La respuesta del carrito se **valida en tiempo de ejecución** (`esCarrito`) antes de usarla, para que un formato inesperado produzca un error claro y no una pantalla rota.
- La URL de la API se centraliza en `utils/urls.ts` y se configura con `VITE_API_URL`.
- Un hook por operación (`useProductosApi`, `useProductoApi`, `useActualizarProducto`, `useEliminarProducto`, `useLogin`, `useRegistro`) mantiene los componentes simples.
- El mismo formulario (`ProductoCreate`) sirve para crear y para editar.

### Imágenes

Las imágenes de los productos se sirven desde un repositorio aparte publicado con GitHub Pages, lo que mantiene este repo liviano y evita servir archivos estáticos desde la API.

## Despliegue

### Base de datos en MongoDB Atlas

1. Crear un cluster gratuito (M0).
2. En **Database Access**, crear un usuario de base de datos con contraseña.
3. En **Network Access**, permitir `0.0.0.0/0` para que Render pueda conectarse.
4. En **Connect → Drivers**, copiar la URI, reemplazar `<password>` y agregar el nombre de la base antes del `?`:

   ```
   mongodb+srv://<usuario>:<password>@<cluster>.mongodb.net/<base>?retryWrites=true&w=majority
   ```

5. Usar esa URI como `MONGODB_URI` en Render. Para cargar el catálogo, correr una vez `npm run seed:products` en local con la misma URI.

Para desarrollo conviene usar otra base del mismo cluster (otro nombre en la URI), así las pruebas locales no tocan los datos de producción.

### Backend en Render

1. Crear un **Web Service** y conectar el repositorio.
2. Configurar:

   | Campo | Valor |
   |---|---|
   | Root Directory | `backend` |
   | Build Command | `npm install` |
   | Start Command | `npm start` |

3. Agregar las variables de entorno:

   ```
   NODE_ENV=production
   SESSION_SECRET=<texto largo y aleatorio>
   JWT_SECRET=<texto largo y aleatorio>
   CLIENT_ORIGIN=https://quiet-douhua-d3c51b.netlify.app
   MONGODB_URI=<URI privada de MongoDB Atlas>
   ```

   `PORT` lo asigna Render automáticamente. `CLIENT_ORIGIN` va sin barra final: CORS compara el origen de forma exacta.

### Frontend en Netlify

1. Crear un sitio nuevo desde el repositorio.
2. Configurar:

   | Campo | Valor |
   |---|---|
   | Base directory | `client` |
   | Build command | `npm run build` |
   | Publish directory | `client/dist` |

3. Agregar la variable de entorno:

   ```
   VITE_API_URL=https://muebleriahnosjota-back.onrender.com
   ```

4. El archivo `client/public/_redirects` (`/* /index.html 200`) hace que recargar o entrar directo a rutas como `/productos/:id` funcione en lugar de dar 404.

### Orden recomendado

1. Crear la base en Atlas y copiar su URI.
2. Desplegar el backend con esa URI en `MONGODB_URI` y copiar su URL.
3. Desplegar el frontend con esa URL en `VITE_API_URL`.
4. Volver a Render y completar `CLIENT_ORIGIN` con la URL de Netlify.
5. Registrar en el sitio la cuenta que va a administrar el catálogo y darle el rol con `npm run promote:admin -- correo@ejemplo.com`, corriendo el comando en local con la `MONGODB_URI` de Atlas.

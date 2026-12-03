# Proyecto de grado ADSO | ACME E-commerce

Plataforma de comercio electrónico desarrollada como proyecto de grado durante la formación en **Tecnología en Análisis y Desarrollo de Software (ADSO) del SENA**. El objetivo fue integrar una tienda web, una API y un panel administrativo, aplicando prácticas de desarrollo y decisiones técnicas cercanas a un entorno profesional.

La arquitectura está preparada para un despliegue de producción. El proyecto está desplegado y configurado en **sandbox** para fines académicos y de simulación; los pagos de Wompi se realizan en modo de pruebas y no representan cobros reales.

**Entorno documentado:** [Tienda](https://acme-1zib.onrender.com) · [API](https://priyecto-e-comerce-acme.onrender.com)

## Funcionalidades principales

- **Tienda:** catálogo de productos sincronizado con la API, carrito persistente en el navegador, perfil de usuario e historial de pedidos.
- **Autenticación:** registro e inicio de sesión con JWT, roles de usuario y administración, y estados de cuenta activo o suspendido.
- **Administración:** creación, edición y eliminación de productos; control de inventario; gestión de usuarios; consulta de pedidos y actualización de sus estados.
- **Pagos:** creación de órdenes antes de iniciar el pago, integración con el checkout de Wompi y confirmación de transacciones aprobadas mediante webhook.
- **Imágenes:** carga de imágenes de productos a Cloudinary desde el panel administrativo.

## Tecnologías

| Categoría | Tecnologías |
| --- | --- |
| Frontend | HTML, CSS y JavaScript (vanilla) |
| Backend | Node.js y Express.js |
| Base de datos | MongoDB y Mongoose |
| Validación y seguridad | Zod, JWT, bcrypt, `express-rate-limit`, CORS con lista de orígenes permitidos |
| Servicios externos | Wompi para pagos, Cloudinary para imágenes, Render para despliegue |
| Pruebas | Jest, Supertest y MongoDB Memory Server |

## Arquitectura y flujo de datos

La interfaz estática se comunica con la API mediante solicitudes HTTP. El backend contiene las rutas, validaciones, reglas de negocio y acceso a MongoDB. Cloudinary almacena las imágenes de productos y Wompi gestiona el checkout y notifica el resultado del pago a la API.

```mermaid
flowchart LR
    Browser["Tienda web y panel administrativo"] -->|"HTTP / JSON"| API["API Node.js / Express"]
    API -->|"Mongoose"| DB[("MongoDB")]
    API -->|"Carga de imágenes"| Cloudinary["Cloudinary"]
    Browser -->|"Redirección al checkout"| Wompi["Wompi · sandbox"]
    Wompi -->|"Webhook de transacción"| API
```

En el flujo de pago, el backend valida el carrito con los productos y precios almacenados, crea una orden pendiente y genera la referencia de pago. Después del checkout, Wompi envía el evento de transacción: la API valida su firma y, si el pago fue aprobado, actualiza la orden y descuenta el inventario dentro de una transacción de MongoDB.

## Decisiones técnicas y aspectos destacados

- **La orden existe antes del pago:** permite mantener un registro del pedido y asociarlo a su sesión de pago desde el inicio del proceso.
- **Validación del webhook:** se comprueba la firma de integridad SHA-256 y se procesan solo los eventos y estados esperados.
- **Procesamiento idempotente:** se evita volver a aplicar una transacción ya registrada o una orden ya pagada.
- **Actualización atómica del inventario:** el cambio de stock y el estado pagado de la orden se confirman juntos; si una operación falla, la transacción se revierte.
- **Validación de solicitudes:** Zod valida datos de entrada en rutas críticas y la API aplica límites de solicitudes en rutas generales y de autenticación.
- **Gestión administrativa paginada:** los listados de productos, pedidos y usuarios entregan información de paginación para facilitar su consulta.

## Estructura del proyecto

- `index.html`, páginas HTML, `STYLE.css` y scripts en la raíz: interfaz de la tienda.
- `admin.html`, `admin.css` y `admin.js`: panel administrativo.
- `backend/routes/`: rutas de la API.
- `backend/controllers/`: lógica de autenticación, pedidos y pagos.
- `backend/*.model.js`: modelos de MongoDB.
- `backend/__tests__/`: pruebas automatizadas.
- `images/`: recursos gráficos locales de la interfaz.

## Instalación y configuración local

### Requisitos

- Node.js 18 o superior y npm.
- MongoDB 7 o una instancia de MongoDB Atlas.

### Preparar el backend

```bash
git clone https://github.com/armq0102/Proyecto-E-Commerce-ACME.git
cd Proyecto-E-Commerce-ACME/backend
npm install
cp .env.example .env
```

Edita `backend/.env` con los valores de tu entorno. Como mínimo, configura la conexión `MONGO_URI` y un `JWT_SECRET`. Para las funciones integradas, completa las credenciales de sandbox de Wompi (`WOMPI_PUBLIC_KEY_TEST` y `WOMPI_INTEGRITY_SECRET_TEST`) y las variables de Cloudinary (`CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY` y `CLOUDINARY_API_SECRET`). Configura también `FRONTEND_URL` para el origen desde el que servirás la interfaz. No subas archivos `.env` con credenciales reales.

Inicia el servidor desde `backend/`:

```bash
npm run dev
```

El servidor queda disponible por defecto en `http://localhost:3000`. Para probar la interfaz localmente, sírvela desde la raíz del proyecto en `http://localhost:5500` y configura `config.js` para usar la API local en `http://localhost:3000/api`.

El script opcional `npm run seed` **elimina y vuelve a crear los productos y usuarios** de la base conectada. Úsalo solo con una base de datos de desarrollo que puedas reinicializar.

### Pruebas

Desde `backend/`:

```bash
npm test
```

Las pruebas están configuradas con Jest, Supertest y MongoDB Memory Server. Este comando ejecuta las pruebas existentes; no implica que se hayan ejecutado en cada cambio.

## Endpoints principales

| Área | Método y ruta |
| --- | --- |
| Autenticación | `POST /api/auth/register`, `POST /api/auth/login`, `GET /api/auth/me`, `PUT /api/auth/update` |
| Productos | `GET /api/products` |
| Pedidos | `POST /api/orders`, `GET /api/orders` |
| Pagos | `POST /api/payments/create-transaction`, `POST /api/payments/webhook` |
| Administración | `GET /api/admin/products`, `POST /api/admin/products`, `PUT /api/admin/products/:id`, `GET /api/admin/orders`, `PATCH /api/admin/orders/:id/status`, `GET /api/admin/users`, `PATCH /api/admin/users/:id/status` |

## Despliegue y alcance

El proyecto está configurado para desplegar sus componentes en Render y utiliza MongoDB Atlas, Cloudinary y Wompi. El entorno actual es sandbox, con fines académicos y de simulación. La arquitectura está preparada para un despliegue de producción, pero este README no afirma que el sistema esté procesando pagos reales ni operando en producción.

---

Proyecto de grado desarrollado por **Anthony Martinez** en el marco de la formación ADSO del SENA.
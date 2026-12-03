# ACME | Plataforma de comercio electrónico

Aplicación full-stack de comercio electrónico para una tienda de moda. Incluye una tienda web, una API REST y un panel de administración. El proyecto está preparado para despliegue en producción; el entorno de demostración y las transacciones de pago se mantienen en modo sandbox.

## Funcionalidades

- Catálogo de productos y carrito de compras persistente.
- Registro, inicio de sesión, perfil e historial de pedidos.
- Panel administrativo para productos, inventario, pedidos y usuarios.
- Flujo de pago integrado con Wompi y confirmación de transacciones mediante webhook.
- Gestión de imágenes de productos con Cloudinary.
- Validación de datos, autenticación JWT, contraseñas con bcrypt y límites de solicitudes.

## Tecnologías

| Área | Tecnologías |
| --- | --- |
| Frontend | HTML, CSS y JavaScript |
| Backend | Node.js, Express y JavaScript |
| Base de datos | MongoDB y Mongoose |
| Validación y autenticación | Zod, JWT y bcrypt |
| Pagos e imágenes | Wompi y Cloudinary |
| Pruebas | Jest, Supertest y MongoDB Memory Server |

## Estructura

- `index.html`, páginas HTML, hojas de estilo y scripts: interfaz de la tienda.
- `admin.html`, `admin.js` y `admin.css`: panel de administración.
- `backend/`: API, modelos, rutas, servicios y pruebas.
- `images/`: recursos gráficos de la interfaz.

## Ejecución local

**Requisitos:** Node.js 18 o superior, npm y una instancia de MongoDB local o en MongoDB Atlas.

```bash
git clone https://github.com/armq0102/Proyecto-E-Commerce-ACME.git
cd Proyecto-E-Commerce-ACME/backend
npm install
cp .env.example .env
```

Completa `.env` con la conexión a MongoDB y `JWT_SECRET`. Configura las credenciales de Wompi y Cloudinary para probar los pagos y la carga de imágenes. No uses credenciales reales en el entorno de demostración ni las publiques en el repositorio.

Inicia la API:

```bash
npm run dev
```

Para ejecutar la interfaz localmente, sírvela desde la raíz del proyecto en `http://localhost:5500` y configura `config.js` para apuntar a `http://localhost:3000/api`.

## Pruebas

Desde `backend/`:

```bash
npm test
```

Las pruebas actuales cubren flujos de autenticación y creación de transacciones de pago.

## Flujo de pago

1. El frontend solicita la creación de una transacción.
2. La API crea la orden pendiente y prepara el pago con Wompi.
3. Wompi notifica el resultado mediante un webhook.
4. La API valida la notificación y actualiza el estado de la orden y el inventario.

La integración se prueba en sandbox: no procesa cobros reales. Para un despliegue con pagos reales se deben configurar las credenciales de producción y los servicios correspondientes.

## Configuración

`backend/.env.example` documenta las variables de entorno. Entre ellas están `MONGO_URI`, `JWT_SECRET`, `FRONTEND_URL`, las credenciales de Wompi y la configuración de Cloudinary. Los archivos `.env` con valores reales no deben subirse a GitHub.

---

Proyecto académico desarrollado por **Anthony Martinez**.
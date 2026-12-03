# ACME E-commerce | Proyecto de grado ADSO

Este fue mi proyecto de grado para la Tecnología en Análisis y Desarrollo de Software (ADSO) del SENA. Desarrollé una tienda virtual con catálogo, carrito, cuentas de usuario, pagos y un panel de administración. Quise integrar en un solo proyecto el frontend, una API y una base de datos, y trabajar el flujo completo de pedidos e inventario.

La aplicación está desplegada en Render en un entorno sandbox con fines académicos y de simulación. La arquitectura está preparada para un despliegue de producción, pero los pagos se realizan con Wompi en modo de pruebas y no se procesan cobros reales.

**Entorno documentado:** [Tienda](https://acme-1zib.onrender.com) · [API](https://priyecto-e-comerce-acme.onrender.com)

## Qué permite hacer

- Consultar productos, agregarlos a un carrito y revisar el historial de pedidos.
- Crear una cuenta e iniciar sesión con autenticación JWT.
- Administrar productos, inventario, usuarios y estados de pedidos desde un panel protegido por rol.
- Iniciar un pago en el checkout de Wompi y recibir su resultado mediante un webhook.
- Subir imágenes de productos a Cloudinary desde el panel administrativo.

## Lenguajes y tecnologías

- **Lenguajes:** JavaScript, HTML y CSS. JavaScript se utiliza en el frontend y el backend.
- **Frontend:** HTML, CSS y JavaScript sin frameworks.
- **Backend:** Node.js y Express.
- **Base de datos:** MongoDB y Mongoose.
- **Autenticación y validación:** JWT, bcrypt y Zod.
- **Seguridad de solicitudes:** `express-rate-limit`, CORS con orígenes permitidos y validación de la firma SHA-256 de los webhooks.
- **Servicios externos:** Wompi para el flujo de pago, Cloudinary para imágenes y Render para el despliegue.
- **Pruebas:** Jest, Supertest y MongoDB Memory Server.

## Cómo funciona

La tienda web y el panel administrativo son páginas estáticas que envían solicitudes HTTP a una API hecha con Express. La API aplica las reglas de negocio y lee o guarda usuarios, productos y pedidos en MongoDB mediante Mongoose. Las imágenes se envían a Cloudinary.

Para pagar, el usuario inicia el proceso desde la tienda y la API valida los productos y las cantidades con la información guardada en la base de datos. El backend crea primero una orden pendiente y prepara la redirección al checkout de Wompi. Cuando Wompi envía el webhook, la API comprueba la firma y el estado de la transacción. Si el pago fue aprobado, actualiza el pedido y descuenta el inventario dentro de una transacción de MongoDB.

## Decisiones técnicas que vale la pena destacar

- La orden se guarda antes de iniciar el pago, de modo que el pedido y la sesión de pago quedan relacionados desde el comienzo.
- El total se calcula en el backend a partir de los productos almacenados, en lugar de confiar en los precios enviados por el navegador.
- El webhook valida la firma de integridad y comprueba si la transacción ya fue procesada para evitar duplicar cambios.
- La confirmación del pedido y el descuento del inventario se realizan juntos. Si falla la actualización del stock, se revierte la transacción.
- Las rutas administrativas validan los datos recibidos y entregan los listados de productos, pedidos y usuarios de forma paginada.

## Estructura

- `index.html`, otras páginas HTML, `STYLE.css` y scripts en la raíz: tienda web.
- `admin.html`, `admin.css` y `admin.js`: panel de administración.
- `backend/routes/` y `backend/controllers/`: API y lógica de las operaciones.
- `backend/*.model.js`: modelos de MongoDB.
- `backend/__tests__/`: pruebas automatizadas.
- `images/`: recursos gráficos locales.

## Ejecutar localmente

Necesitas Node.js 18 o superior, npm y una instancia de MongoDB 7 o MongoDB Atlas.

```bash
git clone https://github.com/armq0102/Proyecto-E-Commerce-ACME.git
cd Proyecto-E-Commerce-ACME/backend
npm install
cp .env.example .env
```

Completa `backend/.env` con, al menos, `MONGO_URI` y `JWT_SECRET`. Para probar los pagos en sandbox configura `WOMPI_PUBLIC_KEY_TEST` y `WOMPI_INTEGRITY_SECRET_TEST`; para cargar imágenes, configura `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY` y `CLOUDINARY_API_SECRET`. Ajusta `FRONTEND_URL` al origen desde el que servirás la interfaz. No subas credenciales reales al repositorio.

Inicia la API desde `backend/`:

```bash
npm run dev
```

Por defecto, la API escucha en `http://localhost:3000`. Para probar el frontend, sirve la raíz del proyecto en `http://localhost:5500` y cambia `config.js` para apuntar a `http://localhost:3000/api`.

El comando `npm run seed` borra los productos y usuarios actuales de la base conectada y los vuelve a crear con datos de ejemplo. Úsalo solo en una base de desarrollo que puedas reinicializar.

## Pruebas

Desde `backend/`, ejecuta:

```bash
npm test
```

El proyecto incluye pruebas de backend configuradas con Jest, Supertest y MongoDB Memory Server.

## Rutas principales de la API

- **Autenticación:** `POST /api/auth/register`, `POST /api/auth/login`, `GET /api/auth/me`, `PUT /api/auth/update`.
- **Productos:** `GET /api/products`.
- **Pedidos:** `POST /api/orders`, `GET /api/orders`.
- **Pagos:** `POST /api/payments/create-transaction`, `POST /api/payments/webhook`.
- **Administración:** productos, pedidos y usuarios bajo `/api/admin/`.

## Estado y alcance

Este es un proyecto académico con enfoque profesional. Está desplegado en sandbox para simulación y pruebas; no procesa pagos reales. La arquitectura está preparada para un despliegue de producción, sujeto a la configuración de los servicios y credenciales correspondientes.

---

Desarrollado por **Anthony Martinez** como proyecto de grado ADSO del SENA.
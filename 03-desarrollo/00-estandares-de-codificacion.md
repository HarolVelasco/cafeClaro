# Estándares de codificación — Café Claro

## Backend (PHP)

- Cada recurso de la API vive en su propio archivo dentro de `api/` (`auth.php`,
  `products.php`, `order.php`, `orders.php`, `promotions.php`, `metrics.php`), y responde
  según el método HTTP recibido (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`).
- Toda respuesta se entrega como JSON con `Content-Type: application/json; charset=utf-8` y
  la bandera `JSON_UNESCAPED_UNICODE` para conservar tildes y `ñ`.
- Todas las respuestas siguen el mismo contrato: `{"ok": true|false, ...}`, con `message`
  cuando `ok` es `false`.
- Toda consulta a la base de datos se hace con sentencias preparadas de PDO
  (`$connection->prepare(...)->execute([...])`) — nunca concatenando valores en el SQL.
- Las contraseñas se generan con `password_hash()` y se verifican con `password_verify()`.
- Cada endpoint que requiere permisos de administrador valida el rol en el servidor mediante
  una función guardia (`admin_only()` / `require_admin()`) antes de tocar la base de datos.
- Los errores no controlados se capturan con `try/catch (Throwable $error)`, se registran con
  `error_log()` y se responde un mensaje genérico al cliente (para no filtrar detalles
  internos como rutas o mensajes de PDO).
- La configuración sensible (credenciales de BD y de WhatsApp Cloud API) vive únicamente en
  `api/config.php`, que no debe subirse a un repositorio público con valores reales.

## Frontend (HTML/CSS/JS)

- JavaScript "vanilla", sin frameworks ni dependencias externas de build.
- `portal.js` centraliza las llamadas de autenticación (`api()` como helper de `fetch`) para
  evitar duplicar el manejo de errores de red en cada página.
- Las validaciones de formulario se hacen primero en el cliente (experiencia inmediata) y se
  repiten siempre en el servidor (seguridad real).
- Nombres de variables y comentarios en español, consistente con el dominio del negocio.
- Separación por archivo según pantalla: `script.js` (sitio público), `admin.js` (panel
  administrativo), `portal.js` (autenticación compartida).

## Base de datos

- Nombres de tablas y columnas en español, en minúsculas y con guiones bajos
  (`snake_case`): `pedido_detalles`, `cantidad_disponible`.
- Toda tabla transaccional referencia sus tablas relacionadas mediante llaves foráneas
  explícitas (`CONSTRAINT fk_...`).
- Los estados (`estado`, `rol`) se modelan con `ENUM` para restringir valores válidos desde la
  propia base de datos.
- Charset `utf8mb4` en toda la base para soportar acentuación y emojis si se llegan a usar en
  mensajes de promoción.

## Convención de nombres del proyecto

- Nombre visible / de marca: **Café Claro**.
- Identificador de carpeta y repositorio: `cafe-claro` (minúsculas, sin tildes, con guion).
- Identificador de base de datos: `cafe_claro` (minúsculas, sin tildes, con guion bajo, por
  restricción de MySQL sobre el uso de guiones en nombres de base de datos).

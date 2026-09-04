# Manual de instalación — Café Claro

Instalación local sobre **XAMPP** (Apache + MySQL + PHP). El código fuente completo está en
`03-desarrollo/cafe-claro/`.

## 1. Requisitos previos

- XAMPP con PHP 7.4 o superior (extensión `pdo_mysql` habilitada, viene por defecto en XAMPP).
- Navegador web actualizado (Chrome, Firefox o Edge).
- Opcional: cuenta de WhatsApp Cloud API (Meta) si se va a probar el envío de promociones.

## 2. Pasos de instalación

1. Instala y abre **XAMPP**.
2. En el panel de control de XAMPP, enciende los servicios **Apache** y **MySQL**.
3. Copia la carpeta `03-desarrollo/cafe-claro` de este repositorio dentro de
   `C:\xampp\htdocs\cafe-claro` (en Windows) o `/opt/lampp/htdocs/cafe-claro` (en Linux).
4. Abre `http://localhost/phpmyadmin` en el navegador.
5. Ve a la pestaña **Importar**, selecciona el archivo `database.sql` (dentro de
   `cafe-claro/`) y ejecuta la importación. Esto crea la base de datos `cafe_claro` con sus
   tablas y datos de ejemplo (3 productos y 1 usuario administrador).
6. Abre `http://localhost/cafe-claro/` en el navegador para ver el sitio.

> **Importante:** no abras `index.html` haciendo doble clic desde el explorador de archivos.
> El sitio usa PHP y `fetch()`, que solo funcionan servidos por Apache a través de una URL
> `http://localhost/...`.

## 3. Configuración de conexión a base de datos

Por defecto, `api/config.php` usa:

| Parámetro | Valor por defecto |
|---|---|
| Host | `127.0.0.1` |
| Base de datos | `cafe_claro` |
| Usuario | `root` |
| Contraseña | (vacía) |

Si tu instalación de XAMPP tiene contraseña para MySQL, actualiza `DB_PASS` en
`api/config.php` antes de probar el formulario.

## 4. Crear el primer usuario administrador

1. Registra una cuenta normal desde `http://localhost/cafe-claro/register.html`.
2. En phpMyAdmin, ejecuta sobre la base `cafe_claro`:
   ```sql
   UPDATE usuarios SET rol = 'administrador' WHERE correo = 'tu-correo@ejemplo.com';
   ```
3. Cierra sesión y vuelve a iniciar sesión para que aparezca el panel administrativo
   (`admin.html`).

## 5. Configurar el envío de promociones por WhatsApp (opcional)

1. Crea una app de **WhatsApp Cloud API** en el portal de desarrolladores de Meta.
2. Obtén el token de acceso permanente y el ID de número de teléfono de esa app.
3. Edita `api/config.php` y completa:
   ```php
   const WHATSAPP_ACCESS_TOKEN = 'tu-token-de-meta';
   const WHATSAPP_PHONE_NUMBER_ID = '1234567890';
   ```
4. Los clientes deben registrarse con su número en formato internacional, por ejemplo
   `+573001234567`, para poder recibir promociones.

> Meta exige una plantilla aprobada para iniciar conversaciones promocionales fuera de la
> ventana de 24 horas; el endpoint incluido usa mensajes de texto simples, válidos dentro de
> una conversación abierta. Para campañas masivas iniciadas por la empresa, adapta la función
> `send_whatsapp()` en `api/promotions.php` para usar el nombre y los parámetros de tu
> plantilla aprobada.

## 6. Migración si ya tenías una instalación previa sin promociones/teléfono

Si instalaste una versión anterior de la base de datos (sin la tabla `promociones` ni la
columna `telefono`), ejecuta en phpMyAdmin:

```sql
ALTER TABLE usuarios ADD COLUMN telefono VARCHAR(20) NOT NULL DEFAULT '' AFTER correo;

CREATE TABLE promociones (
    id INT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    titulo VARCHAR(120) NOT NULL,
    mensaje TEXT NOT NULL,
    activa TINYINT(1) NOT NULL DEFAULT 1,
    creado_por INT UNSIGNED NULL,
    creado_en TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    actualizado_en TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

## 7. Verificación de la instalación

- [ ] `http://localhost/cafe-claro/` carga el catálogo con al menos 3 productos.
- [ ] Es posible registrarse y ver la sesión iniciada.
- [ ] Un pedido de prueba queda registrado en la tabla `pedidos` de phpMyAdmin.
- [ ] Con el usuario elevado a `administrador`, `admin.html` muestra inventario y pedidos.

Si algún punto falla, revisa que Apache y MySQL estén encendidos en el panel de XAMPP y que
`api/config.php` tenga las credenciales correctas.

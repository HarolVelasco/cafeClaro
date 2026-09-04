# Estructura del proyecto — `cafe-claro/`

```
cafe-claro/
├── index.html              # Sitio público: catálogo, carrito, pedido, opiniones
├── login.html               # Inicio de sesión
├── register.html            # Registro de clientes
├── admin.html                # Panel administrativo (protegido)
├── script.js                 # Lógica del sitio público (catálogo, carrito, pedido)
├── admin.js                   # Lógica del panel administrativo
├── portal.js                   # Autenticación compartida (login, registro, sesión)
├── styles.css                   # Estilos de toda la aplicación
├── database.sql                  # Esquema completo + datos de ejemplo
├── README-INSTALACION.md          # Guía de instalación local (XAMPP)
└── api/
    ├── config.php                  # Credenciales de BD y de WhatsApp Cloud API
    ├── db.php                       # Conexión PDO reutilizable
    ├── auth.php                      # Registro, inicio y cierre de sesión
    ├── products.php                   # CRUD de productos (catálogo/inventario)
    ├── order.php                       # Confirmación de un nuevo pedido
    ├── orders.php                       # Listado y actualización de estado de pedidos
    ├── promotions.php                    # CRUD de promociones + envío por WhatsApp
    └── metrics.php                        # Métricas de atención y opiniones de clientes
```

## Flujo de una petición típica (confirmar pedido)

1. El visitante arma su carrito en `index.html` (estado manejado por `script.js`).
2. Al confirmar, `script.js` hace `fetch('api/order.php', { method: 'POST', body: {...} })`.
3. `api/order.php` valida sesión, datos y stock; abre una transacción PDO.
4. Inserta/actualiza `clientes`, inserta `pedidos` y sus `pedido_detalles`.
5. Responde `{"ok": true}` y `script.js` limpia el carrito y muestra confirmación al usuario.

## Convenciones de commits sugeridas para este repositorio en GitHub

Al subir el código dentro de `03-desarrollo/`, se recomienda un historial de commits que
refleje el avance por módulo, por ejemplo:

```
feat(auth): registro e inicio de sesión con roles
feat(catalogo): listado de productos por categoría
feat(carrito): carrito local con validación de stock
feat(pedidos): confirmación de pedido con transacción
feat(admin): CRUD de productos
feat(admin): gestión de pedidos y cambio de estado
feat(promociones): envío de promociones por WhatsApp Cloud API
feat(metricas): registro de opiniones y métricas de atención
docs: manual de instalación y estructura del proyecto
```

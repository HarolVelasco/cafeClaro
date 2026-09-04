# Casos de prueba — Café Claro

| ID | Caso de prueba | Precondición | Pasos | Resultado esperado | Severidad | Requerimiento |
|---|---|---|---|---|---|---|
| CP-01 | Registro exitoso de cliente | Ninguna | Enviar POST a `api/auth.php` con `action=register` y datos válidos | Respuesta 201, `ok:true`, sesión creada con rol `cliente` | Alta | RF-01, RF-02, RF-03 |
| CP-01b | Registro con correo duplicado | Ya existe un usuario con ese correo | Repetir registro con el mismo correo | Respuesta 409, mensaje "Ese correo ya está registrado." | Alta | RF-03 |
| CP-01c | Registro con teléfono inválido | Ninguna | Enviar teléfono sin indicativo o con letras | Respuesta 422, mensaje de datos no válidos | Media | RF-02 |
| CP-02 | Inicio de sesión exitoso | Usuario registrado y activo | POST `api/auth.php` `action=login` con credenciales correctas | Respuesta 200, `ok:true`, datos del usuario y rol correctos | Alta | RF-04 |
| CP-02b | Inicio de sesión con contraseña incorrecta | Usuario registrado | POST con contraseña errónea | Respuesta 401, "Credenciales incorrectas." | Alta | RF-04 |
| CP-03 | Cierre de sesión | Usuario con sesión activa | POST `api/auth.php` `action=logout` | Sesión destruida; siguiente `GET` de sesión devuelve `user:null` | Media | RF-05 |
| CP-04 | Consultar catálogo | Existen productos activos | GET `api/products.php` | Respuesta 200 con lista de productos activos, categoría incluida | Media | RF-07 |
| CP-05 | Carrito respeta stock disponible | Producto con stock = 5 | Intentar agregar cantidad = 6 en la interfaz | El sistema impide la cantidad y muestra aviso de stock máximo | Alta | RF-08, RF-09 |
| CP-06 | Confirmar pedido con sesión activa | Cliente autenticado con ítems en el carrito | POST `api/order.php` con ítems válidos | Respuesta 200/201, pedido creado con estado `recibido`, total correcto | Alta | RF-10, RF-11 |
| CP-06b | Confirmar pedido sin sesión | Sin sesión activa | POST `api/order.php` con ítems | Respuesta 401, se solicita inicio de sesión | Alta | RF-10 |
| CP-07 | Cliente consulta su historial | Cliente con pedidos previos | GET `api/orders.php` como cliente | Respuesta 200 solo con los pedidos de ese cliente | Alta | RF-12 |
| CP-08 | Administrador consulta todos los pedidos | Existen pedidos de varios clientes | GET `api/orders.php` como administrador | Respuesta 200 con todos los pedidos, incluyendo datos del cliente | Alta | RF-13 |
| CP-09 | Administrador actualiza estado de pedido | Pedido existente en estado `recibido` | PATCH `api/orders.php` con `estado=confirmado` | Respuesta 200, estado actualizado en base de datos | Alta | RF-14 |
| CP-09b | Estado de pedido inválido | Pedido existente | PATCH con `estado=xyz` | Respuesta 422, "Estado no válido." | Media | RF-14 |
| CP-10 | Administrador crea producto | Sesión de administrador activa | POST `api/products.php` con datos válidos | Respuesta 200/201, producto visible en catálogo | Alta | RF-15 |
| CP-11 | Administrador da de baja producto | Producto activo con pedidos previos | DELETE `api/products.php` con `id` | `estado` pasa a `inactivo`; pedidos previos con ese producto no se alteran | Alta | RF-17 |
| CP-12 | Cliente intenta operación de administrador | Sesión de cliente activa | POST `api/products.php` como cliente | Respuesta 403, "Solo un administrador puede realizar esta operación." | Alta | RF-18, RNF-05 |
| CP-13 | Crear y activar promoción | Sesión de administrador activa | POST `api/promotions.php` con título y mensaje | Respuesta 200/201, promoción creada con `activa=1` | Media | RF-19, RF-21 |
| CP-14 | Enviar promoción sin credenciales configuradas | `WHATSAPP_ACCESS_TOKEN` vacío en `config.php` | Solicitar envío de una promoción | El sistema informa el error de configuración, no falla silenciosamente | Media | RF-20 |
| CP-15 | Registrar opinión de cliente | Ninguna | POST `api/metrics.php` `action=opinion`, calificación y comentario válidos | Respuesta 200, opinión guardada, promedio recalculado | Media | RF-22 |
| CP-15b | Registrar opinión con calificación fuera de rango | Ninguna | Enviar calificación = 7 | Respuesta 422, mensaje de calificación no válida | Baja | RF-22 |
| CP-16 | Consultar métricas de atención | Sesión de administrador activa | GET `api/metrics.php` | Respuesta 200 con personas atendidas y calificación promedio | Media | RF-23 |

## Pruebas no funcionales

| ID | Aspecto | Prueba | Resultado esperado |
|---|---|---|---|
| CP-NF-01 | Seguridad | Revisar en base de datos que la columna `password_hash` nunca contiene texto plano | Contraseñas siempre cifradas |
| CP-NF-02 | Seguridad | Intentar inyección SQL básica (`' OR '1'='1`) en el login | El sistema rechaza la autenticación sin error de servidor |
| CP-NF-03 | Confiabilidad | Simular fallo a mitad de la inserción de `pedido_detalles` | Ningún registro parcial queda en `pedidos` (transacción revertida) |
| CP-NF-04 | Compatibilidad | Cargar el sitio en Chrome, Firefox y un navegador móvil | La interfaz se muestra y funciona correctamente en los tres |

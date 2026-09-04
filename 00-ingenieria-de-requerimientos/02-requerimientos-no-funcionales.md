# Requerimientos no funcionales — Café Claro

| Código | Categoría | Requerimiento |
|---|---|---|
| RNF-01 | Usabilidad | La interfaz debe ser responsiva y utilizable desde navegadores de escritorio y móviles. |
| RNF-02 | Usabilidad | Los mensajes de error deben ser claros y en español, indicando qué corregir (ej. formato de teléfono, correo duplicado). |
| RNF-03 | Seguridad | Las contraseñas deben almacenarse cifradas con `password_hash` (bcrypt), nunca en texto plano. |
| RNF-04 | Seguridad | Todas las consultas SQL deben usar sentencias preparadas (PDO) para prevenir inyección SQL. |
| RNF-05 | Seguridad | Las operaciones administrativas (productos, pedidos, promociones, métricas) deben validar en el backend que el usuario autenticado tenga rol `administrador`, sin confiar solo en la interfaz. |
| RNF-06 | Seguridad | Las credenciales de WhatsApp Cloud API deben mantenerse solo en el backend (`api/config.php`) y nunca exponerse en el código JavaScript del cliente. |
| RNF-07 | Confiabilidad | El registro de un pedido con sus detalles debe ejecutarse dentro de una transacción de base de datos, evitando pedidos parcialmente guardados. |
| RNF-08 | Rendimiento | Las consultas al catálogo y a pedidos deben responder en menos de 1 segundo bajo condiciones normales de uso local. |
| RNF-09 | Compatibilidad | El sistema debe funcionar en un entorno LAMP/WAMP estándar (PHP 7.4+, MySQL 5.7+/MariaDB, Apache), validado sobre XAMPP. |
| RNF-10 | Mantenibilidad | El código del backend debe separar configuración (`config.php`), conexión (`db.php`) y lógica de cada recurso (`auth.php`, `products.php`, `order.php`, `orders.php`, `promotions.php`, `metrics.php`). |
| RNF-11 | Disponibilidad de datos | La eliminación de un producto debe ser lógica (cambio de estado a `inactivo`), no física, para conservar la integridad del historial de pedidos. |
| RNF-12 | Internacionalización de datos | El sistema debe soportar caracteres en español (tildes, ñ) en toda la base de datos y en las respuestas JSON (charset `utf8mb4`, `JSON_UNESCAPED_UNICODE`). |
| RNF-13 | Portabilidad | El proyecto debe poder desplegarse copiando la carpeta del sitio a `htdocs` e importando `database.sql`, sin pasos adicionales de compilación. |

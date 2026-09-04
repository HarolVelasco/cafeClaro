# Matriz de trazabilidad — Café Claro

Relaciona cada requerimiento funcional con la historia de usuario que lo origina, el
componente del sistema que lo implementa y el caso de prueba que lo verifica
(ver `04-pruebas/01-casos-de-prueba.md`).

| Req. | Historia | Componente (backend / frontend) | Caso de prueba |
|---|---|---|---|
| RF-01, RF-02, RF-03 | HU-01 | `api/auth.php` (action=register), `register.html`, `portal.js` | CP-01 |
| RF-04, RF-06 | HU-02 | `api/auth.php` (action=login), `login.html` | CP-02 |
| RF-05 | HU-02 | `api/auth.php` (action=logout) | CP-03 |
| RF-07, RF-08 | HU-03 | `api/products.php` (GET), `index.html`, `script.js` | CP-04 |
| RF-09 | HU-03 | `script.js` (carrito local) | CP-05 |
| RF-10, RF-11 | HU-04 | `api/order.php` | CP-06 |
| RF-12 | HU-05 | `api/orders.php` (GET, rol cliente) | CP-07 |
| RF-13 | HU-07 | `api/orders.php` (GET, rol administrador) | CP-08 |
| RF-14 | HU-07 | `api/orders.php` (PATCH) | CP-09 |
| RF-15, RF-16 | HU-06 | `api/products.php` (POST / PUT), `admin.html`, `admin.js` | CP-10 |
| RF-17 | HU-06 | `api/products.php` (DELETE lógico) | CP-11 |
| RF-18 | HU-06 | `api/products.php` (admin_only) | CP-12 |
| RF-19, RF-21 | HU-08 | `api/promotions.php` (crear / activar) | CP-13 |
| RF-20 | HU-08 | `api/promotions.php` (send_whatsapp) | CP-14 |
| RF-22 | HU-09 | `api/metrics.php` (action=opinion) | CP-15 |
| RF-23 | HU-10 | `api/metrics.php` (métricas de atención) | CP-16 |

## Trazabilidad con requerimientos no funcionales

| Req. | Verificado en |
|---|---|
| RNF-03 (contraseñas cifradas) | Revisión de código `auth.php` + CP-01/CP-02 |
| RNF-04 (sentencias preparadas) | Revisión de código en todos los `api/*.php` |
| RNF-05 (validación de rol en backend) | CP-12 |
| RNF-07 (transacción en pedidos) | Revisión de código `order.php` + CP-06 |
| RNF-11 (baja lógica de productos) | CP-11 |
| RNF-13 (portabilidad XAMPP) | `05-implementacion/00-manual-de-instalacion.md` |

# Requerimientos funcionales — Café Claro

Cada requerimiento incluye un código único, que se retoma en la matriz de trazabilidad
(`04-matriz-de-trazabilidad.md`) y en los casos de prueba de `04-pruebas`.

## Módulo: Cuentas y autenticación

| Código | Requerimiento |
|---|---|
| RF-01 | El sistema debe permitir a un visitante registrarse como cliente indicando nombre, correo, teléfono y contraseña. |
| RF-02 | El sistema debe validar que el correo tenga formato válido, el teléfono tenga formato internacional (10 a 15 dígitos, opcionalmente con `+`) y la contraseña tenga mínimo 8 caracteres. |
| RF-03 | El sistema no debe permitir registrar dos cuentas con el mismo correo. |
| RF-04 | El sistema debe permitir iniciar sesión con correo y contraseña, y mantener la sesión activa mediante sesión de servidor. |
| RF-05 | El sistema debe permitir cerrar sesión desde cualquier página autenticada. |
| RF-06 | El sistema debe diferenciar dos roles: `cliente` y `administrador`, y mostrar funciones distintas según el rol. |

## Módulo: Catálogo

| Código | Requerimiento |
|---|---|
| RF-07 | El sistema debe mostrar el catálogo de productos activos, agrupado por categoría, con nombre, descripción, precio y disponibilidad. |
| RF-08 | El sistema debe impedir agregar al carrito una cantidad mayor a la disponible en inventario. |

## Módulo: Carrito y pedidos

| Código | Requerimiento |
|---|---|
| RF-09 | El sistema debe permitir a cualquier visitante armar un carrito local (sin necesidad de iniciar sesión) agregando, modificando y quitando productos. |
| RF-10 | El sistema debe exigir inicio de sesión antes de confirmar un pedido. |
| RF-11 | El sistema debe registrar el pedido con cliente, productos, cantidades, precio aplicado, total y estado inicial `recibido`. |
| RF-12 | El sistema debe permitir a un cliente autenticado consultar el historial de sus propios pedidos. |
| RF-13 | El sistema debe permitir a un administrador consultar todos los pedidos de todos los clientes. |
| RF-14 | El sistema debe permitir a un administrador cambiar el estado de un pedido entre `recibido`, `en_revisión`, `confirmado` y `cancelado`. |

## Módulo: Inventario (administración)

| Código | Requerimiento |
|---|---|
| RF-15 | El sistema debe permitir a un administrador crear un producto indicando categoría, nombre, descripción, precio, imagen, stock disponible y stock mínimo. |
| RF-16 | El sistema debe permitir a un administrador editar los datos de un producto existente. |
| RF-17 | El sistema debe permitir a un administrador dar de baja (inactivar) un producto sin eliminar su historial de pedidos asociado. |
| RF-18 | El sistema debe impedir que un usuario con rol `cliente` acceda a las operaciones de creación, edición o baja de productos. |

## Módulo: Promociones

| Código | Requerimiento |
|---|---|
| RF-19 | El sistema debe permitir a un administrador crear una promoción con título y mensaje. |
| RF-20 | El sistema debe permitir a un administrador enviar una promoción por WhatsApp a los clientes registrados que tengan teléfono válido. |
| RF-21 | El sistema debe permitir a un administrador activar o desactivar una promoción existente. |

## Módulo: Métricas y opiniones

| Código | Requerimiento |
|---|---|
| RF-22 | El sistema debe permitir registrar la calificación (1 a 5) y una recomendación de un cliente. |
| RF-23 | El sistema debe permitir a un administrador actualizar el contador de personas atendidas y consultar la calificación promedio. |

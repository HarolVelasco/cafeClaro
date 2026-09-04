# Reglas de negocio — Café Claro

| Código | Regla |
|---|---|
| RN-01 | Un correo electrónico solo puede estar asociado a una cuenta de usuario. |
| RN-02 | El teléfono de registro debe seguir formato internacional (10 a 15 dígitos, con `+` opcional al inicio), porque se usa para enviar promociones por WhatsApp. |
| RN-03 | Solo existen dos roles: `cliente` y `administrador`. Todo usuario nuevo se crea como `cliente`; el rol `administrador` se asigna manualmente en la base de datos. |
| RN-04 | Un pedido solo puede confirmarse si el usuario tiene sesión activa. |
| RN-05 | No se puede agregar al carrito ni confirmar un pedido con una cantidad de producto mayor a `cantidad_disponible`. |
| RN-06 | El precio aplicado a cada detalle de pedido (`precio_unitario`) es el precio vigente del producto al momento de confirmar el pedido, y no cambia si luego el administrador actualiza el precio del producto. |
| RN-07 | El total del pedido es la suma de los subtotales (`cantidad * precio_unitario`) de todos sus detalles. |
| RN-08 | Todo pedido nuevo inicia en estado `recibido`. Los estados posibles son: `recibido` → `en_revision` → `confirmado`, o `cancelado` en cualquier punto anterior a `confirmado`. |
| RN-09 | Solo un usuario con rol `administrador` puede crear, editar o dar de baja productos; cambiar el estado de un pedido; crear o enviar promociones; y modificar las métricas de atención. |
| RN-10 | Dar de baja un producto es una eliminación lógica (`estado = 'inactivo'`): el producto deja de mostrarse en el catálogo, pero su historial en `pedido_detalles` se conserva intacto. |
| RN-11 | Una promoción solo se envía a clientes con un número de teléfono válido registrado. |
| RN-12 | El envío de promociones requiere credenciales de WhatsApp Cloud API configuradas en el servidor; si faltan, el sistema no debe intentar el envío ni exponer el error como si fuera un fallo del cliente. |
| RN-13 | Una calificación de opinión de cliente debe estar entre 1 y 5 (inclusive). |
| RN-14 | La calificación promedio de atención se calcula como `suma_calificaciones / cantidad_calificaciones`, y ambos contadores solo se incrementan, nunca se editan directamente. |

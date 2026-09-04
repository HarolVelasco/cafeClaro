# Historias de usuario — Café Claro

Formato: **Como** [rol], **quiero** [acción], **para** [beneficio]. Incluye criterios de
aceptación y requerimientos funcionales relacionados (ver `01-requerimientos-funcionales.md`).

---

### HU-01 — Registro de cliente
**Como** visitante, **quiero** crear una cuenta con mi nombre, correo, teléfono y contraseña,
**para** poder guardar mi historial de pedidos.

**Criterios de aceptación**
- Si el correo ya existe, el sistema muestra "Ese correo ya está registrado." y no crea la cuenta.
- Si el teléfono no tiene formato internacional válido, se rechaza el registro.
- Al registrarme exitosamente, quedo automáticamente autenticado como `cliente`.

*Relacionado:* RF-01, RF-02, RF-03

---

### HU-02 — Inicio de sesión
**Como** cliente o administrador registrado, **quiero** iniciar sesión con mi correo y
contraseña, **para** acceder a las funciones según mi rol.

**Criterios de aceptación**
- Con credenciales inválidas, se muestra "Credenciales incorrectas." y no se otorga sesión.
- Con credenciales válidas, se redirige a la vista correspondiente a mi rol.

*Relacionado:* RF-04, RF-06

---

### HU-03 — Explorar catálogo y armar carrito
**Como** visitante, **quiero** ver los productos disponibles por categoría y agregarlos a un
carrito, **para** decidir qué voy a pedir antes de registrarme.

**Criterios de aceptación**
- El carrito no permite agregar más unidades que el stock disponible del producto.
- El carrito persiste mientras navego por el sitio, sin necesidad de iniciar sesión.

*Relacionado:* RF-07, RF-08, RF-09

---

### HU-04 — Confirmar pedido
**Como** cliente autenticado, **quiero** confirmar el pedido de mi carrito, **para** que la
tienda lo reciba y lo prepare.

**Criterios de aceptación**
- Si no he iniciado sesión, el sistema me pide iniciar sesión antes de confirmar.
- Al confirmar, el pedido queda registrado con estado `recibido` y visible en mi historial.

*Relacionado:* RF-10, RF-11, RF-12

---

### HU-05 — Consultar historial de pedidos
**Como** cliente, **quiero** ver mis pedidos anteriores y su estado, **para** hacerles
seguimiento.

*Relacionado:* RF-12

---

### HU-06 — Gestionar inventario
**Como** administrador, **quiero** crear, editar y dar de baja productos, **para** mantener el
catálogo y el stock actualizados.

**Criterios de aceptación**
- Un usuario con rol `cliente` no puede acceder a estas operaciones (error 403).
- Dar de baja un producto lo oculta del catálogo público sin borrar pedidos previos que lo
  incluyan.

*Relacionado:* RF-15, RF-16, RF-17, RF-18

---

### HU-07 — Gestionar y actualizar pedidos
**Como** administrador, **quiero** ver todos los pedidos y cambiar su estado, **para** llevar
control del flujo de atención (recibido → en revisión → confirmado / cancelado).

*Relacionado:* RF-13, RF-14

---

### HU-08 — Crear y enviar promociones por WhatsApp
**Como** administrador, **quiero** crear una promoción y enviarla por WhatsApp a los clientes
registrados, **para** aumentar las ventas de forma directa.

**Criterios de aceptación**
- Si las credenciales de WhatsApp Cloud API no están configuradas, el sistema informa el error
  en vez de fallar silenciosamente.
- Solo se envía a clientes con número de teléfono válido.

*Relacionado:* RF-19, RF-20, RF-21

---

### HU-09 — Registrar calificación y recomendación
**Como** cliente, **quiero** dejar una calificación de 1 a 5 y un comentario sobre mi
experiencia, **para** que la tienda conozca mi opinión.

*Relacionado:* RF-22

---

### HU-10 — Consultar métricas de atención
**Como** administrador, **quiero** ver cuántas personas he atendido y la calificación
promedio, **para** evaluar la calidad del servicio.

*Relacionado:* RF-23

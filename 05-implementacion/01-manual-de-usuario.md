# Manual de usuario — Café Claro

## Para clientes

### Crear una cuenta
1. Entra a `http://localhost/cafe-claro/` y haz clic en **Registrarse**.
2. Completa nombre, correo, teléfono (con indicativo, ej. `+573001234567`) y contraseña
   (mínimo 8 caracteres).
3. Al enviar el formulario, tu cuenta queda creada y con la sesión iniciada automáticamente.

### Iniciar y cerrar sesión
1. Desde `login.html`, ingresa tu correo y contraseña.
2. Si los datos son correctos, entrarás con tu rol (cliente o administrador).
3. Para salir, usa la opción **Cerrar sesión** disponible en el encabezado del sitio.

### Explorar el catálogo y armar un pedido
1. En la página principal, navega los productos organizados por categoría.
2. Usa el botón **Agregar** en cada producto para sumarlo al carrito (no podrás agregar más
   unidades de las que hay en stock).
3. Abre el carrito para revisar cantidades, quitar productos o ajustar la cantidad.
4. Indica el motivo o necesidad de tu pedido (opcional) y haz clic en **Confirmar pedido**.
5. Si no habías iniciado sesión, el sistema te pedirá hacerlo antes de confirmar.
6. Al confirmar, verás un mensaje de éxito y el pedido quedará registrado con estado
   **recibido**.

### Consultar mis pedidos
- Desde tu cuenta, revisa el historial de pedidos con su estado actual:
  `recibido → en_revisión → confirmado`, o `cancelado`.

### Dejar una opinión
- En la sección de opiniones del sitio, elige una calificación de 1 a 5 estrellas y escribe tu
  recomendación o comentario.

## Para administradores

> Para tener acceso administrativo, tu cuenta debe tener el rol `administrador` (ver
> `05-implementacion/00-manual-de-instalacion.md`, sección 4).

### Ingresar al panel administrativo
1. Inicia sesión con tu cuenta de administrador.
2. Entra a `admin.html` (o el sistema te redirige automáticamente según tu rol).

### Gestionar inventario
1. En la pestaña **Inventario**, revisa la lista de productos.
2. Para crear uno nuevo, completa categoría, nombre, descripción, precio, imagen, stock
   disponible y stock mínimo, y guarda.
3. Para editar, selecciona el producto, modifica los datos y guarda.
4. Para dar de baja un producto (dejará de verse en el catálogo público, sin borrar su
   historial), usa el botón correspondiente; podrás reactivarlo editándolo de nuevo.

### Gestionar pedidos
1. En la pestaña **Pedidos**, verás todos los pedidos de todos los clientes, con su total y
   estado.
2. Cambia el estado de un pedido según el flujo del negocio: `recibido` → `en_revisión` →
   `confirmado`, o márcalo como `cancelado` si corresponde.

### Crear y enviar promociones
1. En la pestaña **Promociones**, crea una nueva con título y mensaje.
2. Actívala o desactívala según necesites tenerla vigente.
3. Usa **Enviar por WhatsApp** para que el mensaje llegue a los clientes con teléfono
   registrado (requiere que el administrador del sistema haya configurado las credenciales de
   WhatsApp Cloud API, ver el manual de instalación).

### Consultar métricas
- En la pestaña **Métricas**, revisa el número de personas atendidas y la calificación
  promedio recogida de las opiniones de clientes.

## Preguntas frecuentes

**¿Por qué no puedo agregar más unidades de un producto?**
Porque la cantidad solicitada supera el stock disponible registrado por el administrador.

**¿Por qué no puedo confirmar mi pedido?**
Debes tener una sesión iniciada. Si el mensaje persiste, verifica tu conexión al servidor
local (Apache debe estar encendido).

**¿Por qué no veo el panel administrativo?**
Solo las cuentas con rol `administrador` pueden acceder a `admin.html`.

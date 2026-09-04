# Especificación de casos de uso — Café Claro

## CU-01 — Registrarse

- **Actor:** Visitante
- **Precondición:** El visitante no tiene sesión activa.
- **Flujo principal:**
  1. El visitante abre `register.html`.
  2. Ingresa nombre, correo, teléfono y contraseña.
  3. El sistema valida formato de correo, teléfono y longitud mínima de contraseña.
  4. El sistema verifica que el correo no esté registrado.
  5. El sistema crea el usuario con rol `cliente` y contraseña cifrada.
  6. El sistema inicia sesión automáticamente y redirige al sitio.
- **Flujos alternativos:**
  - 3a. Datos inválidos → el sistema muestra el error puntual y no continúa.
  - 4a. Correo ya registrado → el sistema responde 409 con "Ese correo ya está registrado."

## CU-02 — Iniciar sesión

- **Actor:** Visitante
- **Flujo principal:**
  1. El visitante ingresa correo y contraseña en `login.html`.
  2. El sistema busca el usuario activo por correo.
  3. El sistema verifica la contraseña con `password_verify`.
  4. El sistema guarda el usuario (sin el hash) en la sesión y responde con sus datos y rol.
- **Flujo alternativo:** 3a. Contraseña incorrecta o usuario inexistente/inactivo → error 401.

## CU-05 — Gestionar carrito

- **Actor:** Visitante
- **Flujo principal:**
  1. El visitante agrega un producto del catálogo al carrito.
  2. El sistema valida que la cantidad solicitada no supere `cantidad_disponible`.
  3. El visitante puede aumentar, disminuir o quitar productos del carrito.
  4. El carrito se mantiene mientras dure la sesión de navegación (estado en el cliente).

## CU-06 — Confirmar pedido

- **Actor:** Cliente
- **Precondición:** El cliente tiene sesión activa y al menos un producto en el carrito.
- **Flujo principal:**
  1. El cliente indica una necesidad/motivo del pedido (opcional, texto libre).
  2. El sistema toma nombre y correo desde la sesión.
  3. El sistema valida los datos y los ítems del carrito.
  4. El sistema, en una transacción: crea/actualiza el registro en `clientes`, crea el
     `pedido` con estado `recibido` y crea los `pedido_detalles` con precio y subtotal.
  5. El sistema confirma el pedido y limpia el carrito.
- **Flujo alternativo:** 1a. No hay sesión activa → error 401, se solicita iniciar sesión.

## CU-08 — Gestionar productos (CRUD)

- **Actor:** Administrador
- **Precondición:** Sesión activa con rol `administrador`.
- **Flujo principal (crear):**
  1. El administrador completa el formulario de producto (categoría, nombre, descripción,
     precio, imagen, stock disponible, stock mínimo, estado).
  2. El sistema valida los datos numéricos y de texto.
  3. El sistema inserta el producto y lo muestra en el listado.
- **Flujo alternativo (editar):** igual, pero actualiza el producto existente por `id`.
- **Flujo alternativo (dar de baja):** el sistema cambia `estado` a `inactivo` (baja lógica);
  el producto deja de listarse en el catálogo público pero conserva su historial de pedidos.
- **Excepción de seguridad:** si el usuario no es `administrador`, el sistema responde 403 en
  cualquiera de estas operaciones.

## CU-09 — Consultar y actualizar pedidos

- **Actor:** Administrador
- **Flujo principal:**
  1. El administrador consulta el listado completo de pedidos (todos los clientes).
  2. El sistema muestra cliente, productos, total y estado de cada pedido.
  3. El administrador cambia el estado de un pedido a `en_revisión`, `confirmado` o
     `cancelado`.
  4. El sistema valida que el estado enviado sea uno de los permitidos y lo actualiza.

## CU-10 / CU-11 — Gestionar y enviar promociones

- **Actor:** Administrador (CU-11 involucra a la API de WhatsApp Cloud como actor secundario)
- **Flujo principal:**
  1. El administrador crea una promoción con título y mensaje.
  2. El administrador solicita enviarla.
  3. El sistema recorre los clientes con teléfono válido y llama a la API de WhatsApp Cloud
     con el token y el ID de número configurados en `api/config.php`.
  4. La API de WhatsApp confirma el envío o retorna un error, que el sistema reporta.
- **Flujo alternativo:** 3a. No hay credenciales configuradas → el sistema lanza un error
  indicando que se debe configurar `WHATSAPP_ACCESS_TOKEN` y `WHATSAPP_PHONE_NUMBER_ID`.

## CU-13 — Consultar métricas de atención

- **Actor:** Administrador
- **Flujo principal:**
  1. El administrador consulta personas atendidas y calificación promedio
     (`suma_calificaciones / cantidad_calificaciones`).
  2. El administrador puede incrementar el contador de personas atendidas.

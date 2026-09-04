# Diseño de interfaces — Café Claro

## Mapa de pantallas

```mermaid
flowchart LR
    Inicio[index.html<br/>Catálogo + carrito] -->|Iniciar sesión| Login[login.html]
    Inicio -->|Crear cuenta| Registro[register.html]
    Login -->|rol=cliente| Inicio
    Login -->|rol=administrador| Admin[admin.html<br/>Panel administrativo]
    Registro --> Inicio
    Admin -->|Cerrar sesión| Login
    Inicio -->|Cerrar sesión| Login
```

## Pantalla: `index.html` (sitio público)

**Propósito:** vitrina de catálogo, carrito y confirmación de pedido.

| Sección | Elementos | Comportamiento |
|---|---|---|
| Encabezado | Marca "Café Claro", enlaces a inicio de sesión / cuenta, ícono de carrito | Muestra nombre del usuario si hay sesión activa. |
| Catálogo | Tarjetas de producto por categoría (nombre, descripción, precio, disponibilidad) | Botón "Agregar" deshabilitado si no hay stock. |
| Carrito | Lista de ítems, cantidad editable, subtotal y total | Actualiza en tiempo real; valida contra stock disponible. |
| Formulario de pedido | Campo de "necesidad" y botón "Confirmar pedido" | Si no hay sesión, redirige a `login.html` antes de confirmar. |
| Opinión de cliente | Selector de calificación (1-5) y campo de recomendación | Envía a `api/metrics.php` (action=opinion). |

## Pantalla: `login.html`

| Elemento | Descripción |
|---|---|
| Formulario | Campos correo y contraseña. |
| Mensajes de error | En línea, bajo el formulario (ej. "Credenciales incorrectas."). |
| Enlace | Hacia `register.html` para quienes no tienen cuenta. |

## Pantalla: `register.html`

| Elemento | Descripción |
|---|---|
| Formulario | Nombre, correo, teléfono (con indicativo, ej. `+57...`), contraseña. |
| Validación en cliente | Formato de correo y longitud mínima de contraseña, antes de enviar. |
| Validación en servidor | Repite las validaciones y agrega la verificación de correo único. |

## Pantalla: `admin.html` (panel administrativo)

**Propósito:** único punto de gestión para usuarios con rol `administrador`.

| Pestaña / sección | Elementos | Endpoint asociado |
|---|---|---|
| Inventario | Tabla de productos, formulario crear/editar, botón dar de baja | `api/products.php` |
| Pedidos | Tabla de todos los pedidos con cliente, total y estado; selector de estado | `api/orders.php` |
| Promociones | Formulario de nueva promoción, lista de promociones, botón "Enviar por WhatsApp" | `api/promotions.php` |
| Métricas | Personas atendidas, calificación promedio, lista de opiniones recientes | `api/metrics.php` |

**Control de acceso de interfaz:** si un usuario sin rol `administrador` intenta acceder a
`admin.html`, `admin.js` debe redirigirlo (la validación real y obligatoria ocurre en el
backend, ver RNF-05).

## Lineamientos visuales

- Paleta de marca alrededor de tonos café/tierra (definida en `styles.css`), tipografía legible
  para lectura de menú y precios.
- Diseño responsivo: catálogo en cuadrícula que colapsa a una columna en pantallas móviles.
- Estados de los pedidos representados con etiquetas de color (`recibido`, `en_revision`,
  `confirmado`, `cancelado`) para lectura rápida en el panel administrativo.

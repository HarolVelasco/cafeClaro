# Arquitectura del sistema — Café Claro

## 1. Estilo arquitectónico

Aplicación web de **arquitectura cliente-servidor en tres capas**, con frontend estático,
backend de API REST en PHP y persistencia en MySQL. No usa framework: el frontend consume la
API mediante `fetch()` y sesiones de PHP (`$_SESSION`) para mantener la autenticación.

```mermaid
flowchart TB
    subgraph Cliente["Capa de presentación (navegador)"]
        A[index.html + script.js<br/>Catálogo, carrito y pedido]
        B[login.html / register.html<br/>+ portal.js]
        C[admin.html + admin.js<br/>Panel administrativo]
        D[styles.css]
    end

    subgraph Servidor["Capa de aplicación (Apache + PHP)"]
        E[api/auth.php<br/>Registro, login, logout]
        F[api/products.php<br/>CRUD de productos]
        G[api/order.php<br/>Confirmar pedido]
        H[api/orders.php<br/>Listar y actualizar pedidos]
        I[api/promotions.php<br/>CRUD y envío de promociones]
        J[api/metrics.php<br/>Métricas y opiniones]
        K[api/db.php<br/>Conexión PDO]
        L[api/config.php<br/>Credenciales y parámetros]
    end

    subgraph Datos["Capa de datos"]
        M[(MySQL: cafe_claro)]
    end

    subgraph Externo["Sistema externo"]
        N[WhatsApp Cloud API - Meta]
    end

    A -- fetch/JSON --> F
    A -- fetch/JSON --> G
    B -- fetch/JSON --> E
    C -- fetch/JSON --> E
    C -- fetch/JSON --> F
    C -- fetch/JSON --> H
    C -- fetch/JSON --> I
    C -- fetch/JSON --> J

    E --> K
    F --> K
    G --> K
    H --> K
    I --> K
    J --> K
    K --> M
    I -- HTTPS --> N
    L -.-> I
    L -.-> K
```

## 2. Descripción de capas

### Presentación (frontend)
- HTML + CSS + JavaScript "vanilla" (sin framework ni build step).
- `script.js`: catálogo, carrito local (estado en memoria del navegador) y confirmación de pedido.
- `portal.js`: funciones compartidas de autenticación (login, registro, sesión) usadas por
  `login.html`, `register.html` y `admin.html`.
- `admin.js`: lógica del panel administrativo (inventario, pedidos, promociones, métricas).

### Aplicación (backend)
- API REST simple: cada archivo PHP en `api/` responde a un recurso, usando el método HTTP
  (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`) para determinar la acción.
- Autenticación basada en **sesiones de PHP**: `session_start()` + `$_SESSION['user']`, no usa
  tokens JWT.
- Cada endpoint administrativo valida el rol del usuario en sesión (`admin_only()` /
  `require_admin()`) antes de ejecutar la operación — el control de acceso vive en el
  servidor, no solo en la interfaz.
- `api/config.php` centraliza parámetros sensibles (credenciales de BD y de WhatsApp Cloud API).
- `api/db.php` expone una única función `db()` que retorna una conexión PDO reutilizable
  (patrón singleton simple).

### Datos
- MySQL/MariaDB, base de datos `cafe_claro`, motor InnoDB con integridad referencial
  (llaves foráneas entre productos-categorías, pedidos-clientes, pedidos-usuarios,
  pedido_detalles-pedidos, promociones-usuarios).

### Integración externa
- WhatsApp Cloud API (Meta), invocada únicamente desde `api/promotions.php` en el servidor,
  nunca desde el navegador, para no exponer el token de acceso.

## 3. Decisiones de diseño relevantes

- **Sin framework backend:** se prioriza simplicidad y despliegue directo sobre XAMPP.
- **Autenticación por sesión, no por token:** adecuado porque frontend y backend se sirven
  desde el mismo origen (mismo dominio/puerto en Apache).
- **Baja lógica de productos:** preserva integridad referencial del historial de pedidos.
- **Separación de `clientes` (datos del pedido) y `usuarios` (cuenta de acceso):** permite que
  el modelo de pedidos no dependa estrictamente de la existencia de una cuenta con login.

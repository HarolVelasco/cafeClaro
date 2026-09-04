# Diccionario de datos — Café Claro

Basado en `03-desarrollo/cafe-claro/database.sql`. Motor: MySQL/MariaDB, InnoDB,
`utf8mb4_unicode_ci`.

## Tabla `usuarios`

| Campo | Tipo | Restricciones | Descripción |
|---|---|---|---|
| id | INT UNSIGNED | PK, autoincremental | Identificador del usuario. |
| nombre | VARCHAR(120) | NOT NULL | Nombre completo. |
| correo | VARCHAR(180) | NOT NULL, único | Correo de acceso. |
| telefono | VARCHAR(20) | NOT NULL | Teléfono en formato internacional, usado para WhatsApp. |
| password_hash | VARCHAR(255) | NOT NULL | Contraseña cifrada (bcrypt). |
| rol | ENUM('cliente','administrador') | NOT NULL, default `cliente` | Rol de acceso. |
| activo | TINYINT(1) | NOT NULL, default 1 | Habilita o deshabilita el inicio de sesión. |
| creado_en | TIMESTAMP | default CURRENT_TIMESTAMP | Fecha de creación. |

## Tabla `categorias`

| Campo | Tipo | Restricciones | Descripción |
|---|---|---|---|
| id | INT UNSIGNED | PK, autoincremental | Identificador de la categoría. |
| nombre | VARCHAR(80) | NOT NULL, único | Nombre de la categoría (ej. "Cafés de origen"). |

## Tabla `productos`

| Campo | Tipo | Restricciones | Descripción |
|---|---|---|---|
| id | INT UNSIGNED | PK, autoincremental | Identificador del producto. |
| categoria_id | INT UNSIGNED | FK → categorias.id | Categoría a la que pertenece. |
| nombre | VARCHAR(120) | NOT NULL | Nombre del producto. |
| descripcion | TEXT | NOT NULL | Descripción del producto. |
| precio | DECIMAL(10,2) | NOT NULL | Precio unitario. |
| imagen | VARCHAR(255) | default '' | Ruta o URL de la imagen. |
| cantidad_disponible | INT UNSIGNED | default 0 | Stock disponible. |
| stock_minimo | INT UNSIGNED | default 5 | Umbral para alertas de reposición. |
| estado | ENUM('activo','inactivo') | default `activo` | Baja lógica del producto. |
| creado_en / actualizado_en | TIMESTAMP | auto | Auditoría de fechas. |

## Tabla `clientes`

| Campo | Tipo | Restricciones | Descripción |
|---|---|---|---|
| id | INT UNSIGNED | PK, autoincremental | Identificador del cliente (para el pedido). |
| nombre | VARCHAR(120) | NOT NULL | Nombre del cliente en el pedido. |
| correo | VARCHAR(180) | NOT NULL, único | Correo de contacto del pedido. |

> Nota de diseño: `clientes` guarda el nombre/correo asociados al pedido en el momento de la
> compra (dato transaccional), mientras que `usuarios` guarda la cuenta de acceso. Un pedido
> puede referenciar además al `usuario_id` que lo generó.

## Tabla `pedidos`

| Campo | Tipo | Restricciones | Descripción |
|---|---|---|---|
| id | INT UNSIGNED | PK, autoincremental | Identificador del pedido. |
| cliente_id | INT UNSIGNED | FK → clientes.id | Cliente del pedido. |
| usuario_id | INT UNSIGNED NULL | FK → usuarios.id | Usuario autenticado que lo generó. |
| necesidad | VARCHAR(80) | NOT NULL | Motivo/necesidad indicada por el cliente. |
| total | DECIMAL(10,2) | default 0 | Total del pedido. |
| estado | ENUM('recibido','en_revision','confirmado','cancelado') | default `recibido` | Estado del flujo de atención. |
| creado_en | TIMESTAMP | default CURRENT_TIMESTAMP | Fecha del pedido. |

## Tabla `pedido_detalles`

| Campo | Tipo | Restricciones | Descripción |
|---|---|---|---|
| id | INT UNSIGNED | PK, autoincremental | Identificador del detalle. |
| pedido_id | INT UNSIGNED | FK → pedidos.id, ON DELETE CASCADE | Pedido al que pertenece. |
| producto | VARCHAR(120) | NOT NULL | Nombre del producto al momento del pedido. |
| cantidad | SMALLINT UNSIGNED | NOT NULL | Cantidad pedida. |
| precio_unitario | DECIMAL(10,2) | NOT NULL | Precio aplicado en ese momento. |
| subtotal | DECIMAL(10,2) | NOT NULL | `cantidad * precio_unitario`. |

## Tabla `metricas_atencion`

| Campo | Tipo | Restricciones | Descripción |
|---|---|---|---|
| id | TINYINT UNSIGNED | PK (fila única, id=1) | Fila singleton de métricas globales. |
| personas_atendidas | INT UNSIGNED | default 0 | Contador acumulado. |
| suma_calificaciones | INT UNSIGNED | default 0 | Suma de calificaciones recibidas. |
| cantidad_calificaciones | INT UNSIGNED | default 0 | Cantidad de calificaciones recibidas. |
| actualizado_en | TIMESTAMP | auto | Última actualización. |

## Tabla `opiniones_clientes`

| Campo | Tipo | Restricciones | Descripción |
|---|---|---|---|
| id | INT UNSIGNED | PK, autoincremental | Identificador de la opinión. |
| calificacion | TINYINT UNSIGNED | CHECK entre 1 y 5 | Calificación otorgada. |
| recomendacion | TEXT | NOT NULL | Comentario del cliente. |
| creado_en / actualizado_en | TIMESTAMP | auto | Auditoría de fechas. |

## Tabla `promociones`

| Campo | Tipo | Restricciones | Descripción |
|---|---|---|---|
| id | INT UNSIGNED | PK, autoincremental | Identificador de la promoción. |
| titulo | VARCHAR(120) | NOT NULL | Título de la promoción. |
| mensaje | TEXT | NOT NULL | Contenido enviado por WhatsApp. |
| activa | TINYINT(1) | default 1 | Indica si está vigente. |
| creado_por | INT UNSIGNED NULL | FK → usuarios.id, ON DELETE SET NULL | Administrador que la creó. |
| creado_en / actualizado_en | TIMESTAMP | auto | Auditoría de fechas. |

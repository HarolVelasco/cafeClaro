# Modelo entidad-relación — Café Claro

Derivado de `03-desarrollo/cafe-claro/database.sql`.

```mermaid
erDiagram
    USUARIOS ||--o{ PEDIDOS : "genera (usuario_id, opcional)"
    USUARIOS ||--o{ PROMOCIONES : "crea (creado_por, opcional)"
    CATEGORIAS ||--o{ PRODUCTOS : contiene
    CLIENTES ||--o{ PEDIDOS : realiza
    PEDIDOS ||--|{ PEDIDO_DETALLES : contiene

    USUARIOS {
        int id PK
        varchar nombre
        varchar correo UK
        varchar telefono
        varchar password_hash
        enum rol
        tinyint activo
        timestamp creado_en
    }
    CATEGORIAS {
        int id PK
        varchar nombre UK
    }
    PRODUCTOS {
        int id PK
        int categoria_id FK
        varchar nombre
        text descripcion
        decimal precio
        varchar imagen
        int cantidad_disponible
        int stock_minimo
        enum estado
    }
    CLIENTES {
        int id PK
        varchar nombre
        varchar correo UK
    }
    PEDIDOS {
        int id PK
        int cliente_id FK
        int usuario_id FK
        varchar necesidad
        decimal total
        enum estado
        timestamp creado_en
    }
    PEDIDO_DETALLES {
        int id PK
        int pedido_id FK
        varchar producto
        smallint cantidad
        decimal precio_unitario
        decimal subtotal
    }
    PROMOCIONES {
        int id PK
        varchar titulo
        text mensaje
        tinyint activa
        int creado_por FK
    }
    METRICAS_ATENCION {
        tinyint id PK
        int personas_atendidas
        int suma_calificaciones
        int cantidad_calificaciones
    }
    OPINIONES_CLIENTES {
        int id PK
        tinyint calificacion
        text recomendacion
    }
```

> `METRICAS_ATENCION` y `OPINIONES_CLIENTES` no tienen llaves foráneas hacia otras tablas: son
> registros independientes de retroalimentación general, no atados a un cliente específico.

## Notas del modelo

- `productos.categoria_id → categorias.id`: cada producto pertenece a una única categoría.
- `pedidos.cliente_id → clientes.id`: obligatoria (todo pedido tiene datos de cliente).
- `pedidos.usuario_id → usuarios.id`: opcional (`NULL`), permite trazar qué cuenta autenticada
  generó el pedido sin acoplar el modelo de pedidos a la existencia de una cuenta.
- `pedido_detalles.pedido_id → pedidos.id` con `ON DELETE CASCADE`: si un pedido se elimina,
  sus detalles se eliminan con él (no ocurre con la baja de productos, que es lógica).
- `promociones.creado_por → usuarios.id` con `ON DELETE SET NULL`: si el administrador que
  creó la promoción se elimina, la promoción se conserva sin autor asociado.

# Diagrama de clases (diseño lógico) — Café Claro

El backend no está escrito en clases (usa funciones + PDO), pero para el diseño se modelan
las entidades del dominio como clases lógicas equivalentes a las tablas, más las clases de
servicio implementadas como módulos de la API.

```mermaid
classDiagram
    class Usuario {
        +int id
        +string nombre
        +string correo
        +string telefono
        -string passwordHash
        +string rol
        +bool activo
        +registrar()
        +iniciarSesion()
        +cerrarSesion()
    }

    class Producto {
        +int id
        +int categoriaId
        +string nombre
        +string descripcion
        +decimal precio
        +string imagen
        +int cantidadDisponible
        +int stockMinimo
        +string estado
        +crear()
        +editar()
        +darDeBaja()
    }

    class Categoria {
        +int id
        +string nombre
    }

    class Cliente {
        +int id
        +string nombre
        +string correo
    }

    class Pedido {
        +int id
        +int clienteId
        +int usuarioId
        +string necesidad
        +decimal total
        +string estado
        +confirmar()
        +actualizarEstado(estado)
    }

    class PedidoDetalle {
        +int id
        +int pedidoId
        +string producto
        +int cantidad
        +decimal precioUnitario
        +decimal subtotal
    }

    class Promocion {
        +int id
        +string titulo
        +string mensaje
        +bool activa
        +int creadoPor
        +crear()
        +activar()
        +enviarPorWhatsApp()
    }

    class MetricasAtencion {
        +int personasAtendidas
        +int sumaCalificaciones
        +int cantidadCalificaciones
        +calificacionPromedio() decimal
        +incrementarAtendidos()
    }

    class OpinionCliente {
        +int id
        +int calificacion
        +string recomendacion
        +registrar()
    }

    class CarritoLocal {
        +List~ItemCarrito~ items
        +agregar(producto, cantidad)
        +quitar(productoId)
        +total() decimal
    }

    Categoria "1" --> "*" Producto : clasifica
    Cliente "1" --> "*" Pedido : realiza
    Usuario "0..1" --> "*" Pedido : genera
    Pedido "1" --> "*" PedidoDetalle : contiene
    Usuario "0..1" --> "*" Promocion : crea
    CarritoLocal ..> Producto : referencia
    CarritoLocal ..> Pedido : origina
```

## Notas

- `CarritoLocal` existe solo en el frontend (JavaScript, en memoria del navegador); al
  confirmar el pedido se traduce a `Pedido` + `PedidoDetalle[]` en el backend.
- `MetricasAtencion` es una entidad singleton (una sola fila, `id = 1`).
- Los métodos mostrados representan operaciones expuestas por los endpoints REST
  correspondientes (`api/auth.php`, `api/products.php`, `api/order.php`, `api/orders.php`,
  `api/promotions.php`, `api/metrics.php`), no clases PHP reales.

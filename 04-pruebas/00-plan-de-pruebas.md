# Plan de pruebas — Café Claro

## 1. Objetivo

Verificar que las funciones críticas del sistema (autenticación, catálogo, carrito, pedidos,
inventario, promociones y métricas) cumplen los requerimientos funcionales y no funcionales
definidos en `00-ingenieria-de-requerimientos/`, antes de pasar a implementación.

## 2. Alcance

- Pruebas funcionales manuales sobre la API (`api/*.php`) y sobre la interfaz web.
- Pruebas de control de acceso por rol (cliente vs. administrador).
- Pruebas de validación de datos de entrada.
- No incluye pruebas de carga/rendimiento ni pruebas automatizadas (fuera del alcance de esta
  versión del proyecto).

## 3. Estrategia

| Tipo de prueba | Técnica | Herramienta sugerida |
|---|---|---|
| Funcional (API) | Caja negra, valores límite | Postman / Insomnia / `curl` |
| Funcional (interfaz) | Exploratoria guiada por casos de uso | Navegador (Chrome/Firefox) |
| Control de acceso | Caja negra, prueba negativa (usuario sin permiso) | Postman + sesión de cliente |
| Validación de datos | Partición de equivalencia y valores límite | Postman |
| Integridad de base de datos | Revisión de datos tras cada prueba | phpMyAdmin |

## 4. Ambiente de pruebas

- XAMPP local (Apache + PHP + MySQL), según
  `05-implementacion/00-manual-de-instalacion.md`.
- Base de datos `cafe_claro` importada desde `database.sql`, con los datos de ejemplo que trae
  el script (3 productos, 1 administrador).
- Dos cuentas de prueba: una `cliente` (creada por registro) y una `administrador` (creada
  actualizando el rol vía SQL, como indica el manual de instalación).

## 5. Criterios de aceptación

- Todos los casos de prueba de severidad **alta** (autenticación, control de acceso,
  confirmación de pedido) deben pasar al 100 % antes de la etapa de implementación.
- Los casos de severidad **media/baja** (mensajes de validación, promociones) deben quedar
  documentados si fallan, con su respectivo plan de corrección.

## 6. Roles del equipo de pruebas

| Rol | Responsabilidad |
|---|---|
| Diseñador de pruebas | Define casos de prueba a partir de los requerimientos. |
| Ejecutor de pruebas | Ejecuta los casos y registra resultados. |
| Responsable de correcciones | Ajusta el código ante defectos encontrados. |

Ver los casos de prueba detallados en `01-casos-de-prueba.md` y el registro de ejecución en
`02-resultados-de-pruebas.md`.

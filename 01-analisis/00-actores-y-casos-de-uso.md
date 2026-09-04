# Actores y casos de uso — Café Claro

## Actores

| Actor | Descripción |
|---|---|
| **Visitante** | Usuario no autenticado. Puede navegar el catálogo y armar un carrito local. |
| **Cliente** | Usuario autenticado con rol `cliente`. Puede confirmar pedidos y ver su historial. |
| **Administrador** | Usuario autenticado con rol `administrador`. Gestiona inventario, pedidos, promociones y métricas. |
| **API de WhatsApp Cloud (Meta)** | Sistema externo que recibe las promociones a enviar (actor secundario / sistema externo). |

## Catálogo de casos de uso

| ID | Caso de uso | Actor principal |
|---|---|---|
| CU-01 | Registrarse | Visitante |
| CU-02 | Iniciar sesión | Visitante |
| CU-03 | Cerrar sesión | Cliente / Administrador |
| CU-04 | Explorar catálogo | Visitante |
| CU-05 | Gestionar carrito | Visitante |
| CU-06 | Confirmar pedido | Cliente |
| CU-07 | Consultar mi historial de pedidos | Cliente |
| CU-08 | Gestionar productos (CRUD) | Administrador |
| CU-09 | Consultar y actualizar pedidos | Administrador |
| CU-10 | Gestionar promociones | Administrador |
| CU-11 | Enviar promoción por WhatsApp | Administrador (con apoyo de API de WhatsApp) |
| CU-12 | Registrar calificación y recomendación | Cliente / Visitante |
| CU-13 | Consultar métricas de atención | Administrador |

## Diagrama de casos de uso

```mermaid
flowchart LR
    Visitante((Visitante))
    Cliente((Cliente))
    Admin((Administrador))
    WhatsApp((API WhatsApp Cloud))

    Visitante --> CU01[Registrarse]
    Visitante --> CU02[Iniciar sesión]
    Visitante --> CU04[Explorar catálogo]
    Visitante --> CU05[Gestionar carrito]
    Visitante --> CU12[Registrar opinión]

    Cliente --> CU03[Cerrar sesión]
    Cliente --> CU06[Confirmar pedido]
    Cliente --> CU07[Consultar mis pedidos]
    Cliente --> CU12

    Admin --> CU03
    Admin --> CU08[Gestionar productos]
    Admin --> CU09[Consultar y actualizar pedidos]
    Admin --> CU10[Gestionar promociones]
    Admin --> CU11[Enviar promoción]
    Admin --> CU13[Consultar métricas]

    CU11 --> WhatsApp
```

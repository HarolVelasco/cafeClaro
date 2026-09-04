# Alcance y objetivos — Café Claro

## 1. Problema

Una tienda de café de origen atiende pedidos de forma manual (WhatsApp, redes sociales o en
persona), lo que dificulta llevar control del inventario, del historial de pedidos por
cliente y de la comunicación de promociones. No existe un canal digital propio donde el
cliente pueda ver el catálogo actualizado, armar su pedido y hacer seguimiento, ni una
herramienta para que el negocio administre stock y mida la atención brindada.

## 2. Objetivo general

Desarrollar un sistema web de pedidos en línea para Café Claro que permita a los clientes
registrarse, consultar el catálogo de productos, generar pedidos desde un carrito de compras
y a los administradores gestionar el inventario, los pedidos, las promociones y las métricas
de atención al cliente.

## 3. Objetivos específicos

- Permitir el registro e inicio de sesión de clientes y administradores con roles diferenciados.
- Mostrar un catálogo de productos organizado por categorías, con control de stock disponible.
- Permitir a un cliente autenticado armar un carrito y confirmar un pedido asociado a su cuenta.
- Permitir a un administrador crear, editar y dar de baja productos (CRUD de inventario).
- Permitir a un administrador consultar todos los pedidos y actualizar su estado
  (`recibido`, `en_revisión`, `confirmado`, `cancelado`).
- Permitir a un administrador crear y enviar promociones a los clientes registrados a través
  de WhatsApp Cloud API.
- Registrar y mostrar métricas de atención (personas atendidas y calificación promedio) y
  opiniones de clientes.

## 4. Alcance

### Incluido
- Sitio público (`index.html`) con catálogo, carrito y formulario de pedido.
- Autenticación de usuarios con dos roles: `cliente` y `administrador`.
- Panel administrativo (`admin.html`) con inventario, pedidos, promociones y métricas.
- API REST en PHP para autenticación, productos, pedidos y promociones.
- Base de datos relacional en MySQL (`database.sql`) con datos de ejemplo.
- Envío de promociones por WhatsApp Cloud API (Meta).

### Fuera de alcance (versión actual)
- Pasarela de pago en línea (los pedidos se confirman, el pago se gestiona fuera del sistema).
- Aplicación móvil nativa.
- Recuperación de contraseña por correo (no implementada en `api/auth.php`).
- Facturación electrónica.

## 5. Usuarios / interesados (stakeholders)

| Interesado | Rol frente al sistema |
|---|---|
| Dueño(a) / administrador de Café Claro | Gestiona inventario, pedidos, promociones y métricas. |
| Cliente | Se registra, consulta catálogo y realiza pedidos. |
| Visitante no registrado | Explora el catálogo y arma un carrito local, pero debe registrarse para confirmar el pedido. |

## 6. Restricciones técnicas

- El backend requiere PHP con extensión PDO y un servidor MySQL (entorno de referencia: XAMPP).
- El sistema no funciona abriendo los archivos HTML directamente (`file://`); requiere Apache,
  porque el frontend consume la API por `fetch()`.
- El envío de promociones depende de credenciales válidas de WhatsApp Cloud API configuradas
  en `api/config.php`.

# Diagrama de despliegue — Café Claro

```mermaid
flowchart TB
    subgraph Usuario["Dispositivo del usuario"]
        Nav[Navegador web]
    end

    subgraph Servidor["Servidor XAMPP (local o VPS)"]
        Apache[Apache HTTP Server]
        PHP[PHP 7.4+ / PDO]
        MySQL[(MySQL / MariaDB<br/>BD: cafe_claro)]
        Files["/htdocs/cafe-claro<br/>HTML, CSS, JS, api/*.php"]
    end

    subgraph Meta["Servicios externos"]
        WA[WhatsApp Cloud API]
    end

    Nav -- HTTP/HTTPS --> Apache
    Apache --> Files
    Files -- incluye --> PHP
    PHP -- PDO/mysqli --> MySQL
    PHP -- HTTPS (server-to-server) --> WA
```

## Componentes de despliegue

| Componente | Descripción |
|---|---|
| Navegador del usuario | Ejecuta el frontend estático (HTML/CSS/JS), sin instalación. |
| Apache HTTP Server | Sirve los archivos estáticos y ejecuta los scripts PHP de `api/`. |
| PHP + PDO | Motor de ejecución del backend; requiere extensión `pdo_mysql` habilitada. |
| MySQL/MariaDB | Base de datos `cafe_claro`, según `database.sql`. |
| WhatsApp Cloud API | Servicio externo de Meta, invocado solo desde el servidor (nunca desde el navegador). |

## Entornos

- **Desarrollo/local:** XAMPP en la máquina del desarrollador, carpeta del proyecto en
  `htdocs/cafe-claro`, base de datos local sin contraseña (ver
  `05-implementacion/00-manual-de-instalacion.md`).
- **Producción (sugerido, fuera del alcance actual del proyecto):** un servidor LAMP con
  Apache + PHP + MySQL, certificado HTTPS y variables sensibles (`WHATSAPP_ACCESS_TOKEN`,
  credenciales de BD) fuera del control de versiones.

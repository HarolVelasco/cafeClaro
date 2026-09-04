# Café Claro — Documentación del proyecto de software

**Café Claro** es un sistema web de pedidos para una tienda de café de origen. Permite a los
clientes registrarse, explorar el catálogo, armar un carrito y confirmar pedidos; y permite al
administrador gestionar el inventario, revisar pedidos, publicar promociones por WhatsApp y
consultar métricas de atención. Está construido con **HTML, CSS y JavaScript** en el frontend,
**PHP (PDO)** en el backend y **MySQL** como motor de base de datos, pensado para ejecutarse
sobre **XAMPP** (Apache + MySQL).

Este repositorio documenta el proyecto siguiendo el ciclo de vida de ingeniería de software,
organizado en seis carpetas que se suben en este orden:

| Carpeta | Contenido |
|---|---|
| `00-ingenieria-de-requerimientos` | Alcance, objetivos, requerimientos funcionales y no funcionales, historias de usuario y matriz de trazabilidad. |
| `01-analisis` | Actores, casos de uso, diccionario de datos y reglas de negocio. |
| `02-diseno` | Arquitectura, diagrama de clases, modelo entidad-relación, diseño de interfaces y despliegue. |
| `03-desarrollo` | Código fuente del sistema (`cafe-claro/`), estándares de codificación y estructura del proyecto. |
| `04-pruebas` | Plan de pruebas, casos de prueba y resultados. |
| `05-implementacion` | Manual de instalación, manual de usuario y plan de despliegue. |

## Cómo usar este repositorio

1. Clona o descarga el repositorio completo.
2. Revisa las carpetas en el orden numerado: cada una depende conceptualmente de la anterior
   (los requerimientos alimentan el análisis, el análisis alimenta el diseño, etc.).
3. El código fuente ejecutable está únicamente en `03-desarrollo/cafe-claro/`. Sigue las
   instrucciones de `05-implementacion/00-manual-de-instalacion.md` para levantarlo en XAMPP.

## Nombre del proyecto

El proyecto se llama **Café Claro** (nombre visible en la página y en toda la documentación).
El identificador técnico usado en carpetas, base de datos y rutas es su versión en minúsculas
y sin tildes: `cafe-claro` (carpeta / repositorio) y `cafe_claro` (base de datos).

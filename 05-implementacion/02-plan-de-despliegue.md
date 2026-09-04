# Plan de despliegue e implementación — Café Claro

## 1. Estrategia de implementación

Implementación directa (sin migración de datos previos, ya que reemplaza un proceso manual
por WhatsApp/redes sociales). Se recomienda un periodo de **operación paralela corta**: el
negocio sigue recibiendo pedidos por sus canales habituales mientras valida que Café Claro
funciona correctamente con usuarios reales.

## 2. Fases de despliegue

| Fase | Actividad | Responsable |
|---|---|---|
| 1. Preparación | Instalar XAMPP en el equipo/servidor definitivo, siguiendo `00-manual-de-instalacion.md` | Encargado técnico |
| 2. Carga de datos reales | Reemplazar los productos de ejemplo de `database.sql` por el catálogo real de Café Claro | Administrador del negocio |
| 3. Configuración de WhatsApp | Crear la app en Meta y completar `api/config.php` con credenciales reales | Encargado técnico |
| 4. Creación de cuenta administradora | Registrar la cuenta del dueño/administrador y elevarla a rol `administrador` | Encargado técnico |
| 5. Pruebas de aceptación | Ejecutar los casos de `04-pruebas/01-casos-de-prueba.md` en el ambiente definitivo | Equipo de pruebas / administrador |
| 6. Capacitación | Recorrer el manual de usuario con el equipo del negocio (registro, pedidos, panel admin) | Encargado técnico |
| 7. Puesta en marcha | Publicar el enlace del sitio a los clientes | Administrador del negocio |
| 8. Monitoreo post-implementación | Revisar pedidos, errores en logs de PHP y calificación promedio durante las primeras semanas | Administrador del negocio |

## 3. Plan de reversión (rollback)

- Mantener un respaldo del `database.sql` original y un `mysqldump` de la base antes de cada
  actualización de código o esquema.
- Si una actualización de la aplicación falla en producción, restaurar la carpeta anterior de
  `cafe-claro` en `htdocs` y, de ser necesario, restaurar el respaldo de base de datos.

## 4. Mantenimiento posterior

- Respaldar la base de datos `cafe_claro` periódicamente (exportación desde phpMyAdmin).
- Revisar el stock mínimo de productos para anticipar reposición (`stock_minimo` en la tabla
  `productos`).
- Rotar el token de WhatsApp Cloud API según la vigencia definida por Meta.
- Revisar `error_log` del servidor ante fallas reportadas por usuarios.

## 5. Checklist final de implementación

- [ ] Ambiente XAMPP instalado y verificado en el equipo/servidor definitivo.
- [ ] Base de datos `cafe_claro` importada con el catálogo real.
- [ ] Credenciales de WhatsApp Cloud API configuradas y probadas con un envío de prueba.
- [ ] Cuenta de administrador creada y validada.
- [ ] Casos de prueba críticos (severidad alta) ejecutados y aprobados.
- [ ] Manual de usuario compartido con el equipo del negocio.
- [ ] Respaldo inicial de la base de datos realizado antes de la puesta en marcha.

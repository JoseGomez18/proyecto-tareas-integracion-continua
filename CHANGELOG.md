# Historial de cambios

Los cambios se agrupan por versiones semánticas previas a la versión 1.0.0. Cada entrada indica el commit real que marca el cierre técnico de esa etapa. Las etiquetas Git correspondientes deben apuntar a esos mismos commits.

## [0.3.0] - 2026-12-02

Commit de referencia: `ebc2a25`.

### Añadido

- Dockerfile propio para PostgreSQL basado en `postgres:16.6-alpine`.
- Script `db/init.sql` para crear el esquema inicial de tareas.
- Construcción de imágenes propias para la aplicación y PostgreSQL, con etiquetas locales o basadas en el número del build.

## [0.2.0] - 2026-11-23

Commit de referencia: `5efc3c0`.

### Añadido

- Jenkins ejecutado en Docker y configuración persistente.
- Pipeline como código en `Jenkinsfile`, con etapas de checkout, construcción y prueba de integración.
- Detección periódica de cambios del repositorio mediante `Poll SCM`.

### Corregido

- Aislamiento de recursos Docker y corrección de la prueba de integración de Jenkins.

## [0.1.0] - 2026-11-10

Commit de referencia: `016cdc0`.

### Añadido

- API de tareas en Flask y persistencia en PostgreSQL.
- Contenedores de aplicación y base de datos orquestados mediante Docker Compose.
- Pruebas unitarias y prueba de comunicación entre la aplicación y PostgreSQL en GitHub Actions.

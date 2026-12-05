# Problemas y soluciones

Los siguientes casos describen incidencias o advertencias encontradas durante la configuración y ejecución del proyecto. Cada caso resume su causa, la corrección aplicada o recomendada, una medida preventiva y la evidencia disponible.

## 1. Descubrimiento de las pruebas en GitHub Actions

- **Causa:** ejecutar `pytest` como comando directo no resolvía consistentemente el módulo local `app` en el entorno del workflow.
- **Solución:** invocar las pruebas con `python -m pytest`.
- **Prevención:** mantener el mismo comando en el entorno local y en CI.
- **Evidencia:** [commit 7142221](https://github.com/JoseGomez18/proyecto-tareas-integracion-continua/commit/7142221), que actualiza el comando del workflow.

## 2. Dirección de PostgreSQL dentro de Docker

- **Causa:** dentro del contenedor de Flask, `localhost` apunta al propio contenedor y no al servicio PostgreSQL.
- **Solución:** configurar `DATABASE_URL` con el host `db` y requerir esta variable en la aplicación.
- **Prevención:** usar el nombre del servicio de Compose para las conexiones entre contenedores.
- **Evidencia:** [commit 64953a0](https://github.com/JoseGomez18/proyecto-tareas-integracion-continua/commit/64953a0) y `docker-compose.yml`.

## 3. Servicios todavía no saludables al comenzar las pruebas

- **Causa:** `docker compose up -d` no espera a que los servicios acepten conexiones.
- **Solución:** configurar healthchecks, iniciar con `docker compose up --wait` y reintentar las solicitudes HTTP.
- **Prevención:** ejecutar las pruebas de integración después de que Flask y PostgreSQL estén saludables.
- **Evidencia:** [commit 612fb31](https://github.com/JoseGomez18/proyecto-tareas-integracion-continua/commit/612fb31) y configuraciones de CI.

## 4. Error de indentación en Jenkins

- **Causa:** el comando Python de varias líneas tenía una indentación incompatible con la ejecución del shell.
- **Solución:** corregir el bloque y repetir el pipeline.
- **Prevención:** versionar la prueba en un archivo Python o validar la indentación del comando antes de ejecutarlo.
- **Evidencia:** consola de Jenkins, Entrega 2, páginas 32–33; figuras 8 y 9 del informe.

## 5. Resultado de CircleCI no visible durante una incidencia

- **Causa:** durante una revisión, CircleCI tuvo una interrupción temporal al cargar los datos del pipeline.
- **Solución:** consultar nuevamente la consola y verificar el pipeline #6 exitoso en `main`.
- **Prevención:** guardar el enlace directo al run y consultar el estado del servicio si la consola no carga.
- **Evidencia:** [pipeline #6](https://app.circleci.com/pipelines/circleci/9RtzwD5UvMBvw47etVAbhT/RFRzXAZrFULNaxwd4N6EzL/6/workflows/e03873c6-e159-48a1-9270-2ed648d062df/jobs/6) y [reporte de estado de CircleCI](https://stspg.io/24z0y8jyls4w).

## 6. Advertencia de compatibilidad en GitHub Actions

- **Causa:** `actions/checkout@v4` y `actions/setup-python@v5` emitieron una advertencia al ejecutarse con Node.js 24.
- **Solución:** actualizar las acciones a versiones compatibles y revisar un nuevo run.
- **Prevención:** mantener actualizadas las acciones y leer las anotaciones de cada ejecución.
- **Evidencia:** resumen del run #11 y [aviso de GitHub sobre Node.js 20](https://github.blog/changelog/2026-09-23-node-20-is-no-longer-available-in-github-actions/).

# Entrega final: integración continua

**Integración continua**
**Integrantes:** Catalina Severino Giraldo, Jose Gomez Escobar y Raúl Santiago Piza Téllez
**Fecha de entrega:** 8 de diciembre de 2026

**Repositorio:** [proyecto-tareas-integracion-continua](https://github.com/JoseGomez18/proyecto-tareas-integracion-continua)
**GitHub Actions:** [workflows del repositorio](https://github.com/JoseGomez18/proyecto-tareas-integracion-continua/actions)
**CircleCI:** [pipeline del proyecto](https://app.circleci.com/pipelines/circleci/9RtzwD5UvMBvw47etVAbhT/RFRzXAZrFULNaxwd4N6EzL)
**Video de sustentación:** __________________________________________

## 1. Introducción

El proyecto desarrolla una API de tareas con Flask y PostgreSQL. Docker Compose ejecuta la aplicación y la base de datos en contenedores separados. Jenkins, GitHub Actions y CircleCI automatizan la construcción y las pruebas del sistema.

## 2. Plataforma integrada: contenedores y Jenkins

La aplicación Flask y la base de datos PostgreSQL se construyen desde los archivos `app/Dockerfile` y `db/Dockerfile`. El archivo `docker-compose.yml` define los dos servicios, la red `tareas-net`, sus controles de salud y el volumen persistente. `db/init.sql` crea el esquema de tareas al inicializar una base de datos nueva (Docker, s. f.).

En la Entrega 2, Compose utilizaba directamente la imagen oficial de PostgreSQL y Jenkins construía únicamente la imagen de Flask. La retroalimentación llevó a añadir `db/Dockerfile` y `db/init.sql`, de modo que el proyecto construye ambos contenedores desde su repositorio. El Dockerfile de PostgreSQL contiene:

```dockerfile
FROM postgres:16.6-alpine
COPY init.sql /docker-entrypoint-initdb.d/001-init.sql
```

Compose identifica las imágenes con el número de ejecución de Jenkins o con la etiqueta `local` en ejecución local:

```yaml
services:
  app:
    image: proyecto-tareas-app:${BUILD_NUMBER:-local}
  db:
    image: proyecto-tareas-db:${BUILD_NUMBER:-local}
```

El archivo `db/init.sql` crea la tabla de tareas:

```sql
CREATE TABLE IF NOT EXISTS tareas (
    id SERIAL PRIMARY KEY,
    titulo VARCHAR(200) NOT NULL,
    completada BOOLEAN NOT NULL DEFAULT FALSE,
    creada_en TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

Para construir y levantar los servicios y verificar una creación y consulta de tarea en el puerto predeterminado:

```bash
docker compose build
docker compose up -d --wait
curl -X POST http://localhost:5000/tareas \
  -H "Content-Type: application/json" \
  -d '{"titulo":"Prueba de comunicación"}'
curl http://localhost:5000/tareas
```

El `Jenkinsfile` contiene las etapas Checkout, Build y Test, y limpia los servicios al finalizar. También declara `Poll SCM` cada dos minutos. La evidencia de Jenkins muestra la construcción de las imágenes app y db y la prueba POST/GET. El build local #2 terminó en 35 s; fue una ejecución local y no demuestra que un push a GitHub active Jenkins automáticamente.

La salida esperada de la etapa de integración es:

```text
proyecto-tareas-app:<BUILD_NUMBER> Built
proyecto-tareas-db:<BUILD_NUMBER> Built
Integración app -> PostgreSQL: OK
Finished: SUCCESS
```

## 3. Servicios de integración continua

Los servicios de integración continua ejecutan automáticamente la construcción y las pruebas del proyecto cuando hay cambios en el repositorio. En esta entrega, GitHub Actions y CircleCI son los dos servicios en la nube; Jenkins ejecuta el pipeline en un equipo propio. Los tres comprueban la misma aplicación con ejecuciones independientes.

### 3.1 Flujo del proceso

El diagrama presenta tres validaciones separadas: Jenkins consulta el repositorio mediante Poll SCM cada dos minutos; GitHub Actions se activa con push y pull request; CircleCI se activa con cada push. Las ejecuciones documentadas se verificaron por separado y no corresponden a un único push que haya iniciado las tres.

![Flujo de integración continua](evidencias/flujo_integracion_continua.png)

### 3.2 GitHub Actions

El workflow `.github/workflows/ci.yml` se ejecuta en cada push y pull request. Instala las dependencias, ejecuta las pruebas con `pytest`, construye las dos imágenes, espera el estado saludable de los servicios y prueba la comunicación mediante `POST /tareas` y `GET /tareas`.

El run #11, asociado al commit `00aa2fe`, terminó correctamente. El job duró 38 s y la ejecución completa se mostró en 42 s. También se conserva un fallo controlado de una aserción: el run falló, el commit `f62a07c` restauró la expectativa correcta y el run siguiente pasó. El fallo fue preparado para comprobar que el workflow detecta errores; no se reporta como una falla espontánea.

### 3.3 CircleCI

El archivo `.circleci/config.yml` ejecuta pruebas unitarias, construye ambas imágenes, inicia los servicios, espera sus controles de salud y prueba `POST /tareas` y `GET /tareas`. La aplicación de GitHub está conectada y el disparador de todos los pushes está habilitado.

El pipeline #6 de `main`, commit `00aa2fe`, terminó correctamente. El job `build-and-test` duró 31 s y el pipeline completo se mostró en 36 s. En esta entrega CircleCI construye y prueba la aplicación; no publica las imágenes en un registro ni despliega el sistema.

### 3.4 Evidencias

El documento incluye capturas de las ejecuciones exitosas de GitHub Actions y CircleCI, el fallo controlado y su corrección, y las capturas del pipeline de Jenkins y de las pruebas de la API.

## 4. Comparación de herramientas

| Herramienta | Configuración y ejecución observada | Tiempo medido | Costo del plan | Facturación observada |
|---|---|---:|---|---|
| Jenkins | `Jenkinsfile` y `Poll SCM`. Build local #2 exitoso; evidencia de Entrega 2. | 35 s local; aprox. 15 s promedio en Stage View de Entrega 2. | Software con licencia MIT; costo de operación local no medido (Jenkins, s. f.). | No se registró facturación en nube; la ejecución fue en equipo local. |
| GitHub Actions | `.github/workflows/ci.yml`, push y pull request. Run #11 exitoso, commit `00aa2fe`. | 38 s de job; 42 s en el listado. | El panel de facturación consultado registró US$0 (4 de diciembre de 2026). | US$0 registrados en el panel consultado; servicio alojado por GitHub (GitHub, s. f.). |
| CircleCI | `.circleci/config.yml`, GitHub App y todos los pushes. Pipeline #6 exitoso, commit `00aa2fe`. | 31 s de job; 36 s de pipeline. | Plan Free; el panel consultado registró US$0 (4 de diciembre de 2026). | US$0 registrados en el panel consultado; servicio alojado por CircleCI (CircleCI, s. f.). |

Los tiempos corresponden a las consolas de cada servicio. Son referencias del proyecto, no una comparación controlada: Jenkins se ejecutó localmente y los servicios en la nube utilizaron sus propios entornos.

Se recomienda GitHub Actions como servicio principal porque está integrado con el repositorio, ejecuta el flujo en push y pull request y no registró cargos en el panel consultado. CircleCI complementa la solución como segundo CI en la nube y obtuvo el menor tiempo de job en las mediciones disponibles. Jenkins facilita las pruebas locales; el costo de mantener el equipo que lo ejecuta no se midió.

## 5. Fallos y correcciones

En la Entrega 2, Jenkins falló durante la prueba de integración por un error de indentación en Python (`IndentationError: unexpected indent`). Se corrigió el bloque y el build posterior terminó correctamente (Entregas 2, pp. 32–33).

Para comprobar la detección de errores en GitHub Actions, se modificó deliberadamente una aserción de la prueba. El job falló, el commit `f62a07c` restauró la expectativa correcta y el run posterior pasó. Esta fue una prueba controlada del pipeline.

## 6. Historial de cambios y versiones

`CHANGELOG.md` relaciona las versiones semánticas con los commits de cada entrega:

- `v0.1.0`, Entrega 1, commit `016cdc0`.
- `v0.2.0`, Entrega 2, commit `5efc3c0`.
- `v0.3.0`, Entrega 3, commit `ebc2a25`.

Las tres etiquetas están publicadas en GitHub y apuntan a los commits indicados.

## 7. Solución de problemas

### 7.1. Descubrimiento de las pruebas en GitHub Actions

**Causa:** ejecutar `pytest` directamente no resolvía de manera consistente el módulo local `app` en el entorno del workflow. **Solución:** invocar las pruebas con `python -m pytest`. **Prevención:** usar el mismo comando en el equipo local y en CI. **Evidencia:** commit [`7142221`](https://github.com/JoseGomez18/proyecto-tareas-integracion-continua/commit/7142221), que actualiza el comando del workflow.

### 7.2. Dirección de PostgreSQL dentro de Docker

**Causa:** dentro del contenedor de Flask, `localhost` apunta al propio contenedor y no a PostgreSQL. **Solución:** usar `DATABASE_URL` con el host `db` y requerir esta variable en la aplicación. **Prevención:** conectar los servicios de Compose por su nombre de servicio. **Evidencia:** commit [`64953a0`](https://github.com/JoseGomez18/proyecto-tareas-integracion-continua/commit/64953a0) y `docker-compose.yml`.

### 7.3. Servicios todavía no saludables al comenzar las pruebas

**Causa:** `docker compose up -d` no espera por sí solo a que la aplicación y PostgreSQL estén listas. **Solución:** configurar healthchecks, usar `docker compose up --wait` y reintentar las solicitudes HTTP. **Prevención:** iniciar la integración solo después de que ambos servicios estén saludables. **Evidencia:** commit [`612fb31`](https://github.com/JoseGomez18/proyecto-tareas-integracion-continua/commit/612fb31) y los archivos de CI.

### 7.4. Error de indentación en Jenkins

**Causa:** el comando Python de varias líneas tenía una indentación incompatible con la ejecución del shell. **Solución:** corregir el bloque y repetir el pipeline. **Prevención:** versionar la prueba en un archivo Python o validar el comando antes de ejecutarlo. **Evidencia:** consola de Jenkins, Entrega 2, pp. 32–33; figuras 8 y 9.

### 7.5. Resultado de CircleCI no visible durante una incidencia

**Causa:** durante una revisión, CircleCI tuvo una interrupción temporal al cargar los datos del pipeline. **Solución:** volver a consultar la consola una vez recuperado el servicio y verificar el pipeline #6 exitoso en `main`. **Prevención:** guardar el enlace directo al run y consultar el estado del servicio si la consola no carga. **Evidencia:** [pipeline #6](https://app.circleci.com/pipelines/circleci/9RtzwD5UvMBvw47etVAbhT/RFRzXAZrFULNaxwd4N6EzL/6/workflows/e03873c6-e159-48a1-9270-2ed648d062df/jobs/6) y [reporte de estado de CircleCI](https://stspg.io/24z0y8jyls4w).

### 7.6. Advertencia de compatibilidad en GitHub Actions

**Causa:** `actions/checkout@v4` y `actions/setup-python@v5` emitieron una advertencia al ejecutarse con Node.js 24. **Solución:** actualizar las acciones a versiones compatibles y revisar un nuevo run. **Prevención:** mantener actualizadas las acciones y leer las anotaciones de cada ejecución. **Evidencia:** resumen del run #11 y aviso de [GitHub sobre Node.js 20](https://github.blog/changelog/2026-09-23-node-20-is-no-longer-available-in-github-actions/).

## 8. Responsabilidades y opiniones

| Integrante | Responsabilidad documentada | Evidencia en commits | Opinión sobre las herramientas |
|---|---|---|---|
| Catalina Severino Giraldo | Desarrollo de la API Flask/PostgreSQL, Compose y Jenkins en las entregas iniciales; construcción propia de PostgreSQL en Entrega 3. | `91ba9ab`, `34484b9`, `dc6910b`, `ebc2a25` |  |
| Jose Gomez Escobar | Configuración de CircleCI junto con Raúl y consolidación de la evidencia y el informe final. | `453f47f`, `e067c8c` y commits de documentación de diciembre de 2026. | En mi experiencia, GitHub Actions es la opción más práctica como CI principal porque se integra directamente con el repositorio y ejecuta el flujo en push y pull request. CircleCI fue 7 s más rápido en esta medición y funciona bien como segundo servicio. Jenkins permite validar localmente, aunque para demostrar el disparo automático debe conectarse al repositorio. |
| Raúl Santiago Piza Téllez | Configuración de CircleCI junto con Jose y apoyo a la integración de los servicios en la nube. | Trabajo conjunto; commits técnicos `453f47f` y `e067c8c` registrados a nombre de Jose. |  |

## 9. Conclusiones

El proyecto construye las imágenes de Flask y PostgreSQL desde el repositorio y ejecuta pruebas unitarias y de integración en GitHub Actions y CircleCI. También se verificaron ejecuciones del Jenkinsfile en Jenkins local y se conserva la evidencia de Jenkins de las entregas anteriores. Los datos medidos respaldan GitHub Actions como servicio principal y CircleCI como segundo CI en la nube. Para acreditar la integración automática completa, falta demostrar que el mismo push active Jenkins y ambos servicios en la nube.

## 10. Referencias

CircleCI. (s. f.). *CircleCI plans overview*. https://circleci.com/docs/guides/plans-pricing/plan-free/

CircleCI. (2026, 4 de diciembre). *Issues with loading pipeline data*. https://stspg.io/24z0y8jyls4w

Docker, Inc. (s. f.). *Docker Compose overview*. https://docs.docker.com/compose/

GitHub. (s. f.). *Billing and usage for GitHub Actions*. https://docs.github.com/en/actions/concepts/billing-and-usage

GitHub. (s. f.). *GitHub Actions documentation*. https://docs.github.com/en/actions

GitHub. (2026, 23 de septiembre). *Node 20 is no longer available in GitHub Actions*. https://github.blog/changelog/2026-09-23-node-20-is-no-longer-available-in-github-actions/

Jenkins. (s. f.). *MIT License*. https://www.jenkins.io/license/

# Problemas reales y cómo se resolvieron

Este borrador reúne problemas respaldados por el historial del repositorio y las entregas previas. Antes de entregar, agreguen las capturas o enlaces directos a cada ejecución. El caso 5 fue una observación de retroalimentación académica, no una caída de ejecución.

## 1. Pytest no se ejecutaba desde el contexto esperado

- **Síntoma:** el workflow necesitó cambiar la forma de invocar las pruebas.
- **Causa:** ejecutar `pytest` directamente no resolvía de forma confiable el módulo local `app` en ese contexto.
- **Solución:** usar `python -m pytest`, que ejecuta pytest desde el intérprete configurado para el job.
- **Prevención:** usar el mismo comando localmente y en los servicios de CI.
- **Evidencia:** commit `7142221` modifica el comando de `.github/workflows/ci.yml`. Agregar el log de la ejecución previa si aún está disponible.

## 2. La aplicación podía intentar conectarse a PostgreSQL por `localhost`

- **Síntoma:** la aplicación dentro del contenedor no tenía una dirección válida de base de datos si faltaba configuración.
- **Causa:** el código tenía una URL predeterminada con host `localhost`. Dentro del contenedor de Flask, `localhost` apunta a ese contenedor y no al servicio de PostgreSQL.
- **Solución:** exigir `DATABASE_URL` y configurar Compose para conectarse al servicio `db`.
- **Prevención:** mantener la dirección de base de datos en el entorno, usar `db:5432` dentro de Compose y no usar `localhost` como host interno.
- **Evidencia:** commit `64953a0` y archivo `docker-compose.yml`.

## 3. La prueba podía empezar antes de que los servicios estuvieran listos

- **Síntoma:** la comprobación HTTP podía ejecutarse cuando PostgreSQL o Flask todavía estaban iniciando.
- **Causa:** `docker compose up -d` inicia los contenedores en segundo plano y no espera por sí solo a que estén saludables.
- **Solución:** agregar healthchecks, esperar con `docker compose up -d --wait` y reintentar las solicitudes de integración.
- **Prevención:** mantener healthchecks en ambos servicios y usar la espera de salud antes de enviar solicitudes.
- **Evidencia:** commit `612fb31` actualiza Compose y el workflow de GitHub Actions.

## 4. El test de integración de Jenkins falló por indentación

- **Síntoma:** Jenkins reportó `IndentationError: unexpected indent` en el código Python de la prueba.
- **Causa:** el comando Python de varias líneas tenía una indentación incompatible con la forma en que el shell lo ejecutaba.
- **Solución:** corregir el comando y ejecutar de nuevo el pipeline; el build posterior terminó correctamente.
- **Prevención:** mover la prueba a un archivo Python versionado o mantener un comando de shell cuya indentación haya sido validada.
- **Evidencia:** salida de consola y build corregido en *IntegracionContinua-Entrega2Corregido.pdf*, páginas 31–32; commit `34484b9`.

## 5. La imagen de PostgreSQL no se construía desde el proyecto

- **Observación:** la retroalimentación de la entrega pidió que el proyecto construyera sus dos imágenes, no solo la de Flask.
- **Causa:** Compose usaba directamente `postgres:16.6-alpine`, por lo que no había una imagen propia del servicio de base de datos ni se incorporaba el esquema inicial al construirla.
- **Solución:** agregar `db/Dockerfile` basado en la imagen oficial y `db/init.sql`, y configurar Compose para construir ambos servicios.
- **Prevención:** verificar en cada cambio que el Build de CI muestre las imágenes `proyecto-tareas-app` y `proyecto-tareas-db` construidas desde el repositorio.
- **Evidencia:** commits `dc6910b` y `ebc2a25`, archivos `db/Dockerfile`, `db/init.sql` y `docker-compose.yml`; descripción de la mejora en Entrega 3.

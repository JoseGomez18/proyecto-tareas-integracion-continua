# Proyecto Tareas — Integración continua

Aplicación web para gestionar tareas mediante una API desarrollada con Python y Flask. La aplicación utiliza PostgreSQL como segundo servicio y se ejecuta con Docker Compose. En esta entrega se integra Jenkins como gestor del pipeline de integración continua.

## Repositorio

Repositorio oficial de esta entrega:

<https://github.com/JoseGomez18/proyecto-tareas-integracion-continua>

## Arquitectura

La solución está compuesta por:

- `app`: API Flask que recibe las solicitudes HTTP y administra las tareas.
- `db`: PostgreSQL 16.6, encargado de almacenar las tareas.
- `jenkins`: servidor Jenkins utilizado para ejecutar el pipeline de integración continua.

La aplicación se conecta a PostgreSQL mediante el nombre interno del servicio `db`, no mediante `localhost` ni una dirección IP fija. Ambos servicios de la aplicación se comunican dentro de la red Docker `tareas-net`.

## Estructura del repositorio

```text
proyecto-tareas/
├── app/
│   ├── Dockerfile
│   ├── __init__.py
│   ├── app.py
│   └── database.py
├── db/
│   ├── Dockerfile
│   └── init.sql
├── tests/
│   └── test_app.py
├── jenkins/
│   └── Dockerfile
├── .circleci/config.yml
├── .github/workflows/ci.yml
├── docs/
│   ├── ENTREGA_FINAL_BORRADOR.md
│   └── PROBLEMAS_REALES.md
├── .dockerignore
├── .env.example
├── .gitignore
├── CHANGELOG.md
├── docker-compose.yml
├── docker-compose.jenkins.yml
├── Jenkinsfile
├── requirements.txt
└── README.md
```

PostgreSQL utiliza `postgres:16.6-alpine` como imagen base, pero el proyecto construye una imagen propia mediante `db/Dockerfile`. El archivo `db/init.sql` contiene el esquema inicial de la base de datos. Jenkins se construye a partir de `jenkins/Dockerfile` y utiliza un volumen para conservar su configuración.

## Requisitos

- Docker Desktop con Docker Compose v2.
- Git.
- Para ejecutar pruebas locales fuera de Docker: Python 3.12 o compatible.
- Para administrar Jenkins: un navegador web.

## Ejecutar la aplicación con Docker

Desde la carpeta raíz del repositorio:

```bash
cp .env.example .env
```

Edite `.env` y defina una contraseña local. Este archivo no se sube al repositorio porque está incluido en `.gitignore`.

Construir las dos imágenes:

```bash
docker compose build
```

En una ejecución local, las imágenes se etiquetan como `proyecto-tareas-app:local` y `proyecto-tareas-db:local`. En Jenkins, la variable `BUILD_NUMBER` permite etiquetarlas con el número de la ejecución, por ejemplo `proyecto-tareas-app:5` y `proyecto-tareas-db:5`.

Levantar los servicios y esperar a que estén saludables:

```bash
docker compose up -d --wait
```

Consultar el estado:

```bash
docker compose ps
```

La API estará disponible en `http://localhost:5000`. Si el puerto 5000 está ocupado, configure otro puerto externo en `.env`, por ejemplo:

```env
APP_PORT=5001
```

El puerto interno de la aplicación continúa siendo el 5000. Para acceder con el puerto alternativo se usaría `http://localhost:5001`.

## Endpoints de la API

| Método | Endpoint | Descripción |
|---|---|---|
| GET | `/` | Información general de la API |
| GET | `/health` | Verifica que la aplicación esté activa |
| POST | `/tareas` | Crea una tarea |
| GET | `/tareas` | Lista las tareas guardadas |
| PATCH | `/tareas/<id>/completar` | Marca una tarea como completada |

## Prueba de comunicación entre contenedores

La siguiente prueba demuestra una operación real de ida y vuelta: el `POST` guarda una tarea en PostgreSQL y el `GET` la recupera. La aplicación utiliza `db` como host de PostgreSQL dentro de Docker.

Con el puerto externo predeterminado:

```bash
curl -X POST http://localhost:5000/tareas \
  -H "Content-Type: application/json" \
  -d '{"titulo":"Prueba de comunicación"}'

curl http://localhost:5000/tareas
```

Si configuró `APP_PORT=5001`, reemplace `5000` por `5001` en los comandos.

También puede comprobar la red creada por Compose:

```bash
docker network inspect tareas-net
```

En la salida deben aparecer los contenedores `proyecto-tareas-app` y `proyecto-tareas-db`.

## Persistencia y limpieza

PostgreSQL utiliza el volumen `tareas-data` para conservar las tareas aunque se eliminen los contenedores.

Detener los contenedores y conservar los datos:

```bash
docker compose down
```

Detener los contenedores y eliminar también el volumen y los datos:

```bash
docker compose down -v --remove-orphans
```

## Pruebas locales

Para ejecutar las pruebas unitarias directamente en el entorno Python:

```bash
pip install -r requirements.txt
python -m pytest
```

Las pruebas están en `tests/test_app.py`.

## Jenkins

Jenkins se ejecuta en un contenedor independiente, con Docker CLI y Docker Compose disponibles para construir y probar los servicios del proyecto. El volumen `jenkins_home` conserva la configuración, los plugins, los jobs y las credenciales de Jenkins.

Construir la imagen personalizada de Jenkins:

```bash
docker compose -f docker-compose.jenkins.yml build
```

Levantar Jenkins:

```bash
docker compose -f docker-compose.jenkins.yml up -d
```

Abrir Jenkins en el navegador:

<http://localhost:8080>

Consultar los logs si se necesita obtener la contraseña inicial o revisar el arranque:

```bash
docker compose -f docker-compose.jenkins.yml logs -f jenkins
```

Detener Jenkins sin borrar su configuración:

```bash
docker compose -f docker-compose.jenkins.yml down
```

### Configuración del job

El job de Jenkins se configura como `Pipeline` y utiliza el pipeline definido en el archivo `Jenkinsfile` del repositorio:

- Repositorio: `https://github.com/JoseGomez18/proyecto-tareas-integracion-continua.git`.
- Rama: `*/main`.
- Script Path: `Jenkinsfile`.
- Credencial de GitHub: guardada en Jenkins, no escrita en el código.
- Disparador: `Poll SCM` con la expresión `H/2 * * * *`.

El disparador revisa periódicamente el repositorio y ejecuta el pipeline cuando detecta un nuevo commit. También se puede usar un webhook de GitHub si Jenkins está disponible desde Internet.

### Etapas del pipeline

El archivo `Jenkinsfile` contiene las siguientes etapas:

1. **Checkout:** descarga el código desde GitHub.
2. **Build:** construye las imágenes de la aplicación y PostgreSQL mediante `docker compose build`. PostgreSQL se construye con `db/Dockerfile`, basado en `postgres:16.6-alpine`.
3. **Test:** levanta los servicios, espera sus estados saludables y ejecuta una prueba automática POST/GET.

La prueba de integración se ejecuta dentro del contenedor `app`. Crea una tarea mediante la API y luego la consulta para verificar que la información fue guardada y recuperada desde PostgreSQL. Si la comunicación falla, el build falla.

El bloque `post` ejecuta siempre:

```groovy
docker compose down -v --remove-orphans
```

Así se limpian los contenedores y volúmenes temporales al finalizar cada build.

### Credenciales de Jenkins

Las credenciales se almacenan desde **Manage Jenkins → Credentials**:

- Credencial de GitHub para descargar el repositorio.
- Credencial secreta `postgres-ci-password` para la contraseña usada durante el pipeline.

Ninguna contraseña o token real se incluye en el repositorio.

## GitHub Actions

El workflow `.github/workflows/ci.yml` se conserva como verificación adicional y se ejecuta en cada `push` y `pull_request`. Realiza las siguientes acciones:

1. Instala las dependencias de Python.
2. Ejecuta las pruebas unitarias.
3. Construye las imágenes Docker.
4. Levanta la aplicación y PostgreSQL.
5. Ejecuta la prueba POST/GET de comunicación.
6. Muestra los logs si la integración falla.
7. Detiene y limpia los servicios.

GitHub Actions valida el proyecto en la nube. Para la entrega final, CircleCI ejecuta un flujo equivalente como segundo servicio de CI en la nube.

## CircleCI

La configuración está en `.circleci/config.yml` y utiliza el ejecutor Linux `machine` para disponer de Docker Engine y Docker Compose. CircleCI ejecuta las pruebas unitarias, construye las imágenes de Flask y PostgreSQL, inicia ambos servicios, espera a que estén saludables y prueba la operación POST/GET. Si la ejecución falla, muestra los logs de Compose; al final limpia los servicios y el volumen temporal.

Proyecto CircleCI: <https://app.circleci.com/pipelines/circleci/9RtzwD5UvMBvw47etVAbhT/RFRzXAZrFULNaxwd4N6EzL>.

CircleCI quedó conectado mediante su GitHub App, con `main` como rama de configuración/código y el trigger **All pushes** habilitado. Al 4 de diciembre de 2026, CircleCI reportaba una incidencia de lectura de datos de pipelines y el historial de este proyecto seguía vacío. El resumen del plan sí mostraba 69 créditos y 3 minutos agregados de cómputo en el proyecto, pero no permite verificar qué run los generó ni si terminó correctamente. No volver a disparar hasta que el proveedor resuelva la incidencia y se revise el historial. Los pull requests también deben verificarse y configurarse si se requiere que corran antes de integrar.

La configuración debe mantenerse alineada con `.github/workflows/ci.yml` y `Jenkinsfile`: las tres herramientas comprueban la aplicación y su comunicación con PostgreSQL.

La aplicación de CircleCI está instalada para este repositorio y el pipeline `build-and-test` apunta a `.circleci/config.yml`. No se necesitan secretos de despliegue para ejecutar estas pruebas.

## Historial de cambios

El archivo [`CHANGELOG.md`](CHANGELOG.md) resume las versiones por entrega y relaciona cada hito con su commit de referencia. Las etiquetas `v0.1.0`, `v0.2.0` y `v0.3.0` ya están publicadas en GitHub sobre los commits de referencia; el equipo debe confirmar que las versiones representen sus hitos acordados.

## Seguridad y buenas prácticas

- Las imágenes utilizan versiones explícitas; no se usa `latest`.
- `.dockerignore` evita incluir archivos innecesarios en la imagen.
- `.env` está excluido del repositorio mediante `.gitignore`.
- `.env.example` documenta las variables necesarias sin exponer secretos reales.
- Las credenciales de GitHub y PostgreSQL se almacenan en Jenkins.
- La comunicación entre la aplicación y la base de datos utiliza el nombre de servicio `db` dentro de la red Docker.


# Guion de sustentación: cambio y ejecución de CI

**Orden del video:** primero se presenta el segmento de Jenkins de Catalina; después, esta demostración de un cambio, el pull request y los dos servicios en la nube.  
**Duración sugerida de esta parte:** 3 a 4 minutos, según cuánto tarden las ejecuciones en completarse.

## Antes de grabar

Usa una rama nueva creada desde `main` y abre un pull request hacia `main`. Para el cambio demostrativo, actualiza el estado que devuelve la ruta `/` de la API y agrega su comprobación en la prueba unitaria:

- En `app/app.py`, cambia `"estado": "en desarrollo"` por `"estado": "disponible"`.
- En `tests/test_app.py`, dentro de `test_index()`, agrega `assert response.json["estado"] == "disponible"`.

Así se ve un cambio real de la aplicación y una prueba que verifica el nuevo resultado. Usa, por ejemplo, el nombre de rama `demo/estado-api`, el título del commit `Actualiza estado de la API` y el título del pull request `Actualizar estado informado por la API`.

**No anuncies que Jenkins se dispara con el pull request hasta comprobarlo.** El `Jenkinsfile` usa `pollSCM` y el trabajo solo detecta cambios en la rama que tiene configurada. Si Jenkins está siguiendo `main`, abre el PR para mostrar los chequeos de Actions y CircleCI; después de integrar el PR, el cambio en `main` debe activar Jenkins y las ejecuciones de nube en esa rama. Espera el intervalo de sondeo de Jenkins y confirma que el build corresponde a la versión integrada con el cambio.

## Secuencia para preparar y grabar

1. Antes de grabar, crea desde `main` la rama `demo/estado-api`, cambia `app/app.py` y `tests/test_app.py` como se indica arriba, guarda el commit y abre un pull request hacia `main`.
2. Empieza la grabación en el repositorio y muestra brevemente los archivos de configuración indicados abajo.
3. Abre el PR y muestra el diff de `app/app.py` y `tests/test_app.py`: debe verse el cambio de la API junto con su prueba.
4. Abre GitHub Actions. Muestra que el PR inició una ejecución y enseña las pruebas, la construcción de imágenes Docker, el inicio de Flask y PostgreSQL, la prueba de comunicación y la limpieza.
5. Abre CircleCI y muestra el pipeline que corresponde al cambio. Enseña los pasos equivalentes y el resultado.
6. Si se va a integrar el PR, muestra que los chequeos terminaron, integra el cambio y abre Jenkins. Espera a que el sondeo detecte el cambio en `main`; enseña el build y sus etapas. Confirma que Jenkins está construyendo la versión que contiene el cambio. Si Jenkins no está configurado para esa rama, no afirmes que se disparó con el PR.
7. Cierra mostrando las etiquetas `v0.1.0`, `v0.2.0` y `v0.3.0`.

## Archivos de configuración que debes mostrar

Abre estos archivos directamente en GitHub. Muéstralos unos segundos antes del pull request y explica su función en una frase:

| Archivo | Qué señalar | Qué hace |
|---|---|---|
| [`.github/workflows/ci.yml`](https://github.com/JoseGomez18/proyecto-tareas-integracion-continua/blob/main/.github/workflows/ci.yml) | `push`, `pull_request` y los pasos del job | Activa GitHub Actions con pushes y pull requests; instala Python, ejecuta pruebas, construye y levanta los servicios, valida la API y limpia. |
| [`.circleci/config.yml`](https://github.com/JoseGomez18/proyecto-tareas-integracion-continua/blob/main/.circleci/config.yml) | `build-and-test` y los pasos del job | Configura pruebas, construcción de imágenes, inicio saludable de los servicios, verificación de Flask con PostgreSQL y limpieza en CircleCI. |
| [`Jenkinsfile`](https://github.com/JoseGomez18/proyecto-tareas-integracion-continua/blob/main/Jenkinsfile) | `pollSCM` y las etapas `Checkout`, `Build`, `Test` | Define el sondeo de la rama configurada, la descarga del código, la construcción de contenedores y las pruebas en Jenkins. |
| [`docker-compose.yml`](https://github.com/JoseGomez18/proyecto-tareas-integracion-continua/blob/main/docker-compose.yml) | Los servicios de Flask y PostgreSQL y sus comprobaciones de salud | Define los dos contenedores que levantan y prueban los pipelines. |

Estos archivos configuran las herramientas del repositorio. El PR de demostración cambia la API y su prueba, para que se vea qué cambio ejecuta los pipelines.

## Enlaces útiles

- [Repositorio](https://github.com/JoseGomez18/proyecto-tareas-integracion-continua)
- [GitHub Actions: historial de main](https://github.com/JoseGomez18/proyecto-tareas-integracion-continua/actions?query=branch%3Amain)
- [CircleCI: pipelines de main](https://app.circleci.com/pipelines/circleci/9RtzwD5UvMBvw47etVAbhT/RFRzXAZrFULNaxwd4N6EzL?filter=branch%3Aequals%3Amain)
- [Etiquetas y versiones](https://github.com/JoseGomez18/proyecto-tareas-integracion-continua/tags)
- Jenkins local usado anteriormente: `http://localhost:8090/job/proyecto-tareas-local/`

## Texto literal para narrar

### Presentación y cambio en el pull request

> Buenas tardes, profesor y compañeros. Soy José Fernando Gómez. Después de la explicación de Jenkins que presenta Catalina, voy a mostrar cómo un cambio en el proyecto pasa por las pruebas y los servicios de integración continua. Para esta demostración actualicé el estado que informa la API y agregué una prueba unitaria para comprobar ese resultado. Aquí se ve el cambio propuesto en el pull request hacia la rama principal.

### Archivos de configuración

> Antes de revisar las ejecuciones, muestro cómo se configura la integración. En `ci.yml`, GitHub Actions se activa con pushes y pull requests y ejecuta las pruebas y validaciones con Docker Compose. En `.circleci/config.yml` está el flujo equivalente de CircleCI. El `Jenkinsfile` define el sondeo del repositorio, la construcción y las pruebas de Jenkins. Por último, `docker-compose.yml` define Flask y PostgreSQL, los servicios que utilizan los tres pipelines.

### GitHub Actions

> Primero reviso GitHub Actions. El cambio inició este flujo automáticamente. En el detalle vemos las pruebas de la aplicación. Después se construyen las imágenes de Docker y se levantan la aplicación Flask y PostgreSQL. El flujo también comprueba que la aplicación pueda guardar y consultar una tarea en la base de datos. Al final, se limpian los servicios temporales. La ejecución terminó correctamente.

### CircleCI

> Ahora reviso CircleCI, el segundo servicio en la nube. Este pipeline procesa el mismo cambio con un flujo equivalente: ejecuta las pruebas, construye las imágenes, inicia los servicios, comprueba la comunicación entre Flask y PostgreSQL y luego limpia los contenedores. Aquí verificamos que el trabajo también finalizó correctamente.

### Jenkins

> En Jenkins se ejecuta el pipeline definido en el archivo Jenkinsfile. Este revisa el repositorio, construye los contenedores y prueba la comunicación entre la aplicación y PostgreSQL. El trabajo de Jenkins está configurado para revisar cambios en la rama que tiene asociada. Después de integrar el pull request en `main`, comprobamos que detecte el cambio integrado y complete el build.

### Cierre

> Finalmente, GitHub conserva las versiones etiquetadas `v0.1.0`, `v0.2.0` y `v0.3.0`. Con esta demostración mostramos el cambio, su prueba y la ejecución de Jenkins, GitHub Actions y CircleCI. Muchas gracias.

## Consejos de grabación

- Deja abiertas las pestañas del pull request, GitHub Actions, CircleCI y Jenkins. Graba el navegador completo en una sola toma, mueve el cursor despacio y deja una pausa corta cada vez que cambies de pestaña.
- Si las ejecuciones aún están en curso, espera a que terminen antes de narrar que fueron exitosas. No uses una ejecución antigua como si correspondiera al commit nuevo.
- Jenkins puede demorar hasta el siguiente sondeo programado. Mantén la grabación o inicia la demostración cuando el job esté listo para detectar el cambio.
- Graba el audio aparte leyendo este texto con ritmo natural y pausas entre secciones. Luego envía el video de pantalla y el audio por separado para sincronizarlos.

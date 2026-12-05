# Guion de sustentación

**Duración objetivo:** 4 min 45 s (máximo permitido: 5 min)
**Proyecto:** API de tareas con Flask, PostgreSQL y Docker
**Participan en el video:** Catalina (fragmento ya grabado) y Jose (narración y demostración)

## Secuencia de grabación y edición

| Tiempo | Video y acción | Audio / texto |
|---|---|---|
| 0:00–0:12 | Jose muestra la portada del repositorio y el nombre del proyecto. | **Jose:** “Presentamos el proyecto Tareas, una API desarrollada con Flask y PostgreSQL. En este video mostraremos su ejecución con Docker y cómo verificamos los cambios con Jenkins, GitHub Actions y CircleCI.” |
| 0:12–2:17 | Insertar el video de Catalina (duración original: 2:05). Conservar su audio. Recortar solo pausas o esperas largas, sin quitar la explicación ni el resultado de Jenkins. | **Catalina:** conservar la explicación original. El fragmento muestra el repositorio, el Jenkinsfile, la vista del pipeline y la consola del build. |
| 2:17–3:02 | Jose muestra el historial de GitHub Actions. Abrir el fallo controlado, mostrar su corrección y luego el build exitoso más reciente. Mantener visible el resultado de las pruebas. | **Jose:** “En el segmento anterior, Catalina mostró Jenkins. Para esta entrega, en este repositorio vemos las validaciones en la nube. GitHub Actions se ejecuta automáticamente con un push o un pull request. Aquí se ve una prueba que falló y su corrección; el resultado exitoso confirma que las pruebas y la construcción terminaron bien.” |
| 3:02–3:37 | Jose abre CircleCI, selecciona el pipeline exitoso y muestra el job `build-and-test` y su estado. | **Jose:** “CircleCI realiza una validación equivalente desde otro servicio en la nube. En este pipeline se construyen y prueban los contenedores de la aplicación y PostgreSQL. Aquí se observa el resultado y el tiempo registrado por el servicio.” |
| 3:37–4:15 | Mostrar el diagrama del flujo del informe y después la tabla comparativa. Señalar Jenkins local y los dos servicios en la nube. | **Jose:** “La integración continua consiste en ejecutar automáticamente comprobaciones sobre los cambios del código. Jenkins permite ejecutar el pipeline en un equipo propio; GitHub Actions y CircleCI lo hacen en sus plataformas en la nube. En nuestras mediciones, Jenkins tardó 35 segundos, GitHub Actions 38 y CircleCI 31. Son ejecuciones de entornos distintos, así que los tiempos sirven como referencia del proyecto.” |
| 4:15–4:45 | Mostrar `CHANGELOG.md` con las versiones etiquetadas y cerrar con el repositorio. | **Jose:** “El historial de versiones resume los cambios de las tres entregas. La recomendación para este proyecto es usar GitHub Actions como servicio principal por su integración con GitHub y mantener CircleCI como segunda validación. Con esto cerramos la sustentación.” |

## Preparación de la grabación muda

1. Grabar las pantallas de Jose sin narración: historial de Actions, fallo y corrección, último build exitoso, pipeline exitoso de CircleCI, diagrama, comparación y `CHANGELOG.md`.
2. Mover el cursor despacio, dejar cada resultado legible y evitar mostrar credenciales o archivos `.env`.
3. Grabar la voz leyendo los textos de la tabla a ritmo natural. Dejar una pausa breve entre segmentos para facilitar los cortes.
4. Montar primero el fragmento de Catalina y luego las pantallas mudas de Jose con su narración encima. Ajustar las pausas para que el total no supere cinco minutos.
5. Revisar el video completo, el volumen de ambas voces y la legibilidad de los estados antes de compartir el enlace.

## Nota de evaluación

La rúbrica pide que aparezca cada integrante explicando su parte. Este montaje incluye a Catalina y Jose; Raúl no participa en el video, por lo que ese requisito quedará parcialmente cubierto aunque su responsabilidad figure en el informe.

# Guion de sustentación

**Duración objetivo:** 4 min 42 s (máximo permitido: 5 min)
**Proyecto:** API de tareas con Flask, PostgreSQL y Docker
**Participan en el video:** Catalina (fragmento ya grabado) y Jose (narración y demostración)

## Secuencia de grabación y edición

| Tiempo | Video y acción | Audio / texto |
|---|---|---|
| 0:00–0:12 | Jose muestra la portada del repositorio y el nombre del proyecto. | **Jose:** “Presentamos el proyecto Tareas, una API desarrollada con Flask y PostgreSQL. En este video mostraremos su ejecución con Docker y cómo verificamos los cambios con Jenkins, GitHub Actions y CircleCI.” |
| 0:12–2:17 | Insertar el video de Catalina (duración original: 2:05). Conservar su audio. Recortar solo pausas o esperas largas, sin quitar la explicación ni el resultado de Jenkins. | **Catalina:** conservar la explicación original. El fragmento muestra el repositorio, el Jenkinsfile, la vista del pipeline y la consola del build. |
| 2:17–2:47 | Jose muestra el resumen del run #5 fallido y la anotación del job. | **Jose:** “En Actions, el run #5 falló por una aserción modificada de forma intencional para comprobar que el pipeline detectara errores. No fue una falla espontánea.” |
| 2:47–3:07 | Jose abre el run #6 y muestra el estado exitoso y el commit correctivo `f62a07c`. | **Jose:** “En el commit `f62a07c` se restauró la expectativa válida. El run siguiente pasó y completó las pruebas en 44 segundos.” |
| 3:07–3:37 | Jose muestra el run #15 del commit `2aec60b`, con el job `build-and-test` aprobado. | **Jose:** “Esta es una ejecución reciente de GitHub Actions. El push inició el workflow y el job terminó correctamente en 45 segundos. Aquí se ve el resultado de la construcción y las pruebas.” |
| 3:37–4:17 | Jose abre el pipeline #6 de CircleCI y recorre las etapas verdes: pruebas, imágenes, servicios y POST/GET. | **Jose:** “CircleCI ejecuta la misma validación general en otro servicio en la nube. Este pipeline exitoso tardó 31 segundos. En las mediciones disponibles, Jenkins local tardó 35 segundos y GitHub Actions 38. Como corrieron en entornos distintos, esos tiempos son referencias del proyecto, no una comparación controlada.” |
| 4:17–4:27 | Mostrar el diagrama con sus tres carriles. | **Jose:** “El diagrama resume los disparadores: Jenkins consulta el repositorio cada dos minutos, Actions se ejecuta en push y pull request, y CircleCI en los pushes.” |
| 4:27–4:42 | Mostrar `CHANGELOG.md` y cerrar en las versiones `0.1.0`, `0.2.0` y `0.3.0`. | **Jose:** “El historial relaciona las tres entregas con sus versiones. Recomendamos Actions como servicio principal por su integración con GitHub y CircleCI como segunda validación. Gracias.” |

## Preparación de la grabación muda

1. Grabar las pantallas de Jose sin narración: run fallido y corrección, último build exitoso, pipeline de CircleCI, diagrama y `CHANGELOG.md`.
2. Mover el cursor despacio, dejar cada resultado legible y evitar mostrar credenciales o archivos `.env`.
3. Grabar la voz leyendo los textos de la tabla a ritmo natural. Dejar una pausa breve entre segmentos para facilitar los cortes.
4. Montar primero el fragmento de Catalina y luego las pantallas mudas de Jose con su narración encima. Ajustar las pausas para que el total no supere cinco minutos.
5. Revisar el video completo, el volumen de ambas voces y la legibilidad de los estados antes de compartir el enlace.

## Nota de evaluación

La rúbrica pide que aparezca cada integrante explicando su parte. Este montaje incluye a Catalina y Jose; Raúl no participa en el video, por lo que ese requisito quedará parcialmente cubierto aunque su responsabilidad figure en el informe.

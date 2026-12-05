# Guion de sustentación

**Duración objetivo:** 4 min 42 s (máximo permitido: 5 min)
**Proyecto:** API de tareas con Flask, PostgreSQL y Docker
**En el video:** Catalina presenta la parte de Jenkins de su grabación original; José Fernando presenta el proyecto, GitHub Actions y CircleCI. Raúl no participa en el video.

## Secuencia final: qué mostrar y qué decir

Edita los segmentos en este orden. En los tramos de José, usa la grabación de pantalla sin audio y pon encima la voz leyendo el texto indicado. Conserva el audio original de Catalina. Las frases están escritas para decirse literalmente; no hace falta leer las instrucciones entre corchetes.

| Tiempo | Qué mostrar y hacer | Qué decir |
|---|---|---|
| **0:00–0:12** | Abre la página principal del repositorio y deja visible el nombre del proyecto. Empieza hablando con la pantalla ya quieta. | **José:** “Buenas tardes, profesor y compañeros. Soy José Fernando Gómez y voy a presentar la integración continua de nuestro proyecto de tareas.” |
| **0:12–2:17** | Inserta el video original de Catalina. Mantén el orden de su explicación y su audio. Deben verse el repositorio, el `Jenkinsfile`, el pipeline y el resultado en la consola de Jenkins. Recorta solo pausas largas si hace falta. | **Catalina:** conserva su explicación original sobre Jenkins. |
| **2:17–2:32** | Al terminar Catalina, vuelve a la pantalla del repositorio y luego abre la pestaña de GitHub Actions. | **José:** “Catalina nos mostró cómo Jenkins toma el código y ejecuta el pipeline definido en el Jenkinsfile. Ahora voy a mostrar las validaciones que configuramos en dos servicios de integración continua en la nube.” |
| **2:32–3:02** | En GitHub Actions, abre el run fallido **#5**. Deja visible el error y la anotación que explica que la aserción se cambió intencionalmente para comprobar que las pruebas detectaran un fallo. | **José:** “Primero, este es un build fallido que provocamos al cambiar intencionalmente una aserción. La prueba detectó el resultado incorrecto y Actions marcó la ejecución como fallida. Esto nos permitió comprobar que el flujo sí señala errores.” |
| **3:02–3:20** | Abre el run **#6** y muestra el commit correctivo `f62a07c` y el estado exitoso. | **José:** “Corregimos la aserción en este commit. En la siguiente ejecución, las pruebas pasaron y el flujo terminó correctamente en 44 segundos.” |
| **3:20–3:47** | Muestra el run exitoso **#15**, el job `build-and-test` y su resultado. | **José:** “En este otro push, GitHub Actions ejecutó de nuevo la construcción y las pruebas. El job terminó correctamente en 45 segundos. Así queda el historial de ejecuciones y también se verifica el resultado de cada cambio.” |
| **3:47–4:15** | Cambia a CircleCI. Abre el pipeline exitoso **#6** de la rama `main` y recorre sus pasos aprobados, sin desplazarte demasiado rápido. | **José:** “También configuramos CircleCI para repetir la validación en un segundo servicio en la nube. Aquí se ven sus pasos completados y un tiempo de 31 segundos. En las mediciones registradas, Jenkins local tardó 35 segundos y Actions 38. Como cada servicio corrió en un entorno diferente, estos tiempos sirven como referencia, no como una comparación controlada.” |
| **4:15–4:29** | Muestra el diagrama completo del flujo: cambio en GitHub y los tres carriles de ejecución. | **José:** “Este diagrama resume el proceso: Jenkins consulta los cambios del repositorio; GitHub Actions se activa con push o pull request, y CircleCI valida los pushes. Cada herramienta construye y prueba el proyecto desde su propio flujo.” |
| **4:29–4:42** | Abre `CHANGELOG.md`, muestra las versiones `0.1.0`, `0.2.0` y `0.3.0`, y termina con la página del repositorio. | **José:** “El changelog resume los cambios de las tres entregas. Para este proyecto recomendamos GitHub Actions como servicio principal por su integración directa con el repositorio, y CircleCI como segunda validación. Muchas gracias.” |

## Orden de edición

1. Coloca primero tu presentación breve del repositorio.
2. Añade completa la explicación de Catalina sobre Jenkins, conservando su voz.
3. Continúa con tu grabación muda: run fallido, corrección, build exitoso de Actions, pipeline de CircleCI, diagrama y `CHANGELOG.md`.
4. Graba tu voz leyendo las frases de la tabla y alinéala con cada pantalla. Deja pequeñas pausas entre bloques para que se entiendan los cambios de herramienta.
5. Revisa el montaje completo y confirma que no pase de cinco minutos, que se escuche bien la explicación original de Catalina y tu narración, y que los estados de éxito y error se lean en pantalla.

## Nota sobre la participación

El video incluye la explicación de Catalina y la sustentación de José. Raúl no aparece ni explica una parte, así que el requisito de que cada integrante participe en el video queda pendiente para él.

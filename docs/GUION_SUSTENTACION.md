# Guion de sustentación, máximo 5 minutos

**Estado:** preparado para grabar cuando CircleCI muestre un run exitoso. Las partes asignadas son una propuesta basada en los cambios visibles en Git; confírmenlas entre ustedes antes de grabar.

| Tiempo | Quién habla | Qué mostrar y decir |
|---|---|---|
| 0:00–0:20 | Catalina | Presentar el proyecto: API de tareas con Flask y PostgreSQL, ejecutada en dos contenedores. Mostrar el repositorio y la rama `main`. |
| 0:20–1:15 | Catalina | Mostrar `docker-compose.yml`, los dos Dockerfiles y `Jenkinsfile`. Explicar que Jenkins construye las imágenes, espera a que los servicios estén saludables, hace la prueba POST/GET y limpia los contenedores. |
| 1:15–2:15 | Jose | Mostrar GitHub Actions y abrir una ejecución exitosa. Explicar el disparo por push/pull request, las pruebas unitarias, la construcción de imágenes y la prueba de integración. Mostrar el ejemplo controlado de fallo y su corrección. |
| 2:15–3:15 | Jose | Mostrar la configuración de CircleCI (`.circleci/config.yml`), el pipeline y el trigger **All pushes**. Solo afirmar que ejecuta correctamente cuando haya un run exitoso visible; si sigue la incidencia, explicar el estado observado y no presentar un resultado inexistente. |
| 3:15–4:05 | Raúl | Comparar Jenkins, GitHub Actions y CircleCI usando los tiempos reales anotados en la tabla. Explicar brevemente costos/plan y la recomendación acordada por el equipo. |
| 4:05–4:45 | Cada integrante | Cada quien da una opinión breve basada en su experiencia y menciona su responsabilidad. Mostrar un commit propio para verificar la participación. |
| 4:45–5:00 | Catalina | Cerrar con la conclusión principal y mostrar `CHANGELOG.md` con las versiones `v0.1.0`, `v0.2.0` y `v0.3.0`. |

## Secuencia para la demostración en vivo

1. Abrir GitHub en `main` y elegir un cambio pequeño, seguro y ya validado.
2. Hacer el push; mostrar el commit y sus checks de GitHub Actions.
3. Abrir Jenkins y esperar a que finalice el build disparado por `Poll SCM`.
4. Abrir CircleCI y esperar su build; mostrar cada etapa y resultado. Si la incidencia de CircleCI continúa, no repetir el trabajo durante el incidente: grabar la sustentación cuando haya una ejecución verificable.
5. Cerrar mostrando el commit, los resultados y el historial de versiones.

## Reglas de grabación

- Grabar pantalla completa o ventana del navegador, con el repositorio y los checks legibles.
- Usar enlaces reales a los runs. No mostrar tokens, contraseñas, archivos `.env` ni datos personales.
- Mantener el video en cinco minutos o menos y dar a cada integrante una intervención visible y audible.
- Subirlo como YouTube no listado u OneDrive con permiso para el docente; pegar el enlace final en el documento de entrega.

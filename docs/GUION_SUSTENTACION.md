# Guion de sustentación

**Duración máxima:** 5 minutos
**Proyecto:** API de tareas con Flask, PostgreSQL y Docker

## Antes de grabar

Conectar el job de Jenkins al repositorio remoto y verificar que un push active Jenkins, GitHub Actions y CircleCI. Elegir un cambio pequeño ya validado. Tener abiertas las ejecuciones del mismo commit en las tres plataformas y `CHANGELOG.md`. No grabar hasta que Jenkins muestre el build iniciado por el push.

## Secuencia y texto

| Tiempo | Presenta | Qué mostrar y decir |
|---|---|---|
| 0:00–0:20 | Jose | **Mostrar el repositorio.** “Presentamos el proyecto Tareas, una API construida con Flask y PostgreSQL. En esta sustentación mostraremos cómo Docker y los tres servicios de integración continua construyen y verifican la aplicación.” |
| 0:20–0:55 | Catalina | **Mostrar Compose y los Dockerfiles.** “La aplicación y la base de datos funcionan en contenedores separados. Compose configura la comunicación entre servicios, espera los controles de salud y conserva los datos de PostgreSQL en un volumen.” |
| 0:55–1:40 | Catalina | **Mostrar el cambio enviado y Jenkins.** “Este cambio se envió al repositorio. Jenkins lo detectó, construyó las imágenes de Flask y PostgreSQL y ejecutó la prueba de integración. La prueba crea una tarea con POST y confirma que puede recuperarse con GET.” |
| 1:40–2:25 | Jose | **Mostrar el check de GitHub Actions para el mismo commit.** “GitHub Actions se ejecuta en push y pull request. Primero ejecuta las pruebas unitarias; luego construye las imágenes, espera a que los servicios estén saludables y prueba la comunicación entre Flask y PostgreSQL. También comprobamos el manejo de un fallo de prueba y su corrección.” |
| 2:25–3:05 | Raúl | **Mostrar el pipeline de CircleCI para el mismo commit.** “CircleCI ejecuta las mismas pruebas y la construcción de las dos imágenes. El pipeline también verifica la comunicación entre la aplicación y PostgreSQL. Aquí se ve el resultado y la duración del job.” |
| 3:05–3:45 | Jose | **Mostrar la tabla comparativa.** “En las ejecuciones medidas, GitHub Actions tardó 38 segundos, CircleCI 31 y Jenkins local 35. Recomendamos GitHub Actions como servicio principal por su integración directa con GitHub y CircleCI como segundo servicio en la nube. Jenkins permite validar el pipeline localmente.” |
| 3:45–4:30 | Catalina, Jose y Raúl | **Cada integrante muestra un commit propio y da su opinión personal en una frase.** Catalina: `[añadir opinión personal]`. Jose: “En mi experiencia, GitHub Actions es la opción más práctica como CI principal por su integración directa con el repositorio. CircleCI fue 7 segundos más rápido en esta medición y complementa bien el flujo; Jenkins es útil para validar localmente.” Raúl: `[añadir opinión personal]`. |
| 4:30–4:55 | Catalina | **Mostrar `CHANGELOG.md` y cerrar.** “El changelog relaciona las versiones 0.1.0, 0.2.0 y 0.3.0 con los commits de las tres entregas. Con las pruebas automatizadas, el equipo puede detectar errores y validar los cambios antes de integrarlos.” |

## Grabación

- Mostrar el mismo commit en GitHub, Jenkins, GitHub Actions y CircleCI; mantener visibles las pruebas y su resultado.
- Asegurar que cada integrante aparezca y se escuche con claridad.
- Mantener la grabación por debajo de cinco minutos.
- No mostrar contraseñas, tokens ni archivos `.env`.
- Subir el video como YouTube no listado u OneDrive con acceso para el docente e insertar el enlace en la portada del informe.

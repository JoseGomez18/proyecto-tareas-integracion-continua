# Proyecto Tareas: integración continua

**Entrega final, Escenario 7**  
**Sustentación, Escenario 8**  
**Integración continua**  
**Equipo:** Catalina Severino Giraldo, Jose Gomez Escobar y Raúl Santiago Piza Téllez  
**Fecha límite:** 8 de diciembre de 2026

> Documento de trabajo con evidencia disponible al 4 de diciembre de 2026. Los pendientes del cierre están enumerados en la sección 10; no se atribuyen opiniones ni ejecuciones que no estén verificadas.

## 1. Repositorio y servicios

- Repositorio: https://github.com/JoseGomez18/proyecto-tareas-integracion-continua
- Jenkins: `http://localhost:8080` durante la demostración local.
- GitHub Actions: https://github.com/JoseGomez18/proyecto-tareas-integracion-continua/actions
- CircleCI: https://app.circleci.com/pipelines/circleci/9RtzwD5UvMBvw47etVAbhT/RFRzXAZrFULNaxwd4N6EzL
- Video: `[PENDIENTE: enlace accesible para el docente]`; el [guion de cinco minutos](GUION_SUSTENTACION.md) está preparado.

Este repositorio pertenece a Jose Gomez y conserva el historial completo de las entregas y del trabajo de integración continua. Los resultados históricos obtenidos en el repositorio original se identifican como tales más adelante.

## 2. Propósito y arquitectura

El proyecto implementa una API de tareas con Flask y PostgreSQL. Docker Compose ejecuta la aplicación y la base de datos en servicios separados dentro de la red `tareas-net`. La aplicación se conecta a la base de datos mediante el hostname interno `db`. PostgreSQL conserva sus datos en un volumen (Docker, s. f.).

La imagen de Flask se construye desde `app/Dockerfile`. La imagen del servicio PostgreSQL se construye desde `db/Dockerfile`, basado en `postgres:16.6-alpine`; `db/init.sql` crea el esquema inicial.

### Flujo de integración continua

```text
Cambio de código -> push o pull request en GitHub
                         |
          +--------------+--------------+
          |              |              |
       Jenkins       GitHub Actions    CircleCI
       local            nube             nube
          |              |              |
          +--------------+--------------+
                         |
 Checkout -> construir app y db -> iniciar servicios -> probar POST/GET
                         |
                  resultado y logs
```

Jenkins usa `Poll SCM` con `H/2 * * * *` y ejecuta `Jenkinsfile`. GitHub Actions usa `.github/workflows/ci.yml` en pushes y pull requests. CircleCI usa `.circleci/config.yml`; la GitHub App y el pipeline `build-and-test` ya están conectados, y el trigger **All pushes** aparece habilitado. Al 4 de diciembre de 2026, el historial seguía vacío. CircleCI reportó una incidencia activa: los trabajos enviados seguían ejecutándose, pero la consulta de pipelines, jobs, métricas y notificaciones tenía retrasos. A las 16:56 UTC indicó que monitoreaba la recuperación; la incidencia seguía abierta al revisar el estado. Se dejó de reintentar mientras CircleCI pide no repetir las cargas (CircleCI, 2026).

## 3. Ejecuciones y comparación

| Herramienta | Configuración | Ejecución medida | Tiempo | Costo o plan |
|---|---|---|---:|---|
| Jenkins | Pipeline local, `Jenkinsfile`, `Poll SCM` | Stage View histórica en Entrega 2, p. 33 | Promedio aproximado de 15 s según Stage View | Software bajo licencia MIT; costo de la máquina local no medido (Jenkins, s. f.) |
| GitHub Actions | `.github/workflows/ci.yml`, push y pull request | [Ejecución exitosa del commit `00aa2fe`](https://github.com/JoseGomez18/proyecto-tareas-integracion-continua/actions/runs/47387379535) | 38 s (job; 42 s en la lista) | GitHub Free; facturación de Actions observada: US$0.00 cobrado hasta ahora; el panel muestra US$0.07 bruto cubierto por uso incluido (GitHub, s. f.) |
| CircleCI | `.circleci/config.yml`, GitHub App, trigger habilitado para todos los pushes | Historial sin runs visibles; el plan registra 69 créditos y 3 minutos agregados de cómputo para este proyecto en el ciclo actual | No disponible: el historial no muestra una ejecución atribuible a este cambio; los 3 minutos son uso agregado del proyecto y no identifican un run. | Plan Free: 30,000 créditos/mes; facturación actual US$0.00 (CircleCI, s. f.) |

**Conclusión provisional:** GitHub Actions es la opción más conveniente para este proyecto por su integración directa con GitHub y porque ya hay una ejecución medida exitosa; la cuenta muestra US$0.00 facturados por Actions hasta la fecha observada. Jenkins aporta control local y la experiencia de pipeline como código, con costo de máquina/electricidad aún sin medir. CircleCI queda configurado como segundo servicio, pero no se puede comparar su duración ni afirmar el resultado de una ejecución porque su historial está afectado por una incidencia abierta. La recomendación final debe ratificarse con el equipo después de verificar CircleCI.

## 4. Build fallido y corrección

La Entrega 2 documenta una ejecución fallida de Jenkins por una indentación incorrecta en el código Python de la prueba. La corrección produjo un build exitoso posterior. En GitHub Actions se hizo una prueba controlada en una rama separada: se cambió deliberadamente la expectativa de una prueba para comprobar que el pipeline detectara el error, y luego se restauró el valor correcto. Presentarla como demostración controlada, no como un error espontáneo del equipo.

- Run fallido de GitHub Actions: [build fallido por la expectativa incorrecta](https://github.com/JoseGomez18/proyecto-tareas-integracion-continua/actions/runs/47383737290), 14 s.
- Cambio correctivo: commit `f62a07c`, que restableció la expectativa válida de la API.
- Run exitoso posterior: [prueba corregida](https://github.com/JoseGomez18/proyecto-tareas-integracion-continua/actions/runs/47383808075), 44 s.

## 5. Historial de versiones

El historial de cambios propuesto está en `CHANGELOG.md`. Las versiones candidatas apuntan a commits existentes:

- `v0.1.0`, Entrega 1, commit `016cdc0`.
- `v0.2.0`, Entrega 2, commit `5efc3c0`.
- `v0.3.0`, Entrega 3, commit `ebc2a25`.

Las etiquetas Git `v0.1.0`, `v0.2.0` y `v0.3.0` ya se crearon sobre esos commits y se publicaron en GitHub. Confirmar con el equipo que los hitos corresponden a sus entregas.

## 6. Problemas y soluciones

La evidencia y el análisis de seis casos están en `docs/PROBLEMAS_REALES.md`. Las capturas adjuntas se inventarían en `docs/evidencias/README.md`; proceden de las entregas previas y no se presentan como ejecuciones actuales. Los casos 1–4 y 6 describen dificultades observadas en el historial y los registros; el caso 5 corresponde a una observación de la retroalimentación del curso, no a una caída de ejecución. Antes de entregar, el equipo debe confirmar que reconoce cada experiencia e incorporar capturas propias de las consolas y commits.

El caso 6 registra la incidencia de CircleCI observada el 4 de diciembre de 2026. No concluir que el trigger falló hasta que CircleCI resuelva el retraso y se verifique de nuevo el historial.

## 7. Responsabilidades y opiniones

| Integrante | Responsabilidad en esta entrega | Evidencia en commits | Opinión sobre las herramientas |
|---|---|---|---|
| Catalina Severino Giraldo | Aplicación Flask/PostgreSQL, Docker Compose y pipeline Jenkins en las entregas previas | Commits de la Entrega 1–3, incluidos `91ba9ab`, `34484b9` y `ebc2a25` | `[PENDIENTE: opinión de Catalina]` |
| Jose Gomez Escobar | Integración de CircleCI y consolidación de la evidencia/documentación final | Commits `453f47f` y `e204ac6`–`81a04db`; el commit local `81a04db` aún no se ha publicado | `[PENDIENTE: opinión de Jose]` |
| Raúl Santiago Piza Téllez | `[PENDIENTE: confirmar su responsabilidad en esta entrega]` | No aparecen commits con su autoría en el historial del repositorio revisado | `[PENDIENTE: opinión de Raúl]` |

Las responsabilidades anteriores de Catalina y Jose se describen según el historial de commits; el equipo debe confirmar la división para esta entrega. No atribuir una opinión a un integrante sin que la haya expresado.

## 8. Conclusiones

En esta implementación, la misma ruta de construcción y pruebas se expresa en Jenkins, GitHub Actions y CircleCI. Ya hay evidencia de éxito en Jenkins (promedio histórico aproximado de 15 segundos en Stage View) y GitHub Actions (38 segundos de job; 42 segundos en la lista). CircleCI tiene la configuración y el trigger listos, pero su historial no ofrece una ejecución verificable durante la incidencia activa; por eso no se presenta una comparación completa de tiempos. Recomendamos mantener GitHub Actions como CI de nube principal y Jenkins para aprender y validar en la infraestructura local, y dejar CircleCI como servicio alternativo hasta medirlo una vez se normalice. Los tres integrantes deben ratificar esta conclusión y agregar su opinión individual.

## 9. Cierre pendiente antes de entregar

Estos elementos requieren acciones o datos del equipo que no se pueden completar a partir del repositorio:

1. Esperar a que CircleCI resuelva la incidencia, volver a revisar el historial y obtener un run exitoso atribuible a un commit reciente. Medir la duración y guardar una captura. Si la incidencia ya está resuelta y no aparece el pipeline, revisar trigger/configuración y hacer un único push de prueba.
2. Grabar la sustentación de máximo cinco minutos, con un cambio que dispare los tres sistemas, mostrar las pruebas y el resultado, y dar una intervención visible a cada integrante. Pegar el enlace accesible al docente en el documento.
3. Completar las opiniones de Catalina, Jose y Raúl sobre cada herramienta, y confirmar la responsabilidad real de Raúl. No inventar opiniones ni atribuir tareas sin validación.
4. Añadir capturas propias: Jenkins con el build, GitHub Actions con éxito y fallo/corrección, CircleCI con ejecución exitosa, etiquetas en GitHub y evidencia de los casos de solución de problemas.
5. Confirmar entre el equipo los seis problemas documentados y quién hizo cada aporte. Publicar los dos commits locales de documentación después de que CircleCI salga de la incidencia.
6. Revisar que el video y el documento final abran con los permisos del docente. La publicación de imágenes en Docker Hub/GHCR es una mejora para el nivel Excelente en el segundo servicio, pero no es requisito mínimo.

## 10. Referencias

- CircleCI. (s. f.). *CircleCI plans overview*. https://circleci.com/docs/guides/plans-pricing/plan-free/
- CircleCI. (s. f.). *Installing and using Docker Compose*. https://circleci.com/docs/guides/server/execute/docker-compose/
- CircleCI. (2026, 4 de diciembre). *Issues with loading pipeline data*. https://stspg.io/24z0y8jyls4w
- Docker, Inc. (s. f.). *Docker Compose overview*. https://docs.docker.com/compose/
- GitHub. (s. f.). *Billing and usage for GitHub Actions*. https://docs.github.com/en/actions/concepts/billing-and-usage
- GitHub. (s. f.). *GitHub Actions documentation*. https://docs.github.com/en/actions
- Jenkins. (s. f.). *MIT License*. https://www.jenkins.io/license/
- Jenkins. (s. f.). *Pipeline*. https://www.jenkins.io/doc/book/pipeline/

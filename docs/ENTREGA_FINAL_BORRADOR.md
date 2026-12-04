# Proyecto Tareas: integración continua

**Entrega final, Escenario 7**  
**Sustentación, Escenario 8**  
**Integración continua**  
**Equipo:** Catalina Severino Giraldo, Jose Gomez Escobar y Raúl Santiago Piza Téllez  
**Fecha límite:** 8 de diciembre de 2026

> Borrador de trabajo. Completar todos los campos marcados `[PENDIENTE]` con evidencia real antes de convertirlo en el documento final.

## 1. Repositorio y servicios

- Repositorio: https://github.com/JoseGomez18/proyecto-tareas-integracion-continua
- Jenkins: `http://localhost:8080` durante la demostración local.
- GitHub Actions: https://github.com/JoseGomez18/proyecto-tareas-integracion-continua/actions
- CircleCI: https://app.circleci.com/pipelines/circleci/9RtzwD5UvMBvw47etVAbhT/RFRzXAZrFULNaxwd4N6EzL
- Video: `[PENDIENTE: enlace accesible para el docente]`; el [guion de cinco minutos](GUION_SUSTENTACION.md) está preparado.

Este repositorio pertenece a Jose Gomez y conserva el historial completo de las entregas y del trabajo de integración continua. Los resultados históricos obtenidos en el repositorio original se identifican como tales más adelante.

## 2. Propósito y arquitectura

El proyecto implementa una API de tareas con Flask y PostgreSQL. Docker Compose ejecuta la aplicación y la base de datos en servicios separados dentro de la red `tareas-net`. La aplicación se conecta a la base de datos mediante el hostname interno `db`. PostgreSQL conserva sus datos en un volumen.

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

Jenkins usa `Poll SCM` con `H/2 * * * *` y ejecuta `Jenkinsfile`. GitHub Actions usa `.github/workflows/ci.yml` en pushes y pull requests. CircleCI usa `.circleci/config.yml`; la GitHub App y el pipeline `build-and-test` ya están conectados, y el trigger **All pushes** aparece habilitado. Al 4 de diciembre, el historial seguía vacío. Coincidió con una incidencia oficial de CircleCI que retrasaba la lectura de datos de pipelines; se dejó de reintentar hasta que se resuelva.

## 3. Ejecuciones y comparación

| Herramienta | Configuración | Ejecución medida | Tiempo | Costo o plan |
|---|---|---|---:|---|
| Jenkins | Pipeline local, `Jenkinsfile`, `Poll SCM` | Captura de Jenkins incluida en Entrega 3 | Promedio aproximado de 16 s según Stage View | `[PENDIENTE: recursos locales usados]` |
| GitHub Actions | `.github/workflows/ci.yml`, push y pull request | [Ejecución exitosa del commit `00aa2fe`](https://github.com/JoseGomez18/proyecto-tareas-integracion-continua/actions/runs/47387379535) | 38 s (job; 42 s en la lista) | `[PENDIENTE: plan aplicado]` |
| CircleCI | `.circleci/config.yml`, GitHub App, trigger habilitado para todos los pushes | `[PENDIENTE: el historial no muestra runs durante la incidencia]` | `[PENDIENTE]` | `[PENDIENTE: plan aplicado]` |

**Recomendación del equipo:** `[PENDIENTE: decidir después de medir los tres servicios]`.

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

El borrador con cinco casos respaldados por commits y entregas anteriores está en `docs/PROBLEMAS_REALES.md`. Para el documento final, agregar las capturas o enlaces de evidencia y confirmar que el equipo reconoce cada caso como una experiencia real.

El caso 6 registra la incidencia de CircleCI observada el 4 de diciembre de 2026. No concluir que el trigger falló hasta que CircleCI resuelva el retraso y se verifique de nuevo el historial.

## 7. Responsabilidades y opiniones

| Integrante | Responsabilidad en esta entrega | Evidencia en commits | Opinión sobre las herramientas |
|---|---|---|---|
| Catalina Severino Giraldo | `[PENDIENTE: confirmar con el equipo]` | `[PENDIENTE]` | `[PENDIENTE: texto aprobado por Catalina]` |
| Jose Gomez Escobar | `[PENDIENTE: confirmar con el equipo]` | `[PENDIENTE]` | `[PENDIENTE: texto aprobado por Jose]` |
| Raúl Santiago Piza Téllez | `[PENDIENTE: confirmar con el equipo]` | `[PENDIENTE]` | `[PENDIENTE: texto aprobado por Raúl]` |

No asignar responsabilidades ni opiniones sin confirmarlas con cada integrante.

## 8. Conclusiones

`[PENDIENTE: concluir con base en los tiempos, resultados y experiencias reales de los tres servicios.]`

## 9. Referencias

- Docker, Inc. (s. f.). *Docker Compose overview*. https://docs.docker.com/compose/
- GitHub. (s. f.). *GitHub Actions documentation*. https://docs.github.com/en/actions
- Jenkins. (s. f.). *Pipeline*. https://www.jenkins.io/doc/book/pipeline/
- CircleCI. (s. f.). *Installing and using Docker Compose*. https://circleci.com/docs/guides/server/execute/docker-compose/
- CircleCI. (2026, 4 de diciembre). *Issues with loading pipeline data*. https://stspg.io/24z0y8jyls4w

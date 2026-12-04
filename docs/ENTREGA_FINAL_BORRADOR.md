# Proyecto Tareas: integración continua

**Entrega final, Escenario 7**  
**Sustentación, Escenario 8**  
**Integración continua**  
**Equipo:** Catalina Severino Giraldo, Jose Gomez Escobar y Raúl Santiago Piza Téllez  
**Fecha límite:** 8 de diciembre de 2026

> Borrador de trabajo. Completar todos los campos marcados `[PENDIENTE]` con evidencia real antes de convertirlo en el documento final.

## 1. Repositorio y servicios

- Repositorio: https://github.com/catalinaseverino/proyecto-tareas
- Jenkins: `http://localhost:8080` durante la demostración local.
- GitHub Actions: https://github.com/catalinaseverino/proyecto-tareas/actions
- CircleCI: `[PENDIENTE: enlace del proyecto y del historial de ejecuciones]`
- Video: `[PENDIENTE: enlace accesible para el docente]`

Confirmar que el enlace canónico del repositorio sea el mismo en todo el informe. La Entrega 1 contiene un enlace con el usuario `cseverinog`; los trabajos siguientes usan `catalinaseverino`.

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

Jenkins usa `Poll SCM` con `H/2 * * * *` y ejecuta `Jenkinsfile`. GitHub Actions usa `.github/workflows/ci.yml`. CircleCI usa `.circleci/config.yml`; su ejecución en el servicio queda pendiente de conectar y verificar.

## 3. Ejecuciones y comparación

| Herramienta | Configuración | Ejecución medida | Tiempo | Costo o plan |
|---|---|---|---:|---|
| Jenkins | Pipeline local, `Jenkinsfile`, `Poll SCM` | `[PENDIENTE]` | `[PENDIENTE]` | `[PENDIENTE: recursos locales usados]` |
| GitHub Actions | `.github/workflows/ci.yml`, push y pull request | `[PENDIENTE: enlace a run comparable]` | `[PENDIENTE]` | `[PENDIENTE: plan aplicado]` |
| CircleCI | `.circleci/config.yml`, trigger conectado a GitHub | `[PENDIENTE: enlace a run comparable]` | `[PENDIENTE]` | `[PENDIENTE: plan aplicado]` |

**Recomendación del equipo:** `[PENDIENTE: decidir después de medir los tres servicios]`.

## 4. Build fallido y corrección

La Entrega 2 documenta una ejecución fallida de Jenkins por una indentación incorrecta en el código Python de la prueba. La corrección produjo un build exitoso posterior. Para el criterio del primer servicio de CI en la nube, agregar también los enlaces y capturas de una ejecución fallida y su corrección en GitHub Actions.

- Run fallido de GitHub Actions: `[PENDIENTE]`
- Cambio correctivo: `[PENDIENTE]`
- Run exitoso posterior: `[PENDIENTE]`

## 5. Historial de versiones

El historial de cambios propuesto está en `CHANGELOG.md`. Las versiones candidatas apuntan a commits existentes:

- `v0.1.0`, Entrega 1, commit `016cdc0`.
- `v0.2.0`, Entrega 2, commit `5efc3c0`.
- `v0.3.0`, Entrega 3, commit `ebc2a25`.

Las etiquetas Git `v0.1.0`, `v0.2.0` y `v0.3.0` ya se crearon sobre esos commits y se publicaron en GitHub. Confirmar con el equipo que los hitos corresponden a sus entregas.

## 6. Problemas y soluciones

El borrador con cinco casos respaldados por commits y entregas anteriores está en `docs/PROBLEMAS_REALES.md`. Para el documento final, agregar las capturas o enlaces de evidencia y confirmar que el equipo reconoce cada caso como una experiencia real.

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

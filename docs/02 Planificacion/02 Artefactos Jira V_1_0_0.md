[← Volver al README Principal](../../README.md)

# Artefactos Jira

| Campo | Detalle |
| --- | --- |
| Proyecto | EcoLogística Lima – Optimizador de Rutas Sostenibles |
| Integrantes | JOSUE GONZALES SILUPU · CUICAPUZA REMIGIO, NAYELY NILDA · LANDEON ARELLANO, ESAU JOSE |
| Fecha de configuración original | 25 de agosto de 2026 |
| Fecha de evidencia real | 2026-11-29 |
| Versión | 1.1.0 |

> Las cinco imágenes siguientes son **capturas auténticas** tomadas desde una sesión autenticada de Jira Cloud (proyecto `LD`, board `34`). Playwright capturó solo el área de la aplicación, sin escritorio ni navegador visible. Los datos saneados de la misma consulta están en [jira_snapshot.json](../04%20Cierre/recursos/jira_snapshot.json). No se modificaron estados, fechas ni estimaciones durante la revisión.

---

## 1. Evidencia 1: Roadmap del Proyecto

*Línea de tiempo del tablero `LD board 34` (vista Timeline).*

![Roadmap del proyecto Jira LD](recursos/jira/01_roadmap.png)

**Descripción de lo mostrado:** vista de línea de tiempo del tablero 34, correspondiente al proyecto “Los Developers” (`LD`). El extracto de la API confirma que solo la épica `LD-6` tiene vencimiento configurado (2026-11-26); las épicas `LD-3`, `LD-4`, `LD-5`, `LD-7` y `LD-8` no tienen fecha. No se interpreta esta línea de tiempo como fecha real de terminación de hitos.

---

## 2. Evidencia 2: Backlog Priorizado

*Backlog del tablero con la jerarquía de épicas, historias y tareas.*

![Backlog priorizado de Jira LD](recursos/jira/02_backlog.png)

**Descripción de lo mostrado:** se observan los 24 issues del proyecto (`LD-3` a `LD-26`): seis épicas «En curso» y 18 ítems «Listo» (`LD-9` a `LD-26`). Las 11 historias suman 53 Story Points cargados; los siete enablers (`LD-20` a `LD-26`) figuran con 0 SP en Jira aunque la planificación documental les asigna 42 SP. No hay evidencia de una sesión formal de priorización por valor/riesgo posterior a la configuración inicial.

---

## 3. Evidencia 3: Sprint Planning & Sprint Goal

*Detalle del sprint disponible en el backlog y su objetivo.*

![Planeación del Sprint 3 en Jira](recursos/jira/03_sprint_planning.png)

**Sprint Goal redactado en Jira:** “Completar pendientes del Sprint 2 y calidad integral”.

**Descripción de lo mostrado:** el tablero conserva `Sprint 3` como sprint futuro con **0 actividades** y campos de fecha de inicio/fin visibles. La API de Agile solo devuelve ese sprint para el board 34; no hay sprints cerrados ni activos consultables. Por lo tanto, esta imagen acredita la configuración del Sprint 3, no el planeamiento de los Sprints 1 y 2 documentados en los informes.

---

## 4. Evidencia 4: Tablero Scrum Activo

*Vista del tablero del proyecto al corte de cierre.*

![Tablero ágil de Jira LD](recursos/jira/04_tablero.png)

**Descripción de lo mostrado:** estado real del tablero al 2026-11-29. La API asocia 18 issues al estado «Listo» y seis épicas a «En curso». El changelog registra que las 18 transiciones a «Listo» ocurrieron el 2026-11-08 18:07:10 -05:00. No hay Story Points registrados en columnas intermedias, por lo que no se calcula WIP ni tiempo de ciclo a partir de esta vista.

---

## 5. Evidencia 5: Gestión de Versiones / Release

*Configuración del proyecto, ante la ausencia del módulo de Releases.*

![Configuración de versiones del proyecto LD](recursos/jira/05_configuracion_versiones.png)

**Descripción de lo mostrado:** el proyecto usa el flujo *next-gen* de Jira y no expone el módulo `Releases`: las rutas de releases/versions redirigen a configuración del proyecto. La consulta autenticada `/rest/api/3/project/LD/version` devuelve `total: 0`, es decir, **no existe la versión `v1.0.0-MVP` planificada**. Se documenta la ausencia real en lugar de simular una release. Esta imagen reemplaza la evidencia fotográfica solicitada con la limitación verificada de la configuración.

---

## 6. Límites de la evidencia

- Las imágenes son capturas reales de la interfaz, pero no incluyen las cinco evidencias originales completas: no hay release creada y solo hay un sprint futuro configurado.
- No hay adjuntos en los 24 issues; las capturas se guardaron en este repositorio con fecha de corte 2026-11-29.
- Los vencimientos son fechas configuradas, no fechas de finalización. La única transición real verificable es la del 2026-11-08.
- Para el cierre formal hacen falta actas de aceptación que vinculen cada historia con su evidencia de DoD.

## Historial de versiones

| Versión | Fecha | Cambio |
| --- | --- | --- |
| 1.0.0 | 2026-11-29 | Plantilla de configuración con placeholders para las cinco evidencias fotográficas. |
| 1.1.0 | 2026-11-29 | Se sustituyen los placeholders por cinco capturas auténticas de una sesión autenticada y se documenta la ausencia real del módulo de Releases. |

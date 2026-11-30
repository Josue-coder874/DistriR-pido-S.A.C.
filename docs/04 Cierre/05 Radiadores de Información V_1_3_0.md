[← Volver al README principal](../../README.md)

# Radiadores de Información

| Campo | Detalle |
|---|---|
| Proyecto | EcoLogística Lima – Optimizador de Rutas Sostenibles |
| Marco ágil utilizado | Scrum híbrido: 4 sprints documentados, tablero Jira LD y revisiones quincenales |
| Corte de evidencia | 2026-11-29 |
| Versión | 1.3.0 |

> **Tipo de evidencia.** Las figuras se generaron con datos **reales de la API autenticada de Jira Cloud** (proyecto LD, board 34) y con actas de retrospectiva. No son capturas de pantalla de la interfaz; las cinco capturas UI auténticas ya tomadas están en [Artefactos Jira](../02%20Planificacion/02%20Artefactos%20Jira%20V_1_0_0.md). En Jira no hay adjuntos, por lo que esa limitación se conserva en la lista final. El extracto saneado está en [jira_snapshot.json](recursos/jira_snapshot.json) y [jira_snapshot.csv](recursos/jira_snapshot.csv).

## 1. Burndown Chart — trabajo restante

![Burndown reconstruido](recursos/05_burndown.png)

**Análisis de velocidad y tasa de finalización:** la línea ideal parte de 95 SP y baja 23.75 SP por sprint. La línea real, construida con los estados de Jira, se mantiene en 95 SP al cierre de S1 y S2, baja a 42 SP en S3 y permanece en 42 SP en S4. La transición real a «Listo» del 2026-11-08 se asigna al corte S3 porque ocurre antes del seguimiento de Sprint 3 del 2026-11-10. La brecha final frente a la tasa ideal es de **42 SP**, equivalente a **1.77 sprints** de trabajo planificado no reconocido. No existe exportación diaria de columnas ni WIP intermedio con SP, por lo que no se afirma una velocidad diaria: solo se comparan cuatro cortes (Inicio, S1, S2, S3, S4).

## 2. Burnup Chart — trabajo completado y cambios de alcance

![Burnup reconstruido](recursos/06_burnup.png)

**Análisis de crecimiento de alcance vs trabajo aceptado:** el alcance planificado se mantiene en 95 SP (11 historias + 7 enablers) y no se registran solicitudes de cambio aprobadas que lo modifiquen. El trabajo aceptado, según Jira, llega a **53 SP al cierre (55.79%)**. La separación entre ambas líneas son 42 SP correspondientes a los enablers que Jira tiene con 0 SP y a las épicas abiertas. Para el EVM se acordó «Listo = Done», pero ese estado no sustituye las actas de aceptación ni el DoD completo.

## 3. Task Board / Tablero Kanban

![Estado real de Jira](recursos/07_kanban_estado.png)

| Evidencia | Dato real obtenido | Limitación |
|---|---|---|
| Consulta `project = LD` y board 34 | 24 issues: 18 «Listo» (53 SP) y 6 épicas «En curso» | El estado es real, pero no hay captura UI de la interfaz. |
| Changelog exportado | Las 18 transiciones «En curso → Listo» el 2026-11-08 18:07:10 -05:00, con resolución `Done` | No hay transiciones posteriores ni serie diaria de columnas. |
| Vencimientos configurados | 2026-10-09: LD-9–LD-14, LD-17–LD-19, LD-20/22/23/24/26; 2026-10-23: LD-21 y LD-25; 2026-11-13: LD-16; 2026-11-27: LD-15; 2026-11-26: LD-6 | Son fechas objetivo, no fechas de terminación. LD-3/4/5/7/8 no tienen vencimiento. |
| Estimación de Story Points | 53 SP cargados en LD-9–LD-19; 42 SP de enablers solo en la planificación documental | Las SP se cargaron el 2026-11-29, después de la transición a «Listo». |
| Adjuntos en Jira | Ninguno en los 24 issues | No hay capturas ni archivos de evidencia alojados en Jira. |

**Análisis de flujo y cuellos de botella:** el cuello de botella no es la codificación sino el registro y la aceptación: 42 SP permanecen sin valorizar, las seis épicas no fueron cerradas y el tablero no conserva SP en columnas intermedias. Por eso no se calculan WIP histórico, tiempo de ciclo ni throughput: Jira no dispone de esa serie temporal para este proyecto.

## 4. Mood Chart — estado de ánimo del equipo

![Clima derivado de retrospectivas](recursos/08_mood_retrospectivas.png)

| Integrante / rol | Sprint 1 | Sprint 2 | Sprint 3 | Sprint 4 |
|---|---|---|---|---|
| Josue Gonzales Silipu — liderazgo/Scrum Master | No medido individualmente | No medido individualmente | No medido individualmente | No medido individualmente |
| Nayely Cuicapuza Remigio — backend | No medido individualmente | No medido individualmente | No medido individualmente | No medido individualmente |
| Esau Landeon Arrellano — frontend | No medido individualmente | No medido individualmente | No medido individualmente | No medido individualmente |

**Interpretación del clima laboral:** no se recogieron respuestas anónimas por integrante, por lo que no se imputan estados de ánimo individuales. La figura muestra un **indicador agregado** derivado de las actas de retrospectiva: S1 = 2/5 (sin pruebas, impedimentos abiertos), S2 = 4/5 (11 SP y 156 pruebas, tres defectos corregidos), S3 = 3/5 (avances con pendientes técnicos) y S4 = 3/5 (despliegue logrado con E2E/SUS pendientes). Es una lectura cualitativa documental, no una encuesta.

## 5. Tableros de Retrospectiva

![Tablero de retrospectiva](recursos/09_tablero_retrospectiva.png)

| Qué funcionó | Qué mejorar | Acción verificable |
|---|---|---|
| Backend/frontend separados y suites locales automatizadas | Secretos y configuración de test/despliegue sin preparar | Configurar secretos E2E y guardar artefacto de Actions |
| Exportación autenticada de Jira permitió sustituir supuestos por estados y fechas reales | Registro tardío: SP cargados el 2026-11-29 y 42 SP de enablers aún ausentes | Cargar estimaciones desde refinamiento y cerrar épicas con acta |
| Métricas documentadas con límites y contexto | Medición de campo y aceptación de usuarios incompletas | Completar protocolo externo, sondeos y SUS real |
| Actualización de Playwright a 1.55.1 | Auditorías no conservadas en el repositorio | Adjuntar resultado de `npm audit` al cierre |

## Evidencia pendiente para completar

- Capturas UI de Roadmap, Backlog, Sprint Planning y Tablero ya disponibles en [Artefactos Jira](../02%20Planificacion/02%20Artefactos%20Jira%20V_1_0_0.md). Falta la evidencia de Releases porque el proyecto no tiene versiones creadas (`total: 0` en la API).
- Actas de aceptación formal que distingan «Listo» de DoD satisfecho y cierren los hitos H-01 a H-04.
- Cierre de las seis épicas y carga de las 42 SP de enablers en Jira desde refinamiento.
- Series diarias reales de columnas para calcular WIP, tiempo de ciclo y throughput.
- Capturas reales de los tableros de retrospectiva y datos anónimos del Mood Chart; si no se recogieron, mantener la declaración de no medición individual.
- Imágenes exportadas con periodo, fuente y responsable, en sustitución de las figuras generadas.

## Historial de versiones

| Versión | Fecha | Cambio |
|---|---|---|
| 1.0.0 | 2026-11-29 | Se inventarían las evidencias disponibles y faltantes de radiadores sin crear capturas o métricas ficticias. |
| 1.1.0 | 2026-11-29 | Se incorporan estados y vencimientos revisados en Jira LD y las 11 estimaciones de historias registradas desde la planificación. |
| 1.2.0 | 2026-11-29 | Se generan burndown, burnup, tablero Kanban, mood agregado y tablero de retrospectiva con series documentadas y se conserva la advertencia de que no son capturas reales. |
| 1.3.0 | 2026-11-29 | Los radiadores se recalculan con datos reales de la API: 53 SP aceptados, 42 SP pendientes, transición 2026-11-08, vencimientos correctos y cero adjuntos. Se elimina la afirmación de que el historial no estaba disponible. |

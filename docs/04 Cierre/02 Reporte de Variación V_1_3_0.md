[← Volver al README principal](../../README.md)

# Reporte de Variación

| Campo | Detalle |
|---|---|
| Proyecto | EcoLogística Lima – Optimizador de Rutas Sostenibles |
| Periodo reportado | Cierre documental; corte de evidencia: 2026-11-29 |
| Versión | 1.3.0 |

Este análisis compara la intención documentada con la evidencia disponible. Cuando falta una línea base aprobada o un valor real, se marca **N/D** y no se calcula una desviación ficticia. La versión incorpora el extracto autenticado de Jira Cloud (proyecto LD, board 34): el **EV es real** (53 SP «Listo»), mientras que BAC y AC continúan siendo [modelo proxy](recursos/README.md). Las cifras en US$ se presentan como desviación reconstruida, separada de la variación financiera real no disponible.

## 1. Variación de cronograma

| Aspecto | Detalle |
|---|---|
| Resultados planificados | Hitos H-01 a H-04 en semanas 3, 7, 11 y 14; proyecto planeado para 14 semanas y 95 SP. |
| Resultados reales | Sprint 1: 2026-09-14–2026-09-25. Sprint 2: 2026-09-28–2026-10-09. El informe de Sprint 3 tiene seguimiento al 2026-11-10 y el de Sprint 4 al 2026-11-17; no se registran fechas reales de inicio/cierre de esos sprints. La API de Jira confirma 18 issues en «Listo» (53 SP) con transición única el **2026-11-08 18:07:10 -05:00**, seis épicas «En curso» y 42 SP planificados aún sin valorizar. Los vencimientos no equivalen a cierres reales. |
| Variación obtenida | **Real: N/D** en días: no hay calendario aprobado que traduzca semanas a fechas ni actas de cierre de hitos. **Reconstruida con EV real de Jira:** SV acumulado de **−US$ 43,412.97** y SPI de **0.5579**; 53 de 95 SP aceptados (55.79%), con 42 SP pendientes (44.21%). En S3 el SPI fue 0.9763; la caída final ocurre porque el PV de S4 se reconoce sin nuevas transiciones en Jira. |
| Causa raíz | El registro de avance se concentró en un único evento del 2026-11-08 y no hubo transiciones posteriores. Las seis épicas permanecen abiertas y los siete enablers planificados con 42 SP tienen 0 SP cargados en Jira, además de que las estimaciones de las historias se cargaron el 2026-11-29, después del cambio de estado. La diferencia entre 7 sprints presupuestados y 4 ejecutados agrava la brecha, pero no explica por sí sola la ausencia de aceptación formal. |
| Respuesta planificada | Mantener el export `jira_snapshot.json` como evidencia de estado; cerrar las épicas con acta, cargar las 42 SP desde refinamiento y registrar fechas reales de aceptación por hito. Comparar ruta crítica solo tras reconstruir el calendario aprobado. |

## 2. Variación de costo

| Aspecto | Detalle |
|---|---|
| Resultados planificados | Acta: techo ROM S/ 500,000. Presupuesto de planificación: US$ 98,196 (≈ S/ 368,235 al tipo referencial S/ 3.75/USD), sin evidencia de aprobación formal como BAC. |
| Resultados reales | Costo real (AC), horas consumidas y gastos reales de Vercel/Supabase no documentados. |
| Variación obtenida | **Real: N/D**. No calcular CV, porcentaje de sobrecosto ni consumo de contingencia sin AC y línea base aprobada. La diferencia de S/ 131,765 (26.4%) entre techo ROM y estimación es comparación entre estimaciones, no variación real. **Reconstruida con EV real de Jira:** CV acumulado de **−US$ 43,412.97**, CPI **0.5579** y contingencia de US$ 10,521 absorbida en el modelo; EAC de **US$ 176,011.70** a **US$ 315,492.67** (escenario seleccionado: US$ 315,492.67). |
| Causa raíz | El presupuesto detallado se basa parcialmente en supuestos de AWS/RDS/PostGIS/Redis distintos de la arquitectura desplegada; no hay partes de horas ni comprobantes, y el detalle no tiene aprobación formal evidenciada. Bajo el proxy se consume el 100% del presupuesto estimado frente al 55.79% de trabajo aceptado según Jira. La sobreejecución es un indicador de alcance no valorizado, no un egreso comprobado. |
| Respuesta planificada | Confirmar qué estimación se aprobó; recopilar horas por rol y recibos/cargos reales de herramientas e infraestructura; actualizar el presupuesto con Vercel/Supabase; aprobar una línea base y documentar su versión y tipo de cambio. |

## 3. Variación de calidad

| Aspecto | Detalle |
|---|---|
| Resultados planificados | DoD del proyecto: cobertura mínima 80%, análisis estático, pruebas y aceptación; requisitos de seguridad OWASP y accesibilidad WCAG 2.1 AA; optimización objetivo de ≤45 s para 150 pedidos/15 vehículos. |
| Resultados reales | Al 2026-11-29: backend 172/172 pruebas aprobadas (sin cifra de cobertura en esa ejecución); frontend 89/89, líneas 97.50%; build aprobado. Playwright: 18 aprobadas, 9 omitidas y 0 fallidas, con tres repeticiones de los dos flujos públicos en Chromium/Firefox/WebKit. `@playwright/test` y `playwright` se actualizaron a 1.55.1; `npm audit` encontró 0 vulnerabilidades. Jira no contiene adjuntos, capturas ni evidencia de DoD; solo registra el cambio de estado. Medición formal del optimizador, aceptación autenticada, SUS y validaciones completas WCAG/OWASP no acreditadas aquí. |
| Variación obtenida | Frontend supera el umbral de cobertura documentado. Para el backend no se afirma cumplimiento actual del umbral. El flujo autenticado y pruebas de aceptación siguen sin resultado. El rendimiento de API medido el 2026-11-17 excedió el objetivo indicativo p95 <500 ms (datos preliminares, red local no caracterizada). |
| Causa raíz | Los E2E autenticados requieren secretos que no están presentes en el entorno local; faltan runner/red caracterizados, participantes para SUS y evidencia vinculada a cada criterio de aceptación. La alerta de Playwright se resolvió actualizando a la versión corregida 1.55.1. |
| Respuesta planificada | Configurar secretos de prueba en Actions, ejecutar tres veces cada flujo por navegador y conservar el reporte; repetir pruebas de rendimiento en condiciones documentadas y completar medición de seguridad, accesibilidad y SUS. Adjuntar a Jira la evidencia de aceptación que hoy no existe. |

## Resumen de decisiones

- No convertir el vencimiento de Jira ni fechas de publicación de informes en fechas reales de hitos; la transición del 2026-11-08 sí es una fecha real de cambio de estado, pero no de aceptación formal.
- No usar la estimación detallada como BAC hasta obtener aprobación; EV real de Jira y BAC/AC proxy se reportan por separado.
- Tratar resultados locales, reportes de CI, API de Jira, mediciones de producción y aceptación de usuarios como evidencias distintas.
- La alerta de dependencia de Playwright está resuelta en el árbol auditado; esto no reemplaza la revisión de seguridad del despliegue.
- Las variaciones monetarias se reportan solo como análisis cuantitativo reconstruido; no se presentan como resultados financieros reales.

## Historial de versiones

| Versión | Fecha | Cambio |
|---|---|---|
| 1.0.0 | 2026-11-29 | Se documentan variaciones y brechas con datos disponibles, marcando como N/D las comparaciones no sustentadas. |
| 1.1.0 | 2026-11-29 | Se incorpora el corte de Jira y se actualiza el estado de la alerta de Playwright tras la actualización y auditoría sin vulnerabilidades. |
| 1.2.0 | 2026-11-29 | Se agregan las variaciones reconstruidas de cronograma y costo, separadas explícitamente de la variación real no disponible. |
| 1.3.0 | 2026-11-29 | El EV pasa a ser real desde la API de Jira: 53 SP «Listo», transición 2026-11-08, 42 SP pendientes. Se recalculan SV, CV, SPI, CPI y los tres EAC. |

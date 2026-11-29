[← Volver al README principal](../../README.md)

# Reporte de Variación

| Campo | Detalle |
|---|---|
| Proyecto | EcoLogística Lima – Optimizador de Rutas Sostenibles |
| Periodo reportado | Cierre documental; corte de evidencia: 2026-11-29 |
| Versión | 1.1.0 |

Este análisis compara la intención documentada con la evidencia disponible. Cuando falta una línea base aprobada o un valor real, se marca **N/D** y no se calcula una desviación ficticia.

## 1. Variación de cronograma

| Aspecto | Detalle |
|---|---|
| Resultados planificados | Hitos H-01 a H-04 en semanas 3, 7, 11 y 14; proyecto planeado para 14 semanas. |
| Resultados reales | Sprint 1: 2026-09-14–2026-09-25. Sprint 2: 2026-09-28–2026-10-09. El informe de Sprint 3 tiene seguimiento al 2026-11-10 y el de Sprint 4 al 2026-11-17; no se registran fechas reales de inicio/cierre de esos sprints. La revisión de Jira del 2026-11-29 muestra 18 historias/enablers en «Listo» y seis épicas «En curso»; vencimientos no equivalen a cierres reales. |
| Variación obtenida | **N/D** en días o porcentaje: no hay calendario aprobado que traduzca semanas de la línea base a fechas ni fechas reales confirmadas para todos los hitos. |
| Causa raíz | El calendario de alto nivel está expresado en semanas y las revisiones posteriores documentan avances/pedidos técnicos, pero no consignan fechas reales de aceptación por hito. La complejidad de optimización y el calendario académico figuran como riesgos RSK-01/RSK-07, no como causa cuantificada. |
| Respuesta planificada | Obtener exportación/actas de Jira; registrar fechas reales de comienzo, fin, aceptación y cambios; comparar ruta crítica solo tras reconstruir el calendario. Mantener el cierre como pendiente hasta validar los criterios. |

## 2. Variación de costo

| Aspecto | Detalle |
|---|---|
| Resultados planificados | Acta: techo ROM S/ 500,000. Presupuesto de planificación: US$ 98,196 (≈ S/ 368,235 al tipo referencial S/ 3.75/USD), sin evidencia de aprobación formal como BAC. |
| Resultados reales | Costo real (AC), horas consumidas y gastos reales de Vercel/Supabase no documentados. |
| Variación obtenida | **N/D**. No calcular CV, porcentaje de sobrecosto ni consumo de contingencia sin AC y línea base aprobada. La diferencia de S/ 131,765 (26.4%) entre techo ROM y estimación es comparación entre estimaciones, no variación real. |
| Causa raíz | El presupuesto detallado se basa parcialmente en supuestos de AWS/RDS/PostGIS/Redis distintos de la arquitectura desplegada; no hay partes de horas ni comprobantes, y el detalle no tiene aprobación formal evidenciada. |
| Respuesta planificada | Confirmar qué estimación se aprobó; recopilar horas por rol y recibos/cargos reales de herramientas e infraestructura; actualizar el presupuesto con Vercel/Supabase; aprobar una línea base y documentar su versión y tipo de cambio. |

## 3. Variación de calidad

| Aspecto | Detalle |
|---|---|
| Resultados planificados | DoD del proyecto: cobertura mínima 80%, análisis estático, pruebas y aceptación; requisitos de seguridad OWASP y accesibilidad WCAG 2.1 AA; optimización objetivo de ≤45 s para 150 pedidos/15 vehículos. |
| Resultados reales | Al 2026-11-29: backend 172/172 pruebas aprobadas (sin cifra de cobertura en esa ejecución); frontend 89/89, líneas 97.50%; build aprobado. Playwright: 18 aprobadas, 9 omitidas y 0 fallidas, con tres repeticiones de los dos flujos públicos en Chromium/Firefox/WebKit. Las 9 omisiones corresponden al login válido por falta de secretos. `@playwright/test` y `playwright` se actualizaron a 1.55.1; `npm audit` en `src/frontend` encontró 0 vulnerabilidades. Medición formal del optimizador, aceptación autenticada, SUS y validaciones completas WCAG/OWASP no acreditadas aquí. |
| Variación obtenida | Frontend supera el umbral de cobertura documentado. Para el backend la ejecución más reciente no midió cobertura; no se afirma cumplimiento actual de ese umbral. El flujo autenticado y pruebas de aceptación siguen sin resultado. El rendimiento de API medido el 2026-11-17 excedió el objetivo indicativo p95 <500 ms (datos preliminares, red local no caracterizada). |
| Causa raíz | Los E2E autenticados requieren secretos que no están presentes en el entorno local; faltan runner/red caracterizados y datos de medición. La alerta de Playwright se resolvió actualizando a la versión corregida 1.55.1. |
| Respuesta planificada | Configurar secretos de prueba en Actions, ejecutar tres veces cada flujo por navegador y conservar el reporte; repetir pruebas de rendimiento en condiciones documentadas y completar medición de seguridad, accesibilidad y SUS. |

## Resumen de decisiones

- No convertir el vencimiento de Jira ni fechas de publicación de informes en fechas reales de hitos.
- No usar la estimación detallada como BAC hasta obtener aprobación.
- Tratar resultados locales, reportes de CI, mediciones de producción y aceptación de usuarios como evidencias distintas.
- La alerta de dependencia de Playwright está resuelta en el árbol auditado; esto no reemplaza la revisión de seguridad del despliegue.

## Historial de versiones

| Versión | Fecha | Cambio |
|---|---|---|
| 1.0.0 | 2026-11-29 | Se documentan variaciones y brechas con datos disponibles, marcando como N/D las comparaciones no sustentadas. |
| 1.1.0 | 2026-11-29 | Se incorpora el corte de Jira y se actualiza el estado de la alerta de Playwright tras la actualización y auditoría sin vulnerabilidades. |

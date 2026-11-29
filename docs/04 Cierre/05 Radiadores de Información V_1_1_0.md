[← Volver al README principal](../../README.md)

# Radiadores de Información

| Campo | Detalle |
|---|---|
| Proyecto | EcoLogística Lima – Optimizador de Rutas Sostenibles |
| Corte de evidencia | 2026-11-29 |
| Versión | 1.1.0 |

Este informe registra los radiadores previstos por la consigna. Se revisó Jira en modo lectura el 2026-11-29; no se exportaron series históricas ni se encontraron mediciones de ánimo, por lo que no se reconstruyen datos.

## 1. Burndown Chart — trabajo restante

**Evidencia:** no hay exportación diaria de trabajo restante ni puntos comprometidos por sprint disponibles en el repositorio. La cifra de Sprint 1 indica 21 SP comprometidos en un informe, pero no acredita una serie diaria ni se usa para inferir velocidad.

**Estado:** pendiente de captura/exportación histórica desde Jira, con fechas, trabajo restante y sprint identificados. No se genera gráfico a partir de una sola cifra.

## 2. Burnup Chart — trabajo completado y cambios de alcance

**Evidencia:** las revisiones documentan avance funcional parcial/completo por ítem; no hay serie temporal de alcance total frente a alcance terminado ni registro consolidado de cambios aprobados.

**Estado:** pendiente. Exportar alcance total y terminado por fecha y enlazar solicitudes de cambio aprobadas; no confundir “Listo” en Jira con criterios DoD/aceptación satisfechos.

## 3. Task Board / Kanban

| Evidencia | Dato disponible | Limitación |
|---|---|---|
| Lista de Jira, revisada 2026-11-29 | LD-9 a LD-26 aparecen «Listo»; 15 vencen el 2026-10-09 y LD-15, LD-21 y LD-25 vencen el 2026-10-23 | Los vencimientos no son fechas de finalización. No se consultó/exportó el historial de transiciones de las 18 actividades. |
| Estimación de backlog en Jira | Se registraron las estimaciones documentadas de US-001 a US-011 (LD-9 a LD-19), total 53 Story Points | Corresponden a estimaciones del plan, no a puntos completados; falta asociar historias a sprints y registrar en Jira las estimaciones de los enablers. |
| Épicas en Jira, revisadas 2026-11-29 | LD-3 a LD-8 aparecen «En curso» y no tienen fecha de vencimiento | No se encontró aceptación formal que respalde cerrarlas; LD-3 muestra 100% de tareas secundarias y su historial visible solo acredita creación. |
| Captura/exportación del tablero | No guardada en el repositorio | Adjuntar exportación/captura fechada desde Jira antes del cierre. |

**Análisis:** el estado actual de las actividades no permite reconstruir WIP histórico, tiempo de ciclo ni cuellos de botella. No se calcula throughput ni se cambia el estado de las épicas sin aceptación.

## 4. Mood Chart — estado de ánimo del equipo

No se encontraron respuestas anónimas por integrante e iteración. No se imputan estados de ánimo.

| Integrante/rol | Sprint 1 | Sprint 2 | Sprint 3 | Sprint 4 |
|---|---|---|---|---|
| Josue Gonzales Silipu — liderazgo/Scrum Master | N/D | N/D | N/D | N/D |
| Nayely Cuicapuza Remigio — backend | N/D | N/D | N/D | N/D |
| Esau Landeon Arrellano — frontend | N/D | N/D | N/D | N/D |

Para completar, recopilar respuestas voluntarias y anónimas usando una escala definida, explicar su anonimización y reportar agregados sin identificar personas.

## 5. Tableros de retrospectiva

**Evidencia textual:** las retrospectivas de Sprint 1, 2 y 4 están documentadas. La retrospectiva de Sprint 4 registra como prácticas positivas la separación de módulos, la automatización y la protección de secretos; como mejoras, la coordinación de dominios, el registro reproducible de métricas y completar E2E/SUS.

**Captura visual de mural/ tablero retrospectivo:** no localizada. Los documentos narrativos son evidencia de aprendizajes registrados, pero no sustituyen capturas reales de los tableros de retrospectiva solicitados.

| Qué funcionó | Qué mejorar | Acción verificable |
|---|---|---|
| Backend/frontend separados y suites locales automatizadas | Secretos/configuración de test y despliegue necesitan preparación | Configurar secretos de prueba y guardar artefacto E2E de Actions |
| Métricas documentadas con límites y contexto | Medición de campo y aceptación de usuarios incompletas | Completar protocolo externo, sondeos y SUS real |
| Secretos fuera del repositorio | Presupuesto y fechas no están conciliados | Recopilar costos reales y fechas de actas/Jira |

## Evidencia pendiente para completar

- Exportaciones/capturas auténticas de Burndown, Burnup y tablero Jira, con fecha y sprint.
- Historial de transiciones de LD-3 a LD-26 para acreditar fechas de inicio/terminación; los vencimientos configurados no sustituyen ese dato.
- Capturas reales de los tableros de retrospectiva.
- Datos anónimos del Mood Chart, si fueron recogidos; de lo contrario, declarar que no se realizó.
- Imágenes exportadas y análisis interpretativo con periodo, fuente y responsable.

## Historial de versiones

| Versión | Fecha | Cambio |
|---|---|---|
| 1.0.0 | 2026-11-29 | Se inventarían las evidencias disponibles y faltantes de radiadores sin crear capturas o métricas ficticias. |
| 1.1.0 | 2026-11-29 | Se incorporan estados y vencimientos revisados en Jira LD y las 11 estimaciones de historias registradas desde la planificación. |

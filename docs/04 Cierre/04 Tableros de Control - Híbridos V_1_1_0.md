[← Volver al README principal](../../README.md)

# Tableros de Control Híbridos

| Campo | Detalle |
|---|---|
| Proyecto | EcoLogística Lima – Optimizador de Rutas Sostenibles |
| Frecuencia de actualización | Al cierre de cada sprint y en el corte de cierre; siguiente actualización al incorporar evidencia |
| Corte de datos | 2026-11-29 |
| Versión | 1.1.0 |

## 1. Selección de métricas (less is more)

Se priorizan medidas accionables para los interesados: avance de alcance, estado de hitos, calidad y pruebas, costo, rendimiento y satisfacción. Se evita presentar ratios EVM o tendencias sin datos de línea base. El tablero distingue el seguimiento **predictivo** (hitos/costo) del **adaptativo** (incrementos y calidad por sprint).

## 2. Semáforo RAG por componente

Los umbrales cuantitativos de semáforo no están aprobados en los artefactos revisados. El color representa únicamente suficiencia de evidencia y estado documentado; no reemplaza aceptación del Product Owner.

| Componente | Enfoque | Estado | Observación / criterio |
|---|---|---|---|
| Alcance funcional | Híbrido | 🟡 Ámbar | Núcleo implementado; requisitos completos y aceptación formal aún no acreditados. |
| Cronograma e hitos | Predictivo | ⚪ Sin dato | Hay semanas planificadas, pero no fechas reales verificadas para todos los hitos. |
| Costo / EVM | Predictivo | ⚪ Sin dato | BAC aprobado y AC no disponibles; no hay variación calculable. |
| Calidad automatizada local | Adaptativo | 🟢 Verde (alcance local) | Backend 172/172; frontend 89/89 y 97.50% cobertura de líneas; build aprobado al 2026-11-29. No equivale a aceptación o CI de producción. |
| E2E autenticado | Adaptativo | 🟡 Ámbar | 18 ejecuciones públicas aprobadas; 9 autenticadas omitidas por falta de secretos. |
| Rendimiento / disponibilidad | Predictivo | 🟡 Ámbar | Datos preliminares del 2026-11-17; protocolo externo y 60 sondeos incompletos. |
| Auditoría de dependencias frontend | Transversal | 🟢 Verde (auditoría local) | Playwright se actualizó a 1.55.1; `npm audit` en `src/frontend` encontró 0 vulnerabilidades. No sustituye una revisión de seguridad del despliegue. |
| Satisfacción de interesados | Adaptativo | ⚪ Sin dato | No hay cinco respuestas SUS reales documentadas. |

## 3. Gráficos de desempeño predictivo y ágil

### 3.1 Tendencias de variación y valor ganado

No hay series temporales comparables de PV, EV y AC. El diagrama de estado es intencionalmente cualitativo:

```mermaid
flowchart LR
  PV["PV: N/D"] --> EVM["Serie EVM no calculable"]
  EV["EV: N/D"] --> EVM
  AC["AC: N/D"] --> EVM
  EVM --> TODO["Obtener línea base aprobada, avance valorizado y costos por periodo"]
```

### 3.2 Flujo acumulado / áreas apiladas

No se dispone de historial diario de tareas por columna ni de límites WIP. No se dibuja un área acumulada simulada. Para construirla, exportar Jira con fecha, estado, sprint y clave de ítem y conservar el CSV fuente junto al gráfico.

### 3.3 Relación costo-cronograma (SPI vs. CPI con tamaño CSI)

SPI, CPI y CSI no están calculados: no se dispone de PV/EV/AC ni de un índice de satisfacción medido. No hay punto de datos que pueda graficarse sin inventar valores. Una vez disponibles, graficar SPI en X, CPI en Y y tamaño de burbuja según CSI definido y aprobado, documentando la escala.

### 3.4 Barras / medidores

La cobertura de líneas frontend (97.50%) es cuantificable en el corte local. No se incluye gauge de costo ni cronograma porque sus denominadores/líneas base no están confirmados.

```mermaid
xychart-beta
  title "Cobertura de líneas frontend (validación local 2026-11-29)"
  x-axis ["Cobertura"]
  y-axis "Porcentaje" 0 --> 100
  bar [97.5]
```

### 3.5 Interpretación ejecutiva

Las verificaciones automatizadas locales muestran una base de calidad sólida; los principales bloqueos de cierre son la aceptación autenticada, los datos financieros/calendario y las evidencias de usuarios/operación. La alerta reportada para Playwright quedó remediada en la versión auditada; siguen pendientes las revisiones externas del despliegue.

## 4. Fuentes y actualización

Fuentes: informes de revisión/retrospectiva de Sprint 4, análisis Playwright, reporte de presupuesto y registro de riesgos. Actualizar solo cuando haya artefacto verificable, indicando fecha, entorno, commit y responsable. No reutilizar resultados de 2026-11-17 como mediciones del corte actual.

## Historial de versiones

| Versión | Fecha | Cambio |
|---|---|---|
| 1.0.0 | 2026-11-29 | Tablero inicial con estados respaldados y métricas no disponibles identificadas sin estimaciones ficticias. |
| 1.1.0 | 2026-11-29 | Se actualiza el semáforo de dependencias con la versión corregida de Playwright y la auditoría local sin vulnerabilidades. |

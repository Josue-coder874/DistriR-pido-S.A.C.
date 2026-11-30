[← Volver al README principal](../../README.md)

# Tableros de Control Híbridos

| Campo | Detalle |
|---|---|
| Proyecto | EcoLogística Lima – Optimizador de Rutas Sostenibles |
| Frecuencia de actualización | Al cierre de cada sprint y en el corte de cierre; siguiente actualización al incorporar evidencia real de costos |
| Corte de datos | 2026-11-29 |
| Versión | 1.3.0 |

## 1. Justificación de métricas (principio *less is more*)

| Interesado | Necesidad | KPI seleccionado | Frecuencia |
|---|---|---|---|
| Dirección / sponsor | Avance frente a la línea base | SPI, CPI, EV/BAC | Cada sprint |
| Docente / revisor | Cierre de hitos y evidencia | Hitos aceptados, RAG por componente | Cada entrega |
| Equipo | Flujo y calidad del incremento | SP aceptados, cobertura, pruebas, E2E | Diario en tablero; corte por sprint |
| Usuarios / operación | Confianza en el producto | SUS y disponibilidad (pendientes de medir) | Al cierre |

Se descartan métricas que no pueden sostenerse con datos: tendencias EVM reales de costos, series diarias de columnas y tiempo de ciclo. El **EV sí es real** porque se calculó desde la API autenticada de Jira (53 SP «Listo» de 95 SP); BAC y AC siguen siendo un [modelo proxy](recursos/README.md) y están señalados como tales en cada figura. El extracto saneado se publicó en [jira_snapshot.json](recursos/jira_snapshot.json).

## 2. Tabla Semáforo (RAG) por componente

**Umbrales adoptados para este corte:** 🟢 ≥ 0.95 del objetivo o evidencia completa; 🟡 0.85–0.94 o evidencia parcial; 🔴 < 0.85 o evidencia ausente. Los umbrales son propuestos por el equipo porque no había umbrales aprobados en artefactos previos.

| Componente / Entregable | Enfoque | Estado | Observación / umbral |
|---|---|---|---|
| Alcance funcional | Híbrido | 🟡 Ámbar | 53 de 95 SP aceptados en Jira (55.79%); núcleo implementado, seis épicas abiertas y 42 SP sin valorizar. |
| Cronograma e hitos (SPI 0.5579) | Predictivo | 🔴 Rojo | Por debajo de 0.85; transición real de issues el 2026-11-08, pero sin fechas de cierre de hitos H-01 a H-04. |
| Costo / EVM (CPI 0.5579) | Predictivo | 🔴 Rojo | Por debajo de 0.85; EV real de Jira, AC proxy y BAC sin aprobación formal. |
| Calidad automatizada local | Adaptativo | 🟢 Verde | Backend 172/172; frontend 89/89 y 97.50% de líneas; build aprobado. |
| E2E autenticado | Adaptativo | 🟡 Ámbar | 18 aprobados / 27 planeados (66.7%); 9 omitidos por falta de secretos. |
| Rendimiento / disponibilidad | Predictivo | 🔴 Rojo | p95 local de 907–958 ms frente al objetivo de 500 ms; 0 de 60 sondeos. |
| Auditoría de dependencias | Transversal | 🟢 Verde | Playwright 1.55.1; `npm audit` con 0 vulnerabilidades en el árbol auditado. |
| Satisfacción de interesados (SUS) | Adaptativo | 🔴 Rojo | 0 de 5 respuestas reales; no se asigna puntuación. |
| Video del proyecto | Transversal | 🔴 Rojo | Guion listo; MP4 pendiente de grabación. |

## 3. Gráficos de desempeño predictivo y ágil

### 3.1 Tendencias de variación y valor ganado

![Gráfico EVM](recursos/01_evm_tendencias.png)

**Interpretación:** el EV se mantiene por debajo de PV y AC en el cierre. EV = US$ 54,783.03 frente a PV y AC proxy de US$ 98,196; la brecha de US$ 43,412.97 equivale a 42 SP sin valorizar. La transición real de Jira ocurre antes del seguimiento de Sprint 3, por eso el EV se reconoce en S3: el SPI acumulado pasa de 0.9763 en S3 a 0.5579 en S4 cuando la línea base reconoce el PV final sin nuevas transiciones.

### 3.2 Flujo acumulado / áreas apiladas

![Flujo acumulado](recursos/02_flujo_acumulado.png)

**Interpretación:** el trabajo aceptado pasa de 0 SP en S1–S2 a 53 SP en S3 y se mantiene en S4. La porción pendiente queda en 42 SP desde S3. Jira no registra SP en columnas intermedias, por lo que la franja «En progreso / QA» es 0: no se inventa WIP histórico. El cuello de botella es la aceptación/registro y el cierre de épicas, no la implementación de nuevas transiciones.

### 3.3 Relación costo-cronograma (SPI vs CPI con tamaño CSI)

![Gráfico de burbujas](recursos/03_burbuja_spi_cpi.png)

**Interpretación:** ningún punto alcanza la línea objetivo (1.0, 1.0). El punto final (0.5579, 0.5579) con CSI 0.3112 resume un desempeño simultáneamente retrasado y sobreejecutado bajo el proxy. En S3, en cambio, el punto es (0.9763, 0.7439) con CSI 0.7262: el trabajo aceptado casi alcanzaba el PV previsto hasta ese corte. El tamaño de la burbuja representa CSI = SPI × CPI, no satisfacción medida.

### 3.4 Medidores y gráficos de barras

![Medidores y barras](recursos/04_medidores_barras.png)

**Interpretación:** la ejecución técnica local es sólida (100% de pruebas aprobadas y 97.50% de cobertura) y Jira acredita 53/95 SP aceptados (55.8%). En contraste, SUS, disponibilidad y video están en cero, lo que explica que el cierre formal siga pendiente.

### 3.5 Interpretación ejecutiva

El tablero híbrido muestra una brecha entre la capacidad técnica demostrada, el avance efectivamente registrado en Jira y la valoración económica. Las acciones prioritarias son: cerrar las seis épicas, cargar las 42 SP de enablers, obtener AC y BAC reales, configurar secretos E2E, recoger SUS y grabar el video. Los colores rojo en cronograma, costo, rendimiento y satisfacción son coherentes con SV/CV negativo y con la evidencia ausente.

## 4. Fuentes y actualización

Fuentes: API REST v3 de Jira Cloud (proyecto LD, board 34, consulta `project = LD ORDER BY key ASC`, changelog de 24 issues), [jira_snapshot.json](recursos/jira_snapshot.json), [jira_snapshot.csv](recursos/jira_snapshot.csv), [capturas reales de la interfaz](../02%20Planificacion/02%20Artefactos%20Jira%20V_1_0_0.md), informes de revisión/retrospectiva de Sprint 4, análisis Playwright, presupuesto y registro de riesgos. Actualizar solo cuando haya artefacto verificable, indicando fecha, entorno, commit y responsable. No reutilizar resultados de 2026-11-17 como mediciones del corte actual.

## Historial de versiones

| Versión | Fecha | Cambio |
|---|---|---|
| 1.0.0 | 2026-11-29 | Tablero inicial con estados respaldados y métricas no disponibles identificadas sin estimaciones ficticias. |
| 1.1.0 | 2026-11-29 | Se actualiza el semáforo de dependencias con la versión corregida de Playwright y la auditoría local sin vulnerabilidades. |
| 1.2.0 | 2026-11-29 | Se incorporan umbrales RAG, KPI por interesado y cuatro gráficos PNG con interpretación ejecutiva basada en el modelo proxy. |
| 1.3.0 | 2026-11-29 | El EV pasa a ser real desde Jira (53/95 SP): se recalculan SPI/CPI/CSI, se corrige el pendiente a 42 SP y se enlaza el extracto saneado. |

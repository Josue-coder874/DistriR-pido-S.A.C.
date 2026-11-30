[← Volver al README principal](../../../README.md)

# Recursos gráficos, evidencia Jira y modelo de reconstrucción

| Campo | Detalle |
|---|---|
| Proyecto | EcoLogística Lima – Optimizador de Rutas Sostenibles |
| Fuente de datos | Jira Cloud REST API v3, proyecto **LD** (“Los Developers”), board **34**, cuenta `60845014@continental.edu.pe` |
| Corte de evidencia | **2026-11-29** (consulta ejecutada en sesión autenticada) |
| Versión | 1.1.0 |

## 1. Evidencia real obtenida de Jira

Se consultaron `project`, `board`, `sprints`, `search/jql` y el `changelog` de los 24 issues del proyecto. El extracto saneado —sin correos ni `accountId`— está en:

- [jira_snapshot.json](jira_snapshot.json)
- [jira_snapshot.csv](jira_snapshot.csv)
- [Cinco capturas reales de la interfaz](../../02%20Planificacion/02%20Artefactos%20Jira%20V_1_0_0.md), guardadas en `docs/02 Planificacion/recursos/jira/`.

| Dato real | Valor |
|---|---|
| Issues totales | 24 (LD-3 a LD-26) |
| Estado «Listo» | **18 issues / 53 SP** |
| Estado «En curso» | 6 épicas (LD-3 a LD-8), **0 SP cargados** |
| Tareas/enablers «Listo» sin SP | 7 (LD-20 a LD-26), **0 SP cargados en Jira** |
| Transición a «Listo» | Las 18 issues pasaron de «En curso» a «Listo» el **2026-11-08 18:07:10 -05:00**, con resolución `Done` |
| Carga de estimaciones SP | Registro de changelog del **2026-11-29 15:17 -05:00** (curación documental reciente) |
| Vencimientos actuales | LD-9 a LD-14, LD-17 a LD-19 y LD-20/22/23/24/26: 2026-10-09; LD-15: 2026-11-27; LD-16: 2026-11-13; LD-21 y LD-25: 2026-10-23; LD-6: 2026-11-26 |
| Adjuntos en Jira | **Ninguno**. No hay capturas de tablero ni evidencia fotográfica alojada en los issues. |

> **Consecuencia metodológica:** el vencimiento no es fecha de terminación. La única fecha real de terminación disponible en Jira es la transición masiva del 2026-11-08. Por eso los burndown/burnup por sprint reconstruidos antes deben leerse como **series documentales**, no como histórico diario de Jira.

## 2. Modelo proxy para EVM

La consigna exige PV, EV, AC, SPI, CPI y EAC. Jira no contiene costos ni una línea base aprobada, por lo que se conserva un **modelo proxy trazable**:

| Parámetro | Valor | Origen / supuesto |
|---|---:|---|
| BAC proxy | 98,196.00 US$ | Estimación de planificación (`docs/02 Planificacion/04 Presupuesto del proyecto V_1_1_0.md`). Sin aprobación formal evidenciada. |
| Alcance planificado | 95 SP | 11 historias (53 SP) + 7 enablers (42 SP) en `docs/02 Planificacion/01 Transformando a ágil V_1_0_0.md`. |
| Tasa de valorización | 1,033.642105 US$/SP | BAC / 95 SP. |
| EV real (desde Jira) | **53 SP = 54,783.03 US$** | 18 issues «Listo» × tasa. Criterio acordado: «Listo» = Done. |
| PV acumulado | 14,028 · 28,056 · 56,112 · 98,196 | BAC × (sprints planificados acumulados / 7). |
| AC proxy acumulado | 24,549 · 49,098 · 73,647 · 98,196 | Consumo uniforme supuesto en los 4 sprints ejecutados. **No es gasto real.** |
| SP pendientes | 42 SP | Enablers documentales con 0 SP en Jira + épicas abiertas. |

### Serie reconstruida por corte

| Corte | PV | EV (Jira) | AC proxy | SV | CV | SPI | CPI | EV/BAC |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| S1 | 14,028.00 | 0.00 | 24,549.00 | −14,028.00 | −24,549.00 | 0.0000 | 0.0000 | 0.00% |
| S2 | 28,056.00 | 0.00 | 49,098.00 | −28,056.00 | −49,098.00 | 0.0000 | 0.0000 | 0.00% |
| S3 | 56,112.00 | 54,783.03 | 73,647.00 | −1,328.97 | −18,863.97 | 0.9763 | 0.7439 | 55.79% |
| S4 / cierre | 98,196.00 | 54,783.03 | 98,196.00 | −43,412.97 | −43,412.97 | 0.5579 | 0.5579 | 55.79% |

El EV se asigna al corte S3 porque la transición real ocurrió el 2026-11-08, antes del seguimiento de Sprint 3 del 2026-11-10. No hay transiciones posteriores en Jira.

## 3. Figuras

| Archivo | Contenido |
|---|---|
| [01_evm_tendencias.png](01_evm_tendencias.png) | PV, EV y AC acumulados con EV real de Jira. |
| [02_flujo_acumulado.png](02_flujo_acumulado.png) | SP aceptados, en progreso y pendientes. |
| [03_burbuja_spi_cpi.png](03_burbuja_spi_cpi.png) | SPI vs CPI; tamaño = CSI. |
| [04_medidores_barras.png](04_medidores_barras.png) | Pruebas, cobertura, SP aceptados en Jira, E2E, SUS y disponibilidad. |
| [05_burndown.png](05_burndown.png) | Trabajo restante reconstruido. |
| [06_burnup.png](06_burnup.png) | Alcance vs trabajo aceptado desde Jira. |
| [07_kanban_estado.png](07_kanban_estado.png) | Estado real de Jira al corte (18 «Listo», 6 «En curso»). |
| [08_mood_retrospectivas.png](08_mood_retrospectivas.png) | Indicador agregado de retrospectivas; no es encuesta. |
| [09_tablero_retrospectiva.png](09_tablero_retrospectiva.png) | Tablero de retrospectiva reconstruido de actas. |

## 4. Límites que permanecen

- No hay BAC aprobado ni AC real: los importes en US$ siguen siendo proxy.
- No hay capturas UI ni adjuntos en Jira: las figuras son visualizaciones de datos reales de la API, no capturas de pantalla.
- Las 42 SP de enablers no están cargadas como SP en Jira, por lo que el alcance de 95 SP solo puede reconstruirse desde la planificación.
- No hay series diarias ni transiciones por sprint: el burndown se construye con cuatro cortes documentales.

## Historial de versiones

| Versión | Fecha | Cambio |
|---|---|---|
| 1.0.0 | 2026-11-29 | Modelo proxy inicial y figuras a partir de artefactos documentales. |
| 1.1.0 | 2026-11-29 | Se incorpora el extracto real de Jira: 53 SP «Listo», transición 2026-11-08, vencimientos actuales, ausencia de adjuntos y serie EVM recalculada. |

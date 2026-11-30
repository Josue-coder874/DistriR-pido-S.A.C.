[← Volver al README principal](../../README.md)

# Reporte de Análisis de Valor Ganado (EVM)

| Campo | Detalle |
|---|---|
| Proyecto | EcoLogística Lima – Optimizador de Rutas Sostenibles |
| Fecha de corte documental | 2026-11-29 |
| BAC (proxy reconstruido) | **US$ 98,196.00** |
| EV real desde Jira | **US$ 54,783.03** (53 SP «Listo» de 95 SP planificados) |
| Estado general | 🔴 En desviación: SPI y CPI acumulados de 0.5579 bajo el modelo proxy |
| Versión | 1.3.0 |

> **Alcance de las cifras.** El EV se obtuvo de la API real de Jira Cloud (proyecto LD, board 34): 18 issues «Listo» con 53 Story Points. La transición a «Listo» ocurrió el **2026-11-08 18:07:10 -05:00** y las estimaciones SP se cargaron el **2026-11-29 15:17 -05:00**. Jira no contiene costos ni línea base aprobada, por lo que BAC y AC siguen siendo un [modelo proxy documentado](recursos/README.md). El extracto saneado está en [jira_snapshot.json](recursos/jira_snapshot.json).

## 1. Métricas de desempeño EVM

| Métrica / Indicador | Periodo actual (S4) | Acumulado al corte (S1–S4) | Acumulado periodo anterior (S1–S3) |
|---|---:|---:|---:|
| Valor Planificado (PV) | 42,084.00 | 98,196.00 | 56,112.00 |
| Valor Ganado (EV, desde Jira) | 0.00 | 54,783.03 | 54,783.03 |
| Costo Real (AC, proxy) | 24,549.00 | 98,196.00 | 73,647.00 |
| Variación del Cronograma (SV = EV − PV) | −42,084.00 | −43,412.97 | −1,328.97 |
| Variación del Costo (CV = EV − AC) | −24,549.00 | −43,412.97 | −18,863.97 |
| Índice de Desempeño del Cronograma (SPI = EV / PV) | 0.0000 | 0.5579 | 0.9763 |
| Índice de Desempeño del Costo (CPI = EV / AC) | 0.0000 | 0.5579 | 0.7439 |
| Índice combinado (CSI = SPI × CPI) | 0.0000 | 0.3112 | 0.7262 |

![Tendencias de PV, EV y AC](recursos/01_evm_tendencias.png)

**Interpretación:** Jira registra una única transición masiva a «Listo» el 2026-11-08, por lo que todo el EV se reconoce en el corte S3. En S3 el SPI acumulado es 0.9763: el trabajo aceptado casi alcanza el PV previsto hasta ese corte. En S4 no hay nuevas transiciones, mientras la línea base reconoce el último 42.84% del PV planificado; por eso el SPI cae a 0.5579. El EV no cambia entre S3 y S4, lo que confirma que el cuello de botella al cierre es la aceptación/registro en Jira, no la ejecución de nuevas transiciones.

## 2. Porcentajes de avance acumulado (respecto al BAC)

| Indicador | Cálculo | Resultado |
|---|---|---:|
| Porcentaje planificado | PV / BAC × 100 = 98,196 / 98,196 × 100 | **100.00%** |
| Porcentaje ganado | EV / BAC × 100 = 54,783.03 / 98,196 × 100 | **55.79%** |
| Porcentaje gastado (proxy) | AC / BAC × 100 = 98,196 / 98,196 × 100 | **100.00%** |

La brecha planificado vs ganado es de **44.21 puntos porcentuales**, equivalente a 42 SP pendientes de aceptación. El porcentaje gastado no representa un egreso comprobado.

## 3. Análisis de desviaciones con causa raíz

- **Causa raíz de la variación del cronograma:** las 18 historias/enablers con SP fueron marcados «Listo» en un único evento el 2026-11-08, y no se registraron transiciones posteriores. Además, las 6 épicas siguen «En curso» y 7 tareas/enablers tienen 0 SP cargados en Jira, aunque la planificación documental les asigna 42 SP. El SV acumulado de −43,412.97 US$ equivale a esos 42 SP no valorizados.
- **Impacto en el cronograma:** el SPI cae de 0.9763 en S3 a 0.5579 en S4 porque el PV final se reconoce sin EV adicional. La ruta crítica no puede fijarse con exactitud: los vencimientos de Jira no son fechas de término y no existen fechas reales de cierre de hitos H-01 a H-04.
- **Causa raíz de la variación del costo:** no hay partes de horas, comprobantes ni BAC aprobado; los supuestos de AWS/RDS/PostGIS/Redis del presupuesto difieren del despliegue real en Vercel/Supabase. Bajo el proxy se consume el 100% del presupuesto estimado frente al 55.79% de trabajo aceptado.
- **Impacto en el presupuesto:** CV acumulado de −43,412.97 US$ y contingencia de US$ 10,521 absorbida en el modelo. No se afirma sobreejecución financiera real hasta obtener AC documentado.

## 4. Estimaciones a la conclusión (EAC)

Con `BAC = 98,196.00`, `EV = 54,783.03`, `AC = 98,196.00`, `CPI = 0.557895` y `SPI = 0.557895`:

1. **EAC = BAC / CPI** = 98,196.00 / 0.557895 = **US$ 176,011.70**
2. **EAC = BAC / (CPI × SPI)** = 98,196.00 / 0.311247 = **US$ 315,492.67**
3. **EAC = AC + [(BAC − EV) / (CPI × SPI)]** = 98,196.00 + 43,412.97 / 0.311247 = **US$ 237,676.97**

**EAC seleccionado: la fórmula 2 (US$ 315,492.67) como escenario de alerta**, con la fórmula 1 como límite inferior y la fórmula 3 como escenario intermedio. Se mantiene la fórmula 2 porque persisten desviaciones simultáneas de cronograma y costo. Ninguna de las tres es una previsión financiera válida sin AC real.

## 5. Evidencia y figuras de apoyo

- Extracto real de Jira: [jira_snapshot.json](recursos/jira_snapshot.json) · [jira_snapshot.csv](recursos/jira_snapshot.csv).
- No hay adjuntos ni capturas en los 24 issues consultados; las figuras se generaron desde la API, no desde capturas UI. Las capturas reales de la interfaz se guardaron fuera de Jira en [Artefactos Jira](../02%20Planificacion/02%20Artefactos%20Jira%20V_1_0_0.md).

![Flujo acumulado de SP](recursos/02_flujo_acumulado.png)

![Relación SPI vs CPI](recursos/03_burbuja_spi_cpi.png)

## 6. Datos necesarios para convertir el proxy en EVM real

1. Línea base de costos aprobada (moneda, versión, fecha y firmas).
2. Distribución del presupuesto por paquete de trabajo y periodo para PV real.
3. Criterio de aceptación formal más allá del estado «Listo» de Jira.
4. Horas, tarifas, licencias y servicios con comprobantes para AC real.
5. Cargar en Jira las 42 SP de enablers planificadas y cerrar las 6 épicas.

## Historial de versiones

| Versión | Fecha | Cambio |
|---|---|---|
| 1.0.0 | 2026-11-29 | Se registró la indisponibilidad de datos y se dejaron las métricas como N/D. |
| 1.1.0 | 2026-11-29 | Se reconstruyó el EVM con un proxy trazable: PV, EV, AC, SV, CV, SPI, CPI, porcentajes y tres EAC. |
| 1.2.0 | 2026-11-29 | Se homologó la nomenclatura de versión con el resto de documentos de cierre. |
| 1.3.0 | 2026-11-29 | El EV pasa a ser real desde Jira (53 SP, 54,783.03 US$): se recalculan SV, CV, SPI, CPI, porcentajes, EAC y figuras; se publica el extracto saneado. |

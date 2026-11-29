[← Volver al README Principal](../../README.md)

# Presupuesto del Proyecto

| Campo | Detalle |
| --- | --- |
| **Proyecto** | EcoLogística Lima – Optimizador de Rutas Sostenibles |
| **Integrantes** | JOSUE GONZALES SILUPU· CUICAPUZA REMIGIO, NAYELY NILDA · LANDEON ARELLANO, ESAU JOSE |
| **Fecha** | 25 de agosto de 2026 |
| **Versión** | 1.1.0 |

> **Nota de trazabilidad:** el Acta de Constitución ([versión 1.1.0](../01%20Inicio/02.%20Acta%20de%20constituci%C3%B3n%20V_1_1_0.md)) contiene la estimación ROM inicial y techo de referencia de S/ 500,000. Esta estimación detallada de planificación asciende a **US$ 98,196.00**. Al tipo de cambio referencial de **S/ 3.75 por USD**, equivale a **S/ 368,235.00**; el tipo de cambio se conserva únicamente para comparación y no representa un tipo aplicado a gastos reales. La diferencia frente al techo ROM es S/ 131,765.00 (26.4% por debajo). Esta cifra es una estimación de planificación, no el costo real ejecutado ni evidencia de aprobación formal de una línea base de costos.

---

## 1. Costo de Recursos Humanos (CAPEX)

*Cálculo estimado: Costo = Horas Asignadas × Tarifa Hora (USD). La estimación original asume 14 semanas (7 sprints de 2 semanas), mientras que el Acta describe 4 iteraciones y el repositorio contiene revisiones de los Sprints 1 a 4. Esta diferencia de granularidad no está conciliada; las horas y tarifas son supuestos de estimación, no un registro de esfuerzo realmente consumido.*

| Rol | Horas Asignadas | Tarifa/Hora (USD) | Costo Total (USD) |
| --- | --- | --- | --- |
| Project Manager | 280 | $ 30.00 | $ 8,400.00 |
| Software Architect | 280 | $ 40.00 | $ 11,200.00 |
| Senior Developer (x2) | 980 | $ 30.00 | $ 29,400.00 |
| Junior Developer (x2) | 980 | $ 18.00 | $ 17,640.00 |
| QA Engineer | 350 | $ 22.00 | $ 7,700.00 |
| UI/UX Designer | 210 | $ 25.00 | $ 5,250.00 |
| **Subtotal CAPEX (RRHH)** | **3,080** | — | **$ 79,590.00** |

## 2. Costo de Licenciamiento y Herramientas

| Herramienta | Detalle | Costo (USD) |
| --- | --- | --- |
| Atlassian Jira Software (Standard, hasta 10 usuarios) | ~3.5 meses de proyecto | $ 75.00 |
| GitHub Team (repositorio privado + Actions CI/CD) | 6 usuarios, ~3.5 meses | $ 210.00 |
| SonarCloud (análisis estático de código) | Plan de equipo, ~3.5 meses | $ 150.00 |
| Figma Professional (1 editor) | ~3.5 meses | $ 50.00 |
| **Subtotal Licenciamiento** | | **$ 485.00** |

## 3. Costo de Infraestructura Cloud y Servicios (OPEX)

Los importes siguientes son supuestos de la estimación de planificación original, no gastos comprobados. Incluyen AWS, RDS/PostGIS y Redis, que no corresponden a la arquitectura desplegada actualmente (Vercel y Supabase; sin uso de PostGIS ni Redis). No se dispone en el repositorio de facturas, consumos ni comprobantes de Vercel/Supabase para calcular el costo real; por tanto, no se debe usar esta tabla como costo ejecutado.

| Ítem | Detalle | Costo (USD) |
| --- | --- | --- |
| Instancias de cómputo (staging + producción) | AWS EC2 t3.medium x2, ~3.5 meses | $ 3,200.00 |
| Base de datos gestionada | Amazon RDS PostgreSQL + PostGIS | $ 2,400.00 |
| Caché gestionado | Amazon ElastiCache (Redis) | $ 900.00 |
| Almacenamiento y CDN | S3 + CloudFront | $ 600.00 |
| Dominio y certificados SSL | Registro anual + TLS gestionado | $ 150.00 |
| CI/CD adicional | Minutos adicionales de GitHub Actions | $ 350.00 |
| **Subtotal OPEX (Cloud)** | | **$ 7,600.00** |

## 4. Tabla Resumen Financiera

| Categoría | Costo Subtotal (USD) | Porcentaje del Total |
| --- | --- | --- |
| 1. Recursos Humanos (CAPEX) | $ 79,590.00 | 90.8% |
| 2. Licenciamiento de Software | $ 485.00 | 0.6% |
| 3. Infraestructura Cloud (OPEX) | $ 7,600.00 | 8.7% |
| **SUBTOTAL DE PROYECTO** | **$ 87,675.00** | **100.0%** |
| 4. Reserva de Contingencia (12%) | $ 10,521.00 | N/A |
| **PRESUPUESTO TOTAL ESTIMADO** | **$ 98,196.00** | **100.0%** |

---

## 5. Justificación de la Reserva de Contingencia

Se asigna una **reserva de contingencia del 12%** sobre el subtotal del proyecto, dentro del rango sugerido (10%-15%). Este porcentaje se sustenta directamente en el Registro de Riesgos (`03 Registro de riesgos V_1_0_0.md`), donde los riesgos RSK-01 (motor de optimización, severidad High) y RSK-07 (insuficiencia de cronograma, severidad Medium-Alta) representan las mayores amenazas de sobrecosto por retrabajo técnico y extensión de horas de desarrollo, justificando un margen superior al mínimo del rango sugerido.

## 6. Datos pendientes para el cierre financiero

- **Costo real (AC):** no documentado. Debe calcularse con horas efectivamente trabajadas, costos reales de servicios y comprobantes disponibles; no sustituirlo por la estimación de US$ 98,196.
- **Aprobación de la línea base:** no hay evidencia de aprobación formal de la estimación detallada en este repositorio. Hasta contar con esa evidencia, US$ 98,196 se mantiene como referencia de planificación para el análisis y no como presupuesto aprobado.
- **Tipo de cambio:** S/ 3.75 por USD se mantiene solo como referencia de conversión para comparar con el techo ROM expresado en soles.

## Historial de versiones

| Versión | Fecha | Cambio |
| --- | --- | --- |
| 1.0.0 | 2026-08-25 | Estimación de costos de planificación. |
| 1.1.0 | 2026-11-29 | Se diferencia la estimación de planificación del costo real, se aclaran los supuestos de infraestructura desactualizados y se corrige la conversión referencial a soles. |

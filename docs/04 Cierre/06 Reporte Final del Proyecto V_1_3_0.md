[← Volver al README principal](../../README.md)

# Reporte Final del Proyecto

| Campo | Detalle |
|---|---|
| Proyecto | EcoLogística Lima – Optimizador de Rutas Sostenibles para DistriRápido S.A.C. |
| Fecha de corte del informe | 2026-11-29 |
| Estado | Cierre documental en preparación; aceptación formal y cierre administrativo pendientes |
| Versión | 1.3.0 |

## 1. Descripción general

EcoLogística Lima es una plataforma web académica para apoyar la planificación de rutas de distribución, considerando distancia, tiempo, costo, emisiones y restricciones de entrega. La solución usa React/Vite, FastAPI, OR-Tools y SQLite local; producción está desplegada en Vercel con PostgreSQL administrado en Supabase. El mapa usa Leaflet/OpenStreetMap y presenta una línea esquemática, no un trazado vial ni tráfico en tiempo real.

El caso de negocio y objetivos iniciales se describen en el [Acta de Constitución V_1_1_0](../01%20Inicio/02.%20Acta%20de%20constituci%C3%B3n%20V_1_1_0.md). El proyecto se gestionó con enfoque híbrido: hitos y restricciones académicas predictivos, construcción incremental por sprints adaptativos. La revisión final incorpora datos reales de Jira Cloud (proyecto LD, board 34) publicados en [jira_snapshot.json](recursos/jira_snapshot.json).

## 2. Resumen de desempeño

### 2.1 Alcance predictivo y adaptativo

Se implementaron autenticación y roles, operaciones de flota, pedidos, optimización, dashboard y visualización en mapa. Jira acredita **18 issues en «Listo» con 53 SP** de 95 planificados (55.79%); la transición ocurrió el 2026-11-08 18:07:10 -05:00 y las SP se cargaron el 2026-11-29. Las seis épicas siguen «En curso» y los siete enablers planificados con 42 SP tienen 0 SP registrados. Las revisiones de sprint identifican limitaciones y pendientes: no hay tráfico vial integrado, pico y placa ni ETA por parada; las rutas son propuestas no persistidas ni asignadas a conductores. La aceptación formal de todos los criterios del Acta y el porcentaje total de RF satisfechos no están consolidados; por ello no se afirma que se alcanzó el objetivo del 70%.

### 2.2 Calidad

| Evidencia | Resultado documentado |
|---|---|
| Backend, local, 2026-11-29 | 172 pruebas aprobadas; esta ejecución no midió cobertura. |
| Frontend, local, 2026-11-29 | 89 pruebas aprobadas; cobertura de líneas 97.50%. |
| Build frontend | Aprobado con Vite 8.3.7. |
| Playwright local | 18 aprobadas, 9 omitidas, 0 fallidas; las omitidas son autenticadas y requieren secretos E2E. |
| Jira | 24 issues consultados por API; ningún adjunto ni captura. El estado «Listo» se usó como criterio de EV, no como acta de aceptación. |
| Seguridad | OWASP local parcialmente verificado; despliegue/TLS y controles externos bajo revisión. La alerta de Playwright se corrigió actualizando a 1.55.1; `npm audit` en `src/frontend` encontró 0 vulnerabilidades. |
| Accesibilidad | Hay correcciones semánticas y objetivos WCAG documentados; validación manual integral y evidencias por módulo pendientes. |

No hay requisitos eximidos formalmente aprobados en la evidencia revisada. Las limitaciones funcionales se conservan como brechas, no como exenciones aprobadas.

### 2.3 Cronograma

El Acta establece semanas objetivo 3, 7, 11 y 14. Los periodos de Sprint 1 y 2 están registrados como 2026-09-14–2026-09-25 y 2026-09-28–2026-10-09. Jira sí registra una fecha real de transición de los issues (2026-11-08), pero no contiene fechas verificables de cierre de los hitos H-01 a H-04; los vencimientos configurados no se usan como fechas de terminación. Tampoco hay serie diaria que permita calcular desviación exacta de ruta crítica.

### 2.4 Costo

El techo ROM inicial del Acta es S/ 500,000. La estimación de planificación asciende a US$ 98,196 (≈ S/ 368,235 a tipo de cambio referencial de 3.75), pero no está evidenciada como aprobada. El costo real final, horas ejecutadas, gastos de Vercel/Supabase y uso de contingencia son **no documentados**. Para cumplir el análisis exigido se aplica el [modelo proxy](recursos/README.md): BAC proxy US$ 98,196, **EV real desde Jira US$ 54,783.03**, AC proxy US$ 98,196, SPI/CPI 0.5579, CV/SV −US$ 43,412.97 y EAC de **US$ 176,011.70** a **US$ 315,492.67** (escenario seleccionado: US$ 315,492.67). Solo el EV es dato real; BAC y AC son reconstrucciones trazables, no resultados financieros reales.

## 3. Riesgos, incidentes e impedimentos críticos

| ID / tema | Impacto observado o estado | Respuesta / cierre |
|---|---|---|
| RSK-01: rendimiento del optimizador | Prueba formal de 150 pedidos/15 vehículos no acreditada en entorno de producción | Medir carga objetivo y documentar decisión de aceptación |
| RSK-04: datos personales | Seguridad local documentada; controles de TLS y cifrado en reposo requieren evidencia desplegada | Revisar configuración y controles del proveedor |
| RSK-05: adopción | No hay resultados SUS reales | Recolectar cinco o más respuestas anónimas |
| RSK-07: cronograma | Jira acredita la transición de issues, pero no hay fechas de cierre de hitos ni serie diaria; desviación calendario exacta no calculable | Reconstruir fechas con actas, sin usar vencimientos como terminación |
| Registro de Jira | SP cargados después de la transición y 42 SP de enablers sin registrar; seis épicas abiertas | Cargar estimaciones desde refinamiento y cerrar épicas con evidencia |
| Pruebas autenticadas | 9 ejecuciones E2E omitidas por falta de secretos de test | Configurar secretos protegidos y repetir |
| Dependencias frontend | Alerta alta de Playwright corregida mediante actualización a 1.55.1; auditoría local sin vulnerabilidades | Mantener auditoría de dependencias en el flujo de CI y revisar alertas futuras |

## 4. Evaluación del éxito y cierre

- **Éxito del producto:** existe una solución desplegada, con pruebas locales aprobadas y 53 SP registrados como «Listo» en Jira; la aceptación funcional completa y el cumplimiento cuantitativo de objetivos no están suficientemente acreditados.
- **Satisfacción de stakeholders:** no medida con SUS; no asignar puntuación.
- **Satisfacción del equipo:** no hay mood chart ni encuesta individual documentados; solo un indicador agregado derivado de retrospectivas.
- **Cierre administrativo:** pendiente de validar entregables, aprobaciones, costos reales y actas de aceptación. El [video del proyecto](../../docs/05%20Video%20proyecto/GUION_y_grabacion.md) tiene guion y protocolo listos, pero el MP4 aún debe grabarse.
- **Transición operativa:** despliegues de frontend/backend están documentados; no consta transferencia formal, manual operativo aprobado ni aceptación de un operador.

**Conclusión:** el proyecto cuenta con un incremento técnico funcional y con evidencia real de avance en Jira, pero este reporte no declara éxito final ni cierre administrativo. Se recomienda cerrar formalmente cuando se resuelvan las evidencias pendientes o se aprueben explícitamente las limitaciones y criterios no alcanzados.

## Referencias internas

- [Revisión del Sprint 4 V_1_0_4](../03%20Implementacion/Sprint%204/01%20Revisi%C3%B3n%20del%20Sprint%20V_1_0_4.md)
- [Análisis Playwright V_1_0_4](../03%20Implementacion/Sprint%204/03%20An%C3%A1lisis%20Playwright%20V_1_0_4.md)
- [Presupuesto del Proyecto V_1_1_0](../02%20Planificacion/04%20Presupuesto%20del%20proyecto%20V_1_1_0.md)
- [Registro de Riesgos V_1_0_0](../02%20Planificacion/03%20Registro%20de%20riesgos%20V_1_0_0.md)
- [Modelo proxy, figuras y extracto de Jira](recursos/README.md)

## Historial de versiones

| Versión | Fecha | Cambio |
|---|---|---|
| 1.0.0 | 2026-11-29 | Versión inicial de cierre, con logros, limitaciones y datos pendientes separados. |
| 1.1.0 | 2026-11-29 | Se incorpora el corte de Jira y se registra la remediación de la alerta alta de Playwright. |
| 1.2.0 | 2026-11-29 | Se documenta el resultado del modelo proxy de EVM, se enlazan las figuras de cierre y el guion del video. |
| 1.3.0 | 2026-11-29 | Se integra la API autenticada de Jira: 53 SP «Listo», transición 2026-11-08, 42 SP pendientes y cero adjuntos. Se recalculan EV, SV, CV, SPI, CPI y EAC; se aclara que solo el EV es real. |

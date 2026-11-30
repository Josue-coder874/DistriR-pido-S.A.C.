[← Volver al README principal](../../README.md)

# Reporte de Estado del Proyecto

| Campo | Detalle |
|---|---|
| Proyecto | EcoLogística Lima – Optimizador de Rutas Sostenibles |
| Periodo reportado | Cierre documental; corte de evidencia: 2026-11-29 |
| Responsable | Josue Gonzales Silipu |
| Versión | 1.3.0 |

## Resumen ejecutivo

El producto cuenta con frontend React/Vite y API FastAPI desplegados en Vercel, PostgreSQL en Supabase para producción y SQLite para desarrollo local. La evidencia local más reciente registra 172 pruebas backend aprobadas, 89 pruebas frontend aprobadas, 97.50% de cobertura de líneas frontend y build correcto. Playwright aprobó 18 ejecuciones de los flujos públicos en tres navegadores; nueve ejecuciones de login válido se omitieron porque el entorno no tenía credenciales E2E.

La revisión autenticada de Jira Cloud (proyecto **LD**, board **34**) confirma **18 issues en «Listo» con 53 Story Points** y seis épicas en «En curso». El changelog acredita que las 18 transiciones a «Listo» ocurrieron el **2026-11-08 18:07:10 -05:00**; las estimaciones SP se cargaron el **2026-11-29 15:17 -05:00** y no hay adjuntos en ninguno de los 24 issues. El extracto saneado está publicado en [jira_snapshot.json](recursos/jira_snapshot.json) y [jira_snapshot.csv](recursos/jira_snapshot.csv).

El cierre del proyecto **no está formalmente acreditado**. Quedan pendientes aceptación formal más allá del estado «Listo», cierre de las épicas, carga de las 42 SP de enablers planificadas, mediciones remotas, sondeos de disponibilidad, encuesta SUS, conciliación de costos y aprobación de la línea base presupuestaria. Para cumplir el análisis cuantitativo exigido se conserva un [modelo proxy de valor ganado](recursos/README.md) en el que BAC y AC son reconstrucciones trazables, **no costos reales**; el EV sí procede de Jira: US$ 54,783.03, con SPI y CPI acumulados de 0.5579.

## 1. Alcance

**Logros con evidencia:** autenticación y roles; gestión de flota; pedidos con validación de demanda y ventanas horarias; optimización con OR-Tools, capacidad de vehículos y pedidos no asignados; dashboard y mapa esquemático con OpenStreetMap; pruebas automatizadas y despliegue separado de frontend/backend. En Jira, LD-9 a LD-26 están «Listo» y suman 53 SP de las 95 SP planificadas (55.79%).

**Brechas conocidas:** el incremento de rutas no implementa pico y placa, tráfico vial real ni trazado por calles; la línea del mapa es esquemática. Las rutas calculadas no se persisten ni asignan conductores. Las seis épicas (LD-3 a LD-8) siguen abiertas y los siete enablers (LD-20 a LD-26) tienen 0 SP cargados en Jira aunque la planificación documental les asigna 42 SP. La aceptación formal de requisitos y del modo conductor no consta.

**Cambios al alcance:** no se encontró un registro consolidado de solicitudes de cambio aprobadas. La diferencia entre alcance inicial y alcance implementado se describe como brecha, no como cambio aprobado.

## 2. Cronograma

La línea base expresa hitos por semana académica. Solo hay periodos calendario documentados para Sprint 1 (2026-09-14 a 2026-09-25) y Sprint 2 (2026-09-28 a 2026-10-09). Las fechas de informes de Sprint 3 y Sprint 4 no prueban fechas de cierre. El único evento temporal verificable en Jira es la transición masiva a «Listo» del 2026-11-08.

| Hito | Planificado | Resultado acreditado al último seguimiento | Fecha real |
|---|---|---|---|
| H-01 Análisis y diseño | Semana 3 | No se encontró acta de aceptación del hito | No documentada |
| H-02 MVP núcleo | Semana 7 | Sprint 2 reportó US-001–US-003 funcionales; Jira registra LD-9 a LD-26 en «Listo» y seis épicas abiertas | Transición de issues: 2026-11-08; cierre del hito: no documentado |
| H-03 Mapa, dashboard e integración | Semana 11 | Mapa y dashboard presentes; tráfico externo y criterios completos pendientes | No confirmada |
| H-04 Optimización avanzada y cierre | Semana 14 | E2E autenticado, SUS, mediciones completas y cierre documental pendientes | No confirmada |

**Corte de Jira (2026-11-29):** de los 24 issues, 18 están «Listo» (53 SP) y seis épicas están «En curso» (0 SP cargados). Los vencimientos configurados son: 2026-10-09 para LD-9 a LD-14, LD-17 a LD-19 y LD-20/22/23/24/26; 2026-10-23 para LD-21 y LD-25; 2026-11-13 para LD-16; 2026-11-27 para LD-15; y 2026-11-26 para la épica LD-6. Las épicas LD-3, LD-4, LD-5, LD-7 y LD-8 no tienen vencimiento. El changelog exportado confirma la transición única «En curso → Listo» el 2026-11-08 18:07:10 -05:00 con resolución `Done`, y la carga de Story Point Estimate el 2026-11-29 15:17 -05:00. No hay adjuntos ni capturas alojadas en los issues.

**Causa/impacto:** los vencimientos son fechas configuradas, no fechas de terminación. La fecha real de transición a «Listo» no puede trasladarse a los hitos H-01 a H-04 sin actas de aceptación, por lo que no se cuantifica una desviación exacta de ruta crítica. Tampoco hay serie diaria de columnas: el tablero solo permite cuatro cortes reconstruidos (S1–S4).

## 3. Costos

- Techo ROM inicial del Acta: **S/ 500,000**.
- Estimación de planificación: **US$ 98,196** (≈ **S/ 368,235** al tipo referencial S/ 3.75/USD); no hay evidencia de aprobación formal como línea base.
- **Costo real ejecutado (AC): no documentado.** No se encontraron partes de horas ni comprobantes de servicios reales. Las partidas de AWS/RDS/Redis del presupuesto son supuestos que no representan el despliegue actual en Vercel/Supabase.
- No es posible calcular variación de costo real ni consumo real de contingencia con los datos actuales.
- Bajo el [modelo proxy](recursos/README.md), AC acumulado es **US$ 98,196** (US$ 24,549 por sprint), mientras que el **EV real de Jira** es **US$ 54,783.03** (53 de 95 SP aceptados). La variación de costo resultante es **−US$ 43,412.97** y los tres escenarios EAC van de **US$ 176,011.70** a **US$ 315,492.67**. El EV es real; BAC y AC siguen siendo proxy y deben reemplazarse por comprobantes reales.

## 4. Proyección / Look Ahead

1. Confirmar una línea base de costos, recopilar horas y cargos reales y sustituir el AC proxy por el AC documentado.
2. Ejecutar E2E autenticado con secretos de prueba configurados de forma segura.
3. Completar medición de API y páginas desde runner externo y repetir la carga del optimizador.
4. Completar 60 sondeos de disponibilidad y recoger al menos cinco respuestas SUS reales.
5. Cerrar formalmente las seis épicas, cargar las 42 SP de enablers y documentar criterios de aceptación más allá del estado «Listo».
6. Mantener la auditoría de dependencias en CI y conservar evidencia de futuras remediaciones; la alerta de Playwright ya quedó resuelta en el árbol auditado.
7. Grabar el video del proyecto según el [guion y protocolo](../../docs/05%20Video%20proyecto/GUION_y_grabacion.md) y sustituir las figuras reconstruidas por capturas auténticas cuando estén disponibles.

No se estiman costos pendientes sin tarifas/consumos reales.

## 5. Riesgos, incidentes e impedimentos

| Elemento | Estado/evidencia | Respuesta o siguiente acción |
|---|---|---|
| RSK-01: tiempo del optimizador | No hay medición formal de 150 pedidos/15 vehículos en producción; el análisis del Sprint 3 deja la prueba pendiente | Medir con carga definida y registrar entorno/latencia |
| RSK-04: datos personales | Controles locales documentados; TLS/cifrado en reposo y validaciones de despliegue siguen bajo revisión | Verificar configuración desplegada sin publicar secretos |
| RSK-05: adopción | No hay resultados SUS reales | Aplicar instrumento a cinco o más participantes |
| RSK-07: plazo académico | Jira acredita la transición de issues del 2026-11-08, pero no hay fechas de cierre de hitos H-01 a H-04 | Reconstruir fechas con actas; no inferirlas de vencimientos ni de publicaciones |
| Impedimento E2E | Flujos autenticados omitidos por falta de secretos en entorno de prueba | Proveer cuenta de test mediante secretos protegidos |
| Registro de Jira | SP cargados el 2026-11-29, después de la transición a «Listo»; 42 SP de enablers siguen sin cargar | Cargar estimaciones desde refinamiento y cerrar épicas con evidencia |

## Comentarios

El README, los informes de sprint y el extracto autenticado de la API de Jira son las fuentes de estado disponibles. El avance real de Jira (53 SP «Listo») ya no es una reconstrucción documental, pero la aceptación formal, las fechas de hitos, el costo y la satisfacción deben reconciliarse con actas, comprobantes y participantes antes de declarar éxito formal. No se modificaron estados ni fechas en Jira durante la revisión.

## Historial de versiones

| Versión | Fecha | Cambio |
|---|---|---|
| 1.0.0 | 2026-11-29 | Versión inicial basada en evidencia del repositorio al 2026-11-29; pendientes y datos no disponibles identificados expresamente. |
| 1.1.0 | 2026-11-29 | Se incorpora una revisión de solo lectura de Jira: estados de épicas e historias/enablers, vencimientos configurados y límites del historial disponible. |
| 1.2.0 | 2026-11-29 | Se integran el modelo proxy de EVM, la referencia a las figuras reconstruidas y el enlace al guion del video. |
| 1.3.0 | 2026-11-29 | Se conecta la API autenticada de Jira: 18 issues «Listo»/53 SP, transición real del 2026-11-08, carga tardía de SP, vencimientos correctos y cero adjuntos. Se recalculan EV, SV, CV, SPI, CPI y EAC. |

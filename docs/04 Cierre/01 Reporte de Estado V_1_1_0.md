[← Volver al README principal](../../README.md)

# Reporte de Estado del Proyecto

| Campo | Detalle |
|---|---|
| Proyecto | EcoLogística Lima – Optimizador de Rutas Sostenibles |
| Periodo reportado | Cierre documental; corte de evidencia: 2026-11-29 |
| Responsable | Josue Gonzales Silipu |
| Versión | 1.1.0 |

## Resumen ejecutivo

El producto cuenta con frontend React/Vite y API FastAPI desplegados en Vercel, PostgreSQL en Supabase para producción y SQLite para desarrollo local. La evidencia local más reciente registra 172 pruebas backend aprobadas, 89 pruebas frontend aprobadas, 97.50% de cobertura de líneas frontend y build correcto. Playwright aprobó 18 ejecuciones de los flujos públicos en tres navegadores; nueve ejecuciones de login válido se omitieron porque el entorno no tenía credenciales E2E.

El cierre del proyecto **no está formalmente acreditado**. Quedan pendientes aceptación autenticada, mediciones remotas, sondeos de disponibilidad, encuesta SUS, conciliación de costos y aprobación de la línea base presupuestaria. No se declaran como cumplidos requisitos sin evidencia de aceptación.

## 1. Alcance

**Logros con evidencia:** autenticación y roles; gestión de flota; pedidos con validación de demanda y ventanas horarias; optimización con OR-Tools, capacidad de vehículos y pedidos no asignados; dashboard y mapa esquemático con OpenStreetMap; pruebas automatizadas y despliegue separado de frontend/backend.

**Brechas conocidas:** el incremento de rutas no implementa pico y placa, tráfico vial real ni trazado por calles; la línea del mapa es esquemática. Las rutas calculadas no se persisten ni asignan conductores. La aceptación completa de requisitos y del modo conductor no consta.

**Cambios al alcance:** no se encontró un registro consolidado de solicitudes de cambio aprobadas. La diferencia entre alcance inicial y alcance implementado se describe como brecha, no como cambio aprobado.

## 2. Cronograma

La línea base expresa hitos por semana académica. Solo hay periodos calendario documentados para Sprint 1 (2026-09-14 a 2026-09-25) y Sprint 2 (2026-09-28 a 2026-10-09). Las fechas de informes de Sprint 3 y Sprint 4 no prueban fechas de cierre.

| Hito | Planificado | Resultado acreditado al último seguimiento | Fecha real |
|---|---|---|---|
| H-01 Análisis y diseño | Semana 3 | No se encontró acta de aceptación del hito | No documentada |
| H-02 MVP núcleo | Semana 7 | Sprint 2 reportó US-001–US-003 funcionales; Jira muestra las 18 historias/enablers en «Listo», pero las seis épicas siguen «En curso» | No confirmada |
| H-03 Mapa, dashboard e integración | Semana 11 | Mapa y dashboard presentes; tráfico externo y criterios completos pendientes | No confirmada |
| H-04 Optimización avanzada y cierre | Semana 14 | E2E autenticado, SUS, mediciones completas y cierre documental pendientes | No confirmada |

**Corte de Jira (2026-11-29):** las 18 historias/enablers (LD-9–LD-26) aparecen en estado «Listo». Quince muestran vencimiento 2026-10-09 y tres (LD-15, LD-21 y LD-25) vencimiento 2026-10-23. Las seis épicas (LD-3–LD-8) aparecen «En curso» y sin fecha de vencimiento. Se cargaron en Jira los Story Point Estimate de US-001–US-011 conforme a la planificación: 53 SP en total; son estimaciones, no puntos efectivamente terminados ni velocidad de sprint. Esas fechas son vencimientos configurados, no fechas reales de finalización. El historial visible de LD-3 solo acredita su creación el 2026-09-18; no se obtuvo un registro histórico de transiciones que permita fechar el cierre de las demás actividades.

**Causa/impacto:** la documentación y el historial de Jira no contienen fechas calendario comparables de aceptación/cierre para cuantificar días de desviación. El Sprint 4 documenta trabajo y validaciones posteriores a los vencimientos de Jira; no se infiere una variación exacta de ruta crítica.

## 3. Costos

- Techo ROM inicial del Acta: **S/ 500,000**.
- Estimación de planificación: **US$ 98,196** (≈ **S/ 368,235** al tipo referencial S/ 3.75/USD); no hay evidencia de aprobación formal como línea base.
- **Costo real ejecutado (AC): no documentado.** No se encontraron partes de horas ni comprobantes de servicios reales. Las partidas de AWS/RDS/Redis del presupuesto son supuestos que no representan el despliegue actual en Vercel/Supabase.
- No es posible calcular variación de costo ni consumo de contingencia con los datos actuales.

## 4. Proyección / Look Ahead

1. Confirmar una línea base de costos y recopilar horas y cargos reales.
2. Ejecutar E2E autenticado con secretos de prueba configurados de forma segura.
3. Completar medición de API y páginas desde runner externo y repetir la carga del optimizador.
4. Completar 60 sondeos de disponibilidad y recoger al menos cinco respuestas SUS reales.
5. Revisar la captura de Jira: confirmar aceptación formal de las seis épicas y completar el historial de hitos reales.
6. Mantener la auditoría de dependencias en CI y conservar evidencia de futuras remediaciones; la alerta de Playwright ya quedó resuelta en el árbol auditado.
7. Completar evidencias visuales auténticas y el video del proyecto.

No se estiman costos pendientes sin tarifas/consumos reales.

## 5. Riesgos, incidentes e impedimentos

| Elemento | Estado/evidencia | Respuesta o siguiente acción |
|---|---|---|
| RSK-01: tiempo del optimizador | No hay medición formal de 150 pedidos/15 vehículos en producción; el análisis del Sprint 3 deja la prueba pendiente | Medir con carga definida y registrar entorno/latencia |
| RSK-04: datos personales | Controles locales documentados; TLS/cifrado en reposo y validaciones de despliegue siguen bajo revisión | Verificar configuración desplegada sin publicar secretos |
| RSK-05: adopción | No hay resultados SUS reales | Aplicar instrumento a cinco o más participantes |
| RSK-07: plazo académico | Hay hitos parciales y cierres sin fechas reales confirmadas | Reconstruir fechas con Jira/actas, sin inferirlas de publicaciones |
| Impedimento E2E | Flujos autenticados omitidos por falta de secretos en entorno de prueba | Proveer cuenta de test mediante secretos protegidos |
| Automatización de despliegue | El informe Sprint 4 registra falta de `VERCEL_TOKEN` en Actions | Configurar secretos/variables y verificar workflow si se requiere despliegue por Actions |

## Comentarios

El README, los informes de sprint y la captura de Jira del 2026-11-29 son las fuentes de estado disponibles. El alcance, las fechas reales, el costo y la satisfacción deben reconciliarse con historial de Jira, comprobantes y actas antes de declarar éxito formal. No se modificaron estados ni fechas en Jira.

## Historial de versiones

| Versión | Fecha | Cambio |
|---|---|---|
| 1.0.0 | 2026-11-29 | Versión inicial basada en evidencia del repositorio al 2026-11-29; pendientes y datos no disponibles identificados expresamente. |
| 1.1.0 | 2026-11-29 | Se incorpora una revisión de solo lectura de Jira: estados de épicas e historias/enablers, vencimientos configurados y límites del historial disponible. |

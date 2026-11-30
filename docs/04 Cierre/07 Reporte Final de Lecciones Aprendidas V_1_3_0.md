[← Volver al README principal](../../README.md)

# Reporte Final de Lecciones Aprendidas

| Campo | Detalle |
|---|---|
| Proyecto | EcoLogística Lima – Optimizador de Rutas Sostenibles |
| Fecha de consolidación | 2026-11-29 |
| Versión | 1.3.0 |

Las lecciones se consolidan a partir de retrospectivas de sprint, informes de pruebas, la API autenticada de Jira y limitaciones registradas. Las recomendaciones son acciones futuras; no se presentan como resultados ya ejecutados.

## 1. Matriz consolidada de aprendizajes

| Categoría | Prácticas efectivas (mantener) | Oportunidades de mejora (ajustar) | Recomendación para futuros equipos |
|---|---|---|---|
| Desempeño del equipo | Equipo pequeño con responsabilidades backend, frontend y coordinación identificadas; retrospectivas con acciones y métricas | Varios pendientes quedaron sin evidencia de cierre verificable; las SP se cargaron en Jira el 2026-11-29, después del cambio de estado | Asignar responsable, revisor, fecha y artefacto de aceptación desde el inicio de cada tarea, y registrar estimaciones antes de moverla a «Listo» |
| Evolución y control del alcance | Backlog e historias permiten dividir autenticación, flota, pedidos y rutas; la exportación de 24 issues hizo verificable el estado real | Plan inicial incluía capacidades no implementadas; 42 SP de enablers quedaron con 0 SP en Jira y seis épicas siguen abiertas; no hay registro de cambios aprobados | Mantener matriz RF→historia→prueba→evidencia, cargar SP desde refinamiento y obtener aprobación documentada para excluir/replanificar alcance |
| Integración del cronograma híbrido | Revisiones incrementales, semanas de hitos y changelog de Jira brindan puntos de control | Acta usa 4 iteraciones; presupuesto estima 7 sprints; el changelog registra una transición única el 2026-11-08, pero no cierra hitos H-01 a H-04 ni hay serie diaria | Aprobar un calendario único que relacione semanas, sprints, hitos y fechas calendario; registrar transiciones y aceptaciones durante cada sprint |
| Presupuesto y costos | Se documentaron techo ROM y estimación detallada; el EV real de Jira permitió calcular SPI/CPI sin inventar comprobantes | Supuestos AWS/RDS/Redis no reflejan Vercel/Supabase; no hay AC ni aprobación demostrable del BAC | Registrar horas reales y facturas por periodo/proveedor; distinguir ROM, estimación, BAC aprobado, AC real y cualquier proxy usado solo para análisis |
| Técnicas de estimación | En el producto se documentan límites y supuestos de ruta, como velocidad y servicio por parada | Las horas/tarifas presupuestadas no tienen correspondencia con esfuerzo registrado; la carga tardía de SP impide validar velocidad por sprint | Estimar con datos por rol e iteración, registrar incertidumbre y revisar estimaciones después de cada sprint |
| Aseguramiento de calidad | Pruebas backend/frontend, cobertura, build y Playwright multi navegador aportan evidencia reproducible; actualización de Playwright eliminó la alerta detectada en la auditoría local | Falta autenticación E2E, medición externa y aceptación; Jira no contiene adjuntos que vinculen el estado «Listo» con evidencia de DoD | Hacer que CI exija los flujos esenciales; reservar datos de prueba y secretos seguros antes del sprint de cierre, y adjuntar evidencia de aceptación a cada issue |
| Involucramiento de interesados | Las revisiones y el instrumento SUS están definidos documentalmente; se dejó guionizada la demostración en video | No se encontraron actas completas de aceptación ni respuestas SUS reales; el MP4 no fue grabado | Programar sesiones con usuarios representativos, recoger consentimiento y resultados anónimos, y grabar el video con flujos reales antes del cierre |
| Riesgos, incidentes e impedimentos | Registro de riesgos incluye responsables, mitigaciones y contingencias; impedimentos por sprint documentados | Riesgos no siempre enlazados a evidencia de cierre; despliegue Actions y rendimiento siguen pendientes | Revisar riesgos al planificar/cerrar cada sprint y registrar estado, propietario, disparador, respuesta y evidencia residual |

## 2. Conclusiones de retrospectiva de cierre

La separación frontend/backend, las pruebas automatizadas y la documentación progresiva facilitaron desplegar y verificar un MVP real. La exportación autenticada de Jira permitió reemplazar supuestos de estado por datos verificables: 18 issues «Listo» con 53 SP, una transición única el 2026-11-08, vencimientos reales y ausencia de adjuntos. Esa misma evidencia reveló una debilidad de proceso: las estimaciones se cargaron el 2026-11-29 y quedaron 42 SP de enablers sin registrar, además de seis épicas abiertas.

Las medidas más sólidas son las que tienen comandos, fechas y resultados reproducibles. En cambio, la falta de secretos E2E preparados, datos de costo real, calendario consolidado y participantes para SUS impidió cerrar validaciones que debieron planearse antes del último sprint.

Para próximos proyectos, integrar en el plan de calidad los requisitos de datos de prueba y participantes; fijar desde el inicio una fuente única de costos y fechas; cargar estimaciones antes de aceptar el trabajo; y no declarar terminado un ítem de Jira hasta que exista evidencia de aceptación asociada. Las métricas cuantitativas deben conservar datos crudos, método, entorno, versión y responsable para que puedan repetirse. El extracto saneado de esta revisión quedó en [jira_snapshot.json](recursos/jira_snapshot.json) como ejemplo de datos crudos trazables.

## Historial de versiones

| Versión | Fecha | Cambio |
|---|---|---|
| 1.0.0 | 2026-11-29 | Se consolida la evidencia de retrospectivas y de validación técnica en ocho categorías de gestión. |
| 1.1.0 | 2026-11-29 | Se actualiza la lección de calidad con la remediación de Playwright y la revisión del corte de Jira. |
| 1.2.0 | 2026-11-29 | Se agregan aprendizajes sobre el uso controlado de proxies EVM y sobre la planificación anticipada del video de demostración. |
| 1.3.0 | 2026-11-29 | Se incorpora la lección de la exportación autenticada de Jira: estados y fechas reales, carga tardía de SP, 42 SP pendientes y ausencia de adjuntos. |

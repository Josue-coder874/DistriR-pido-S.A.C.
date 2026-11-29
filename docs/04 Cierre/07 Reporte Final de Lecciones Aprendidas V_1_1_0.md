[← Volver al README principal](../../README.md)

# Reporte Final de Lecciones Aprendidas

| Campo | Detalle |
|---|---|
| Proyecto | EcoLogística Lima – Optimizador de Rutas Sostenibles |
| Fecha de consolidación | 2026-11-29 |
| Versión | 1.1.0 |

Las lecciones se consolidan a partir de retrospectivas de sprint, informes de pruebas y limitaciones registradas. Las recomendaciones son acciones futuras; no se presentan como resultados ya ejecutados.

## 1. Matriz consolidada de aprendizajes

| Categoría | Prácticas efectivas (mantener) | Oportunidades de mejora (ajustar) | Recomendación para futuros equipos |
|---|---|---|---|
| Desempeño del equipo | Equipo pequeño con responsabilidades backend, frontend y coordinación identificadas; retrospectivas con acciones y métricas | Varios pendientes quedaron sin evidencia de cierre verificable | Asignar responsable, revisor, fecha y artefacto de aceptación desde el inicio de cada tarea |
| Evolución y control del alcance | Backlog e historias permiten dividir autenticación, flota, pedidos y rutas | Planes iniciales incluían capacidades no implementadas; no existe registro consolidado de cambios aprobados | Mantener matriz RF→historia→prueba→evidencia y obtener aprobación documentada para excluir/replanificar alcance |
| Integración del cronograma híbrido | Revisiones incrementales y semanas de hitos brindan puntos de control | Acta usa 4 iteraciones; presupuesto estima 7 sprints; fechas reales de sprints 3 y 4 faltan | Aprobar un calendario único que relacione semanas, sprints, hitos y fechas calendario; actualizarlo al replanificar |
| Presupuesto y costos | Se documentaron techo ROM y estimación detallada por categorías | Supuestos AWS/RDS/Redis no reflejan Vercel/Supabase; no hay AC ni aprobación demostrable del BAC | Registrar horas reales y facturas por periodo/proveedor; distinguir ROM, estimación, BAC aprobado y costo ejecutado |
| Técnicas de estimación | En el producto se documentan límites y supuestos de ruta, como velocidad y servicio por parada | Las horas/tarifas presupuestadas no tienen correspondencia con esfuerzo registrado; no hay serie que valide velocidad | Estimar con datos por rol e iteración, registrar incertidumbre y revisar estimaciones después de cada sprint |
| Aseguramiento de calidad | Pruebas backend/frontend, cobertura, build y Playwright multi navegador aportan evidencia reproducible; actualización de Playwright eliminó la alerta detectada en la auditoría local | Falta autenticación E2E, medición externa y aceptación; auditorías deben conservarse al día | Hacer que CI exija los flujos esenciales; reservar datos de prueba y secretos seguros antes del sprint de cierre, y mantener auditorías de dependencias |
| Involucramiento de interesados | Las revisiones y el instrumento SUS están definidos documentalmente | No se encontraron actas completas de aceptación ni respuestas SUS reales | Programar sesiones con usuarios representativos, recoger consentimiento y resultados anónimos, enlazar acuerdos a criterios |
| Riesgos, incidentes e impedimentos | Registro de riesgos incluye responsables, mitigaciones y contingencias; impedimentos por sprint documentados | Riesgos no siempre enlazados a evidencia de cierre; despliegue Actions y rendimiento siguen pendientes | Revisar riesgos al planificar/cerrar cada sprint y registrar estado, propietario, disparador, respuesta y evidencia residual |

## 2. Conclusiones de retrospectiva de cierre

La separación frontend/backend, las pruebas automatizadas y la documentación progresiva facilitaron desplegar y verificar un MVP real. Las medidas más sólidas son las que tienen comandos, fechas y resultados reproducibles. En cambio, la falta de secretos E2E preparados, datos de costo real, calendario consolidado y participantes para SUS impidió cerrar validaciones que debieron planearse antes del último sprint.

Para próximos proyectos, integrar en el plan de calidad los requisitos de datos de prueba y participantes; fijar desde el inicio una fuente única de costos y fechas; y no declarar terminado un ítem de Jira hasta que exista evidencia de aceptación asociada. Las métricas cuantitativas deben conservar datos crudos, método, entorno, versión y responsable para que puedan repetirse.

## Historial de versiones

| Versión | Fecha | Cambio |
|---|---|---|
| 1.0.0 | 2026-11-29 | Se consolida la evidencia de retrospectivas y de validación técnica en ocho categorías de gestión. |
| 1.1.0 | 2026-11-29 | Se actualiza la lección de calidad con la remediación de Playwright y la revisión del corte de Jira. |

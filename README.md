# EcoLogística Lima

Plataforma web de optimización de rutas de distribución para **DistriRápido S.A.C.** que calcula rutas considerando costo, tiempo y emisiones de CO₂, en reemplazo de la planificación manual actual.

**Líder del Proyecto:** Josue Gonzales Silipu  
**Asignatura:** Taller de Proyectos 2 · Ingeniería de Sistemas e Informática  
**Último estado documentado (2026-11-30):** el cierre se actualizó con la API autenticada de Jira Cloud (proyecto `LD`, board 34): 18 issues en **Listo** con 53 Story Points, transición real el 2026-11-08 y cero adjuntos. El EV resultante es real, pero BAC y AC siguen siendo proxy; la aceptación formal, los costos reales, las mediciones remotas, la disponibilidad y la SUS siguen pendientes. El extracto saneado está en [`jira_snapshot.json`](docs/04%20Cierre/recursos/jira_snapshot.json). El backend y el frontend desplegados fueron verificados el 2026-11-30; el video MP4 de demostración sigue pendiente de grabación real.

## Equipo

| Integrante | Rol |
|---|---|
| Josue Gonzales Silipu | Líder del proyecto y Scrum Master |
| Nayely Cuicapuza Remigio | Desarrollo backend |
| Esau Landeon Arrellano | Desarrollo frontend |

## Tecnologías

- **Backend:** Python, FastAPI, OR-Tools
- **Frontend:** React, Vite
- **Base de datos:** SQLite para desarrollo local; PostgreSQL administrado en Supabase previsto para producción
- **Control de versiones:** Git

## Estructura del repositorio

```text
.
├── README.md
├── .gitignore
├── docs/
│   ├── 01 Inicio/
│   ├── 02 Planificacion/
│   ├── 03 Implementacion/
│   │   ├── Sprint 1/
│   │   ├── Sprint 2/
│   │   ├── Sprint 03/
│   │   └── Sprint 4/
│   ├── 04 Cierre/
│   └── 05 Video proyecto/
└── src/
    ├── backend/
    └── frontend/
```

## Documentación

### Inicio y planificación

- [Carpeta 01 Inicio](docs/01%20Inicio/)
- [Diseño e Ingeniería de Base de Datos](docs/01%20Inicio/11.%20Base%20de%20datos%20V_1_2_0.md)
- [Carpeta 02 Planificación](docs/02%20Planificacion/)
- [Artefactos Jira con cinco capturas reales](docs/02%20Planificacion/02%20Artefactos%20Jira%20V_1_0_0.md)

### Entregables del Sprint 2

| Documento | Enlace |
|---|---|
| 01. Informe de estado del proyecto | [V_1_0_0](docs/03%20Implementacion/Sprint%202/01%20Informe%20de%20estado%20del%20proyecto%20V_1_0_0.md) |
| 02. Registro de impedimentos | [V_1_0_0](docs/03%20Implementacion/Sprint%202/02%20Registro%20de%20Impedimentos%20V_1_0_0.md) |
| 03. Revisión del Sprint | [V_1_0_0](docs/03%20Implementacion/Sprint%202/03%20Revisi%C3%B3n%20del%20Sprint%20V_1_0_0.md) |
| 04. Retrospectiva del Sprint | [V_1_0_0](docs/03%20Implementacion/Sprint%202/04%20Retrospectiva%20del%20Sprint%20V_1_0_0.md) |

Cada documento incluye un enlace de retorno a este README.

### Entregables del Sprint 4

| Documento | Enlace |
|---|---|
| 01. Revisión del Sprint | [V_1_0_4](docs/03%20Implementacion/Sprint%204/01%20Revisi%C3%B3n%20del%20Sprint%20V_1_0_4.md) |
| 02. Retrospectiva del Sprint | [V_1_0_3](docs/03%20Implementacion/Sprint%204/02%20Retrospectiva%20del%20Sprint%20V_1_0_3.md) |
| 03. Análisis Playwright | [V_1_0_4](docs/03%20Implementacion/Sprint%204/03%20An%C3%A1lisis%20Playwright%20V_1_0_4.md) |
| 04. Usabilidad SUS | [V_1_0_0](docs/03%20Implementacion/Sprint%204/04%20Usabilidad%20V_1_0_0.md) |

### Documentos de cierre del proyecto

| Documento | Enlace |
|---|---|
| 01. Reporte de Estado | [V_1_3_0](docs/04%20Cierre/01%20Reporte%20de%20Estado%20V_1_3_0.md) |
| 02. Reporte de Variación | [V_1_3_0](docs/04%20Cierre/02%20Reporte%20de%20Variaci%C3%B3n%20V_1_3_0.md) |
| 03. Análisis de Valor Ganado (EVM) | [V_1_3_0](docs/04%20Cierre/03%20Reporte%20de%20An%C3%A1lisis%20de%20Valor%20Ganado%20-%20EVM%20V_1_3_0.md) |
| 04. Tableros de Control Híbridos | [V_1_3_0](docs/04%20Cierre/04%20Tableros%20de%20Control%20-%20H%C3%ADbridos%20V_1_3_0.md) |
| 05. Radiadores de Información | [V_1_3_0](docs/04%20Cierre/05%20Radiadores%20de%20Informaci%C3%B3n%20V_1_3_0.md) |
| 06. Reporte Final del Proyecto | [V_1_3_0](docs/04%20Cierre/06%20Reporte%20Final%20del%20Proyecto%20V_1_3_0.md) |
| 07. Reporte Final de Lecciones Aprendidas | [V_1_3_0](docs/04%20Cierre/07%20Reporte%20Final%20de%20Lecciones%20Aprendidas%20V_1_3_0.md) |

Los gráficos y el extracto real de Jira de los informes 03, 04 y 05 se encuentran en [docs/04 Cierre/recursos](docs/04%20Cierre/recursos/), incluido [jira_snapshot.json](docs/04%20Cierre/recursos/jira_snapshot.json) y [jira_snapshot.csv](docs/04%20Cierre/recursos/jira_snapshot.csv).

### Evidencia audiovisual

- [Guion y protocolo de grabación del video](docs/05%20Video%20proyecto/GUION_y_grabacion.md). El archivo MP4 de ~5 minutos debe grabarse desde la aplicación en ejecución y colocarse en esa misma carpeta como `EcoLogisticaLima_Demo_V_1_0_0.mp4`.

#### Estado de CI/CD

[![CI](https://github.com/Josue-coder874/DistriR-pido-S.A.C./actions/workflows/ci.yml/badge.svg)](https://github.com/Josue-coder874/DistriR-pido-S.A.C./actions/workflows/ci.yml)
[![Automated Tests](https://github.com/Josue-coder874/DistriR-pido-S.A.C./actions/workflows/tests.yml/badge.svg)](https://github.com/Josue-coder874/DistriR-pido-S.A.C./actions/workflows/tests.yml)
[![Deploy Production](https://github.com/Josue-coder874/DistriR-pido-S.A.C./actions/workflows/deploy-production.yml/badge.svg)](https://github.com/Josue-coder874/DistriR-pido-S.A.C./actions/workflows/deploy-production.yml)

### Despliegue verificado

| Recurso | URL / estado |
|---|---|
| Frontend | [https://distrir-pido-frontend.vercel.app/](https://distrir-pido-frontend.vercel.app/) |
| Backend | [https://distrir-pido-backend.vercel.app/](https://distrir-pido-backend.vercel.app/) |
| Health check | `GET /` responde `200` con `{"message":"EcoLogística Lima API","status":"ok","version":"0.1.0"}`. |
| Base de datos | PostgreSQL en Supabase; esquema `0001_initial_schema` aplicado y datos de prueba sembrados: 6 pedidos, 2 vehículos y 3 usuarios. |

El 2026-11-30 se corrigió el error `cannot import name 'vc_handler'` del runtime Python de Vercel desactivando Fluid Compute en [`src/backend/vercel.json`](src/backend/vercel.json). También se fijaron `ENVIRONMENT=production`, `FRONTEND_URL` y `CORS_ALLOWED_ORIGINS`; la respuesta del backend incluye `Access-Control-Allow-Origin: https://distrir-pido-frontend.vercel.app`.

Usuarios de demostración (contraseña compartida `Demo12345!`): `admin@distrirapido.pe` (`ADMINISTRADOR`), `despacho@distrirapido.pe` (`DESPACHADOR`) y `conductor@distrirapido.pe` (`CONDUCTOR`). Se verificó el inicio de sesión del administrador contra la API desplegada y la consulta de 6 pedidos y 2 vehículos. La contraseña del rol de aplicación de Supabase no se publica; está configurada únicamente en la variable `DATABASE_URL` de Vercel.

> Nota: el despliegue activo se publica mediante la integración Git de Vercel. El badge de `Deploy Production` corresponde al workflow de GitHub Actions, cuyo paso `amondnet/vercel-action@v25` viene fallando; ese resultado no afecta la disponibilidad verificada de los enlaces anteriores.

### Entregables del Sprint 3

| Documento | Enlace |
|---|---|
| 01. Revisión del Sprint | [V_1_1_0](docs/03%20Implementacion/Sprint%2003/01%20Revisi%C3%B3n%20del%20Sprint%20V_1_1_0.md) |
| 02. Retrospectiva del Sprint | [V_1_0_0](docs/03%20Implementacion/Sprint%2003/02%20Retrospectiva%20del%20Sprint%20V_1_0_0.md) |
| 03. Calidad de código | [V_1_0_0](docs/03%20Implementacion/Sprint%2003/03%20Calidad%20de%20c%C3%B3digo%20V_1_0_0.md) |
| 04. OWASP Top 10 2025 | [V_1_1_0](docs/03%20Implementacion/Sprint%2003/04%20OWASP%20V_1_1_0.md) |
| 05. Accesibilidad WCAG | [V_1_0_0](docs/03%20Implementacion/Sprint%2003/05%20WCAG%20V_1_0_0.md) |
| 06. Avance de ventanas de entrega y mapa | [V_1_0_0](docs/03%20Implementacion/Sprint%2003/06%20Avance%20ventanas%20de%20entrega%20y%20mapa%20V_1_0_0.md) |
| 07. Asignación multi-vehículo y capacidad | [V_1_0_0](docs/03%20Implementacion/Sprint%2003/07%20Asignaci%C3%B3n%20multi-veh%C3%ADculo%20V_1_0_0.md) |

Cada documento incluye un enlace de retorno a este README.

### Informes Green IT

- [Informe de reducción del impacto ambiental](docs/03%20Implementacion/reduccion%20del%20impacto%20ambiental/01%20Informe%20de%20reduccion%20del%20impacto%20ambiental%20V_1_1_0.md)
- [Estándares de ingeniería de software](docs/03%20Implementacion/reduccion%20del%20impacto%20ambiental/02%20Estandares%20Ingenier%C3%ADa%20de%20software%20V_1_0_0.md)

## Ejecución local

```powershell
# Backend
cd src/backend
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env
# Configura SECRET_KEY en .env
python -m scripts.create_user --email admin@distrirapido.pe --name "Administrador" --role ADMINISTRADOR
python -m uvicorn app.main:app --reload

# Frontend
cd ../frontend
npm install
npm run dev
```

El archivo `.env` no se sube al repositorio. Por defecto, el backend usa SQLite y crea/actualiza `src/backend/app.db` para el desarrollo local. El entorno de producción usa PostgreSQL en Supabase, con la migración inicial del esquema y los datos existentes ya aplicados. Backend y frontend se despliegan como proyectos separados en Vercel; consulta las instrucciones de cada módulo en `src/backend/README.md` y `src/frontend/README.md`. PostgreSQL/PostGIS no se usa para funciones geoespaciales en esta versión.

Toda la API requiere inicio de sesión. Los roles disponibles son `ADMINISTRADOR`, `DESPACHADOR`, `CONDUCTOR` y `AUDITOR`. En desarrollo, sin `SMTP_HOST`, el enlace de recuperación aparece en el log del backend; en staging/producción, la recuperación se desactiva sin SMTP y no se generan ni registran tokens.

Los pedidos aceptan una ventana de entrega opcional (`window_start` y `window_end`, formato `HH:MM`). Si se indica una hora, ambas son obligatorias y la hora final debe ser posterior a la inicial. El optimizador considera esas ventanas junto con el tiempo estimado de viaje y 10 minutos de atención por parada; si no encuentra una ruta factible dentro del tiempo de optimización, la API responde con `422` en vez de devolver un orden que incumpla los horarios. Al iniciar, el backend agrega automáticamente las columnas de horario que falten en una base SQLite existente. La ruta optimizada incluye coordenadas ordenadas y se visualiza sobre un mapa de OpenStreetMap; la línea entre paradas es esquemática, no sigue calles ni refleja tráfico. El mapa necesita conexión a internet para descargar sus mosaicos.

Pruebas con cobertura mínima de líneas del 80%: instala primero `src/backend/requirements-dev.txt` y, desde `src/backend`, ejecuta `python -m pytest --cov=app --cov-report=xml:coverage.xml --cov-report=term-missing` seguido de `python -m scripts.check_line_coverage --threshold 80`. En `src/frontend`, ejecuta `npm run test:coverage`. El workflow de CI y el análisis de SonarCloud aplican el mismo umbral de líneas al backend.

El workflow de SonarCloud comprueba que existan los reportes `src/backend/coverage.xml` y `src/frontend/coverage/lcov.info` antes del análisis y espera el resultado del Quality Gate. Para usar este análisis de CI, desactiva **Automatic Analysis** en la configuración del proyecto de SonarCloud; SonarCloud no permite combinar ambos modos. Configura `SONAR_TOKEN` como secreto y `SONAR_ORGANIZATION` como variable de Actions; `SONAR_PROJECT_KEY` es opcional si se usa la clave predeterminada del archivo de propiedades. Para bloquear el merge, configura el check `SonarCloud / sonarcloud` como obligatorio en las reglas de protección de la rama destino.

## Control de versiones de la documentación

La documentación sigue [Versionado Semántico](https://semver.org/lang/es/): cada documento incluye su historial de versiones.

| Fecha | Documento | Versión | Cambio |
| --- | --- | --- | --- |
| 2026-11-30 | README | 1.1.0 | Se documentan las URLs reales de frontend y backend, la corrección del runtime Python en Vercel, la verificación de login y datos sembrados, y el estado pendiente del video MP4. |
| 2026-11-29 | Reportes de cierre (01 a 07) | 1.3.0 | Se conecta con Jira Cloud LD (board 34) y se sustituye el corte documental por datos reales: 18 issues «Listo», 53 SP, transición única el 2026-11-08, vencimientos actuales y cero adjuntos. Se recalculan radiadores y EVM con ese avance. |
| 2026-11-29 | Evidencia Jira | 1.0.0 | Se publican `jira_snapshot.json` y `jira_snapshot.csv` con el extracto saneado de la API REST v3 (sin correos ni account IDs). |
| 2026-11-29 | Artefactos Jira | 1.1.0 | Se sustituyen los placeholders por cinco capturas reales de la interfaz y se documenta que el proyecto no tiene versión `v1.0.0-MVP` creada. |
| 2026-11-29 | Recursos gráficos de cierre | 1.1.0 | Se regeneran las nueve figuras con EV real de Jira: 53 SP aceptados, 42 SP pendientes y semáforo actualizado. |
| 2026-11-29 | Reportes de cierre (01, 02, 04, 05, 06 y 07) | 1.2.0 | Se integra el modelo proxy de valor ganado, gráficos reconstruidos, semáforo con umbrales y guion del video; se conserva la advertencia de que no son costos reales. |
| 2026-11-29 | Reporte EVM (03) | 1.2.0 | Se calculan PV, EV, AC proxy, SV, CV, SPI, CPI, porcentajes y tres escenarios EAC con supuestos trazables. |
| 2026-11-29 | Recursos gráficos de cierre | 1.0.0 | Se generan nueve figuras reproducibles a partir de artefactos documentales. |
| 2026-11-29 | Guion del video del proyecto | 1.0.0 | Se crea `docs/05 Video proyecto` con guion, protocolo y criterios de grabación. |
| 2026-11-29 | Reportes de cierre (01, 02, 04, 05, 06 y 07) | 1.1.0 | Se agrega evidencia de solo lectura de Jira LD, se distingue vencimiento de fecha real de cierre y se registra la remediación de la alerta de Playwright. |
| 2026-11-29 | Jira LD-9 a LD-19 | — | Se completan las estimaciones Story Point de US-001 a US-011 desde la planificación (53 SP en total); no se cambian estados, fechas ni sprints. |
| 2026-11-29 | Dependencias frontend | — | Se actualiza Playwright a 1.55.1; `npm audit` reporta 0 vulnerabilidades y las 89 pruebas frontend pasan. |
| 2026-11-29 | Documentos de cierre del proyecto (01 a 07) | 1.0.0 | Se incorporan estado, variación, EVM, tableros híbridos, radiadores, reporte final y lecciones aprendidas con evidencia disponible y pendientes explícitos. |
| 2026-11-29 | Revisión del Sprint 4 | 1.0.4 | Se agregan resultados locales de pruebas backend/frontend, cobertura, build y Playwright; quedan explícitos los flujos autenticados y mediciones pendientes. |
| 2026-11-29 | Análisis Playwright | 1.0.4 | Se documenta el E2E local en tres navegadores con 6 aprobadas y 3 omitidas por secretos ausentes. |
| 2026-11-29 | Retrospectiva del Sprint 4 | 1.0.3 | Se actualiza el seguimiento de pruebas técnicas y se mantienen como pendientes SUS y mediciones remotas. |
| 2026-11-29 | Acta de Constitución | 1.1.0 | Se distingue el techo ROM de S/ 500,000 de la estimación de planificación y se documenta el estado verificable de los hitos. |
| 2026-11-29 | Presupuesto del Proyecto | 1.1.0 | Se diferencia la estimación de planificación del costo real y se aclaran los supuestos de infraestructura y calendario pendientes de conciliación. |
| 2026-11-10 | Diseño e Ingeniería de Base de Datos | 1.2.0 | Se documenta demanda por pedido y salida de rutas con asignación por capacidad. |
| 2026-11-10 | Asignación multi-vehículo y capacidad | 1.0.0 | Se documenta asignación por capacidad, pedidos no asignados y medición sintética para 150 pedidos/15 vehículos; pico y placa queda explícitamente pendiente. |
| 2026-11-10 | Informe de reducción del impacto ambiental | 1.1.0 | Se agrega línea base móvil Lighthouse, aserciones de rúbrica, artefactos de CI y resultado de la carga diferida inicial. |
| 2026-11-10 | Revisión del Sprint 3 y avance de ventanas de entrega y mapa | 1.1.0 | Se registra la evidencia local de ventanas horarias y mapa OpenStreetMap, con validaciones ejecutadas y pendientes sin afirmar el cierre de RF-005/RF-006. |
| 2026-11-10 | Diseño e Ingeniería de Base de Datos | 1.1.0 | Se documentan las columnas SQLite de ventanas de entrega, la migración existente y los datos de coordenadas devueltos para el mapa. |
| 2026-10-06 | Documentos de Implementación del Sprint 2 (01 a 04) | 1.0.0 | Entregables completos del Sprint 2 con trazabilidad y navegación. |
| 2026-10-06 | Documentos de Implementación del Sprint 1 (01 a 04) | 1.1.0 | Trazabilidad con el backlog, corrección del estado real y organización por sprint. |
| 2026-09-29 | Documentos de Implementación (01 a 04) | 1.0.0 | Versión inicial del Sprint 1. |
| 2026-09-28 | Stack Tecnológico, Modelo C4, Requisitos Funcionales, Registro de Riesgos y Presupuesto | 1.1.0 | Actualización según decisiones del Sprint 1. |

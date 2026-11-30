# Video del proyecto — guion y protocolo de grabación

[← Volver al README principal](../../README.md)

| Campo | Detalle |
|---|---|
| Proyecto | EcoLogística Lima – Optimizador de Rutas Sostenibles |
| Formato exigido | MP4, ~5 minutos (rango aceptable 4:45–5:15), imagen y audio comprensibles |
| Ubicación final | `docs/05 Video proyecto/EcoLogisticaLima_Demo_V_1_0_0.mp4` |
| Estructura | Elevator Pitch (~1:00) + Demostración funcional (~4:00), en un solo archivo continuo |
| Estado | **Pendiente de grabación**: el MP4 debe capturarse desde la aplicación real en ejecución; no se genera de forma sintética |

> Esta guionización forma parte del entregable audiovisual. Sustituye este aviso por el enlace al MP4 en el README cuando el archivo esté grabado. No se publica un video simulado: la rúbrica exige flujos reales de usuario e integración frontend-backend.

---

## 1. Elevator Pitch (00:00 – 01:00)

| Tiempo | Pantalla | Voz en off (texto sugerido) |
|---|---|---|
| 00:00–00:12 | Diapositiva con el problema: camiones saliendo sin ruta optimizada | "DistriRápido S.A.C. planifica sus entregas de forma manual. Eso genera recorridos largos, combustible desperdiciado y emisiones innecesarias en Lima." |
| 00:12–00:28 | Diapositiva con la propuesta | "EcoLogística Lima es una plataforma web que calcula rutas de distribución considerando costo, tiempo y emisiones de CO₂." |
| 00:28–00:42 | Captura del dashboard real | "El optimizador usa OR-Tools, respeta capacidad de cada vehículo y ventanas de entrega, y muestra las paradas sobre un mapa." |
| 00:42–00:52 | Diapositiva de propuesta de valor | "El resultado: menos kilómetros, decisiones trazables y una operación más sostenible." |
| 00:52–01:00 | Transición a la demo | "A continuación veremos el sistema en ejecución." |

## 2. Demostración funcional (01:00 – 05:00)

| Tiempo | Acción en pantalla | Qué debe demostrarse |
|---|---|---|
| 01:00–01:35 | Login con usuario de prueba y navegación por el dashboard | Autenticación, roles y protección de rutas privadas |
| 01:35–02:15 | Módulo Pedidos: registrar pedido con `demand_kg` y ventana horaria | Validación de demanda, ventanas `HH:MM` y paginación de 12 registros |
| 02:15–03:00 | Módulo Flota: crear/visualizar vehículos con capacidad | Integración frontend-backend y cálculo de carga/capacidad |
| 03:00–04:00 | Optimizar rutas usando toda la flota activa | Salida real de OR-Tools: secuencia de paradas, métricas y pedidos no asignados con motivo |
| 04:00–04:35 | Visualización en el mapa Leaflet/OpenStreetMap | Trazado esquemático de la ruta y atribución de OSM |
| 04:35–05:00 | Cierre con métricas del proyecto | 172 pruebas backend, 89 frontend, cobertura 97.50% y despliegue separado en Vercel |

---

## 3. Protocolo de grabación

1. **Preparar el entorno local** (desde la raíz del repositorio):

   ```powershell
   cd src/backend
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   pip install -r requirements.txt
   Copy-Item .env.example .env   # configurar SECRET_KEY
   python -m scripts.create_user --email demo@distrirapido.pe --name "Demo" --role DESPACHADOR
   python -m uvicorn app.main:app --reload
   ```

   ```powershell
   cd src/frontend
   npm install
   npm run dev
   ```

2. **Datos de prueba:** crear al menos 6 pedidos con demanda en kg y coords, y 2 vehículos activos con capacidad suficiente. No usar credenciales reales ni datos personales.
3. **Captura:** grabar a 1080p, 30 fps, con audio. Usar OBS Studio o equivalente. Recortar el navegador a la ventana de la aplicación; evitar notificaciones y pestañas ajenas.
4. **Edición:** un solo MP4 continuo; transiciones simples; no interrumpir la secuencia pitch → demo. Verificar duración total y que el audio se escuche en todo el video.
5. **Validación antes de entregar:** reproducir el archivo completo, confirmar que no se muestran secretos (`.env`, tokens, URI de Supabase) y actualizar el README con el enlace al MP4.

## 4. Criterios de aceptación del video

- [ ] Archivo `.mp4` dentro de `docs/05 Video proyecto/`.
- [ ] Duración entre 4:45 y 5:15.
- [ ] Segmentos reconocibles: pitch (~1 min) y demo (~4 min).
- [ ] Audio e imagen legibles.
- [ ] Flujos reales ejecutados en la aplicación, sin simulaciones ni capturas estáticas encadenadas.
- [ ] Sin credenciales ni información sensible en pantalla.


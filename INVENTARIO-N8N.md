# Inventario n8n nube · electronic.app.n8n.cloud

Foto al **05/12/2026**: 59 workflows (25 activos) y 3 agentes. Se actualiza en cada integración a `main` (skill `inventario-n8n`).

Cambios desde el 19/11: +16 workflows (53 Panel API, Gestión Excel de boletas, WhatsApp Archivo de clientes, tandas "Electronic 2", pilotos de clientes); 01 Clima quedó apagado; agente nuevo de WhatsApp en borrador.

## Activos
| # | Workflow | Qué hace |
|---|---|---|
| 03 | Publicador WhatsApp · Electronic Home | Publica producto con pie y precios (Evolution API; sin IA) |
| 10 | Cerebro · Ingesta automática | Cada 15 min: Drive "Cerebro · Entrada" → clasificar → Supabase |
| 11 | Puente central | `POST /webhook/puente` (claude, chatgpt, drive, cerebro) |
| 12 | Cerebro · Ciclo diario | Cada noche: lo que cambió en Drive → Cerebro |
| 13 | Cerebro · Procesar un archivo | Sub-workflow: lee y clasifica |
| 14 | Cerebro · Entrada universal | `POST /webhook/entrada`, WhatsApp Importaciones, `GET /webhook/bandeja` |
| 15 | Panel ventas · Carga en Floot | Ingresos, negociaciones y clientes → Floot |
| 20 | Bóveda: revisión diaria | Decisiones de cuentas por WhatsApp en múltiple choice |
| 21 | Bóveda: registrar cuenta | Alta de cuentas y conexiones (rechaza claves) |
| 22 | Pancho · Estadísticas YouTube | Feed público → `cerebro_yt_stats` + informe |
| 24 | Sincronizar Bóveda a tablas n8n | Nocturno |
| 25 | Informes de rutinas | Claude propone soluciones |
| 30 | Integración app · Eventos de Gestión | Avisos a Importaciones |
| 31 | Integración app · Sync catálogo proveedor | Diario + por link |
| 32 | Integración app · Resumen diario | ChatGPT → respaldo Claude |
| 50 | Consolidador + Resolutor de dudas + Guardián | Cada 3 h; SQL gratis primero, IA en lote |
| 51 | Cazador de automatizaciones | Diario 3:17 |
| 52 | Panel de Paulo | `GET /webhook/panel?k=…` tareas y múltiple choice |
| 53 | Panel API | `POST /webhook/panel-api` JSON para Gestión y apps; sin IA |
| 98 | Seguridad Supabase | Cada 6 h |
| 99 | Alertas de error | Error workflow de todo el Cerebro |
| — | Cerebro · Envío manual de video a Importaciones | `POST` con campo `video` y clave del puente |
| — | Gestión · Excel de boletas · Validación | Valida hojas y cantidades; sin IA ni escrituras |
| — | WhatsApp · Archivo de clientes | Importación por lote con revisión manual |
| — | Mensajes Multicanal → Asistente IA | Messenger / Instagram / TikTok (revisar: ramas duplicadas) |

## Inactivos
- **Listos para prender:** 40 Clasificador de gestión · 60 Pancho Fábrica de videos · 01 Clima y Estrenos (apagado el 27/11).
- **Herramientas manuales:** 23 WhatsApp listar grupos · Listar mensajes de Importaciones · Envío manual de foto · Control de capturas · Netlify verificar conexión.
- **Clientes y pilotos (área automatizaciones):** Luis Reparaciones (PRUEBA) · Luis Piedra (DEMO) · Sorteo 2026 (DEMO) · ATP Pizzas validador de pin.
- **Históricos de julio:** 00 Orquestador, 00 Afiliados ML, 00 Setup carpetas, 02 Catálogos, CTWA 1 y 2, MASTER_00, CONTENT_00, Registrar Venta, Veo 3 a TikTok, Conexión de cuentas, Detectar IAs en mails, Puente local piloto, My workflow, My Sub-Workflow 1.

## Agentes n8n
- **Resolutor · Electronic Home**: publicado.
- **WhatsApp · Electronic Home · Atención y pedidos**: borrador (nuevo, 22/11).
- **Centro de cuentas de IA y mails**: borrador, sin acceso MCP.

## Para ordenar (nada se archivó; decide Paulo)
- **7 workflows de una sola acción** del 27/11: cuatro "Electronic 2 · …", "Exportar menciones de stock", "Recuperar fotos de las tres publicaciones" y "Entrega temporal del MP4 de Fértil". Rompen la regla "no un workflow por acción": archivar o unir en una herramienta "Consultas a grupos de WhatsApp".
- **14 históricos de julio**: candidatos a archivar.
- **Sin número**: Gestión Excel de boletas, WhatsApp Archivo de clientes, Envío de video, Mensajes Multicanal.

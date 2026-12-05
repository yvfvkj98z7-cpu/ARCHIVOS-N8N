---
name: inventario-n8n
description: Actualiza INVENTARIO-N8N.md con el estado real de n8n nube. Usar antes de cada integración a main, o cuando Paulo pida "inventario", "qué workflows hay" o "poné al día n8n".
---
# Inventario n8n

1. MCP de n8n: `search_workflows` (limit 200, orden por nombre) y `search_agents`. No abrir cada workflow: alcanza con nombre, `active` y descripción.
2. Reescribí `INVENTARIO-N8N.md` con la misma forma: fecha de la foto, totales, tabla de **Activos** (número, nombre corto, qué hace en una línea), **Inactivos** agrupados, **Agentes** y **Para ordenar**.
3. Compará con la versión anterior y contale a Paulo solo lo que cambió: altas, bajas, prendidos y apagados.
4. Marcá en "Para ordenar": workflows sin número, pruebas y demos viejas, y acciones sueltas que deberían sumarse a un workflow existente (regla: no un workflow por acción). **No archives ni borres nada** sin que Paulo lo pida.
5. Si cambió una pieza nombrada en `CLAUDE.md`, corregila ahí también.

---
name: cerebrooo
description: Palabra clave "Cerebrooo". Junta lo pendiente de la conversación (reglas, decisiones, aprendizajes, errores, pendientes, skills) y lo guarda en el Cerebro Central sin duplicar. Usar cuando Paulo escriba "Cerebrooo" o al cerrar un trabajo que dejó algo que conviene recordar.
---
# Cerebrooo

1. Repasá la conversación y separá en fichas cortas, una idea por ficha. Tipos válidos: `regla`, `decision`, `dato`, `error`, `flujo`, `herramienta`, `pendiente`, `relacion`, `skill`.
2. **Nunca** incluyas contraseñas, tokens ni claves. MGS y Electronic van en áreas separadas.
3. Guardá cada ficha con la función gratis (deduplica por huella, sin IA). Proyecto Supabase `iivlxkmuyzevombqwwmd`:
   ```sql
   select cerebro_ingresar_item('<id-chat>', '<tipo>', '<texto>', '<área>');
   ```
   - `<id-chat>`: `claude-code-AAAA-MM-DD-<tema>`; registrarlo antes en `cerebro_chats` (fuente `Claude Code (nube)`; `ficha_raw` es obligatorio: resumen de 1 o 2 líneas).
   - Devuelve `nuevo` o `duplicado`. Duplicado está bien: suma `veces_visto`.
4. Si algo necesita a Paulo (login, QR, permiso, pegar algo): fila en `cerebro_tareas_paulo` con `link` directo a la pantalla exacta y `origen` = `Claude Code`.
5. Si es un procedimiento repetible (tercera vez que se hace), va también como habilidad en `cerebro_habilidades` (`id` kebab, `nombre`, `descripcion`, `contenido`, `para`).
6. Sin acceso a Supabase: `POST https://electronic.app.n8n.cloud/webhook/entrada` con header `x-clave-puente`, o por MCP de n8n el workflow 14.
7. Informá en una línea: cuántas fichas nuevas, cuántas duplicadas y qué tareas quedaron para Paulo.

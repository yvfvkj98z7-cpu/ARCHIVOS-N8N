---
name: grill-me
description: Interroga un plan de Paulo hasta que no tenga huecos, antes de construir. Usar cuando diga "grill me", "interrogame", "buscale huecos", o cuando un pedido grande (workflow nuevo, app, carga masiva) llegue sin objetivo, corte ni validación claros.
---
# Grill-me (versión Paulo)

Paulo trabaja desde el celular: **las preguntas van todas juntas en un solo mensaje**, numeradas y en múltiple choice. No una por vez.

1. **Antes de preguntar**, buscá la respuesta en el Cerebro (`cerebro_items`, `cerebro_habilidades`, `cerebro_decisiones`, `cerebro_cuentas`) y en `INVENTARIO-N8N.md`. Lo que ya está decidido no se pregunta.
2. Armá el plan con los 5 puntos y marcá cuáles quedaron vacíos:
   - **Qué necesita** (resultado, no el cómo)
   - **A dónde llegar** (qué existe cuando terminó)
   - **Cuándo parar** (límite: qué NO tocar, tope de gasto o de tiempo)
   - **Cómo validar** (prueba concreta que demuestra que anda)
   - **Qué ya existe** (workflow, tabla o skill al que se suma, en vez de crear otro)
3. Mandá **una sola tanda** de hasta 7 preguntas, solo de los huecos reales. Cada una con 2 a 4 opciones, la recomendada primero, y "otra".
4. Mientras Paulo contesta, avanzá con todo lo que no depende de las respuestas.
5. Con las respuestas, repetí la tanda solo si quedó un hueco que cambia lo que se construye. Máximo 2 tandas.
6. Cerrá con el plan en 5 líneas y construí. Las decisiones nuevas se guardan en el Cerebro (skill `cerebrooo`).

No preguntes: gustos menores, nombres, ni nada reversible. Eso se decide y se informa en una línea.

# Capas del CLAUDE.md

Claude Code lee el `CLAUDE.md` de la carpeta donde se abre y el de cada carpeta padre. Las carpetas hermanas no se ven entre sí.

| Capa | Archivo | Qué lleva |
|---|---|---|
| Global | `~/.claude/CLAUDE.md` (copiar `capas/CLAUDE.global.md`) y, en el celular, Preferencias de claude.ai | Cómo trabajar con Paulo, en cualquier proyecto |
| Proyecto | `CLAUDE.md` (raíz) | Cerebro Central: piezas, reglas, agentes |
| Área / cliente | `areas/<área>/CLAUDE.md` | Lo que vale solo para Electronic, MGS, contenido o un cliente |

Estructura para la PC (cuando se use):
```
Developer/
  software/      proyectos propios (este repo, Gestión)
  tools/         utilidades y scripts
  playground/    pruebas descartables
  clientes/      un cliente por carpeta, cada uno con su CLAUDE.md
```
Skills: las del proyecto viven en `.claude/skills/`; las de `~/.claude/skills/` valen en todos lados.

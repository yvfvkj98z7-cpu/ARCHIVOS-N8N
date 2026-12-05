# MCP vs CLI · conectores de Paulo (05/12/2026)

Un MCP conectado gasta contexto en cada sesión aunque no se use. Un CLI o una skill se cargan solo cuando hacen falta.

## Dejar conectados (se usan en el Cerebro)
| Conector | Para qué |
|---|---|
| n8n (`app`) | Construir y revisar workflows y agentes |
| Supabase | Cerebro Central |
| Google Drive · Gmail | Entradas y archivos |
| Electronic Home · Gestión privada | App de Gestión |
| Floot · Netlify | Panel de ventas y sitios |

## Conectar solo cuando se use
Canva, Higgsfield y Descript (contenido) · Lovable y Replit (apps) · Microsoft 365 · Slack · Asana · GitBook.

## Sacar (no tienen que ver con el negocio)
Plugins `bio-research`, `datarobot-agent-skills`, `sales`, `marketing`, `data` y `productivity`: suman unos 100 skills y más de 40 servidores, la mayoría sin conexión, que se cargan en cada sesión.

## Ya resuelto por CLI (no hace falta MCP)
GitHub → `gh` · navegador → Playwright · archivos → git.

## La regla en tres preguntas (de la clase)
1. ¿Tiene CLI? → CLI.
2. ¿No, pero tiene MCP o conector? → conectarlo y desconectarlo cuando no se use.
3. ¿Tampoco? → por su API, con la clave en los secretos del entorno (nunca en el chat). Acá eso es el Puente: `/webhook/puente`.

Si tiene los dos: CLI para hacer, MCP para ver y consultar.
Señal de alarma: si `/context` arranca arriba de 30 % sin haber escrito nada, sobran MCP.

## Kit de la clase
Marketplace `Carlos-Dominguez-faber/kit-arma-tu-claude-code` (mod `medidor-contexto` y skill `grill-me`). El mod pide la app de escritorio y Claude Code 2.1.295 o más nuevo; desde el celular no se ve. La `grill-me` de este repo es la versión propia: preguntas juntas en vez de una por vez.

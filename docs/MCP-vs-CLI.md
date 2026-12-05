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

Regla: antes de sumar un MCP, ver si un webhook del Puente (`/webhook/puente`), una skill o un CLI lo resuelve.

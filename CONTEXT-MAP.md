# Context map

This repo holds more than one app. Each context keeps its own glossary (`CONTEXT.md`) and decisions (`docs/adr/`). Files are created when terms or decisions are first settled, so some may not exist yet.

| Context | Folder | Glossary | Decisions |
| --- | --- | --- | --- |
| InnerWorld | `innerworld/` | `innerworld/CONTEXT.md` | `innerworld/docs/adr/` |
| Café site | repo root (`app.py`, `index.html`) | (none yet) | `docs/adr/` |

System-wide decisions (shared Supabase project, hosting) live in `docs/adr/` at the root.

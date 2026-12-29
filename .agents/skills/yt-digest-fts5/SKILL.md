---
name: yt-digest-fts5
description: Verifica el flujo oEmbed previo a Gemini, la integridad SQLite WAL+FTS5 de data/digests.db y las pruebas Python en youtube-digest-videos-mcp.
---

# Verificación de flujo `oEmbed` y FTS5

## Pasos
1. Confirma que las entradas de video se validen vía `oEmbed` antes de realizar llamadas a Gemini.
2. Revisa que las migraciones o consultas sobre `data/digests.db` mantengan SQLite `WAL` y la tabla virtual `FTS5` sincronizada.
3. Ejecuta los tests en `tests/` y verifica sintaxis de `server.py`, `cli.py` y `yt_digester/`.

## Checklist de verificación
- [ ] Validación `oEmbed` previa a Gemini garantizada.
- [ ] SQLite `WAL` + `FTS5` consistente en `data/digests.db`.
- [ ] Tests Python en verde.

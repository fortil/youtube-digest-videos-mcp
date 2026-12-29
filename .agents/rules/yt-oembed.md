# Validación `oEmbed` y almacenamiento FTS5 en `youtube-digest-videos-mcp`

- Valida siempre la accesibilidad y privacidad del video vía `oEmbed` antes de invocar la cadena de Gemini.
- Mantén la base de datos `data/digests.db` en modo SQLite `WAL` con índice `FTS5` consistente para búsquedas y caché.
- No versiones `data/digests.db` ni credenciales de API.

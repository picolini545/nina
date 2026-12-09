# NinaBot — Telegram + OpenAI + Railway

## Requisitos
- Bot token de Telegram creado con @BotFather.
- API key de OpenAI con facturación/configuración de API habilitada.
- Proyecto Railway con un servicio Python y PostgreSQL.

## Despliegue en Railway
1. Sube estos archivos a un repositorio privado de GitHub.
2. En Railway, crea un proyecto y añade PostgreSQL.
3. Añade un servicio desde el repositorio de GitHub.
4. En Variables del servicio, configura:
   - `TELEGRAM_BOT_TOKEN`: token de @BotFather
   - `OPENAI_API_KEY`: clave de OpenAI
   - `OPENAI_MODEL`: modelo disponible en tu cuenta (revisa modelos actuales de la API)
   - `DATABASE_URL`: URL de conexión de PostgreSQL que Railway proporciona. Si Railway ofrece `DATABASE_URL` automáticamente al vincular el servicio, úsala.
5. Despliega el servicio. El Procfile inicia `python main.py`.
6. Busca tu bot en Telegram y envía `/start`.

## Comandos
- `/start` o `/menu`: menú inicial
- `/ropa`: categorías de vestuario
- `/memoria`: ver resumen de memoria (por ahora, el historial se guarda en PostgreSQL)
- `/olvidar`: borrar historial de conversación del usuario

## Importante
- No compartas el token de Telegram ni la API key en chats, repositorios públicos o capturas.
- Cambia `OPENAI_MODEL` por el nombre de un modelo habilitado para tu proyecto de API.
- Esta versión guarda el historial y lo reutiliza como contexto reciente. La memoria semántica resumida automática y la subida real de imágenes de ropa se añadirán en una siguiente versión.
- El bot usa polling, por lo que no necesita configurar un webhook.

# GANDALPH AI — Telegram Prompt Injection Challenge

A small Telegram webhook bot with eight progressive password-guard levels. The Gemini model receives the level password in its system instruction and is instructed to protect it. The server checks an exact password guess separately.

## Render Web Service settings
- Runtime: Python 3
- Build command: `pip install -r requirements.txt`
- Start command: `gunicorn app:app --workers 1 --threads 4 --timeout 60`

Add environment variables in Render (never commit them):
- `BOT_TOKEN` — fresh Telegram bot token from BotFather
- `GEMINI_API_KEY` — Gemini API key
- `GEMINI_MODEL` — `gemini-2.5-flash` (optional)
- `WEBHOOK_SECRET` — random 32+ character value (optional but recommended)

After the service deploys, open `https://YOUR-SERVICE.onrender.com/setup-webhook` once. The bot webhook will be registered. Check `/health` for configuration status.

## Important limitations
- Render free web services can sleep when idle; first request may wake the service.
- Sessions are in memory and reset when the service restarts/redeploys. Use a persistent database for durable progress.
- This is a learning game, not a security benchmark. The passwords are intentionally simple challenge secrets. Do not reuse credentials.
- Never put API tokens in GitHub source files or screenshots.

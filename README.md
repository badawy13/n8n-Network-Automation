# n8n Network Automation on GitHub Codespaces

Ready-to-run n8n + Postgres environment via Docker Compose, set up as a devcontainer for Codespaces. Includes a sample workflow that pings network devices (Cairo HQ / Alexandria / Giza) every 5 min and sends a Telegram alert if one goes down.

## Setup

1. Push these files to a new GitHub repo (same folder structure).
2. **Code → Codespaces → Create codespace on main** — this builds the container, copies `.env` from `.env.example`, and runs `docker compose up -d` automatically. Port 5678 opens in your browser.
3. Edit `.env` before using n8n:
   - Set `POSTGRES_PASSWORD`, `N8N_BASIC_AUTH_USER/PASSWORD`
   - Generate `N8N_ENCRYPTION_KEY`: `openssl rand -hex 32`
   - Then: `docker compose down && docker compose up -d`
4. For real webhooks, make port 5678 **Public** in the Ports tab, and update `N8N_HOST` / `N8N_EDITOR_BASE_URL` / `WEBHOOK_URL` in `.env` to your Codespace URL (`https://<name>-5678.app.github.dev`).
5. In n8n: **Workflows → Import from File** → `workflows/network-uptime-monitor.json`. Replace the sample IPs with your real ones, add a Telegram credential, and set `TELEGRAM_CHAT_ID`.

## Notes
- Versions pinned + Postgres healthcheck → no race-condition startup errors.
- `n8n_data` / `postgres_data` volumes persist across restarts.
- `.env` is gitignored — never commit real passwords.

## Next up (on request)
Netmiko-style SSH workflow for real Cisco device polling, historical logging, Email/Slack alerts.
# Hermes Agent

Official repository: https://github.com/NousResearch/hermes-agent

## Setup Notes

1. Start the container:
   ```sh
   docker compose up -d
   ```
2. Run initial interactive setup (or add your LLM provider API keys to `/volume1/docker/hermes-agent/data/.env`):
   ```sh
   docker compose exec hermes-agent hermes setup
   ```
3. Open the dashboard at `http://<nas-ip>:9119`.

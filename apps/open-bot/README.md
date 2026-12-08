# OpenBot (`open.bot` by CopilotKit)

Official repository: https://github.com/CopilotKit/OpenBot

## Setup Notes

1. Start the container:
   ```sh
   docker compose up -d
   ```
2. Open the Web UI at `http://<nas-ip>:3010` (CopilotKit runtime/API on port `3001`).
3. For the full multi-container stack (PostgreSQL, `agent-computer`, `supervisor`, `agent-langgraph-agui`), use the official `docker-compose.yml` from https://github.com/CopilotKit/OpenBot.

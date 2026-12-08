# OpenClaw

Official repository: https://github.com/openclaw/openclaw

## Setup Notes

1. Set a strong `OPENCLAW_GATEWAY_TOKEN` in your `.env` file before starting.
2. Start the container:
   ```sh
   OPENCLAW_GATEWAY_TOKEN=your-secret-token docker compose up -d
   ```
3. Open the Gateway / Web UI at `http://<nas-ip>:18789`.

# Space Catalog

Custom Docker app catalog repository designed for **App Space** (`app-space`).

## Categories

Apps in `catalog.json` follow the canonical App Space categories:
- `AI & Machine Learning`
- `Media`
- `Download`
- `Smart Home`
- `Network`
- `Productivity`
- `Development`
- `Database`
- `Utilities`

## Included Apps

| App | Category | Type | Source |
| --- | --- | --- | --- |
| **OpenBot** (`openbot.run`) | `AI & Machine Learning` | Single container (`ghcr.io/nightly-labs/openbot:latest`) | [nightly-labs/openbot](https://github.com/nightly-labs/openbot) |
| **Rakazo** (`rakazo.com`) | `AI & Machine Learning` | Multi-container stack (`postgres`, `api`, `worker`, `supervisor`, `web`) | [elie222/rakazo](https://github.com/elie222/rakazo) |
| **Hermes Agent** | `AI & Machine Learning` | Single container (`nousresearch/hermes-agent:latest`) | [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) |
| **OpenClaw** | `AI & Machine Learning` | Single container (`ghcr.io/openclaw/openclaw:latest`) | [openclaw/openclaw](https://github.com/openclaw/openclaw) |
| **OpenBot** (`open.bot` / CopilotKit) | `AI & Machine Learning` | Multi-container stack (`ghcr.io/copilotkit/openbot:latest`) | [CopilotKit/OpenBot](https://github.com/CopilotKit/OpenBot) |
| **Tailscale** | `Network` | Host-network VPN (`tailscale/tailscale:latest`) | [tailscale.com](https://tailscale.com/kb/1282/docker/) |

## Usage with App Space

1. Push this repository to GitHub (e.g., `https://github.com/<your-username>/space-catalog`).
2. Open **App Space** → **Repositories / Settings**.
3. Add the raw `catalog.json` URL:
   ```text
   https://raw.githubusercontent.com/<your-username>/space-catalog/main/catalog.json
   ```

> [!NOTE]
> **Multi-container apps (such as Rakazo):**
> App Space custom repository entries (`catalog.json`) map to a single container image template. For full multi-service stacks that require Postgres, worker queues, or generated `.env` secrets, use the Compose files under `apps/<app>/` with App Space **Compose Import** or `docker compose`.

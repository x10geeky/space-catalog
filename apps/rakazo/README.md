# Rakazo (`rakazo.com`)

Official repository: https://github.com/elie222/rakazo

## Setup Notes

Rakazo runs as a multi-container stack (`postgres`, `api`, `worker`, `supervisor`, `web`) with generated `.env` secrets (`POSTGRES_APP_PASSWORD`, `SCREEN_PROXY_SECRET`, `ENCRYPTION_KEY`, etc.).

To install the complete stack on your NAS/server:

```sh
mkdir -p /volume1/docker/rakazo && cd /volume1/docker/rakazo
curl -fsSLO https://raw.githubusercontent.com/elie222/rakazo/main/infra/compose/install-images.sh
bash install-images.sh
```

Once started, open `http://<nas-ip>:5173` to create your owner account and configure your LLM provider.

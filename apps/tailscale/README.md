# Tailscale

Official documentation: https://tailscale.com/kb/1282/docker/

## Setup Notes

1. Start the container with `NET_ADMIN`, `NET_RAW`, and `/dev/net/tun` access:
   ```sh
   docker compose up -d
   ```
2. Authenticate Tailscale interactively via terminal (or set `TS_AUTHKEY` in your `.env` / App Space environment):
   ```sh
   docker compose exec tailscale tailscale up
   ```
3. To advertise your NAS LAN subnet (optional), add `TS_ROUTES=192.168.1.0/24` to `environment`.

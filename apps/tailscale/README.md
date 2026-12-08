# Tailscale

Official documentation: https://tailscale.com/kb/1282/docker/

## Setup Notes

1. Generate an auth key in the Tailscale admin console (`tskey-auth-...`) or authenticate interactively after starting.
2. Start the container with `NET_ADMIN`, `NET_RAW`, and `/dev/net/tun` access:
   ```sh
   TS_AUTHKEY=tskey-auth-your-key docker compose up -d
   ```
3. To advertise your NAS LAN subnet (optional), add `TS_ROUTES=192.168.1.0/24` to `environment`.

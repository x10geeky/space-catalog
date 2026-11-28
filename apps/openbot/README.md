# OpenBot (`openbot.run`)

Official repository: https://github.com/nightly-labs/openbot

## Setup Notes

1. Download the `seccomp.json` profile required by OpenBot's sandboxed browser:
   ```sh
   curl -fsSLO https://raw.githubusercontent.com/nightly-labs/openbot/main/docker/seccomp.json
   ```
2. Start the container:
   ```sh
   docker compose up -d
   ```
3. Link the container to your OpenBot account:
   ```sh
   docker compose exec openbot openbot login
   ```

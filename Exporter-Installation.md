Bullet-Points:
* Contents of the folder `server/` MUST be placed at `/opt/fritzbox_exporter`
* * Otherwise the configuration files are missing and the container wont start.
* If youre using Cable instead of DSL:
* * Delete or rename the `/opt/fritzbox_exporter/data/config/metrics-lua.json`
* * Rename the `/opt/fritzbox_exporter/data/config/metrics-lua_cable.json` to `/opt/fritzbox_exporter/data/config/metrics-luae.json`
* First, run: `docker compose up`
* * There you see the current output of the container, to see if there comes any big error
* After the installation is done, you can stop the container by Pressing `STRG + C` once.
* From now on, you can start this container with `docker-compose up -d`
* The exporter is reachable under the port `9042`
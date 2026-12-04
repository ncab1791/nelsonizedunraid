# nelsonizedunraid

Unraid Docker templates (XML) for apps that don't have a good Community Applications template.

## Using these templates on Unraid

Unraid 6.10 and later no longer has a "Template Repositories" box, so you copy the XMLs onto the flash drive instead.

1. Open a terminal (the `>_` icon at the top right of the Unraid web UI) and paste:

   ```bash
   cd /boot/config/plugins/dockerMan/templates-user && \
   for f in project-nomad:nomad_admin nomad-mysql:nomad-mysql nomad-redis:nomad-redis \
            nomad-dozzle:nomad_dozzle nomad-disk-collector:nomad_disk_collector \
         textymcspeechy:textymcspeechy-piper chorequest:chorequest; do
     wget -q -O "my-${f#*:}.xml" "https://raw.githubusercontent.com/ncab1791/nelsonizedunraid/main/templates/${f%%:*}.xml" \
       && echo "got ${f#*:}"
   done
   ```

2. Go to **Docker → Add Container**, open the **Template** dropdown, and pick the template under **User templates**.

Re-run the command to pull updated templates. It overwrites the saved template, not your running container, so re-check your settings before you apply.

## Templates

| Template | Container name | What it is |
|---|---|---|
| [`project-nomad.xml`](templates/project-nomad.xml) | `nomad_admin` | Project N.O.M.A.D. Command Center (required) |
| [`nomad-mysql.xml`](templates/nomad-mysql.xml) | `nomad-mysql` | MySQL 8.0 for NOMAD (required) |
| [`nomad-redis.xml`](templates/nomad-redis.xml) | `nomad-redis` | Redis 7 for NOMAD (required) |
| [`nomad-dozzle.xml`](templates/nomad-dozzle.xml) | `nomad_dozzle` | Log viewer for NOMAD (optional) |
| [`nomad-disk-collector.xml`](templates/nomad-disk-collector.xml) | `nomad_disk_collector` | Disk-usage info for NOMAD's UI (optional) |
| [`textymcspeechy.xml`](templates/textymcspeechy.xml) | `textymcspeechy-piper` | Piper engine for TextyMcSpeechy voice training (NVIDIA GPU) |
| [`chorequest.xml`](templates/chorequest.xml) | `chorequest` | Chore Quest server for the kid and parent chore apps |

---

## Project N.O.M.A.D. on Unraid

[Project N.O.M.A.D.](https://github.com/crosstalk-solutions/project-nomad) is an offline knowledge and education server. Upstream ships it as a Docker Compose stack. These templates split that stack into separate Unraid containers.

### Install order

1. **Create the network.** Open the Unraid terminal and run:

   ```bash
   docker network create project-nomad_default
   ```

   Then go to **Settings → Docker**, stop Docker, set **Preserve user defined networks** to **Yes**, and start Docker again. Without this setting, the network is gone after a reboot.

   The name must be exactly `project-nomad_default`, because NOMAD attaches every app it installs (Kiwix, Ollama, Kolibri and others) to that network.

2. **Install `nomad-mysql`.** Set `MYSQL_ROOT_PASSWORD` and `MYSQL_PASSWORD`.
3. **Install `nomad-redis`.** No settings are needed.
4. **Install `nomad_admin`** (`project-nomad.xml`). Fill in:
   - `URL`: the address you'll open it at, e.g. `http://192.168.1.10:8080`
   - `APP_KEY`: at least 16 characters. Generate one with `openssl rand -hex 32`
   - `DB_PASSWORD`: the same value as `MYSQL_PASSWORD` from step 2
5. *(Optional)* Install `nomad_dozzle` and `nomad_disk_collector`.
6. Open `http://<unraid-ip>:8080`.

Under **Docker**, unlock the container list and drag `nomad-mysql` and `nomad-redis` above `nomad_admin` so they autostart first. If `nomad_admin` starts before the database is ready, the `--restart=unless-stopped` setting makes it retry.

### Rules that matter

- **Keep the container name `nomad_admin`.** The app finds its own container by that name to work out where its storage is.
- **MySQL and Redis names use hyphens (`nomad-mysql`, `nomad-redis`), not underscores.** The app rejects `DB_HOST` and `REDIS_HOST` values that contain underscores, so the upstream names `nomad_mysql` and `nomad_redis` won't work as hostnames.
- **Use one storage path everywhere.** The default is `/mnt/user/appdata/project-nomad/storage`. If you change it, change it to the same value (case-sensitive) in:
  - the `Storage` path in `nomad_admin`
  - `NOMAD_STORAGE_PATH` in `nomad_admin`
  - the `Storage` path in `nomad_disk_collector`

  Apps installed from the Command Center store their data under this folder too. ZIM libraries and AI models can be tens of GB, so point it at a share with room.
- **There is no login.** Keep it on your LAN. Don't port-forward it.

### Differences from the upstream Compose file

- **The `updater` sidecar is left out.** It rewrites upstream's `compose.yml`, which doesn't exist on Unraid. Update `nomad_admin` from the Docker tab (**Check for Updates**) instead. The in-app update button won't work.
- The `nomad-update-shared` named volume is replaced with a bind mount under appdata.
- Restart policy and health checks are set with `ExtraParams`.

### Apps NOMAD installs

When you install something from the Supply Depot, NOMAD creates that container itself through the Docker socket. Those containers show up in the Unraid Docker tab, but they have no Unraid template, so manage and update them from the NOMAD UI.

---

## TextyMcSpeechy on Unraid

[TextyMcSpeechy](https://github.com/domesticatedviking/TextyMcSpeechy) trains custom [Piper](https://github.com/rhasspy/piper) text-to-speech voices. It is **not a web app**: you drive it with shell scripts in a terminal, and those scripts send the heavy work to the `textymcspeechy-piper` container with `docker exec`. On Unraid that means you run the scripts in the Unraid terminal and keep the container running from this template.

### Requirements

- An NVIDIA GPU, with the **Nvidia Driver** plugin installed from the Apps tab.
- About 15 GB for the image and base files, and 50 GB or more free for checkpoints.
- On the Unraid host, the training scripts call `tmux`, `bc` and `inotifywait`. Check with:

  ```bash
  which tmux bc inotifywait
  ```

  If one is missing, the training scripts will fail at the step that uses it. Unraid has no `apt`, so you'd have to add the tool another way.

### Setup

1. **Download TextyMcSpeechy onto the server.** In the Unraid terminal:

   ```bash
   cd /mnt/user/appdata
   wget -qO- https://github.com/domesticatedviking/TextyMcSpeechy/archive/refs/heads/main.tar.gz | tar xz
   mv TextyMcSpeechy-main TextyMcSpeechy
   cd TextyMcSpeechy
   find . -name "*.sh" -exec chmod +x {} +
   ```

   Skip upstream's `setup.sh`. It uses `apt-get`, which Unraid doesn't have.

2. **Point the start script at the Unraid container.** Upstream's `run_container.sh` checks for the toolkit with `dpkg` and then runs its own `docker run`. Neither works here, so replace it:

   ```bash
   cat > /mnt/user/appdata/TextyMcSpeechy/run_container.sh <<'EOF'
   #!/bin/bash
   # Unraid: the container is managed by the Docker tab; just make sure it's running.
   docker start textymcspeechy-piper >/dev/null && echo "textymcspeechy-piper is running"
   tts_dojo/ESPEAK_RULES/automated_espeak_rules.sh
   EOF
   ```

3. **Install the template** (`textymcspeechy-piper` under User templates). Keep the container name exactly `textymcspeechy-piper`. Leave **TTS Dojo** at `/mnt/user/appdata/TextyMcSpeechy/tts_dojo`, or change it to wherever you put the folder in step 1. The first start pulls about 6 GB.

### Training a voice

Follow upstream's [quick start guide](https://github.com/domesticatedviking/TextyMcSpeechy/blob/main/quick_start_guide.md), with one change. `create_dataset.sh` needs `ffmpeg`, which Unraid lacks but the container has, so run that step inside the container:

```bash
docker exec -it -w /app/tts_dojo/DATASETS textymcspeechy-piper ./create_dataset.sh your_voice_folder
```

Run everything else (`download_defaults.sh`, `newdojo.sh`, `run_training.sh`) from the Unraid terminal as the guide says. Training runs inside `tmux`, so it keeps going if you close the browser terminal; reattach with `tmux attach`.

While training runs, TensorBoard is at `http://<unraid-ip>:6006`. Finished voices are written to `tts_dojo/<name>_dojo/tts_voices`.

### Notes

- The container runs as root, matching the Unraid terminal, so files the scripts and the container create don't fight over permissions. If you browse the folder over SMB and can't edit files, run **Tools → New Permissions** on the appdata share.
- The `tts.sh` voice tester plays audio with `aplay`, which won't work on a headless server. Copy the generated `.wav` off the server to listen.

---

## Chore Quest on Unraid

Chore Quest is a chore game for kids: chores earn stars, stars grow a pet dragon and buy prizes. It has three parts: a kid Android app, a parent Android app, and this server, which keeps everything in one place and sends live updates and notifications to both apps.

There's no published image. The template runs the stock `node:22-alpine` image and loads the server files from appdata, so there's nothing to build.

### Setup

1. **Copy the server files.** From the Chore Quest download (`ChoreQuest-server-and-source.zip`), copy the `server` and `web` folders into `/mnt/user/appdata/chorequest/app`. Over SMB, that's the `appdata` share. From the Unraid terminal, after copying the zip to the `appdata` share:

   ```bash
   cd /mnt/user/appdata
   unzip -o ChoreQuest-server-and-source.zip 'chorequest/server/*' 'chorequest/web/*'
   mkdir -p chorequest/app && cp -r chorequest/server chorequest/web chorequest/app/ \
     && rm -rf chorequest/server chorequest/web
   ls chorequest/app/server/server.js chorequest/app/web
   ```

   The `ls` should show `server.js` and `dragon.js  kid.html  parent.html`.

2. **Install the template** (`chorequest` under User templates). Set `PARENT_PASSWORD`. You don't need to set a time zone: Unraid passes its own `TZ` to the container, and the chore day rolls over at midnight in that zone.
3. Open `http://<unraid-ip>:8787/api/health`. It should answer `{"ok":true,...}`.
4. **Parent app:** sign in with `<unraid-ip>:8787` and the password. Then go to Settings → **Connect a kid device** to get a 6-digit code for the kid app.

### Notes

- **Data:** everything is in `/mnt/user/appdata/chorequest/data/state.json`. Back up that folder.
- **Updating:** replace the files in `app/server` and `app/web` and restart the container. **Check for Updates** only updates Node itself.
- **Away from home:** the parent app gets notifications over a live connection to this server, so your phone has to reach it. Use a VPN (Tailscale, WireGuard), or a reverse proxy with HTTPS and buffering off. In nginx / Nginx Proxy Manager that's `proxy_buffering off;`.
- **ntfy (optional):** set `NTFY_URL` under advanced settings to also post alerts to an ntfy topic.

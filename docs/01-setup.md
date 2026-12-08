# 1 – Install Zammad with Docker

Zammad provides an official Docker Compose stack. I used it unchanged instead of writing my own, because that's what you would do in a real company: use the supported deployment.

**What I ran:** Docker Desktop on my Windows 11 laptop (WSL2 backend), Zammad 7.3. The lab VMs are shut down while Zammad runs, to free RAM.

## Requirements
- Windows 10/11 with WSL2, **16 GB RAM** recommended (the stack needs about 4 GB; Elasticsearch alone uses 1–2 GB)
- Docker Desktop (free for personal use)

## Install Docker Desktop
```powershell
winget install Docker.DockerDesktop    # admin PowerShell, then restart
docker --version
docker run hello-world                 # "Hello from Docker!"
```
Docker Desktop › Settings › General › **Start Docker Desktop when you sign in**, so Zammad comes back after a reboot.

## Start Zammad
```powershell
mkdir C:\Portfolio\tools -Force
cd C:\Portfolio\tools
git clone https://github.com/zammad/zammad-docker-compose.git
cd zammad-docker-compose
docker compose up -d
docker compose ps -a
```
First start: 5–10 minutes. Ready when every service is **running/healthy** and `zammad-init` shows **Exited (0)**. It is a one-time setup job.

| Container | Role |
|---|---|
| nginx | Web front end, the only exposed port (`8080`) |
| railsserver | Zammad application |
| postgresql | Database |
| elasticsearch | Search |
| redis, memcached | Caching and sessions |
| scheduler | Background jobs: SLA timers, triggers, auto-close |
| websocket | Live updates in the browser |
| backup | Scheduled database + attachment backups |
| init | One-time database setup |

Open **http://127.0.0.1:8080** and run the setup wizard: organisation *Northwind Handel GmbH*, admin account, system URL `http://localhost:8080`. E-mail channel skipped.

## Daily use
```powershell
# Start (if the containers didn't start with Docker Desktop)
docker ps -a --filter "name=zammad" --format "{{.Names}}" | Where-Object { $_ -notlike "*init*" } | ForEach-Object { docker start $_ }
# Stop (frees the RAM, data is kept)
docker ps --filter "name=zammad" --format "{{.Names}}" | ForEach-Object { docker stop $_ }
# Look inside Zammad from PowerShell (Rails console), e.g. list all tickets
docker exec zammad-docker-compose-zammad-railsserver-1 bundle exec rails r "Ticket.all.each { |t| puts t.number + ' ' + t.title }"
```

## Problems I ran into
| Problem | Cause | Fix |
|---|---|---|
| `docker compose` said "no configuration file provided" | Ran it outside the `zammad-docker-compose` folder | Use the container name with `docker exec` / `docker start`, which works from any folder |
| Page loaded very slowly at first | First visit compiles assets; VMs were using the RAM | Waited, used `127.0.0.1` instead of `localhost`, shut the VMs down |
| `zammad-init` "disappeared" from `docker compose ps` | Finished jobs are hidden by default | `docker compose ps -a` shows it as **Exited (0)** |

## Backup
The stack includes a backup container that writes database + attachments to a volume. It's included in the backup concept of [project 09](https://github.com/BigDougCed/09-linux-monitoring-backup).

## Update
```powershell
cd C:\Portfolio\tools\zammad-docker-compose
git pull; docker compose pull; docker compose up -d
```

## Alternative: Linux server
The same stack runs on Ubuntu Server (for example NW-LNX01 from project 09) with Docker Engine + the Compose plugin. Elasticsearch then needs `vm.max_map_count=262144` in `/etc/sysctl.d/`.

📸 `screenshots/docker-ps.png` (`docker compose ps -a`), `screenshots/zammad-branding.png` (Admin → Settings → Branding, showing the organization name)

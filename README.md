# homelab-compose

A collection of Docker Compose stacks for self-hosted services. Each service lives in its own directory with a `compose.yml` and an `example.env` that documents every configuration variable.

## How to use a stack

1. **Copy the example env file** to a real `.env` in the same directory:
   ```bash
   cd traefik
   cp example.env .env
   ```

2. **Fill in your values** — open `.env` in a text editor and replace the placeholder values (things like `changeme`, `your-secret-key`, `yourdomain.example.com`) with your actual settings. Every variable has a comment explaining what it does.

3. **Start the stack:**
   ```bash
   docker compose up -d
   ```

4. **Check the logs** if something doesn't look right:
   ```bash
   docker compose logs -f
   ```

5. **Stop the stack:**
   ```bash
   docker compose down
   ```

## Prerequisites

- **Docker** with the Compose plugin (v2) installed
- **Two shared Docker networks** that most stacks expect to exist:
  ```bash
  docker network create frontend
  docker network create backend
  ```
  - `frontend` — for services exposed through the reverse proxy (Traefik)
  - `backend` — for internal services like databases that shouldn't be directly reachable

  You only need to create these once per Docker host.

- **Traefik** running if you want automatic HTTPS and subdomain routing. Start it first — the other stacks register themselves with it via Docker labels.

## Stacks

### Reverse proxy & networking

| Directory | What it is |
|-----------|-----------|
| `traefik` | Reverse proxy that handles HTTPS (via Let's Encrypt) and routes traffic to your other services by subdomain. Start this first. |
| `netbird` | WireGuard-based mesh VPN — lets your devices connect to each other securely across the internet without opening firewall ports. |

### Media

| Directory | What it is |
|-----------|-----------|
| `plex-tautulli` | Plex media server + Tautulli (watch history stats and notifications). |
| `jelly-stuffs` | Jellyfin media server + Jellystat (watch history stats). |
| `servarr` | The "arr" stack: Sonarr (TV), Radarr (movies), Prowlarr (indexer manager), and Jackett (indexer proxy). Automates finding and downloading media. |
| `download-clients` | qBittorrent and SABnzbd behind a Gluetun VPN container so all download traffic goes through your VPN. |
| `overseerr` | Request management for Plex — lets users browse and request movies/shows. |
| `seerr` | Jellyseerr — same idea as Overseerr but for Jellyfin. |
| `unmanic` | Automatically converts media files in your library to target codecs/formats (e.g. H.265, Opus). |

### Streaming

| Directory | What it is |
|-----------|-----------|
| `restreamer` | Takes a live video input (RTMP, SRT, webcam, etc.) and restreams it to other destinations or serves it as HLS. |
| `retro-streamer` | Streams RetroArch and Dolphin (GameCube/Wii emulator) over a browser-accessible interface. |
| `wyze-bridge` | Exposes Wyze cameras as RTSP streams so they work with any NVR or HomeKit. |
| `open-speedtest` | Local network speed test server — like fast.com but self-hosted. |

### Monitoring & dashboards

| Directory | What it is |
|-----------|-----------|
| `uptime-kuma` | Monitors your services and websites and alerts you when something goes down. |
| `homepage` | A customizable start page that shows all your services, system stats, and widgets in one place. |
| `librenms` | Full network monitoring via SNMP — tracks bandwidth, device health, and alerting for your network gear. |

### Authentication

| Directory | What it is |
|-----------|-----------|
| `authentik` | Identity provider and SSO — adds login/2FA in front of any service, and provides OAuth2/SAML for apps that support it. |

### Dev & infrastructure

| Directory | What it is |
|-----------|-----------|
| `gitlab` | Self-hosted Git with CI/CD, container registry, and issue tracking. |
| `dockge` | Web UI for managing all your Docker Compose stacks from a browser. |
| `dockhand` | Automation tool for keeping Docker containers up to date and in sync with git. |
| `nexterm` | Web-based SSH and terminal client — connect to your servers from a browser. |
| `networktoolshub` | Browser-based network utility toolkit (ping, traceroute, DNS lookup, etc.). |
| `open-webui` | Web interface for running local LLMs via Ollama. |

### Smart home

| Directory | What it is |
|-----------|-----------|
| `homebridge` | Bridges non-HomeKit smart home devices into Apple HomeKit. |
| `scrypted` | Integrates cameras and smart devices into HomeKit, Google Home, and Alexa with hardware transcoding support. |

### Gaming

| Directory | What it is |
|-----------|-----------|
| `minecraft` | Minecraft Java Edition server (runs Paper by default). |
| `minecraft-bedrock` | Minecraft Bedrock Edition server (for console/mobile players). |

### Virtual machines

| Directory | What it is |
|-----------|-----------|
| `windows11` | Windows 11 running inside Docker — accessible via browser (noVNC) or RDP. |
| `tiny11` | A stripped-down Windows image (Tiny11) in Docker, same access methods as above. |

### Misc

| Directory | What it is |
|-----------|-----------|
| `fileserver` | Simple file server. |
| `rustdesk` | Self-hosted remote desktop server (alternative to TeamViewer/AnyDesk). |
| `tvtv2xmltv` | Fetches TV guide data from TVTV and converts it to XMLTV format for use with Jellyfin, Plex, or a DVR. |

## Repo conventions

- One directory per stack, one `compose.yml` per directory.
- All host paths are set via env vars (nothing hard-coded in the compose files).
- Host ports are set via env vars so you can change them without editing compose files.
- Persistent data is stored under `/docker-data/<stack-name>/` on the host by default — change these paths in your `.env` to match your setup.
- Services that need to be reachable through Traefik are attached to the `frontend` network and have Traefik labels in their compose file.
- Internal services (databases, etc.) are attached to the `backend` network only.

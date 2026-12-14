> [!WARNING]
> **Notice (14 December 2026):** 
> At the moment, only the `:latest` tag is working. The `:latest-alpine` and `:latest-alpine-liberica` tags are not working starting from version `0.9` and above. Slikey mentioned on Twitter that Hytale switched to Java 27, and I am actively working on a fix.

<div align="center" width="100%">

[![GitHub Release](https://img.shields.io/github/v/release/deinfreu/hytale-server-container?style=for-the-badge&logo=github&logoColor=white&color=blue)](https://github.com/deinfreu/hytale-server-container/releases/latest)
![GitHub last commit (branch)](https://img.shields.io/github/last-commit/deinfreu/hytale-server-container/main?display_timestamp=committer&style=for-the-badge&logo=git&logoColor=white)
[![GitHub stars](https://img.shields.io/github/stars/deinfreu/hytale-server-container?style=for-the-badge&color=daaa3f&logo=github&logoColor=white)](https://github.com/deinfreu/hytale-server-container)
![Docker Architecture](https://img.shields.io/badge/architecture-amd64%20%7C%20arm64-2496ED?style=for-the-badge&logo=docker&logoColor=white)
[![Docker Pulls](https://img.shields.io/docker/pulls/deinfreu/hytale-server?style=for-the-badge&label=PULLS&color=2496ED&logo=docker&logoColor=white)](https://hub.docker.com/r/deinfreu/hytale-server)
[![Size (tag)](https://img.shields.io/docker/image-size/deinfreu/hytale-server/latest-alpine-liberica?sort=date&style=for-the-badge&label=SIZE&color=2496ED&logo=docker&logoColor=white)](https://hub.docker.com/layers/deinfreu/hytale-server/latest-alpine-liberica/images/)
[![GitHub license](https://img.shields.io/github/license/deinfreu/hytale-server-container?style=for-the-badge&logo=open-source-initiative&logoColor=white)](https://github.com/deinfreu/hytale-server-container/blob/main/LICENSE)
![GitHub contributors](https://img.shields.io/github/contributors/deinfreu/hytale-server-container?style=for-the-badge&logo=github&logoColor=white)
[![Discord](https://img.shields.io/discord/1458149014808821965?style=for-the-badge&label=Discord&labelColor=5865F2&logo=discord&logoColor=white)](https://discord.gg/M8yrdnHb32)

Simply use the docker run command or docker compose, follow the authentication steps in the terminal, and your server will be ready in seconds. Designed by a community of 10+ contributors, this image prioritizes stability, security, and performance, allowing you to focus on managing your world rather than debugging your environment.

</div>

> [!WARNING]
> **A valid Hytale game license is required for container authorization.**
>
> The image contains no Hytale files (Hytale EULA §3.3 forbids redistributing them). Hypixel's official downloader and the server are fetched at first start with your own account.
>
> On the first launch, the server will display an authentication URL in your terminal. Open this link in your browser, log in with your Hytale account, and follow the instructions to authorize the server.

## Quick start

### Docker run

> [!TIP]
> container image: "alpine-liberica" provides the smallest footprint and fastest startup time.

```bash
docker run \
  --name hytale-server \
  -p 5520:5520/udp \
  -v "hytale-server:/home/container" \
  -v "/etc/machine-id:/etc/machine-id:ro" \
  --restart unless-stopped \
  --stop-timeout 90 \
  deinfreu/hytale-server:latest
```

### Docker compose

> [!IMPORTANT]
> You need to run ```docker compose up``` without the "-d" flag for terminal-based authorization.

```bash
services:
  hytale:
    image: deinfreu/hytale-server:latest
    container_name: hytale-server
    restart: unless-stopped
    stop_grace_period: 90s
    ports:
      - "5520:5520/udp"
    volumes:
      - ./data:/home/container
      - /etc/machine-id:/etc/machine-id:ro
    tty: true
    stdin_open: true
```

### Podman (rootless, systemd)

Hardened rootless setup with Quadlets (no root, no capabilities, read-only rootfs, graceful stop): see [examples/rootless-podman-quadlets](examples/rootless-podman-quadlets/README.md).

For additional deployment configurations, see our [examples](https://github.com/deinfreu/hytale-server-container/tree/main/examples) or refer to the [installation](https://hytale-server-container.com/installation/container_installation/?utm_source=github&utm_medium=social&utm_campaign=github_readme) and [OS-specific](https://hytale-server-container.com/guide/?utm_source=github&utm_medium=social&utm_campaign=github_readme) guides.

## File structure

Once the initial run is complete, your server-files directory will be populated with the following structure:

```
data/
├── Server/
│   ├── .cache/
│   ├── Licenses/
│   ├── logs/
│   ├── mods/
│   ├── telemetry/
│   ├── universe/
│   ├── auth.enc
│   ├── auth.key
│   ├── bans.json
│   ├── config.json
│   ├── config.json.bak
│   ├── HytaleServer.aot.config
│   ├── HytaleServer.jar
│   ├── permissions.json
│   └── whitelist.json
├── .hytale-downloader/            # Hypixel's downloader, fetched on first start
├── .hytale-downloader-credentials.json
├── .hytale-version                # installed server version (e.g. 0.6.8)
└── Assets.zip
```

## Support & Resources

**Support:** 
- OS Specific installation guide at [hytale-server-container.com/guide](https://hytale-server-container.com/guide/?utm_source=github&utm_medium=social&utm_campaign=github_readme).
- Full installation guide available at [hytale-server-container.com/installation](https://hytale-server-container.com/installation/?utm_source=github&utm_medium=social&utm_campaign=github_readme).
- Enviroment variables and more: [hytale-server-container.com/documentation](https://hytale-server-container.com/documentation/?utm_source=github&utm_medium=social&utm_campaign=github_readme).

**Troubleshooting:**
- For frequently asked questions: [hytale-server-container.com/faq](https://hytale-server-container.com/faq/?utm_source=github&utm_medium=social&utm_campaign=github_readme)
- Join our community and ask your question! [Discord Community](https://discord.com/invite/M8yrdnHb32?utm_source=github&utm_medium=social&utm_campaign=github_readme)
- To check what is actively happening to this github repo and what is planned [GitHub Issues](https://github.com/deinfreu/hytale-server-container/issues?utm_source=github&utm_medium=social&utm_campaign=github_readme)

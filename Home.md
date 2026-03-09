# Luminarr Wiki

Welcome to the Luminarr wiki — documentation for the self-hosted movie collection manager.

## Pages

- **[Getting Started](Getting-Started)** — Installation, initial setup, and adding your first movies
- **[Architecture](Architecture)** — Technical reference: project structure, config, API, plugin system, quality model
- **[Security](Security)** — Auth model, secret handling, SSRF protection, security headers
- **[Testing](Testing)** — Test infrastructure, coverage map, and how to write new tests
- **[Radarr API Compatibility](Radarr-API-Compatibility)** — Use Overseerr, Homepage, Home Assistant, and other tools with Luminarr's Radarr v3 API
- **[Migrating from Radarr](Migrating-from-Radarr)** — Settings mapping and differences for Radarr users
- **[Custom Scripts](Custom-Scripts)** — Execute scripts on movie events (grabs, imports, health changes)
- **[Privacy](Privacy)** — What Luminarr does and doesn't do with your data

## Quick Start

```bash
docker run -d \
  --name luminarr \
  -p 8282:8282 \
  -v /path/to/config:/config \
  -v /path/to/movies:/movies \
  ghcr.io/luminarr/luminarr:latest
```

Open `http://localhost:8282`. That's it.

## Links

- [GitHub Repository](https://github.com/luminarr/luminarr)
- [Website](https://luminarr.video)
- [Bug Reports](https://github.com/luminarr/luminarr/issues)

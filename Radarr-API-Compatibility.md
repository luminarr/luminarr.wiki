# Radarr API Compatibility

Luminarr exposes a Radarr v3 compatible API at `/api/v3/`. External tools that
have a "Radarr" integration section — Overseerr, Jellyseerr, Homepage, Home
Assistant, LunaSea, Homarr, and others — can point directly at Luminarr without
any code changes on their side.

---

## Quick Setup

In whatever tool you're configuring:

| Field | Value |
|-------|-------|
| **Hostname / URL** | `http://<luminarr-host>:8282` |
| **API Key** | Your Luminarr API key (Settings → App Settings) |
| **URL Base** | _(leave empty)_ |

That's it. The tool will talk to Luminarr's `/api/v3/` endpoints and get
Radarr-shaped responses back.

---

## Supported Endpoints

### Phase A (current)

These 12 endpoints cover Overseerr/Jellyseerr and Homepage/Home Assistant:

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/api/v3/system/status` | GET | System info (`appName: "Luminarr"`) |
| `/api/v3/movie` | GET | List all movies |
| `/api/v3/movie/{id}` | GET | Get movie by ID |
| `/api/v3/movie/lookup?term=tmdb:{id}` | GET | TMDB/IMDB lookup |
| `/api/v3/movie` | POST | Add a movie |
| `/api/v3/movie/{id}` | PUT | Update movie |
| `/api/v3/movie/{id}` | DELETE | Delete movie |
| `/api/v3/qualityProfile` | GET | List quality profiles |
| `/api/v3/rootfolder` | GET | List root folders (libraries) |
| `/api/v3/tag` | GET | List tags |
| `/api/v3/tag` | POST | Create tag |
| `/api/v3/queue/status` | GET | Queue status |
| `/api/v3/command` | POST | Trigger commands (RssSync, RefreshMovie, MoviesSearch) |

### Authentication

The v3 layer supports all three auth methods:

1. **`X-Api-Key` header** — standard Radarr-style auth
2. **`?apikey=` query parameter** — used by Homepage and Home Assistant
3. **`Sec-Fetch-Site: same-origin`** — browser requests (no key needed)

### ID Mapping

Radarr uses auto-increment integer IDs. Luminarr uses UUIDs internally. The v3
layer maps between them using SQLite's built-in ROWID — every row already has a
stable integer identifier. External tools receive integer IDs and send them back
in subsequent requests transparently.

---

## Tested Integrations

| Tool | Status | Notes |
|------|--------|-------|
| **Overseerr / Jellyseerr** | Works | Movie requests, library sync, quality profiles |
| **Homepage** | Works | Movie count, queue status via Radarr widget |
| **Home Assistant** | Expected to work | Uses same `?apikey=` auth as Homepage |
| **LunaSea** | Expected to work | Uses standard Radarr v3 endpoints |

---

## Limitations

- **Tags** are in-memory only (not persisted). Overseerr creates tags when
  adding movies but doesn't require them to persist across restarts.
- **Movie lookup** requires TMDB connectivity. The `term=` parameter supports
  `tmdb:` and `imdb:` prefixes, plus free-text search.
- **Calendar**, **disk space**, **health**, and **history** endpoints are not
  yet implemented (planned for Phase B).
- **Custom Formats** are not supported — Luminarr uses a different quality model.

---

## Troubleshooting

**Connection test fails in Overseerr/Jellyseerr:**
1. Verify the URL includes the port: `http://luminarr:8282`
2. Verify the API key matches (Settings → App Settings in Luminarr)
3. Check that Luminarr is reachable from the tool's network

**Movies show but can't add:**
- Ensure at least one library and one quality profile exist in Luminarr
- The `rootFolderPath` in the add request must match an existing library's root path

**Queue shows 0 even with active downloads:**
- Queue status counts items from Luminarr's download queue, not directly from
  your download client. Verify your download client is configured in Luminarr.

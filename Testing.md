# Testing

Luminarr uses Go's standard `testing` package with in-memory SQLite databases for fast, isolated tests. Every test run gets its own database — tests never share state.

---

## Running Tests

```bash
# All tests
make test

# Unit tests only (skip integration)
make test/unit

# With race detector (used in CI)
make test/race

# Coverage report
make test/cover    # opens coverage.html
```

---

## Test Infrastructure

### In-Memory SQLite

`testutil.NewTestDB(t)` creates a fresh `:memory:` SQLite database with all migrations applied. Each call returns an independent database, so tests can run in parallel without interference.

```go
q := testutil.NewTestDB(t)
// q is a fully migrated *dbsqlite.Queries — ready to use
```

For tests that need raw SQL access, use `testutil.NewTestDBWithSQL(t)` which also returns the underlying `*sql.DB`.

### Fixtures

`testutil.SeedMovie`, `testutil.SeedLibrary`, `testutil.SeedQualityProfile`, and `testutil.SeedGrabHistory` create prerequisite data with sensible defaults. Use functional options to override specific fields:

```go
m := testutil.SeedMovie(t, q, testutil.WithTMDBID(550), testutil.WithMonitored(false))
```

### HTTP Mocks

Plugin tests use `httptest.NewServer` to simulate external services (Discord, Plex, qBittorrent, etc.). The test server handles the expected API calls and the plugin's HTTP client is replaced with `srv.Client()`.

---

## What's Covered

### Security-Critical (Phase 1)

| Package | Tests | What's verified |
|---|---|---|
| `internal/safedialer` | 41 cases | SSRF blocking for loopback, RFC-1918, link-local, CGNAT, public IPs, boundary cases; both Strict and LAN modes |
| `internal/core/pathutil` | 20 cases | Path traversal rejection, sensitive directory blocking, empty/relative path rejection |
| `internal/events` | 6 tests | Event delivery, multi-subscriber fan-out, panic recovery, context isolation |

### Core Services (Phase 2)

| Package | Tests | What's verified |
|---|---|---|
| `internal/core/notification` | 15 tests | Full CRUD lifecycle, test dispatch, ErrNotFound, nil settings default, all 8 event type messages |
| `internal/core/health` | 12 tests | `formatBytes` output, `joinIssues` formatting, overall status aggregation (healthy/degraded/unhealthy) |
| `internal/core/stats` | 14 tests | Collection stats, quality distribution, storage totals/snapshots, decade distribution, library growth, genre distribution, snapshot pruning |
| `internal/core/movie` | 20+ tests | Add/Get/List/Delete, duplicate detection, degraded mode, file management, wanted/cutoff-unmet |
| `internal/core/downloader` | 14 tests | CRUD, test/add, priority ordering, unknown kind rejection |

### Plugins (Phase 3)

| Plugin | Tests | What's verified |
|---|---|---|
| `plugins/notifications/discord` | 4 tests | Notify payload, error handling, default username, color mapping per event type |
| `plugins/notifications/slack` | 4 tests | Notify payload, error handling, defaults, color mapping |
| `plugins/notifications/webhook` | 4 tests | Notify with custom headers/method, error handling, default method |
| `plugins/notifications/email` | 5 tests | RFC 5322 message building, multi-recipient, CRLF injection prevention, port defaults |
| `plugins/notifications/gotify` | 4 tests | Notify, error handling, test event, URL trailing slash |
| `plugins/notifications/ntfy` | 4 tests | Notify, priority mapping, error handling |
| `plugins/notifications/telegram` | 3 tests | Notify, error handling, markdown formatting |
| `plugins/notifications/pushover` | 3 tests | Notify, error handling, priority |
| `plugins/notifications/command` | 5 tests | Script execution, stdin JSON, env vars, timeout, path traversal rejection |
| `plugins/downloaders/qbittorrent` | 6 tests | Login, add torrent, status mapping, queue listing |
| `plugins/downloaders/deluge` | 6 tests | JSON-RPC auth, status, queue, magnet add, remove, state mapping |
| `plugins/downloaders/transmission` | 4 tests | RPC auth, add, status |
| `plugins/downloaders/sabnzbd` | 4 tests | API key auth, add NZB, queue |
| `plugins/downloaders/nzbget` | 4 tests | XML-RPC, add, status |
| `plugins/indexers/torznab` | 5 tests | XML search parsing, caps, test |
| `plugins/indexers/newznab` | 5 tests | XML search parsing, caps, test |
| `plugins/mediaservers/plex` | 6 tests | Auth, refresh, sections, movie listing, TMDB ID extraction (new + legacy agent) |
| `plugins/mediaservers/emby` | 4 tests | Auth, refresh, API key validation |
| `plugins/mediaservers/jellyfin` | 4 tests | Auth, refresh, X-Emby-Token header |

### Integration & Other

| Package | Tests | What's verified |
|---|---|---|
| `internal/api` | Integration tests | API endpoint handler integration with full DB |
| `internal/config` | 4 tests | Config loading, API key generation, YAML persistence |
| `internal/core/quality` | Tests | Quality comparison, preset resolution |
| `internal/core/renamer` | Tests | Token replacement, path sanitization |
| `internal/core/mediainfo` | Tests | ffprobe output parsing |
| `internal/testutil` | Tests | Test infrastructure self-test |

---

## Writing New Tests

1. Use `testutil.NewTestDB(t)` for any test that touches the database.
2. Use `httptest.NewServer` for any test that makes HTTP calls.
3. Follow the table-driven test pattern for input/output variations.
4. Use internal (same-package) tests for unexported helpers (e.g., `formatBytes`).
5. Use external (`_test` package) tests for service-level tests to verify the public API.
6. Run `make check` before pushing — it runs both Go lint and TypeScript type-checking.

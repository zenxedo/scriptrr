# scriptrr

scriptrr is a small single-container app for running plain `.py` and `.sh` scripts from
a directory on disk. It adds a web dashboard, cron scheduling, run status and logs, and
per-script metadata (description, tags, arguments, safety tier, expiry/retirement).
Scripts stay ordinary files and can still be run outside scriptrr.

![scriptrr dashboard](docs/img/dashboard.png)

## Surfaces

- **Dashboard** at `/v2/dashboard` (`/` redirects there): list, search, run, stop,
  edit, create/upload, and schedule scripts; view live output, per-script logs, recent
  logs, and non-script files in the scripts directory.
- **Agent interface**: a JSON REST API under `/api/v1` and an MCP server at `/mcp`.
  Both expose the same scripts and metadata and enforce the safety tiers below.

## What it does

- Lists every `.py` / `.sh` file in `/app/scripts`.
- Runs scripts on demand or on a cron schedule. A background check refreshes
  APScheduler from SQLite every 15 seconds, and `GET /api/v1/scripts` also checks for
  drift, so edits made directly in SQLite take effect without a restart.
- Streams live output while a run is in progress, keeps a per-script log at
  `logs/<script>.log`, and moves the previous log to `logs/archive/` before each run.
- Records the last run's status, exit code, duration, and trigger (`schedule`,
  `manual`, or `agent`); the UI shows trigger and duration under *Last Run*.
- Per-script metadata: description, tags, default arguments, starred flag, safety tier,
  optional expiry date, retirement state, and retirement reason.
- Edit in place (including rename), arguments with saved defaults, descriptions, tags,
  starring, search, upload, and create-from-dashboard.
- Dashboard filter pills: Active, Green-light, Cautious, Scheduled, Failing,
  Nudges/Retired, Helpers, and All. The default Active view hides helpers and retired
  scripts; a star button filters to starred scripts.

## Safety tiers

Each script has a `safety` field:

| Tier | Meaning | Agent behaviour |
|---|---|---|
| `green` | read-only, tag-only, or dry-run by default | run freely |
| `cautious` | mutates, moves, or deletes real data | ask the human, then pass `confirm_cautious=true`, or use `--dry-run` |
| `helper` | library or utility (alert shim, patch script) | listed, but not a standalone job |

On `POST /api/v1/scripts/{script}/run` and through MCP, a `cautious` script is refused
with a `cautious_script` error unless the request passes `confirm_cautious=true` or the
effective arguments include a real `--dry-run` flag (`--dry-run=false` does not count).
The API returns HTTP `409`; MCP returns an error tool result. The dashboard Run button
does not enforce the cautious check.

## Retiring scripts

A scheduled script can retire itself (useful for temporary "nudge" jobs that should
stop once their condition is met). Three ways:

1. **Expiry date** — set `expires_at` (`YYYY-MM-DD`) on the schedule. Once the date has
   passed, scriptrr clears the schedule, sets `retired`, and records `expired <date>` as
   the reason. This only applies while a schedule is set.
2. **Exit code `42`** — the script exits with `SystemExit(42)` (or exit status 42). The
   run is recorded as a success, the schedule is cleared, and `retired_reason` becomes
   `self-retired (exit 42)`:

   ```python
   if condition_met:
       notify(title, message)
       raise SystemExit(42)   # run succeeds, then scriptrr unschedules and retires it
   ```

3. **Explicit retire** — `POST /api/v1/scripts/{script}/retire` (or the MCP tool
   `scriptrr_retire_script`) with a `reason`, or the *Retire This Nudge Now* button in
   the schedule dialog.

Retired scripts stay visible under the **Nudges / Retired** pill (with the reason on
hover). Setting a new schedule re-arms a retired script unless `retired` is explicitly
set to true in the same API/MCP request.

### Run environment

Every child process receives:

| Variable | Value |
|---|---|
| `SCRIPTRR_API` | base URL of the runner (default `http://127.0.0.1:8000`) |
| `SCRIPTRR_SCRIPT` | the script filename |
| `SCRIPTRR_TRIGGER` | `schedule`, `manual`, or `agent` |

## Quick start

```sh
docker run -d \
  --name scriptrr \
  -p 8000:8000 \
  -v "$PWD/scripts:/app/scripts" \
  zenxedo/scriptrr:latest
```

Open <http://localhost:8000/>. Anything mounted at `/app/scripts` appears in the
dashboard. To keep metadata and logs across container rebuilds, mount those too:

```sh
  -v "$PWD/scripts:/app/scripts" \
  -v "$PWD/data/scriptrr.db:/app/scriptrr.db" \
  -v "$PWD/data/logs:/app/logs" \
```

> **Running as non-root.** The image runs as uid `1000`, so mounted host files must be
> writable by that user — e.g. `chown -R 1000:1000 ./data`.

### Image tags

| Tag | Tracks | Use when |
|---|---|---|
| `latest` | newest tagged release (stable) | you want released versions only |
| `edge` | newest commit on `main` | you want fixes as soon as they land |
| `1.2.3` / `1.2` / `1` | a specific release | you need it pinned |
| `sha-abc1234` | a specific commit | precise debugging |

### Docker Compose

```yaml
services:
  scriptrr:
    image: zenxedo/scriptrr:latest
    container_name: scriptrr
    ports:
      - "8000:8000"
    volumes:
      - ./scripts:/app/scripts
      - ./data/scriptrr.db:/app/scriptrr.db
      - ./data/logs:/app/logs
    restart: unless-stopped
```

## Agent interface

### MCP server (`POST /mcp`)

scriptrr includes an MCP Streamable HTTP endpoint (JSON-RPC 2.0, no extra dependencies).
Point any MCP client at `http://<host>:8000/mcp`:

```json
{ "name": "scriptrr", "type": "remote", "url": "http://scriptrr:8000/mcp" }
```

Tools: `scriptrr_list_scripts`, `scriptrr_get_script`, `scriptrr_run_script`,
`scriptrr_upsert_script`, `scriptrr_retire_script`.

### REST API (`/api/v1`)

| Method & path | Purpose |
|---|---|
| `GET /api/v1/scripts` | list with `safety`, `tag`, `status`, `scheduled`, `include_retired`, `q` filters |
| `GET /api/v1/scripts/{script}` | one script + `log_tail`; `include_content=true` adds source, `log_lines` sets tail size (default 100) |
| `POST /api/v1/scripts` / `PUT /api/v1/scripts/{script}` | create or update (content + metadata) |
| `PATCH /api/v1/scripts/{script}` | partial metadata/content update, scheduler re-synced immediately |
| `POST /api/v1/scripts/{script}/run` | run with `{"args","wait","timeout","confirm_cautious","trigger"}` |
| `POST /api/v1/scripts/{script}/stop` | stop a run |
| `POST /api/v1/scripts/{script}/retire` | retire + unschedule with a `reason` |
| `GET /api/v1/scripts/{script}/log?tail=200` | log tail |

Example — an agent checking what it may run on its own:

```sh
curl -s 'http://scriptrr:8000/api/v1/scripts?safety=green&scheduled=true' | jq '.[].name'
```

Set `SCRIPTRR_API_TOKEN` to require a Bearer token (`Authorization: Bearer <token>`, or
the `token` query parameter) on `/api/v1` and `/mcp`. It is off by default because the
app is intended for a trusted LAN. The browser dashboard (`/v2/*`) is not behind that
token; protect it with your reverse proxy.

## Script dependencies

The published image ships only the app. Scripts can get dependencies three ways (or
bake them in at once):

### PEP 723 inline dependencies (recommended — `uv` is bundled)

`uv` is included in the image, so a script can declare its own deps:

```python
# /// script
# requires-python = ">=3.11"
# dependencies = ["requests", "PyYAML"]
# ///
import requests
```

scriptrr detects the header in the first 4 KB and runs the script with
`uv run --script`; scripts without it run with plain `python3 -u`.

### Install at start with env vars

The image entrypoint honors two space-separated env vars, so no `command:` override is
needed:

```yaml
services:
  scriptrr:
    image: zenxedo/scriptrr:latest
    user: "0:0"                # needed for apt packages / root-owned secrets
    environment:
      EXTRA_APT_PACKAGES: "jq"
      EXTRA_PIP_PACKAGES: "requests"
```

Installs run on each container start and persist for its life.

### A thin derived image

```dockerfile
FROM zenxedo/scriptrr:latest
USER root
RUN apt-get update && apt-get install -y --no-install-recommends jq \
    && rm -rf /var/lib/apt/lists/*
RUN pip install --no-cache-dir requests
USER scriptrr
```

## How scripts run

- `.py` files run with `python3 -u` (or `uv run --script` with a PEP 723 header);
  `.sh` files run with `bash`.
- Arguments are split shell-style and appended to the command. If no arguments are
  given, the script's saved `default_args` are used; scheduled runs use `default_args`.
- stdout and stderr go to `logs/<script>.log`; the previous log is moved to
  `logs/archive/<script>_<timestamp>.log` first.
- Only one run per script at a time; a second run request returns `409 Conflict`.

## Security

**scriptrr has no authentication by default.** Anyone who can reach the port can add,
edit, run, and delete scripts — and execute arbitrary code with the container's
permissions. Treat it as a trusted-LAN tool:

- Do **not** expose it directly to the internet.
- Put it behind a reverse proxy that provides auth (Authelia, oauth2-proxy, basic auth),
  or reach it over a VPN / Tailscale.
- Mount only the paths your scripts actually need. Mounting the Docker socket or a broad
  host path widens the blast radius.
- Safety tiers are a guardrail against accidental agent runs, not a security boundary.
- Set `SCRIPTRR_API_TOKEN` if the port is shared (covers `/api/v1` and `/mcp`, not the
  dashboard).

## License

MIT — see [LICENSE](LICENSE).

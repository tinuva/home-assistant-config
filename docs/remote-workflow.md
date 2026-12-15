# Remote Workflow: Editing Config and Using the API

How to work on this configuration from a workstation (not on the Home Assistant
host itself), push changes to the server, and read or control live state through
the REST API.

## Where things live

| What | Value |
|------|-------|
| SSH | `root@home-assistant.heaven.za.net` (key auth) |
| Config dir on server | `/usr/share/hassio/homeassistant` (`/config` inside the HA container) |
| API base URL | `https://ha.heaven.za.net/api` |
| API token | `~/.config/home-assistant/token` on the workstation, mode 0600 |
| Local working copy | Any directory, e.g. `~/Projects/home-assistant` |

The token is a long-lived access token (HA profile → Security → Long-lived
access tokens). Never put it in the repo. `.gitignore` ignores `token`,
`*.token`, `.ha-token` and `.ha_token` in case a copy lands here by mistake.

## Source of truth

The server's working tree is the source of truth, and **commits are made on the
server**:

- HACS updates land on the server and are committed there by
  `commit-hacs-updates.py`, run inside the HA container (see
  [Committing HACS updates](#committing-hacs-updates)).
- The `pre-commit` hook runs `yamllint`, which is installed on the host but
  not in the container.
- `.git` is owned by `tinuva`, so commit your own changes as that user, not root.

The local copy is a working copy for reading and editing. Sync it down before
starting, and push edited files up before validating.

## 1. Sync the server down to the workstation

Runtime data and secrets are excluded: the database, core dump, logs, binaries,
`secrets.yaml`, `.env`, `.storage/` and `.cloud/`.

```bash
HA_HOST=root@home-assistant.heaven.za.net
HA_DIR=/usr/share/hassio/homeassistant
HA_EXCLUDES=(
  --exclude='/core' --exclude='/home-assistant_v2.db*' --exclude='/music_assistant.db'
  --exclude='*.log' --exclude='*.log.*' --exclude='/.ha_run.lock' --exclude='/.cache/'
  --exclude='__pycache__/' --exclude='/go2rtc-*' --exclude='/tts/'
  --exclude='/secrets.yaml' --exclude='/.env' --exclude='/.storage/' --exclude='/.cloud/'
  --exclude='/.kiro/'
)

# Preview first. This overwrites local files that differ from the server.
rsync -azi --delete --dry-run "${HA_EXCLUDES[@]}" "$HA_HOST:$HA_DIR/" ./

# Then run it for real
rsync -az --delete "${HA_EXCLUDES[@]}" "$HA_HOST:$HA_DIR/" ./
```

Only sync down when the local copy has no edits that haven't been pushed yet.
Check with the dry run: any `>f` line for a file you edited means your edit
would be lost.

## 2. Edit locally

Follow [AGENTS.md](../AGENTS.md), the [Code Style Guide](code-style.md) and the
[Safety Guidelines](safety-guidelines.md). Before referencing an entity, confirm
it exists through the API (see below). `secrets.yaml` is not in the local copy;
`secrets.fake.yaml` lists the secret keys that exist.

## 3. Push changed files to the server

Push only the files you changed. `-R` keeps their relative paths.

```bash
rsync -avR --no-owner --no-group \
  packages/climate/example.yaml includes/example.yaml \
  "$HA_HOST:$HA_DIR/"
```

Do not push the whole tree with `--delete`: it would remove the excluded runtime
files and secrets on the server.

## 4. Validate on the server

Run in this order. Both commands check the files on the server, so push first.

```bash
ssh "$HA_HOST" "cd $HA_DIR && yamllint ."
ssh "$HA_HOST" "ha core check"        # takes about 15 s
```

The API check gives the same result as `ha core check`:

```bash
ha_api POST config/core/check_config   # {"result":"valid","errors":null,...}
```

If validation fails, fix the file locally, push it again and re-check. To
revert a file on the server instead:

```bash
ssh "$HA_HOST" "cd $HA_DIR && git checkout -- packages/climate/example.yaml"
```

## 5. Apply the change

Prefer a reload over a restart. Reloads only touch the domain you changed.

| Changed | Service to call |
|---------|-----------------|
| Automations | `automation.reload` |
| Scripts | `script.reload` |
| Scenes | `scene.reload` |
| Template entities | `template.reload` |
| Input helpers | `input_boolean.reload`, `input_number.reload`, `input_select.reload`, `input_text.reload`, `input_datetime.reload`, `input_button.reload` |
| Groups | `group.reload` |
| Timers, counters | `timer.reload`, `counter.reload` |
| `homeassistant:` / customize | `homeassistant.reload_core_config` |
| Everything that supports reload | `homeassistant.reload_all` |

```bash
ha_api POST services/automation/reload '{}'
```

New integrations, `recorder`, `http`, `logger` defaults and most platform
changes need a restart. A restart interrupts the whole house, so ask the owner
before running it:

```bash
ssh "$HA_HOST" "ha core restart"
```

## 6. Verify

```bash
ha_api GET states/automation.example | jq '{state, attributes}'
ssh "$HA_HOST" "ha core logs -n 100"
ssh "$HA_HOST" "ha core logs -n 500" | grep -iE 'error|warning' | grep -i example
```

`/api/error_log` returns 404 on this install; read logs with `ha core logs`.
Pass `-n`: piping plain `ha core logs` over SSH prints nothing.

## 7. Commit on the server

```bash
ssh "$HA_HOST" "su tinuva -s /bin/bash -c 'cd $HA_DIR && git add packages/climate/example.yaml && git commit -m \"feat(climate): describe the change\"'"
```

The `pre-commit` hook runs `yamllint` again. Its `ha core check` step is
commented out because of an upstream validator bug, so run that check yourself
(step 4). Ask before
pushing to GitHub (`git push`), since the repository is public. After
committing, sync down again (step 1) so the local `.git` matches.

## Committing HACS updates

`commit-hacs-updates.py` makes one commit per updated frontend card or theme,
one for `custom_components/`, and one for `.HA_VERSION`. Run it **inside the
`homeassistant` container**, not on the host as `tinuva`:

```bash
# 1. Validate on the host first: the container has no yamllint, so the
#    pre-commit hook skips it there
ssh "$HA_HOST" "su tinuva -s /bin/bash -c 'cd $HA_DIR && yamllint .'"
ssh "$HA_HOST" "ha core check"

# 2. Run the script in the container
ssh "$HA_HOST" "docker exec -w /config homeassistant python3 commit-hacs-updates.py"

# 3. See what it left behind
ssh "$HA_HOST" "su tinuva -s /bin/bash -c 'cd $HA_DIR && git status --short'"
```

Why the container:

- HACS writes the `.gz` files under `www/community/` as `root` with mode
  `0600`. `tinuva` can't read them, so `git add` fails on the host and the
  frontend commits are skipped.
- On the host, `tinuva`'s global gitignore (`~/.config/git/ignore`) ignores
  `cover/`, which hides `custom_components/spook/ectoplasms/cover/`. The
  container has no global gitignore, so the folder gets committed.

Side effects and leftovers:

- Commits made in the container leave root-owned files in `.git`, such as
  `index`, `refs/heads/master` and new packs. The `.git` folders are mode 777,
  so `tinuva` can still commit afterwards.
- Each commit starts a background `git maintenance` repack. Wait for those
  to finish (`pgrep -f 'git (maintenance|repack)'`) before pushing.
- The script only picks up modified (` M`) and untracked (`??`) files.
  Deleted files and paths outside `www/community/`, `themes/`,
  `custom_components/` and `python_scripts/` stay uncommitted. Commit those
  by hand as `tinuva`.

## Using the REST API

Shell helper:

```bash
ha_api() {
  # usage: ha_api METHOD PATH [JSON_BODY]
  local method=$1 path=$2 body=${3:-}
  curl -sS --fail-with-body -X "$method" \
    -H "Authorization: Bearer $(cat ~/.config/home-assistant/token)" \
    -H "Content-Type: application/json" \
    ${body:+--data "$body"} \
    "https://ha.heaven.za.net/api/$path"
}
```

Read-only calls (safe to run any time):

```bash
ha_api GET ''                                  # {"message":"API running."}
ha_api GET config | jq '{version, state}'      # HA version and run state
ha_api GET states | jq length                  # number of entities
ha_api GET states/sensor.example               # one entity
ha_api GET states | jq -r '.[] | select(.state=="unavailable") | .entity_id'
ha_api GET states | jq -r '.[].entity_id | select(startswith("light."))'
ha_api GET services | jq -r '.[].domain'       # available service domains
ha_api GET "history/period/$(date -u -d '-1 hour' +%FT%TZ)?filter_entity_id=sensor.example"
ha_api GET "logbook/$(date -u -d '-1 hour' +%FT%TZ)?entity=automation.example"
ha_api POST template '{"template":"{{ states(\"sun.sun\") }}"}'
```

Calls that change the house (ask before running them):

```bash
ha_api POST services/light/turn_on '{"entity_id":"light.example"}'
ha_api POST services/automation/trigger '{"entity_id":"automation.example"}'
ha_api POST states/sensor.example '{"state":"1"}'  # overwrites state until the integration updates it
```

The token has the same rights as the user who created it, so treat every
`POST services/...` call as acting on the real house.

## Gotchas

- The workstation's global gitignore may ignore `cover/`, which hides
  `custom_components/spook/ectoplasms/cover/` from `git status` locally. The
  files are there; it only matters when committing locally, which this workflow
  avoids. The same rule applies to `tinuva` on the server; see
  [Committing HACS updates](#committing-hacs-updates).
- The local copy has no `.storage/`, so UI-created entities, dashboards and the
  entity registry are only visible through the API or on the server.
- `automations.yaml`, `scripts.yaml` and `scenes.yaml` are written by the UI.
  Sync down right before editing them so you don't push over a UI change.

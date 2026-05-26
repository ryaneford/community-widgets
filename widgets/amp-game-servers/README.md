# CubeCoders AMP Game Servers

Displays all game server instances from a [CubeCoders AMP](https://cubecoders.com/AMP) installation — showing each server's name, online/offline status (colored dot), and current player count.

![Preview - servers running](preview_online.png)

![Preview - servers offline](preview_offline.png)

## How it works

AMP's API is POST-only, but Glance's `custom-api` widget only supports GET requests. This widget uses a companion shell script (`amp_refresh.sh`) that runs via cron every 5 minutes. It authenticates with AMP, fetches instance data, and writes a small JSON file to Glance's assets directory. The widget reads that file via a local GET request.

## Prerequisites

- [CubeCoders AMP](https://cubecoders.com/AMP) installed and accessible
- Glance running with an `assets-path` configured in `glance.yml`
- `curl` and `python3` available on the host running the cron job

## Setup

### 1. Configure Glance assets

In `glance.yml`, ensure assets are enabled:

```yaml
server:
  assets-path: /app/assets
```

If using Docker, volume-mount a host directory to `/app/assets`, e.g.:

```yaml
volumes:
  - /opt/glance/assets:/app/assets
```

### 2. Create the refresh script

Save the following as `amp_refresh.sh` on your host and make it executable with `chmod +x amp_refresh.sh`.

Update `OUTPUT` to the host path of your Glance assets directory.

```bash
#!/bin/bash
AMP_URL="${AMP_URL:-https://amp.example.com}"
AMP_USER="${AMP_USER:-admin}"
AMP_PASS="${AMP_PASS:-changeme}"
OUTPUT="/opt/glance/assets/amp_status.json"

RESP=$(curl -s -X POST "${AMP_URL}/API/Core/Login" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -d "{\"username\":\"${AMP_USER}\",\"password\":\"${AMP_PASS}\",\"token\":\"\",\"rememberMe\":false}" 2>/dev/null)

SID=$(echo "$RESP" | python3 -c "import sys,json; print(json.load(sys.stdin).get('sessionID',''))" 2>/dev/null)

if [ -z "$SID" ]; then
  echo '{"instances":[],"error":"login failed"}' > "$OUTPUT"
  exit 1
fi

INST=$(curl -s -X POST "${AMP_URL}/API/ADSModule/GetInstances" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -H "Authorization: Bearer ${SID}" \
  -d "{\"SESSIONID\":\"${SID}\"}" 2>/dev/null)

echo "$INST" | python3 -c "
import sys, json
data = json.load(sys.stdin)
instances = []
for target in data:
    for inst in target.get('AvailableInstances', []):
        if inst.get('Module') == 'ADS':
            continue
        metrics = inst.get('Metrics', {})
        users = metrics.get('Active Users', {})
        instances.append({
            'name': inst['FriendlyName'],
            'running': inst['Running'],
            'players': users.get('RawValue', 0),
            'maxPlayers': users.get('MaxValue', 0)
        })
print(json.dumps({'instances': instances}))
" > "$OUTPUT" 2>/dev/null || echo '{"instances":[],"error":"parse failed"}' > "$OUTPUT"
```

### 3. Set environment variables

Export these before running the script, or define them in `/etc/environment` / a systemd unit:

```
AMP_URL=https://amp.yourdomain.com
AMP_USER=admin
AMP_PASS=your_password
```

### 4. Set up the cron job

Run the script once immediately to seed the JSON file:

```bash
/path/to/amp_refresh.sh
```

Then add it to cron to run every 5 minutes:

```bash
(crontab -l 2>/dev/null; echo "*/5 * * * * /path/to/amp_refresh.sh") | crontab -
```

### 5. Add the widget

Replace `127.0.0.1:8080` with the IP and port of your Glance instance if it's running on a different host.

```yaml
- type: custom-api
  title: AMP Instances
  title-url: ${AMP_URL}
  cache: 5m
  url: http://127.0.0.1:8080/assets/amp_status.json
  template: |
    {{ if .JSON.String "error" }}
      <p class="color-negative size-h5">{{ .JSON.String "error" }}</p>
    {{ else }}
      <style>
        .amp-row-amp { display: flex; align-items: center; gap: 8px; padding: 3px 0; font-size: 0.85em; }
        .amp-name-amp { flex: 1; color: var(--color-highlight); overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
        .amp-players-amp { font-size: 0.78em; width: 4.5rem; text-align: right; flex-shrink: 0; }
        .amp-dot-amp { width: 7px; height: 7px; border-radius: 50%; flex-shrink: 0; }
      </style>
      {{ range .JSON.Array "instances" }}
        {{ $running := .Bool "running" }}
        <div class="amp-row-amp">
          <div class="amp-dot-amp" style="background: var(--color-{{ if $running }}positive{{ else }}negative{{ end }});"></div>
          <div class="amp-name-amp">{{ .String "name" }}</div>
          <div class="amp-players-amp {{ if not $running }}color-subdue{{ end }}">
            {{ if $running }}{{ .Int "players" }}/{{ .Int "maxPlayers" }}{{ else }}off{{ end }}
          </div>
        </div>
      {{ end }}
    {{ end }}
```

## JSON format

The script writes this structure to the assets directory:

```json
{
  "instances": [
    { "name": "Minecraft", "running": true,  "players": 3, "maxPlayers": 20 },
    { "name": "Valheim",   "running": false, "players": 0, "maxPlayers": 10 }
  ]
}
```

On failure it writes `{"instances": [], "error": "login failed"}`, which the widget renders as an error message instead of a blank list.

## Notes

- The ADS controller instance is automatically excluded — only game server instances are shown.
- The `5m` widget cache and `*/5` cron interval are matched so data is never stale by more than one cycle.
- CSS class names are suffixed with `-amp` to avoid collisions with other widgets per community guidelines.

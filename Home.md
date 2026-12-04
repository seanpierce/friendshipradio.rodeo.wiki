# Friendship Radio, Infrastructure & Operations

Technical overview and maintenance reference | December 3, 2026

## 1. Overview

Friendship Radio is a Django-based internet radio station with live DJ broadcasts, scheduled prerecorded shows, and a continuously shuffled default music playlist. Icecast manages source priority and listener handoffs; Nginx provides public HTTPS playback and encrypted remote broadcasting. Django manages the show schedule and initiates temporary ezstream processes through an authenticated internal API.

The production deployment is hosted on an Ubuntu server at `friendshipradio.rodeo` (DigitalOcean, IPv4 `164.90.153.248`). The application is maintained through Git and currently deployed manually from `main`.

## 2. Environment and dependencies

Versions below reflect the deployment and development sessions, not a fresh package audit. Exact patch versions should be checked on the relevant machine before upgrades.

| Component | Version / environment | Role |
| --- | --- | --- |
| Production OS | Ubuntu 24.04 LTS (Noble; previously reported) | Linux server |
| Local development | Windows + WSL Ubuntu 24.04 | Django, Node, streaming tests |
| Python | 3.12.3 | Application runtime |
| Django | 6.0.8 | Web application, administration, scheduling |
| Django REST Framework | 3.18.1 | Internal API |
| django-cors-headers | 4.9.0 | CORS configuration |
| djangorestframework-camel-case | 1.4.2 | API JSON naming |
| Gunicorn | 26.0.0 | Django application server |
| Pillow | 12.3.0 | Image handling |
| WhiteNoise | 6.12.0 | Static file tooling |
| Uvicorn | 0.52.1 | Installed Python dependency |
| Nginx | 1.24.0 (Ubuntu package) | HTTP and TCP/TLS reverse proxies |
| Icecast | 2.4.4 | Streaming server |
| ezstream | 1.0.2 | Scheduled and default MP3 sources |
| libnginx-mod-stream | Installed; exact revision not recorded | TCP proxy and TLS termination |
| curl, jq | jq required for proposed heartbeat; versions not recorded | HTTP requests and status parsing |
| systemd, cron, UFW | Ubuntu system packages | Services, scheduled jobs, firewall |
| Certbot / Let's Encrypt | Existing certificate; tool version not recorded | TLS certificates |
| BUTT | Client version not recorded | Remote DJ encoder |

The local chat application's last recorded top-level npm dependencies were Express 5.2.1, Socket.IO 4.8.3 and dotenv 17.4.2. Production Node/npm versions, chat process configuration, and database engine have not been independently confirmed. Refer to `requirements.txt`, `assets/chat/package.json` and its lockfile for the maintained dependency definitions.

Inventory commands (run on the relevant host):

```bash
lsb_release -ds
nginx -v
icecast2 -v
ezstream -V
python --version
python -m pip list
node --version
npm --version
dpkg-query -W nginx icecast2 ezstream libnginx-mod-stream curl jq cron ufw certbot
```

Run the Python commands inside the application virtual environment.

## 3. Streaming architecture

```text
Remote DJ (BUTT)                         Public listener
 TLS :8443                               HTTPS :443 /listen
       |                                         |
 Nginx stream (TCP/TLS)                  Nginx HTTP reverse proxy
       |                                         |
       +----------> Icecast 127.0.0.1:8000 <------+
                         |
                      /connect       live broadcast
                         | fallback
                      /scheduler     Django-managed recording
                         | fallback
                      /ezstream      persistent default playlist
                         | fallback
                /friendship-fallback.mp3
```

Public listeners always use `https://friendshipradio.rodeo/listen`. Icecast selects the available source according to the fallback chain; Nginx does not need separate listener locations for each source.

Each of the three streaming mounts uses `fallback-override=1` and `fallback-when-full=1`. Higher-priority sources are intended to reclaim listeners from fallback sources when they connect. Client buffering may delay audible handoffs, particularly from a static fallback file. Static fallback to the default stream was observed to switch automatically after a delay. Full live-to-scheduled-to-default handoff testing should be completed after source-limit changes.

## 4. Network and security

| Port | Exposure | Function |
| --- | --- | --- |
| 22/tcp | Public, OpenSSH | Maintenance |
| 80/tcp | Public, Nginx | HTTP / redirect and certificate workflows |
| 443/tcp | Public, Nginx | Website and listener stream |
| 8443/tcp | Public, Nginx | TLS DJ broadcast proxy |
| 8000/tcp | Loopback only | Icecast backend |

UFW is active. The original rules allowed OpenSSH and Nginx Full; TCP 8443 was subsequently made reachable from the external Windows client. Verify the final firewall rules with `sudo ufw status numbered`. No public rule for 8000 is needed.

The TCP proxy on 8443 exposes the entire Icecast protocol/service, including status and authenticated administration endpoints. It is not restricted to `/connect`. Use distinct strong admin, relay and source credentials. Consider a dedicated mount-specific live DJ password rather than distributing the global source password. Never commit passwords, API keys, production `.env` files or generated XML to Git.

### Nginx

Main configuration: `/etc/nginx/nginx.conf`. Dynamic stream module enabled through `/etc/nginx/modules-enabled/50-mod-stream.conf`. Website configurations remain inside the `http` context; TCP configuration is in a separate top-level context:

```nginx
stream {
    include /etc/nginx/streams-enabled/*.conf;
}
```

Broadcast proxy: `/etc/nginx/streams-enabled/friendship-broadcast.conf`.

```nginx
server {
    listen 8443 ssl;
    ssl_certificate /etc/letsencrypt/live/friendshipradio.rodeo/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/friendshipradio.rodeo/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_session_cache shared:BroadcastSSL:1m;
    ssl_session_timeout 10m;
    proxy_pass 127.0.0.1:8000;
    proxy_connect_timeout 5s;
    proxy_timeout 1h;
}
```

Public listener location in the HTTPS website server block:

```nginx
location = /listen {
    proxy_pass http://127.0.0.1:8000/connect;
    proxy_http_version 1.1;
    proxy_buffering off;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_read_timeout 1h;
    proxy_send_timeout 1h;
}
```

The upload ceiling was raised to `client_max_body_size 500M;` in the website configuration. This accommodates a two-hour 320 kbps MP3 (about 288 MB before request overhead). Other upload/storage/time limits may still apply.

Validate and reload: `sudo nginx -t && sudo systemctl reload nginx`. Ensure certificate renewal reloads Nginx so both HTTPS and broadcast TLS use the renewed certificate.

### Icecast

Configuration: `/etc/icecast2/icecast.xml`. Service: `icecast2.service` (SysV-generated systemd service on this installation).

```xml
<listen-socket>
    <port>8000</port>
    <bind-address>127.0.0.1</bind-address>
</listen-socket>
```

The source limit was initially 2, which rejected BUTT login attempts. Increase `<sources>` in the existing `<limits>` section to 6; this was recommended but successful application was not yet confirmed. Preserve the other limits. Configure station hostname, location and admin contact as appropriate (default-value warnings were observed).

Mount configuration summary:

| Mount | Fallback | Override |
| --- | --- | --- |
| `/connect` | `/scheduler` | 1 |
| `/scheduler` | `/ezstream` | 1 |
| `/ezstream` | `/friendship-fallback.mp3` | 1 |

The emergency file resides in `/usr/share/icecast2/web/friendship-fallback.mp3`. The configured mount type was `application/mp3`; `audio/mpeg` is the conventional MP3 media type and can be evaluated if client compatibility issues arise. Keep formats compatible across all sources.

## 5. Remote DJ setup (BUTT)

| Field | Value |
| --- | --- |
| Server type | Icecast |
| Address | friendshipradio.rodeo |
| Port | 8443 |
| Mountpoint | /connect |
| Username | source (or assigned mount user) |
| Password | Assigned broadcast password |
| SSL/TLS | Enabled |
| Codec | MP3 |
| Suggested audio settings | Stereo, 44.1 kHz, 192–320 kbps |

DJs need only a saved BUTT profile, not SSH access. TLS 1.3 certificate validation and external TCP reachability were verified. Icecast logs confirmed source login requests reached `/connect`; the last observed blocker was the source limit of 2. Complete a live audio test after increasing the limit.

## 6. Django application

Production repository: `/home/webuser/www/friendshipradio.rodeo`.
Local repository: `/home/spie/code/sites/friendshipradio.rodeo` (WSL).
Production virtualenv: `.venv/`.
Project: `friendship`; scheduling app: `schedule`; API app: `api`.

The Show model records the title, scheduled date/start time/duration, derived start/end datetimes, active state, optional images and a locally stored prerecorded audio file. Admin uploads and the API operate on the same filesystem. The intended schedule lookup uses an active time range (`start_date_time <= now < end_date_time`), rather than only a matching starting hour; confirm the final deployed implementation. Django uses station-local time (Pacific time was observed), while server logs may be UTC.

Production environment settings used by the scheduler:

```dotenv
EZSTREAM_HOST=127.0.0.1
EZSTREAM_PORT=8000
EZSTREAM_MOUNTPOINT=/scheduler
EZSTREAM_FORMAT=MP3
EZSTREAM_SCHEDULER_DIR=/home/webuser/www/friendshipradio.rodeo/uploads/scheduler
EZSTREAM_PASSWORD=<private source credential>
INTERNAL_API_KEY=<private internal API credential>
```

These are examples of the effective configuration; keep actual secrets only in protected production configuration. `ALLOWED_HOSTS` contains hostnames without schemes, while `CSRF_TRUSTED_ORIGINS` requires schemes such as `https://friendshipradio.rodeo`.

### Scheduled playback

Endpoint: `POST /api/schedule/initiate-show/`, authenticated with `X-API-Key` using the custom internal API authentication class.

1. Find the active scheduled show and validate its audio file.
2. Resolve the absolute path with `show.pre_recorded_show.path`.
3. Inspect the existing PID and XML; if the same audio path is already associated with a running scheduler process, return `alreadyPlaying: true` without restarting.
4. Stop a previous scheduler process if necessary, verifying its `/proc/<pid>/cmdline` before signaling its process group.
5. Generate `scheduler.xml` with source credentials, mount `/scheduler`, `shuffle=0` and `stream_once=1`.
6. Launch ezstream in its own session with stdout/stderr redirected to its log; persist its PID. A daemon thread calls `process.wait()` to reap the child on exit while its parent worker remains alive.

The API returns `started: true` after spawning a process, not after independently verifying Icecast is receiving audio. Verify mount state for actual playback. Duplicate calls during an active show were tested and the PID remained unchanged. A completed short recording may be started again by a later cron invocation if the scheduled window is still active. The path-only comparison intentionally does not distinguish two separate show records using the same file. Simultaneous API calls are not known to be serialized; a lock would be a future hardening improvement. A Gunicorn service restart may terminate its child processes despite their separate sessions, depending on systemd configuration.

### Scheduler runtime files

All under `uploads/scheduler/` in the production repository:

| File | Purpose |
| --- | --- |
| Uploaded MP3s | Prerecorded show audio |
| `scheduler.xml` | Generated ezstream configuration (contains a secret) |
| `scheduler.pid` | Current/last process ID |
| `scheduler-ezstream.log` | Append-only process output |

Directory mode 700 and XML/PID mode 600 were verified. Gunicorn runs as `webuser` (group `www-data`). Do not serve this directory through a public static/media alias. Ensure directory creation preserves traversal permissions. Consider log rotation and creating secret files with restrictive permissions from the outset.

A cleanup utility `cleanup_old_pre_recorded_shows()` exists in the scheduler module: it selects active shows older than seven days, deletes their audio from storage and clears the model field. No automatic cleanup schedule or endpoint has been confirmed. Review backup/retention requirements before scheduling it.

## 7. Persistent default playlist

Files:

- `/home/webuser/ezstream/default-playlist.xml` — private ezstream configuration (mode 600).
- `/home/webuser/ezstream/playlist/playlist.m3u` — newline-separated absolute MP3 paths.
- `/home/webuser/ezstream/playlist/` — source music files.

Regenerate the playlist after updating music:

```bash
cd /home/webuser/ezstream/playlist
find "$PWD" -maxdepth 1 -type f -iname '*.mp3' | sort > playlist.m3u
```

The XML uses Icecast `127.0.0.1:8000`, source credentials, MP3 format, mount `/ezstream`, the absolute M3U path, `shuffle=1`, and `stream_once=0` for continuous playback.

Service file: `/etc/systemd/system/friendship.ezstream.service`.

```ini
[Unit]
Description=Friendship Radio default ezstream playlist
After=network.target icecast2.service
Wants=icecast2.service

[Service]
Type=simple
User=webuser
Group=webuser
WorkingDirectory=/home/webuser/ezstream
ExecStart=/usr/bin/ezstream -c /home/webuser/ezstream/default-playlist.xml
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Enabled and running in production; the `/ezstream` source and current track metadata were verified. Systemd restarts it after unexpected exits. Stop any manually launched instance before using this service.

## 8. Cron and heartbeat

The following jobs were designed for the `webuser` crontab. Installation and execution history have not been independently verified; use `crontab -l` and `systemctl status cron` to check.

| Cadence | Task | Script |
| --- | --- | --- |
| At minute 0 every hour | Trigger scheduled-show API | `/home/webuser/bin/run-friendship-scheduler.sh` |
| Every 5 minutes (proposed) | Verify default Icecast source; restart if missing | `/home/webuser/bin/ezstream-heartbeat.sh` |

```cron
0 * * * * /home/webuser/bin/run-friendship-scheduler.sh >> /home/webuser/friendship-scheduler-cron.log 2>&1
*/5 * * * * /home/webuser/bin/ezstream-heartbeat.sh
```

The hourly script reads `INTERNAL_API_KEY` from the production `.env` and sends an authenticated POST using curl. The original simple extraction assumes an unquoted `KEY=value` line. Match the actual dotenv syntax; do not source arbitrary dotenv files as shell code. Example for the simple format:

```bash
#!/bin/bash
set -euo pipefail
cd /home/webuser/www/friendshipradio.rodeo
API_KEY=$(grep '^INTERNAL_API_KEY=' .env | cut -d '=' -f2-)
[[ -n "$API_KEY" ]]
/usr/bin/curl -fsS --max-time 30 -X POST \
    -H "X-API-Key: ${API_KEY}" \
    https://friendshipradio.rodeo/api/schedule/initiate-show/
printf '\n'
```

The heartbeat supplements `Restart=always`: a process may remain alive without successfully publishing audio. It checks the Icecast JSON status for an active `/ezstream` source, not `/listen` (which could be playing the emergency fallback). If Icecast is unavailable, it logs the problem and skips the restart. A suggested hardened implementation distinguishes invalid status responses from a missing source:

```bash
#!/bin/bash
SERVICE=friendship.ezstream.service
URL=http://127.0.0.1:8000/status-json.xsl
if ! STATUS=$(/usr/bin/curl -fsS --max-time 5 "$URL"); then
    logger -t ezstream-heartbeat 'Icecast unreachable; skipping check'
    exit 1
fi
if ! HEALTHY=$(printf '%s' "$STATUS" | /usr/bin/jq -r '
    if (.icestats | type) != "object" then error("Invalid status") else
      [.icestats.source | if type == "array" then .[] else . end |
       objects | select(((.listenurl // "") | endswith("/ezstream"))
       and (.stream_start != null))] | length > 0 end
'); then
    logger -t ezstream-heartbeat 'Invalid status; skipping check'
    exit 1
fi
if [[ "$HEALTHY" == true ]]; then exit 0; fi
logger -t ezstream-heartbeat "Default source missing; restarting $SERVICE"
sudo -n /usr/bin/systemctl restart "$SERVICE"
```

Install jq if needed, set both scripts to mode 700, and use `sudo visudo -f /etc/sudoers.d/friendship-heartbeat` to grant only this command:

```sudoers
webuser ALL=(root) NOPASSWD: /usr/bin/systemctl restart friendship.ezstream.service
```

Test healthy and stopped-service cases before enabling the heartbeat. The heartbeat checks mount presence, not silence, audio quality or end-to-end public availability. Disable it during intentional maintenance, otherwise it will restart a deliberately stopped default source. Avoid duplicate job entries. Consider rotating cron and scheduler logs.

## 9. Development and deployment checklist

### Local development (WSL)

- [ ] Activate the local virtual environment and install dependencies from `requirements.txt`.
- [ ] Install chat dependencies with `npm ci` inside `assets/chat`; run the build if defined in `package.json`.
- [ ] Keep local `.env` separate from production; local Django uses port 8000 and local Icecast was tested on 8001.
- [ ] Run `python manage.py check`, migrations as needed, and relevant tests.
- [ ] Test the scheduler API, correct audio path, duplicate start behavior, and Icecast mount.
- [ ] Review `git status` and diff. Maintain LF line endings for code/scripts; ignore generated static files, uploads and secrets.
- [ ] Commit and push to `main` when ready.

### Production deployment

```bash
cd /home/webuser/www/friendshipradio.rodeo
git status
git pull --ff-only origin main
git log -1 --oneline
source .venv/bin/activate
python -m pip install -r requirements.txt
python manage.py check
python manage.py showmigrations
python manage.py migrate
python manage.py collectstatic --noinput
sudo systemctl restart friendship.gunicorn.service
sudo systemctl status friendship.gunicorn.service --no-pager
```

Review repository changes and production environment before restarting. Back up the database and persistent uploads before risky migrations. Run the chat build only as required by the actual package scripts (`cd assets/chat; npm ci; npm run build`, if defined); verify its separate service configuration before restarting it. Run `sudo nginx -t` and reload Nginx only when configuration changes. Plan service restarts around active broadcasts. Never delete uploads or replace the production `.env` during deployment.

### Smoke tests

- [ ] Website/admin loads and MP3 uploads succeed.
- [ ] Scheduler API finds a valid current show and starts the expected file.
- [ ] Duplicate API request preserves the existing PID.
- [ ] Icecast JSON confirms correct source and metadata.
- [ ] Public `/listen` plays via HTTPS.
- [ ] Default service remains active and returns after a controlled failure.
- [ ] Remote DJ connects on 8443 using TLS; existing listeners switch to live and return afterward.

## 10. Operations and troubleshooting

```bash
# Services and ports
sudo systemctl status nginx icecast2 friendship.gunicorn.service friendship.ezstream.service --no-pager
sudo ss -ltnp | grep -E ':443|:8443|:8000'
sudo ufw status

# Icecast source status (structured JSON)
curl -fsS http://127.0.0.1:8000/status-json.xsl | jq .

# Public stream: a timeout after audio transfer is expected
curl -sS --max-time 5 -D - https://friendshipradio.rodeo/listen -o /tmp/friendship-test.mp3

# Logs
sudo journalctl -u friendship.gunicorn.service -n 100 --no-pager
sudo journalctl -u friendship.ezstream.service -n 50 --no-pager
sudo tail -f /var/log/icecast2/error.log /var/log/nginx/error.log
journalctl -t ezstream-heartbeat --no-pager
```

For scheduler logs, inspect `uploads/scheduler/scheduler-ezstream.log` from the repository root. Do not paste raw generated XML or `.env` into support requests: redact credentials first. For a public connectivity test, run `Test-NetConnection friendshipradio.rodeo -Port 8443` on Windows; local server DNS can resolve the domain to loopback and therefore does not prove external accessibility.

| Symptom | First check |
| --- | --- |
| Upload returns HTTP 413 | Nginx `client_max_body_size` |
| API returns no show | Active state, local timezone and start/end range |
| API says started, but no stream | Scheduler log and Icecast status; process may have exited |
| ezstream cannot connect | Production `.env` host/port, Icecast status |
| Login failed | Matching source credentials, mount occupancy, source limits, loaded Icecast config |
| BUTT connecting indefinitely | Icecast log; previously hit maximum source limit of 2 |
| Audio file missing | Absolute file path and directory traversal permissions |
| Player takes time to switch | Icecast listener counts and client buffering |
| Default playlist is missing | systemd service status, playlist paths, heartbeat logs |

## 11. Remaining operational checks

- Confirm source limit of 6 is applied and complete the BUTT broadcast/handoff test.
- Verify the actual crontab, heartbeat script, restricted sudoers rule and recovery behavior.
- Confirm final deployed time-range lookup and behavior after a short file finishes within a longer show window.
- Verify reboot recovery, certificate renewal/reload, backup and restore procedures, and log rotation.
- Audit production Node/chat service and database configuration; exact versions and service names were not captured.
- Consider atomic scheduler configuration writes, a cross-worker lock, and stronger process lifecycle supervision if the scheduler grows.

This document records the implementation and proposed operational practices as of the deployment session. It is not a live audit or a substitute for the actual server configuration. No credentials are included.

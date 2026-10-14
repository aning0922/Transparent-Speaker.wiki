# Troubleshooting

Use “symptom → read-only check → action.” First identify `X-Run-Mode` and the `DESKTOP DEMO`/`DEVICE` label, then decide whether the issue is simulation, configuration rejection, an external component, or physical hardware. The commands below do not drive GPIO, serial, audio, or system power. Never use `--hardware-config`, a real `--source`, an audio tone, network changes, restart, or shutdown as an automated probe.

[中文](https://github.com/aning0922/Transparent-Speaker/wiki/Troubleshooting) · [Quickstart](https://github.com/aning0922/Transparent-Speaker/wiki/Software-Quickstart_EN) · [Configuration](https://github.com/aning0922/Transparent-Speaker/wiki/Configuration_EN) · [API reference](https://github.com/aning0922/Transparent-Speaker/wiki/API-Reference_EN) · [Device deployment](https://github.com/aning0922/Transparent-Speaker/wiki/Device-Deployment_EN)

## Service does not start

**Check**

```sh
.venv/bin/python --version
.venv/bin/python -m pip check
.venv/bin/python software/app.py --help
.venv/bin/python software/app.py --print-capabilities
```

- `ModuleNotFoundError`: use the same `.venv` and install `software/requirements.txt` from the repository root.
- Missing frontend build: verify `software/ui/dist/control/index.html` and `display/index.html`. After changing `ui/src/`, run `npm ci && npm run build` in `software/ui`.
- Port occupied: use `lsof -nP -iTCP:8000 -sTCP:LISTEN`, stop your own stale instance, or choose another `--port`.
- Settings schema is too new and exit is 78: the older program refuses it deliberately. Back up the database, upgrade to the writer version, or restore a known-compatible backup. Do not erase it; that loses settings, lyrics bindings, and pairing tokens.
- JSON reports missing/unknown fields: check syntax with `python -m json.tool`, then follow [Configuration](https://github.com/aning0922/Transparent-Speaker/wiki/Configuration_EN). Do not remove fields to bypass strict identity checks.

## Page does not open or returns 404

**Check**

```sh
curl -i http://127.0.0.1:8000/
curl -i http://127.0.0.1:8000/api/time
curl -i http://127.0.0.1:8000/control
```

- `/` should redirect 302 to `/control`; `/api/time` and `/control` should return 200.
- The browser port must match `--port`.
- A LAN request to `/display` returning 403 `loopback_only` is expected. Open device display and pairing-code endpoints locally.
- A public/arbitrary hostname returns `host_not_allowed`. Use a private IP, `localhost`, or device `.local` name. Review Host/Origin/TLS separately for any proxy.
- If HTML loads but assets are 404, rebuild `ui/dist` and make sure the built output was included with the source.

## Control page asks for pairing or keeps reconnecting

**Check on the device:**

```sh
curl -s http://127.0.0.1:8000/api/pair/status
```

- Enter the current six-digit code; it lasts 120 seconds. After expiry, call `POST /api/pair/start` locally.
- Five failures lock the source for 300 seconds. Wait instead of retrying continuously.
- The browser must allow site cookies. `speaker_token` is HttpOnly, so JavaScript cannot read it by design.
- An address or port change creates a different cookie/origin context. Use the same device address used for pairing.
- HTTP 401 means no valid cookie. `origin_not_allowed` means Origin differs from Host. WebSocket 4401/4403 represent the same classes.
- Revoking all devices requires every phone to pair again. The revoke endpoint is loopback-only.

## The page is connected, but a button was “not executed”

Inspect the command body, not only HTTP 200:

```sh
curl -s -H 'Content-Type: application/json' \
  -d '{"action":"set_volume","params":{"volume":25},"command_id":"debug-volume-001"}' \
  http://127.0.0.1:8000/api/commands
```

- `revision_conflict`: fetch `/api/state`, then retry once with a new command ID and current revision.
- `unknown_action`: the dispatcher does not implement it; Bluetooth pairing is currently such a case.
- `no_track`: start the intended track before lyrics selection, offset, or import.
- `source_unconfirmed` / `device_unavailable`: inspect `/api/health` and `/api/capabilities`; rejected is not success.
- `accepted`: the device/receiver has not confirmed yet; keep watching WebSocket state and health.
- `unknown`: usually an unexpected parameter conversion or exception. Export diagnostics and record the request/software version after removing passwords and cookies.

## Desktop demo has no sound, lighting, or real network changes

This is expected. Confirm:

```sh
curl -s http://127.0.0.1:8000/api/state
curl -s http://127.0.0.1:8000/api/capabilities
```

`run_mode` should be `desktop_demo`, with output, knob, and brightness marked `simulated`. The demo validates business logic and UI. It never silently drives hardware. Follow [Device deployment](https://github.com/aning0922/Transparent-Speaker/wiki/Device-Deployment_EN) for staged bring-up.

## Lyrics are missing, wrong, or fail to import

- `idle/no_track`: start a track first.
- `loading` persists: inspect health/logs and whether the track changes repeatedly; track changes cancel old queries.
- `ambiguous`: select a candidate in the control page instead of repeatedly reloading.
- `not_found`: local providers are the default. Only `--online-lyrics` enables LRCLIB.
- Import 413: file exceeds the 64 KiB HTTP limit.
- `lyrics_parse_error`: the file must be UTF-8 with timestamps such as `[mm:ss.xx]`. Failed parsing writes nothing.
- Imported but old lyrics remain: verify that the correct track was current during import; inspect `/api/lyrics/candidates` and `/api/lyrics/document`. Bindings use track identity.
- Timing is early/late: positive offset displays earlier; negative displays later. It persists per track. Menu range is -2000..2000 ms in 50 ms steps.
- Reset one track with “Restore automatic matching.” It clears the manual binding and deletes the import if that binding points to a local import. It does not clear the library.

Do not manually delete `var/lyrics` or edit the settings database to repair matching. Commands maintain consistency between them.

## Settings do not persist or seem reset

- Volume, brightness, theme, and visual mode persist. Lyrics offset persists per track.
- Mute and display-off intentionally reset on restart.
- Rotation during menu editing is a preview. Short-press commits; long-press or timeout restores the captured value.
- A concurrent phone write may produce `setting_conflict` and cancel an old preview, preventing a silent overwrite.
- Make sure every start uses the same `--settings` path, its parent is writable by the service user, and free space is above the write floor.
- Access the database through the application. For migration, stop cleanly, copy the complete database and related runtime data, retain the original backup, then verify. Never write it with SQLite tools while the service runs.

## UI change still shows the old build

```sh
cd software/ui
npm ci
npm test
npm run typecheck
npm run build
cd ../..
git diff -- software/ui/dist
```

The backend serves only `ui/dist/`; it never compiles `ui/src/` on the device. If a hard refresh is still old, check which application directory actually started. Public dependencies should currently show Vite 6.4.4 and Vitest 4.1.11; treat `package.json` and the lockfile as authoritative.

## `device` mode is degraded or reports missing devices

Read facts first:

```sh
curl -s http://127.0.0.1:8000/api/health
curl -s http://127.0.0.1:8000/api/capabilities
curl -s http://127.0.0.1:8000/api/diagnostics/report
```

Missing hardware/source capability is expected when `--hardware-config` or `--source` is omitted. Do not edit state, weaken a profile, or substitute fake adapters to make the panel green.

On a dedicated device, use read-only checks for board identity, node existence, permissions/groups, `pw-dump`/`wpctl status`, service state, and logs. Parsing a profile does not prove hardware. Serial readback does not prove actual PWM; nonzero PCM does not prove audible output; metadata does not prove routing. Schedule all writes and listening checks with people, low-risk sequencing, and rollback points from the deployment guide.

## Network scan or connection fails

- `GET /api/network` does not scan by default. With `?scan=1`, inspect `scan_error`; an empty `visible` is different from scan failure.
- `desktop_demo` uses a fake network and never changes the host.
- Device mode depends on NetworkManager/nmcli. Inspect backend state and permissions read-only before a person connects on a trusted network.
- There is no AP/hotspot mode, so an offline device cannot perform first-time setup using only the control page.
- Wi-Fi passwords travel over LAN HTTP and appear in local process argv during the nmcli call. Avoid untrusted networks and multi-user hosts.

## Diagnostics cannot be built or are unsafe to publish

`/api/diagnostics` is capped at 2 MiB. It retries without logs; if still too large, it returns `diagnostics_too_large`. Inspect log rotation and free space under `software/var/` or the device data root.

The archive excludes lyrics text, pairing tokens, Cookie, and Authorization but may contain track names, device names, SSIDs, paths, and system fingerprints. Review it before publication. Do not attach the settings database, full journal, credentials, process list, or unreviewed `pw-dump`.

## Stop or systemd restart loop

- Use `Ctrl-C` for foreground operation and wait for exit. Never use shutdown/restart API as a liveness probe.
- The `lyricspeaker.service` template restarts ordinary failures but prevents restart on exit 78. Fix the schema mismatch instead of creating an infinite loop.
- Kiosk waits up to 30 seconds for the backend. Missing `curl`, a bad environment file, or an unavailable backend makes it exit. Run the launcher manually first and read stderr.
- After service stop, physical safe state still needs human verification from the deployment plan. User space must not drive the final cut-off GPIO, and automated troubleshooting cannot accept the total-power chain.

## What to attach to an issue

Include software commit/tag, exact startup arguments with credentials removed, run mode, reproduction steps, command response, `/api/health`, `/api/capabilities`, and a human-reviewed diagnostic archive. Label evidence as desktop demo, automated test, read-only device probe, individual physical observation, or full acceptance.

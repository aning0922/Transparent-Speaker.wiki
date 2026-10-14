# Software Quickstart

This page explains how to run the Transparent Speaker software on a regular computer. The default entry point is `desktop_demo`. It uses the production state, lyrics, timeline, settings, pairing, and UI code, while replacing the source, speaker output, knob, dimmer, and system power boundaries with simulators. It does not change the host network, access GPIO, open serial ports, or shut down the computer.

[中文](https://github.com/aning0922/Transparent-Speaker/wiki/Software-Quickstart) · [Configuration](https://github.com/aning0922/Transparent-Speaker/wiki/Configuration_EN) · [API reference](https://github.com/aning0922/Transparent-Speaker/wiki/API-Reference_EN) · [Software architecture](https://github.com/aning0922/Transparent-Speaker/wiki/Software-Architecture_EN) · [Device deployment](https://github.com/aning0922/Transparent-Speaker/wiki/Device-Deployment_EN) · [Troubleshooting](https://github.com/aning0922/Transparent-Speaker/wiki/Troubleshooting_EN)

## What the desktop demo verifies

The desktop demo exercises:

- both React interfaces: the device display and the remote control;
- bundled demo tracks, LRC parsing, the lyrics timeline, and offset adjustment;
- play, pause, previous, next, volume, mute, display off, and theme selection;
- browser/keyboard simulation of knob events and the long-press menu;
- SQLite settings, pairing tokens, diagnostic export, log redaction, and storage limits;
- the HTTP API, WebSocket state stream, command idempotency, and revision conflicts.

It produces no sound and does not verify the target board, USB audio, GPIO, UART dimming, Spotify, AirPlay, Bluetooth, display timings, or the shutdown chain. The persistent `DESKTOP DEMO` label preserves that evidence boundary.

## Requirements

- Python 3.11 or newer;
- Python `venv` support;
- no Node.js is needed to serve the committed UI build;
- Node.js 20 or newer and npm are needed after changing `software/ui/src/`; use the committed `package-lock.json`.

Run all commands below from the repository root.

After the public repository is available, obtain it with:

```sh
git clone https://github.com/aning0922/Transparent-Speaker.git
cd Transparent-Speaker
```

Skip this if you already have the repository. For a release, check out an explicit tag or commit and record the actual SHA with `git rev-parse HEAD`.

## Install runtime dependencies

```sh
python3 -m venv .venv
.venv/bin/python -m pip install --upgrade pip
.venv/bin/python -m pip install -r software/requirements.txt
```

`requirements.txt` first includes `constraints-release.txt`, then pins direct dependencies including FastAPI 0.143.0, Starlette 1.3.1, Uvicorn, WebSocket, D-Bus, and serial packages. The constraints file also locks the release environment's transitive dependencies. `dbus-fast` and `pyserial` do not access devices in the desktop demo, but keeping one runtime dependency set makes device builds reproducible. Do not bypass the constraints in installation commands.

## Start the desktop demo

```sh
.venv/bin/python software/app.py
```

Open:

- `http://127.0.0.1:8000/display` for the device display;
- `http://127.0.0.1:8000/control` for the remote control;
- `http://127.0.0.1:8000/`, which redirects to the control page.

By default, settings, logs, and imported lyrics are written under `software/var/`. This is runtime data and must not be committed or included in a release archive. To keep the working tree clean, use an explicit temporary location:

```sh
.venv/bin/python software/app.py \
  --settings /tmp/transparent-speaker-demo/settings.db \
  --log-dir /tmp/transparent-speaker-demo/logs
```

Stop the server with `Ctrl-C`.

## First run, end to end

1. Keep the server terminal open and visit `http://127.0.0.1:8000/display`. The screen should show `DESKTOP DEMO`; this is an evidence label, not an error.
2. Open `http://127.0.0.1:8000/control` in another tab. Loopback access is exempt from pairing, so the Transport, Volume, and Lighting sections should appear immediately.
3. Select Play / Pause and confirm that a sample track, progress, and lyrics appear. Try Previous, Next, Stop, volume, and mute. The desktop demo intentionally produces no sound.
4. Use `−` / `＋` in “Knob (external boundary)” or press `↑` / `↓`. Holding and releasing the center control uses the same press timing path as the real knob.
5. Adjust lyrics offset, import one UTF-8 LRC, then use “Restore automatic matching” to remove the manual binding.
6. Expand “Device and capabilities.” Check each `status`, detail, and `simulated` marker; download the redacted diagnostic archive when reporting a problem.
7. Stop with `Ctrl-C`. Normal shutdown stops runtime tasks and flushes settings; deleting the settings database is not a substitute for a clean stop.

If step 2 shows the pairing gate, you are accessing the service through a non-loopback address. Follow “LAN access and pairing” below. Do not open `/display` from the LAN: the device page and pairing-code endpoints are loopback-only.

## Controls

Use the control-page buttons or these keyboard shortcuts:

| Key | Action |
|---|---|
| `↑` / `↓` or `.` / `,` | Simulate knob rotation and change volume |
| Hold and release `P` | Simulate a knob press; holding for over 900 ms enters the long-press path |
| Space | Play / pause |
| `S` / `N` / `B` | Stop / next / previous |
| `M` / `D` / `L` | Mute / display off / rematch lyrics |

A playback event does not override a manual display-off request. The first knob input after display off only wakes the display, avoiding an unintended action.

### Knob menu, settings, cancel, and exit

- Rotation on the normal screen adjusts volume. A short press performs play/pause or mute according to the current source capability.
- Hold for more than 900 ms to enter the quick menu. Rotate to select; short-press to enter, run, or commit.
- While editing brightness, visual mode, or lyrics offset, rotation changes a preview. Short-press commits and saves it; long-press cancels and restores the value captured when editing began.
- Long-press goes back from a submenu and exits from the root menu. The menu exits after 10 seconds idle, an edit cancels after 20 seconds, and a confirmation page returns to a safe state after 10 seconds.
- Restart confirmation selects Cancel by default. `desktop_demo` rejects restart and shutdown; device mode accepts them only when an explicit system-power backend is present.

Volume, brightness, theme, and visual mode persist. Lyrics offset persists per track. Mute and display-off intent reset on restart so the next boot does not appear silent or black. There is currently no global factory-reset command. Do not delete or edit the SQLite settings database while the service is running. To reset one track's lyrics, use “Restore automatic matching”; it clears that manual binding and deletes the imported file when that binding points to a local import.

### Import an LRC

Start the track you want to bind, then choose “Import LRC” in the control page. The file must be UTF-8, no larger than 64 KiB, and contain parseable timestamps, for example:

```lrc
[ar:Example Artist]
[ti:Example Song]
[00:01.00]First line
[00:04.50]Second line
```

After import, this document is pinned to the current track and takes priority over automatic matching. A positive offset displays lyrics earlier. Use the control buttons for coarse adjustments or the menu for 50 ms steps. Change to the correct track before importing another file. The uploaded filename is descriptive only; the stored path is generated from the track identity.

## Useful options

```sh
# Use a different port
.venv/bin/python software/app.py --port 8124

# Select demo assets and settings explicitly
.venv/bin/python software/app.py \
  --assets software/sample_assets \
  --settings /tmp/transparent-speaker-demo/settings.db

# Print the default runtime capability matrix and exit
.venv/bin/python software/app.py --print-capabilities

# Explicitly enable LRCLIB network queries; disabled by default
.venv/bin/python software/app.py --online-lyrics
```

`--online-lyrics` sends track metadata to an external lyrics service. This project does not guarantee coverage, content licensing, or service availability. Local resources remain first in the chain, and online results use a bounded in-memory cache rather than automatic persistent storage.

## LAN access and pairing

The server listens on loopback by default. For a phone on the same trusted LAN, run:

```sh
.venv/bin/python software/app.py --host 0.0.0.0
```

Read the short-lived pairing code from the device display and enter it on the phone's control page. A successful pairing stores an HttpOnly cookie in the browser. Write requests also validate Host and Origin and rate-limit repeated failures.

The LAN endpoint is plain HTTP and does not prevent passive observation by another device on the same network. Do not expose it on public, guest, or otherwise untrusted networks. Do not publish pairing codes, cookies, SQLite settings databases, or diagnostic archives.

The code contains six digits and lasts 120 seconds. Start a new session locally after it expires. Five consecutive failures lock that source address for 300 seconds. Tokens persist in the settings database and the browser cookie lasts up to one year, so a service restart normally does not require pairing again. From the device itself, `DELETE /api/pair/devices` revokes all phones without deleting other settings.

## Run tests

Install development dependencies:

```sh
.venv/bin/python -m pip install -r software/requirements-dev.txt
```

Run the complete backend suite:

```sh
.venv/bin/python -m unittest discover -s software/tests -t software/tests
```

Run frontend tests, type checking, and the production build:

```sh
cd software/ui
npm ci
npm test
npm run typecheck
npm run build
cd ../..
git diff --exit-code -- software/ui/dist
```

`ui/dist/` is the device release artifact and is committed to the repository. Rebuild it whenever `ui/src/` changes. The final command verifies that generated output matches the committed files.

On 2026-10-14, the current open-source preparation workspace passed 1,236 backend tests, 73 frontend tests, TypeScript type checking, and the Vite production build. The public copy was then rebuilt after security upgrades to Vite 6.4.4 and Vitest 4.1.11. `npm audit` fell from 6 affected package nodes to 0, and all 73 tests, type checking, and the build passed again. A local smoke run also returned 302 from `/` to `/control` and 200 from `/display`, `/control`, `/api/state`, `/api/health`, and `/api/capabilities`. These results are software-only evidence and do not verify hardware.

## HTTP smoke test

Start the service in one terminal, then run in another:

```sh
curl -I http://127.0.0.1:8000/
curl -f http://127.0.0.1:8000/display >/dev/null
curl -f http://127.0.0.1:8000/control >/dev/null
curl -f http://127.0.0.1:8000/api/state >/dev/null
curl -f http://127.0.0.1:8000/api/health >/dev/null
curl -f http://127.0.0.1:8000/api/capabilities >/dev/null
```

## Main endpoints

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/api/state` | Current snapshot and revision |
| `GET` | `/api/capabilities` | Capability state, reason, and evidence level |
| `GET` | `/api/health` | Subsystem health |
| `GET` | `/api/time` | Client/server monotonic clock mapping |
| `GET` | `/api/lyrics/document` | Current lyrics document |
| `WS` | `/ws/events` | Initial snapshot and later revision events |
| `POST` | `/api/commands` | Unified command endpoint |
| `GET` | `/api/diagnostics` | Redacted diagnostic ZIP |

The command envelope is `{action, params, command_id, expected_revision}`. Retrying a `command_id` does not execute it twice. A stale `expected_revision` produces a conflict so the client can retry against the latest state.

See [API reference](https://github.com/aning0922/Transparent-Speaker/wiki/API-Reference_EN) for every route, state schema, authorization rule, and runnable `curl`/WebSocket example. See [Configuration](https://github.com/aning0922/Transparent-Speaker/wiki/Configuration_EN) for every CLI option and JSON configuration field.

## Troubleshooting

### The pages work, but there is no sound

This is expected in the desktop demo. `FakeAudioOutput` records volume and mute requests without producing audio. Real output requires device configuration, PipeWire graph verification, and a human listening check; see [Device deployment](https://github.com/aning0922/Transparent-Speaker/wiki/Device-Deployment_EN).

### `device` mode reports missing devices

That is a controlled degradation. Device mode does not substitute simulators. Without an explicit `--hardware-config`, the process does not guess an evdev node, open GPIO, or access the DRI serial port. Without `--source`, it does not start a real receiver.

### The UI still shows the previous version

Run `npm run build` and verify that `software/ui/dist/` changed as expected. The backend serves this directory directly and does not compile React sources on the device.

### The settings schema is too new and the process exits with code 78

An older program deliberately refuses a database written by a newer schema. Upgrade the program first. Moving the database aside creates a fresh one but loses settings, manual lyrics bindings, and pairing tokens; back it up and accept that result explicitly before doing so.

### Can passing tests be described as a device pass?

No. Automated tests, synthetic replay, read-only probes, individual hardware observations, and complete system acceptance are separate evidence levels. State which one was used in issues and pull requests.

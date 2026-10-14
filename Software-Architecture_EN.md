# Software Architecture

This page describes the public software's current structure, runtime profiles, data flow, and security boundaries. The code uses layers and places every capability with physical side effects behind adapters and explicit device configuration.

[中文](https://github.com/aning0922/Transparent-Speaker/wiki/Software-Architecture) · [Software quickstart](https://github.com/aning0922/Transparent-Speaker/wiki/Software-Quickstart_EN) · [Configuration](https://github.com/aning0922/Transparent-Speaker/wiki/Configuration_EN) · [API reference](https://github.com/aning0922/Transparent-Speaker/wiki/API-Reference_EN) · [Device deployment](https://github.com/aning0922/Transparent-Speaker/wiki/Device-Deployment_EN) · [Troubleshooting](https://github.com/aning0922/Transparent-Speaker/wiki/Troubleshooting_EN)

## Design goals

- one owner for device state, with every UI observing the same revision sequence;
- explicit degradation when a receiver or device fails;
- desktop development of production business logic without hardware side effects;
- independently replaceable and verifiable source, output, input, lighting, and power boundaries;
- distinct evidence levels for simulation, automated tests, read-only probes, and physical acceptance;
- a prebuilt UI that does not require Node.js on the device.

## Directory layout

```text
software/
  app.py                         CLI and Uvicorn entry point
  sample_assets/                 original demo tracks and LRC files
  requirements*.txt              pinned runtime/test dependencies
  constraints-release.txt        transitive dependency lock for releases
  transparent_speaker/
    domain/                      pure types, state, and rules
    application/                 use cases and state/persistence coordination
    adapters/                    external system and hardware boundaries
    api/                         FastAPI, authentication, and static assets
    bringup/                     read-only device probe logic
    runtime.py                   desktop_demo/device composition root
  ui/
    src/                         React + TypeScript source
    dist/                        committed device build
  config/                        runtime policies and hardware profiles
  deploy/                        systemd, kiosk, and receiver templates
  tools/                         read-only probes and maintenance CLIs
  tests/                         backend tests and hardware fixture replay
```

The open-source build does not need the private historical design notes to run. This Wiki is the public operations and architecture entry point.

## Layers

### Domain

`transparent_speaker/domain/` performs no file, network, or device I/O. It defines device state, commands, lyrics documents, timelines, knob semantics, menus, playback media, capability matrices, and source protocols. Its rules are covered by deterministic unit tests.

### Application

`transparent_speaker/application/` owns use cases and consistency:

- `StateStore` is the single state owner and maintains `state_revision`;
- `CommandDispatcher` validates commands and connects use cases;
- `LyricsService` handles candidates, cancellation, version checks, and result commits;
- `SourceCoordinator` is the sole multi-source arbiter;
- `MenuController` keeps edit snapshots and conditionally commits around concurrent changes;
- `SettingsStore` persists user settings, lyrics bindings, and pairing tokens;
- retention, redaction, and diagnostics enforce quotas, scrub output, and export diagnostics;
- the shutdown coordinator performs bounded cleanup without driving a final power-cut GPIO.

### Adapters

`transparent_speaker/adapters/` is the only layer that touches the outside world. It contains local and online lyrics, Soloist WebSocket, Shairport metadata, BlueZ D-Bus, PipeWire, audio output, GPIO/evdev, serial dimming, NetworkManager, logging, and power-request boundaries.

Every device capability reports its actual status and failure reason. Missing hardware in `device` mode causes a rejection or degraded state instead of a healthy-looking simulator.

### API and UI

`transparent_speaker/api/` provides FastAPI HTTP/WebSocket endpoints and pairing authorization. A single Uvicorn worker is a consistency requirement: multiple workers would create multiple independent in-memory states.

`software/ui/` contains React entries for `/display` and `/control`. The backend serves `ui/dist/` directly. The frontend interpolates position locally from snapshots and clock anchors, so the server does not broadcast at a high frequency. Frontend state types are currently a hand-maintained mirror, with backend schema tests detecting drift.

## Composition root and process lifecycle

`app.py` only parses CLI arguments, builds the runtime, configures logging, and starts one Uvicorn worker. `runtime.build_runtime()` is the composition root: it selects adapters from the mode and explicit configuration. Business layers never discover or replace hardware on their own. FastAPI lifespan starts the runtime pump, and `RuntimeLifecycle` guarantees one stop when the server signal context ends.

Startup is: load fixed product configuration → open settings and migrate a compatible schema → construct external boundaries → restore settings that are allowed to persist → create API/UI → start background polling. Stop first prevents new input/playback work, then performs bounded receiver/worker stop, audio mute and lighting cleanup, settings flush, and resource close. Cleanup failure enters logs/diagnostics; it cannot authorize user space to drive final power removal.

A database schema newer than the code is rejected before the API starts, with exit 78. This prevents an older program from writing first and discovering incompatibility later. The database and `var/lyrics` jointly represent user lyrics data and are not supported for separate live editing.

## Runtime profiles

| Profile | External boundaries | Intended use |
|---|---|---|
| `desktop_demo` | FakeSource, FakeAudioOutput, SimulatedKnob, FakeDimmer, DesktopDemoPower, FakeNetworkBackend | development, demonstration, automated tests |
| `device` | real adapters; missing parts report errors or degradation | target Linux device |

`desktop_demo` simulates only external boundaries. State, lyrics, cancellation, settings, menus, pairing, API, and UI all use production implementations.

`device` starts conservatively. Without `--hardware-config`, it does not open GPIO, evdev, or serial. Without `--source`, it does not start a real source receiver. Hardware and sources are enabled independently and explicitly.

CLI options select composition and paths. See [Configuration](https://github.com/aning0922/Transparent-Speaker/wiki/Configuration_EN) for the actual menu, display, theme, source-policy, and hardware schemas. In particular, `hardware_k11c.json` is a reference profile. Successful parsing proves JSON constraints only; board comparison, node existence, wiring, and physical behavior remain separate gates.

## State and event flow

```text
external source/device
        │
        ▼
     adapter ───────► application use case / coordinator
                              │
                              ▼
                        StateStore transaction
                              │
                 state_revision / timeline_epoch
                              │
                 ┌────────────┴────────────┐
                 ▼                         ▼
             HTTP snapshot             WebSocket event
                 └────────────┬────────────┘
                              ▼
                       display / control UI
```

A WebSocket connection receives a complete snapshot first, then revision-ordered events. If a subscriber falls behind, the server sends `resync` and the client obtains a fresh snapshot. A track or session change advances `timeline_epoch`, invalidating stale timeline results.

Lyrics documents are fetched separately from normal snapshots to avoid retransmitting full text on every state change. Cover art uses a bounded in-memory cache and does not enter state snapshots.

`state_revision` increments after each state transaction and is the concurrency version used to reconcile commands and events. `timeline_epoch` is the semantic generation of the timeline; track/session changes invalidate old interpolation. Playback position uses `position_ms + mono_anchor + rate` on a monotonic clock rather than treating a possibly unsynchronized wall clock as media time.

Subscription queues are bounded. A slow client cannot create unlimited backlog: the server sends `resync`, closes, and the client reconnects for a snapshot. The server sends a keepalive after 15 idle seconds. See [API reference](https://github.com/aning0922/Transparent-Speaker/wiki/API-Reference_EN) for the protocol.

## Command semantics

All writes enter `POST /api/commands` with this shape:

```json
{
  "action": "set_volume",
  "params": {"volume": 30},
  "command_id": "client-generated-unique-id",
  "expected_revision": 42
}
```

- `command_id` makes retries idempotent;
- `expected_revision` provides optimistic concurrency control;
- results distinguish `accepted`, `applied`, `rejected`, `timed_out`, and `unknown`;
- slow device commands may first return `accepted`, and update facts only after readback or a receiver event confirms them;
- menu editing keeps an initial value and owner token, preventing a silent overwrite of a concurrent phone update.

The latest 256 results for non-empty `command_id` values remain in memory. Concurrent/retried calls with the same ID wait for the original and return `duplicated=true` without executing twice. This idempotency window does not survive process restart, so clients still generate unique IDs and infer device results from state facts.

There are two failure layers. Invalid JSON, authentication, or size uses non-2xx HTTP. An action rejected by capability/state usually uses HTTP 200 with `CommandResult.ok=false`. Clients must inspect both layers.

## Lyrics pipeline

Bundled original resources and user-imported LRC files come first in the provider chain. The parser handles multiple timestamps, offsets, Unicode, malformed lines, and size limits. A manually selected lyrics binding takes precedence over automatic matching and persists in the settings database.

Lyrics text is not part of `DeviceState`. State carries document ID, revision, and match metadata; the UI separately fetches `/api/lyrics/document` when ID/revision changes. Import validates UTF-8, 64 KiB size, timestamps, and quota before deriving a path from the track-identity hash. The upload filename never becomes a path. Clearing a manual override updates the binding and corresponding import through one use case, preventing database/file drift.

The LRCLIB adapter is disabled by default. When explicitly enabled, it applies request throttling, 429 backoff, negative caching, response-size limits, and redirect refusal. A track change cancels the previous query, and the result is checked against track identity and version before commit.

## Sources and audio

The product layer uses one `PlaybackSourceProvider` interface. Spotify, AirPlay, and Bluetooth are independent boundaries:

- Spotify defaults to the official Soloist adapter; librespot remains experimental and is never an automatic fallback;
- AirPlay parses Shairport Sync metadata and maps transport sessions to common events;
- Bluetooth claims an audio session only when BlueZ reports `MediaTransport1.State=active`; a connection alone does not claim output;
- `SourceCoordinator` is the sole arbiter; discovery or metadata alone does not claim playback;
- `PipeWireAudioRouter` connects only the active source to a product output verified by USB identity. V1 neither mixes sources nor automatically resumes the displaced source.

The capability matrix separates capability state from evidence level. A simulator cannot promote physical hardware to verified.

Multi-source claim begins with an audio session, not discovery, connection, or metadata. `SourceCoordinator` issues a ticket for each active session; events and lyrics results from an expired ticket cannot overwrite a newer one. Preemption changes PipeWire links and internal ownership without killing external receivers. V1 explicitly forbids mixing, automatic resume of the old source, and routing to unknown outputs.

## Hardware input and lighting

Real input and lighting are enabled only by `device --hardware-config <file>`. A profile is schema-validated and checked against board identity before use. The current reference profile describes GPIO input and a 9600 8N1 serial dimmer, but every value must be rechecked on the actual board revision.

Lighting state separates the user request, device-confirmed value, temporary preview, and display-off intent. User brightness is 10–100; true zero belongs to display-off and cleanup paths. The temporary brightness curve is a low-light integration budget, not evidence of optical linearity, actual PWM frequency, flicker-free behavior, or thermal safety.

## Shutdown boundary

The application can request an operating-system shutdown and perform bounded audio mute, light zeroing, and settings flush after the system has decided to stop. Final power removal belongs to the kernel and hardware power chain; user-space code must not drive the final cut-off GPIO. Any chain that removes total power requires a person to verify it against the wiring plan and cannot be replaced by automation.

## Data, privacy, and security

Runtime data can include:

- SQLite settings and pairing tokens;
- imported LRC files and manual bindings;
- rotating logs and redacted diagnostic archives;
- Wi-Fi SSIDs and network status;
- track metadata sent to an online lyrics provider;
- AirPlay, Spotify, or Bluetooth track, device, and session metadata.

None belongs in a source release. Exclude the default `software/var/` runtime directory. Logs scrub common keys, Authorization headers, cookies, subscription addresses, and URL userinfo before writing. Diagnostic ZIP files exclude lyrics text, pairing tokens, and cookies and have a 2 MiB hard limit. Redaction lowers risk, but a human should still inspect diagnostics before publishing them.

LAN authorization uses on-device pairing, an HttpOnly cookie, Host/Origin checks, and failure rate limits. Transport remains HTTP and provides no link confidentiality. Access across an untrusted network requires a separately reviewed TLS reverse proxy or trusted tunnel.

Authorization answers who may call the LAN API; it does not make the browser a secure administration plane. The display and pairing-code APIs are loopback-only. A six-digit code expires after 120 seconds; five failures lock the source for 300 seconds. The server stores only SHA-256 of random tokens. A Wi-Fi password stays out of state/logs but still crosses plain HTTP and briefly appears in the `nmcli` argv, so provisioning is limited to a trusted LAN and single-user device.

## Third-party components and licensing

The project license covers only material that this repository is entitled to license. It does not replace the terms for dependencies, online lyrics, music services, or user-imported content:

- generate a third-party inventory for the exact Python requirements and npm lockfile shipped, preserving required license texts and notices;
- the current npm closure is not MIT-only: it also declares Apache-2.0, BSD-3-Clause, ISC, and CC-BY-4.0 data in `caniuse-lite`;
- Spotify Soloist, Shairport Sync, NQPTP, BlueZ, PipeWire, Chromium, and operating-system packages are external components installed under their own sources and terms; their presence does not grant this repository redistribution rights;
- Spotify, AirPlay, and Bluetooth names or marks may be third-party trademarks;
- LRC text, cover art, and online lyrics have separate copyright or service terms. Keep bundled samples original or clearly licensed, and do not redistribute user imports through diagnostics or release archives.

Before each release, generate an SBOM/NOTICE from the lockfiles and review the root project license, source headers, license banners in built output, and every packaged asset. Repeat the review after dependency changes rather than reusing an older inventory.

## Configuration sources of truth

| File | Responsibility |
|---|---|
| `config/themes.json` | theme metadata read by both frontend and backend |
| `config/display_profile.json` | resolution, safe area, and occlusion geometry |
| `config/menu.json` | menu tree, timeouts, steps, and unavailable reasons |
| `config/sources.json` | product output, source selectors, routing, and volume policy |
| `config/spotify.json` | provider, lifecycle, and update policy |
| `config/hardware_k11c.json` | reference input/dimmer profile for one board |

Changing configuration changes product behavior. USB identities, PipeWire selectors, GPIO lines, serial addresses, and brightness curves require fresh evidence from the target device. Copying reference values is not acceptance evidence.

## Current limitations

As of 2026-10-14, the current code passes the complete hardware-free test suite, but the public documentation does not claim product-level acceptance for:

- combined operation of the current software with physical GPIO, EC11, DRI dimming, and FLOG output;
- unique stream/output matching and audible output from `device --source auto` on the current PipeWire graph;
- product integration of Bluetooth pairing and AVRCP metadata/position;
- installation, sandboxing, automatic startup, and long-term stability of the kiosk systemd templates on the target image;
- display EDID, startup flicker, optical uniformity, temperature, and long-duration operation;
- final power cut and the complete shutdown chain;
- performance, frame rate, memory, disk-write, and long-duration leak measurements.

Passing automated tests proves the covered logic against injected boundaries. It does not verify a physical product. See [Device deployment](https://github.com/aning0922/Transparent-Speaker/wiki/Device-Deployment_EN) for the staged deployment and acceptance gates.

# Configuration Reference

This page lists the command-line options and JSON fields read by the current public software. Example values come from committed configuration; they do not prove that another device has the same nodes, pins, USB identity, or safe brightness. Copy configuration locally and verify every field before device deployment. A reference profile is a structural template and a set of hypotheses to test.

[中文](https://github.com/aning0922/Transparent-Speaker/wiki/Configuration) · [Quickstart](https://github.com/aning0922/Transparent-Speaker/wiki/Software-Quickstart_EN) · [API reference](https://github.com/aning0922/Transparent-Speaker/wiki/API-Reference_EN) · [Device deployment](https://github.com/aning0922/Transparent-Speaker/wiki/Device-Deployment_EN) · [Troubleshooting](https://github.com/aning0922/Transparent-Speaker/wiki/Troubleshooting_EN)

## CLI

From the repository root, ask the current program for its own help:

```sh
.venv/bin/python software/app.py --help
```

| Option | Type / choices | Default | Purpose |
|---|---|---|---|
| `--mode` | `desktop_demo`, `device` | `desktop_demo` | simulated external boundaries or target-device boundaries |
| `--host` | address string | `127.0.0.1` | Uvicorn bind address; `0.0.0.0` exposes the service to the LAN |
| `--port` | integer | `8000` | HTTP/WebSocket port |
| `--settings` | path | `software/var/settings.db` | SQLite settings, lyrics bindings, and pairing tokens |
| `--assets` | path | `software/sample_assets` | local demo tracks and LRC directory |
| `--log-requests` | flag | off | enable Uvicorn access logging |
| `--online-lyrics` | flag | off | allow LRCLIB queries with track metadata |
| `--source` | `spotify`, `airplay`, `auto` | unset | explicitly start real sources in `device`; omission starts no receiver |
| `--spotify-config` | path | unset | Spotify/Soloist JSON, used with `spotify` or `auto` |
| `--airplay-config` | path | unset | `sources.json` containing `airplay.metadata_pipe` |
| `--airplay-fifo` | path | unset | direct FIFO override; mutually exclusive with `--airplay-config` |
| `--hardware-config` | path | unset | explicitly enable GPIO/evdev and dimmer; omission accesses neither |
| `--print-capabilities` | flag | off | print capability JSON for the selected composition, stop it, and exit |
| `--log-dir` | path | `logs/` beside the settings database | override rotating-log directory |

`--print-capabilities` still constructs the selected runtime. Never combine `--mode device --hardware-config ...` on a development computer. The safe default check is:

```sh
.venv/bin/python software/app.py --print-capabilities
```

## Runtime data and persistence

The settings database parent is the runtime-data root. Logs use `logs/`; imported lyrics use `lyrics/`. The default root is `software/var/`. Volume, brightness, theme, and visual mode persist. Lyrics offset and manual lyrics bindings persist per track. Mute and display-off intent reset on restart.

Code defaults warn below 1 GiB free and reject new disk writes below 256 MiB. Imported lyrics are capped at 64 MiB / 500 files. Rotating logs budget about 25 MiB. One LRC is limited to 64 KiB by both HTTP and parsing. These limits currently have no configuration-file override.

There is no global factory-reset API. If the database schema is newer than the program, startup exits with 78 to prevent an old build from overwriting user data. Back up and upgrade first. Do not move, delete, or edit the database while the service is running.

## Python dependency lock

`software/requirements.txt` begins with `-c constraints-release.txt` and then lists direct runtime dependencies. The current web stack explicitly pins FastAPI 0.143.0 and Starlette 1.3.1. `requirements-dev.txt` includes runtime requirements and adds test dependencies, so normal `pip install -r ...` uses the same constraints automatically. Treat all three files as one unit for packaging, copying, and SBOM generation; moving requirements alone breaks the relative constraint reference.

## `config/sources.json`

Source: [sources.json](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/software/config/sources.json). The loader requires the structure below. Missing fields fail startup except optional `note`, `evidence`, and `stream_selectors`.

| Section | Fields | Committed value / constraint |
|---|---|---|
| root | `schema_version` | committed as `1`; the current loader does not consume it |
| root | `evidence` | optional explanatory text |
| `product_output` | `endpoint_id`, `node_name`, `label`, `kind`, `direction` | output descriptor; committed `node_name` is empty, so runtime discovery and USB identity remain mandatory |
| `product_output` | `usb_vendor_id`, `usb_product_id` | four lowercase/uppercase hexadecimal digits each; committed `8888:1719` is the current reference identity |
| `route_policy` | `mix_sources` | must be `false` |
| `route_policy` | `auto_resume_previous` | must be `false` |
| `route_policy` | `allow_unknown_outputs` | must be `false` |
| `route_policy` | `require_product_output` | must be `true` |
| `volume_guard` | `initial_volume` | `0..100` and no higher than ceiling; committed `20` |
| `volume_guard` | `ceiling` | `1..100`; committed `70` |
| `volume_guard` | `mute_before_route` | boolean; committed `true` |
| `sources.{spotify,airplay,bluetooth}` | `enabled`, `engine`, `priority` | all three entries required; priorities must be unique |
| `stream_selectors.spotify/airplay` | PipeWire property object | whole block optional; keys limited to `application.name`, `application.process.binary`, `target.object`, with non-empty string values |
| `airplay` | `metadata_pipe`, `service_name`, `nqptp_service` | required strings |
| `airplay` | `backend_preference` | non-empty and first item must be `pa` |
| `airplay` | `airplay2`, `classic_fallback` | `airplay2` must be `true`; fallback is a boolean policy |
| `airplay` | `instances`, `udp_ports` | exactly one instance; port set exactly `319, 320` |
| `bluetooth` | `adapter`, `codec_preference`, `node_template` | codec list non-empty; template uses `{address}` |
| `bluetooth` | `auto_connect`, `require_explicit_pairing` | must be `false` and `true`, respectively |
| `bluetooth` | `flog_bluetooth_policy` | `keep_unpaired_or_fixed_usb` or `fixed_usb_required` |

The committed stream selectors name historical silent bench sinks. They are not a product PipeWire graph. Prove that every selector matches exactly one stream in the current device `pw-dump` before enabling it.

## `config/spotify.json`

Source: [spotify.json](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/software/config/spotify.json). The file stores an API-key **file path**, never the key value.

- `provider` is `soloist` or `librespot`, and the selected provider must have `enabled=true`.
- `providers` contains both kinds and exactly one `mode=primary`.
- `fallback_enabled` must currently be `false`; automatic fallback is rejected.
- Committed `soloist.ws_bind` is `127.0.0.1:0`; retain loopback binding.
- `ws_addr_file` / `ws_port_file` default to `ws.addr` / `ws.port` when omitted.
- `data_dir`, `cache_dir`, `install_root`, and `api_key_file` are required.
- `version_dir_prefix` defaults to `soloist-`; `keep_versions` defaults to 2 and must be at least 2.
- Service-name defaults are `soloist.service`, `soloist-update.service`, and `soloist-update.timer`.
- `build_ttl_days` defaults to 90 and must be positive; `check_interval_hours` defaults to 24.
- `ws_wait_timeout_s`, `health_timeout_s`, and `command_timeout_s` default to 15, 20, and 5 seconds.
- Update thresholds satisfy `check ≥ auto_update ≥ daily_reminder ≥ critical > 0`; committed values are 45/30/14/3 days. `defer_normal_update_while_playing` defaults to `true`.

The repository does not bundle a Soloist binary or release URL. Do not invent a URL to fill that gap. Verify the external component source, license, credential permissions, and version separately.

## `config/hardware_k11c.json`

Source: [hardware_k11c.json](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/software/config/hardware_k11c.json). This is a **K11C reference profile**, not discovery output. Unknown fields are rejected, and the text read from `board.model_path` must exactly equal `expected_model`.

Root fields are `schema_version=1`, a non-empty `profile_id`, `board`, `input`, and `dimmer`.

`input.backend` choices:

- `disabled`: no other input field is accepted;
- `gpio`: requires `chip_path`, nullable `expected_name`, `expected_label`, `expected_lines`, `line_a`, `line_b`, `line_key`, `lock_path`, and `debounce_ms`; optional `reconnect_cooldown_ms` defaults to 500;
- `evdev`: requires exact `rotate_device`, `press_device`, `rotation_codes`, and `key_codes`; `press_value` defaults to 1 and `pointer_bits` to 64.

`dimmer` requires `enabled`, `port`, `baudrate`, `bytesize`, `parity`, `stopbits`, `timeout_ms`, `slave_address`, `expected_pid`, `expected_vid`, `divider`, and `brightness_curve`. The H1 loader deliberately accepts only PID/VID `49202/13123`, address 50, and 9600 8N1. Timeout is 10–5000 ms; divider is 0–255; reconnect cooldown defaults to 1000 ms and permits 50–60000 ms. The curve is an ordered `{user,duty}` point list. The committed `0→0, 10→1, 100→8` curve is a low-light integration budget, not evidence of optical linearity, flicker-free operation, or thermal safety.

## Menu, display, and theme configuration

These files have no CLI override and are loaded from fixed code paths.

- [menu.json](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/software/config/menu.json): `schema_version=1`; debounce 25 ms, long press 900 ms, menu/edit/confirm timeouts 10/20/10 seconds, overlay 1200 ms; volume step 2, brightness 10–100/step 5, lyrics offset -2000..2000 ms/step 50. Menus have at most three levels, and item kinds/actions must be registered by the loader.
- [display_profile.json](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/software/config/display_profile.json): resolution, panel dimensions, safe margins, occlusion circles, and three lyric bands. Each margin is 0–45%; `alignment` is `common_column` or `per_band`. This is offline geometry; runtime does not load CAD.
- [themes.json](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/software/config/themes.json): a non-empty catalog with unique IDs. A new theme also needs a registered implementation in `ui/src/themes/` and a rebuilt `ui/dist/`.

## Copy-and-edit workflow

These commands only create ordinary file copies; they access no hardware:

```sh
mkdir -p /tmp/transparent-speaker-config
cp software/config/sources.json /tmp/transparent-speaker-config/sources.json
cp software/config/spotify.json /tmp/transparent-speaker-config/spotify.json
cp software/config/hardware_k11c.json /tmp/transparent-speaker-config/hardware.json
```

Check JSON syntax:

```sh
.venv/bin/python -m json.tool /tmp/transparent-speaker-config/sources.json >/dev/null
.venv/bin/python -m json.tool /tmp/transparent-speaker-config/spotify.json >/dev/null
.venv/bin/python -m json.tool /tmp/transparent-speaker-config/hardware.json >/dev/null
```

Run loader-level validation after entering real target values. A parsable hardware profile does not prove board identity, wiring, or the device. Board identity is compared only when `device --hardware-config` composes the hardware runtime. Follow [Device deployment](https://github.com/aning0922/Transparent-Speaker/wiki/Device-Deployment_EN) for staged enablement.

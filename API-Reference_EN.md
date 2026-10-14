# API Reference

The current protocol is served by one FastAPI process. OpenAPI JSON is available at `/api/openapi.json`; interactive documentation UIs are disabled. This page follows the [API implementation](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/software/transparent_speaker/api/app.py), [command dispatcher](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/software/transparent_speaker/application/dispatcher.py), and state contract tests.

[中文](https://github.com/aning0922/Transparent-Speaker/wiki/API-Reference) · [Quickstart](https://github.com/aning0922/Transparent-Speaker/wiki/Software-Quickstart_EN) · [Configuration](https://github.com/aning0922/Transparent-Speaker/wiki/Configuration_EN) · [Software architecture](https://github.com/aning0922/Transparent-Speaker/wiki/Software-Architecture_EN) · [Troubleshooting](https://github.com/aning0922/Transparent-Speaker/wiki/Troubleshooting_EN)

## Base URL, authorization, and guards

The default base URL is `http://127.0.0.1:8000`. Loopback clients are exempt from pairing. Every non-loopback client needs a valid HttpOnly `speaker_token` cookie. `/control` is reachable on the LAN; `/display`, `GET/POST /api/pair/status|start`, and `DELETE /api/pair/devices` are loopback-only.

Host must be a loopback, private/link-local IP literal, `localhost`, or a `.local` name. Browser writes and WebSockets require an Origin matching Host; non-browser clients may omit Origin. The request guard rejects a declared `Content-Length` above 64 KiB with 413; LRC import independently enforces a 64 KiB content limit.

Pairing flow:

```sh
# Run on the device only: read the current code or start a new 120-second session
curl -s http://127.0.0.1:8000/api/pair/status
curl -s -X POST http://127.0.0.1:8000/api/pair/start

# Run on a LAN client; replace address and code with the actual values
curl -s -c speaker.cookies \
  -H 'Content-Type: application/json' \
  -H 'Origin: http://192.168.1.20:8000' \
  -d '{"code":"123456","label":"API client"}' \
  http://192.168.1.20:8000/api/pair/redeem

curl -s -b speaker.cookies http://192.168.1.20:8000/api/state
```

LAN transport is plain HTTP, so same-network observers may see cookies and content. Never commit the example cookie file. Five failed pairings lock the source for 300 seconds.

## Routes

| Method | Path | Request | Success response |
|---|---|---|---|
| `GET` | `/api/openapi.json` | none | OpenAPI schema |
| `GET` | `/api/state` | none | full `DeviceState` snapshot |
| `GET` | `/api/capabilities` | none | runtime profile, themes, hardware/service capability and evidence states |
| `GET` | `/api/health` | none | `{all_ok, entries[]}` |
| `GET` | `/api/diagnostics/report` | none | redacted diagnostics JSON |
| `GET` | `/api/diagnostics` | none | redacted ZIP with `Cache-Control: no-store` |
| `GET` | `/api/time` | none | `mono_now`, `boot_id`, `state_revision`, `run_mode`, `wall_clock` |
| `GET` | `/api/network` | optional `scan=1` | `{status, visible, scan_error}`; no scan by default |
| `GET` | `/api/lyrics/document` | optional `id` | `{document_revision, document}` |
| `GET` | `/api/lyrics/candidates` | none | current track, status, selected ID, and candidates |
| `GET` | `/api/cover/{cover_id}` | content hash | cached image bytes; a missing image is a normal 404 |
| `POST` | `/api/lyrics/import` | UTF-8 `text/plain`; optional percent-encoded `X-Lyrics-Filename` | `{ok, document_id, lines, byte_size, original_name}` |
| `POST` | `/api/commands` | `CommandEnvelope` JSON | `CommandResult` JSON |
| `POST` | `/api/control` | same; legacy `{action,value}` accepted | `CommandResult` JSON |
| `GET` | `/api/pair/status` | loopback | code state and paired-device labels |
| `POST` | `/api/pair/start` | loopback | new six-digit code state |
| `POST` | `/api/pair/redeem` | `{code,label}` | sets `speaker_token` cookie |
| `DELETE` | `/api/pair/devices` | loopback | revoke all tokens and return count |
| `WS` | `/ws/events` | Cookie/Origin rules above | snapshot, events, keepalive, resync |
| `GET` | `/`, `/display`, `/control`, `/assets/...` | pages/assets | `/` redirects 302 to `/control` |

Each HTTP response that passes middleware includes `X-Run-Mode: desktop_demo|device`.

## State snapshot schema

`GET /api/state` has these fixed top-level sections and fields:

| Section | Fields |
|---|---|
| root | `schema_version`, `state_revision`, `timeline_epoch`, `run_mode` |
| `system` | `status`, `boot_id`, `notes`, `wall_clock` |
| `playback` | `status`, `track_play_id`, `error`, `track` |
| `timeline` | `position_ms`, `duration_ms`, `mono_now`, `time_quality`, `anchor` |
| `source` | `current`, `label`, `simulated`, `session_id`, `takeover`, `capabilities` |
| `output` | `device_id`, `device_label`, `available`, `simulated`, `volume`, `muted`, `ceiling`, `volume_writeback`, `preset` |
| `display` | `mode`, `off_reason`, `brightness_requested`, `brightness_simulated`, `brightness_confirmed`, `illumination_duty`, `illumination_enabled`, `theme_id`, `visual_mode` |
| `lyrics` | `status`, `document_id`, `provider`, `kind`, `match_note`, `user_offset_ms`, `request_id`, `document_revision`, `candidate_count`, `error` |
| `health` | `all_ok`, `entries`; each entry has `key,label,status,detail,simulated` |
| `interaction` | `mode`, `menu_path`, `selected_index`, `edit`, `pending_action`, `expires_in_ms`, `overlay`, `menu` |

`playback.track` is null or `{source_id, track_id, title, artists, album, version_note, duration_ms, cover_id}`. `timeline.anchor` is null or `{position_ms, mono_anchor, rate, domain, duration_ms}`. Treat unknown fields as forward-compatible extensions and never depend on JSON field order.

Key enums: `run_mode=desktop_demo|device`; lyrics status is `idle|loading|ready|ambiguous|not_found|instrumental|error`; interaction mode is `normal|menu|edit_value|confirm|screen_off`; visual mode is `show|focus|dim`.

## Command envelope and result

Request schema:

```json
{
  "action": "set_volume",
  "params": {"volume": 30},
  "command_id": "cli-20261014-0001",
  "expected_revision": 42
}
```

`action` is a required non-empty string. Omitted `params` becomes `{}`. `command_id` and `expected_revision` are optional at the protocol level, but writing clients should use both. The server retains the latest 256 non-empty command IDs. A duplicate returns the original result with `duplicated=true` and does not execute twice. A mismatched revision returns `rejected/revision_conflict`. The web client refreshes state and retries once with a new ID and current revision.

Result schema:

```json
{
  "command_id": "cli-20261014-0001",
  "action": "set_volume",
  "status": "applied",
  "ok": true,
  "reason": "",
  "code": "",
  "state_revision": 43,
  "duplicated": false
}
```

`status` is `accepted|applied|rejected|timed_out|unknown`. `ok=true` means accepted or applied. An accepted device operation may still await readback or receiver confirmation; continue observing state and health events.

Actions and parameters:

| action | params | Meaning |
|---|---|---|
| `play`, `pause`, `toggle_play_pause`, `stop`, `next`, `previous` | `{}` | transport |
| `seek` | `position_ms` | target milliseconds |
| `set_volume` | `volume` | integer clamped to 0..ceiling |
| `adjust_volume` | `delta` | relative integer |
| `toggle_mute` | `{}` | mute is not persistent |
| `network_connect` | `ssid`, optional `password` | password does not enter state/logs; LAN HTTP is unencrypted |
| `network_forget` | `ssid` | remove saved network |
| `set_display_mode` | `mode=on|user_off|auto_idle` | display intent is not persistent |
| `set_visual_mode` | `mode=show|focus|dim` | persistent; old `night` normalizes to `dim` |
| `toggle_display_sleep` | `{}` | toggle `on` / `user_off` |
| `set_brightness` | `brightness` | integer clamped to 10..100; hardware may return accepted first |
| `set_theme` | `theme_id` | `lyrics-default` or `lyrics-quiet` |
| `rotate` | `delta` | input-layer rotation |
| `press` | `duration_ms` | completed press |
| `press_start`, `press_end` | `{}` | server-timed down/up pair |
| `select_lyrics` | `document_id` | must be a current candidate |
| `clear_lyrics_override` | `{}` | clear binding; may delete its local import |
| `set_lyrics_offset` | `offset_ms` | current track, milliseconds |
| `adjust_lyrics_offset` | `delta_ms` | relative milliseconds |
| `reload_lyrics` | `{}` | invalidate and rerun current query |
| `shutdown`, `restart` | optional `reason` | system side effect; rejected in demo. Do not invoke as an automated probe |

There is no `bluetooth_pair` dispatcher action. The current menu marks that capability unavailable; a direct call returns `unknown_action`.

## Safe `curl` examples

These run against loopback `desktop_demo` and touch no hardware:

```sh
BASE=http://127.0.0.1:8000

curl -s "$BASE/api/state"
REV=$(curl -s "$BASE/api/state" | .venv/bin/python -c \
  'import json,sys; print(json.load(sys.stdin)["state_revision"])')

curl -s -H 'Content-Type: application/json' \
  -d "{\"action\":\"set_volume\",\"params\":{\"volume\":25},\"command_id\":\"curl-volume-001\",\"expected_revision\":$REV}" \
  "$BASE/api/commands"
```

An LRC import needs a loaded current track:

```sh
curl -s -H 'Content-Type: application/json' \
  -d '{"action":"play","params":{},"command_id":"curl-play-001"}' \
  "$BASE/api/commands"

curl -s -X POST -H 'Content-Type: text/plain; charset=utf-8' \
  -H 'X-Lyrics-Filename: demo.lrc' \
  --data-binary @software/sample_assets/demo_track.lrc \
  "$BASE/api/lyrics/import"
```

## WebSocket

The first message from `ws://127.0.0.1:8000/ws/events` is:

```json
{
  "type": "snapshot",
  "state_revision": 42,
  "timeline_epoch": 3,
  "boot_id": "...",
  "payload": {"schema_version": 1}
}
```

Later state events are `{type,state_revision,timeline_epoch,payload}`. After 15 seconds without an event the server sends `{"type":"keepalive"}`. A lagging subscriber receives `{"type":"resync","reason":"lagged"}` and the connection closes; reconnect and accept a new full snapshot. Event `type` is extensible. Apply revisions in order and resync after a gap.

If `websocat` is installed, observe loopback read-only events with:

```sh
websocat ws://127.0.0.1:8000/ws/events
```

Non-loopback WebSockets need the browser cookie and correct Origin. Failure close codes are `4401` for unauthorized and `4403` for Host/Origin rejection. The server's policy close uses `1008`.

## Error model

Guard and HTTP-validation errors use non-2xx status plus this wrapper:

```json
{"error":{"code":"unauthorized","message":"pairing required...","detail":"optional"}}
```

Common codes: `host_not_allowed` 403, `origin_not_allowed` 403, `loopback_only` 403, `unauthorized` 401, `body_too_large` 413, `invalid_json`/`missing_action`/`invalid_params`/`invalid_revision` 400, `pairing_failed` 401, `too_many_attempts` 429, `lyrics_unavailable` 404, and `diagnostics_unavailable` 503.

LRC parse/storage `DomainError` responses currently use direct `{code,message,detail?}` with 400, without the outer `error`. Semantic command failure normally remains HTTP 200 and uses `CommandResult.ok=false`, `status=rejected|timed_out|unknown`, and a code such as `revision_conflict`, `unknown_action`, `no_track`, `unknown_candidate`, `source_unconfirmed`, or `device_unavailable`. Clients must inspect both HTTP status and command-body `ok`.

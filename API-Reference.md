# API 参考

当前协议由单进程 FastAPI 服务提供。OpenAPI JSON 位于 `/api/openapi.json`，交互文档 UI 被关闭。以下内容以 [API 实现](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/software/transparent_speaker/api/app.py)、[命令分派器](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/software/transparent_speaker/application/dispatcher.py) 和状态契约测试为准。

[English](https://github.com/aning0922/Transparent-Speaker/wiki/API-Reference_EN) · [快速开始](https://github.com/aning0922/Transparent-Speaker/wiki/Software-Quickstart) · [配置参考](https://github.com/aning0922/Transparent-Speaker/wiki/Configuration) · [软件架构](https://github.com/aning0922/Transparent-Speaker/wiki/Software-Architecture) · [故障排查](https://github.com/aning0922/Transparent-Speaker/wiki/Troubleshooting)

## 基址、认证与请求守卫

默认基址为 `http://127.0.0.1:8000`。回环来源免配对；非回环来源必须带有效的 `speaker_token` HttpOnly Cookie。`/control` 可在局域网打开，`/display`、`GET/POST /api/pair/status|start` 和 `DELETE /api/pair/devices` 只允许回环来源。

所有请求的 Host 必须是 loopback、私网/链路本地 IP 字面量、`localhost` 或 `.local` 名称。浏览器写请求和 WebSocket 的 Origin 必须与 Host 同源；非浏览器客户端可省略 Origin。声明的 `Content-Length` 超过 64 KiB 时，请求守卫以 413 拒绝；LRC 导入层还会独立执行 64 KiB 内容上限。

配对流程：

```sh
# 只在设备本机执行：读取当前 6 位码，或开始新的 120 秒会话
curl -s http://127.0.0.1:8000/api/pair/status
curl -s -X POST http://127.0.0.1:8000/api/pair/start

# 在局域网客户端执行；把地址和码替换为设备实际值
curl -s -c speaker.cookies \
  -H 'Content-Type: application/json' \
  -H 'Origin: http://192.168.1.20:8000' \
  -d '{"code":"123456","label":"API client"}' \
  http://192.168.1.20:8000/api/pair/redeem

# 后续请求带 Cookie
curl -s -b speaker.cookies http://192.168.1.20:8000/api/state
```

局域网是明文 HTTP，Cookie 和请求内容可能被同网段观察。示例 cookie 文件不要提交。连续 5 次错误配对会锁定来源 300 秒。

## 路由

| 方法 | 路径 | 请求 | 成功响应 |
|---|---|---|---|
| `GET` | `/api/openapi.json` | 无 | OpenAPI schema |
| `GET` | `/api/state` | 无 | 完整 `DeviceState` 快照 |
| `GET` | `/api/capabilities` | 无 | 运行配置、主题、硬件/服务能力及证据状态 |
| `GET` | `/api/health` | 无 | `{all_ok, entries[]}` |
| `GET` | `/api/diagnostics/report` | 无 | 脱敏诊断 JSON |
| `GET` | `/api/diagnostics` | 无 | 脱敏 ZIP，`Cache-Control: no-store` |
| `GET` | `/api/time` | 无 | `mono_now`, `boot_id`, `state_revision`, `run_mode`, `wall_clock` |
| `GET` | `/api/network` | `scan=1` 可选 | `{status, visible, scan_error}`；默认不扫描 |
| `GET` | `/api/lyrics/document` | `id` 可选 | `{document_revision, document}` |
| `GET` | `/api/lyrics/candidates` | 无 | 当前曲目、状态、选择项和候选列表 |
| `GET` | `/api/cover/{cover_id}` | 内容哈希 | 缓存图像字节；无图是正常 404 |
| `POST` | `/api/lyrics/import` | UTF-8 `text/plain`；可带百分号编码的 `X-Lyrics-Filename` | `{ok, document_id, lines, byte_size, original_name}` |
| `POST` | `/api/commands` | `CommandEnvelope` JSON | `CommandResult` JSON |
| `POST` | `/api/control` | 同上；兼容旧 `{action,value}` | `CommandResult` JSON |
| `GET` | `/api/pair/status` | 回环 | 当前码状态和已配对设备标签 |
| `POST` | `/api/pair/start` | 回环 | 新的 6 位配对码状态 |
| `POST` | `/api/pair/redeem` | `{code,label}` | 设置 `speaker_token` Cookie |
| `DELETE` | `/api/pair/devices` | 回环 | 撤销全部令牌及数量 |
| `WS` | `/ws/events` | Cookie/Origin 同上 | 快照、事件、keepalive、resync |
| `GET` | `/`, `/display`, `/control`, `/assets/...` | 页面/静态资源 | `/` 302 到 `/control` |

每个成功经过 HTTP 中间件的响应都带 `X-Run-Mode: desktop_demo|device`。

## 状态快照 schema

`GET /api/state` 顶层字段固定为：

| 分区 | 字段 |
|---|---|
| 根 | `schema_version`, `state_revision`, `timeline_epoch`, `run_mode` |
| `system` | `status`, `boot_id`, `notes`, `wall_clock` |
| `playback` | `status`, `track_play_id`, `error`, `track` |
| `timeline` | `position_ms`, `duration_ms`, `mono_now`, `time_quality`, `anchor` |
| `source` | `current`, `label`, `simulated`, `session_id`, `takeover`, `capabilities` |
| `output` | `device_id`, `device_label`, `available`, `simulated`, `volume`, `muted`, `ceiling`, `volume_writeback`, `preset` |
| `display` | `mode`, `off_reason`, `brightness_requested`, `brightness_simulated`, `brightness_confirmed`, `illumination_duty`, `illumination_enabled`, `theme_id`, `visual_mode` |
| `lyrics` | `status`, `document_id`, `provider`, `kind`, `match_note`, `user_offset_ms`, `request_id`, `document_revision`, `candidate_count`, `error` |
| `health` | `all_ok`, `entries`；每项为 `key,label,status,detail,simulated` |
| `interaction` | `mode`, `menu_path`, `selected_index`, `edit`, `pending_action`, `expires_in_ms`, `overlay`, `menu` |

`playback.track` 为 null 或 `{source_id, track_id, title, artists, album, version_note, duration_ms, cover_id}`。`timeline.anchor` 为 null 或 `{position_ms, mono_anchor, rate, domain, duration_ms}`。客户端应把未知字段当向前兼容扩展，不要以字段顺序解析 JSON。

关键枚举：`run_mode=desktop_demo|device`；歌词状态为 `idle|loading|ready|ambiguous|not_found|instrumental|error`；交互模式为 `normal|menu|edit_value|confirm|screen_off`；视觉模式为 `show|focus|dim`。

## 命令信封与结果

请求 schema：

```json
{
  "action": "set_volume",
  "params": {"volume": 30},
  "command_id": "cli-20261014-0001",
  "expected_revision": 42
}
```

`action` 必填非空；`params` 省略时为 `{}`；`command_id` 和 `expected_revision` 可省略，但写客户端应同时使用。服务端缓存最近 256 个非空 command ID；重复 ID 返回原结果并设置 `duplicated=true`，不会再次执行。`expected_revision` 与当前 `state_revision` 不同时，命令结果为 `rejected/revision_conflict`。前端做法是刷新状态，再用新的 command ID 和 revision 最多重试一次。

结果 schema：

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

`status` 为 `accepted|applied|rejected|timed_out|unknown`。`ok=true` 只表示 accepted/applied；`accepted` 仍可能等待设备读回或接收器确认，调用方应继续观察状态/健康事件。

实际动作和参数：

| action | params | 说明 |
|---|---|---|
| `play`, `pause`, `toggle_play_pause`, `stop`, `next`, `previous` | `{}` | 播放控制 |
| `seek` | `position_ms` | 目标毫秒 |
| `set_volume` | `volume` | 整数，按 0..ceiling 夹取 |
| `adjust_volume` | `delta` | 相对整数 |
| `toggle_mute` | `{}` | 静音不持久化 |
| `network_connect` | `ssid`, 可选 `password` | 密码不进入状态/日志；局域网 HTTP 无加密 |
| `network_forget` | `ssid` | 删除已保存网络 |
| `set_display_mode` | `mode=on|user_off|auto_idle` | 屏幕意图不持久化 |
| `set_visual_mode` | `mode=show|focus|dim` | 持久化；旧值 `night` 归一为 `dim` |
| `toggle_display_sleep` | `{}` | `on` 与 `user_off` 切换 |
| `set_brightness` | `brightness` | 整数，夹取到 10..100；真实设备可能先返回 accepted |
| `set_theme` | `theme_id` | 当前为 `lyrics-default` 或 `lyrics-quiet` |
| `rotate` | `delta` | 输入层旋转事件 |
| `press` | `duration_ms` | 已完成的一次按压 |
| `press_start`, `press_end` | `{}` | 由服务端计时的按下/松开 |
| `select_lyrics` | `document_id` | 只能选择当前候选 |
| `clear_lyrics_override` | `{}` | 清除人工绑定；可能删除对应本地导入 |
| `set_lyrics_offset` | `offset_ms` | 当前曲目，毫秒 |
| `adjust_lyrics_offset` | `delta_ms` | 当前值上的相对毫秒 |
| `reload_lyrics` | `{}` | 使当前查询缓存失效并重查 |
| `shutdown`, `restart` | 可选 `reason` | 系统副作用；桌面演示拒绝。不要用自动化探测调用 |

`bluetooth_pair` 没有 dispatcher action，当前菜单会在能力层显示不可用；直接调用得到 `unknown_action`。

## 安全的 `curl` 示例

以下示例在 `desktop_demo` 回环接口运行，不接触硬件：

```sh
BASE=http://127.0.0.1:8000

curl -s "$BASE/api/state"
REV=$(curl -s "$BASE/api/state" | .venv/bin/python -c \
  'import json,sys; print(json.load(sys.stdin)["state_revision"])')

curl -s -H 'Content-Type: application/json' \
  -d "{\"action\":\"set_volume\",\"params\":{\"volume\":25},\"command_id\":\"curl-volume-001\",\"expected_revision\":$REV}" \
  "$BASE/api/commands"
```

导入 LRC 前必须让当前曲目处于已加载状态：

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

连接 `ws://127.0.0.1:8000/ws/events` 后第一条消息为：

```json
{
  "type": "snapshot",
  "state_revision": 42,
  "timeline_epoch": 3,
  "boot_id": "...",
  "payload": {"schema_version": 1}
}
```

后续状态事件为 `{type,state_revision,timeline_epoch,payload}`。15 秒无事件时服务端发送 `{"type":"keepalive"}`。订阅者落后时收到 `{"type":"resync","reason":"lagged"}`，随后连接关闭；客户端应重连并接受新的完整 snapshot。客户端不应假定事件 `type` 的封闭枚举，应按 revision 应用并在缺口/`resync` 时重取快照。

若安装了 `websocat`，本机只读观察可用：

```sh
websocat ws://127.0.0.1:8000/ws/events
```

非回环 WebSocket 需要浏览器 Cookie 和正确 Origin。失败关闭码：`4401` 未认证、`4403` Host/Origin 拒绝；正常服务端策略关闭使用 `1008`。

## 错误模型

请求守卫/HTTP 校验失败使用非 2xx 与统一外层：

```json
{"error":{"code":"unauthorized","message":"需要配对：...","detail":"可选"}}
```

常见 HTTP code：`host_not_allowed` 403、`origin_not_allowed` 403、`loopback_only` 403、`unauthorized` 401、`body_too_large` 413、`invalid_json`/`missing_action`/`invalid_params`/`invalid_revision` 400、`pairing_failed` 401、`too_many_attempts` 429、`lyrics_unavailable` 404、`diagnostics_unavailable` 503。

LRC 解析和存储的 `DomainError` 当前直接返回 `{code,message,detail?}` 和 400，没有 `error` 外层。命令语义失败通常仍是 HTTP 200，通过 `CommandResult.ok=false`、`status=rejected|timed_out|unknown` 和 `code` 表达，例如 `revision_conflict`、`unknown_action`、`no_track`、`unknown_candidate`、`source_unconfirmed`、`device_unavailable`。客户端必须同时检查 HTTP 状态和命令体的 `ok`。

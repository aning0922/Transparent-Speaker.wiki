# 故障排查

按“症状 → 只读检查 → 处理”排查。先确认 `X-Run-Mode` 和界面的 `DESKTOP DEMO`/`DEVICE` 标识，再判断是模拟环境、配置拒绝、外部组件故障还是实物问题。以下命令不会主动驱动 GPIO、串口、音频或系统电源；任何带 `--hardware-config`、真实 `--source`、音频 tone、配网、重启或关机的动作都不应当作为自动探测。

[English](https://github.com/aning0922/Transparent-Speaker/wiki/Troubleshooting_EN) · [快速开始](https://github.com/aning0922/Transparent-Speaker/wiki/Software-Quickstart) · [配置参考](https://github.com/aning0922/Transparent-Speaker/wiki/Configuration) · [API 参考](https://github.com/aning0922/Transparent-Speaker/wiki/API-Reference) · [设备部署](https://github.com/aning0922/Transparent-Speaker/wiki/Device-Deployment)

## 服务无法启动

**检查**

```sh
.venv/bin/python --version
.venv/bin/python -m pip check
.venv/bin/python software/app.py --help
.venv/bin/python software/app.py --print-capabilities
```

- `ModuleNotFoundError`：确认使用同一 `.venv`，从仓库根目录安装 `software/requirements.txt`。
- “找不到前端产物”：确认 `software/ui/dist/control/index.html` 和 `display/index.html` 存在；如果改过 `ui/src/`，在 `software/ui` 运行 `npm ci && npm run build`。
- 端口占用：用 `lsof -nP -iTCP:8000 -sTCP:LISTEN` 找到占用者，停止你自己的旧实例或改 `--port`。
- 设置 schema 太新并以 78 退出：旧程序故意拒绝数据库。备份设置库，升级到写入该 schema 的程序，或恢复明确兼容的备份。不要直接抹掉数据库；这会丢失设置、歌词绑定和配对令牌。
- JSON 配置报缺字段/未知字段：用 `python -m json.tool` 检查语法，再按 [配置参考](https://github.com/aning0922/Transparent-Speaker/wiki/Configuration) 修正 schema。不要用删除字段的方式绕开严格身份检查。

## 页面打不开或显示 404

**检查**

```sh
curl -i http://127.0.0.1:8000/
curl -i http://127.0.0.1:8000/api/time
curl -i http://127.0.0.1:8000/control
```

- `/` 应返回 302 到 `/control`；`/api/time` 和 `/control` 应为 200。
- 浏览器地址中的端口必须与 `--port` 一致。
- `/display` 从局域网返回 403 `loopback_only` 是设计行为；设备页和配对码只在设备本机打开。
- Host 为公网域名或任意自定义域名时会返回 `host_not_allowed`。使用私网 IP、`localhost` 或设备 `.local` 名称；需要反向代理时应单独审查 Host/Origin/TLS 方案。
- 页面 HTML 能开而资源 404 时，重建 `ui/dist` 并确认没有只提交源码而漏提交产物。

## 控制页要求配对或一直重连

**检查**

```sh
# 设备本机
curl -s http://127.0.0.1:8000/api/pair/status
```

- 手机输入的是当前 6 位码；码只活 120 秒。过期后在设备本机 `POST /api/pair/start`。
- 连续 5 次失败会锁定来源 300 秒。等待锁定结束，不要持续重试。
- 配对后浏览器必须允许站点 Cookie；`speaker_token` 是 HttpOnly，JavaScript 读不到是正常的。
- 地址或端口变化会改变浏览器的 Cookie/同源上下文。用配对时相同的设备地址访问。
- HTTP 401 表示没有有效 Cookie；403 `origin_not_allowed` 表示 Origin 和 Host 不同；WebSocket 4401/4403 对应同类问题。
- 撤销全部设备后，所有手机都需要重新配对。撤销接口只能从设备本机调用。

## 页面连接正常，但按钮“未执行”

查看命令响应，不要只看 HTTP 200。命令语义失败通过 `ok=false` 表示：

```sh
curl -s -H 'Content-Type: application/json' \
  -d '{"action":"set_volume","params":{"volume":25},"command_id":"debug-volume-001"}' \
  http://127.0.0.1:8000/api/commands
```

- `revision_conflict`：重新 `GET /api/state`，使用新 command ID 和当前 `state_revision` 重试一次。
- `unknown_action`：动作不在当前 dispatcher；例如 Bluetooth 配对尚不是可调用命令。
- `no_track`：播放到目标曲目后再做歌词选择、偏移或导入。
- `source_unconfirmed` / `device_unavailable`：读取 `/api/health` 和 `/api/capabilities`；不要把 rejected 当成成功。
- `accepted`：请求已受理但设备/接收器尚未确认；继续等待 WebSocket 状态和健康变化。
- `unknown`：通常是参数类型转换或未预期异常。导出诊断，记录请求体和软件版本，但删除密码/Cookie。

## 桌面演示没有声音、照明或真实网络变化

这是正常行为。确认：

```sh
curl -s http://127.0.0.1:8000/api/state
curl -s http://127.0.0.1:8000/api/capabilities
```

`run_mode` 应为 `desktop_demo`，输出、旋钮、亮度等会标记 `simulated`。桌面演示用于验证业务逻辑和 UI，不能通过参数让它偷偷驱动硬件。需要设备 bring-up 时按 [设备部署](https://github.com/aning0922/Transparent-Speaker/wiki/Device-Deployment) 分阶段操作。

## 歌词未出现、匹配错误或导入失败

- `idle/no_track`：先开始一首曲目。
- `loading` 长时间不结束：查看 health、日志和当前 track 是否频繁变化；切歌会取消旧查询。
- `ambiguous`：在控制页候选列表人工选择，不要反复 reload。
- `not_found`：默认只查本地资源；只有显式 `--online-lyrics` 才访问 LRCLIB。
- 导入 413：文件超过 HTTP 64 KiB 上限。
- `lyrics_parse_error`：文件必须是 UTF-8，并含 `[mm:ss.xx]` 一类时间戳；解析失败不会落盘。
- 导入后仍是旧歌词：确认导入时正在播放正确曲目；读取 `/api/lyrics/candidates` 和 `/api/lyrics/document`。选择/导入是按曲目标识绑定。
- 同步早晚：正偏移让歌词提前，负偏移让歌词推迟。控制页按曲目保存；菜单范围 -2000..2000 ms、步进 50 ms。
- 想重置当前曲目：点“恢复自动匹配”。这会清除人工绑定，并在绑定指向本地导入时删除该文件。它不会清空全库。

不要手动删除 `var/lyrics` 或修改设置数据库来“修复”匹配；二者的一致性由命令处理。

## 设置没有保存或看似被重置

- 音量、亮度、主题和视觉模式应持久化；歌词偏移按曲目保存。
- 静音和熄屏设计为不持久化，重启后复位。
- 菜单编辑中的旋转是预览；短按才提交。长按或编辑超时会恢复进入编辑前的值。
- 手机同时修改同一设置时，菜单条件提交可能返回 `setting_conflict` 并取消旧预览，这是防止静默覆盖。
- 确认 `--settings` 每次指向同一路径，服务账号对父目录有读写权限，磁盘可用空间高于写入下限。
- 设置库应通过应用访问。若需要迁移，先正常停止服务，复制完整数据库和相关运行数据，再保留原备份验证；不要在运行时用 SQLite 工具写库。

## UI 修改后仍显示旧版本

```sh
cd software/ui
npm ci
npm test
npm run typecheck
npm run build
cd ../..
git diff -- software/ui/dist
```

后端只提供 `ui/dist/`，不会在设备上编译 `ui/src/`。强制刷新浏览器后仍旧时，检查实际启动目录是否是当前副本。公开依赖当前应显示 Vite 6.4.4、Vitest 4.1.11；以 `package.json` 和 lockfile 为准。

## `device` 模式显示 degraded 或缺设备

先读取事实：

```sh
curl -s http://127.0.0.1:8000/api/health
curl -s http://127.0.0.1:8000/api/capabilities
curl -s http://127.0.0.1:8000/api/diagnostics/report
```

省略 `--hardware-config` 或 `--source` 时，相关能力缺失是预期结果。不要通过修改状态、放宽 profile 或替换 fake 后端来让面板变绿。

仅在专用设备上做以下只读检查：板型字符串、节点是否存在、权限/组、`pw-dump`/`wpctl status`、服务状态和日志。硬件 profile 解析通过不证明设备存在。串口 readback 不证明实际 PWM；非零 PCM 不证明扬声器发声；metadata 不证明音频已路由。所有真实写入和听音应按部署页安排人员、低风险顺序和回滚点。

## 网络扫描或连接失败

- `GET /api/network` 默认不扫描；使用 `?scan=1` 后看 `scan_error`，空 `visible` 与扫描失败含义不同。
- `desktop_demo` 使用 fake network，连接不会改变主机网络。
- device 模式依赖 NetworkManager/nmcli。先只读检查后端状态与权限，再在可信网络中由人员发起连接。
- 当前没有 AP/hotspot 模式，未联网设备的首次配网不能只靠控制页。
- Wi-Fi 密码通过局域网 HTTP 传输，并在 nmcli 执行窗口出现在本机 argv。不要在不可信网络或多人主机上操作。

## 诊断包无法生成或不适合公开

`/api/diagnostics` 最大 2 MiB；先尝试移除日志后仍超限会返回 `diagnostics_too_large`。检查日志轮转和 `software/var/`/设备数据目录的磁盘状况。

诊断包不会包含歌词正文、配对令牌、Cookie 或 Authorization，但仍可能含曲目名、设备名、SSID、路径和系统指纹。公开前人工检查。不要附加设置库、完整 journal、凭据文件、进程列表或未审查的 `pw-dump`。

## 停止或 systemd 重启循环

- 前台运行用 `Ctrl-C`，等待进程退出。不要用 shutdown/restart API 测活。
- systemd 的 `lyricspeaker.service` 模板对普通失败使用 `Restart=on-failure`，对退出码 78 阻止重启。看到 78 时处理 schema，不要改成无限重试。
- kiosk 等后端最多 30 秒；缺 `curl`、环境文件错误或后端未就绪都会使它退出。先手动运行启动脚本并读 stderr。
- 服务停止后，真实设备的安全状态需要按部署计划人工确认。用户态不得直接驱动最终切电 GPIO，自动排障也不得代替总电源链验收。

## 报告问题时附什么

附上软件 commit/tag、精确启动参数（去掉凭据）、运行模式、复现步骤、命令响应、`/api/health`、`/api/capabilities` 和人工检查后的诊断包。清楚标记证据来自桌面演示、自动测试、只读设备探针、单项实物观察还是完整验收。

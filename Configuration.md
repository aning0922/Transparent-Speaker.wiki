# 配置参考

本页列出公开软件当前实际读取的命令行参数和 JSON 字段。示例值来自提交的配置，不代表另一块设备也具有相同节点、引脚、USB 身份或安全亮度。设备部署前请复制到设备本机，逐字段核对；参考 profile 只能作为结构模板和待验证假设。

[English](https://github.com/aning0922/Transparent-Speaker/wiki/Configuration_EN) · [快速开始](https://github.com/aning0922/Transparent-Speaker/wiki/Software-Quickstart) · [API 参考](https://github.com/aning0922/Transparent-Speaker/wiki/API-Reference) · [设备部署](https://github.com/aning0922/Transparent-Speaker/wiki/Device-Deployment) · [故障排查](https://github.com/aning0922/Transparent-Speaker/wiki/Troubleshooting)

## CLI

从仓库根目录查看当前程序自己的帮助：

```sh
.venv/bin/python software/app.py --help
```

| 参数 | 类型 / 可选值 | 默认值 | 作用 |
|---|---|---|---|
| `--mode` | `desktop_demo`、`device` | `desktop_demo` | 选择模拟外部边界或目标设备边界 |
| `--host` | 地址字符串 | `127.0.0.1` | Uvicorn 监听地址；`0.0.0.0` 会开放到局域网 |
| `--port` | 整数 | `8000` | HTTP/WebSocket 端口 |
| `--settings` | 路径 | `software/var/settings.db` | SQLite 设置、歌词绑定和配对令牌 |
| `--assets` | 路径 | `software/sample_assets` | 本地演示曲目和 LRC 目录 |
| `--log-requests` | 开关 | 关闭 | 打开 Uvicorn access log |
| `--online-lyrics` | 开关 | 关闭 | 允许向 LRCLIB 发送曲目元数据 |
| `--source` | `spotify`、`airplay`、`auto` | 未设置 | 在 `device` 模式显式启动真实音源；省略时不启动接收器 |
| `--spotify-config` | 路径 | 未设置 | Spotify/Soloist JSON；只与 `spotify`/`auto` 使用 |
| `--airplay-config` | 路径 | 未设置 | 含 `airplay.metadata_pipe` 的 `sources.json` |
| `--airplay-fifo` | 路径 | 未设置 | 直接覆盖 AirPlay FIFO；不能与 `--airplay-config` 同时给出 |
| `--hardware-config` | 路径 | 未设置 | 显式启用 GPIO/evdev 与调光器；省略时不访问它们 |
| `--print-capabilities` | 开关 | 关闭 | 打印所选装配的能力 JSON，停止 runtime 后退出 |
| `--log-dir` | 路径 | 设置库同目录下的 `logs/` | 覆盖轮转日志目录 |

`--print-capabilities` 仍会构造所选 runtime。不要在开发电脑上同时使用 `--mode device --hardware-config ...`。安全的默认检查是：

```sh
.venv/bin/python software/app.py --print-capabilities
```

## 运行数据与持久化

设置库父目录是运行数据根；日志位于 `logs/`，导入歌词位于 `lyrics/`。默认根目录是 `software/var/`。音量、亮度、主题和视觉模式持久化，歌词偏移和人工歌词绑定按曲目持久化；静音与熄屏不跨重启恢复。

存储默认阈值来自代码：可用空间低于 1 GiB 报警，低于 256 MiB 拒绝新的落盘写入；导入歌词总量上限 64 MiB / 500 份；日志轮转预算约 25 MiB。单份 LRC 的 HTTP 和解析上限都是 64 KiB。配置文件不提供这些阈值的运行时覆盖项。

程序没有全局恢复出厂设置 API。设置库 schema 比当前程序新时，入口以 78 退出，防止旧版本覆盖用户数据。先备份并升级程序；不要在服务运行时移动、删除或手工修改数据库。

## Python 依赖锁定

`software/requirements.txt` 通过首行 `-c constraints-release.txt` 使用发布 constraints，再列出直接运行依赖。当前 Web 栈明确固定 FastAPI 0.143.0 与 Starlette 1.3.1。`requirements-dev.txt` 引用运行 requirements 并加入测试依赖，所以普通的 `pip install -r ...` 会自动采用同一 constraints。打包、复制或生成 SBOM 时要把三个文件视为同一组；只拿走 requirements 会使相对引用失效。

## `config/sources.json`

源码：[sources.json](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/software/config/sources.json)。加载器要求下列结构；除标为可选的 `note`、`evidence`、`stream_selectors` 外，字段缺失会拒绝启动。

| 区块 | 字段 | 提交值 / 约束 |
|---|---|---|
| 根 | `schema_version` | 提交值 `1`；当前加载器未消费该字段 |
| 根 | `evidence` | 可选说明文字 |
| `product_output` | `endpoint_id`, `node_name`, `label`, `kind`, `direction` | 产品输出描述；提交的 `node_name` 为空，运行时必须靠发现和 USB 身份核验 |
| `product_output` | `usb_vendor_id`, `usb_product_id` | 各为 4 位十六进制字符串；提交值 `8888:1719` 只是当前参考身份 |
| `route_policy` | `mix_sources` | 必须为 `false` |
| `route_policy` | `auto_resume_previous` | 必须为 `false` |
| `route_policy` | `allow_unknown_outputs` | 必须为 `false` |
| `route_policy` | `require_product_output` | 必须为 `true` |
| `volume_guard` | `initial_volume` | `0..100`，且不高于 ceiling；提交值 `20` |
| `volume_guard` | `ceiling` | `1..100`；提交值 `70` |
| `volume_guard` | `mute_before_route` | 布尔值；提交值 `true` |
| `sources.{spotify,airplay,bluetooth}` | `enabled`, `engine`, `priority` | 三种 source 都必须存在，priority 必须互不相同 |
| `stream_selectors.spotify/airplay` | PipeWire 属性对象 | 整个区块可省略；键只允许 `application.name`、`application.process.binary`、`target.object`，每个值必须为非空字符串 |
| `airplay` | `metadata_pipe`, `service_name`, `nqptp_service` | 必填字符串 |
| `airplay` | `backend_preference` | 非空且第一项必须为 `pa` |
| `airplay` | `airplay2`, `classic_fallback` | `airplay2` 必须为 `true`；fallback 为布尔策略 |
| `airplay` | `instances`, `udp_ports` | 必须为一套实例；端口集合必须正好是 `319, 320` |
| `bluetooth` | `adapter`, `codec_preference`, `node_template` | codec 列表非空；模板用 `{address}` |
| `bluetooth` | `auto_connect`, `require_explicit_pairing` | 必须分别为 `false`、`true` |
| `bluetooth` | `flog_bluetooth_policy` | `keep_unpaired_or_fixed_usb` 或 `fixed_usb_required` |

提交的 stream selectors 指向历史台架的静音 sink 名称，不能直接作为产品 PipeWire 图。用设备当前 `pw-dump` 证明每个 selector 只匹配一个流后再启用。

## `config/spotify.json`

源码：[spotify.json](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/software/config/spotify.json)。配置保存 API key **文件路径**，不保存 key 值。

- `provider` 必须是 `soloist` 或 `librespot`，且所选 provider 的 `enabled=true`。
- `providers` 必须同时包含两者；只能有一个 `mode=primary`。
- `fallback_enabled` 当前必须为 `false`；代码拒绝自动回退。
- `soloist.ws_bind` 提交为 `127.0.0.1:0`；保持回环绑定。
- `ws_addr_file`/`ws_port_file` 省略时分别默认 `ws.addr`/`ws.port`。
- `data_dir`、`cache_dir`、`install_root`、`api_key_file` 必填。
- `version_dir_prefix` 默认 `soloist-`，`keep_versions` 默认 `2` 且至少为 2。
- 服务名默认 `soloist.service`、`soloist-update.service`、`soloist-update.timer`。
- `build_ttl_days` 默认 90 且必须为正；`check_interval_hours` 默认 24。
- `ws_wait_timeout_s`、`health_timeout_s`、`command_timeout_s` 默认 15、20、5 秒。
- `update_policy` 四个阈值必须满足 `check ≥ auto_update ≥ daily_reminder ≥ critical > 0`；提交值为 45/30/14/3 天。`defer_normal_update_while_playing` 默认 `true`。

Soloist 二进制和发布地址不在仓库中；不要为缺失值编造 URL。部署前单独确认外部组件来源、许可证、凭据权限和版本。

## `config/hardware_k11c.json`

源码：[hardware_k11c.json](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/software/config/hardware_k11c.json)。这是 **K11C 参考 profile**，不是自动探测结果。加载时拒绝未知字段，并精确比较 `board.model_path` 读到的字符串与 `expected_model`。

根字段为 `schema_version=1`、非空 `profile_id`、`board`、`input` 和 `dimmer`。

`input.backend` 可为：

- `disabled`：不能有其他 input 字段；
- `gpio`：需要 `chip_path`、可为 null 的 `expected_name`、`expected_label`、`expected_lines`、`line_a`、`line_b`、`line_key`、`lock_path`、`debounce_ms`；`reconnect_cooldown_ms` 可选，默认 500；
- `evdev`：需要精确的 `rotate_device`、`press_device`、`rotation_codes`、`key_codes`；`press_value` 默认 1，`pointer_bits` 默认 64。

`dimmer` 需要 `enabled`、`port`、`baudrate`、`bytesize`、`parity`、`stopbits`、`timeout_ms`、`slave_address`、`expected_pid`、`expected_vid`、`divider`、`brightness_curve`。当前 H1 加载器故意只接受 PID/VID `49202/13123`、地址 50、9600 8N1；超时范围 10–5000 ms，divider 为 0–255，重连冷却默认 1000 ms、允许 50–60000 ms。曲线是严格递增的 `{user,duty}` 点列；提交曲线 `0→0, 10→1, 100→8` 只是低亮集成预算，不证明光学线性、无闪烁或热安全。

## 菜单、显示与主题配置

这些文件没有 CLI 覆盖项，由代码按固定路径读取。

- [menu.json](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/software/config/menu.json)：`schema_version=1`；去抖 25 ms、长按 900 ms、菜单/编辑/确认超时 10/20/10 秒、浮层 1200 ms；音量步进 2，亮度 10–100/步进 5，歌词偏移 -2000..2000 ms/步进 50。菜单最多三级，项类型和 `apply` 必须在加载器登记。
- [display_profile.json](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/software/config/display_profile.json)：分辨率、面板尺寸、安全边距、遮挡圆和三行歌词带。安全边距每边须在 0–45%，`alignment` 只能为 `common_column` 或 `per_band`。这是离线几何近似，运行时不读取 CAD。
- [themes.json](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/software/config/themes.json)：非空、id 唯一的内置主题清单。新增主题还必须在 `ui/src/themes/` 注册实现并重建 `ui/dist/`。

## 可复制的本地配置工作流

下面只创建普通文件副本，不访问硬件：

```sh
mkdir -p /tmp/transparent-speaker-config
cp software/config/sources.json /tmp/transparent-speaker-config/sources.json
cp software/config/spotify.json /tmp/transparent-speaker-config/spotify.json
cp software/config/hardware_k11c.json /tmp/transparent-speaker-config/hardware.json
```

JSON 语法检查：

```sh
.venv/bin/python -m json.tool /tmp/transparent-speaker-config/sources.json >/dev/null
.venv/bin/python -m json.tool /tmp/transparent-speaker-config/spotify.json >/dev/null
.venv/bin/python -m json.tool /tmp/transparent-speaker-config/hardware.json >/dev/null
```

加载器级校验应在目标值填写完后进行。硬件 profile 的“能被解析”不等于板型、电气连接或器件已验证；板型身份比较在 `device --hardware-config` 装配时才执行。分阶段启用方法见 [设备部署](https://github.com/aning0922/Transparent-Speaker/wiki/Device-Deployment)。

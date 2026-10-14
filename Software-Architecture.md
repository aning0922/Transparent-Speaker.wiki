# 软件架构

本页描述公开软件的当前结构、运行配置、数据流和安全边界。代码采用分层结构，并把所有可产生物理副作用的能力隔离在适配器和显式设备配置之后。

[English](https://github.com/aning0922/Transparent-Speaker/wiki/Software-Architecture_EN) · [软件快速开始](https://github.com/aning0922/Transparent-Speaker/wiki/Software-Quickstart) · [配置参考](https://github.com/aning0922/Transparent-Speaker/wiki/Configuration) · [API 参考](https://github.com/aning0922/Transparent-Speaker/wiki/API-Reference) · [设备部署](https://github.com/aning0922/Transparent-Speaker/wiki/Device-Deployment) · [故障排查](https://github.com/aning0922/Transparent-Speaker/wiki/Troubleshooting)

## 设计目标

- 设备状态只有一个所有者，所有界面观察同一条 revision 序列；
- 外部设备和接收器故障应显式降级，不能伪装成正常；
- 桌面开发可以验证正式业务逻辑，同时不会产生硬件副作用；
- 音源、输出、输入、照明和系统电源可以独立更换与取证；
- 模拟、自动测试、只读探针和实板验收使用不同证据等级；
- 设备可以直接提供已构建的界面，不要求安装 Node.js。

## 目录结构

```text
software/
  app.py                         CLI 与 Uvicorn 入口
  sample_assets/                 自编桌面演示曲目和 LRC
  requirements*.txt              固定版本的运行/测试依赖
  constraints-release.txt        发布环境的传递依赖锁定
  transparent_speaker/
    domain/                      纯类型、状态和规则
    application/                 用例、状态变更、持久化协调
    adapters/                    外部系统与硬件边界
    api/                         FastAPI、认证和静态资源
    bringup/                     只读设备探针逻辑
    runtime.py                   desktop_demo/device 装配根
  ui/
    src/                         React + TypeScript 源码
    dist/                        已构建并提交的设备产物
  config/                        运行策略与硬件 profile
  deploy/                        systemd、kiosk、AirPlay 等模板
  tools/                         只读探针与维护 CLI
  tests/                         后端测试与硬件夹具回放
```

开源发布不需要历史设计记录即可运行。Wiki 是公开操作和架构说明的入口。

## 分层

### Domain

`transparent_speaker/domain/` 不接触文件、网络或设备。它定义设备状态、命令、歌词文档、时间轴、旋钮语义、菜单、播放媒体、能力矩阵和音源协议。这里的规则适合用确定性单元测试覆盖。

### Application

`transparent_speaker/application/` 负责用例和一致性：

- `StateStore` 是状态的单一所有者，维护 `state_revision`；
- `CommandDispatcher` 验证命令并连接各用例；
- `LyricsService` 负责候选、取消、版本核验与结果提交；
- `SourceCoordinator` 是多音源的唯一仲裁者；
- `MenuController` 保存编辑快照并以条件提交处理并发更新；
- `SettingsStore` 持久化用户设置、歌词绑定和配对令牌；
- retention、redaction 和 diagnostics 控制配额、脱敏与诊断导出；
- shutdown coordinator 只做有界清理，不直接驱动最终断电 GPIO。

### Adapters

`transparent_speaker/adapters/` 是唯一接触外部世界的层。它包含本地/在线歌词、Soloist WebSocket、Shairport metadata、BlueZ D-Bus、PipeWire、音频输出、GPIO/evdev、串口调光、NetworkManager、日志和电源请求等边界。

每个设备能力都必须报告真实状态和失败原因。`device` 模式缺设备时返回拒绝或降级，不创建“看起来正常”的模拟替身。

### API and UI

`transparent_speaker/api/` 提供 FastAPI HTTP/WebSocket 接口和配对鉴权。单个 Uvicorn worker 是一致性要求：多 worker 会各自创建一份内存状态。

`software/ui/` 包含 `/display` 和 `/control` 两个 React 入口。后端直接提供 `ui/dist/`。前端用服务端快照和锚点在本地插值位置，服务端无需高频广播。状态类型目前由前端手工镜像，后端 schema 测试负责发现漂移。

## 装配根与进程生命周期

`app.py` 只解析 CLI、构造 runtime、配置日志并启动一个 Uvicorn worker。`runtime.build_runtime()` 是装配根，根据 mode 和显式配置选择 adapter；业务层不自行发现或替换硬件。FastAPI lifespan 启动 runtime 的后台泵，服务器信号上下文结束时由 `RuntimeLifecycle` 保证只停止一次。

启动顺序可概括为：加载固定产品配置 → 打开设置库并迁移兼容 schema → 构造外部边界 → 恢复允许持久化的设置 → 创建 API/UI → 启动后台轮询。停止时先阻止新的输入/播放工作，再有界停止接收器和 worker、执行静音/照明清理、刷新设置并关闭资源。清理失败进入日志/诊断；它不能授权用户态去驱动最终断电。

设置库 schema 高于代码时，在 API 启动前拒绝并返回退出码 78。这个顺序避免旧程序先写库再发现不兼容。数据库与 `var/lyrics` 共同表达用户歌词数据，不支持运行时手工拆开修改。

## 两种运行配置

| 配置 | 外部边界 | 适用范围 |
|---|---|---|
| `desktop_demo` | FakeSource、FakeAudioOutput、SimulatedKnob、FakeDimmer、DesktopDemoPower、FakeNetworkBackend | 开发、演示、自动测试 |
| `device` | 真实适配器；缺失即报告错误或降级 | 目标 Linux 设备 |

`desktop_demo` 只模拟外部边界。状态、歌词、请求取消、设置、菜单、配对、API 和界面都使用正式实现。

`device` 默认保持保守：省略 `--hardware-config` 时不打开 GPIO、evdev 或串口；省略 `--source` 时不启动真实音源。硬件和音源必须分别显式启用。

CLI 只选择装配和路径。菜单、显示、主题、源策略与硬件字段的实际 schema 见 [配置参考](https://github.com/aning0922/Transparent-Speaker/wiki/Configuration)。尤其是 `hardware_k11c.json` 只是一个参考 profile，加载成功只证明 JSON 满足约束；板型比较、节点存在、电气接线和实物功能仍是不同关卡。

## 状态和事件流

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

WebSocket 连接先收到完整快照，再收到按 revision 排序的事件。订阅者落后时服务端发送 `resync`，客户端重新取得完整状态。曲目或播放会话改变时，`timeline_epoch` 让旧的时间轴结果失效。

歌词文档与常规状态快照分开传输，避免每次状态更新重复发送正文。封面使用有界内存缓存，不进入状态快照。

`state_revision` 在每次状态 transaction 后递增，是 UI 合并命令结果和事件的并发版本。`timeline_epoch` 表示时间轴语义世代；切歌、换会话等操作使旧插值失效。播放位置由 `position_ms + mono_anchor + rate` 计算，使用单调时钟，不把可能尚未校准的日历时间当成媒体时钟。

订阅队列是有界的。慢客户端不会让服务器无限积压：服务端发送 `resync` 并关闭连接，客户端重连取得 snapshot。服务端空闲 15 秒发送 keepalive。协议完整说明见 [API 参考](https://github.com/aning0922/Transparent-Speaker/wiki/API-Reference)。

## 命令语义

所有写操作进入 `POST /api/commands`，使用：

```json
{
  "action": "set_volume",
  "params": {"volume": 30},
  "command_id": "client-generated-unique-id",
  "expected_revision": 42
}
```

- `command_id` 提供幂等重试；
- `expected_revision` 提供乐观并发控制；
- 结果区分 `accepted`、`applied`、`rejected`、`timed_out` 和 `unknown`；
- 慢设备命令可以先 `accepted`，只有读回或接收器事件确认后才更新事实状态；
- 菜单编辑保留起始值与 owner token，提交时不会静默覆盖手机的并发修改。

非空 `command_id` 的最近 256 个结果保存在内存中。相同 ID 的并发/重试调用等待原调用并返回 `duplicated=true`，不二次执行。这个幂等窗口不跨进程重启，因此客户端仍应生成独一 ID，并从状态事实而不是“曾发送过”推断设备结果。

协议有两种失败层：请求 JSON、认证或大小不合法使用 HTTP 非 2xx；动作被能力/状态拒绝通常使用 HTTP 200 的 `CommandResult.ok=false`。这让命令日志能保留精确状态，但客户端必须检查两层结果。

## 歌词管线

本地自编资源和用户导入的 LRC 位于查询链前端。解析器支持多时间戳、offset、Unicode、异常行和大小限制。人工选择的歌词绑定优先于自动匹配，并保存在设置库中。

歌词正文不放进 `DeviceState`。状态只带文档 ID、revision 和匹配元数据，UI 在 ID/revision 变化时单独获取 `/api/lyrics/document`。导入先完成 UTF-8、64 KiB、时间戳和配额检查，再用曲目标识哈希生成路径；上传文件名不参与路径。清除人工覆盖由同一个用例同时更新绑定和对应导入，避免数据库与文件漂移。

LRCLIB 适配器默认关闭。显式开启后具有请求限速、429 退避、负缓存、响应大小限制和不跟随重定向等约束。切歌会取消旧查询，结果提交前再次验证曲目身份和版本。

## 音源与音频

整机层使用统一的 `PlaybackSourceProvider`。Spotify、AirPlay 和 Bluetooth 是彼此独立的边界：

- Spotify 内部默认使用官方 Soloist 适配器；librespot 保持实验状态，不自动回退；
- AirPlay 解析 Shairport Sync metadata，并把传输会话映射到统一事件；
- Bluetooth 只有 BlueZ `MediaTransport1.State=active` 才表示音频会话开始，普通连接不会占用输出；
- `SourceCoordinator` 是唯一仲裁者，发现设备或收到 metadata 本身不 claim；
- `PipeWireAudioRouter` 只把当前 active 音源连到经 USB 身份核验的产品输出；V1 不混音，也不自动恢复被抢占的旧音源。

能力矩阵把能力状态与证据等级分开。模拟实现不能把硬件能力升级为已验证。

多源 claim 以音频会话为边界，而不是发现、连接或 metadata。`SourceCoordinator` 为每个活动会话发 ticket；过期 ticket 的事件和歌词结果不能覆盖新会话。抢占只修改 PipeWire 链接和内部所有权，不 kill 外部接收器；V1 策略明确不混音、不自动恢复旧源、不给未知输出路由。

## 硬件输入与照明

真实输入和照明只由 `device --hardware-config <file>` 启用。profile 会先严格校验 schema 和板型。当前参考 profile 指定 GPIO 输入与一个 9600 8N1 的串口调光设备，但这些值必须在实际板型上复核。

照明状态区分：用户请求值、设备确认值、临时预览以及熄屏意图。用户亮度范围是 10–100；真正的 0 属于熄屏/清理通道。临时亮度曲线只是低亮集成预算，不能推导光学线性、PWM 频率、无闪烁或热安全。

## 关机边界

应用可以请求操作系统关机，并在系统已经决定停止后执行有限时的音频静音、照明归零和设置落盘。最终断电属于内核/硬件电源链，用户态代码不得直接驱动切电 GPIO。QF-K62 等会切断总电源的链路必须由人员按接线稿验收，不能由自动化代替。

## 数据、隐私和安全

运行时可能产生：

- SQLite 设置与配对令牌；
- 导入的 LRC 和人工绑定；
- 轮转日志与脱敏诊断包；
- Wi-Fi SSID 和网络状态；
- 在线歌词查询的曲目元数据；
- AirPlay/Spotify/Bluetooth 的曲目、设备和会话元数据。

这些内容不得进入源代码发布包。默认运行目录 `software/var/` 应被排除。日志在写入前会擦除常见密钥、Authorization、Cookie、订阅地址和 URL userinfo；诊断包不包含歌词正文、配对令牌或 Cookie，并有 2 MiB 上限。脱敏降低泄漏风险，但公开诊断前仍应人工检查。

局域网认证包含本机配对、HttpOnly Cookie、Host/Origin 校验和失败限速。传输仍是 HTTP，不提供链路机密性。需要跨不可信网络时，应在项目外增加经过审查的 TLS 反向代理或可信隧道。

认证只覆盖“谁能调用局域网接口”，不把浏览器变成安全管理面。设备页与配对码 API 仅回环开放；六位码 120 秒过期，连续五次失败按来源锁定 300 秒；服务端只保存随机令牌的 SHA-256。配网密码不进状态和日志，但仍经过明文 HTTP，并会短时出现在 `nmcli` argv，所以只适合可信局域网和单用户设备。

## 第三方组件与许可

项目许可证只覆盖本仓库中有权再许可的内容，不会自动改变依赖、在线歌词、音乐服务或用户导入内容的许可：

- Python 运行依赖和 npm 锁文件必须随发布版本生成第三方清单，保留各包的许可证文本与必要 notice；
- 当前 npm 闭包不只有 MIT，还包含 Apache-2.0、BSD-3-Clause、ISC，以及 `caniuse-lite` 声明的 CC-BY-4.0 数据；不要把整个闭包概括为“均为 MIT”；
- Spotify Soloist、Shairport Sync、NQPTP、BlueZ、PipeWire、Chromium 和操作系统包是外部组件，按各自来源和条款安装，本仓库不因此取得重新分发权；
- Spotify、AirPlay 和 Bluetooth 名称及标识可能涉及第三方商标；
- LRC、封面和在线歌词内容具有独立版权或使用条款。示例资源应保持原创或有明确许可，用户导入内容不应随诊断和发布包再次分发。

发布前应从锁文件生成 SBOM/NOTICE，并复核项目根许可证、源文件头、构建产物中的 license banner 与所有随包资产。依赖版本变化后重新执行，不沿用旧清单。

## 配置的单一来源

| 文件 | 职责 |
|---|---|
| `config/themes.json` | 主题元数据；前后端共同读取 |
| `config/display_profile.json` | 分辨率、安全区和遮挡几何 |
| `config/menu.json` | 菜单树、超时、步进和不可用原因 |
| `config/sources.json` | 产品输出、音源选择器、路由和音量策略 |
| `config/spotify.json` | provider、生命周期和更新策略 |
| `config/hardware_k11c.json` | 一块特定板的输入/调光参考 profile |

改变配置会改变产品行为。尤其是 USB 身份、PipeWire 选择器、GPIO line、串口地址和亮度曲线，必须用目标设备的新证据复核，不能照抄参考值后宣称通过。

## 当前真实局限

截至 2026-10-14，当前代码已通过完整无硬件测试，但公开文档不把以下项目写成产品级通过：

- 当前软件与真实 GPIO、EC11、DRI 调光、FLOG 输出的联合验收；
- `device --source auto` 在当前板端 PipeWire 图中的 stream/output 唯一匹配和实际发声；
- Bluetooth 配对和 AVRCP 元数据/位置的产品接入；
- kiosk systemd 模板在目标镜像中的安装、沙箱、自动启动与长期稳定；
- 显示 EDID、启动阶段闪烁、光学均匀性、温升和长期运行；
- 最终断电与完整关机链；
- 性能、帧率、内存、磁盘写入和长期资源泄漏测量。

自动测试通过只证明注入边界和已覆盖逻辑符合预期。目标板部署顺序和验收门槛见 [设备部署](https://github.com/aning0922/Transparent-Speaker/wiki/Device-Deployment)。

# 设备部署与验证

本页把目标 Linux 设备部署拆成可回退的阶段。仓库中的 `deploy/` 都是模板，不会自行安装服务、修改显示模式、改变网络或操作硬件。先让默认桌面演示通过，再读取设备事实，最后才显式启用音源和硬件 profile。

[English](https://github.com/aning0922/Transparent-Speaker/wiki/Device-Deployment_EN) · [软件快速开始](https://github.com/aning0922/Transparent-Speaker/wiki/Software-Quickstart) · [配置参考](https://github.com/aning0922/Transparent-Speaker/wiki/Configuration) · [API 参考](https://github.com/aning0922/Transparent-Speaker/wiki/API-Reference) · [软件架构](https://github.com/aning0922/Transparent-Speaker/wiki/Software-Architecture) · [故障排查](https://github.com/aning0922/Transparent-Speaker/wiki/Troubleshooting)

## 安全边界

在开始前确认：

- 使用专门的台架设备，不在开发电脑上运行 `device --hardware-config`；
- 核对当前板型、接线、电源、串口电平和 GPIO 占用；
- 不把示例路径、GPIO line、串口、USB VID/PID 或 PipeWire 选择器当成通用值；
- 第一次运行使用默认 `desktop_demo`，它不会访问真实硬件；
- 不自动执行关机、重启、网络切换、配对、systemd 安装或总电源切断；
- 会切断总电源的关机链由人员按接线图验证；用户态不得直接驱动最终切电 GPIO；
- `bringup_check.py` 默认只读，但 `--tone` 会产生真实音频；未准备好听音前不要添加该参数；
- AirPlay metadata FIFO 只能有一个读取者。正式 runtime 读取时不要同时运行独立 probe。

以下命令中的 `<repo>`、`<device-host>`、`<device-user>`、`<timezone>` 和设备节点都必须替换成实际值。不要把真实主机地址、账号、Wi-Fi 名称、API key 或凭据提交到仓库。

## 0. 获取代码并固定版本

公开仓库发布后，可在开发机克隆并检出要部署的 tag 或 commit：

```sh
git clone https://github.com/aning0922/Transparent-Speaker.git
cd Transparent-Speaker
git status --short
git rev-parse HEAD
```

部署记录必须保存 commit SHA；若使用 tag，同时记录 tag 解析到的 SHA。不要从任意工作区复制未提交文件后仍把它称作某个 release。目标设备需要 Python 3.11+、`venv`、运行依赖所需系统库、`curl`（kiosk 就绪探测）以及所选外部服务；设备本身不需要 Node。修改 UI 的开发机需要 Node 20+ 与 npm。

## 1. 在开发机建立发布关卡

从仓库根目录运行：

```sh
.venv/bin/python -m unittest discover -s software/tests -t software/tests
.venv/bin/python -m pip check

cd software/ui
npm ci
npm test
npm run typecheck
npm run build
cd ../..

git diff --exit-code -- software/ui/dist
.venv/bin/python software/app.py --print-capabilities
```

任何失败都应先在开发机解决。`--print-capabilities` 的默认输出来自桌面演示，其中硬件项保持未验证是正常结果。

开源软件发布的最小文件集合为：

```text
software/__init__.py
software/app.py
software/transparent_speaker/
software/ui/
software/config/
software/deploy/
software/tools/
software/tests/
software/sample_assets/
software/constraints-release.txt
software/requirements.txt
software/requirements-dev.txt
```

不要打包 `software/var/`、虚拟环境、`node_modules/`、私有历史文档、设备日志、设置库、导入歌词或探针产生的证据文件。

`requirements.txt` 内部引用 `constraints-release.txt`；二者必须一起复制并保持相对位置。发布环境的直接与传递依赖都由这组文件固定，不能只复制 requirements 后在设备上任意求解新版本。

把测试日志、Python/npm 版本、lockfile hash、commit SHA 和构建产物差异保存为本次发布记录。当前提交的 UI 开发依赖为 Vite 6.4.4 和 Vitest 4.1.11；实际发布仍以 `package.json` 与 `package-lock.json` 为准。

## 2. 复制到设备并先跑桌面演示

一种示例目录是 `/opt/lyric-speaker/app`。先只复制发布文件，再在设备本地创建环境：

```sh
cd <repo>
python3 -m venv .venv
.venv/bin/python -m pip install --upgrade pip
.venv/bin/python -m pip install -r software/requirements.txt
```

先在回环地址启动，不启用任何真实音源或硬件：

```sh
.venv/bin/python software/app.py \
  --mode desktop_demo \
  --host 127.0.0.1 \
  --port 8000 \
  --settings /var/lib/lyric-speaker/demo/settings.db \
  --log-dir /var/lib/lyric-speaker/demo/logs
```

在设备本机验证：

```sh
curl -f http://127.0.0.1:8000/api/time
curl -f http://127.0.0.1:8000/display >/dev/null
curl -f http://127.0.0.1:8000/control >/dev/null
```

这一步只证明 Python 环境、后端和静态资源能运行。它仍使用模拟音源、输出、旋钮和调光器。

## 3. 只读取证

停止桌面演示后，先记录系统事实，不改变配置：

```sh
uname -a
python3 --version
timedatectl show -p NTPSynchronized
pw-dump > /tmp/transparent-speaker-pw-dump.json
wpctl status
.venv/bin/python software/tools/bringup_check.py \
  --outdir /tmp/transparent-speaker-bringup
```

`bringup_check.py` 的 `pass` 只表示系统接口符合探针预期，不表示实物功能通过。不要把合成夹具、`--assume-linux` 回放或 `--tone-dry-run` 写成设备证据。

旋钮探针先列候选，再显式选择实际节点：

```sh
.venv/bin/python software/tools/ec11_probe.py --list
.venv/bin/python software/tools/ec11_probe.py \
  --device <actual-input-device> \
  --seconds 30 \
  --json /tmp/transparent-speaker-ec11.json
```

该探针只读事件；候选自动发现不能替代 profile 中的精确绑定。GPIO 后端需要另外核对 gpiochip 名称、label、line 数量和占用。

Bluetooth 只读证据：

```sh
.venv/bin/python software/tools/bluez_probe.py \
  --read \
  --samples 3 \
  --interval 5 \
  --json
```

它不会配对或连接设备。`--selftest` 仅使用合成数据。单次位置值也不能证明 AVRCP 位置可用；播放期间至少要看到连续样本推进。

AirPlay probe 只在正式 runtime 未占用 FIFO 时运行：

```sh
.venv/bin/python software/tools/airplay_metadata_probe.py \
  --read \
  --pipe <actual-metadata-fifo> \
  --out /tmp/transparent-speaker-airplay.jsonl \
  --seconds 30

.venv/bin/python software/tools/airplay_metadata_probe.py \
  --report /tmp/transparent-speaker-airplay.jsonl
```

报告中的 metadata 解析通过不等于声音已经到达 USB 输出，也不等于歌词、暂停或时间轴已经验收。

## 4. 制作本机配置副本

不要直接把参考 profile 当成设备事实。复制后逐项核对：

```sh
mkdir -p /etc/lyric-speaker
cp software/config/hardware_k11c.json /etc/lyric-speaker/hardware.json
cp software/config/sources.json /etc/lyric-speaker/sources.json
cp software/config/spotify.json /etc/lyric-speaker/spotify.json
```

硬件 profile 至少核对：

- `/proc/device-tree/model` 的实际内容；
- 输入后端是精确 evdev 绑定还是 GPIO；
- gpiochip 路径、name/label、line 数量、A/B/key line 和锁文件；
- 串口设备、9600 8N1 参数、从站地址、PID/VID 身份；
- 调光器独立供电、公共地和信号方向；
- 低亮曲线只在受控预算内试验，先能归零再逐级上调。

音源配置至少核对：

- 产品 USB 输出 VID/PID 和唯一 PipeWire 节点；
- Spotify/AirPlay stream selector 在当前 `pw-dump` 中各只匹配一个流；
- `allow_unknown_outputs=false` 和 `require_product_output=true` 保持启用；
- 启动音量和 ceiling 适合当前功放、喇叭与台架环境；
- AirPlay metadata FIFO 与实际服务配置一致；
- Bluetooth 保持显式配对且默认不自动连接。

配置文件不得保存 Wi-Fi 密码、Spotify API key、Cookie 或配对令牌。

配置字段和约束逐项见 [配置参考](https://github.com/aning0922/Transparent-Speaker/wiki/Configuration)。至少保留一份“参考值 → 设备实测值 → 证据文件/命令 → 复核人”的清单。对 USB VID/PID、PipeWire selector、GPIO line、串口和亮度曲线，JSON 能加载只算配置语法通过，不算设备验收。

## 5. 分步启动 device 模式

### 5.1 不启用硬件和音源

```sh
.venv/bin/python software/app.py \
  --mode device \
  --host 127.0.0.1 \
  --settings /var/lib/lyric-speaker/settings.db \
  --log-dir /var/lib/lyric-speaker/logs
```

此时网络后端使用 NetworkManager 边界，但旋钮、串口和真实接收器仍未启用。缺失项应显示 degraded/rejected，而不是模拟为健康。

### 5.2 只启用经复核的硬件 profile

```sh
.venv/bin/python software/app.py \
  --mode device \
  --hardware-config /etc/lyric-speaker/hardware.json \
  --host 127.0.0.1 \
  --settings /var/lib/lyric-speaker/settings.db \
  --log-dir /var/lib/lyric-speaker/logs
```

板型不匹配应拒绝启动。依次验证旋钮事件、菜单、亮度预览、提交/取消、设备读回、熄屏和恢复。亮度先用低值短时测试，并安排人员观察。不要从寄存器 readback 推导实际 PWM、光学效果或温升。

### 5.3 启用一个真实音源

Spotify 示例：

```sh
.venv/bin/python software/app.py \
  --mode device \
  --source spotify \
  --spotify-config /etc/lyric-speaker/spotify.json \
  --settings /var/lib/lyric-speaker/settings.db
```

AirPlay 示例：

```sh
.venv/bin/python software/app.py \
  --mode device \
  --source airplay \
  --airplay-config /etc/lyric-speaker/sources.json \
  --settings /var/lib/lyric-speaker/settings.db
```

Soloist 是外部官方组件，不随本项目打包。API key 只应放在 owner-only 的凭据文件中，不放入命令历史、配置仓库、截图或诊断附件。Soloist WebSocket 只绑定回环地址。

### 5.4 最后启用多源和真实输出

```sh
.venv/bin/python software/app.py \
  --mode device \
  --source auto \
  --airplay-config /etc/lyric-speaker/sources.json \
  --spotify-config /etc/lyric-speaker/spotify.json \
  --hardware-config /etc/lyric-speaker/hardware.json \
  --settings /var/lib/lyric-speaker/settings.db \
  --log-dir /var/lib/lyric-speaker/logs
```

依次验证：输出 USB 身份唯一、初始静音/安全音量、每个 source 只有在真实音频会话开始后 claim、切源不混音、不路由到未知输出、停止后不自动恢复旧源、音量/静音读回、歌词会话失效和故障降级。最后由人员进行低音量左右声道听音。

## 6. kiosk

编辑本机副本，不要在仓库模板里写设备事实：

```sh
cp software/deploy/display/kiosk.env /etc/lyric-speaker/kiosk.env
```

至少设置实际 `CHROMIUM_BIN` 和显示后端。`APP_URL` 通常保留回环地址。启动脚本会只读记录 DRM 连接器与前三个 mode，不会写分辨率或 sysfs。先手动执行：

```sh
KIOSK_ENV_FILE=/etc/lyric-speaker/kiosk.env \
  software/deploy/display/kiosk-launch.sh
```

确认 Chromium profile 可写、沙箱生效、页面全屏、无桌面遮挡，且停止脚本能退出。显示有画面不能证明 EDID 原生模式、硬件加速、启动阶段无闪烁或长期稳定。

## 7. systemd 模板

模板假设应用位于 `/opt/lyric-speaker/app`、服务账号名为 `lyric-speaker`。复制前逐行复核路径、用户、组、补充组、读写目录和启动参数。默认 `lyricspeaker.service` 只运行 `--mode device`，不会自动启用 `--source` 或 `--hardware-config`；如需启用，使用本机 drop-in 覆盖 `ExecStart`，并保留完整显式参数。

安装顺序：

1. 创建专用服务账号与目录权限；
2. 手动运行同一条 `ExecStart`，确认退出和日志正常；
3. 复制单元到 `/etc/systemd/system/` 并执行 `systemctl daemon-reload`；
4. 先启动后端，检查 `systemctl status` 和 `journalctl`；
5. 再启动 kiosk；
6. 接收器和更新器最后启用；
7. 只在手动启动、停止和故障恢复都通过后执行 `enable`。

时间由系统的 timesyncd/chrony 管理。设置实际时区后，以 `timedatectl show -p NTPSynchronized` 验收；应用的“时间看起来合理”标记不能证明已校时。

设置库 schema 比回滚后的程序新时，后端会以 78 退出，模板会阻止重启循环。应升级程序或从明确备份恢复兼容数据库；移走数据库会丢失设置和令牌。

### 升级与回滚

升级前正常停止应用，记录当前 commit/tag，备份设置库、用户导入歌词和设备本机配置，并保存文件权限。不要把这些用户数据提交回仓库。新版本先以前台、回环地址运行，完成 `/api/time`、状态和诊断检查，再切换服务路径。

回滚时必须同时考虑代码、`ui/dist`、配置 schema 与设置库 schema。若旧代码以 78 拒绝新库，保持服务停止，恢复升级前的完整备份或重新升级代码；不要让旧程序打开一份手工删表/改版本号的数据库。回滚后先运行桌面演示，再按 5.1→5.4 重新启用边界。

对应用目录可使用原子 symlink/版本目录切换，但模板默认路径 `/opt/lyric-speaker/app` 是否采用这种布局由设备维护者决定。未经当前设备验证，不在 Wiki 中把任何安装脚本、远程更新地址或回滚结果写成现成能力。

## 8. 验收矩阵

| 项目 | 最低证据 | 不应写成 |
|---|---|---|
| 自动测试 | 命令、版本、通过数 | 实板通过 |
| 系统接口 | 只读 probe 与原始报告 | 实物功能通过 |
| USB 音频 | 唯一枚举、PipeWire 图、非零 PCM | 扬声器发声通过 |
| 发声 | 人员确认低音量左右声道 | 长期稳定、音质或安全通过 |
| EC11 | 原始事件与方向/按键样本 | 菜单手感已定型 |
| DRI | 身份、写入、读回、finally 归零 | 实际 PWM、无闪烁、光学线性或热安全 |
| AirPlay/Spotify | metadata、位置、会话、非零 PCM | 输出已到产品扬声器 |
| 显示 | 连接器、mode、实屏观察 | EDID 原生模式、无闪烁或长期稳定 |
| 关机 | 每步日志和人员观察 | 自动化可以切总电源 |

完整设备验收还应覆盖冷启动、多次重启、服务异常、断网恢复、接收器重启、设置损坏备份、磁盘低空间、长时间播放、资源使用和安全停止。

## 9. 诊断与清理

运行时接口：

```sh
curl -f http://127.0.0.1:8000/api/health
curl -f http://127.0.0.1:8000/api/capabilities
curl -f -o /tmp/transparent-speaker-diagnostics.zip \
  http://127.0.0.1:8000/api/diagnostics
```

诊断包经过白名单式脱敏并受大小限制，但发布前仍需人工检查曲目名、设备名、SSID、路径和环境特征。不要公开设置数据库、完整 journal、进程列表、凭据文件或未审查的 `pw-dump`。

API 的认证、错误格式和命令状态见 [API 参考](https://github.com/aning0922/Transparent-Speaker/wiki/API-Reference)。排查时优先用只读 GET；不要用 `shutdown`、`restart`、配网或任何硬件写命令探测存活。

停止应用后确认：接收器不再 claim 输出、音量/静音状态符合策略、调光器读回为安全值、设置已落盘、没有重复重启的服务。最终切电仍由设备既定的内核/硬件链和人员验证负责。

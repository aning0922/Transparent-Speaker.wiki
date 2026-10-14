# 软件快速开始

本页说明如何在普通电脑上运行透明歌词音响的开源软件。默认入口是 `desktop_demo`：它使用正式的状态、歌词、时间轴、设置、配对与界面代码，但以模拟器代替音源、扬声器、旋钮、调光器和系统电源。它不会修改主机网络、操作 GPIO、打开串口或执行关机。

[English](https://github.com/aning0922/Transparent-Speaker/wiki/Software-Quickstart_EN) · [配置参考](https://github.com/aning0922/Transparent-Speaker/wiki/Configuration) · [API 参考](https://github.com/aning0922/Transparent-Speaker/wiki/API-Reference) · [软件架构](https://github.com/aning0922/Transparent-Speaker/wiki/Software-Architecture) · [设备部署](https://github.com/aning0922/Transparent-Speaker/wiki/Device-Deployment) · [故障排查](https://github.com/aning0922/Transparent-Speaker/wiki/Troubleshooting)

## 当前可验证范围

桌面演示可以验证：

- 两个 React 界面：设备显示页和手机控制页；
- 本地演示曲目、LRC 解析、歌词时间轴与歌词偏移；
- 播放、暂停、上一首、下一首、音量、静音、熄屏和主题切换；
- 旋钮事件与长按菜单的网页/键盘模拟；
- SQLite 设置、配对令牌、诊断导出、日志脱敏与存储限额；
- HTTP API、WebSocket 状态推送及命令幂等/版本冲突处理。

桌面演示不会发出声音，也不能证明目标板、USB 音频、GPIO、UART 调光、Spotify、AirPlay、Bluetooth、屏幕时序或关机链可用。界面中的 `DESKTOP DEMO` 标识用于保留这条证据边界。

## 环境要求

- Python 3.11 或更新版本；
- 创建虚拟环境所需的 Python `venv`；
- 只运行已提交的前端产物时不需要 Node.js；
- 修改 `software/ui/src/` 时需要 Node.js 20 或更新版本和 npm，并使用仓库中的 `package-lock.json`。

下面命令都从仓库根目录运行。

公开仓库发布后，首次获取代码：

```sh
git clone https://github.com/aning0922/Transparent-Speaker.git
cd Transparent-Speaker
```

若你已经在仓库中，跳过这一步。发布版本应检出明确 tag 或 commit，并用 `git rev-parse HEAD` 记录实际 SHA。

## 安装运行依赖

```sh
python3 -m venv .venv
.venv/bin/python -m pip install --upgrade pip
.venv/bin/python -m pip install -r software/requirements.txt
```

`requirements.txt` 先引用 `constraints-release.txt`，再固定 FastAPI 0.143.0、Starlette 1.3.1、Uvicorn、WebSocket、D-Bus 和串口直接依赖；constraints 文件同时锁定发布环境的传递依赖。`dbus-fast` 与 `pyserial` 在桌面演示中不会连接真实设备，但保留在同一运行依赖集合中，确保设备包使用相同的软件环境。不要在安装命令中跳过 constraints。

## 启动桌面演示

```sh
.venv/bin/python software/app.py
```

浏览器打开：

- `http://127.0.0.1:8000/display`：设备显示页；
- `http://127.0.0.1:8000/control`：控制页；
- `http://127.0.0.1:8000/`：重定向到控制页。

默认设置、日志和用户导入的歌词写入 `software/var/`。这个目录属于运行时数据，不应提交或放进发布包。若要保持工作区干净，可显式指定临时目录：

```sh
.venv/bin/python software/app.py \
  --settings /tmp/transparent-speaker-demo/settings.db \
  --log-dir /tmp/transparent-speaker-demo/logs
```

停止服务使用 `Ctrl-C`。

## 第一次运行：从零走一遍

1. 保持启动服务的终端打开，先访问 `http://127.0.0.1:8000/display`。屏幕应显示 `DESKTOP DEMO`，这是模拟环境标识，不是故障。
2. 新开一个浏览器标签访问 `http://127.0.0.1:8000/control`。本机回环访问免配对，页面应直接出现“传输”“音量”“导光与显示”等区块。
3. 点“播放 / 暂停”，确认示例曲目、进度和歌词出现；再试上一首、下一首、停止、音量和静音。桌面演示不会真正发声。
4. 在“旋钮（外部边界）”中点 `−` / `＋`，或按键盘 `↑` / `↓`；按住中间旋钮再松开，等价于真实旋钮按压路径。
5. 在“歌词”中调整偏移、导入一份 UTF-8 LRC，再用“恢复自动匹配”撤销人工绑定。
6. 展开“设备与能力”，检查每项的 `status`、详情和 `simulated` 标识；需要反馈问题时可下载脱敏诊断包。
7. 用 `Ctrl-C` 停止服务。正常停止会先停止运行期任务并刷新设置；不要用删除设置库代替正常退出。

若第 2 步出现配对遮罩，说明你正在通过非回环地址访问。按下面的“局域网控制与配对”操作；不要从局域网访问 `/display`，该页面和配对码接口只允许设备本机访问。

## 操作

控制页按钮可直接使用，也支持下列键盘输入：

| 按键 | 功能 |
|---|---|
| `↑` / `↓` 或 `.` / `,` | 模拟旋钮旋转并调节音量 |
| 按住再松开 `P` | 模拟旋钮按压；超过 900 ms 进入长按分支 |
| 空格 | 播放 / 暂停 |
| `S` / `N` / `B` | 停止 / 下一首 / 上一首 |
| `M` / `D` / `L` | 静音 / 熄屏 / 重新匹配歌词 |

手动熄屏不会被播放事件自动解除。熄屏后的第一次旋钮输入只负责唤醒，避免误触原本的操作。

### 旋钮菜单、设置、取消和退出

- 正常界面旋转调整音量；短按根据当前音源能力执行播放/暂停或静音。
- 长按超过 900 ms 进入快捷菜单。旋转移动选择，短按进入、执行或提交。
- 编辑亮度、显示模式或歌词偏移时，旋转只改变预览；短按提交并保存，长按取消并恢复进入编辑前的值。
- 子菜单中长按返回上一级；根菜单中长按退出菜单。菜单 10 秒无操作自动退出，编辑 20 秒无操作自动取消，确认页 10 秒无操作回到安全状态。
- 重启确认默认选中“取消”。`desktop_demo` 会拒绝重启和关机请求；设备模式也只有在显式装配了系统电源后端时才会接受。

音量、亮度、主题和视觉模式会保存。歌词偏移按曲目保存。静音和熄屏意图不会跨重启恢复，避免下次启动看似无声或黑屏。当前软件没有“恢复全部出厂设置”命令；不要在服务运行时删除或编辑 SQLite 设置库。要撤销某首歌的人工歌词，只用“恢复自动匹配”，它会清除该曲目的人工绑定，并在对应绑定为本地导入时删除那份导入文件。

### 导入 LRC

先播放到要绑定的曲目，再在控制页“歌词”区选择“导入 LRC”。文件必须是 UTF-8、最多 64 KiB，且至少包含可解析的时间戳，例如：

```lrc
[ar:Example Artist]
[ti:Example Song]
[00:01.00]First line
[00:04.50]Second line
```

导入成功后，这份歌词固定到当前曲目，优先于自动匹配。正偏移表示歌词提前显示；可用按钮逐步调整，或用菜单以 50 ms 步进调整。换到另一首歌再导入，避免把歌词绑错曲目。上传文件名只作说明，实际落盘名由曲目标识生成。

## 常用启动参数

```sh
# 改端口
.venv/bin/python software/app.py --port 8124

# 显式指定演示资源与设置库
.venv/bin/python software/app.py \
  --assets software/sample_assets \
  --settings /tmp/transparent-speaker-demo/settings.db

# 打印当前默认运行配置的能力矩阵后退出
.venv/bin/python software/app.py --print-capabilities

# 显式开启 LRCLIB 网络查询；默认关闭
.venv/bin/python software/app.py --online-lyrics
```

`--online-lyrics` 会把曲目元数据发送给外部歌词服务。覆盖率、歌词内容授权和服务可用性不由本项目保证；本地资源始终优先，网络来源使用进程内有界缓存，不把第三方歌词自动落盘。

## 局域网控制与配对

默认只监听回环地址。若确实需要同一可信局域网中的手机访问，可运行：

```sh
.venv/bin/python software/app.py --host 0.0.0.0
```

然后在设备显示页读取短时配对码，在手机控制页输入。配对成功后浏览器取得 HttpOnly Cookie。写操作还会校验 Host 和 Origin，并对连续失败进行限速。

配对码是 6 位数字，有效期 120 秒；过期后在设备本机重新开始配对。连续 5 次失败会按来源地址锁定 300 秒。令牌保存在设置库中，浏览器 Cookie 最长保存一年；重启服务后通常不必重新配对。要撤销全部手机，可在设备本机调用 `DELETE /api/pair/devices`；这会使现有手机 Cookie 失效，但不会删除其他设置。

局域网入口使用明文 HTTP，不能抵御同网段被动监听。不要在访客网络、公共 Wi-Fi 或不可信二层网络中开放。不要把配对码、Cookie、SQLite 设置库或诊断包公开。

## 运行测试

安装开发依赖：

```sh
.venv/bin/python -m pip install -r software/requirements-dev.txt
```

后端完整测试：

```sh
.venv/bin/python -m unittest discover -s software/tests -t software/tests
```

前端测试、类型检查和构建：

```sh
cd software/ui
npm ci
npm test
npm run typecheck
npm run build
cd ../..
git diff --exit-code -- software/ui/dist
```

`ui/dist/` 是设备发布产物，已提交到仓库。修改 `ui/src/` 后必须重新构建；最后一条命令确认生成结果与提交内容一致。

2026-10-14 在当前开源整理工作区中复跑得到：后端 1236 项通过；前端 73 项通过；TypeScript 类型检查和 Vite 生产构建通过。公开副本随后因安全公告把 Vite 升到 6.4.4、Vitest 升到 4.1.11，并重新生成 `ui/dist/`；`npm audit` 从 6 个受影响包节点降为 0，73 项测试、类型检查和构建再次通过。一次本机冒烟还确认 `/` 返回 302 到 `/control`，`/display`、`/control`、`/api/state`、`/api/health` 和 `/api/capabilities` 均返回 200。这些都是无硬件软件证据。

## HTTP 冒烟检查

先在一个终端启动服务，再在另一个终端运行：

```sh
curl -I http://127.0.0.1:8000/
curl -f http://127.0.0.1:8000/display >/dev/null
curl -f http://127.0.0.1:8000/control >/dev/null
curl -f http://127.0.0.1:8000/api/state >/dev/null
curl -f http://127.0.0.1:8000/api/health >/dev/null
curl -f http://127.0.0.1:8000/api/capabilities >/dev/null
```

## 主要接口

| 方法 | 路径 | 用途 |
|---|---|---|
| `GET` | `/api/state` | 当前状态快照与 revision |
| `GET` | `/api/capabilities` | 能力状态、原因和证据等级 |
| `GET` | `/api/health` | 子系统健康状态 |
| `GET` | `/api/time` | 客户端与服务端单调时钟映射 |
| `GET` | `/api/lyrics/document` | 当前歌词文档 |
| `WS` | `/ws/events` | 初始快照与后续 revision 事件 |
| `POST` | `/api/commands` | 统一命令入口 |
| `GET` | `/api/diagnostics` | 脱敏诊断 ZIP |

命令信封形式为 `{action, params, command_id, expected_revision}`。重复的 `command_id` 不会再次执行；`expected_revision` 已过期时返回冲突，让客户端基于新 revision 重试。

完整路由、状态 schema、认证和可复制的 `curl`/WebSocket 示例见 [API 参考](https://github.com/aning0922/Transparent-Speaker/wiki/API-Reference)。所有 CLI 参数和 JSON 配置字段见 [配置参考](https://github.com/aning0922/Transparent-Speaker/wiki/Configuration)。

## 常见问题

### 页面能打开但没有声音

这是桌面演示的预期行为。`FakeAudioOutput` 只记录音量和静音请求。真实输出只在经过设备配置、PipeWire 图和人工听音验证后才能声明可用，见 [设备部署](https://github.com/aning0922/Transparent-Speaker/wiki/Device-Deployment)。

### `device` 模式提示缺设备

这是受控降级。`device` 不会偷偷换成模拟器。没有显式 `--hardware-config` 时，程序不会猜测 evdev、打开 GPIO 或访问 DRI 串口；没有 `--source` 时也不会启动真实接收器。

### 修改了界面但页面仍是旧版本

运行 `npm run build`，并确认 `software/ui/dist/` 已更新。后端直接提供该目录，不在设备上即时编译 React 源码。

### 设置库版本过高，程序以 78 退出

旧程序会拒绝打开由新程序写入的 schema。优先升级程序。若移走设置库让程序重建，会丢失设置、歌词人工绑定和配对令牌，请先备份并明确接受该结果。

### 可以把测试通过写成实板通过吗

不可以。自动测试、合成回放、只读探针、单项硬件观察和整机验收是不同证据层级。公开 issue 或 PR 应写明使用了哪一种证据。

# Device Deployment and Validation

This page divides target-Linux deployment into reversible stages. Everything under `deploy/` is a template: it does not install services, change a display mode, modify networking, or operate hardware by itself. Pass the default desktop demo first, collect device facts second, and only then enable sources and a hardware profile explicitly.

[中文](https://github.com/aning0922/Transparent-Speaker/wiki/Device-Deployment) · [Software quickstart](https://github.com/aning0922/Transparent-Speaker/wiki/Software-Quickstart_EN) · [Configuration](https://github.com/aning0922/Transparent-Speaker/wiki/Configuration_EN) · [API reference](https://github.com/aning0922/Transparent-Speaker/wiki/API-Reference_EN) · [Software architecture](https://github.com/aning0922/Transparent-Speaker/wiki/Software-Architecture_EN) · [Troubleshooting](https://github.com/aning0922/Transparent-Speaker/wiki/Troubleshooting_EN)

## Safety boundary

Before starting:

- use a dedicated bench device; do not run `device --hardware-config` on a development computer;
- verify the board revision, wiring, power, serial voltage levels, and GPIO ownership;
- treat paths, GPIO lines, serial ports, USB VID/PID values, and PipeWire selectors as examples until verified;
- run the default `desktop_demo` first; it does not access real hardware;
- do not automate shutdown, reboot, network switching, pairing, systemd installation, or total power removal;
- a person must verify any shutdown chain that removes total power against the wiring plan; user space must not drive the final cut-off GPIO;
- `bringup_check.py` is read-only by default, but `--tone` produces real audio; do not add it before the listening setup is ready;
- the AirPlay metadata FIFO permits one reader. Do not run the standalone probe while the production runtime owns it.

Replace `<repo>`, `<device-host>`, `<device-user>`, `<timezone>`, and every device node below with actual values. Never commit real host addresses, account names, Wi-Fi names, API keys, or credentials.

## 0. Obtain and pin the source

After the public repository is available, clone it on the development machine and check out the tag or commit being deployed:

```sh
git clone https://github.com/aning0922/Transparent-Speaker.git
cd Transparent-Speaker
git status --short
git rev-parse HEAD
```

Record the commit SHA in every deployment. When using a tag, also record the SHA it resolves to. Do not copy uncommitted files from an arbitrary workspace and still call the result a release. The device needs Python 3.11+, `venv`, runtime system libraries, `curl` for kiosk readiness, and any selected external service. It does not need Node. A development machine that changes UI source needs Node 20+ and npm.

## 1. Establish release gates on the development machine

From the repository root:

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

Resolve every failure before deployment. The default `--print-capabilities` output describes the desktop demo, so physical capabilities should remain unverified.

The minimum open-source software payload is:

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

Do not package `software/var/`, virtual environments, `node_modules/`, private historical notes, device logs, settings databases, imported lyrics, or probe evidence.

`requirements.txt` includes `constraints-release.txt`; copy both while preserving their relative paths. Together they pin direct and transitive release dependencies. Do not copy only requirements and let the device resolve arbitrary newer versions.

Keep test logs, Python/npm versions, lockfile hashes, commit SHA, and build-output diff as release evidence. The committed UI development dependencies are currently Vite 6.4.4 and Vitest 4.1.11; the actual release remains governed by `package.json` and `package-lock.json`.

## 2. Copy to the device and run the desktop demo first

One example application path is `/opt/lyric-speaker/app`. Copy only the release payload, then create the environment locally on the device:

```sh
cd <repo>
python3 -m venv .venv
.venv/bin/python -m pip install --upgrade pip
.venv/bin/python -m pip install -r software/requirements.txt
```

Start on loopback without a real source or hardware:

```sh
.venv/bin/python software/app.py \
  --mode desktop_demo \
  --host 127.0.0.1 \
  --port 8000 \
  --settings /var/lib/lyric-speaker/demo/settings.db \
  --log-dir /var/lib/lyric-speaker/demo/logs
```

Verify locally on the device:

```sh
curl -f http://127.0.0.1:8000/api/time
curl -f http://127.0.0.1:8000/display >/dev/null
curl -f http://127.0.0.1:8000/control >/dev/null
```

This proves that Python, the backend, and static assets run. It still uses simulated source, output, knob, and dimmer boundaries.

## 3. Collect read-only evidence

After stopping the demo, record system facts without changing configuration:

```sh
uname -a
python3 --version
timedatectl show -p NTPSynchronized
pw-dump > /tmp/transparent-speaker-pw-dump.json
wpctl status
.venv/bin/python software/tools/bringup_check.py \
  --outdir /tmp/transparent-speaker-bringup
```

A `pass` from `bringup_check.py` means only that a system interface matched the probe's expectation. It is not physical acceptance. Synthetic fixtures, `--assume-linux` replay, and `--tone-dry-run` are not device evidence.

List knob candidates first, then select the actual node explicitly:

```sh
.venv/bin/python software/tools/ec11_probe.py --list
.venv/bin/python software/tools/ec11_probe.py \
  --device <actual-input-device> \
  --seconds 30 \
  --json /tmp/transparent-speaker-ec11.json
```

The probe only reads events. Automatic candidate discovery does not replace an exact profile binding. A GPIO backend also requires verification of gpiochip name, label, line count, and ownership.

Read-only Bluetooth evidence:

```sh
.venv/bin/python software/tools/bluez_probe.py \
  --read \
  --samples 3 \
  --interval 5 \
  --json
```

This does not pair or connect a device. `--selftest` uses synthetic data only. A single position value cannot prove that AVRCP position works; collect multiple advancing samples during playback.

Run the AirPlay probe only while the production runtime does not own the FIFO:

```sh
.venv/bin/python software/tools/airplay_metadata_probe.py \
  --read \
  --pipe <actual-metadata-fifo> \
  --out /tmp/transparent-speaker-airplay.jsonl \
  --seconds 30

.venv/bin/python software/tools/airplay_metadata_probe.py \
  --report /tmp/transparent-speaker-airplay.jsonl
```

Successful metadata parsing does not prove that audio reached the USB output, nor that lyrics, pause, or the timeline passed acceptance.

## 4. Create device-local configuration copies

Do not treat a reference profile as a device fact. Copy it and verify every field:

```sh
mkdir -p /etc/lyric-speaker
cp software/config/hardware_k11c.json /etc/lyric-speaker/hardware.json
cp software/config/sources.json /etc/lyric-speaker/sources.json
cp software/config/spotify.json /etc/lyric-speaker/spotify.json
```

At minimum, check these hardware-profile fields:

- actual `/proc/device-tree/model` contents;
- exact evdev binding or GPIO input backend;
- gpiochip path, name/label, line count, A/B/key lines, and lock file;
- serial device, 9600 8N1 parameters, slave address, and PID/VID identity;
- independent dimmer power, common ground, and signal direction;
- a low-light test budget that proves safe zero first and increases in small steps.

At minimum, check these source fields:

- product USB-output VID/PID and one unique PipeWire node;
- exactly one current `pw-dump` match for each Spotify and AirPlay stream selector;
- keep `allow_unknown_outputs=false` and `require_product_output=true`;
- startup volume and ceiling appropriate for the amplifier, speakers, and bench;
- AirPlay metadata FIFO matching the receiver configuration;
- explicit Bluetooth pairing with automatic connection disabled by default.

Configuration files must not contain Wi-Fi passwords, Spotify API keys, cookies, or pairing tokens.

See [Configuration](https://github.com/aning0922/Transparent-Speaker/wiki/Configuration_EN) for every field and constraint. Keep a checklist mapping reference value → measured device value → evidence command/file → reviewer. A valid JSON load for USB VID/PID, PipeWire selectors, GPIO lines, serial, and brightness curve proves configuration syntax only, not device acceptance.

## 5. Start device mode in stages

### 5.1 No hardware profile or source

```sh
.venv/bin/python software/app.py \
  --mode device \
  --host 127.0.0.1 \
  --settings /var/lib/lyric-speaker/settings.db \
  --log-dir /var/lib/lyric-speaker/logs
```

The network boundary uses NetworkManager, but knob, serial, and receiver integrations remain disabled. Missing components should appear degraded or rejected rather than simulated as healthy.

### 5.2 Enable only the verified hardware profile

```sh
.venv/bin/python software/app.py \
  --mode device \
  --hardware-config /etc/lyric-speaker/hardware.json \
  --host 127.0.0.1 \
  --settings /var/lib/lyric-speaker/settings.db \
  --log-dir /var/lib/lyric-speaker/logs
```

A board-identity mismatch should refuse startup. Verify knob events, menus, brightness preview, commit/cancel, device readback, display off, and wake in sequence. Use short low-brightness tests with a person watching. Register readback does not prove actual PWM, optical behavior, or temperature.

### 5.3 Enable one real source

Spotify example:

```sh
.venv/bin/python software/app.py \
  --mode device \
  --source spotify \
  --spotify-config /etc/lyric-speaker/spotify.json \
  --settings /var/lib/lyric-speaker/settings.db
```

AirPlay example:

```sh
.venv/bin/python software/app.py \
  --mode device \
  --source airplay \
  --airplay-config /etc/lyric-speaker/sources.json \
  --settings /var/lib/lyric-speaker/settings.db
```

Soloist is an external official component and is not bundled with this project. Store its API key only in an owner-readable credential file, never in shell history, repository configuration, screenshots, or diagnostic attachments. Bind its WebSocket endpoint to loopback only.

### 5.4 Enable multi-source routing and real output last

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

Verify, in order: unique USB output identity; initial mute and safe volume; source claim only after an actual audio session; no mixing; no routing to an unknown output; no automatic resume of the previous source; volume/mute readback; lyrics-session invalidation; and honest failure degradation. Finish with a human low-volume left/right listening check.

## 6. Kiosk

Edit a device-local copy rather than writing device facts into the repository template:

```sh
cp software/deploy/display/kiosk.env /etc/lyric-speaker/kiosk.env
```

Set the actual `CHROMIUM_BIN` and display backend. `APP_URL` normally remains loopback. The launcher records DRM connectors and the first three modes read-only; it does not write a resolution or sysfs value. Run it manually first:

```sh
KIOSK_ENV_FILE=/etc/lyric-speaker/kiosk.env \
  software/deploy/display/kiosk-launch.sh
```

Verify a writable Chromium profile, active sandbox, full-screen output, no desktop overlays, and clean termination. A visible image does not prove a native EDID mode, hardware acceleration, flicker-free startup, or long-term stability.

## 7. systemd templates

The templates assume `/opt/lyric-speaker/app` and a service account named `lyric-speaker`. Before copying, review paths, user, group, supplementary groups, writable directories, and arguments line by line. The default `lyricspeaker.service` runs only `--mode device`; it does not enable `--source` or `--hardware-config`. Use a device-local drop-in to replace `ExecStart` with the complete explicit command when these are required.

Installation order:

1. Create the dedicated service account and directory ownership.
2. Run the exact `ExecStart` command manually and verify its exit and logs.
3. Copy units to `/etc/systemd/system/` and run `systemctl daemon-reload`.
4. Start the backend first; inspect `systemctl status` and `journalctl`.
5. Start the kiosk next.
6. Enable receivers and the updater last.
7. Use `enable` only after manual start, stop, and failure recovery have passed.

System time belongs to timesyncd or chrony. After setting the real timezone, accept synchronization only from `timedatectl show -p NTPSynchronized`; the application's “plausible wall clock” marker does not prove synchronization.

If a rollback opens a database with a newer schema, the backend exits with code 78 and the unit prevents a restart loop. Upgrade the program or restore a known compatible backup. Moving the database aside loses settings and tokens.

### Upgrade and rollback

Before upgrading, stop cleanly, record the current commit/tag, back up the settings database, user-imported lyrics, and device-local configuration, and preserve file ownership/mode. Never commit this user data. Run the new version in the foreground on loopback first, validate `/api/time`, state, and diagnostics, then switch the service path.

A rollback must account for code, `ui/dist`, configuration schema, and settings schema together. If old code exits 78 on a new database, keep the service stopped and restore the complete pre-upgrade backup or upgrade the code again. Never make the database “compatible” by deleting tables or editing the schema version. After rollback, run the desktop demo, then re-enable boundaries in the 5.1→5.4 order.

An operator may use version directories and an atomic symlink, but whether `/opt/lyric-speaker/app` uses that layout belongs to the target installation. Until verified on that device, this Wiki does not claim a ready-made installer, remote update URL, or successful rollback.

## 8. Acceptance matrix

| Item | Minimum evidence | Must not be reported as |
|---|---|---|
| Automated tests | command, versions, pass count | device pass |
| System interface | read-only probe and raw report | physical function pass |
| USB audio | unique enumeration, PipeWire graph, nonzero PCM | audible speaker output |
| Audible output | human low-volume left/right confirmation | long-term stability, sound quality, or safety pass |
| EC11 | raw events plus direction/button samples | final menu feel |
| DRI | identity, write, readback, and final safe zero | actual PWM, flicker-free behavior, optical linearity, or thermal safety |
| AirPlay/Spotify | metadata, position, session, and nonzero PCM | product-speaker output |
| Display | connector, mode, and visual observation | native EDID mode, flicker-free behavior, or long-term stability |
| Shutdown | per-step logs and human observation | permission for automation to cut total power |

Full device acceptance should also cover cold boot, repeated reboot, service failures, offline recovery, receiver restart, corrupted-settings backup behavior, low disk space, long playback, resource use, and safe stopping.

## 9. Diagnostics and cleanup

Runtime endpoints:

```sh
curl -f http://127.0.0.1:8000/api/health
curl -f http://127.0.0.1:8000/api/capabilities
curl -f -o /tmp/transparent-speaker-diagnostics.zip \
  http://127.0.0.1:8000/api/diagnostics
```

The diagnostic archive uses allowlist-style redaction and a hard size limit, but a person must still inspect track names, device names, SSIDs, paths, and environment fingerprints before publication. Never publish the settings database, complete journal, process list, credential file, or an unreviewed `pw-dump`.

See [API reference](https://github.com/aning0922/Transparent-Speaker/wiki/API-Reference_EN) for authentication, error envelopes, and command states. Prefer read-only GET requests during diagnosis. Never probe liveness with `shutdown`, `restart`, network provisioning, or hardware-write commands.

After stopping the application, verify that receivers no longer claim output, volume/mute state follows policy, the dimmer reads back a safe value, settings were flushed, and no service is in a restart loop. Final power removal remains the responsibility of the established kernel/hardware chain and human acceptance.

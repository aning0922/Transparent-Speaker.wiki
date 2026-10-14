# 发布与维护

[English](https://github.com/aning0922/Transparent-Speaker/wiki/Publishing_EN) · [Wiki 首页](https://github.com/aning0922/Transparent-Speaker/wiki/Home)

项目仓库：[aning0922/Transparent-Speaker](https://github.com/aning0922/Transparent-Speaker)。版本下载：[GitHub Releases](https://github.com/aning0922/Transparent-Speaker/releases)。源码中的 `wiki/` 是文档的维护入口；在线 GitHub Wiki 是从这里生成的阅读版本。

## 获取与核对版本

```sh
git clone https://github.com/aning0922/Transparent-Speaker.git
cd Transparent-Speaker
git checkout v0.1.0-alpha.1
python3 scripts/check_release.py
```

第一版是原型预发布：`v0.1.0-alpha.1`。这个版本号标识公开软件与设计快照，不把 V26 候选升级为制造放行。若从 Release 下载 ZIP，应同时下载对应 `.sha256`，在同目录校验：

```sh
# macOS
shasum -a 256 -c Transparent-Speaker-v0.1.0-alpha.1.zip.sha256
# Linux
sha256sum -c Transparent-Speaker-v0.1.0-alpha.1.zip.sha256
```

文件名以实际 Release 附件为准。解压后进入项目根目录运行 `scripts/check_release.py`；它检查文件清单与本地文档链接。检查原始下载包应先于运行应用或重建 CAD。

## 三种记录各管什么

| 文件 | 用途 | 更新方式 |
| --- | --- | --- |
| `release/source-files.json` | 初次从原工程导出的来源路径、摘要与变换 | 保留历史证据；后续贡献通过 Git 提交追溯 |
| `release/manifest.json` | 当前公开文件字节数和 SHA-256 | 有意修改后检查差异，再用 `--write-manifest` 更新 |
| `release/VALIDATION.md` | 测试、渲染、CAD和实物证据边界 | 新证据明确写日期、命令、环境、结果与未覆盖范围 |

清单一致只说明文件未偏离该清单，不代替源码审查或实物验证。CAD解压出的两个大 STEP、本地数据库、依赖和缓存不属于源码包。

## 贡献者的改动流程

1. Fork 或创建工作分支，避免直接在发布 tag 上修改。
2. 只修改本次问题所需内容；软件改动按 [贡献指南](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/CONTRIBUTING.md) 测试，CAD改动按 [制造说明](https://github.com/aning0922/Transparent-Speaker/wiki/Manufacturing) 在一次性副本中验证。
3. 同步中英文 Wiki，确认示例参数与真实接口一致。新资源记录来源和许可。
4. 修改 UI 源码时重建 `software/ui/dist/`，将源码和产物一起提交。
5. 查看清单差异，确认没有本机数据，再刷新清单并再次检查：

```sh
python3 scripts/check_release.py
# 第一条可能因有意修改报告 Inventory differs，先逐项确认。
python3 scripts/check_release.py --write-manifest
python3 scripts/check_release.py
git diff --stat
git diff --check
```

提交内容、依据和验证结果。不要为让检查变绿而删掉失败测试或把未实测项改成通过。

## 维护者发布流程

先等目标提交的 GitHub Actions 通过，再生成 Release 附件。若涉及源码或依赖，测试包括后端、前端、类型与生产构建；文档更新至少需要链接、清单和图像复核。原始工程 Git 历史、采购记录、账户配置、设备数据和厂商附件都不应带入公开仓库。

生成可校验源码包：

```sh
python3 scripts/package_release.py \
  --output ../release-artifacts/Transparent-Speaker-v0.1.0-alpha.1.zip \
  --prefix Transparent-Speaker-v0.1.0-alpha.1
```

打包器只使用已经核对的清单条目，会生成 ZIP 和 `.sha256`，并拒绝覆盖已有输出。后续版本使用新的版本号和路径。发布时附上 ZIP、`.sha256` 和 `release/manifest.json`，为候选状态保留 **Pre-release** 标记。已经公开的 tag 不应移动；修订后创建新版本。

## 同步 GitHub Wiki

具有仓库写权限的维护者可克隆 Wiki。首次启用 Wiki 时需先在网页创建 Home 页；随后可以用 Git 维护完整目录。

```sh
git clone https://github.com/aning0922/Transparent-Speaker.wiki.git ../Transparent-Speaker.wiki
python3 scripts/export_wiki.py \
  --repo-url https://github.com/aning0922/Transparent-Speaker \
  --ref v0.1.0-alpha.1 \
  --output ../wiki-export-v0.1.0-alpha.1
```

导出器把页面间链接改成 Wiki 地址，源码文件链接固定到给定 tag，图像链接转为可渲染的原始图像 URL。它本身不会联网或推送。将生成的 Markdown 复制到 Wiki checkout，查看 `git diff`，检查 Home、侧栏、中英文切换、图片和下载链接，然后提交推送。不要把只存在于本机的绝对路径写入页面。

每次导出使用新的输出目录；若删掉或重命名了源页面，明确处理 Wiki checkout 中对应的旧页。不要删除与本次更新无关的用户页面。`_Sidebar.md` 和 `_Footer.md` 分别控制导航和页脚。

## 出问题时

- **清单不匹配**：核对是否在发布包里重建过 CAD/UI，或混入了不同版本文件。重新下载同一个版本可区分下载问题和本地改动；不要直接重写清单掩盖问题。
- **Wiki 图片不显示**：核对 `--repo-url`、`--ref` 和图片是否存在于对应提交；使用导出器，不要把 `blob` 页面 URL 当图片 URL。
- **测试通过但实物失败**：把结果写进 [验收表](https://github.com/aning0922/Transparent-Speaker/wiki/Validation-Worksheet)，撤回受影响打印建议，保留失败的版本与条件。
- **发现私密信息**：先停止继续传播，按 [安全说明](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/SECURITY.md) 私密报告；凭据需轮换。不要以为仅删当前文件就删除了 Git 历史。

官方说明：[GitHub Wiki](https://docs.github.com/en/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages) · [大文件限制](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github)。

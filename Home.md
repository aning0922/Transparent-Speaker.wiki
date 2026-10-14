# 透明歌词音箱 Wiki

[简体中文](https://github.com/aning0922/Transparent-Speaker/wiki/Home) · [English](https://github.com/aning0922/Transparent-Speaker/wiki/Home_EN) · [GitHub](https://github.com/aning0922/Transparent-Speaker) · [Releases](https://github.com/aning0922/Transparent-Speaker/releases)

![V26 assembly](https://raw.githubusercontent.com/aning0922/Transparent-Speaker/v0.1.0-alpha.1/docs/assets/hero-v26.png)

这里是项目的使用、结构、制造和维护手册。可以先在电脑上运行演示，无需购买硬件。结构仍为 **V26 制造候选 02**，实物试片与整机验收尚未完成。

## 按你的目标开始

- **体验软件**：[软件快速开始](https://github.com/aning0922/Transparent-Speaker/wiki/Software-Quickstart) → [配置参考](https://github.com/aning0922/Transparent-Speaker/wiki/Configuration) → [故障排查](https://github.com/aning0922/Transparent-Speaker/wiki/Troubleshooting)
- **理解或制作原型**：[硬件总览](https://github.com/aning0922/Transparent-Speaker/wiki/Hardware-Overview) → [零件目录](https://github.com/aning0922/Transparent-Speaker/wiki/Parts-Catalog) → [接线与 BOM](https://github.com/aning0922/Transparent-Speaker/wiki/Wiring-and-BOM) → [制造与试片](https://github.com/aning0922/Transparent-Speaker/wiki/Manufacturing) → [装配与验证](https://github.com/aning0922/Transparent-Speaker/wiki/Assembly-and-Validation) → [验收记录表](https://github.com/aning0922/Transparent-Speaker/wiki/Validation-Worksheet)
- **开发与扩展**：[软件架构](https://github.com/aning0922/Transparent-Speaker/wiki/Software-Architecture) → [API 参考](https://github.com/aning0922/Transparent-Speaker/wiki/API-Reference) → [设备部署](https://github.com/aning0922/Transparent-Speaker/wiki/Device-Deployment)
- **维护与发布**：[发布与维护](https://github.com/aning0922/Transparent-Speaker/wiki/Publishing)

## 完整目录

| 页面 | 内容 |
| --- | --- |
| [软件快速开始](https://github.com/aning0922/Transparent-Speaker/wiki/Software-Quickstart) | 第一次运行、显示与控制、歌词与测试 |
| [配置参考](https://github.com/aning0922/Transparent-Speaker/wiki/Configuration) | CLI、文件配置、默认值与本机覆盖 |
| [软件架构](https://github.com/aning0922/Transparent-Speaker/wiki/Software-Architecture) | 状态所有者、命令、事件和音源仲裁 |
| [API 参考](https://github.com/aning0922/Transparent-Speaker/wiki/API-Reference) | HTTP、WebSocket、配对与错误处理 |
| [设备部署](https://github.com/aning0922/Transparent-Speaker/wiki/Device-Deployment) | Linux、服务、硬件profile、音源与逐项验证 |
| [故障排查](https://github.com/aning0922/Transparent-Speaker/wiki/Troubleshooting) | 安装、界面、配对、歌词、音源与硬件问题 |
| [硬件总览](https://github.com/aning0922/Transparent-Speaker/wiki/Hardware-Overview) | 系统组成、版本关系与几何边界 |
| [零件目录](https://github.com/aning0922/Transparent-Speaker/wiki/Parts-Catalog) | 编号、版本选择、V26改件与模型下载 |
| [接线与 BOM](https://github.com/aning0922/Transparent-Speaker/wiki/Wiring-and-BOM) | 电源分路、GPIO、UART、USB与五金数量 |
| [制造与试片](https://github.com/aning0922/Transparent-Speaker/wiki/Manufacturing) | 文件选择、T01/T02/T03、切片和CAD重建 |
| [装配与验证](https://github.com/aning0922/Transparent-Speaker/wiki/Assembly-and-Validation) | 分阶段装配、检查点与停止条件 |
| [验收记录表](https://github.com/aning0922/Transparent-Speaker/wiki/Validation-Worksheet) | 可复制填写的试片、配合和整机验证表 |
| [发布与维护](https://github.com/aning0922/Transparent-Speaker/wiki/Publishing) | 源码、Wiki、Release、校验清单和维护流程 |

## 版本与证据

首个公开软件与设计快照为 **v0.1.0-alpha.1**。V25 是来源几何基线，V26 修订19个打印件且没有新增五金型号。软件测试、CAD名义检查和实物结果分开记录。旧 P04 盘次已撤回。

参见 [发布验证](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/release/VALIDATION.md)、[来源记录](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/release/PROVENANCE.md)、[图像来源](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/release/visuals.json)、[许可证](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/LICENSE) 和 [第三方声明](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/THIRD_PARTY_NOTICES.md)。图像是材质近似的CAD渲染，不是实物照片或制造验收证据。

每篇Wiki的版本化源文件位于仓库 `wiki/` 目录。修改时同步中英文，并按照 [发布与维护](https://github.com/aning0922/Transparent-Speaker/wiki/Publishing) 更新在线Wiki。

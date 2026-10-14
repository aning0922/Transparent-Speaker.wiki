# 接线与 BOM

[English](https://github.com/aning0922/Transparent-Speaker/wiki/Wiring-and-BOM_EN) · [硬件概览](https://github.com/aning0922/Transparent-Speaker/wiki/Hardware-Overview) · [装配与验证](https://github.com/aning0922/Transparent-Speaker/wiki/Assembly-and-Validation)

本页是公开配置的接口参考，不是已放行的整机接线作业指导。先在断电状态核实板型、连接器朝向、额定电流、绝缘、保险和拉力释放；未在表中明确的针脚/端点不得根据照片或相邻引脚推测。

## 核心组件和物料边界

| 子系统 | 当前公开参考 | 数量 / 边界 |
| --- | --- | --- |
| 控制板 | KICKPI K11C V1.2 / RK3566 | 1；需匹配设备镜像、内核和显示 |
| 显示 | LG LP156WFC-SPN1 裸屏、原生 eDP | 1；COF/eDP 不承受夹紧或锐弯 |
| 功放/单元 | FLOG TAS5805 USB / Bluetooth DSP；B3N | 功放 1、左右单元各 1；主要用 USB 输入 |
| 编码器 | EC11 圆板模块 + 3.3 V LDO | 各 1；必须用本页 LDO 方案，不能把模块丝印等同于供电确认 |
| 照明 | DFRobot DRI0050、12 V 恒压灯带与光学件 | 1 套；温升、PWM 和光学效果待整机验证 |
| 外置输入 | 12 V / 10 A 设计规格，DC 5.5/2.5 mm，中心正极 | 实际连续额定、保险配合与安装待验证 |

[五金数量 CSV](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/hardware/fasteners-v26.csv) 是模型计数：124 个嵌件、153 颗螺钉；非采购包装清单，不含胶、线材、垫片和未绑定物件。嵌件字段的三个尺寸顺序沿用项目数据，不能靠名称反推。V26 只有 S04 −2 / S05 +2 的五金差量，没有新增采购 SKU。

## 已确认的信号连接

| 功能 | K11C 端 | 外设端 / 约束 |
| --- | --- | --- |
| FLOG USB | J2502-2 D−、-3 D+、-4 GND | 接 FLOG 背面焊盘；J2502-1 VBUS 悬空并绝缘；FLOG 另供 12 V |
| 调光 UART7 | J9100-17 TX、-15 RX、-13 GND | DRI J4-2 RX、J4-1 TX、J4-3 GND；J4-4 VCC **不接**，DRI 独立 12 V |
| 编码器 A / B / KEY | J9100-5 GPIO3_D2、-7 GPIO3_D3、-9 GPIO3_D4 | chip3 lines 26/27/28；每根参考线束保留 1 kΩ 串阻 |
| 编码器公共地 | J9100-6 GND | 与 LDO 输入地支线分开回到板端 |
| LDO 输入与输出 | J9100-2 5 V、-3 GND → LDO VIN/GND | LDO OUT 3.3 V **只接编码器供电端** |
| LCD | 原生 eDP 连接器和匹配屏线 | 保留完整线束、自然弯曲和应力释放 |

UART 软件参考为 `/dev/ttyS7`、9600 8N1、Modbus 地址 50，见 [hardware_k11c.json](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/software/config/hardware_k11c.json)。GPIO 行号和设备节点随实际内核复核。LDO 方案已有慢转/按压和一次关机稳态记录，但高速、瞬态、长期行为未验证；不要改接常供 3.3 V，也不要把 UART 的 TX/RX/GND 与编码器 GPIO/LDO 供电混为同一接口。

## 电源、回流与关机边界

设计分路为：外置 12 V → F0 → PA；PA 经继电器 NO 为 PS；PS 经 F1 给主板/显示、F2 给功放、F3 给照明；PA 经 F4 给常供电源控制，负极回 PG。设计初值为 F0 T8 A、F1 T5 A、F2 T3 A、F3 T1.25 A、F4 T0.5 A，尚未完成启动浪涌、系列、DC 额定和保护配合验证。

功放 L+/L− 只接左单元，R+/R− 只接右单元。**L− 与 R− 不是公共地：两者不能互连，也不能接 PG。** USB 地不能替代独立功率回流。主板背焊 12 V 入口仍是设计方案，成品绝缘与连接须实测；不可同时接两路主板供电。

最终切电 GPIO3_D5 / J9100-11 留给内核关机末期，不由用户态直接驱动。QF 不能判断 Linux 是否已安全关机；整机实测前不要启用自动总电源切断。通电、异常断电和温升记录应填入 [装配与验证](https://github.com/aning0922/Transparent-Speaker/wiki/Assembly-and-Validation) 的验收表。

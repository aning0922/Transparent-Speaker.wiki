# 硬件概览

![V26 整机示意渲染](https://raw.githubusercontent.com/aning0922/Transparent-Speaker/v0.1.0-alpha.1/docs/assets/hero-v26.png)

透明扬声器由打印结构、显示/光学件、左右声腔、控制板和独立低压供电组成。本页的公开硬件基线是 **V25**；最新工作为 **V26 manufacturing candidate 02**（2026-10-11 完成名义复核）。这不是量产版，也不是“整机可直接打印”声明：T01/T02/T03、整机装配、强度、热、疲劳、密封与真实线束均未实测通过。

## 先选择正确的模型

| 目标 | 下载/打开的文件 | 使用边界 |
| --- | --- | --- |
| 检查稳定公开基线 | [V25 打印件目录](https://github.com/aning0922/Transparent-Speaker/tree/v0.1.0-alpha.1/models/v25_recessed/print_parts) | 参考模型；仍须按自己的机器验证 |
| 检查 V26 总装 | [V26 候选总装 `.step.gz`](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/reports/v26_manufacturability_revision_20261010/candidate_assembly.step.gz) | 解压到工作副本；不提交解压出的约 104 MB STEP |
| 查看 V26 的改件输出 | [V26 `print_parts/`](https://github.com/aning0922/Transparent-Speaker/tree/v0.1.0-alpha.1/reports/v26_manufacturability_revision_20261010/print_parts) | 先做试片，未放行整机打印 |
| 做 T01 配合试片 | [T01 91/92](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/reports/v26_p04_flat_base_candidate_20261010/trial_only/T01_91_92_joint_trial.3mf) | 历史 P04 的局部验证，未验收即必须先做 |
| 做 T02/T03 | [V26 `trial_only/`](https://github.com/aning0922/Transparent-Speaker/tree/v0.1.0-alpha.1/reports/v26_manufacturability_revision_20261010/trial_only) | 仅验证指定接口，不能代替正式件 |
| 审阅模型变化与核验 | [candidate summary](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/reports/v26_manufacturability_revision_20261010/candidate_summary.json) · [delivery record](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/reports/v26_manufacturability_revision_20261010/delivery.json) | CAD/切片记录，不是实物证书 |

V25 完整 STEP 约 92 MB；V26 用无损压缩总装保存以适应 GitHub 单文件限制。公开导出边界在 [hardware allowlist](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/hardware-allowlist.json)；它排除了私有聊天、照片、订单、收据和采购证据。

## V26 的范围与编号

候选总装记录 **635** 个建模实体，**23** 个变更实体；其中 **19** 个是变更打印件。01–30 号打印件保持不变。`19` 表示需要关注的打印件数，**不是**全机打印件总数；`61` 是当前打印编号序列中的末号，不等于 V26 只有 61 件或仅有 19 件。四个金属/紧固变更实体（两个 `front_tab_insert` 与两个 `front_tab_screw`）解释了 23 与 19 的差额。

| 打印号 | 名称 / 候选文件 |
| --- | --- |
| 31 / 32 / 33 | 右电子仓底座 [`31_bay_base_R_candidate.stl`](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/reports/v26_manufacturability_revision_20261010/print_parts/31_bay_base_R_candidate.stl)；左底座 [`32_bay_base_L_candidate.stl`](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/reports/v26_manufacturability_revision_20261010/print_parts/32_bay_base_L_candidate.stl)；唯一 eDP 槽前壁 [`33_bay_front_wall_candidate.stl`](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/reports/v26_manufacturability_revision_20261010/print_parts/33_bay_front_wall_candidate.stl) |
| 34 / 35 | 左/右实心遮光仓盖 [`34`](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/reports/v26_manufacturability_revision_20261010/print_parts/34_bay_lid_L_current.stl) / [`35`](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/reports/v26_manufacturability_revision_20261010/print_parts/35_bay_lid_R_current.stl) |
| 37 / 41 | 两根带定位舌和横梁螺钉座的纵梁 [`37`](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/reports/v26_manufacturability_revision_20261010/print_parts/37_corner_-1_-1_current.stl) / [`41`](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/reports/v26_manufacturability_revision_20261010/print_parts/41_corner_1_-1_current.stl) |
| 39 / 43 / 45 / 48 | 四根后置声腔承梁/显示侧耳座 [`39`](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/reports/v26_manufacturability_revision_20261010/print_parts/39_crossrail_-1_-1_Zup.stl) · [`43`](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/reports/v26_manufacturability_revision_20261010/print_parts/43_crossrail_1_-1_Zup.stl) · [`45`](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/reports/v26_manufacturability_revision_20261010/print_parts/45_crossrail_-1_1_Zup.stl) · [`48`](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/reports/v26_manufacturability_revision_20261010/print_parts/48_crossrail_1_1_Zup.stl) |
| 44 / 47 | 左可拆后检修框 [`44`](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/reports/v26_manufacturability_revision_20261010/print_parts/44_rear_frame_L_Zup.stl)；右低位横向接口检修框 [`47`](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/reports/v26_manufacturability_revision_20261010/print_parts/47_rear_frame_R_Zup.stl) |
| 52 / 53 | 左/右显示光学共用托架 [`52`](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/reports/v26_manufacturability_revision_20261010/print_parts/52_lcd_holder_L_Zup.stl) / [`53`](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/reports/v26_manufacturability_revision_20261010/print_parts/53_lcd_holder_R_Zup.stl) |
| 56 / 57 / 60 / 61 | 左后盖 A/B [`56`](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/reports/v26_manufacturability_revision_20261010/print_parts/56_L_04_rear_cover_A_current.stl) / [`57`](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/reports/v26_manufacturability_revision_20261010/print_parts/57_L_05_rear_cover_B_current.stl)，右后盖 A/B [`60`](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/reports/v26_manufacturability_revision_20261010/print_parts/60_R_04_rear_cover_A_current.stl) / [`61`](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/reports/v26_manufacturability_revision_20261010/print_parts/61_R_05_rear_cover_B_current.stl) |

38、42、46、49 是这轮中仅调整打印姿态/支撑的既有编号，不计入 19 个变更打印件；其输出仍在同一 [目录](https://github.com/aning0922/Transparent-Speaker/tree/v0.1.0-alpha.1/reports/v26_manufacturability_revision_20261010/print_parts)。各项语义、系统和几何标识以 [候选清单](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/reports/v26_manufacturability_revision_20261010/candidate_changed_manifest.json) 为准。

![V26 模块示意图](https://raw.githubusercontent.com/aning0922/Transparent-Speaker/v0.1.0-alpha.1/docs/assets/modules-v26.png)

## 证据说明与五金计数

名义检查记录 124 个嵌件入口和导孔净空、8,133 个离散刚性拆装位置、30 个 STL 和 20 个正式诊断切片。结果为“名义通过”，**不证明**热熔不开裂、螺纹耐久、连续工具运动、线束柔性、承载或气密。核验数据见 [final checks](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/reports/v26_manufacturability_revision_20261010/final_checks.json)、[STL checks](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/reports/v26_manufacturability_revision_20261010/analysis/stl_checks.json) 和 [入口/空腔检查](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/reports/v26_manufacturability_revision_20261010/analysis/entries_and_voids.json)。

候选模型使用 **124** 个热熔嵌件，分为 8 种规格：M2×3×3.2 (14)、M2×4×3 (2)、M2×6×3 (7)、M2.5×4×4 (10)、M2.5×5×4 (28)、M3×5.7×4.6 (10)、M3×5×4 (7)、M3×6×4 (46)。模型使用 **153** 颗螺钉：S01 9、S04 6、S05 6、S09 4、S15 2、S22 4、U01 10、U02 30、U03 70、U04 12。它们是模型计数，非采购包装数量；不含胶、线材、垫片或清单未绑定的物件。V26 没有新增采购 SKU，仅将两处底座—前壁连接从 S04 改为 S05（S04 −2，S05 +2）。完整表在 [fasteners-v26.csv](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/hardware/fasteners-v26.csv)。

完整的编号、STEP/STL 选择和下载链接见 [零件目录](https://github.com/aning0922/Transparent-Speaker/wiki/Parts-Catalog)。下一步从 [制造说明](https://github.com/aning0922/Transparent-Speaker/wiki/Manufacturing) 的试片开始，再按 [验收记录表](https://github.com/aning0922/Transparent-Speaker/wiki/Validation-Worksheet) 建立实测记录；接线只依 [接线与 BOM](https://github.com/aning0922/Transparent-Speaker/wiki/Wiring-and-BOM) 中明确的公开配置。

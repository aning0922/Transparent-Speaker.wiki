# 制造说明

![V26 结构爆炸示意图](https://raw.githubusercontent.com/aning0922/Transparent-Speaker/v0.1.0-alpha.1/docs/assets/exploded-v26.png)

V26 manufacturing candidate 02 的名义 CAD 检查已完成，但 `physical_trial_passed=false`、`whole_machine_print_released=false`。请只把它用于分阶段验证，不能据此宣称已经量产或可直接打印整机。候选状态以 [delivery record](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/reports/v26_manufacturability_revision_20261010/delivery.json) 和 [candidate summary](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/reports/v26_manufacturability_revision_20261010/candidate_summary.json) 为准。

## 工艺边界

记录的正式材料为 PETG Matte black、0.2 mm 层高。这是历史候选设置，不是可复制到任意打印机的预设。每次正式打印前，应在自己的切片器中复查首层接触面、承力面、孔/嵌件方向、悬垂、支撑可拆性和功能面的支撑痕迹。V26 中 38/42 反面落床；37/41/46/49 保持姿态且只从热床生成支撑；其余按 [候选输出目录](https://github.com/aning0922/Transparent-Speaker/tree/v0.1.0-alpha.1/reports/v26_manufacturability_revision_20261010/print_parts) 中文件姿态处理。不要为增加接触面积而翻转带孔柱、斜孔或承力面的件。

`3MF` 的质量和时间只是当时切片估算：T02 约 4.29 g / 31 分钟，T03 约 23.3 g / 2 小时 04 分钟。它们会因机器、喷嘴、耗材干燥、切片器和操作改变，也不能视为用料报价或通过证据。

## 试片顺序、范围与停止条件

| 阶段 | 下载 | 样件/目的 | 通过后才可做 | 立即停止条件 |
| --- | --- | --- | --- | --- |
| T01 | [91/92 联动试片](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/reports/v26_p04_flat_base_candidate_20261010/trial_only/T01_91_92_joint_trial.3mf) | 底座—前壁接口配合 | 对应接口的正式件 | 配合顶死、孔偏、裂纹、螺钉需强拧；历史试片未实测则不可跳过 |
| T02 | [entries and lids](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/reports/v26_manufacturability_revision_20261010/trial_only/T02_entries_and_lids.3mf) | 93 后检修框嵌件入口；94/95 左右仓盖搭接 | 相关盖板/后框正式件 | 嵌件裂、松转、孔残留；盖板不齐平或无法按左先右后拆卸 |
| T03 | [support interfaces](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/reports/v26_manufacturability_revision_20261010/trial_only/T03_support_interfaces.3mf) | 96 显示托架足；97 承梁；98 胶台框脚座；99 纵梁斜孔 | 对应托架、承梁/框架件 | 支撑伤到功能面；柱根/孔口失败；螺纹异常；尺寸无法测量确认 |

T02/T03 的逐件限制与指定嵌件见 [试装说明](https://github.com/aning0922/Transparent-Speaker/blob/v0.1.0-alpha.1/reports/v26_manufacturability_revision_20261010/trial_only/%E8%AF%95%E8%A3%85%E8%AF%B4%E6%98%8E.txt)。93 只允许 M3×8 浅旋检查，不能用不完整夹持叠层拧紧；96 不可用裸屏施加夹紧力；97 不代表整梁承载；99 的截片朝向不代表整根梁的首层。

## 可填写的验收记录

每个试片建立一条记录；“不确定”按不通过处理。将记录与切片配置、材料批次和失败样件保留在本地/issue 附件中。

| 日期 / 操作者 | V26 文件与样件号 | 机器、喷嘴、材料/干燥 | 首层与支撑 | 孔/嵌件（规格、深度、冷却后螺纹） | 配合/拆卸顺序 | 量测与照片位置 | 结果（通过/失败）及下一步 |
| --- | --- | --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |  |  |

建议按下列判据填写：功能面无撕裂且孔口无不可清理残留；嵌件达到目标深度、无开裂/松转/明显变形，冷却后螺纹顺畅；94/95 外表面齐平且不顶死；螺钉进入沉台/螺母槽时不干涉。不要强拧螺钉来“修孔”。这些记录不替代整机强度、热、疲劳、密封、声学、光学和线束验收。

## 从试片到正式件的门槛

只有相关试片通过后，才可安排其对应正式件；之后仍需大前框、声学主体和后盖的代表性打印检查。T01–T03 全通过也不能形成制造发布：还必须以实物完成整机装配、热熔重复拆装、承载/搬动、热循环、疲劳、声学密封、光泄漏、显示/排线应力释放和完整低压线束验收。失败时停止同一正式件，保存失败件与切片，记录缺陷位置和工艺条件，再用最小代表试片验证修改。

几何重建脚本会改写工作副本中的候选文件，因而只可在一次性工作副本执行；本页不要求也不建议为制造而运行它。公开发布应以已保留的 [CAD/试片文件](https://github.com/aning0922/Transparent-Speaker/wiki/Hardware-Overview) 和上述实测记录为准。

接口试验前如尚未完成嵌件配孔校准，可先使用 [8种基线配孔试片](https://github.com/aning0922/Transparent-Speaker/wiki/Parts-Catalog#基线嵌件配孔试片)。T1–T8配孔试片与T01–T03接口试验盘用途不同。

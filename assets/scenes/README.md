# 固定场景参考图资产库（Scene Reference Assets）

请将你家的**法式复古红墙客厅装修效果图**（建议预先裁剪或准备 `9:16` 竖屏视角）按机位放入本目录，例如：

* `Scene_A_sofa.jpg` — 奶油沙发正面机位（含陶土红墙与拱门）
* `Scene_B_rug_armchair.jpg` — 黑白波点地毯 + 橄榄绿单人沙发机位
* `Scene_C_tv_doors.jpg` — 画架电视 + 黑框拱形磨砂玻璃双开门机位
* `Scene_D_wide.jpg` — 客厅全景机位（用于三猫同框固定“左-中-右”站位）

使用时，在 AI 生图工具中将对应机位的 `Scene_X.jpg` 作为**场景参考图 / 垫图**，再配合 [`PROMPT_TEMPLATES.md`](../../PROMPT_TEMPLATES.md) 中的“锁场景融合指令”即可实现 100% 固定场景、零随机飘移。

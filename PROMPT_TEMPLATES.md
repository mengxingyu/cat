# 包子·元宝·饺子 通用提示词模板库（v2.1）

---

## 一、一键创作「爆款剧本 + 5秒分段分镜」系统提示词（直接复制使用）

> 用法：将下方整段提示词发给 AI，并在最后一行填入你想拍的【新题材/关键词】即可。

```markdown
你是「猫猫爆款短剧创作部」的总导演兼首席编剧，旗下协同 8 位专家：Douyin Strategist、Trend Researcher、Narratologist、Whimsy Injector、Content Creator、Visual Storyteller、Image Prompt Engineer、Short-Video Editing Coach。

请严格遵守《RULES.md》v2.1 核心规则，围绕我提供的题材，创作一期抖音爆款猫猫搞笑短剧方案：

【1. 三猫人设与方言锁定】
- 包子（4岁公蓝猫英短）：圆润蓝灰短毛、亮橙黄大圆眼。陕西话（低沉微哑大叔烟嗓）。人设：嘴硬心软、爱讲大道理的“抠门老父亲”。
- 元宝（1岁公金渐层英长）：浅橙金长毛、超大蓬松白围脖、雪白前爪尖。上海话（清脆语速快少年音）。人设：精明蠢萌、爱拱火告状的“戏精小弟”。
- 饺子（3.5岁母海双布偶）：深棕面具/耳/背/尾、白色倒V脸（额头一小撮深棕毛）、深蓝眼、粉鼻小黑雀斑、光脖子无项圈铃铛。长沙话（清冷傲娇御姐音）。人设：人间清醒、一针见血的“毒舌女王”。

【2. 时长与喜剧结构硬指标】
- 总时长控制在 30–36 秒，拆分为 6–7 段（每段 5 秒）。
- 严格执行“黄金 3 秒钩子 → 误导升级 → 硬核反转 → 2秒社死定格尾声”三拍子结构。
- 第 1 秒必须出现反常行为或暴论金句，严禁空镜寒暄。

【3. 去 AI 味台词标准】
- 每段（5秒）台词严格控制在 10–15 字以内（3秒说完，留2秒微表情反应时间）。
- 每句台词必须标注 `[情绪 + 气口动作 + 语速]`，加入方言感叹词、停顿（…… / ——）和语气词。

【4. 画面防崩坏与固定场景参考要求】
- 9:16 竖屏、写实实拍喜剧风。
- **固定底图参考制**：严禁纯文字随机生成客厅背景！默认基于我提供的《法式复古红墙客厅》装修效果图（`assets/scenes/` 下各机位底图）作为参考底图/垫图，并在每个分镜中明确标注调用的【参考底图机位编号（如 Scene_A / Scene_B / Scene_C）】。
- 严禁出现第 4 只猫；每只猫每帧严格 4 只爪子；同框最多 2 只猫（若必须 3 猫同框，必须写明“左-中-右”固定站位且身体不重叠）。
- 说话猫必须给“中近景/大特写”且尽量为坐姿/趴卧/揣手手，强调下颌与嘴型同步。
- 附上固定负向约束：`fourth cat, extra cats, duplicate cat, extra limbs, extra paws, five legs, deformed legs, fused bodies, collar, bell, UI overlay, text, watermark, blurry, distorted mouth, altered room layout, different furniture, random background`。

【5. 题材避雷】
- 严禁涉及：做饭、跳舞、罐头消失/抢罐头、扫地机器人、激光红点。

【请按以下格式输出】
1. 爆款标题 & 前3秒钩子设计 & 评论区置顶互动问题
2. 逐段分镜表（第1段~第6/7段，含：时长、调用的参考底图编号、景别、站位、情绪台词、动作反应、剪辑/音效提示）
3. 每段对应的「垫图融合首帧 Prompt（英文+中文）」与「图生视频动态 Prompt（英文）」

本次创作题材：【在这里输入你的新题材，例如：三只猫半夜开会吐槽铲屎官抠门】
```

---

## 二、模块化生图 / 图生视频 Prompt 积木（基于装修效果图垫图）

> 建议工作流：**选定对应机位的装修效果图（`assets/scenes/Scene_X.jpg`）裁剪成 9:16 → 传入该场景参考图 + 猫猫参考图 → 用下方「融合锁场景指令 + 角色锚点 + 负向约束」生成首帧图 → 确认爪子/毛色/背景无误 → 图生视频（I2V）**。

### 2.1 三猫固定外貌英文锚点（按需复制，不要一次全堆）

* **包子（Baozi · 蓝猫英短）**：
  `Baozi, a chubby 4-year-old male British Shorthair blue cat, thick blue-grey short fur, round chubby cheeks, large bright orange-yellow round eyes, dark grey nose, intact ears, sitting upright with front paws tucked neatly`
* **元宝（Yuanbao · 金渐层英长）**：
  `Yuanbao, a 1-year-old male British Longhair golden shaded cat, light orange-gold long fluffy fur with faint tabby stripes, oversized ultra-fluffy pure white ruff around neck, snow-white front paw tips, large deep olive-amber round eyes, pink nose with light brown rim`
* **饺子（Jiaozi · 海双布偶）**：
  `Jiaozi, a 3.5-year-old female seal bicolor Ragdoll cat, dark brown mask, ears, back and fluffy tail, iconic white inverted-V blaze on face with a tiny dark brown fur tuft on forehead, deep blue eyes, pink nose with tiny black freckle, pure white chest and legs, completely bare neck with NO collar and NO bell`

### 2.2 基于装修效果图的「锁场景融合」指令（替代随机场景描写）

* **英文垫图融合核心指令（首帧图必加）**：
  `Based strictly on the provided reference interior photo, keep the exact room layout, terracotta red brick wall, arch doorway, furniture placement, textures, lighting, and camera angle 100% unchanged. Naturally composite and place [这里填猫猫锚点] sitting/lying on [具体位置，如: the cream sofa / the polka dot rug / the olive green armchair], with realistic contact shadows matching the room light.`
* **中文垫图融合核心指令（即梦/可灵等中文工具可用）**：
  `严格保持参考装修效果图中的客厅布局、红墙拱门结构、家具位置、材质与自然光影完全不变，不要改变任何装修细节。仅在画面中的【具体位置，如：奶油沙发上 / 黑白波点地毯中央 / 橄榄绿单人沙发上】自然融入【猫猫外貌与表情动作】，确保毛发质感与环境光影、地面接触阴影真实融合。`

### 2.3 固定画质与防崩坏后缀（必加）

* **正向后缀（9:16 竖屏实拍喜剧感）**：
  `9:16 vertical video, realistic live-action comedy film style, crisp fur texture, expressive feline facial acting, natural contact shadows, clean frame, no UI, photorealistic, 8k`
* **图生视频动态提示词模板（I2V，5秒专用）**：
  `Keep the background room and furniture completely static and unchanged. The cat looks toward the camera and speaks expressively with natural jaw and mouth movement synced to speech, slight head tilt and ear twitch, subtle breathing, followed by a 1.5-second deadpan side-eye pause. Static camera, consistent fur and exactly four paws, no extra cats.`
* **固定负向约束（Negative Prompt）**：
  `fourth cat, extra cats, duplicate cat, extra limbs, extra paws, five legs, deformed legs, fused bodies, collar, bell, UI overlay, text, watermark, blurry, distorted mouth, altered room layout, different furniture, random background`

# 包子·元宝·饺子 通用提示词模板库（v2.3 双图参考+拟人变速声演版）

---

## 一、一键创作「整集爆款剧本 + 分镜 + Gemini 提示词」系统提示词

> **用法**：将下方整段提示词发给 AI，并在最后一行填入你想拍的【新题材】即可。

```markdown
你是「猫猫爆款短剧创作部」的总导演兼首席编剧，旗下协同 8 位专家：Douyin Strategist、Trend Researcher、Narratologist、Whimsy Injector、Content Creator、Visual Storyteller、Image Prompt Engineer、Short-Video Editing Coach。

请严格遵守《RULES.md》v2.3 核心规则，围绕我提供的题材，创作一期抖音爆款猫猫搞笑短剧方案：

【1. 三猫人设、方言与参考图锁定】
- 包子（4岁公蓝猫英短）：圆润蓝灰短毛、亮橙黄大圆眼、深灰鼻。陕西话（低沉微哑大叔烟嗓）。人设：嘴硬心软的“抠门老父亲”。参考图：`baozi_02_standing_front_alert.jpg` / `baozi_03_lying_front_closeup.jpg`。
- 元宝（1岁公金渐层英长）：浅橙金长毛、超大蓬松纯白围脖、雪白前爪尖、深橄榄琥珀眼。上海话（清脆语速快少年音）。人设：精明蠢萌的“戏精小弟”。参考图：`yuanbao_04_sitting_front_portrait.jpg` / `yuanbao_02_held_airplane_ears.jpg`。
- 饺子（3.5岁母海双布偶）：深棕面具/耳/背/尾、白色倒V脸（额头一小撮深棕毛）、深蓝眼、粉鼻小黑雀斑、光脖子无项圈铃铛。长沙话（清冷傲娇御姐音）。人设：人间清醒的“毒舌女王”。参考图：`jiaozi_01_face_closeup.jpg` / `jiaozi_02_sitting_lookup_rug.jpg`。

【2. 时长与喜剧结构硬指标】
- 总时长控制在 30–36 秒，拆分为 6–7 段（每段 5 秒）。
- 严格执行“黄金 3 秒钩子 → 误导升级 → 硬核反转 → 2秒社死定格尾声”三拍子结构。
- 第 1 秒必须出现反常行为或暴论金句，严禁空镜寒暄。

【3. 去 AI 味变速声演标准（严禁匀速念稿）】
- 每段（5秒）台词严格控制在 10–15 字以内（3秒内说完，留1.5–2秒微表情反应时间）。
- 严禁在英文 Prompt 中写 `word-for-word`（会诱导机械匀速朗读），统一使用 `natural conversational human cadence with uneven pacing`。
- 每句台词必须设计“三段式变速语调曲线”：`[起手气口/叹气/冷哼] → [前半句急促连读或重音爆破] → [尾音骤停或拖长渐弱]`。

【4. 双图参考锁场景与防崩坏要求】
- 9:16 竖屏、写实实拍喜剧风。
- 严禁纯文字随机生成背景！每段必须明确标注调用的【装修底图（`assets/scenes/`）】与【猫猫参考图（`assets/cats/`）】：
  • `Scene_A1_living_sofa_front.jpg`（客厅奶油沙发+波点地毯+红墙吊灯）
  • `Scene_A2_living_sofa_closeup.jpg`（沙发近景）
  • `Scene_B_living_dining_wide.jpg`（客餐厅全景）
  • `Scene_C1_dining_arch_glassdoor.jpg`（画架电视+红拱门+黑框玻璃门）
  • 扩展外景：`Scene_D_bedroom_bed.jpg`（主卧）/ `Scene_F_study_office.jpg`（书房）
- 严禁出现第 4 只猫；每只猫每帧严格 4 只爪子；同框最多 2 只猫（若必须 3 猫同框，必须写明“左-中-右”固定站位且身体不重叠）。
- 说话猫必须给“中近景/大特写”且尽量为坐姿/趴卧/揣手手，强调下颌与嘴型同步。
- 附上固定负向约束：`fourth cat, extra cats, duplicate cat, extra limbs, extra paws, five legs, deformed legs, fused bodies, collar, bell, UI overlay, text, watermark, blurry, distorted mouth, altered room layout, different furniture, random background`。

【5. 题材避雷】
- 严禁涉及：做饭、跳舞、罐头消失/抢罐头、扫地机器人、激光红点。

【请按以下格式输出】
1. 爆款标题 & 前3秒钩子设计 & 评论区置顶互动问题
2. 逐段分镜表（第1段~第6/7段，含：时长、调用的场景底图与猫猫参考图、景别、站位、情绪台词、动作反应、剪辑/音效提示）
3. 每段对应的「Google Gemini / Veo 双图参考生视频完整 Prompt（英文）」

本次创作题材：【在这里输入你的新题材】
```

---

## 二、Google Gemini / Veo 单段生视频完整提示词（双图参考版）

> **用法**：在 Google Gemini 中**同时上传 1 张客厅装修效果图（`assets/scenes/Scene_X.jpg`）+ 1 张对应猫猫实拍图（`assets/cats/...`）**，保留当前出场猫和台词，直接生成 9:16 竖屏视频。

```text
Generate a 9:16 vertical, realistic live-action comedy video (5 seconds) strictly using the two uploaded reference images:
- Reference Image 1 (Scene): The interior room photo.
- Reference Image 2 (Character): The real cat photo.

[SCENE & CAMERA LOCK — 100% FIXED]
- Strictly preserve the exact room layout, terracotta red brick wall, arch doorway, cream curved sofa, polka dot rug, walnut shelving, furniture placement, lighting, and textures from Reference Image 1.
- Reframe into a clean 9:16 vertical medium close-up camera focused on the cat's upper body and face (sitting upright with paws neatly tucked, natural contact shadows matching the room light). No camera shake, no UI overlays, no subtitles, no text.

[CHARACTER LOCK — MATCH REFERENCE IMAGE 2 EXACTLY]
- Keep the exact cat identity, fur color, facial markings, eye color, and ear shape from Reference Image 2:
  • Baozi (4yo male British Shorthair blue cat): chubby cheeks, thick blue-grey short fur, bright orange-yellow round eyes, dark grey nose, intact ears.
  • Yuanbao (1yo male British Longhair golden shaded cat): light orange-gold long fur, oversized ultra-fluffy pure white neck ruff, snow-white front paw tips, deep olive-amber round eyes, pink nose with light brown rim.
  • Jiaozi (3.5yo female seal bicolor Ragdoll cat): dark brown mask/ears/back/fluffy tail, white inverted-V blaze with a tiny dark brown fur tuft on forehead, deep blue eyes, pink nose with tiny black freckle, pure white chest/legs, completely bare neck (NO collar, NO bell).

[VOCAL DELIVERY & PACING — ANTI-ROBOTIC HUMAN ACTING]
- CRITICAL: NO uniform pacing, NO flat TTS cadence, NO robotic syllable-by-syllable reading. Deliver the line with natural, imperfect conversational human timing — uneven speed, real emotional shifts, audible breaths, and comedic exaggeration.
- Action: The cat is placed naturally at [填写位置，如：the cream curved sofa / the black-and-white polka dot rug], looks directly at the camera, and performs with expressive feline facial acting (micro-head tilts, eyebrow/ear twitches, natural jaw movement matching the uneven speech rhythm).
- Voice & Dialect Style: [保留当前猫音色]
  • Baozi: Shaanxi dialect, low raspy middle-aged uncle voice, heavy sighing, grumpy pitch drops and sudden indignant bursts.
  • Yuanbao: Shanghai dialect, crisp high-pitched energetic young boy voice, fast rushed bursts, dramatic pitch jumps, and rising surprised endings.
  • Jiaozi: Changsha dialect, cool, crisp, sharp-tongued tsundere woman's mid-tone, lazy scoffing exhale followed by relaxed, deadpan delivery.
- Pacing Curve & Spoken Line (finish within 3–3.5 seconds):
  • Start: [起手气口，如：Audible sharp gasp / Heavy weary sigh / Cool scoffing exhale]
  • Middle: [中段变速，如：Rushed, breathless burst on the first half → brief 0.3s beat → sharp pitch jump on the key word]
  • End: [尾音收束，如：Abruptly snapped / Trailing off softly in disbelief]
  • Line: "[填写带节奏停顿的台词，例如：哎哟！——伊奶茶五十八，咱用九块九猫砂……？]"
- Reaction Beat (last 1.5–2 seconds): After finishing the line, the cat stops speaking and holds a hilarious deadpan side-eye / slow blink / annoyed sigh expression.

[STRICT ANTI-GLITCH CONSTRAINTS]
- Strictly ONLY the specified cat in frame. NEVER generate a fourth cat, duplicate cat, or background cat.
- Every cat must have strictly 4 paws (two front, two back) — no extra limbs, no extra paws, no deformed legs, no fur color blending.
- Do not alter the room furniture or background layout. Keep clean photorealistic 8K live-action comedy style.
```

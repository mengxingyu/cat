# 猫猫爆款短剧创作部（Baozi · Yuanbao · Jiaozi）

本项目专为打造**抖音爆款猫猫宠物短剧 / 搞笑 AI 小剧场**（主角：包子、元宝、饺子）而建，集成了精选的 [`msitarzewski/agency-agents`](https://github.com/msitarzewski/agency-agents) 专家团队与 v2.1 标准化制作规则。

## 📁 项目结构

* [`RULES.md`](./RULES.md) — **核心制作规则 v2.1**：锁定三猫外貌与喜剧人设、画面防崩坏铁律、去 AI 味方言台词标准、30–36 秒三拍子爆款结构及题材避雷清单。
* [`PROMPT_TEMPLATES.md`](./PROMPT_TEMPLATES.md) — **通用提示词模板库**：包含一键生成脚本/分镜的“总控系统提示词”，以及三猫外貌锚点、基于装修效果图的锁场景融合指令与防崩坏负向约束积木。
* [`assets/scenes/`](./assets/scenes/README.md) — **固定场景参考图资产库**：存放按机位编号的法式复古红墙客厅装修效果图，彻底杜绝背景随机飘移。
* [`assets/cats/`](./assets/cats/README.md) — **三猫角色定妆参考图库**：按 `baozi/`、`yuanbao/`、`jiaozi/` 分类存放实拍高清参考图，锁定三猫外貌与神态特征。
* [`agents/`](./agents/) — 从 `agency-agents` 精选并落地的 **8 位专业 Agent**：
  * **选题与流量组**：
    * [`marketing-douyin-strategist.md`](./agents/marketing-douyin-strategist.md) — 抖音爆款操盘手
    * [`product-trend-researcher.md`](./agents/product-trend-researcher.md) — 热梗趋势侦察员
  * **剧本与脑洞组**：
    * [`academic-narratologist.md`](./agents/academic-narratologist.md) — 短剧三拍子结构编剧
    * [`design-whimsy-injector.md`](./agents/design-whimsy-injector.md) — 搞笑脑洞与反差萌注入师
    * [`marketing-content-creator.md`](./agents/marketing-content-creator.md) — 台词/旁白/评论区钩子文案手
  * **AI 视觉与分镜组**：
    * [`design-visual-storyteller.md`](./agents/design-visual-storyteller.md) — 分镜导演
    * [`design-image-prompt-engineer.md`](./agents/design-image-prompt-engineer.md) — AI 生图/图生视频提示词工程师
  * **后期与成片组**：
    * [`marketing-short-video-editing-coach.md`](./agents/marketing-short-video-editing-coach.md) — 剪映/节奏/声画分离后期导演

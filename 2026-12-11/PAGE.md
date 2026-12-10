---
type: briefing
status: final
---

# Next Token 播客选题 · 12/11

第 014 期录制资料。覆盖北京时间 **2026-12-04（#013 录完之后）至 2026-12-10**。上一版只挑了六条，这一版把当周真正的产品/模型发布补全了：主线加硬发布，其余进短讯，别再漏掉。

#013 已经聊过、这里不当新主线：平台向 Agent / 抖音 CLI、PICO、Instinct、后量子联合声明与迁移、Seed Audio 1.5 首发、Cursor 改名 Grok Build。Seed Audio 只在 Live2D 链路里当配料。周刊第 200 期精选那三条也不重开。

**今天是常规第 014 期，不是年终专场。**

![Google：Nano Banana 3](img/nb3-hero.png)
![歸藏：Midjourney V9 测试](img/guizang-mj-1.jpg)
![歸藏：Live2D 对话动画静帧](img/live2d-thumb.jpg)

## 本期主线

- **Nano Banana 3**：可控编辑 + 可提示的视觉感知（分割 / 深度 / 法线）
- **Midjourney V9**：美学赛道还在自己跑；对照智能模型出图偏丑
- **Live2D 管线**：Neon + NB3 + Seed Audio（续作，不是 Seed 再发）
- **HappyWan**：45 秒直出，即梦已挂
- **MFlashKV**：KV Cache 上 SSD
- **Muse Ember 1.1**：Meta 最小模型大更新；顺带 Charm / 香港上线
- **Workspace Gemini agent + Minis**：办公里的多步骤 agent
- **Vidu S3 开源**：实时 Avatar + 实时视频编辑
- **Vercel 生产 AI 年终报告**：开源吃量、闭源抢新团队

## Nano Banana 3：可编辑，还带「看懂图」

![演示静帧](img/nb3-demo-thumb.jpg)

- 【官方】2026-12-08/09，[DeepMind 博文](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/)与 [Cloud 企业说明](https://cloud.google.com/blog/products/ai-machine-learning/announcing-nano-banana-3)：隔离编辑、拆图层、hex/字体、透明底、API/Flow 可出带可编辑文字的 SVG；原生 1K/2K，升到 4K/8K；SynthID + C2PA。企业 API 价与 2.1 同档，**约 $0.034 / 张（1K）**（定价页 1K 标准约 $0.0336）。
- 【官方】Google 把 Vision Banana 的能力直接塞进 NB3：[可提示视觉感知](https://aistudio.google.com/learn/visual-perception-with-nano-banana-3)——自然语言做 2D 分割、深度、表面法线。这是后面单图转 2.5D / 点云 / Live2D 拆件的底座。
- 【本人】[歸藏解读](https://x.com/op7418/status/2130349507137482899)：可控性才是兴奋点；入口覆盖 Gemini App、Flow、Antigravity、NotebookLM。
- 【能聊】「改得动」开始抢设计工具的位置；写实美学有人觉得退步（社区对照 GPT Image），正好和下条 Midjourney 对照。

## Midjourney V9：美学这条线没法被智能模型取代

![V9 测试图](img/guizang-mj-2.jpg)

- 【官方】[文档](https://docs.midjourney.com/hc/en-us/articles/32199405667853-Version)：**2026-12-09** 成默认；提示词更长、跟指令更紧；**Thinking**、**4K Upscaler**；编辑仍走 V8.2 Edit Model；Turbo 与 V9 不兼容。
- 【本人】[测试帖](https://x.com/op7418/status/2130863372761764304) + [判断](https://x.com/op7418/status/2130867372802343373)：细节和美学更好；智能模型功能越多美学越差——「再这么搞 Midjourney 不更新也能活」。
- 【能聊】生成很美、改一刀退回 V8.2 编辑模型，会不会裂体验？

## Live2D / 三维场景：Neon 当编排，NB3 当图层

![Live2D 静帧](img/live2d-thumb.jpg)

- 【本人】[Neon + NB3 + Seed Audio 对话动画](https://x.com/op7418/status/2130870306009227733)；[法线/深度让 2D 吃 3D 光](https://x.com/op7418/status/2130870903705870573)；另有 [Opus 5.5 + Neon + three.js 像素仙侠](https://x.com/op7418/status/2130293078938534047)。
- 【外部】日文社区拆件、自动绑骨、Idle Loop、Cubism OSS——趋势清楚，别说成工业标准已落地。
- 【能聊】和上周广播漫剧是同一条线的下一站：音频驱动表演，图像负责拆件。

## HappyWan：45 秒一条，即梦里已经能点到

![即梦截图](img/happywan-jimeng.jpg)

- 【外部】阿里 HappyWan：单次约 **45 秒**、大量 omni-modal 参考（常见说法约 50 图 / 70 对象）、帧级编辑。合作评测强调冷兵器物理和多人稳定；API「约 ¥0.3 / 秒起」是二手转述，以阿里云 / 千问 / 即梦当日页为准。
- 【本人】[即梦已挂 HappyWan](https://x.com/op7418/status/2129976238332875052)。
- 【能聊】长时长改不改分镜习惯；没有角色/背景参考会不会掉质量（社区经验帖）。

## MiniMax MFlashKV：最贵那截显存挪到 SSD

![MFlashKV](img/mflashkv.jpg)

- 【官方】[GitHub MIT](https://github.com/MiniMax-AI/MFlashKV)；官方成本口径 HBM **$220/GB**、SSD **$1.25/GB** ≈ **99.4%/GB**；768 会话回放中位 TPOT 约 14.2 ms 对齐 all-HBM。仓库主要是 I/O 引擎，完整效果要模型共训（2-layer lookahead）。
- 【本人】[解读](https://x.com/op7418/status/2129974520618561947)口语「约 160 倍」≈ 单价比；MSA2 提前两层预取让算和读并行。
- 【能聊】不是显存免费，是长 agent 会话留住 KV 的基础设施。

## Muse Ember 1.1：最小模型这条线突然变硬

- 【官方】Meta [Ember 1.1](https://research.meta.ai/blog/muse-ember-1-1)（12-08/09）：最小高效模型更新；官方称每任务成本约一半；**12-15 前免费**，之后约 **$0.07 / $0.35** 每百万 token（输/出），比 1.0 低约 30%。适合当子 agent，大模型规划。
- 【官方 / 本人】Muse Charm（专为 Muse 的手表形态硬件，约 $299）与 [Muse 香港上线](https://x.com/op7418/status/2130898061912371434)——个人 agent 硬件 + 地区扩容，可以和 Ember 放一条线聊。
- 【能聊】「小模型当工人、大模型当经理」是不是在 Muse 产品里被写死了。

## Workspace Gemini agent + Minis：办公里的多步骤 agent

- 【官方】Google Workspace 推 Gemini agent：跨 Gmail / Docs / Chat / Calendar 做多步骤任务，敏感操作人审；**Minis** 是面向职能或项目的专用 agent（团队预览先上）。[The Verge 报道](https://www.theverge.com/tech/1052532/google-gemini-ai-agent-work-minis)可作旁证。
- 【能聊】和「平台向 Agent 开放」是亲戚，但这次是 Google 自己的办公壳，不是抖音 CLI 那条线——别和上周混谈。

## Vidu S3 开源：实时数字人 + 实时改视频

- 【官方】[HF GensPI/Vidu-S3](https://huggingface.co/GensPI/Vidu-S3) / [GitHub](https://github.com/shengshu-ai/Vidu-S3)：Avatar（口型同步、会话中插参考图）+ Editing（文/图改装道具环境、尽量保留原动态）；可离线，宣称多卡消费级 GPU 上实时 1080p。技术报告 arXiv:2612.05429。
- 【能聊】开源实时数字人这条，和闭源视频大模型（HappyWan）是两条产品路径。

## Vercel：生产环境里的 AI 已经不是一条赛道

![Vercel 报告](img/vercel-ai.png)

- 【官方】[《State of Production AI in 2026》](https://vercel.com/blog/the-state-of-production-ai-in-2026)：开源权重 token 约 **62%**；Anthropic spend 仍第一但领先收窄；Z.ai+Moonshot spend 约 **25%**；中文开源 spend 约 **96 美分/美元** 落在美国托管；11 月 agent 约占 spend 九成。
- 【能聊】Gateway 样本 ≠ 全球市场，但对得上创作者「便宜开源 + 偶尔上 Opus」的体感。

## 短讯：这周别漏的发布与更新

按「能上场一句话」写；细节不够深的不升主线。

### 模型 / 开源

- **Cohere Transcribe 2.0**：约 2B ASR + 0.45B Nano，14 语（含中文），Apache-2.0；[HF](https://huggingface.co/CohereLabs/cohere-transcribe-2.0)。日报称开源语音识别前列——排名归日报侧。
- **Muse / Meta 之外：Majorana 1**：Inkling-2-Mini 压到约 1.716 bit/权重，文参数约 5.59 GB，官方卡写 overall mean 保留约 97.6%。
- **Feynman-0 Flash**：在 GLM-5.3-Flash 上做物理科研 agentic RL；权重需申请，[博客](https://www.benchflow.ai/feynman/blog) / arXiv:2612.07814。
- **小米 MiMiMo / HySparse2**：循环语言模型扩到约 700B 量级研究预告，arXiv:2612.13385；自称 MiMo-V3 开源前基础工作。
- **DeepMind Formal Papers**：Lean 4 形式化集合，README 写明 AI 自动生成、预期有错。[GitHub](https://github.com/google-deepmind/formal-papers)
- **NeDO**：大连理工 × NVIDIA 可变形体神经网络求解器，约 110K 参数、约 98 分钟训完。[项目页](https://zhoujingyu.com/nedo/)
- **FLUX 3.1 Video**（12-10）：BFL 参考生视频，官方自称高质+快；详情可上场前再扫一眼。[BFL 宣布帖](https://x.com/bfl_ai)（12-10 收藏）。
- **Juice-1**：自称 design taste model；社区有和 Gestalt 的对比帖——当新模型预告，别当已普及。

### 产品 / Agent 壳

- **Hermes Agent 1.0.0**：Nous 正式出 beta；桌面+Web 重做，自称 API 花费约降 15%。[hermesagent.com](https://hermesagent.com/)
- **ChatGPT dots 可有独立邮箱**：Pro/Business 先上，Enterprise 预览。
- **Claude 新移动 App** 全球多数用户上线；另有网络安全防护扩围——使用政策禁止用 Claude 开发破解常用密码学的新方法，[changelog](https://claude.com/changelog/cyber-safeguards-cryptanalysis)（别和后量子主线混谈，这是产品护栏更新）。
- **Notion Custom Blocks beta**：用 Agent / 编程 agent 做自定义区块和视图。
- **Squint**：给 agent 看的设计画廊。[squint.to](https://squint.to)
- **Flowith AgentBox**：画布上调 Claude Code / Codex / Gemini 出运动图形视频。
- **OpenUI（pontusab）**：React+Zod 组件 + 小 DSL 做生成式 UI，自称输出 token 约为 A2UI/JSON-render 一半。
- **Codex Capture 插件**：录应用画面给 PR 带 walkthrough。
- **ElevenAI 桌面端**（12-10）：开会记录 + 任意处听写；一行带过。
- **Antigravity 支持香港 / 澳门**；配额可视化、远程 agent 浏览器/定时/swarm 等周末更新——壳在追。
- **皮查伊自述 Neon**：上线约两周 API 累计 token 超 100 万亿节点比以往快约 50%；Antigravity DAU +60%+；Ultra 付费翻倍还多——公司自述，无单独博客复核。

### 歸藏自己的用法（不是新品，但能聊）

- Codepilot「像实拍」虚焦循环界面演示 + 完整提示词（方法来自 Rex 设计师 almonk）。
- 像素风 three.js 仙侠场景。
- Muse 香港上线转发。

### 明确不展开 / 传言

- 后量子联合声明、格论文、Cloudflare 提前到 2027——#013 / 周刊精选已聊透。
- Seed Audio 1.5 首发评测、抖音 CLI 砍权——上周主线；砍权最多一句「录次日收回大部分权限」带过。
- Opus Next / Sonnet Next / GPT-6.x Astra 等隐蔽测试与榜单截图——**未证实**。
- Ideogram「明天更开放」悬念帖——无产品细节。
- 匿名 Lean 奇点解消包裹——有待独立复核。
- Dario 政策长文、加州法案评论——观点文，不当动态主线。

## 缺口与备忘

- **Notion 日报**：已读 12-05、12-06、12-07、12-08、12-09；**12-10 日报页尚未建出**（12-09 页注明 Midjourney V9 / FLUX Video / ElevenAI 留给下期，本页已从 X 与收藏补入）。12-04 日报有，但录制后下午条目以周刊动态 + 收藏补收为准。
- **X 收藏**：上一轮约 299 条后停；日报侧各日另有独立翻页（12-09 日记载翻 5 页约 499 条到停）。**歸藏本人时间线**已拉 12-04～12-10（含分页）。仍可能漏掉更早收藏夹深处。
- **周刊 #200 草稿**动态约 45 条：窗口是 11-30～12-06，和本期 12-04 后～12-10 只部分重叠；重叠且非 #013 主线的已吸入短讯或主线。
- **Ben's Bites**：12-08「I dunno why I make some things」只当索引（Transcribe、Charm、Satya 文等已落到对应条）；12-09 无新刊。
- HappyWan 精确价目、FLUX Video 完整规格：上场前再核官方页。

## 本周可上手

- Nano Banana 3（含视觉感知玩法）
- Midjourney V9（Thinking；注意无 Turbo）
- 即梦 HappyWan（若账号刷出）
- Muse Ember 1.1（免费窗口到 12-15）
- Vidu S3 权重 / 本地实时
- [MFlashKV](https://github.com/MiniMax-AI/MFlashKV)（读 README，别假装集群已跑通）
- Hermes 1.0、Squint、Notion Custom Blocks（若有内测）
- [Vercel 年终报告](https://vercel.com/blog/the-state-of-production-ai-in-2026)

不要把未实测的说成已经用过。

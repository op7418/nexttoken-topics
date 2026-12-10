---
type: briefing
status: final
---

# Next Token 播客选题 · 12/11

第 014 期录制资料。覆盖北京时间 **2026-12-04（#013 录完之后）至 2026-12-10**。这周的发布确实多：九条主线之外，短讯又补了一轮，从 Theta、FLUNG、Haru 这类模型，到 MAGI-2 API 开放、Claude Explore、Gemini Decisions API、Google AI Ultra 开放第三方 harness，再到 Altera、LivLiv、nanolize 这些工具和开源项目，尽量让这周的发布在页上都有位置。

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

一条一两句：是什么、关键规格、能聊的点。细节不够深的不升主线。

### 模型 / 开源

- **WeightSpaceLabs Theta**（12-08）：自称「第一个神经网络的基础模型」，能读写神经网络的权重；训在 5 万个 Hugging Face 模型上，把任意网络映到同一个潜空间里做嵌入、精炼和优化；规格 200M / 1B / 3B。[站点](http://weightspacelabs.ai/theta) 能聊：模型开始把别的模型当数据。
- **BFL FLUNG**（12-05）：FLUX + Language = FLUNG，BFL 第一次做语言模型。从零训练的 8B 语言 flow 模型，约 1T 开源 token；64 step 时每次前向出 2 个 token，加 early stopping 最多 6.5；前向次数最多比教师模型少 13 倍；数学、代码、指令跟随能对上同尺寸的开源离散扩散模型。[研究页](https://bfl.ai/research/flung) 能聊：图像公司押注非自回归的语言生成。
- **higurashi Haru-122B-A10B-Preview**：基于 Qwen3.5-122B-A10B 继续预训练的全双工语音模型，每 133 毫秒吃一帧用户音频、同时产出一帧自己的音频和文本，9 种语言，能笑、能附和、能重叠说话；Apache 2.0，有 NVFP4 和 GGUF。官方说是预览版，稳定性还会波动。
- **Salesforce SOV-Omni-1-Mini**（12-06）：开源权重的语音原生模型，Whisper large-v3-turbo 音频编码器接 Gemma 4 31B，总参数 31.4B；用户语音直接当音频嵌入进去，中间不再先转成文字稿，输出文本或工具调用；目前英语，Apache 2.0。[HF](https://huggingface.co/sovereign-intelligence/SOV-Omni-1-Mini)
- **Atlantic-CC**（12-05）：约 17.1 万亿 token 的开源预训练数据集，从 Common Crawl 里用模型来抽取和筛选，而不是靠廉价规则。[GitHub](https://github.com/marin-community/atlantic-cc)｜[HF](https://huggingface.co/datasets/commoncrawl/atlantic-cc-v1.0) 能聊：数据清洗也开始砸算力。
- **Cohere Transcribe 2.0**：约 2B ASR + 0.45B Nano，14 语（含中文），Apache-2.0；[HF](https://huggingface.co/CohereLabs/cohere-transcribe-2.0)。
- **Majorana 1**：Inkling-2-Mini 压到约 1.716 bit/权重，文参数约 5.59 GB，官方卡写 overall mean 保留约 97.6%。
- **Feynman-0 Flash**：在 GLM-5.3-Flash 上做物理科研 agentic RL；权重需申请，[博客](https://www.benchflow.ai/feynman/blog) / arXiv:2612.07814。
- **小米 MiMiMo / HySparse2**：循环语言模型扩到约 700B 量级的研究，只共享路由专家，arXiv:2612.13385；自称 MiMo-V3 开源前的基础工作。
- **DeepMind Formal Papers**：Lean 4 形式化集合，README 写明 AI 自动生成、预期有错。[GitHub](https://github.com/google-deepmind/formal-papers)
- **NeDO**：大连理工 × NVIDIA 的可变形体神经网络求解器，约 110K 参数、约 98 分钟训完，官方称比 VBD 快 100 倍。[项目页](https://zhoujingyu.com/nedo/)
- **Juice-1**：自称 design taste model，27B；社区有和 Gestalt 的对比帖。

### 视频 / 图像 / 角色

- **FLUX 3.1 Video**（12-10）：BFL 的参考生视频，主打保留角色和产品细节；官方称 Quality 和 Fast 两档在 DesignArena 的多图生视频、多模态生视频榜上分列第一、第二，权重可以授权定制，未来两周五折。[BFL 宣布帖](https://x.com/bfl_ai/status/2130707248989307321)
- **MAGI-2 API 开放**（12-10）：MAGI-2 对开发者、创意平台和企业开放 API，**US$0.08 / 秒**；原生 1080p 带音频，单次最长 30 秒，最多 20 个参考（图、视频可混）。[@magiai_hq](https://x.com/magiai_hq/status/2130693963141247139) 首发在 #012 已经聊过，这里只聊 API 开放这个增量：视频模型开始按秒卖给开发者。
- **Altera**（12-09）：把录制好的视频变成可编辑的数字环境，可以改场景、改事件、改故事结局；目前 private beta，之后会上 ORB Studio。[@berktugmutlu](https://x.com/berktugmutlu/status/2130331582435307988) 能聊：视频从「生成一段」走向「一个能改的世界」。
- **Gemini Notebook comics**（12-09）：用 Nano Banana 3 把笔记和想法变成可修改的多格漫画，风格、语言、格式、长度都能自定义；当天先给 Pro 和 Ultra。[@Gemini_Notebook](https://x.com/Gemini_Notebook/status/2130352308068524537)
- **LivLiv-R3-NB**（12-09）：2D 角色自动绑骨模型，绑骨引擎配 Nano Banana 3，一张平面角色图约 60 秒变成 60fps 能动的模型；不用手动切层，头发和衣服底下被遮住的部分自动补全，耳朵会弹、配饰会晃、有呼吸。[LivLiv](https://x.com/yeko_L/status/2130586521883615312) 和 Live2D 那条主线放一起聊。

### 产品 / Agent 壳

- **Claude Explore**（12-10）：Claude 里的新页面，找别人分享的 artifacts，再做成自己的版本；Team 和 Enterprise 有公司自己的 Explore，其他人也有公开页；web 和 desktop beta。[@claudeai](https://x.com/claudeai/status/2130738235211129256) 能聊：artifacts 开始变成可以逛、可以 remix 的内容库。
- **Gemini Decisions API**（12-08）：给模型一个文件（视频、通话、照片、PDF）和一组固定答案的是非题，它一次全答完，不写文字、输出 token 为 0；AI Studio 可免费试。一个用例：160 个片段各做 9 项检查、共 1,440 次判断，总共 1.5 美分。能聊：「生成」之外，「检查」本身就是一大块工作。
- **Google AI Ultra 开放第三方 harness**（12-10）：Ultra 订阅可以在 Hermes、Amp、Omp、Pi、fx、Open Code、Open Claw 里用，可用模型有 Gemini 4 Neon、Carbon、Hydrogen、3.5 Flash-Lite；30 天试点，第三方 harness 单独给一小份额度，Logan Kilpatrick 说最划算的还是 Antigravity。[@OfficialLoganK](https://x.com/OfficialLoganK/status/2130793015321215148) 能聊：订阅开始跟着人走，而不是锁在自家壳里。
- **Aside 2.0**（12-05）：定位是给人和 Agent 共用的浏览器，能在已登录的网站和本机应用里做事；凭证填进网站、不暴露给 Agent，另有给 Agent 用的密码库 Aside Vault；macOS 15 和 Windows。官网自评 computer-use 基准高于 Astra、Opus 5.5。[aside.com](https://aside.com)
- **HKUDS Game-Anything**（12-06 建仓）：开源，一句话描述想学的东西，AI 生成一个规则严谨的网页游戏来学；例子有算法、乐理、法庭证据；MIT，12-10 约 4.7k star。[GitHub](https://github.com/HKUDS/Game-Anything)
- **nanolize**（12-07）：开源工具，把整个仓库从头重写成 nano 版，自称 token 约减半，选定保留的行为全部保留，交付前逐项对照原仓库检查；已处理 React、llama.cpp、detectron2；一行调用，交给 Claude Code、Codex、Antigravity 去重写；Apache 2.0。能聊：agent 写代码越来越快，仓库膨胀的 token 成本谁来付。
- **Devin Xbox 开发插件 + /cloud-setup**（12-05）：Xbox 插件帮你装工具链、编译、在带 T4 的 Windows 云机器上试玩；/cloud-setup 把本地 Claude Code、Codex、Gemini CLI、Antigravity 等的技能、插件、环境变量和记忆导入 Devin Cloud，保存成快照。
- **Hermes Agent 1.0.0**：Nous 正式出 beta；桌面+Web 重做，自称 API 花费约降 15%。[hermesagent.com](https://hermesagent.com/)
- **ChatGPT dots 可有独立邮箱**：给它发任务、转发消息或抄送，它用自己的邮箱回复；Pro/Business 先上，Enterprise 预览。
- **Claude 新移动 App** 全球多数用户上线；另有网络安全防护扩围，使用政策禁止用 Claude 开发破解常用密码学的新方法。[changelog](https://claude.com/changelog/cyber-safeguards-cryptanalysis)
- **Notion Custom Blocks beta**：用 Notion Agent 或编程 agent 做自定义区块、数据库视图或全屏页面。
- **Squint**：给 agent 看的设计画廊。[squint.to](https://squint.to)
- **Flowith AgentBox**：画布上调 Claude Code / Codex / Gemini 出运动图形视频。
- **OpenUI（pontusab）**：React+Zod 组件 + 小 DSL 做生成式 UI，自称输出 token 约为 A2UI/JSON-render 一半。
- **Codex Capture 插件**：录应用画面给 PR 带 walkthrough。
- **ElevenAI 桌面端**（12-10）：开会记录 + 任意处听写，90+ 语言，early access。
- **Grok for Builders**（12-05）：xAI 给开发者和开源维护者的计划，提供 token、早鸟资格和直连 Grok 团队的通道。[grok.com/builders](https://grok.com/builders)
- **Grok Bot 小更新**（12-05）：iOS 版可连 Apple Health；可以用你自己的手机号打电话。
- **Antigravity 支持香港 / 澳门**；远程 agent 补上浏览器使用、定时任务和 /swarm；配额可视化；周活到 500 万并重置配额。
- **皮查伊自述 Neon**：上线约两周 API 累计 token 超 100 万亿，比以往模型快约 50%；Antigravity DAU +60%+；Ultra 付费翻倍还多。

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

- **AI 早报日报**：12-04 到 12-09 六天的资讯标题都过了一遍（含各页尾的补收）。覆盖 12-10 的日报还没有出，12-10 当天的发布（MJ V9、FLUX 3.1 Video、ElevenAI、MAGI-2 API、Claude Explore、Ultra 第三方 harness）从收藏和 leftover 补入。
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

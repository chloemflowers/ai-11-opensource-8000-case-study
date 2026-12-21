---
layout: default
title: "我把全网 AI 提示词做成了 11 个开源库，8000+ 案例每天自动更新"
description: "大家好，我是 Maynor。"
---

# 我把全网 AI 提示词做成了 11 个开源库，8000+ 案例每天自动更新

大家好，我是 Maynor。

不知道你有没有同感：**现在用 AI，最卡人的往往不是模型，而是提示词。**

每次新模型一发布，官方 Demo 惊艳全网。可真轮到自己上手：

- 憋了半小时提示词，跑出来的画面跟卖家秀差了十万八千里；
- 去搜别人的优质案例，点进去不是“关注回复 666 进群”，就是付费小圈子；
- 好不容易在社交平台或论坛翻到一条神仙案例，没收藏转头就丢，再找已是 404；
- 换个模型（比如从 Seedance 换到 Nano Banana），又得从头去全网捞一遍。

既然全网找不到一个足够干净、图文并茂、每天自动更新的提示词库，那我干脆自己写了一套自动化工作流：

**把散落在全网的公开案例收拢、去重、核验署名，做成了 11 个开源仓库，外加一个一键筛选试用的在线平台。**

**一句话总结**：

> 覆盖 11 个主流模型、收录 8000+ 真实案例、GitHub Actions 每天自动抓取同步、全流程 MIT 开源。  
> **不用付费买课，打开就能看案例、看效果图、一键展开复制提示词。**

---

> 📷 **写在前面（真实性承诺）**：本文所有配图均为 **2026-12-21 真实操作截图**——全部由我亲自打开 GitHub 仓库、代码文件、Actions 运行记录及 Nor Canvas 提示词库实拍，无任何 PS 篡改，实打实可复现。

---

## 一、做这个项目的初心：为什么不能所见即所得？

市面上现有的提示词清单，痛点其实非常明显：

1. **“开盲盒”式列表**：只扔一长串纯文本提示词，没有成片效果图。你根本不知道这段话跑出来是神作还是翻车，白白浪费额度和算力。
2. **人工维护必烂尾**：很多开源清单刚创建时很热闹，作者热情一过，三个月不更新，新版本模型的特性完全覆盖不到。
3. **搬运不署名、源头难追溯**：抄来抄去，参数残缺不全，原作者的心血得不到尊重。

为了解决这三件事，我给这 11 个仓库立了规矩：

- **必须图文并茂**：每一个案例，效果图在前，提示词在后；
- **必须自动化**：接入 GitHub Actions，每天由脚本定时巡检上游、增量抓取、指纹去重，彻底告别人肉维护；
- **必须保留署名与出处**：每一条都保留原作者和原帖来源，尊重原创社区。

![GitHub 搜索 xianyu110 的 awesome 系列仓库，11 个提示词库就在其中](https://upload.maynor1024.live/file/wechat-real-ops/1797825500372_03-github-search.png)

---

## 二、架构与全景：11 个开源仓库，每天都在自我进化

目前这套体系涵盖了**视频生成**与**图像创作**两大阵营的 11 款主力模型：

- **视频赛道**：Seedance 2.6 / 2.5 / 2.0、Muse Video 2、MiniMax H3、Claude Opus 5.5（动效交互）、Fable 5.5
- **图像赛道**：GPT Image 2.6 / 2.5、Nano Banana Pro / 3

每一个仓库，结构完全标准化：

- **`README.md`**：精选图文卡片速览，打开仓库第一眼就能看到真实出图与提示词；
- **`SYNCED_CASES.md`**：全量案例索引目录，适合按主题深度检索；
- **`sources.yml`**：透明公开的上游数据源配置；
- **自动化脚本**：定时执行合并、去重、排版渲染。

![GitHub 仓库页实拍：Nano Banana Pro 的 About 链接指向 Nor Canvas 提示词库，右侧可见 823 star、MIT 协议与 topics](https://upload.maynor1024.live/file/wechat-real-ops/1797825501489_04-github-nb3.png)

![GitHub 仓库页实拍：Seedance 2.6 仓库的 About 同样指向 Nor Canvas，文件列表含 README、SYNCED\_CASES.md、sources.yml 与每日同步脚本](https://upload.maynor1024.live/file/wechat-real-ops/1797825510598_05-github-seedance.png)

---

## 三、实际体验：拒绝干瘪文本，打开就是高质量图文

你打开任何一个仓库的 README，体验绝不是枯燥的代码或者密密麻麻的文字列表，而是**直接上视觉冲击**：

顶部提供了互链导航与在线试用入口，往下划就是一张张精心排版的**图文案例卡片**：

- 效果图清晰直观；
- 标签注明风格分类；
- 提示词收纳在可折叠块中，点击即可展开复制，不遮挡阅读动线。

![README 实拍：顶部是 Nor Canvas 引导和「相关提示词库」互链，往下就是「图文案例速览」，每个案例都有效果图和展开的提示词](https://upload.maynor1024.live/file/wechat-real-ops/1797825511067_06-seedance-cards.png)

![README 实拍：Nano Banana 3 的案例卡片，效果图下方带标签、完整提示词折叠块与「在 Nor Canvas 里试试」链接](https://upload.maynor1024.live/file/wechat-real-ops/1797825508006_07-nb3-cards.png)

**这套工作流真的每天都在自动运转吗？**

我们用真实的 GitHub Actions 运行记录说话：  
每天定时触发同步任务，绿色全票通过；配套的 GitHub Pages 也同步自动构建部署。

![GitHub Actions 实拍：sync 工作流每天定时运行，页面可见连续多天的绿色成功记录；pages build and deployment 也在自动部署](https://upload.maynor1024.live/file/wechat-real-ops/1797825513874_08-github-actions.png)

![SYNCED\_CASES.md 实拍：完整案例索引，按分类列出全部条目、作者与来源](https://upload.maynor1024.live/file/wechat-real-ops/1797825517214_09-synced-cases.png)

---

## 四、模型选型指南：按你的创作需求来挑

你不用记复杂的技术参数，按照你手头要干的活儿直接对号入座：

### 🎬 1. 想要做视频、动态镜头、运镜特效

- **Seedance 2.6（68 条）、2.5（2019 条）、2.0（200 条）**：  
  字节跳动的视频模型代表作。2.5 案例库体量最大，涵盖大量人物动作、写实长镜头与光影测试；2.6 则重点突破了复杂镜头调度与多镜头连续性。
- **Muse Video 2（1386 条）**：  
  Meta 视频生成力作，主打 4–30 秒超长连贯生成与音画节奏匹配，案例库里有大量电影级运镜、广告大片和分镜构图范式。
- **MiniMax H3（840 条）**：  
  国内海螺 3.0，在物理质感、人物微表情与 VFX 复杂特效上表现极其出彩，写实党必看。
- **Claude Opus 5.5（491 条）与 Fable 5.5（69 条）**：  
  主打“代码生成视觉与交互”，包含大量 3D 渲染场景、动态可视化图表与 WebGL 视觉实验，适合前端开发与视觉设计师找灵感。

### 🖼️ 2. 想要画图、做海报、精准修图与做资产

- **GPT Image 2.6（432 条）与 2.5（744 条）**：  
  OpenAI 图像生态的核心基石，在审美构图、自然语言语义遵从、商业摄影与综合插画上通用性极强。
- **Nano Banana Pro（941 条）与 Nano Banana 3（926 条）**：  
  Google 图像黑马，强项在于**分层设计、透明通道 PNG、可编辑矢量 SVG 以及局部精确修图**。其中 **Nano Banana Pro 仓库已收获 823 个 Star**，是整套开源矩阵里最受全球开发者欢迎的爆款。

---

## 五、一张表看清当前数据沉淀

| 维度指标            |        真实数据        | 备注说明             |
| :-------------- | :----------------: | :--------------- |
| **覆盖主流模型**      |      **11 个**      | 涵盖视频与图像顶流模型      |
| **收录案例总数**      |     **8000+ 条**    | 每天 Actions 增量同步  |
| **单库最大容量**      |     **2019 条**     | Seedance 2.5 案例库 |
| **单库最高 Star**   |      **823 ⭐**     | Nano Banana Pro  |
| **开源矩阵累计 Star** |     **1100+ ⭐**    | 感谢社区开发者的认可       |
| **开源许可**        |   **MIT License**  | 完全免费、代码开放        |
| **维护机制**        | **GitHub Actions** | 每天凌晨全自动跑批同步      |

---

## 六、如何获取与使用？两种姿势随你选

### 姿势一：直接收藏 GitHub 仓库（极客与开发者首选）

在 GitHub 搜索 `xianyu110` 即可找到全部仓库。每个仓库 README 顶部都有互通导航，进一个就能跳转所有 11 个。建议顺手点个 Star ⭐ 丢进收藏夹，以后写提示词随用随翻。

**11 个仓库完整直达链接（微信内长按复制即可在浏览器打开）：**

🎬 **视频类开源库：**

1. **Seedance 2.6**：<https://github.com/xianyu110/awesome-seedance-2.6-prompts>
2. **Seedance 2.5**：<https://github.com/xianyu110/awesome-seedance-2.5-prompts>
3. **Seedance 2.0**：<https://github.com/xianyu110/awesome-seedance-2.0-prompts>
4. **Muse Video 2**：<https://github.com/xianyu110/awesome-muse-video-2-prompts>
5. **MiniMax H3**：<https://github.com/xianyu110/awesome-minimax-h3-prompts>
6. **Claude Opus 5.5**：<https://github.com/xianyu110/awesome-claude-opus-5.5>
7. **Fable 5.5**：<https://github.com/xianyu110/awesome-fable-5.5>

🖼️ **图像类开源库：**  
8\. **GPT Image 2.6**：<https://github.com/xianyu110/awesome-gpt-images-2.6>  
9\. **GPT Image 2.5**：<https://github.com/xianyu110/awesome-gpt-image2.5>  
10\. **Nano Banana Pro**：<https://github.com/xianyu110/awesome-nanobananapro-prompts>  
11\. **Nano Banana 3**：<https://github.com/xianyu110/awesome-nano-banana-3-prompts>

---

### 姿势二：浏览器直接在线浏览与生成（创作者开箱即用）

如果你不想翻 GitHub、或者想在手机/电脑浏览器端即点即试，可以直接访问配套的在线平台：

👉 **Nor Canvas 提示词库**：<https://norcanvas.com/prompts>

页面聚合了 5600+ 条在线提示词，支持按图像/视频多维度即时筛选、关键词秒搜，看中哪条直接一键复制或在画布里开跑。

![Nor Canvas 提示词库实拍：页面显示当前共 5626 条提示词，顶部可按类型（图片/视频）和分类筛选，实际打开即可浏览](https://upload.maynor1024.live/file/wechat-real-ops/1797825491105_01-norcanvas-5626.png)

![Nor Canvas 搜索实拍：输入「Nano Banana」后即时筛出 502 条相关提示词，点开卡片即可查看和复制](https://upload.maynor1024.live/file/wechat-real-ops/1797825492892_02-norcanvas-search.png)

> 💡 **使用提示**：
>
> - **在线浏览、搜索、筛选、一键复制提示词**：完全公开、无需登录即可直接使用；
> - **如果进入创作工作台进行在线实时跑图/跑视频**：需要注册登录（支持 Google 登录与邮箱注册）。大家按需选择即可。

![Nor Canvas 登录页实拍：进入创作工作台时会要求登录，支持 Google 或邮箱](https://upload.maynor1024.live/file/wechat-real-ops/1797825522003_10-norcanvas-login.png)

---

## 七、写在最后

做这件事情的过程很朴素：**我自己也是 AI 创作者，我被糟糕的提示词搜集体验折磨过，所以我做了这个工具来解放自己，现在把它完全开源出来分享给大家。**

代码完全遵守 MIT 开源协议，所有的案例版权归属最初的原作者。如果你平时在 X、即刻或者论坛里看到绝妙的提示词但我们还没收录，非常欢迎来对应仓库提个 Issue 或 PR，我会第一时间把数据源挂载进 Actions 的定时同步任务里。

**如果这篇整理或者这批开源库帮你在做图、剪片时省下了一点时间，最实在的支持就是去 GitHub 给项目点个 Star ⭐** —— 特别是刚建不久的几个视频库，多一个 Star，就能让好工具被更多有需要的创作者看见。

也欢迎把这篇文章**转发给身边的设计师、剪辑师、自媒体和独立开发者朋友**，帮大家一起告别“提示词焦虑”。

我是 Maynor，专注分享硬核实用的 AI 实践。我们下期见！

---

*免责声明：本文项目为个人发起的开源聚合整理，与 OpenAI、Google、Meta、字节跳动、Anthropic、MiniMax 等模型研发厂商无任何官方雇佣或商业背书关系。案例著作权归属原作者。文中所有页面截屏均为 2026-12-21 真实操作所截。*

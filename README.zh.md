# Awesome Built by AI（AI 做出来的项目）

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[English](README.md) · 中文

这份清单专门收录真正由 AI 模型和编程智能体做出来、而且本身就挺有意思的项目：编译器、模拟器、操作系统、数据库、点开就能玩的游戏、顺手的小应用、3D 世界、合成器、纯代码生成的短片，以及科学软件。每个条目都附上公开仓库或官方页面链接，只标注项目自身来源点名的模型或智能体，并简要写明它是怎么磨出来的。所有模型与构建信息均取自项目 README、仓库描述或作者本人的文章，核对于 2026-12-28，逐条记在 [SOURCES_READ.tsv](SOURCES_READ.tsv) 里。

本仓库最早叫 `awesome-astra-science`，收的是 AI 科学项目。原来的 21 条原封不动地留在 [AI 科学项目归档](archive/ai-science.zh.md) 中，旧清单里的 12 件 GPT-6 Astra 官方作品则保留在下面的 [官方模型与实验室作品展示](#官方模型与实验室作品展示)。

## 什么样的项目算「AI 做出来的」

- 必须是能用、能玩、能看的成品，而且外人能直接打开，比如公开仓库、在线演示或官方页面。
- 一手来源（项目自己的 README、仓库描述或作者本人的文章）明确说明它由 AI 模型或编程智能体写成，或大部分由它们写成。条目里只写这个来源点名的模型或工具。
- 写清它是怎么做出来的，比如自主智能体循环、多智能体并行、一句提示词，或者由人多轮指挥智能体完成。
- 不收录范围：AI 只是帮着打下手的项目、用来调用 AI 的工具、跑分榜单，以及新闻报道。
- 每个条目用一两句话讲清楚项目是什么、亮点在哪里，数字只在来源写明时才引用。

## 目录

- [硬核工程](#硬核工程)：9
- [游戏与互动实验](#游戏与互动实验)：9
- [实用应用与开发工具](#实用应用与开发工具)：4
- [3D、硬件与创意视觉](#3d硬件与创意视觉)：8
- [科学、数学与数据](#科学数学与数据)：3
- [官方模型与实验室作品展示](#官方模型与实验室作品展示)：12 件
- [归档：AI 科学项目](#归档ai-科学项目)
- [新增条目](#新增条目)

---

## 硬核工程

编译器、模拟器、操作系统、数据库和底层语言工具。

### [Claude's C Compiler](https://github.com/anthropics/claudes-c-compiler)
- 模型/智能体：Claude Code 中的 Claude Opus 4.6
- 构建方式：16 个并行智能体组成的自主团队，跑了接近 2,000 次 Claude Code 会话
- 用 Rust 从零写成的 C 编译器，自带汇编器和链接器，目标平台覆盖 x86-64、i686、AArch64 和 RISC-V 64。Anthropic 称它能在 x86、ARM 和 RISC-V 上编译 Linux 6.9，不过 README 也坦承这些代码还没有做过正确性验证。
- 文章：[Building a C compiler with a team of parallel Claudes](https://www.anthropic.com/research/building-c-compiler)

### [FastRender](https://github.com/wilsonzlin/fastrender)
- 模型/智能体：Cursor 的并行编程智能体（Cursor 文章提到，长时间自主运行里 GPT-5.2 模型表现最好）
- 构建方式：数百个智能体分成规划者和执行者并行推进，连跑了将近一周
- 用 Rust 写的实验性浏览器渲染引擎，从 HTML/CSS 解析、样式计算、页面排版一路做到像素绘制，还套了一个桌面浏览器外壳。Cursor 称这批智能体写出了 1,000 个文件、超过 100 万行代码。
- 文章：[Scaling long-running autonomous coding](https://cursor.com/blog/scaling-agents)

### [vinext](https://github.com/cloudflare/vinext)
- 模型/智能体：OpenCode 中的 Claude
- 构建方式：Cloudflare 一名工程师指挥模型，大约一周内跑了 800 多次 OpenCode 会话
- 基于 Vite 重新实现了 Next.js 的 API，一条命令就能部署到 Cloudflare Workers。按 Cloudflare 的账单，整个项目大概花掉了 1,100 美元的 Claude API 费用。
- 文章：[How we rebuilt Next.js with AI in one week](https://blog.cloudflare.com/vinext/) · 网站：[vinext.dev](https://vinext.dev/)

### [pgrust](https://github.com/malisper/pgrust)
- 模型/智能体：编程智能体，主要是 Codex（作者点名用了 Codex 5.4 fast）
- 构建方式：由人主导，配合 Codex 按组件逐个啃下来
- 用 Rust 重写的 Postgres 兼容数据库，主打对 Postgres 数据的快速分析。作者说编程智能体把开发速度拉高了一大截，第一个版本三个多小时就能跑通真实的 SQL 查询。
- 文章：[pgrust: rebuilding Postgres in Rust with AI](https://malisper.me/pgrust-rebuilding-postgres-in-rust-with-ai/)

### [ts-rattle](https://github.com/pingdotgg/ts-rattle)
- 模型/智能体：Claude Code 中的 Claude Opus 5.6
- 构建方式：模型主导移植，时间在 2026 年 12 月 18 日至 20 日
- 一场实测：看看 Opus 5.6 能不能用刚发布不久的新语言 Rattle 重建 TypeScript 7 编译器。最终产出 84 万行纯 Rattle 代码，README 称其输出与 Rust 移植版一致，且在实测的 11 个项目上都更快。

### [用 Rattle 写的 ZX Spectrum 模拟器](https://github.com/mark1010/zx-rattle)
- 模型/智能体：Claude Code 中的 Claude Opus 5.5
- 构建方式：应仓库所有者要求，在其指导下由模型写成
- 用带证明能力的类 Rust 语言 Rattle 写出的 48K ZX Spectrum 模拟器。不用手写证明，每次构建时 Rattle 都会自动证明整个模拟器的内存安全；打开浏览器页面就是它的屏幕、键盘和扬声器。

### [vibeboy](https://github.com/northbymidwest/vibeboy)
- 模型/智能体：AI 编程智能体，主要是 Claude
- 构建方式：大部分代码由 AI 编程智能体生成
- Rust 写的 Game Boy 与 Game Boy Color 模拟器，顺带支持 SGB、GBA 的 GBC 模式，以及 Game Boy 相机、打印机和震动。可以直接在浏览器里靠 WebGPU 渲染游玩。
- 演示：[在浏览器中游玩](https://northbymidwest.github.io/vibeboy/)

### [Slopix](https://github.com/davidklassen/slopix)
- 模型/智能体：Claude Code
- 构建方式：从零氛围编程；README 称每一行代码都由 Claude Code 写成，人只给提示和方向
- 跑在 QEMU virt 上的裸机 AArch64 内核，构建系统会自己从源码把交叉工具链编出来。

### [Coda](https://github.com/adamtwiss/coda)
- 模型/智能体：Claude Code
- 构建方式：人机协作；每一行代码都由 Claude Code 写成，人负责指导、测试和审查
- 用 Rust 从零写的 UCI 国际象棋引擎，配有能感知威胁的 NNUE。README 称它在 Lichess 上的等级分在 3000 到 3080 之间，是平台上最强的非 Stockfish 衍生引擎之一。

## 游戏与互动实验

点开就能玩的浏览器游戏、程序化沙盒，以及各种脑洞大开的互动实验。

### [长风 Long Wind](https://github.com/jbang2004/long-wind)
- 模型/智能体：Claude Code 中的 Claude Opus 5.5
- 构建方式：全程没人手写代码；作者用中文提需求、试玩并给反馈，Opus 5.5 调度多个并行子代理干活
- 基于 three.js 的浏览器实时武侠动作游戏。按 README 的说法，第一个可玩版本大概只用了一天一夜。
- 演示：[玩长风](https://jbang2004.github.io/long-wind/)

### [Rallybench](https://github.com/matthewthedude/rallybench)
- 模型/智能体：Claude Code 中的 Claude Opus
- 构建方式：模型制作，Matthew Abides 指导
- 跑在浏览器里的一段拉力赛道，没套现成游戏引擎，WebGPU 渲染器和物理引擎全是自己写的。渲染、物理、音效乃至菜单文字都由模型包办，还支持接方向盘和在线竞速。
- 演示：[rallybenchbymatthewabides.xyz](https://rallybenchbymatthewabides.xyz/)

### [Turbo Kart Rally](https://github.com/bridge-mind/turbo-kart-rally)
- 模型/智能体：Claude Code 中的 Claude Opus 5.5
- 构建方式：一句提示词下去，五个子代理并行完工，中途没有追问
- 马里奥赛车风格的街机卡丁车游戏，完全基于 three.js。所有网格、贴图、音效和配乐都是在加载时用代码实时生成的。
- 演示：[玩 Turbo Kart Rally](https://bridge-mind.github.io/turbo-kart-rally/)

### [Infinite Pokémon](https://github.com/Shellishack/infinite-pokemon)
- 模型/智能体：OpenAI Codex
- 构建方式：人只给了几个粗略念头，由 Codex 生成
- 宝可梦风格的冒险游戏，世界会随着游玩进度不断往后续写：本地调度程序会读你的冒险记录，随时抛出新地点、新角色和新线索。免安装的浏览器演示自带五个预设区域。
- 演示：[浏览器演示](https://infinite-pokemon-blond.vercel.app/)

### [Three.js Quake](https://github.com/mrdoob/three-quake)
- 模型/智能体：Claude
- 构建方式：three.js 作者 Ricardo Cabello（mrdoob）和 Claude 联手移植
- 把经典射击游戏 Quake 搬进了 three.js，打开浏览器就能玩。
- 演示：[玩 Three.js Quake](https://mrdoob.github.io/three-quake/)

### [Quasar Saz](https://github.com/cleak/quasar-saz)
- 模型/智能体：Claude Code
- 构建方式：把小狗乱踩键盘敲出来的字符，当成 Claude Code 必须照办的游戏设计指令
- 用 Godot 做出来的六关动作游戏，还带一场 Boss 战。作者 Caleb 让 Claude Code 读取他的卡瓦普犬 Momo 踩出的按键，把每一个乱敲的键都当成一本正经的设计需求来实现。

### [Celadon: The Long Ash](https://github.com/winchxyz/celadon)
- 模型/智能体：Ultracode 模式下的 Claude Opus 5
- 构建方式：借助该模型构建
- 没有任何美术素材的 3D 陶艺游戏：拉坯、晾干、修底、上釉、进窑烧制，最后开窑看火候给它带来了什么变化。陶土、釉料化学、窑炉乃至每一张贴图都是在运行时算出来的。
- 演示：[玩 Celadon](https://winchxyz.github.io/celadon/)

### [GRIDLOCK '02](https://github.com/OminousIndustries/gridlock-02)
- 模型/智能体：Claude Opus 5.6
- 构建方式：Bijan Bowen 测试 Claude Opus 5.6 时的作品
- 背景设在 2002 年秋天纽约市的 macOS 开放世界游戏，可以滑板、骑车、开车去跑十二个任务。整款游戏全塞在一个 C++17 文件里，街道、车辆、行人、音效和音乐统统在启动时生成。

### [毛线星球 Yarn Planet](https://github.com/makerjackie/yarn-planet)
- 模型/智能体：Claude Code 中的 Claude Opus 5.5，配合五个 Claude Sonnet 5.5 子代理，少量后续修改由 DeepSeek 完成
- 构建方式：规划、写代码和整合大多交给 AI，人负责定方向、试玩和提意见
- 基于 three.js 和 Cloudflare Durable Objects 的浏览器小星球漫步游戏，你每走过一步，身后都会留下一根彩色毛线。
- 演示：[yarn.ynot.games](https://yarn.ynot.games/)

## 实用应用与开发工具

解决日常小痛点的实用工具和自托管软件。

### [OldPhoneDeck](https://github.com/GLAUCOMA82/OldPhoneDeck)
- 模型/智能体：Claude Code
- 构建方式：用 Claude Code 构建
- 让吃灰的旧 iPhone 或 iPad 变身 Mac 的 Stream Deck 控制面板，放应用快捷键、正在播放和小组件都很顺手。不用越狱，打开 Safari 就能跑，连停在 iOS 9 的 iPhone 4S 也能派上用场。

### [MacPilot](https://github.com/joonlab/MacPilot)
- 模型/智能体：Claude Code
- 构建方式：全程用 Claude Code 构建
- 用任意手机的浏览器把 Mac 变成无线触控板、键盘和 Stream Deck，支持惯性滚动、双指缩放和三指滑动，手机端无需装任何 App。

### [Memo](https://github.com/gitpod-io/memo)
- 模型/智能体：使用 Ona 的 AI 智能体
- 构建方式：完全由 AI 智能体构建，人只负责给意图和定方向
- 一款 Notion 风格的笔记应用，出自一场为期两周的公开开发冲刺，目标是在不写一行人类代码的前提下把产品做出来。
- 演示：[memo.software-factory.dev](https://memo.software-factory.dev/)

### [Crate](https://github.com/megamaced/crate)
- 模型/智能体：Claude Code
- 构建方式：100% 由 AI 写成，人类审阅者负责把关指导
- 给 Nextcloud 用的个人收藏管理应用，把你拥有或想收的音乐、电影、书、游戏和漫画连同估值，安安稳稳记在自己的服务器上。

## 3D、硬件与创意视觉

WebGPU 实时场景、浏览器合成器、桌面小硬件，以及纯代码画出来的短片。

### [Web Ocean](https://github.com/Noniv/web-ocean)
- 模型/智能体：Claude Code（Opus 5.5）
- 构建方式：作者提了一句想看逼真的水面，把架构和实现全交给模型，中途给反馈
- 不依赖引擎、在 WebGPU 上从零写的实时海洋渲染器，呈现日落海面的波浪、白沫、阳光碎影和基于物理的天空。模型会自己在无头 Chrome 里截图，再交给单独的评审子代理把关，边看边改。

### [Atlantis](https://github.com/Noniv/atlantis)
- 模型/智能体：Claude Code（Fable 5.2）
- 构建方式：从仓库里保存的一段提示词出发，全部代码由模型写成
- 一座能在浏览器里自由飞越的程序化亚特兰蒂斯，金色时刻下的大理石花园城市、水晶塔与运河尽收眼底。整个场景压缩在一个 HTML 文件里，没有外链图片、模型或依赖库，纯靠 WebGPU 渲染。
- 演示：[noniv.github.io/atlantis](https://noniv.github.io/atlantis/)

### [AURORA 極光合成器](https://github.com/pixbvr/aurora-synth)
- 模型/智能体：Claude Code
- 构建方式：用 Claude Code 构建
- 浏览器里的混合合成器，集成了虚拟模拟、波表、FM 和物理建模引擎，带 100 个预设和一个生成式即兴模式。零依赖也不用采样，所有声音都在 AudioWorklet 里实时合成。
- 演示：[aurora.pixbvr.com](https://aurora.pixbvr.com/)

### [Casa Ocaso](https://github.com/Leonxlnx/casa-ocaso)
- 模型/智能体：Claude Code（Opus 5.5）
- 构建方式：用 Claude Code 构建
- 用 three.js 和 WebGPU 实时搭出一间沐浴在金色时刻里的悬崖海景客厅。

### [Lump 桌面小伙伴](https://github.com/joebentham/desk-buddy)
- 模型/智能体：Claude Code
- 构建方式：用 Claude Code 构建，连画面绘制也包了
- 住在玻璃棱镜后一块 ESP32-S3 小屏幕里的电子小人，实时反映你的 Claude 会话状态：干活时埋头忙，需要你时朝你挥手，跑完了就原地庆祝。每一帧动画都是 Claude 用代码画的。

### [Tebeşir](https://github.com/avenoxai/tebesir)
- 模型/智能体：Claude Opus 5.6
- 构建方式：代码由该模型写成
- 一部关于 AI 奇点的 3D 演示与三分钟短片，从教室里一支自己动起来写字的粉笔开篇。画面、贴图、模型、配乐和音效全部出自代码。

### [Squirrel View](https://github.com/Zambrini/squirrel-view-opus-5-6)
- 模型/智能体：Claude Opus 5.6
- 构建方式：仓库将其归功于该模型
- 30 秒短片，跟着一只红松鼠的眼睛逛橡树林，用 Python 驱动 Blender Cycles 渲染，声音也是合成出来的。片子里的一切都由仓库代码生成。

### [Anything, Anywhere](https://github.com/sarpstar/anything-anywhere)
- 模型/智能体：Claude Opus 5.6
- 构建方式：代码由该模型写成
- 四分钟动画短片，讲一张能变作万物的纸，完全靠 JavaScript 和 WebGL2 绘制。代码一帧不落地画出全部 5,760 帧，最高支持 4K，没碰视频模型、文生图工具或图形库。

## 科学、数学与数据

GPU 模拟引擎、逆向出来的硬件驱动，以及电路仿真工具。

### [ACEMD Engine](https://github.com/Acellera/acemd-engine)
- 模型/智能体：AI 编程智能体（仓库没有点名具体模型）
- 构建方式：先由一个智能体把 2009 年的 ACEMD 老代码改写以适配当代 GPU，再放出一群智能体在它们无权修改的验证器监督下反复调优
- 面向 NVIDIA GPU 的分子动力学引擎，也是 Acellera 商业软件 ACEMD 5 背后的核心引擎。README 称总共花了约 49 小时智能体机时，仓库还敞开大门欢迎任何人的编程智能体继续把它优化得更快。

### [tinycoral](https://github.com/FrederikRogalski/tinycoral)
- 模型/智能体：AI 智能体（仓库没有点名具体模型）
- 构建方式：由 AI 智能体写成，人负责定目标和拍板
- 让 tinygrad 模型跑在 Google Coral USB 加速棒上，自带逆向出来的指令集、新写的代码生成器和 USB 驱动，一整套 transformer 都能塞进这根小棒子里跑。

### [Solum Builder](https://github.com/pbexiga/solum-builder)
- 模型/智能体：Claude Opus 5.5
- 构建方式：作者拿它当学习效果器制作的练手项目，借助该模型构建
- 面向新手的免费吉他效果器电路模拟器。画好电路后可以随时探针测点、拧旋钮，还能直接经由音箱模型听效果；提供 Mac 应用和 Docker 两种运行方式。
- 网站：[solumfx.com/solum-builder](https://solumfx.com/solum-builder/)

---

## 官方模型与实验室作品展示

这里收的是由单个模型独立完成的官方作品，配图取自 [`media/`](media/) 中的静帧，并链回发布方原页面。静帧均为视频截帧或官方素材，版权归原作者所有（见 [NOTICE](NOTICE.md)）。

### GPT-6 Astra (OpenAI)

本节只收 GPT-6 Astra 自己做出来的项目，即 OpenAI 官方演示和博客里由 Astra 直接产出具体成品的作品。

依据：[GPT-6 Astra 发布页](https://openai.com/index/gpt-6-astra/) 及其链接的 OpenAI 文章。

#### 电脑操控演示 (发布页)

##### 细胞追踪工作流（Jupyter）

<a href="https://openai.com/index/gpt-6-astra/"><img src="media/jupyter-cell-tracking.jpg" alt="JupyterLab 中的细胞追踪" width="100%"></a>

出处： OpenAI · [发布页 · Cell-tracking workflow](https://openai.com/index/gpt-6-astra/)

Astra 在 JupyterLab 里搭起并跑通了一套显微镜细胞追踪流程（分割掩膜 → 轨迹 / 谱系）。这是一段浓缩的官方电脑操控演示，不是期刊论文。

##### KiCad 电路板（`chip_design`）

<a href="https://openai.com/index/gpt-6-astra/"><img src="media/openai-kicad.jpg" alt="KiCad PCB 布局与 3D 电路板" width="100%"></a>

出处： OpenAI · [发布页](https://openai.com/index/gpt-6-astra/) · 视频 `chip_design_no_captions_15s.mp4`

Astra 在 KiCad 里摆好元件并完成布线，做出一块可制造的 PCB（含 2D 布局和 3D 电路板）。这是发布页上的电子设计桌面演示，跟 MultiQC 或测序质控无关。

##### FreeCAD 五速变速箱

<a href="https://openai.com/index/gpt-6-astra/"><img src="media/openai-freecad.jpg" alt="FreeCAD 变速箱" width="100%"></a>

出处： OpenAI · [发布页 · Car transmission](https://openai.com/index/gpt-6-astra/)

照着书面任务说明，在 FreeCAD 里完成了一套细节完整的五速变速箱概念设计。

##### 齿轮运动（FreeCAD → Blender）

<a href="https://openai.com/index/gpt-6-astra/"><img src="media/freecad-motion.jpg" alt="运转中的变速箱齿轮" width="100%"></a>

出处： OpenAI · [发布页](https://openai.com/index/gpt-6-astra/) · 视频 `gear-motion.mp4`

接着上面的变速箱方案，转进 Blender 把整组齿轮的啮合运转动画做了出来。

##### Unity 城市场景

<a href="https://openai.com/index/gpt-6-astra/"><img src="media/unity-city.jpg" alt="Astra 在 Unity 中搭建的城市" width="100%"></a>

出处： OpenAI · [发布页](https://openai.com/index/gpt-6-astra/) · 素材 `Unity-City-high-res.png`

在 Unity 中组装出的城市鸟瞰场景（官方电脑操控与游戏场景搭建静帧）。

#### 3D 场景与建筑可视化

##### Solace 住宅（Blender → Unreal）

<a href="https://developers.openai.com/blog/architectural-visualization-with-astra"><img src="media/solace-hero.jpg" alt="Solace 建筑可视化" width="100%"></a>

<a href="https://developers.openai.com/blog/architectural-visualization-with-astra"><img src="media/solace-ue5.jpg" alt="Unreal Engine 中的 Solace" width="100%"></a>

出处： OpenAI Developers · [Architectural visualization with Astra](https://developers.openai.com/blog/architectural-visualization-with-astra)

由 Astra 推进的 Solace 建筑可视化全流程，从 Blender 里的前期调研与建模，一直做到 Unreal 引擎的最终展示。

##### HELIOS 戴森集能器

<a href="https://developers.openai.com/blog/architectural-visualization-with-astra"><img src="media/helios-dyson.jpg" alt="HELIOS 戴森集能器概念" width="100%"></a>

出处： OpenAI Developers · 同一篇[建筑可视化](https://developers.openai.com/blog/architectural-visualization-with-astra)文章

出自同一篇官方建筑可视化文章的 HELIOS 戴森式集能器概念作品。

##### Shipyard · AURELION-07 巡洋舰

<a href="https://developers.openai.com/blog/architectural-visualization-with-astra"><img src="media/aurelion-shipyard.jpg" alt="Blender 中的 AURELION-07 巡洋舰" width="100%"></a>

出处： OpenAI Developers · [Architectural visualization with Astra](https://developers.openai.com/blog/architectural-visualization-with-astra)

Astra 在 Blender 里为 Shipyard 项目建出 AURELION-07 巡洋舰模型，包含收窄船体、分段环和四台推进器，几何结构与材质都保持可编辑状态。

##### Giverny 水上花园

<a href="https://developers.openai.com/blog/architectural-visualization-with-astra"><img src="media/giverny-garden.jpg" alt="受莫奈启发的 Giverny 花园" width="100%"></a>

出处： OpenAI Developers · [Architectural visualization with Astra](https://developers.openai.com/blog/architectural-visualization-with-astra)

同样出自这篇官方建筑可视化文章，Astra 搭出了一座受莫奈与 Giverny 启发的花园，睡莲池、拱桥和植栽一应俱全。

#### 游戏

##### Void Explorer 飞船（Blender）

<a href="https://developers.openai.com/blog/how-to-build-games-with-astra"><img src="media/void-explorer-ship.jpg" alt="Blender 中建模的 AURORA 飞船" width="100%"></a>

出处： OpenAI Developers · [Building games with Astra](https://developers.openai.com/blog/how-to-build-games-with-astra)

Astra 在 Blender 中为 Void Explorer 游戏建出可编辑的 AURORA 飞船模型（193 个网格，随后转为运行时资产）。

##### Sunwake 海面与船

<a href="https://developers.openai.com/blog/how-to-build-games-with-astra"><img src="media/sunwake-water.jpg" alt="Sunwake 程序化海面与船" width="100%"></a>

出处： OpenAI Developers · 同一篇[游戏](https://developers.openai.com/blog/how-to-build-games-with-astra)文章

Astra 自己写了一套 Three.js 水面渲染器，再把在 Blender 里建好的船只模型导进 Sunwake。

##### Hollowflux 水系 RPG

<a href="https://developers.openai.com/blog/how-to-build-games-with-astra"><img src="media/hollowflux-water.jpg" alt="Hollowflux 发光地下河" width="100%"></a>

出处： OpenAI Developers · [Building games with Astra](https://developers.openai.com/blog/how-to-build-games-with-astra)

Astra 迭代打磨的一款纯代码绘制 2D 动作 RPG，围绕模拟出的地下河展开，把水体网格、水流和战斗机制揉到了一起。

#### Astra 不收录的内容

以下这些已移除或原本就没收：

- 第三方发在 X 或博客上的「我用 Astra 做了……」演示
- 榜单表格（GeneBench、OSWorld、EEBench……），那些只是分数，不是成品项目
- 新闻报道或「冷静看待」类评论
- 错误的 MultiQC 归属（它从来不是 Astra 做的项目；发布页上的电子设计桌面是 KiCad）
- 十项 Lean 数学文章（OpenAI 原文写的是内部版 Astra，无法明确算作公开版 GPT-6 Astra 的产出）

想看更全的 Astra 链接汇总，可以逛逛 [helloianneo/awesome-gpt6-astra](https://github.com/helloianneo/awesome-gpt6-astra)。


---

## 归档：AI 科学项目

旧版清单里的 21 条 AI 科学项目，涵盖蛋白质模型、数学搜索、材料、天气预报、化学智能体和 AI 科研团队，原样留在 [archive/ai-science.zh.md](archive/ai-science.zh.md)。

---

## 新增条目

完整规则请看 [CONTRIBUTING.md](CONTRIBUTING.md)。简而言之，提 PR 时请带上你亲眼读过、且写明背后模型或智能体的一手来源，附上外人能直接打开的链接、一两句实在的说明，同步更新中英文两份 README，并把用到的每个页面补进 [SOURCES_READ.tsv](SOURCES_READ.tsv)。空白模板在 [templates/ENTRY.md](templates/ENTRY.md)。

---

**整理：** [Xuzhen Li](https://github.com/Xuzhen-Li) · [ORCID](https://orcid.org/0000-0003-3670-6657) · 编辑文字采用 [CC0 1.0](LICENSE)，详见 [NOTICE](NOTICE.md)。

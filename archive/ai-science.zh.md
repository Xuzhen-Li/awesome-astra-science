# 归档：Fun AI Science（好玩的 AI 科学项目）

[English](ai-science.md) · 中文 · [返回 Awesome Built by AI](../README.zh.md)

本页保留了本仓库早期版本中的 21 条 AI 科学项目。当时仓库名为 `awesome-astra-science`，标题为「Fun AI Science」。后来列表扩展为 Awesome Built by AI，专门收录由 AI 模型和编程智能体做出来的项目，这些条目便原样移到了这里。它们介绍的是产出科学结果的 AI 模型和智能体，例如蛋白质结构、数学证明、天气预报和实验室成果。正文和数字与 2026-11-15 阅读并记录在 [SOURCES_READ.tsv](../SOURCES_READ.tsv) 中的版本一致。部分主题的配图见 [figures/verified_20261224](../figures/verified_20261224/README.zh.md)。

## 目录

- [蛋白质与 DNA](#蛋白质与-dna)：7
- [数学与算法](#数学与算法)：3
- [材料](#材料)：1
- [天气与地球](#天气与地球)：2
- [化学智能体](#化学智能体)：2
- [AI 科研团队](#ai-科研团队)：6

---

## 蛋白质与 DNA

### AlphaFold 2（Google DeepMind，2021）
根据氨基酸序列直接预测蛋白质的三维结构。在 CASP14 中，多数情况下它的预测精度可与实验测定的结构相当。
- 论文：[Jumper et al., Nature 2021](https://www.nature.com/articles/s41586-021-03819-2)
- 打开看看：[AlphaFold 蛋白质结构数据库](https://alphafold.ebi.ac.uk/)，收录超过 2 亿个预测结构，可免费浏览和下载

### AlphaFold 3（Google DeepMind，2024）
不再局限于单个蛋白质，而是进一步预测蛋白质与核酸、小分子、离子以及修饰残基如何结合并组装在一起。
- 论文：[Abramson et al., Nature 2024](https://www.nature.com/articles/s41586-024-07487-w)
- 打开看看：[AlphaFold Server](https://alphafoldserver.com/)（网页工具）

### ESM3（EvolutionaryScale，2025）
用蛋白质语言模型设计新的荧光蛋白。它生成的一个高亮度荧光蛋白与已知荧光蛋白的序列相同度只有 58%，作者估计这相当于大约 5 亿年的进化距离。
- 论文：[Hayes et al., Science 2025](https://doi.org/10.1126/science.ads0018)
- 代码：[evolutionaryscale/esm](https://github.com/evolutionaryscale/esm)（现在跳转到 Biohub/esm）

### Evo 2（Arc Institute 等，2025）
使用来自所有生命域的 9.3 万亿个碱基对训练而成的 DNA 模型，单次最多可以读取 100 万个碱基。
- 预印本：[Brixi et al., bioRxiv 2025](https://doi.org/10.1101/2025.02.18.638918)
- 代码：[ArcInstitute/evo2](https://github.com/ArcInstitute/evo2)

### 由基因组模型写出的完整噬菌体基因组（2026）
研究人员以噬菌体 ΦX174 为模板，让基因组语言模型设计完整的噬菌体基因组，最终在实验室测试中得到了 16 个有活性的噬菌体。
- 论文：[Science 2026](https://doi.org/10.1126/science.aec2657)

### AlphaGenome（Google DeepMind，2025/2026）
一次读入 1 Mb 的 DNA，预测上千条基因组功能轨迹，并评估遗传变异带来的影响。其 API 对非商业用途免费开放。
- 论文：[Avsec et al., Nature 2026](https://doi.org/10.1038/s41586-025-10014-0) · 预印本 [bioRxiv 2025](https://doi.org/10.1101/2025.06.25.661532)
- API 与代码：[google-deepmind/alphagenome](https://github.com/google-deepmind/alphagenome)

### 「虚拟实验室」设计的纳米抗体（Stanford，2025）
由一个 AI「课题组长」智能体带领一组 AI 科学家智能体，配合使用 ESM、AlphaFold-Multimer 和 Rosetta，设计出 92 个针对新冠变异株的新纳米抗体，随后在实验室中完成了验证。
- 论文：[Swanson et al., Nature 2025](https://www.nature.com/articles/s41586-025-09442-9)
- 代码：[zou-group/virtual-lab](https://github.com/zou-group/virtual-lab)

## 数学与算法

### FunSearch（Google DeepMind，2023）
由大模型编写候选程序，再由评估器筛选并保留最优解。它找到了比此前已知更大的 cap set，也发现了在线装箱问题的新启发式算法。
- 论文：[Romera-Paredes et al., Nature 2023](https://www.nature.com/articles/s41586-023-06924-6)
- 代码：[google-deepmind/funsearch](https://github.com/google-deepmind/funsearch)

### AlphaEvolve（Google DeepMind，2025）
一个能让程序持续演化的编程智能体。它用 48 次标量乘法完成了两个 4×4 复矩阵相乘，把 11 维接吻数的下界提高到了 593，还写出一个调度启发式算法，平均收回了 Google 全部算力的 0.7%。
- 论文：[Novikov et al., arXiv 2506.13131](https://arxiv.org/abs/2506.13131)
- 自己验证结果：[google-deepmind/alphaevolve_results](https://github.com/google-deepmind/alphaevolve_results)（一个可以逐条验证结果的 Colab 笔记本）

### AlphaGeometry（Google DeepMind，2024）
在 30 道近年奥赛几何题中解出了 25 道，而此前最好的方法解出了 10 道。
- 论文：[Trinh et al., Nature 2024](https://www.nature.com/articles/s41586-023-06747-5)
- 代码：[google-deepmind/alphageometry](https://github.com/google-deepmind/alphageometry)

## 材料

### GNoME（Google DeepMind，2023）
利用图网络找出了 220 万个相对已有数据稳定的晶体结构，其中 736 个此前已被其他实验室独立合成出来。
- 论文：[Merchant et al., Nature 2023](https://www.nature.com/articles/s41586-023-06735-9)
- 数据与 Colab：[google-deepmind/materials_discovery](https://github.com/google-deepmind/materials_discovery)

## 天气与地球

### GraphCast（Google DeepMind，2023）
不到一分钟就能给出全球 0.25° 分辨率、未来 10 天的数百个天气变量预报，在 1380 个检验目标中的 90% 上超过了最准确的业务确定性预报系统。
- 论文：[Lam et al., Science 2023](https://doi.org/10.1126/science.adi2336)
- 代码：[google-deepmind/graphcast](https://github.com/google-deepmind/graphcast)（现在是 WeatherNext 仓库，里面仍包含 GraphCast）

### Aurora（Microsoft，2025）
基于超过一百万小时的地球物理数据训练而成的地球系统模型，能够预报空气质量、海浪、热带气旋路径以及高分辨率天气。
- 论文：[Bodnar et al., Nature 2025](https://www.nature.com/articles/s41586-025-09005-y)
- 代码：[microsoft/aurora](https://github.com/microsoft/aurora)

## 化学智能体

### Coscientist（Carnegie Mellon，2023）
基于 GPT-4 的智能体，可以直接在实验室硬件上规划并执行化学实验，包括优化钯催化的交叉偶联反应。
- 论文：[Boiko et al., Nature 2023](https://www.nature.com/articles/s41586-023-06792-0)
- 代码：[gomesgroup/coscientist](https://github.com/gomesgroup/coscientist)

### ChemCrow（EPFL 与 Rochester，2023/2024）
配备了 18 个化学工具的大模型智能体。它规划并完成了一种驱虫剂和三种有机催化剂的合成。
- 论文：[Bran et al., Nature Machine Intelligence 2024](https://www.nature.com/articles/s42256-024-00832-8) · 预印本 [arXiv 2304.05376](https://arxiv.org/abs/2304.05376)
- 代码：[ur-whitelab/chemcrow-public](https://github.com/ur-whitelab/chemcrow-public)

## AI 科研团队

### AI co-scientist（Google，2025）
基于 Gemini 2.0 搭建的多智能体系统，专门用于提出研究假设。它针对急性髓系白血病提出的部分老药新用候选方案已在体外实验中得到证实。
- 论文：[arXiv 2502.18864](https://arxiv.org/abs/2502.18864) · [Google Research 博客](https://research.google/blog/accelerating-scientific-breakthroughs-with-an-ai-co-scientist/)

### Robin（2025）
一个多智能体系统，提出将临床上已在使用的 ROCK 抑制剂 ripasudil 作为干性年龄相关性黄斑变性的候选疗法。
- 论文：[arXiv 2505.13400](https://arxiv.org/abs/2505.13400)
- 代码：[Future-House/robin](https://github.com/Future-House/robin)

### Kosmos（2025）
给定一个数据集和研究目标后，最多可连续运行 12 小时，单次运行大约执行 42,000 行代码并阅读约 1,500 篇论文。独立科学家评估后认为，其报告中有 79.4% 的陈述是准确的。
- 论文：[arXiv 2511.02824](https://arxiv.org/abs/2511.02824)

### The AI Scientist（Sakana AI，2024）
能够自动跑完从提出想法、写代码、做实验到撰写完整机器学习论文的全流程，每篇成本不到 15 美元。
- 论文：[Lu et al., arXiv 2408.06292](https://arxiv.org/abs/2408.06292)
- 代码：[SakanaAI/AI-Scientist](https://github.com/SakanaAI/AI-Scientist)

### The AI Scientist-v2（Sakana AI，2025）
向一个有同行评审的 ICLR workshop 提交了三篇完全由 AI 撰写的论文，其中一篇的得分超过了人类论文的平均录用线。
- 论文：[Yamada et al., arXiv 2504.08066](https://arxiv.org/abs/2504.08066)

### Agent Laboratory（2025）
接手人类提出的研究想法，推进完成文献调研、实验和报告撰写，成本比以往的自主科研方法降低了 84%。
- 论文：[Schmidgall et al., arXiv 2501.04227](https://arxiv.org/abs/2501.04227)
- 代码：[SamuelSchmidgall/AgentLaboratory](https://github.com/SamuelSchmidgall/AgentLaboratory)

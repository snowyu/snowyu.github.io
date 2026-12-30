---
author: riceball
title: 把普通模型 loop 化:通用机制、小模型检验与待做事宜
desc: '通用 loop 机制(统一的层访问表 + 跨遍 carry + 加载期校验)已全部合入 [snowyu/loop-shared-geometry](https://github.com/snowyu/llama.cpp/tree/snowyu/loop-shared-geometry) 分支;Qwen3.5-0.8B 冻结基座训 0.42 MB carry 参数、6 分钟,PPL 从 +22% 损伤翻到 −17.3%,门清零的 carrier 与原模型逐位一致;但同预算 T=1 LoRA 更优;另有 ≥7B 零训练对照(稠密 9B + MoE)、9B 同预算对照、换符号/深度/逐遍监督各轮与文献成分复现:"决定变量是规模"被证伪——决定性的是训练 regime,后训练微预算换不来深度,文献赢家配方(全参数+课程+海量 token)在预算外约五个数量级;MoE carry 训练与草稿模型同步仍是空白'
date: 2026-12-23 11:00:00+08:00
category:
  - Thinking
  - AI
  - LLM
tags:
  - ai
  - llm
  - transformer
  - llama.cpp
  - looped-transformer
---

# 把普通模型 loop 化:通用机制、小模型检验与待做事宜

> [研究篇](/looped_transformer_research/) 分析的是出厂即 loop 的模型(SenseNova Loop-9B、
> Inkling 2 Mini)。这篇处理另一件事:**把一个普通的非 loop 模型改成 looped。**
> 机制已经全部完成并合入分支;Qwen3.5-0.8B 上是完整的检验场,≥7B(稠密 + MoE)上补了规模对照——
> 机制恒等式、增益测量、宣称优势对照、机制对照,全部跑完。
> 结论的边界和没测到的部分都如实列出——空白处正是值得接手的地方。

先给结论:

- 给普通 transformer 加 loop 的通用机制(统一的层访问表 + 跨遍 carry + 加载期校验)
  **已全部合并进 llama.cpp 分支
  [`snowyu/loop-shared-geometry`](https://github.com/snowyu/llama.cpp/tree/snowyu/loop-shared-geometry)**;
  分支就是完整可用的实现;上游 feature request 见
  [#34081](https://github.com/ggml-org/llama.cpp/issues/34081)。
- 在 Qwen3.5-0.8B(无任何 loop 张量的普通模型)上:硬循环(只重跑层、遍与遍之间不做
  任何合并)T=2 造成 **PPL +22%**;冻结基座、只训 **0.42 MB** carry 参数、
  **480 步 ≈ 6 分钟**(入门级 CUDA 卡,约 8 GB 显存),翻到 **−17.3%**;配对任务 +1.5…+2.8 pp;
  所有应当逐位一致的对照组都逐位成立——**机制层没有疑点**。
- **增益真实但不是 loop 独有的**:同预算 T=1 LoRA(只给普通单遍前向加一小批可训权重,
  不循环)也拿到 −27.0% 且零吞吐代价;推理类基准上
  loop 声称的三个优势(多步推理、token 效率、深度外推)没有一个能测出差异化;
  连"语料答案风格"这种非机制变量都被单独隔离了出来。
  一个直觉的猜想是:**loop 若有差异化优势,决定变量是规模**。规模对照(§5.4a)把它证伪:
  同预算 LoRA 在 9B 上同样支配 carry,形态与 0.8B 完全一致。现在正确的问法是
  **训练 regime**:后训练微预算(冻结基座、LoRA 级参数、几百步)换不来深度;
  文献赢家配方(定义见 §5.4c)在预算外约五个数量级——那才是剩下的主实验。
- **能力边界(§5.4b)**:换符号、换进制全负——loop **不能把基座不会的变会,
  也不能举一反三**;只能在基座已会的符号系统里,对需要多步推理才能得到结果的题,
  用多遍重读换深度(二进制加法:训好的 carry 把 acc 从 34/36 题提到 35/36 题,
  且遍数 T2→T3 才兑现)。
- **文献已经做到、我没做的**:在**文献赢家 regime**——全参数继续训练 +
  遍数课程(训练期逐步提高遍数,爬到 ~32 遍)+ 海量 token(比我大五个数量级),
  或预训练期就带 loop——下,
  多篇论文([Retrofitted Recurrence](https://arxiv.org/abs/2511.07384)、
  [Relaxed Recursive](https://arxiv.org/abs/2410.20672)、[UpLoop](https://arxiv.org/abs/2610.25004)、
  [LoopRes](https://arxiv.org/abs/2611.31094)、[HRM](https://arxiv.org/abs/2506.21734),
  及预训练期的 [Dory](https://arxiv.org/abs/2611.03998)/[Ouro](https://arxiv.org/abs/2510.25741)/Huginn)
  都拿到了正向结果——深度增益随遍数上升、回改(把普通模型
  训成 loop)不伤基座。这些结论我没复现过:完整配方照搬是万亿 token 级,单卡折算要跑到
  年级墙钟;但验证机制不需要照搬——我用的就是 NF4(int4)冻结核 + fp32 可训参数,
  符号从未因量化翻转过。可行的单卡路是全参/LoRA + int4(QAT 式)+ 课程,把 token 压到
  十亿级(天到周量级);配方复现轮已在微预算内验过其中两个成分("加遍数不伤"与
  "模型需要环"),缺的是 token 量(见 §5.4c、§6.1)。

## 1. 机制放在哪,上游进度如何

分支 [`snowyu/loop-shared-geometry`](https://github.com/snowyu/llama.cpp/tree/snowyu/loop-shared-geometry) 上,机制主体全部合并:统一的层访问表、跨遍 carry、
pass-gated LoRA、加载期校验、saver 修复、`llama-bench` 的分片与键支持,
各 PR 从它切出;分支 tip 已 push,分支页就是最新实现。上游合入进度(截至 2026-12-29):

- **已合并**:[#33130](https://github.com/ggml-org/llama.cpp/pull/33130)
  (looped MoE 物理专家 bank 去重,closes #32744,12-16)、
  [#34577](https://github.com/ggml-org/llama.cpp/pull/34577)(moe-cache in-graph
  lookup 与 mmap pinning 的顺序修复,12-18)。
- **排队中**:其余 PR(放置/`--fit`/moe-cache dedup 走 `layer_phys`)全部以第三方 PR
  [#33058](https://github.com/ggml-org/llama.cpp/pull/33058) 为基底。该 PR 有多位社区
  双卡实测背书,但提交近三个月没有 reviewer 动静;另有一条我开的
  [#34455](https://github.com/ggml-org/llama.cpp/pull/34455)(按需读取的权重单独入账,
  把 PLE/外部分片的显存账算清)也在排。
- llama.cpp 的 PR 纪律是不重复开 PR、同时最多两个 open——链条只能排队。
  **在链条落地之前,[`snowyu/loop-shared-geometry`](https://github.com/snowyu/llama.cpp/tree/snowyu/loop-shared-geometry) 分支就是正统实现,直接用分支即可。**

顺带一提,不碰代码也能扫遍数:in-tree 的 loop 架构
(`inkling2_loop` / `nanbeige` / `metis16` / `hrm_text`)都吃这个参数:

```sh
llama-cli -m TML-d24-varloop-research-Q8_0.gguf --jinja \
  --override-kv inkling2_loop.loop.count=int:5 ...
```

研究篇 §4.2 里"遍数越多、CoT 越短"的现象,在此 GGUF 上即可复现。

## 2. 机制:统一"哪一遍跑哪些层",跨遍合并留在架构里

先给三个贯穿全文的词,后文不再重复解释:

- **PPL(困惑度)**:语言模型预测文本的误差指标,**越低越好**;下文一律用百分比变化,
  −17.3% = 误差降了 17.3%。
- **遍数 T**:核心层窗口被重跑的圈数。T=1 就是普通模型的标准跑法。
- **stock**:不加载任何新增参数、按原样跑的基座,一切对照的基准线。

upstream master 的四个 loop 架构各自手写"哪个 cache 槽跑哪层"的算术,
两套互相矛盾的 `block_count` 约定;给不支持 loop 的架构注入 loop 键会被
**静默忽略**——你以为在跑三遍,实际在跑单遍。

分支把 loop 收成一套架构无关的机制。一个 looped 模型只有两件事要表达
(**窗口 / core**:被循环的那段连续层,下文两个词同义):

- **哪一遍跑哪些层**。分支内部叫"几何",实质是一张 visit 表:
  每个 cache 槽对应哪个存放权重的层。它对所有架构统一。
- **上一遍结束时的状态,如何与下一遍的输入合并**,即 carry(跨遍携带)。
  训了参数的 carry 单独存成一个**分片**(sidecar GGUF,推理时用 `--shard` 挂上去,
  不改动原模型文件),下文叫 **carrier**。各架构的合并方式有实质差异,所以这一层留在架构自己手里。

```text
基座 GGUF ──--override-kv <arch>.loop.start/end/count──▶ 纯 loop(必变差,这是基线)
         ──carry_kind=fixed ──▶ 零参数 carry,gain=0 时逐位 = stock(接线自检)
训练侧 ──冻结基座,只训 carry 参数(torch,单卡)──▶ safetensors
       ──导出 carrier 分片──▶ --shard 挂载即可跑
```

| 部分 | 统一实现 | 架构自己负责 |
| --- | --- | --- |
| 层访问 | `hparams.loop` 一张 visit 表:槽展开、权重别名、KV/offload/fit/saver 全链路读同一处 | 声明读哪种元数据约定 |
| 跨遍 carry | 闭集 4 种:`none` / `fixed`(零参数) / `flat` / `attn`(带权重,来自 carrier 分片) | 在 pass 边界调用 entry/mixer/blend |
| per-pass LoRA | 织进共享 graph builder(`build_qkv` / `build_ffn` 自动挂) | 无 |
| 加载期校验 | fail-closed:元数据自相矛盾、声明 loop 但 arch 不消费、carry 配单遍 → **加载失败**,不降级 | 无 |

已接入:`nanbeige`、`inkling2_loop`、`metis16`、`hrm_text`、`qwen35`
(hybrid attn:层里混用多种注意力变体的架构,MTP 共存)、`qwen4exp`(MoE + QSA(稀疏注意力)+ MTP + carry + per-pass LoRA)。

吞吐代价可以算,实测误差 ±5% 以内:每 token 读取的权重是单遍的
`(n − c + c·T) / n` 倍(n=层数,c=core 宽,T=遍数)。**core 越窄越便宜**,
这也是选窗口的第一原则。

关键不变式:**门清零的 carrier 必须与 stock 逐位一致**。
它同时证明"分片张量全部进了图"和"增益恰好来自训过的 carry",没有别的解释空间。
这是整套验证里最便宜、也最强的一条。

## 3. 使用:三个层次

全部用分支上的 `llama-perplexity` / `llama-bench` 就能完成,不用写代码。
注意两点:loop/carry 元数据只走 `--override-kv`(分片文件只带张量,元数据不合并);
键缺失或不匹配一律加载失败,并报出具体键名。

```sh
# 编译分支;test-loop-geometry 通过 = 几何与校验正常
cmake -B build && cmake --build build -j --target test-loop-geometry llama-perplexity
./build/bin/test-loop-geometry

# 1) 纯循环:选一段连续层窗口 [start,end),跑 T 遍(无合并,预期变差)
./build/bin/llama-perplexity -m Qwen3.5-0.8B-Q8_0.gguf -f wiki.test.raw -ngl 99 \
  --override-kv qwen35.loop.start=int:8,qwen35.loop.end=int:16,qwen35.loop.count=int:2

# 2) 零参数 carry 自检:gain=0 必须逐位 = 单遍 stock;
#    gain=1 必须逐位 = 第 1 步。任何一条不成立,说明接线有问题,先停下排查
./build/bin/llama-perplexity -m Qwen3.5-0.8B-Q8_0.gguf -f wiki.test.raw -ngl 99 \
  --override-kv qwen35.loop.start=int:8,qwen35.loop.end=int:16,qwen35.loop.count=int:2,qwen35.loop.carry_kind=str:fixed,qwen35.loop.carry_gain=float:0

# 3) 挂载训好的 carrier:--shard 只带张量,carry 的种类与宽度由键声明
./build/bin/llama-perplexity -m Qwen3.5-0.8B-Q8_0.gguf --shard carry.gguf \
  -f wiki.test.raw -ngl 99 \
  --override-kv qwen35.loop.start=int:8,qwen35.loop.end=int:16,qwen35.loop.count=int:2,qwen35.loop.carry_kind=str:flat,qwen35.loop.gate_rank=int:8,qwen35.loop.bank_rows=int:7

# 吞吐对照用同一套事实:分支的 llama-bench 认 --shard / --override-kv
./build/bin/llama-bench -m Qwen3.5-0.8B-Q8_0.gguf \
  --override-kv qwen35.loop.start=int:8,qwen35.loop.end=int:16,qwen35.loop.count=int:2
```

`<arch>` 换成架构名即可;in-tree 的 loop 架构窗口由文件定死,只扫 `loop.count`
就行(见 §1)。flat carry 的 `gate_rank`/`bank_rows` 必须与 carrier 训练时一致,
写错会被加载期校验拒掉。

## 4. 机制层:Qwen3.5-0.8B 第一轮测量

硬件门槛很低:一张 ≥8 GB 显存的 CUDA 卡(0.8B 训练峰值约 6.3 GB)+ 16 GB 内存即可起步;
9B 换 NF4 冻结基座后训练峰值约 13 GB,24 GB 卡宽裕。评测不吃显存,吃的是时间。
基座 100% 冻结,可训参数 = entry + 2 个 mixer +
按遍索引的门表,共 28 张量 ≈ 0.42 MB。core `[8,16)`,mixers 在全注意力层,rank 8。
下文"对照组"指配置矩阵里的一组固定参数;常跑的四组是:stock、纯循环、
门清零 carrier、训好的 carrier。

| 对照组 | 全量 wikitext-2 test PPL | 备注 |
| --- | ---: | --- |
| stock | 16.908 | |
| 硬循环 T=2(无 carry,不训) | 20.63 | +22%:多跑一遍不会自己变好 |
| 训 40 步 T=2 | 16.05 | 增益出现得极早 |
| 训 160 步 T=2 | 14.69 | −13.2% |
| 训 480 步 T=2 | **13.97** | **−17.3%**;训练 ≈6 分钟(入门级单卡),峰值显存 6.3 GB |
| 同一 carrier,门清零 | 16.9080 | **逐位 = stock**,所有配置 × seed × T 均如此 |

其他要点:

- 配对任务(HF 侧同权重只改遍数):arc_easy +2.0 / winogrande +2.8 /
  openbookqa +2.2 pp(百分点;acc = 答对率),lambada 持平。
- T 扫到 6(训练只见过 2/3):PPL 仅上升 +0.23,既不崩溃也不再变好——
  超出训练过的遍数后,深度外推不坏,也不额外赚。
- 窗口比容量重要:未训时损伤最大的宽头核 `[4,16)`,训完反而最优(−15.6%);
  多一个 mixer 比 rank 翻倍值钱。损伤来自缺少跨遍合并,不是参数容量不足。
- 评测才是成本大头:训练本身 GPU 时间约 1 h;engine PPL 对照约 2 min/条,
  HF 配对对照约 30 min/条——都按上述入门级单卡估算,整机不必专用,一块下午的时间足够。
- 审计红线(`audit_runs.py`,终审 77/77 PASS):门清零逐位一致、无 carry 组必须劣化、
  消融居中、跨 seed 符号一致;GSM8K 生成对照 1,319 题预测逐题 = stock。

## 5. 主张层:按问题分轴检验,如实记录

检验纪律只有一条:**每个增益都要配一个同预算 T=1 LoRA 对照组**——微调也能拿到的东西,
不算 loop 独有的优势。所有轮次全部按这条纪律跑。

先声明 regime 边界:regime = 训练配方(数据量 × 训练方式 × 步数)。我的语料 ~2M token、480–2000 步;文献赢家配方(定义见 §5.4c)差约五个数量级。因此下面各组结论的适用范围不同——**归因类与能力边界类
结论不依赖数据量,微预算内成立即成立;"换不来深度/精化"这类只约束微预算本身**,
完整划分见「结论边界」。

模型范围:§5.1–§5.3 全部在 Qwen3.5-0.8B(Q8)上测——小模型推理接近地板,
有些轴只能判"测不出差异",不能判"不存在";规模对照(9B)在 §5.4a。

后文 M0–M10 指测量轮次编号,出处与全部细节在实验仓 `loop-tools`(脚本 + 每轮结果目录),
正文只留判定。

### 5.1 知识侧:carry 增益真实可复现,但同预算 LoRA 同样拿到

这一组测的是 PPL 增益的**归因**:carry 确实把 PPL 拉下来了(−17.3%,逐位可复现),
问题是这个增益能不能归因给 loop。配一个同数据/步数/seed、零初始化的 T=1 LoRA
对照——冻结基座 + 普通 LoRA(不循环,只加权重),各自调 lr:

| 对照组 | 可训参数 | PPL 增益 |
| --- | ---: | ---: |
| loop carry T=2(480 步) | 104k | −17.3% |
| T=1 LoRA(480 步) | 3.19M | **−27.0%** |

推理侧初检(GSM8K 1,319 题、ARC-Challenge 1,172 题):GSM8K 各配置 9.1–9.6%,
全在地板噪声内;ARC-Challenge +1.4…+1.8 pp,但与知识侧同量级;
token 效率为负信号(mean tok/solved 77.3 → 80.1)。GSM8K 在 0.8B 上是地板,
测不了增益——这直接催生了下一轮的推理类基准测试。

### 5.2 推理类基准(Qwen3.5-0.8B):三个声称优势没有能测出差异化

在 engine 生成路径(llama-server)上跑全量评测集(一组标准推理题:svamp / GSM8K 都是数学应用题集;
自合成 p-hop induction = 考察多跳记忆的任务:p1 最简单、p6 最难,难度随跳数递增
——该题族后被撤销,见本节末"范围限定";addition/comparison 是预期饱和的对照);
raw 补全与原生 chat 模板各一轮;逐题记答案 sha1,门清零配置与 stock 逐题逐位相等
作为契约红线自动断言(§2 的不变式就此延伸到生成路径)。

| 声称优势 | 测量(0.8B,Q8) | 判定 |
| --- | --- | --- |
| 深度外推(p-induction 主场) | carry T2/T4/T6:p1 56→89 但曲线仍随 p 下行,且 T2≈T4≈T6(训练范围外无增益);**同语料 T=1 LoRA 把曲线拉平到 86–97** | 平曲线微调也能拿到,carry(0.42 MB)拿不到 |
| 多步推理(跨域转移) | gsm8k 域 carry +2.7/+3.3pp(svamp +1.7/+1.9pp,在噪声带边缘);同预算 LoRA(30× 参数)+6.7pp | 参数量效应 ≥ 循环效应,与 PPL 轮同形 |
| token 效率 | GSM8K 答案的重复循环率(cycle4%:连续 4 个 token 复读的比例)9.4→4.3(carry 抑制思考循环;硬循环不训反而翻倍到 16.4),但 LoRA 也到 4.9 | 抑制循环退化不是 loop 独有 |

这一轮同时暴露了小模型评测的度量学:**模板服从度与答案风格都会伪装成能力**——
同一 p-induction 数据换模板 acc 从 20% 到 60%;chat 评测下 GSM8K stock 自带
+31pp 的后训练 CoT(chain-of-thought,逐步推理的输出格式)。小模型 acc = 能力 × 服从度,
红线先排除评分器误判再谈能力(域微调会换输出格式,朴素判分器会把会做的题判成 0%)。

**范围限定(后记)**:本小节"深度外推"一行的判定依据——p6 上的曲线形状——后被撤销,
而且**撤销的原因正是评测题本身有问题**:p-induction 存在单遍位置捷径
("p 跳"只是人类叙述,模型可以按位置偏移拷贝,任务从未强制串行多跳)。
换到无捷径的多跳题族(mapchain:每实例随机规则映射,只能逐跳内容查找)后,
carry 在超出训练深度处一度测到弱信号(2–3σ),但放大样本后消失——
**深度迁移既未证实也未证伪,是剩下的空白**(与 §5.4b "用多遍重读换深度"的边界一致)。

### 5.3 机制对照:两个可能使负结果失真的变量

推理基准的负结果后还剩两条内部解释,各用一轮对照排除:

- **随机 T 训练配方**(训练时 T∈{2,3,4} 随机,可能只教出鲁棒性而教不出"多趟精化")。
  改成固定 T=4 训练再评测:T2/T4 两组 = 85/88(p1)、12/13(p6),与随机 T 配方同形。
  **该解释排除——监督训练只教得出对 T 的鲁棒,教不出多趟精化**,这条路不成立。
- **语料答案风格**(chat 轮里,数据集平文答案微调后 LoRA 反而**低于 stock 12.5pp**:
  37.2 vs 49.7——CE(交叉熵,语言模型的标准训练损失)把基座原生 markdown-CoT 覆写成了数据集风格)。语料换成基座自己
  作答的正确题(3886/7473,greedy,来源写进文件名与 provenance)后,回归翻成
  **+4.3pp**(54.8),carry 同语料也 +5.6pp——但 anchor 对照仍 24.9,说明这是
  **风格习得不是深度机制**;且增益格式绑定:长 CoT 语料不再帮短答任务
  (svamp LoRA 44.7→13.6)。训练选哪种风格,就是把模型切到哪种答案格式。

### 5.4 后续轮次 M0–M10:规模轴 → 能力边界轴 → 监督与配方轴

§5.1–§5.3 之后剩三个问题,按序各用一组轮次回答:**换大规模结论变不变**(§5.4a)、
**loop 到底能做什么不能做什么**(§5.4b)、**文献的正向结果差在哪个成分**(§5.4c)。

#### 5.4a 规模轴(M0–M3):"决定变量是规模"证伪

先把不需要训练的臂在 ≥7B 上跑完(M0/M1:稠密 DeepSeek-V4-Pro-Qwen3.5-9B +
MoE MiniCPM5-15B-A2.5B):`fixed` carry 扫增益、纯循环、吞吐、投机解码草稿接受率漂移。
两个模型上没有一个零训练臂追平 stock(gain、T 单调恶化);**MoE 对无训练重复深度的
退化比稠密严重得多**(loop T4:PPL 326 vs 稠密的 21——专家路由按遍重跑,无 carry 时第四遍已出分布);
草稿漂移方向不一(9B 自家 MTP 头接受率反升、几乎抵消循环成本;外置 DSpark 略降,
见 §6.3)。这轮同时把引擎的 MoE loop 几何接上并实证。

再训(M2/M3:Q4_K_M 与自建同血统 Q8):NF4 冻结基座下训 carry,480 步约 10–15 分钟
(入门级单卡,峰值显存约 13 GB);545K 参数 −5.6%(zerogate 逐位 = stock);
同数据同步数 T=1 LoRA 492K(0.9×)**−6.7%**。0.8B 的形态(−17.3% vs 同量级 LoRA −20.8%;
§5.1 的 −27.0% 是 3.19M 大预算档,不是同一根轴)在 9B 完整复现——
**规模不改变结论,两个规模的符号都在 LoRA 一侧**。"决定变量是规模"就此证伪。

#### 5.4b 能力边界轴(M4–M8b):能换深度,不能换符号、换进制、举一反三(9B 为主)

这条轴上 loop 有过一次干净的胜局,随后被收窄成精确的边界:

- **M4(0.8B,十进制竖式)**:学 2–3 位列加法 trace,考未见过的 4–6 位——
  carry 3-shot 下 **32/36**,同预算 LoRA **0/36**。列算术的"把列程序外推到更深的位数"
  是 LoRA 买不到的。机理:增益取决于转移表大小——十进制列转移有 200 种(10×10×2),
  查表在预算内学不动,loop 才赢;二进制只有 8 种,同预算 LoRA 几乎穷举,循环复用无增益。
- **M5/M5d**:换符号(数字换成 AB 字母对)、换进制(八进制)全灭——程序被钉死在
  教学符号上,"理解进制原理"不存在。阶段探针(石头/瓶子)定位了原因:0.8B 连
  "5 颗石头装 2 瓶"的分组语义都没有(9B 未训即有),它的列加法是符号串模式,不是概念;
  分段课程无法在不具备的表征上盖楼。
- **M6/M6b/M7d/M7e(9B)**:映射课程、GRPO 反馈训练、BPE 公平的换符号卷重测——
  迁移仍全灭(最高 6/36);只给规则永远无效,只有完整示范能唤起执行。
  机制性格分明:**LoRA 把程序内化进权重但符号绑定最深(换符号必死);
  carry 绑定最浅但依赖上下文里的示范才能进入程序模式**。M7e 去整表课程复训
  确认:carry 的深度迁移满分不靠背诵,是程序性的。
- **深度轴三判关闭(M7 阶段1 / T3 边界探针 / M8b)**:同一 carry,二进制加法
  34→35/36 题 acc,T2→T3 才兑现——多遍重读在已会的符号系统里买到 1 题深度;
  但课程加深到 5–7 位后,未见过的 8–9 位反而更差(11/36 → 7/36):
  **成绩跟着教学位数分布走,邻域覆盖不外扩**——是容量/表征问题,不是练没练过。

划出的边界:**loop 不能把基座不会的东西变会,也不能举一反三;只能在基座已会的
符号系统里,对需要多步骤推理才能得到结果的题,用多遍重读换深度。**

#### 5.4c 监督与配方轴(M9/M10):regime 成为主变量

- **逐遍监督(M9,0.8B/9B)**:每遍零初始化 exit 头 bank + 独立 lr。头能拟合训练题面
  (exit loss 从随机 ln26 降到 0.74),但 holdout 逐遍读出全部贴近随机——
  **跨遍状态不在新实例上编码下一跳**;微预算判负。
- **文献配方复现(M10,0.8B LM 语料)**:每遍独立零初始化低秩 delta bank
  (Relaxed-Recursive 形态,即引擎契约 `lora_{a,b,pass,rem}` 的 HF 侧对位)+
  训练期遍数爬坡 2→8。holdout NLL 遍数梯上**首次做到 T2→T8 全程不劣化**
  (±0.4%,T=8 相对 carry 配置 −1.3%),且课程配置在 T1 严重退化(3.64 → 5.48/8.65)——
  "模型需要环"签名在微预算即复现;但"越深越好"仍未出现(净 −0.1%)。
- **文献赢家配方**(下文引用此名):拿到正向结果的配方
  ([Retrofitted Recurrence](https://arxiv.org/abs/2511.07384)、
  [Relaxed Recursive](https://arxiv.org/abs/2410.20672)、
  [UpLoop](https://arxiv.org/abs/2610.25004)/[LoopRes](https://arxiv.org/abs/2611.31094)、
  [HRM](https://arxiv.org/abs/2506.21734))清一色是**全参数继续训练 + recurrence 课程
  (爬到 ~32 遍)+ input injection(每遍把原始输入重新注入模型)+ 截断 BPTT
  (沿遍数反向传播时只回传最近几遍)+ 海量 token**,比我的 regime 大约五个数量级;
  一致正向的另一条线是**预训练期就带 loop**
  ([Dory](https://arxiv.org/abs/2611.03998)/[Ouro](https://arxiv.org/abs/2510.25741)/Huginn)。
- 所以 §5.2–§5.4b 的各条"轴关闭"都要读作**微预算内关闭**:配方成分换来的是
  "深度不伤"与"环依赖",换不来"越深越好";残余差距归位到**token 量**这一根轴。

### 结论边界

先把两件事分开。我的 regime:语料 ~2M token、480–2000 步、冻结基座、LoRA 级参数;
文献赢家配方(§5.4c)是数百亿 token、全参数训练。**量级差约五个数量级。**
在这个 regime 下能完全确定的结论,和不能下的结论,必须分开。

**能完全确定的(与数据量无关,机制/边界事实):**

- 机制层:全部恒等式与消融红线在 engine 生成路径、双训练域上逐位复现——
  门清零 carrier = stock、加载期校验 fail-closed、`fixed`+gain=0/1 逐位对照。
- **loop 不能把基座不会的东西变会**(换进制全负),**也不能举一反三**
  (换符号全负);只能在基座已会的符号系统里,对需要多步骤推理才能得到结果的题,
  用多遍重读换深度。这是能力边界,不是数据量问题——
  §5.4b 的负结果是机制性的。
- **硬循环(无 carry)必变差**:T=2 +22%,多跑一遍不会自己变好。
- **carry 增益真实可复现**:−17.3%(0.8B)/ −5.6%(9B),逐位成立,与数据量无关。

**不能下的结论(受 regime 限制):**

- "loop 换不来深度/多趟精化"——只说**后训练微预算内**换不来。M10 已经显示
  配方成分能把"加遍数不伤"做到,缺的是 token 量;
  不能据此断言更大 regime 也换不来。
- "loop 没有差异化优势"——只能说在 PPL/推理基准这些**测量轴**上、在这个预算内
  没有;不等于在任何轴(如文献档位的深度外推)都没有。
- "监督形式没用"——M9 判负是微预算内的,不能外推到文献量级。

原猜想"决定变量是规模"已被规模对照证伪(§5.4a):同预算下 0.8B 与 9B 同形,
规模不是那根轴。修正为**决定变量是训练 regime**(数据量 + 全参数 + 课程)——
这是剩下最重要、也唯一还没真正测过的实验;它的成分已被 M10 部分验证。文献赢家配方照搬在单卡上
要跑到年级墙钟,但那不是唯一档位:全参/LoRA + int4(QAT 式)+ 课程、token 压到十亿级,
单卡天到周就能跑——显存和时间都够得着,缺的只是没人跑。

## 6. 待做(评估)事宜(按价值排序)

1. **文献档位的回改(取代"规模",已被 §5.4a 证伪)。** 照搬文献赢家配方
   (定义见 §5.4c),token 量是硬门槛——**照搬**论文档位(万亿 token)单卡折算是年级墙钟;
   但验证机制不需要照搬:显存不是障碍(NF4/int4 冻结核我已在用;全参更新用
   QAT 式 int4 或 8-bit 优化器也能压进单卡),真正的旋钮是 token 预算——
   0.8B/9B + 全参或 LoRA + int4 + 课程,把 token 压到十亿级(比论文小两个量级,
   仍比我大三个),单卡是**天到周**的跑批;
   撑得起的是成分复现(M10 已做一半:在 0.8B/2000 步就复现"加遍数不伤"与
   "T1 严重退化(环依赖)",缺"越深越好",缺的是 token 量)。零训练组仍免费先行:
   `fixed` carry 扫 `carry_gain` + 带 MTP/drafter 的接受率漂移,纯评测就能回答
   "不训练能不能直接用 loop"(稠密/MoE 的零训练臂已判负,见 §5.4a)。
2. **MoE 的 carry 训练。** MoE = mixture of experts,每层只激活一小部分专家网络的稀疏架构。
   引擎几何已在 MoE 上实证(`qwen4exp` 同时启用
   MoE、MTP(模型的草稿头:预测下一个 token 之外的额外几层权重,用于投机解码加速)、carry、per-pass LoRA,#33130 也已把 looped MoE 的 expert bank
   去重合入上游;MiniCPM5-15B-A2.5B 上零训练臂已跑完,见 §5.4a),但"冻结 MoE 基座训 carry"没人跑过——
   §5.4a 的 MoE 退化信号说明 carry 在 MoE 上可能比稠密更关键。显存策略有候选方案
   (专家 pinned CPU、共享+热点专家常驻),30B-A3B 量级估计够得着但未实测。
   文献侧 [Loopie](https://arxiv.org/abs/2607.16051) / [SMELT](https://arxiv.org/abs/2609.01343) 都站在 Looped-MoE 一侧——这是最有价值的对照组。
3. **投机解码草稿的同步(MTP / DFlash2 / DSpark,即给模型配的小草稿网络)。** 正确性不需要微调
   (拒绝采样保证分布等于 looped 目标);但草稿在 stock 单遍的 hidden 分布上训,
   loop 化后接受率会漂,可能抵消增益。顺序:先补 loop 几何下 MTP decode 的
   引擎测试(目前只验过图构建,已知欠账)→ 接受率对照 → 真掉了再训,
   **基座与 carrier 冻结、只训 MTP head,分钟级**;独立草稿模型要用 looped
   目标蒸馏,成本高一档。
4. **监督形式(已测,判负)。** 多遍监督已在 M9 测完
   (每遍 exit 头 + 独立 lr,0.8B/9B):头拟合得动训练题面,holdout 逐遍读出
   贴近随机——后训练微预算内换监督也换不来逐遍推进(详见 §5.4c);
   剩下未测的仍是文献量级下的版本。wikitext 适合起步不适合选型。
5. **窗口 × 遍数全扫描。** 2024 年权重复制实验穷举过 3,241 个 (i,j) 配置
   (研究篇 §1.4),loop 版的"损伤/增益热力图"还没人画;接线完成后
   小模型上近乎免费。
6. **无捷径深度迁移的定案。** p-induction 因单遍位置捷径被撤销(§5.2 后记);
   mapchain 上的弱信号(2–3σ)放大样本后消失。要定案需要:多种子、更大 n,
   并把步数与能力副作用(addition_d6 随步数崩)一起约住——carry 的训练预算不是免费旋钮。

## 7. 复现与验收

工具脚本(carrier 导出、四组对照矩阵、门清零、噪声对照、审计、推理评测集)在我的实验仓,
内容太杂且含隐私,**不公开**;但方法与判据完整,以下对照组全部可以在分支上用
`llama-perplexity` / `llama-bench` + `--shard` / `--override-kv` 自己搭
(命令见 §3):

1. 检出分支编译(`-DLLAMA_BUILD_TESTS=ON`),跑 `test-loop-geometry` 确认工具链。
2. 选窗口:跳过头尾、循环中段;hybrid attention 架构里让窗口落在同型注意力层上。
   `--override-kv` 扫窗口 × T,同语料(≥64 KB)比 ppl。
3. 训练前自检三组(零成本):纯 loop 能跑但变差;`fixed`+`gain=0` **逐位 = stock**;
   `fixed`+`gain=1` **逐位 = 纯 loop**。任何一条不成立先停下排查。
4. 训练:torch 侧冻结基座、只训 carry 参数;carry 的合并操作按引擎的 ggml
   操作序列对齐(entry / mixer / blend 与门索引约定在分支的
   `build_loop_entry` / `build_loop_mixer` / `build_loop_blend` 里,
   trainer 只需精确复现这几个操作)。
5. 四组对照:`stock_t1` / `anchor_only`(门清零,必须逐位 = stock)/ `trained_tN` /
   未训 `loop_tN`。判据:`trained > anchor_only` 且 `trained > stock`。
6. 生成组的契约:逐题答案 sha1,`anchor_only` 与 stock 逐题逐位相等,由脚本自动
   断言而非人眼比对;需要 greedy + 单 slot(并发批处理有归约噪声,逐位不可复现)。
7. 报告要素:后端与量化、语料 sha256 与大小、窗口与 T 范围、可训参数与步数、
   四组对照表、**配对**任务增量、门清零恒等是否成立。缺一项按噪声处理。

## 8. 坑(按代价排序)

- **跨后端不可比**:同一配置在 CPU 与 CUDA 上 PPL 差 ~1e-3,小语料上符号都会翻。
  只在同一 build 内比;语料 ≥64 KB。
- **小模型 acc = 能力 × 模板服从度**:同一数据换模板差 3 倍。评测前做模板标定,
  全部配置(含对照)逐字节共用胜出模板;先排除评分器误判再谈能力。
- **语料答案风格必须匹配基座的后训练分布**:否则微调把原生 CoT 覆写成数据集风格,
  在 chat 评测上整体回归(−12.5pp);风格增益还是格式绑定的。
- **逐位契约要单 slot greedy**:多 slot 并发批处理(llama-server `--parallel`)
  有归约噪声,文本逐位不可复现(acc 稳定);契约组必须 workers=1。
- **语料太小的 bench 测的是加载时间**,不是吞吐。
- **大 PLE(某些模型把 embedding 拆到 GPU 外的大分片)/ 外部分片会被 offload 爆显存**:bench 加 `-ot per_layer_token_embd=CPU`。
- **连续两个配置**:上一进程显存未归还,第二个必 OOM;配置间等 `nvidia-smi` 落回 <1 GB。
- **greedy 文本跨进程不可复现**(cuBLAS 选核):对拍走 logits / `--save-all-logits`。
- master 上 loop 键可能被静默忽略;分支把它变成加载错误——**加载失败是预期行为**。
- 显存先看 `llama-fit-params` 的 `free` 列(有无他人占卡),不要手给 `-ngl`。

## 9. 链接

- llama.cpp 分支(机制主体,完整可用):
  <https://github.com/snowyu/llama.cpp/tree/snowyu/loop-shared-geometry>
- 上游:feature request [#34081](https://github.com/ggml-org/llama.cpp/issues/34081);
  已合并 [#33130](https://github.com/ggml-org/llama.cpp/pull/33130)、
  [#34577](https://github.com/ggml-org/llama.cpp/pull/34577);
  排队依赖 [#33058](https://github.com/ggml-org/llama.cpp/pull/33058);
  另 open [#34455](https://github.com/ggml-org/llama.cpp/pull/34455)。
- 背景:[Looped Transformer 深度研究报告](/looped_transformer_research/)
- 文献(结论边界里引用的正向结果配方):
  - Retrofitted Recurrence — <https://arxiv.org/abs/2511.07384>
    (代码 <https://github.com/mcleish7/retrofitting-recurrence>)
  - Relaxed Recursive Transformers — <https://arxiv.org/abs/2410.20672>
  - UpLoop — <https://arxiv.org/abs/2610.25004>;LoopRes — <https://arxiv.org/abs/2611.31094>
    (代码 <https://github.com/NUS-HPC-AI-Lab/LoopRes>)
  - HRM — <https://arxiv.org/abs/2506.21734>
  - 预训练期带 loop:Dory — <https://arxiv.org/abs/2611.03998>;
    Ouro — <https://arxiv.org/abs/2510.25741>;
    Huginn — <https://arxiv.org/abs/2502.05171>
  - MoE 对照:Loopie — <https://arxiv.org/abs/2607.16051>;SMELT — <https://arxiv.org/abs/2609.01343>

机制与契约这一层不用再发明了:层访问表、恒等式、加载期校验、上游链条都在推进。
微预算检验已经闭环——0.8B 与 9B 同形,配方成分方向为正、量级不够,
正面留给文献档位的 regime。缺的就是 §6 那几块对照组——有一张 ≥8 GB 显存的消费级卡、有耐心跑配对评测的人都值得试。
结果好坏都发;负结果的价值我这两篇已经先示范过了。

---
author: riceball
title: 把普通模型 loop 化:机制、小模型检验与开放问题
desc: '通用 loop 机制(统一的层访问表 + 跨遍 carry + 加载期校验)已全部合入 [snowyu/loop-shared-geometry](https://github.com/snowyu/llama.cpp/tree/snowyu/loop-shared-geometry) 分支;Qwen3.5-0.8B 冻结基座训 0.42 MB carry 参数、6 分钟,PPL 从 +22% 损伤翻到 −17.3%,门清零的 carrier 与原模型逐位一致;但同预算 T=1 LoRA 更优;后续补上 9B 同预算对照、换符号/深度/逐遍监督各轮与文献成分复现:"决定变量是规模"被证伪——决定性的是训练 regime,后训练微预算买不到深度,文献赢家配方(全参数+课程+海量 token)在预算外约五个数量级;MoE carry 训练与草稿模型同步仍是空白'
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

# 把普通模型 loop 化:机制、小模型检验与开放问题

> [研究篇](/looped_transformer_research/) 分析的是出厂即 loop 的模型(SenseNova Loop-9B、
> Inkling 2 Mini)。这篇处理另一件事:**把一个普通的非 loop 模型改成 looped。**
> 机制已经全部完成并合入分支;Qwen3.5-0.8B 上是完整的检验场——机制恒等式、
> 增益测量、卖点对照、两项机制对照,全部跑完。结论的边界和没测到的部分都如实列出
> ——空白处正是值得接手的地方。
>
> **更新(2026-12-29)**:发布后又跑了 M2–M10 八个轮次——9B 同预算对照、换符号/
> 进制深度、逐遍监督、文献成分复现。结论边界因此改写,见 §1 上游进度、§5.4 与 §6。

先给结论:

- 给普通 transformer 加 loop 的通用机制(统一的层访问表 + 跨遍 carry + 加载期校验)
  **已全部合并进 llama.cpp 分支
  [`snowyu/loop-shared-geometry`](https://github.com/snowyu/llama.cpp/tree/snowyu/loop-shared-geometry)**,这是
  分支就是完整可用的实现;上游 feature request 见
  [#34081](https://github.com/ggml-org/llama.cpp/issues/34081)。
- 在 Qwen3.5-0.8B(无任何 loop 张量的普通模型)上:硬循环(只重跑层、遍与遍之间不做
  任何合并)T=2 造成 **PPL +22%**;冻结基座、只训 **0.42 MB** carry 参数、
  **480 步 ≈ 6 分钟**(2080 Ti),翻到 **−17.3%**;配对任务 +1.5…+2.8 pp;
  所有应当逐位一致的对照组都逐位成立——**机制层没有疑点**。
- **增益真实但不是 loop 独有的**:同预算 T=1 LoRA 买到 −27.0% 且零吞吐代价;推理类基准上
  loop 声称的三个卖点(多步推理、token 效率、深度外推)没有一个能测出差异化优势;
  连"语料答案风格"这种非机制变量都被单独隔离了出来。
  发布这篇时的猜想是:**loop 若有差异化优势,决定变量是规模,不是小模型上的
  训练技巧**。发布后的 9B 同预算对照把它证伪了(§5.4):同预算 LoRA 在 9B 上同样
  支配 carry,形态与 0.8B 完全一致。现在正确的问法是**训练 regime**:后训练
  微预算(冻结基座、LoRA 级参数、几百步)买不到深度;文献里真正拿到正向结果的
  配方(全参数继续预训练 + 遍数课程 + 海量 token,或预训练期就带 loop)在预算外
  约五个数量级——那才是剩下的主实验。
- **能力边界(M4–M8b)**:换符号、换进制全负——loop **不能把基座不会的变会,
  也不能举一反三**;只能在基座已会的符号系统里,对需要多步推理才能得到结果的题,
  用多遍重读买深度(M7:b2 34→35,T2→T3)。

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
  双卡实测背书,但提交近三个月没有 reviewer 动静;另有一条我们开的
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

upstream master 的四个 loop 架构各自手写"哪个 cache 槽跑哪层"的算术,
两套互相矛盾的 `block_count` 约定;给不支持 loop 的架构注入 loop 键会被
**静默忽略**——你以为在跑三遍,实际在跑单遍。

分支把 loop 收成一套架构无关的机制。一个 looped 模型只有两件事要表达:

- **哪一遍跑哪些层**。分支内部叫"几何",实质是一张 visit 表:
  每个 cache 槽对应哪个存放权重的层。它对所有架构统一。
- **上一遍结束时的状态,如何与下一遍的输入合并**,即 carry(跨遍携带)。
  各架构的合并方式有实质差异,所以这一层留在架构自己手里。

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
(hybrid attn,MTP 共存)、`qwen4exp`(MoE + QSA + MTP + carry + per-pass LoRA)。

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

单张 RTX 2080 Ti。基座 100% 冻结,可训参数 = entry + 2 个 mixer +
按遍索引的门表,共 28 张量 ≈ 0.42 MB。core `[8,16)`,mixers 在全注意力层,rank 8。
下文"对照组"指配置矩阵里的一组固定参数;常跑的四组是:stock、纯循环、
门清零 carrier、训好的 carrier。

| 对照组 | 全量 wikitext-2 test PPL | 备注 |
| --- | ---: | --- |
| stock | 16.908 | |
| 硬循环 T=2(无 carry,不训) | 20.63 | +22%:多跑一遍不会自己变好 |
| 训 40 步 T=2 | 16.05 | 增益出现得极早 |
| 训 160 步 T=2 | 14.69 | −13.2% |
| 训 480 步 T=2 | **13.97** | **−17.3%**;训练 ≈6 分钟,峰值显存 6.3 GB |
| 同一 carrier,门清零 | 16.9080 | **逐位 = stock**,所有配置 × seed × T 均如此 |

其他要点:

- 配对任务(HF 侧同权重只改遍数):arc_easy +2.0 / winogrande +2.8 /
  openbookqa +2.2 pp,lambada 持平。
- T 扫到 6(训练只见过 2/3):PPL 仅上升 +0.23,既不崩溃也不再变好——
  超出训练过的遍数后,深度外推不坏,也不额外赚。
- 窗口比容量重要:未训时损伤最大的宽头核 `[4,16)`,训完反而最优(−15.6%);
  多一个 mixer 比 rank 翻倍值钱。损伤来自缺少跨遍合并,不是参数容量不足。
- 评测才是成本大头:训练 GPU 时间约 1 h,engine PPL 对照约 2 min/条,
  HF 配对对照约 30 min/条,整轮(15 配置、106 条 engine 对照、7 条 HF 对照)墙钟约 8 h。
- 审计红线(`audit_runs.py`,终审 77/77 PASS):门清零逐位一致、无 carry 组必须劣化、
  消融居中、跨 seed 符号一致;GSM8K 生成对照 1,319 题预测逐题 = stock。

## 5. 主张层:四轮检验,如实记录

检验纪律只有一条:**每个增益都要配一个同预算 T=1 LoRA 对照组**——微调也能买到的东西,
不算 loop 的卖点。四轮(知识侧、推理类基准、机制对照、后续轮次)全部按这条纪律跑。

先声明 regime 边界:我们的语料 ~2M token、480–2000 步;文献赢家配方是数百亿 token、
全参数训练,差约五个数量级。因此下面各组结论的适用范围不同——**归因类与能力边界类
结论不依赖数据量,微预算内成立即成立;"买不到深度/精化"这类只约束微预算本身**,
完整划分见「结论边界」。

### 5.1 知识侧:carry 增益真实可复现,但同预算 LoRA 同样买到

这一组测的是 PPL 增益的**归因**:carry 确实把 PPL 拉下来了(−17.3%,逐位可复现),
问题是这个增益能不能归因给 loop。配一个同数据/步数/seed、零初始化的 T=1 LoRA
对照——冻结基座 + 普通 LoRA,各自调 lr:

| 对照组 | 可训参数 | PPL 增益 |
| --- | ---: | ---: |
| loop carry T=2(480 步) | 104k | −17.3% |
| T=1 LoRA(480 步) | 3.19M | **−27.0%** |

推理侧初检(GSM8K 1,319 题、ARC-Challenge 1,172 题):GSM8K 各配置 9.1–9.6%,
全在地板噪声内;ARC-Challenge +1.4…+1.8 pp,但与知识侧同量级;
token 效率为负信号(mean tok/solved 77.3 → 80.1)。GSM8K 在 0.8B 上是地板,
测不了增益——这直接催生了下一轮的推理类电池。

### 5.2 推理类基准:三个卖点没有一个买得到

在 engine 生成路径(llama-server)上跑全量电池:svamp 1000、GSM8K 1319、
自合成 p-hop induction p1..6(depth 剂量-响应轴)、addition/comparison 饱和对照;
raw 补全与原生 chat 模板各一轮;逐题记答案 sha1,门清零配置与 stock 逐题逐位相等
作为契约红线自动断言(§2 的不变式就此延伸到生成路径)。

| 卖点 | 测量(0.8B,Q8) | 判定 |
| --- | --- | --- |
| 深度外推(p-induction 主场) | carry T2/T4/T6:p1 56→89 但曲线仍随 p 下行,且 T2≈T4≈T6(训练范围外无增益);**同语料 T=1 LoRA 把曲线拉平到 86–97** | 平曲线由微调买到,carry(0.42 MB)买不到 |
| 多步推理(跨域转移) | gsm8k 域 carry +2.7/+3.3pp;同预算 LoRA(30× 参数)+6.7pp | 参数量效应 ≥ 循环效应,与 PPL 轮同形 |
| token 效率 | GSM8K 答案 cycle4% 9.4→4.3(carry 减半思考循环),但 LoRA 也到 4.9 | 抑制循环退化不是独有买法 |

这一轮同时暴露了小模型评测的度量学:**模板服从度与答案风格都会伪装成能力**——
同一 p-induction 数据换模板 acc 从 20% 到 60%;chat 评测下 GSM8K stock 自带
+31pp 的后训练 CoT。小模型 acc = 能力 × 服从度,红线先杀 verifier 再谈能力。

### 5.3 机制对照:两个最可能"错杀/错赦"的变量

电池负结果后还剩两条内部嫌疑,各用一轮对照关掉:

- **随机 T 训练配方**(训练时 T∈{2,3,4} 随机,可能教不出"多趟精化"只会鲁棒)。
  改成固定 T=4 训练再评测:T2/T4 两组 = 85/88(p1)、12/13(p6),与随机 T 配方同形。
  **嫌疑排除——监督训练只教得出对 T 的鲁棒,教不出多趟精化**,这条路封死。
- **语料答案风格**(chat 轮里,数据集平文答案微调后 LoRA 反而**低于 stock 12.5pp**:
  37.2 vs 49.7——CE 把基座原生 markdown-CoT 覆写成了数据集风格)。语料换成基座自己
  作答的正确题(3886/7473,greedy,来源写进文件名与 provenance)后,回归翻成
  **+4.3pp**(54.8),carry 同语料也 +5.6pp——但 anchor 对照仍 24.9,说明这是
  **风格习得不是深度机制**;且增益格式绑定:长 CoT 语料不再帮短答任务
  (svamp LoRA 44.7→13.6)。训练选哪种风格,就是把模型切到哪种答案格式。

### 5.4 后续轮次 M2–M10(2026-12-26~29 补):规模猜想死了,regime 猜想接棒

- **9B 同预算对照(M2/M3,Q4_K_M 与自建同血统 Q8 靶)**:carry 480 步 545K 参数
  −5.6%(zerogate 逐位 = stock);T=1 LoRA 492K(0.9×)**−6.7%**。0.8B 的形态
  (−17.3% vs 同量级 LoRA −20.8%;§5.1 的 −27.0% 是 3.19M 大预算档,不是同一根轴)
  在 9B 完整复现——**规模不改变结论,两个规模的符号都在
  LoRA 一侧**。"决定变量是规模"就此证伪。
- **符号与深度轴(M4–M8b,9B)**:换符号(AB 对,BPE 安全重测)、换进制(八进制)
  全负;二进制深度外推跟着教过的数位分布走——课程加深到 5–7 位,未见过的
  8–9 位反而更差(11/36 → 7/36)。这两轮把 loop 的能力边界划清了:
  **它不能把基座不会的东西变会,也不能举一反三;只能在基座已会的符号系统里,
  用多遍重读买深度**(M7:同一 carry,b2 34→35 acc,T2→T3)。
- **逐遍监督(M9,0.8B/9B,即 §6 旧版第 4 条点名要换的旋钮)**:每遍零初始化 exit 头 bank
  + 独立 lr。头能拟合训练题面(exit loss 从随机 ln26 降到 0.74),但 holdout 逐遍
  读出全部贴近随机——**跨遍状态不在新实例上编码下一跳**;微预算判负。
- **文献成分复现(M10,0.8B LM 语料)**:每遍独立零初始化低秩 delta bank
  (Relaxed-Recursive 形态,即引擎契约 `lora_{a,b,pass,rem}` 的 HF 侧对位)+
  训练期遍数爬坡 2→8。holdout NLL 遍数梯上**首次做到 T2→T8 全程不劣化**
  (±0.4%,T=8 相对 carry 配置 −1.3%),且课程配置 T1 塌方(3.64 → 5.48/8.65)——
  "模型需要环"签名在微预算即复现;但"越深越好"仍未出现(净 −0.1%)。
- **文献对照**:拿到正向结果的配方(Retrofitted Recurrence、Relaxed Recursive、
  UpLoop/LoopRes、HRM/CGAR)清一色是**全参数继续训练 + recurrence 课程(爬到
  ~32 遍)+ input injection + 截断 BPTT + 海量 token**,比我们 regime 大约五个
  数量级;一致正向的另一条线是**预训练期带 loop**(Dory/Ouro/Tower/Huginn)。
- 所以此前的"轴关闭"要读作**微预算内关闭**:配方成分买到的是"深度不伤"与
  "环依赖",买不到"越深越好";残余差距归位到**token 量**这一根轴。

### 结论边界

先把两件事分开。我们的 regime:语料 ~2M token、480–2000 步、冻结基座、LoRA 级参数;
文献里拿到正向结果的配方是数百亿 token、全参数训练。**量级差约五个数量级。**
在这个 regime 下能完全确定的结论,和不能下的结论,必须分开。

**能完全确定的(与数据量无关,机制/边界事实):**

- 机制层:全部恒等式与消融红线在 engine 生成路径、双训练域上逐位复现——
  门清零 carrier = stock、加载期校验 fail-closed、`fixed`+gain=0/1 逐位对照。
- **loop 不能把基座不会的东西变会**(换进制全负),**也不能举一反三**
  (换符号全负);只能在基座已会的符号系统里,对需要多步骤推理才能得到结果的题,
  用多遍重读买深度(M7:b2 34→35,T2→T3)。这是能力边界,不是数据量问题——
  M4–M8b 的负结果是机制性的。
- **硬循环(无 carry)必变差**:T=2 +22%,多跑一遍不会自己变好。
- **carry 增益真实可复现**:−17.3%(0.8B)/ −5.6%(9B),逐位成立,与数据量无关。

**不能下的结论(受 regime 限制):**

- "loop 买不到深度/多趟精化"——只说**后训练微预算内**买不到。M10 已经显示
  配方成分(per-step LoRA + 课程)能把"加遍数不伤"做到,缺的是 token 量;
  不能据此断言更大 regime 也买不到。
- "loop 没有差异化优势"——只能说在 PPL/推理电池这些**测量轴**上、在这个预算内
  没有;不等于在任何轴(如文献档位的深度外推)都没有。
- "监督形式没用"——M9 判负是微预算内的,不能外推到文献量级。

原猜想"决定变量是规模"已被 9B 对照证伪(§5.4):同预算下 0.8B 与 9B 同形,
规模不是那根轴。修正为**决定变量是训练 regime**(数据量 + 全参数 + 课程)——
这是剩下最重要、也唯一还没真正测过的实验;它的成分已被 M10 部分验证,完整体量单卡跑不动。

## 6. 开放问题(按价值排序)

1. **文献档位的回改(取代"规模",已被 §5.4 证伪)。** 全参数继续训练 +
   recurrence 课程(训练期把平均遍数爬到 ~32)+ input injection + 截断 BPTT,
   token 量是硬门槛——单卡撑不起完整版;撑得起的是成分复现(M10 已做一半:
   per-step LoRA + 课程在 0.8B/2000 步就复现"加遍数不伤"与"T1 塌方(环依赖)",
   缺"越深越好",缺的是 token 量)。零训练组仍免费先行:`fixed` carry 扫
   `carry_gain` + 带 MTP/drafter 的接受率漂移,纯评测就能回答"不训练能不能
   直接用 loop"。
2. **MoE 的 carry 训练。** 引擎几何已在 MoE 上实证(`qwen4exp` 同时启用
   MoE、MTP、carry、per-pass LoRA,#33130 也已把 looped MoE 的 expert bank
   去重合入上游),但"冻结 MoE 基座训 carry"没人跑过。显存策略有候选方案
   (专家 pinned CPU、共享+热点专家常驻),30B-A3B 量级估计够得着但未实测。
   文献侧 Loopie / SMELT 都站在 Looped-MoE 一侧——这是最有价值的对照组。
3. **投机解码草稿的同步(MTP / DFlash2 / DSpark)。** 正确性不需要微调
   (拒绝采样保证分布等于 looped 目标);但草稿在 stock 单遍的 hidden 分布上训,
   loop 化后接受率会漂,可能吃掉增益。顺序:先补 loop 几何下 MTP decode 的
   引擎测试(目前只验过图构建,已知欠账)→ 接受率对照 → 真掉了再训,
   **基座与 carrier 冻结、只训 MTP head,分钟级**;独立草稿模型要用 looped
   目标蒸馏,成本高一档。
4. **监督形式(已测,判负)。** 本节旧版点名的"未测旋钮"多遍监督已在 M9 测完
   (每遍 exit 头 + 独立 lr,0.8B/9B):头拟合得动训练题面,holdout 逐遍读出
   贴近随机——后训练微预算内换监督也买不到逐遍推进(详见 §5.4);
   剩下未测的仍是文献量级下的版本。wikitext 适合起步不适合选型。
5. **窗口 × 遍数全扫描。** 2024 年权重复制实验穷举过 3,241 个 (i,j) 配置
   (研究篇 §1.4),loop 版的"损伤/增益热力图"还没人画;接线完成后
   小模型上近乎免费。

## 7. 复现与验收

工具脚本(carrier 导出、四组对照矩阵、门清零、噪声对照、审计、推理电池)在我的实验仓,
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
  全部配置(含对照)逐字节共用胜出模板;先杀 verifier 再谈能力。
- **语料答案风格必须匹配基座的后训练分布**:否则微调把原生 CoT 覆写成数据集风格,
  在 chat 评测上整体回归(−12.5pp);风格增益还是格式绑定的。
- **逐位契约要单 slot greedy**:多 slot 并发批处理(llama-server `--parallel`)
  有归约噪声,文本逐位不可复现(acc 稳定);契约组必须 workers=1。
- **语料太小的 bench 测的是加载时间**,不是吞吐。
- **大 PLE / 外部分片会被 offload 爆显存**:bench 加 `-ot per_layer_token_embd=CPU`。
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

机制与契约这一层不用再发明了:层访问表、恒等式、加载期校验、上游链条都在推进。
微预算检验已经闭环——0.8B 与 9B 同形,配方成分方向为正、量级不够,
正面留给文献档位的 regime。缺的就是 §6 那几块对照组——有卡(就能起步)、有耐心跑配对评测的人都值得试。
结果好坏都发;负结果的价值我这两篇已经先示范过了。

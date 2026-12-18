<a id="top"></a>

<div align="center">

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/subtlelens-logo-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/subtlelens-logo.png" />
    <img alt="SubtleLens" src="./assets/subtlelens-logo.png" width="340" />
  </picture>
</p>

<h2>Agentic Behavioral Perception with SubtleLens:<br />Evolving Harnesses for Nonverbal Shifts in Dyadic Interaction</h2>

<p>
  <a href="https://junjie-chen.info/agentic-behavioral-perception/"><img src="https://img.shields.io/badge/Project_Page-SubtleLens-163A59?style=for-the-badge" alt="Project Page" /></a>
  <a href="https://arxiv.org/pdf/2612.29005"><img src="https://img.shields.io/badge/Paper-PDF-3B74A6?style=for-the-badge" alt="Paper PDF" /></a>
  <a href="#todo"><img src="https://img.shields.io/badge/Code-Coming_Soon-D46F4D?style=for-the-badge" alt="Code Coming Soon" /></a>
  <a href="#citation"><img src="https://img.shields.io/badge/BibTeX-Cite-1D8060?style=for-the-badge" alt="BibTeX" /></a>
</p>

<p>
  <a href="#english"><strong>English</strong></a> &nbsp;·&nbsp;
  <a href="#chinese"><strong>简体中文</strong></a> &nbsp;·&nbsp;
  <a href="#video-overview"><strong>Video</strong></a> &nbsp;·&nbsp;
  <a href="#todo"><strong>TODO</strong></a> &nbsp;·&nbsp;
  <a href="#overview"><strong>Overview</strong></a> &nbsp;·&nbsp;
  <a href="#findings"><strong>Findings</strong></a> &nbsp;·&nbsp;
  <a href="#citation"><strong>Citation</strong></a>
</p>

</div>

---

<a id="video-overview"></a>

## Video Overview

<div align="center">
  <p>https://github.com/user-attachments/assets/eb7711ae-9f60-4423-a904-ceac2dc780f8</p>
  <sub>Interactive dual-camera replays and live agent trajectories are available on the <a href="https://junjie-chen.info/agentic-behavioral-perception/">Project Page</a>.</sub>
</div>

---

<a id="english"></a>

<a id="todo"></a>

## Updates & TODO

- **`[2026-12-18]`** [Project Page](https://junjie-chen.info/agentic-behavioral-perception/) and interactive agent trajectory replays are live.
- [x] [Paper (arXiv:2612.29005)](https://arxiv.org/abs/2612.29005) & Project Page
- [ ] Code

---

<a id="overview"></a>

## Overview

In face-to-face conversation, unspoken meaning often surfaces through **fleeting nonverbal shifts**: brief visual or vocal departures from a speaker's own baseline in dyadic context—for example, a silent listener's brief chuckle, slight mouth twist, and head tilt revealing quiet awkwardness behind a surface smile. Fixed-label clip classification and generic video QA evaluate isolated snippets or sparse frames, missing personal baselines and dyadic interaction.

We introduce **Agentic Behavioral Perception**, framing behavioral observation as active, context-grounded investigation over full dyadic streams:

- **DyadKit** — a synchronized multimodal extraction and query engine for inspecting dual-camera face-to-face dialogue across visual, vocal, conversational, and kinematic signal groups.
- **SubtleLens** — a controlled testbed that keeps **base LLMs and tools fixed** while evolving an external agent harness to localize and explain fleeting nonverbal shifts across paired discovery and attribution tasks.

<div align="center">
  <img src="./assets/fig1_motivation.png" width="76%" alt="Agentic Behavioral Perception Overview" />
  <p>
    <sub>
      Moving beyond isolated clip classification and sparse-frame QA, <em>Agentic Behavioral Perception</em> turns behavioral observation into active dyadic investigation: inspecting multimodal cues, comparing against personal baselines, zooming into key moments, and grounding interpretations in conversational context.
    </sub>
  </p>
</div>

<div align="center">
  <img src="./assets/fig2_tasks.png" width="100%" alt="Figure 2: Paired Tasks — End-to-End Discovery and Directed Attribution" />
  <p>
    <sub>
      <strong>Paired Tasks.</strong> <em>End-to-End Discovery</em> scans full unsegmented dialogues to locate and salience-rank fleeting shifts without timestamps; <em>Directed Attribution</em> separates visible behavior, internal state, and dyadic reason over a given window.
    </sub>
  </p>
</div>

<div align="center">
  <img src="./assets/fig3_framework.png" width="100%" alt="Figure 3: Controlled Harness Evolution and Zero-Shot Transfer Framework" />
  <p>
    <sub>
      <strong>Controlled Harness Evolution.</strong> Under strict split isolation, an external harness is evolved on a single base model using aggregate validation scores only (without exposing validation samples or traces), then frozen and evaluated zero-shot on held-out LLM families.
    </sub>
  </p>
</div>

<details>
<summary><strong>More System Views · Runtime Sandbox Workspace &amp; DyadKit Studio</strong></summary>
<br />
<div align="center">
  <img src="./assets/fig_harness_workspace.png" width="100%" alt="Runtime Sandbox Workspace Directory Layout" />
  <p><sub><strong>Runtime Sandbox Workspace.</strong> General isolated directory layout for each evaluation run, separating read-only inputs and harness files from the writable <code>files/</code> working tree and runtime-managed logs, check-script Φ verdicts, and telemetry.</sub></p>
  <br />
  <img src="./assets/fig_dyadkit_ui.png" width="90%" alt="DyadKit Studio Interface" />
  <p><sub><strong>DyadKit Studio.</strong> Interactive visualization interface for inspecting synchronized dual-camera video alongside extracted multimodal signal tracks and agent trajectories.</sub></p>
</div>
</details>

---

<a id="findings"></a>

## Five Key Findings

Rather than leaderboard hill-climbing, SubtleLens probes how cost-efficient frontier LLMs behave on a naturalistic dyadic perception task across 103 held-out test dialogues (192 shifts):

### 1. Unguided agents agree with peers, not humans
Under the base harness H<sup>(0)</sup>, across all 12 ordered cross-model peer pairs, distinct LLM families recall one another far more often than human-annotated shifts (`2.9×–4.2×` under density-matched peer references). Even when restricted to the *exact same 192 human shift windows*, cross-family attribution stays `1.7×–2.7×` above human alignment (`2.2×–6.0×` on peers' rank-1 spans), pointing to a shared cross-family perceptual prior rather than human-aligned perception.

<div align="center">
  <img src="./assets/fig4_cross_eval.png" width="100%" alt="Finding 1: Cross-Model Consensus vs Human Alignment" />
</div>

### 2. Extra signals fail to lift attribution, yet motion finds timing
Without workflow guidance, exposing all six multimodal signal groups yields no attribution gain over video frames alone (dipping across all four models). At the same time, pixel-free motion streams alone still retain `84%–90%` of video timing recall on average across the 18-grid sweep (`91%–95%` at F<sub>6</sub>), separating timing sensitivity from interpretive grounding.

<div align="center">
  <img src="./assets/fig5_signal_ablation.png" width="66%" alt="Finding 2: Multimodal Signal Ablation" />
</div>

### 3. Controlled evolution curbs overfitting and pairs guidelines with Python tools
Across 10 rounds (30 parallel candidate edits) on GPT-6 Luna, gating strictly on aggregate validation scores (without viewing validation samples or traces) rejects `28 / 30` candidates—including attribution spikes that collapsed discovery recall—and promotes H<sup>(1)</sup> and H<sup>(2)</sup>. A symmetric 2×2 ablation shows both layers are needed: concise written guidelines carry attribution, while pairing them with reusable Python detectors unlocks full-dialogue discovery across other model families (`+21.1 pp*` on GLM-5.3 Flash).

<div align="center">
  <img src="./assets/fig6_evolution_trajectory.png" width="66%" alt="Finding 3: Controlled Harness Evolution Trajectory" />
</div>

### 4. A single evolved workflow transfers zero-shot across LLM families
Evolved solely on GPT-6 Luna and frozen, H<sup>(2)</sup> transfers zero-shot to Claude Haiku 5.5, GLM-5.3 Flash, and DeepSeek-V4.1 Flash. Every transferred model clears the strongest unguided baseline on third-person attribution (`28.8%`), raises hidden first-person participant self-reports never exposed during evolution (`1.4×–2.6×`), and lifts full-dialogue discovery recall (`1.8×–3.3×`).

<div align="center">
  <img src="./assets/fig7_evolution_transfer.png" width="100%" alt="Finding 4: Zero-Shot Cross-Family Transfer" />
</div>

<details>
<summary><strong>Per-model H<sup>(0)</sup> → H<sup>(2)</sup> summary table (103 test dialogues, 192 shifts)</strong></summary>
<br />

| Model | Role | Discovery Recall F<sub>6</sub><br /><sub>H<sup>(0)</sup> → H<sup>(2)</sup></sub> | 3P Attribution S<br /><sub>H<sup>(0)</sup> → H<sup>(2)</sup></sub> | Hidden 1P Self-Report<br /><sub>H<sup>(0)</sup> → H<sup>(2)</sup></sub> |
| :--- | :---: | :---: | :---: | :---: |
| **GPT-6 Luna**<sup>†</sup> | Evolved on | `11.5%` → **`38.0%`** | `14.6%` → **`34.9%`** *(2.4×)* | `8.5%` → **`22.1%`** *(2.6×)* |
| **Claude Haiku 5.5** | Zero-shot | `12.0%` → **`26.6%`** | `10.4%` → **`33.9%`** *(3.3×)* | `8.3%` → **`18.8%`** *(2.3×)* |
| **GLM-5.3 Flash** | Zero-shot | `19.8%` → **`38.0%`** | `28.8%` → **`41.3%`** *(1.4×)* | `18.9%` → **`27.9%`** *(1.5×)* |
| **DeepSeek-V4.1 Flash** | Zero-shot | `13.5%` → **`24.5%`** | `26.4%` → **`32.1%`** *(1.2×)* | `16.7%` → **`23.2%`** *(1.4×)* |

</details>

### 5. Inspection unifies; discovery and ranking stay open
Auditing 3,540 trajectories shows other LLM families converge on the same inspection workflow: zero-shot detector adoption (`79.7%–100.0%`), baseline-to-zoom query decoupling, and two-clip visual batching (`1.93–1.98` frame clips per `look` call on discovery). Yet major challenges remain open: `62%–76%` of annotated shifts stay undetected overall, tight-budget salience ranking drops `42%–49%` of localized hits, and `27.6%–29.7%` of all 192 shifts (`32.6%–33.3%` of attribution errors) still fail in internal-state or reason inference even after the visible cue is identified.

<div align="center">
  <img src="./assets/fig8_behavioral_efficiency.png" width="66%" alt="Finding 5: Execution Audit and Open Frontiers" />
</div>

---
---

<a id="chinese"></a>

<div align="right">
  <sub><a href="#top">↑ 返回顶部</a> &nbsp;·&nbsp; <a href="#english">English</a></sub>
</div>

## 简体中文

<a id="video-overview-zh"></a>

### 视频演示

<div align="center">
  <p>https://github.com/user-attachments/assets/d4c75243-6a6d-4e82-bf38-8789361717c6</p>
  <sub>交互式双摄回放与智能体实时轨迹请访问<a href="https://junjie-chen.info/agentic-behavioral-perception/">项目主页</a>。</sub>
</div>

---

### 动态与 TODO

- **`[2026-12-18]`** [项目主页](https://junjie-chen.info/agentic-behavioral-perception/)与交互式智能体轨迹回放已上线。
- [x] [论文 (arXiv:2612.29005)](https://arxiv.org/abs/2612.29005) 与项目主页
- [ ] 开源代码

---

### 项目简介

在面对面交谈中，未说出口的情绪与意图往往通过**微妙的非言语偏移**闪现——例如沉默倾听者在短暂轻笑、微扭嘴角与轻度偏头间，于表面微笑背后流露出的尴尬。传统固定标签片段分类与通用视频问答只处理孤立片段或稀疏抽帧，难以捕捉个体基线反差与双人互动语境。

我们提出**智能体式行为感知（Agentic Behavioral Perception）**这一新任务范式，将行为观察定义为面向完整双人多模态流的主动、依托语境的调查过程：

- **DyadKit**：面向双人面对面视频的多模态同步提取与按需查询引擎，覆盖视觉、语音、轮次交互与运动学六大信号组。
- **SubtleLens**：保持**基座大模型与工具固定**，在严格数据隔离下自动演化外部智能体工作流框架（harness），通过**端到端发现（Discovery）**与**定向归因（Attribution）**配对评测对微妙非言语偏移的理解能力。

<div align="center">
  <img src="./assets/fig2_tasks.png" width="100%" alt="配对任务：端到端发现与定向归因" />
</div>

<div align="center">
  <img src="./assets/fig3_framework.png" width="100%" alt="受控框架演化与跨家族零样本迁移架构" />
</div>

<details>
<summary><strong>更多系统视图 · 运行时沙箱工作区与 DyadKit Studio</strong></summary>
<br />
<div align="center">
  <img src="./assets/fig_harness_workspace.png" width="100%" alt="运行时沙箱工作区目录结构" />
  <br /><br />
  <img src="./assets/fig_dyadkit_ui.png" width="90%" alt="DyadKit Studio 界面" />
</div>
</details>

---

### 五大核心发现

本工作关注的是定义新任务场景并系统剖析前沿模型在真实双人交互中的行为机制（基于 103 场留出测试对话、192 个偏移标注），核心发现如下：

1. **未引导的智能体彼此一致，却与人类脱节**：在基线框架 H<sup>(0)</sup> 下的 12 组有序跨模型互评中，不同大模型家族对彼此预测的召回远高于人类标注（密度匹配后为 `2.9×–4.2×`）；即便锁定完全相同的 192 个人类偏移窗口，跨家族归因一致度仍高于人机对齐 `1.7×–2.7×`（Rank-1 片段上达 `2.2×–6.0×`），反映出共享的跨模型感知先验。
2. **无引导堆砌多模态信号无助于归因，但纯运动线索可保留大部分时间定位**：直接暴露全部六大信号组并未相对纯视频提升归因表现；而在不看像素画面的情况下，纯运动流仍能在 18 格网格上保留 `84%–90%` 的视频时间召回（F<sub>6</sub> 下为 `91%–95%`）。
3. **受控演化抑制过拟合，并协同沉淀准则与 Python 工具**：在 GPT-6 Luna 上进行 10 轮共 30 个并行候选编辑时，仅凭汇总验证分数（不看验证样本与轨迹）筛除 `28 / 30` 个候选，准入 H<sup>(1)</sup> 与 H<sup>(2)</sup>。2×2 对称消融表明，简洁行为准则主导定向归因，而与可复用 Python 检测器结合才能在其他模型家族上解锁全对话发现（GLM-5.3 Flash 提升 `+21.1 pp*`）。
4. **单一演化工作流可跨模型家族零样本迁移**：仅在 GPT-6 Luna 上演化并冻结的 H<sup>(2)</sup> 可直接零样本迁移至 Claude Haiku 5.5、GLM-5.3 Flash 与 DeepSeek-V4.1 Flash，全部超越最强未引导基线（`28.8%`），同步提升第三方归因、从未参与演化的隐藏第一人称自述（`1.4×–2.6×`）以及全对话发现召回（`1.8×–3.3×`）。
   <details>
   <summary>查看各模型 H<sup>(0)</sup> → H<sup>(2)</sup> 明细表（103 场测试对话，192 个偏移）</summary>
   <br />

   | 模型 | 角色 | 发现召回 F<sub>6</sub><br /><sub>H<sup>(0)</sup> → H<sup>(2)</sup></sub> | 第三方归因 S<br /><sub>H<sup>(0)</sup> → H<sup>(2)</sup></sub> | 隐藏第一人称自述<br /><sub>H<sup>(0)</sup> → H<sup>(2)</sup></sub> |
   | :--- | :---: | :---: | :---: | :---: |
   | **GPT-6 Luna**<sup>†</sup> | 演化基座 | `11.5%` → **`38.0%`** | `14.6%` → **`34.9%`** *(2.4×)* | `8.5%` → **`22.1%`** *(2.6×)* |
   | **Claude Haiku 5.5** | 零样本迁移 | `12.0%` → **`26.6%`** | `10.4%` → **`33.9%`** *(3.3×)* | `8.3%` → **`18.8%`** *(2.3×)* |
   | **GLM-5.3 Flash** | 零样本迁移 | `19.8%` → **`38.0%`** | `28.8%` → **`41.3%`** *(1.4×)* | `18.9%` → **`27.9%`** *(1.5×)* |
   | **DeepSeek-V4.1 Flash** | 零样本迁移 | `13.5%` → **`24.5%`** | `26.4%` → **`32.1%`** *(1.2×)* | `16.7%` → **`23.2%`** *(1.4×)* |

   </details>
5. **检验流程趋同，但发现与排序仍是开放问题**：对 3,540 条轨迹的审计显示，其他模型家族均采纳相同检测器（`79.7%–100.0%`）、基线-精查查询解耦与双片段批处理（发现任务中每次 `look` 平均 `1.93–1.98` 个视频片段）；但总体仍有 `62%–76%` 的标注偏移未被检出，紧预算显著性排序会丢弃 `42%–49%` 已定位的命中，且全部 192 个样本中仍有 `27.6%–29.7%`（占归因错误的 `32.6%–33.3%`）发生在识别出外显动作之后的状态与原因推理阶段。

---

<a id="citation"></a>

## Citation

If you find this work useful in your research, please consider citing:

```bibtex
@article{chen2026subtlelens,
  title   = {Agentic Behavioral Perception with SubtleLens: Evolving Harnesses for Nonverbal Shifts in Dyadic Interaction},
  author  = {Chen, Junjie and Hao, Yanbin and Liu, Pengyu and Wang, Meng},
  journal = {arXiv preprint arXiv:2612.29005},
  year    = {2026}
}
```

<div align="center">
  <sub>Agentic Behavioral Perception · DyadKit &amp; SubtleLens &nbsp;|&nbsp; <a href="#top">↑ Top</a></sub>
</div>

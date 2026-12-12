# Shaun Wei

物理与数学研究 / 代码动画工程 / 写作

我相信一件事：**把复杂的东西讲到能被看见，是一种和把它算出来同等的本事。**

---

## 三个方向

### 1. 研究 · 物理与数学
- 带电黑洞在电磁真空中的运动与相对论修正
- 概率的结构：对称性、缺陷与投影
- 变分法与最速降线（历史与证明）

### 2. 工程 · 代码动画
**渲染器不认识故事，所有创作决定都在数据里。**

一条从剧本到成片的流水线：分镜数据（EDL）→ 纯函数渲染 → 量化质检 → 增量并行出片。

| 仓库 | 内容 |
|---|---|
| [documentary-engine](https://github.com/Shaun-wei-ly/documentary-engine) | 纪录片引擎：六层字幕 / 图形摄像机 / 五层质检 / 增量并行渲染 |
| [blackhole-gw](https://github.com/Shaun-wei-ly/blackhole-gw) | 引力波作为空间折射：位移场扭曲背景 |
| [lecture-engine](https://github.com/Shaun-wei-ly/lecture-engine) | 数学讲习渲染（KaTeX） |

### 3. 作品 · 短片与拆解
| 作品 | 时长 | 说明 |
|---|---|---|
| [The Skipped Step · EP01](https://github.com/Shaun-wei-ly/the-skipped-step) | 8:20 | 最速降线：一条曲线如何逼出变分法 |
| [Studio PROOF-FILM](https://github.com/Shaun-wei-ly/studio-proof-film) | 6:51 | 本机动画产线的完整验证 |
| [引力](https://github.com/Shaun-wei-ly/film-gravity) | 1:57 | 纯代码生成的短片 |
| [1859-2026 拆解](https://github.com/Shaun-wei-ly/1859-2026-analysis) | — | 一支 AI 纪录片的逐镜技术分析 |

---

## 方法

- **量化优先**：画面质量用指标说话（帧差 / 覆盖率 / 亮度 / 方差）
- **可复现**：每一帧都能由 `t` 算出来，改一个镜头不用重渲全片
- **物理驱动优先于手绘**：能由场和公式生成的，就不要手画

---

<sub>正在把散落在本地的工作逐步整理到这里。</sub>

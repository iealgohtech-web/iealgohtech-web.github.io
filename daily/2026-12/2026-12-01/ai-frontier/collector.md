<!-- date: 2026-12-01 -->
# AI 前沿发展 · 每日情报简报（2026-12-01）
> 主题范围：新基础大模型、原生多模态、AI智能体、世界模型、推理架构、AI开发工具、突破性AI应用Demo、论文与开源项目、推理框架、模型部署工具
> 覆盖区间：2026-11-17 ~ 2026-12-01（断档补全 15 天）

## 一、A级重要进展

| 标题 | 公开日期 | 原始URL | 一句话核心创新 | 等级·类型 |
|---|---|---|---|---|
| Gamer：通用视觉-语言-动作长时程实时游戏智能体基础模型 | 2026-11 | https://arxiv.org/abs/2611.18397 | 纯视觉键鼠控制、不依赖游戏内部 API，Streaming-vLLM 实现 20.1 倍加速、推理延迟压至 65ms | A·论文-预印本 |
| DR Pixel：页面原生深度研究智能体 | 2026-11-03 | https://arxiv-troller.com/paper/3369581 | 跳过 OCR 直接在渲染页面图像上检索推理（106 万页语料），以更少工具调用超越 OCR 基线，代码/数据/模型全公开 | A·论文-预印本 |
| S-Mind：将多视图几何内化于空间智能 | 2026-11-21 | https://research.urbancomp.dev/items/item_arxiv_2611.28649v1 | 把多视图几何先验内化进多模态大模型，使视觉观测的三维空间推理不需显式重建 | A·论文-预印本 |
| LightDecision-1：开放 System-1 动作评分模型（4B/27B） | 2026-11 | https://www.explainx.ai/blog/lightdecision-1-open-vocabulary-system-1-embodied-agent-model-guide-2026 | 单次前向对自然语言动作选项给出校准概率，MIT 许可、开放权重与 CLI | A·论文-预印本 |
| 美团 LongCat-2.5 开源（MIT 协议） | 2026-11-10 | https://www.jiemian.com/article/15317579.html | 面向长程智能体的开源模型，支持商用推理部署与二次训练无需额外授权 | A·开源 |

## 二、B级增量更新

- [论文] **Synergizing Evidence Retrieval and Utilization**（arXiv:2611.22837，11-17）：自改进的多模态科学文档推理，协同证据检索与利用。
- [论文] **ForeSeek：前瞻驱动的长视频理解**（arXiv:2611.26024，11-19）：以 foresight 推理替代纯检索驱动的视频智能体。
- [论文] **PSGAgent**（arXiv:2611.07408，11-10）：智能体推理增强 MLLM 动态视觉感知的全景场景图生成。
- **Google Gemini 4 Carbon 全量开放**（11-10）：主打复杂长周期任务与群智 Agent，已上线 GitHub Copilot。
- **Google 发布 Gemini Decision 1 / Decisions API**（11-12）：单次前向对封闭选项评分，多模态、$0.10/百万输入、延迟 150-250ms。

## 三、开源工具 / Demo / 新产品清单（仅本主题相关）

- DR Pixel：开源深度研究智能体，基准/代码/数据/训练模型全公开。
- LightDecision-1：4B/27B 双 checkpoint，MIT 许可，含运行时 CLI。
- 美团 LongCat-2.5：MIT 协议开源，面向长程智能体。

## 四、本期趋势小结

1. **短期技术走向**：本月前沿论文集中在"智能体化"——游戏智能体（Gamer）、深度研究（DR Pixel）、动作决策（LightDecision-1）纷纷以基础模型形式出现，且强调开放权重与低延迟部署。
2. **是否出现新范式苗头**：跳过 OCR 的页面原生推理（DR Pixel）与把几何先验内化进模型（S-Mind）体现同一思路——把外部工具/结构化先验"编译"进模型本身，减少推理时的工具依赖，值得跟踪。

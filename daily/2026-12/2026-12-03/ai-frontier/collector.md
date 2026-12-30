<!-- date: 2026-12-03 -->
# AI 前沿发展 · 每日情报简报（2026-12-03）
> 主题范围：新基础大模型、原生多模态、AI智能体、世界模型、推理架构、AI开发工具、突破性AI应用Demo、论文与开源项目、推理框架、模型部署工具
> 覆盖区间：2026-12-01 ~ 2026-12-03（断档补全 3 天）

## 一、A级重要进展

| 标题 | 公开日期 | 原始URL | 一句话核心创新 | 等级·类型 |
|---|---|---|---|---|
| Amazon Ergo：首个自研开放权重前沿模型 | 2026-12-01 | https://news.qq.com/rain/a/20261202A05XU500 | 1.1T 总参 / 55B 激活 / 1M 上下文，权重挂 Hugging Face，七项编程基准称美国开放权重第一 | A·官宣 |
| WeGen2：61B 原生像素空间多模态模型 | 2026-12-01 | https://theagenttimes.com/articles/ak-shares-arxiv-paper-on-61b-wegen2-pixel-space-model-c8c10f76 | 61B 总参 / 7B 激活的原生统一像素空间多模态生成模型，论文与 HF 模型同步公开 | A·论文-预印本 |
| Knowing Where Is Not Enough：搜索智能体多模态证据获取评测 | 2026-12-02 | https://arxiv.org/list/cs.AI/recent | 23 页 15 图 11 表，系统评测搜索智能体"知道去哪找"之外的证据获取能力 | A·论文-预印本 |
| Measuring Agentic Physical Reasoning | 2026-12-02 | https://arxiv.org/abs/2612.03204 | 面向 VLM 作为机器人高层规划器/低层执行器的智能体物理推理基准 | A·论文-预印本 |
| 元征 Voyag 多意图执行关系开源模型 | 2026-12-02 | https://news.qq.com/rain/a/20261202A0DRLM00 | 联合建模一次推理同时识别单条指令多意图与执行关系，论文登陆 arXiv | A·论文-预印本 |

## 二、B级增量更新

- [论文] **ViBES：预算化多模态证据选择**（arXiv:2611.39967，12-01）：面向智能体 RAG 的图像-文本记录与细粒度视觉证据选择。
- [论文] **When Is Information Seeking Enough?**（arXiv:2612.01097）：文本智能体回答视觉问题的信息搜寻停止规则。
- [论文] **Self-Evolve Safely**（12-02 简报）：用不确定性与意图对齐检测多模态 Agent"误进化"，ADAPT 框架最多降低 65 个百分点。
- [论文] **Do Models Fail to Understand Images, or Do Benchmarks Fail?**（12-02 简报）：三个 MNER 基准换随机图片几乎不影响成绩，任务设计存疑。
- **NVIDIA Nemotron 4 Super**（GTC DC，12-01）：长程 coding/企业 agent，token 吞吐最高提升 5 倍，权重 2027 初放出。
- **阶跃星辰 Step 5**（12-02）：AA 智能指数 40 分，约 600B 总参 / 27B 激活，主打 token 效率。

## 三、开源工具 / Demo / 新产品清单（仅本主题相关）

- Amazon Ergo：Hugging Face 开放权重，SGLang/vLLM 首日支持，对接 Claude Code/Codex/OpenCode/Kiro。
- WeGen2：论文 + Hugging Face 模型链接公开。
- 元征 Voyag：论文 arXiv:2611.30253 公开。

## 四、本期趋势小结

1. **短期技术走向**：云厂商自研开放权重模型登场（Amazon Ergo），打破此前开放权重由中国厂商与初创主导的格局；同时 12-02 arXiv 集中出现"智能体证据获取/物理推理/误进化"等评测与方法论文。
2. **是否出现新范式苗头**：原生像素空间统一多模态生成（WeGen2）延续"绕开 OCR/文本中间层"的思路，与上月 DR Pixel 呼应；但均处论文阶段，需独立复现。

<!-- date: 2026-12-09 -->
# AI 前沿发展 · 每日情报简报（2026-12-09）

> 主题范围：新基础大模型、原生多模态、AI智能体、世界模型、推理架构、AI开发工具、突破性AI应用Demo、论文与开源项目、推理框架、模型部署工具
> 覆盖区间：2026-12-03 ~ 2026-12-09（断档补全 6 天）

## 一、A级重要进展

| 标题 | 公开日期 | 原始URL | 一句话核心创新 | 等级·类型 |
|---|---|---|---|---|
| Amazon FAR-1：62B 机器人原生全模态基座模型 | 2026-12-04 | https://far.amazon/blog/far-1-base/ | 1B 视觉编码器 + 60B MoE 的 any-to-any 架构，文本/图像/深度/分割/动作同时作输入输出，已部署约 500 台生产机器人 | A·官宣 |
| Qwen4-35B-A3B：Qwen4 系列首个开源稀疏 MoE 模型 | 2026-12-04 | https://help.aliyun.com/zh/model-studio/qwen4-35b-a3b | 350 亿总参、每步约 30 亿激活，支持 100 万 Token 上下文与文/图/视频输入，并带深度思考模式 | A·官宣 |
| SGLang v1.0：推理框架进入稳定大版本 | 2026-12-04 | https://www.lmsys.org/blog/2026-12-04-sglang-v1 | 以兼容性为第一目标重构接口，Rust 编写的 sgl-router 成为唯一路由并做缓存感知调度，同时提供实验性 Rust 服务栈 | A·开源 |
| VLX-Decide：面向多模态智能体的 System 1 决策模型 | 2026-12-07 | https://arxiv.org/abs/2612.11416 | 用 Mixture of Readouts 在单次前向中给出候选动作概率分布，27B 版本在自建 MADI 基准上得分 85.9、领先全部 29 个基线 | A·论文-预印本 |
| Niantic Spatial Vega：物理 AI 现实世界基座模型 | 2026-12-08 | https://www.businesswire.com/news/home/20261208308807/en/Niantic-Spatial-Introduces-Vega-Its-Foundation-Model-for-Physical-AI | 前馈式把视觉与传感器数据转成度量精度的 4D 表示并定位机器，单 GPU 城市级重建较旧流水线快 500 倍以上 | A·官宣 |
| ForeAct：让自回归智能体在训练期学会前瞻 | 2026-12-08 | https://arxiv.org/abs/2612.12987 | 在动作边界挂轻量预测头做未来动作潜在预测与计划一致性约束，部署时摘除，无需测试时搜索即可缓解"动作短视" | A·论文-顶会（AAAI 2027） |

> 说明：VLX-Decide、ForeAct 为预印本/会议录用稿，其中 VLX-Decide 尚未同行评审，结论有待验证；ForeAct 已被 AAAI 2027 录用，仍建议以正式论文集版本为准。

## 二、B级增量更新

- **Omni2Vec：把全模态大模型改造成统一嵌入模型**（2026-12-06，https://arxiv.org/abs/2612.09747 ）。首个完全开放的 Omni LLM→统一嵌入框架，仅用约 300 万次公开数据训练暴露，在 MMEB-V3 的 190 个任务上总分 54.7，并公开数据配方、训练日志与中间检查点。
- **Anthropic 向测试者推送 Opus Next / Sonnet Next 检查点**（2026-12-04，https://www.testingcatalog.com/ ）。据 TestingCatalog 报道，Anthropic 将更新的 Opus Next 与 Sonnet Next 检查点开放给测试者，属于正式发布前的灰度验证。
- **Meta Muse Ember 1.1 上线 AI Gateway 免费开放**（2026-12-08，https://vercel.com/changelog/muse-ember-1-1-now-available-on-ai-gateway-for-free ）。面向高频编码与智能体子任务的小型执行模型，此前以 stealth/tinsel-alpha 代号隐身测试，12 月 15 日前免费。
- **AMD FastFlowLM 全面开源 NPU 后端**（2026-12-08，https://www.eet-china.com/mp/a544980.html ）。本地推理运行时公开引擎库、NPU 计算内核（.xclbin）与权重转换工具，并发布 flm-dev-kit，使 Ryzen AI 平台上的本地大模型推理可被第三方复用与二次开发。
- **ProSPECT：智能体任务进度跟踪与错误传播控制**（2026-12-08，https://arxiv.org/abs/2612.12854 ）。以"进度状态一致性"约束长程 LLM 智能体的自我评估，抑制单步错误在多步链路中的级联扩散。

## 三、开源工具 / Demo / 新产品清单

- **SGLang v1.0**：开源推理框架，单版本含 1,835 个 PR、418 位贡献者；新增 Kimi-K3.1-Pro、ERNIE-5.5-Flash 等 12 个模型支持，扩展寒武纪 MLU 与平头哥 SAIL PPU；提供 OpenAI 兼容、Anthropic Messages API 与 /v1/responses 路由。
- **Qwen4-35B-A3B**：开放权重（Qwen4 系列首个开源版本），vLLM 已宣布 Day-0 支持，覆盖 NVIDIA Blackwell/Hopper、AMD MI350X/MI355X 与平头哥真武 PPU。
- **FAR-1**：官方博客 + 技术报告（arXiv:2612.06623）同步公开，模型定位为通用 Physical AI 基座。
- **Omni2Vec**：代码、模型权重、训练数据、日志与中间检查点全量开放，可作为全模态检索的可复现基线。
- **AMD FastFlowLM flm-dev-kit**：包含 NPU 引擎库、计算内核与权重转换工具的本地推理开发套件。

## 四、本期趋势小结

1. **短期技术走向**：机器人与物理世界基座模型成为本周最密集的发布方向——Amazon FAR-1 与 Niantic Vega 在同一周分别从"机器人本体智能"和"空间重建与定位"两端切入，且都强调已在真实生产环境落地，而非仅停留在基准分数；推理基础设施同步进入"稳定化"阶段，SGLang v1.0 把兼容性与可预测升级置于新特性之前，说明推理框架已从性能竞赛转入工程可靠性竞赛。
2. **新范式苗头**：智能体的"决策层"正在被单独建模——VLX-Decide 用单次前向的 System 1 决策替代逐 token 生成式选择，ForeAct 则把前瞻能力压进训练期而非测试时搜索，两条路线共同指向"把推理成本从推理时前移到训练时"，若在真实长程任务上复现，可能改变智能体系统的成本结构。

<!-- date: 2026-12-21 -->
# AI 硬件 · 每日情报简报（2026-12-21）

> 主题范围：AI 专用芯片与加速器、存算一体与近存计算、光互连与 CPO、光子计算、HBM 与先进封装、Chiplet、液冷与供电、机柜级超节点
> 覆盖区间：2026-12-18 ~ 2026-12-21（断档补全 4 天）
> 说明：ai-hardware 为 v1.5 新增主题，往期（含 12-17）无 collector.md 属正常，自本期起建立采集基线。

## 一、A级重要进展

| 标题 | 公开日期 | 原始URL | 一句话核心创新 | 等级·类型 |
|---|---|---|---|---|
| NVIDIA Vera Rubin NVL72 大规模出货，6 款新芯片全量产 | 2026-12 | https://nvidianews.nvidia.com/news/nvidia-open-models-advance-frontier-for-enterprises-and-industries | 训练 MoE 模型 GPU 数量减为 Blackwell 的 1/4；推理能效 10×、成本 1/10；72 Rubin GPU + 36 Vera CPU + NVLink 6 + ConnectX-9 + BlueField-4，HBM4 22TB/s 带宽 | S·官宣（CES 2026 正式发布，12 月放量） |
| OpenAI 与 Etched 合作：AI 模型在 28 小时内写出并优化 Kimi-K3 kernel 到 97% 性能天花板 | 2026-12-18 | https://cellcog.ai/blog/openai-etched-kernel/ | Etched 的 Sohu 专用 Transformer ASIC 架构不在 OpenAI 训练数据内，但其模型从零写出 kernel 并快速优化，展示了 AI 辅助芯片软件开发的闭环能力 | A·官宣/产业合作 |
| Cerebras 推出 disaggregated inference：GPU prefill + WSE decode 分离推理 | 2026-12 | https://www.cerebras.ai/blog/cerebras-launches-disaggregated-inference | GPU 处理 prompt 预处理（prefill），Cerebras WSE 处理 token 生成（decode），两者通过高速互连协同，旨在缓解 LLM 推理端 prefill/decode 的资源不平衡 | A·官宣 |
| NVIDIA Meta 多年多代战略合作：部署数百万 Blackwell/Rubin GPU | 2026-12 | https://nvidianews.nvidia.com/news/nvidia-open-models-advance-frontier-for-enterprises-and-industries | Meta 自建超大规模数据中心，部署 NVIDIA CPU + 数百万 Blackwell/Rubin GPU + Spectrum-X 以太网，用于训练和推理全栈；NVIDIA 机密计算已用于 WhatsApp AI 功能 | A·官宣/战略合作 |

## 二、B级增量更新

- **AMD Advancing AI 2026 发布 ROCm 7 与 MI400 系列最新进展**（2026-12，https://www.amd.com/content/dam/amd/en/documents/corporate/events/advancing-ai-2026-distribution-deck.pdf ）。MI400 系列 HBM4 带宽 23.3 TB/s，较 Vera Rubin +6%，但 HPC FP64 为 288 TF，8.7× Vera Rubin。**B·官宣**。
- **NVIDIA Q4 财报：Rubin 平台出货加速，CoreWeave/Google Cloud/Azure/Oracle/Nebius 已部署**（2026-12 初，https://shattered.io/vera-rubin-nvl72-vs-gb300-nvl72-up-to-2x-no-list-price-dec-2/ ）。NVL72 出现在多家主流云厂商的公开部署列表中。**B·财报披露**。
- **Etched Sohu 芯片：台积电 N4P 流片 A0，量产推进中**（2026-12 持续，https://www.inferencechips.com/ ）。已签超 10 亿美元预订合同，首台机架级产品交付窗口期临近。**B·产业进展**。

## 三、开源工具 / Demo / 新产品清单

- **NVIDIA Dynamo 1.8.0**：开源 Rust sidecar，与 vLLM/SGLang/TensorRT-LLM 并排运行，增强可观测性与动态调度。
- **Meta + NVIDIA TorchTitan**：PyTorch 原生训练平台，针对 Vera Rubin NVL72 优化，加速 Muse Spark Open 工作流 4×。
- **Cerebras disaggregated inference**：GPU + WSE 分离推理方案已在其推理云与合作方部署。

## 四、本期趋势小结

1. **短期技术走向**：推理芯片的竞争界面从"单卡跑分"转向"系统级总拥有成本"。NVIDIA Vera Rubin NVL72 以 1/4 GPU 数量训练同规模 MoE、10× 推理能效，说明超节点架构（NVL72 机架级）正成为新的对比基准；而 Etched、Groq、Cerebras 等专用路线则在各自细分场景（Transformer 专用、低延迟、超大芯片）寻找差异化。
2. **⚠️ 新苗头：AI 辅助芯片软件开发生态闭环初现**。OpenAI × Etched 的 kernel 优化故事——AI 模型在训练数据外的专用架构上从零写 kernel 并快速收敛到 97% 性能天花板——意味着芯片公司与大模型厂之间可能形成新的开发协作模式。此前硬件软件协同依赖人工作业，现在 AI 辅助正在缩短从新硬件架构到生产级软件栈的周期。
3. **存算分离与 disaggregated 推理成共识**。Cerebras 的 GPU prefill + WSE decode 分离方案，本质上是承认 prefill 和 decode 在计算-内存访问模式上的根本性差异需要不同硬件来适配。这一方向若被更多厂商采纳，会重新定义推理集群的硬件组合方式。

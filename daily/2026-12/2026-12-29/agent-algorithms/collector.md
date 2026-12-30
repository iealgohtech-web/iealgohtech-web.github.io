<!-- date: 2026-12-29 -->
# Agent 算法科普·采集与资料核验（2026-12-29）

> 覆盖区间：2026-12-29 ~ 2026-12-29（首期建立知识基线；不是新闻时效窗口，断档天数：0）

## 本期定位

本期不是追单条融资或模型发布，而是建立“每日 Agent 算法科普”的第一块基线：Agent 的最小运行循环、模型与工具/记忆/规划/执行之间的关系，以及工程落地时必须检查的可靠性、安全、评估和训练机制。后续每期只讲透一个算法点，并把新论文、官方协议、框架变更转成可复用的“概念卡 + 实践清单”。

【本期无S/A级新闻类重要成果】：本主题的 S/A 评级对象是会影响产业判断的新事件；首期属于长期知识体系建设，不按新闻条目打分。若后续出现官方重大版本、协议变更、可复现的新算法或明确的评测突破，再按 S/A 流程写入 `collector.md` 与 `interpretation.md`。

## 独立检索与核验记录

检索日期：2026-12-29。使用本主题关键词独立检索，未复用其他九个新闻主题的 query。

- `LLM agent architecture planning memory tools evaluation survey ReAct Plan-and-Execute`：检索到 Agentic AI 综述与 LLM Agent 评测综述。它们把 Agent 拆成目标、感知/观察、记忆、推理规划、工具行动、反馈和终止等环节，并指出仅看最终成功率不足以覆盖成本、可靠性、安全和长程任务问题。
- `Model Context Protocol official specification tools resources prompts authorization 2025`：核验 MCP 2025-11-25 版规范。MCP 使用 JSON-RPC 2.0，连接 Host、Client、Server；服务端可提供 Resources、Prompts、Tools，客户端可提供 Sampling、Roots、Elicitation 等能力。规范同时强调用户同意、数据隐私、工具安全和授权边界。
- `OpenAI Agents SDK official handoffs guardrails tracing function tools 2025`：核验 OpenAI Agents SDK 官方文档。其核心原语包括带指令和工具的 Agent、Handoffs/Agents as Tools、Guardrails、Sessions、Human-in-the-loop 和 Tracing；文档也明确 Agent loop、工具调用、交接、护栏和追踪的运行方式。
- `agentic reinforcement learning tool use trajectory reward GRPO DPO survey 2025`：核验 Agentic RL 综述。工具集成推理、轨迹级奖励、步骤级奖励、信用分配、记忆管理和多智能体协作是当前训练侧的重要方向；论文中的结论应限定在其任务、奖励设计、模型规模和评测环境内，不能直接推导到所有生产系统。

## 本期采用的权威资料

1. Frontiers in Neuroinformatics，《Agentic artificial intelligence: a survey of architectures, multi-agent collaboration, evaluation and open challenges》，2026-12-11：<https://www.frontiersin.org/journals/neuroinformatics/articles/10.3389/fninf.2026.1998090/pdf>
2. arXiv，《A Survey on Evaluation of LLM-based Agents》，2025-03：<https://arxiv.org/html/2503.16416>
3. Model Context Protocol，Specification 2025-11-25：<https://modelcontextprotocol.io/specification/2025-11-25>
4. Model Context Protocol，Tools 规范：<https://modelcontextprotocol.io/specification/2025-11-25/server/tools>
5. OpenAI Agents SDK 官方文档：<https://openai.github.io/openai-agents-python/>
6. OpenAI Agents SDK，Agents 与工具调用行为：<https://openai.github.io/openai-agents-python/agents/>
7. arXiv，《The Landscape of Agentic Reinforcement Learning for LLMs: A Survey》，2025-09：<https://arxiv.org/html/2509.02547v1>
8. arXiv，《Reinforcement Learning Foundations for Deep Research Systems: A Survey》，2025-09：<https://arxiv.org/html/2509.06733v2>

## 本期未采信的内容

- 未把“某 Agent 框架已经完全自主、可靠、可替代人工”等营销表述当作事实；框架能力以官方文档、可复现实验和真实业务评测为准。
- 未引用无法核验的融资额、市场规模、模型跑分或未来发布日期。若后续写入估值与金额，按项目口径先写美元并在括号内换算人民币；未披露时写“未披露”，不估算。
- 论文中的方法名称和奖励设计可以作为算法原理资料，但不代表该方法已在所有企业环境中达到生产可用。

## 后续检索方向（知识更新，不是新闻补漏）

1. 规划与控制：ReAct、Plan-and-Execute、Reflexion、Tree of Thoughts、分层规划、状态机和可靠执行器。
2. 工具与协议：Function Calling、JSON Schema、MCP、A2A、工具发现、权限、幂等、限流和审计。
3. 记忆与检索：短期/长期/情景/语义/程序记忆、RAG、记忆压缩、记忆更新与删除、向量库和知识图谱。
4. 评测与可观测：任务成功率、工具选择准确率、参数正确率、轨迹质量、恢复率、人工干预率、token/延迟成本、回归集和红队测试。
5. 训练与优化：SFT、RLHF、DPO、GRPO/PPO、工具集成 RL、步骤奖励、轨迹信用分配、蒸馏和合成轨迹。
6. 前沿系统：代码 Agent、浏览器/GUI Agent、深度研究、计算机使用、多智能体协作、Agent 操作系统、持久执行和企业工作流。
7. 安全治理：间接提示注入、越权工具调用、数据外泄、记忆污染、供应链风险、人工审批、可解释性和责任边界。

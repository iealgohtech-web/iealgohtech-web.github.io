<!-- date: 2026-12-01 -->
# VibeCoding 与 AI 编程 · 每日情报简报（2026-12-01）
> 主题范围：AI 编程助手与代码大模型、自主编程智能体、Vibe coding 范式、AI 原生 IDE 与开发工具、低代码/无代码 AI 生成器、代码审查/测试生成/缺陷修复/重构、生成代码安全与供应链、AI 辅助 EDA 与芯片设计
> 覆盖区间：2026-11-17 ~ 2026-12-01（断档补全 15 天）

## 一、A级重要进展

| 标题 | 公开日期 | 原始URL | 一句话核心创新 | 等级·类型 |
|---|---|---|---|---|
| Cursor 推出与智能体实时语音聊天 | 2026-11 | https://hi@cursor.com/cn/changelog | 语音对话智能体、IDE/Web/iOS 全覆盖，支持锁屏 Siri 呼叫与多 worker 切换 | A·官宣 |
| Claude Code 2.1.332 新增 MCP skills | 2026-11-25 | https://agent-config.com/this-week | 新增 MCP skills、重映射 Bedrock Mantle sonnet 别名，安全修复 MCP OAuth 重定向泄露 refresh token | A·官宣 |
| Eclipse Enclave 1.0：MIT 许可的智能体沙箱 | 2026-11 | https://origotech.dev/articles/eclipse-enclave-ovhcloud-ai-summit-openai-performance-factory-gpt-live-1-1 | 在隔离容器中运行 Claude Code/Codex/OpenCode，为编码智能体提供安全沙箱 | A·开源 |
| GitHub Copilot 浏览器使用公开预览 | 2026-11-17 | https://ai-digest.fjgarciahurtado.com/topics/tooling/coding-agents | 由 Copilot CLI 驱动已登录 Chrome（/plugin → browser use） | A·官宣 |

## 二、B级增量更新

- **Codex 0.172.0 首次使用时启动可选 stdio MCP 服务器**（2026-11-30）：MCP 集成更顺滑。
- **OpenAI Codex 智能体三月内完成 1700+ 性能调查**（2026-11）：Performance Factory 实践数据。
- **VS Code Agent Host 支持窗口关闭后会话继续**（2026-10-28，往期背景）：远程/云执行 + Agent Host Protocol。
- **Copilot CLI 1.0.117 / Hermes 0.23.5 / Qwen Code 0.29.0 / OpenCode 2.4.2**（2026-11-26~28）：CLI 生态高频迭代。
- **Gemini CLI / Kiro CLI / Devin Desktop 持续更新**（2026-11-30）。

## 三、开源工具 / Demo / 新产品清单（仅本主题相关）

- Eclipse Enclave 1.0（MIT 许可智能体沙箱）。
- Copilot CLI 1.0.117、Hermes 0.23.5、Qwen Code 0.29.0、OpenCode 2.4.2。

## 四、本期趋势小结

1. **短期技术走向**：编码智能体进入"交互方式 + 安全隔离"双线创新——Cursor 语音聊天改变人机交互，Eclipse Enclave/Claude Code 安全修复回应智能体执行风险；MCP 成为工具集成事实标准。
2. **是否出现新范式苗头**：语音驱动的多 worker 协作与隔离沙箱，指向"异步智能体团队 + 可信执行环境"组合，但尚无证据表明可靠性达到自主工程级别。

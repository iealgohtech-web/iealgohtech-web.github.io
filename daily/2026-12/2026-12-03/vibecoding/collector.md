<!-- date: 2026-12-03 -->
# VibeCoding 与 AI 编程 · 每日情报简报（2026-12-03）
> 主题范围：AI 编程助手与代码大模型、自主编程智能体、Vibe coding 范式、AI 原生 IDE 与开发工具、低代码/无代码 AI 生成器、代码审查/测试生成/缺陷修复/重构、生成代码安全与供应链、AI 辅助 EDA 与芯片设计
> 覆盖区间：2026-12-01 ~ 2026-12-03（断档补全 3 天）

## 一、A级重要进展

| 标题 | 公开日期 | 原始URL | 一句话核心创新 | 等级·类型 |
|---|---|---|---|---|
| Claude Code 2.1.334/335：自动压缩窗口与 REVIEW.md | 2026-12-02~03 | https://ai-digest.fjgarciahurtado.com/digest/2026/12/2026-12-02 | 1M 上下文模型默认约 400K 触发 auto-compact（可配），/code-review 读取子目录 REVIEW.md，新增 /model 搜索 | A·官宣 |
| Codex CLI 0.173.0：hooks 失败即阻断 + MCP 共享 | 2026-12-02 | https://rosmarops.com/observatory/daily | PreToolUse 检查失败时 hooks 可阻断工具调用（fail-closed），默认共享 MCP 连接 | A·官宣 |
| Cursor 更名 Grok Build，底层重写快 3-10 倍 | 2026-12-02 | https://damodev.csdn.net/6b0f7b8940858c2d881f9689.html | SpaceX 收购 Anysphere 后整合，Agents Window 底层重写；12/7 起 @Cursor 改 @Build | A·官宣 |
| Claris FileMaker Agentic Development Kit 早期访问 | 2026-12-02 | https://appleinsider.com/articles/26/12/02/ai-coding-agents-can-now-build-update-filemaker-apps-directly | 让 Claude Code/Cursor/Codex 直接构建修改 FileMaker 业务应用，每项变更可审查 | A·官宣 |

## 二、B级增量更新

- **Claude Code Projects 向 Team/Enterprise 开放**（12-02）。
- **OpenCode 2.4.4 / 2.4.2**（12-02~03）：CLI 智能体持续迭代。
- **Gemini CLI / Codex 0.174.0-alpha.17 更新**（12-02）。
- **Anthropic 公开四篇格密码学论文 + Lean 4 形式化证明**（12-02）：由内部研究版 Claude 发现数学结论、AI 撰写形式化证明（跨主题，见 AI 前沿）。

## 三、开源工具 / Demo / 新产品清单（仅本主题相关）

- Codex CLI 0.173.0、Claude Code 2.1.334/335、OpenCode 2.4.4。
- FileMaker Agentic Development Kit（早期访问，2027 初 GA）。

## 四、本期趋势小结

1. **短期技术走向**：编码智能体竞争进入"上下文管理 + 安全护栏"深水区——auto-compact 窗口可控、hooks fail-closed、REVIEW.md 分层审查；同时 Cursor 更名 Grok Build 反映资本整合后的品牌重塑。
2. **是否出现新范式苗头**：无技术范式突破；AI 编码工具向企业业务系统（FileMaker）渗透，标志从"写代码"走向"改应用"。

<!-- date: 2026-12-03 -->
# VibeCoding 与 AI 编程 · 每日情报深度解读报告（2026-12-03）
> 前置说明：S=颠覆性范式突破；A=重要进展；B=小幅增量优化
> 覆盖区间：2026-12-01 ~ 2026-12-03（断档补全 3 天）

## 一、A级条目解读

### A级 【Claude Code 2.1.334/335：自动压缩窗口与 REVIEW.md】

🔗 https://ai-digest.fjgarciahurtado.com/digest/2026/12/2026-12-02

📖背景：1M 上下文模型普及后，自动压缩（auto-compact）触发点影响长任务连续性；代码审查缺少分层配置入口。

⚙️原理极简解读：2.1.334 在多数 1M 上下文模型上默认约 400K token 触发 auto-compact（可在 /config 或 /autocompact 调整，SDK 用 autoCompactWindow）；/code-review 读取子目录 REVIEW.md；/model 新增模型搜索；修复 worktree 与不必要压缩问题。

✅价值评估：上下文管理可控化 + 分层审查配置，直击长任务与团队协作痛点；属工程改进。

🌐行业影响与落地前景：1M 上下文时代的"压缩策略"成为工具竞争新维度。

> 注：本条为版本更新，非论文类，不追加论文深挖块。

### A级 【Codex CLI 0.173.0：hooks 失败即阻断 + MCP 共享】

🔗 https://rosmarops.com/observatory/daily

📖背景：智能体的 hooks 若"失败即放行"，安全守护形同虚设；MCP 连接重复配置成本高。

⚙️原理极简解读：0.173.0 支持 PreToolUse 检查失败时 hooks 阻断工具调用（onFailure: "block"，fail-closed），默认共享 MCP 连接；Claude Code 侧也有类似 fail-closed 行为（MCP OAuth 不再泄露 refresh token）。

✅价值评估：fail-closed 是安全护栏的关键改进，MCP 共享降低配置成本；属重要工程进展。

🌐行业影响与落地前景：安全默认值的收敛（fail-closed）有利于企业采纳。

> 注：本条为版本更新，非论文类，不追加论文深挖块。

### A级 【Cursor 更名 Grok Build，底层重写快 3-10 倍】

🔗 https://damodev.csdn.net/6b0f7b8940858c2d881f9689.html

📖背景：SpaceX 于 8/14 完成收购 Anysphere（Cursor 母公司），品牌与生态整合。

⚙️原理极简解读：Cursor 正式更名 Grok Build，Agents Window 底层重写，官方称快 3-10 倍；12/7 起 Slack/GitHub/Linear/Jira 的 @Cursor 改为 @Build。

✅价值评估：品牌整合是资本事件，性能提升为厂商口径需独立验证。

🌐行业影响与落地前景：编码工具格局重组，xAI/SpaceX 生态与 AI 编程进一步融合。

> 注：本条为品牌/产品事件，非论文类，不追加论文深挖块。

### A级 【Claris FileMaker Agentic Development Kit】

🔗 https://appleinsider.com/articles/26/12/02/ai-coding-agents-can-now-build-update-filemaker-apps-directly

📖背景：企业大量遗留业务系统（如 FileMaker）现代化改造人力成本高。

⚙️原理极简解读：Claris（Apple 旗下）12-02 开放 FileMaker Agentic Development Kit 早期访问，让 Claude Code/Cursor/Codex 直接构建与修改 FileMaker 业务应用，每项变更可审查；GA 目标 2027 初。

✅价值评估：把 AI 编码从"写代码"推向"改业务应用"，可审查设计回应风险；属早期访问阶段。

🌐行业影响与落地前景：为企业遗留系统现代化提供新路径，可能扩展到其他低代码平台。

> 注：本条为开发工具发布，非论文类，不追加论文深挖块。

## 二、B级条目一句话概括

- Claude Code Projects 向 Team/Enterprise 客户开放（12-02）。
- OpenCode 2.4.4 / 2.4.2（12-02~03）持续迭代。
- Gemini CLI / Codex 0.174.0-alpha.17 更新（12-02）。
- Anthropic 公开四篇格密码学论文 + Lean 4 形式化证明（12-02，跨主题见 AI 前沿）。

## 三、横向对比（同赛道近1~3个月）

对比上月"交互创新 + 安全隔离"，本期聚焦"上下文管理 + 安全默认值 + 业务系统渗透"：auto-compact 窗口可控、hooks fail-closed、FileMaker 开放智能体接口。Cursor 更名 Grok Build 反映资本整合。整体从"辅助写代码"走向"管理长任务 + 改业务应用"。

## 四、开源工具 & Demo解读

Codex CLI 0.173.0、Claude Code 2.1.334/335、OpenCode 2.4.4 持续迭代；FileMaker ADK 为早期访问 SDK。本期无论文类条目，未追加论文深挖块。

## 📌 本期风险提示

- 版本与功能信息来自 changelog/聚合源，细节以官方为准。
- Grok Build "快 3-10 倍"为厂商口径，需独立验证。
- FileMaker ADK 处早期访问阶段，稳定性待验证。

## 🔎 值得关注的信号

- auto-compact 可控窗口对长任务成功率的实际影响。
- AI 编码工具渗透企业业务系统（FileMaker）的采纳情况。

## 📈 趋势一句话总结

编码工具进入上下文管理与安全默认值深水区，并向企业业务系统渗透，Cursor 更名反映资本整合。

<!-- date: 2026-12-30 -->
# Agent 算法科普第 2 期采集记录：模型为什么会“说得出但程序用不了”（2026-12-30）

> 覆盖区间：2026-12-29 ~ 2026-12-30（含端点；科普栏目按知识连续性更新，不按新闻断档计分）。

## 一、检索与核验

- 检索日期：2026-12-30。
- 独立 query：`structured outputs JSON schema LLM function calling context window official documentation 2026`；另检索 Claude/OpenAI 官方文档中关于 JSON mode、strict tool use、token 与上下文限制的说明。
- 核验重点：结构化输出是否保证语义正确、JSON 合法与 Schema 合规的区别、工具调用参数与最终文本的区别、上下文窗口和有效记忆的区别。

## 二、检索到的权威资料

1. OpenAI 官方 Structured Outputs 文档说明：结构化输出只支持 JSON Schema 的一个子集；根对象不能是 `anyOf`，对象通常需要显式 `required`、`additionalProperties:false`，并可用本地 schema 校验器提前检查。
2. Anthropic 官方 Structured Outputs 文档说明：JSON 输出可通过 `output_config.format` 请求；Schema 只约束模型的直接文本输出，不约束工具调用参数、工具结果或 thinking 内容；超过 token 限制时应检查停止原因，字符串长度等部分约束仍需业务代码校验。
3. Microsoft Learn 的 Azure OpenAI Chat 参考说明：`json_schema` 比旧的 `json_object` 更适合需要固定结构的场景；`json_object` 仍要求请求消息中包含 JSON 指令，且只保证输出是合法 JSON，不保证字段结构。
4. OpenAI Function Calling 文档说明：模型返回的是“建议执行的工具调用”，真正执行、权限检查、超时控制、结果回填和终止条件仍由应用侧完成；函数参数使用 JSON Schema 描述，高风险动作不能只依赖模型自觉。

## 三、新闻类评分

【本期无S/A级新闻类重要成果】

本期没有把旧机制包装成新闻。内容属于课程地图模块 1 的基础概念卡：token、上下文、结构化输出、工具参数校验和模型能力边界。若后续官方协议、SDK 或模型上下文策略发生变化，再在“前沿更新”中补充具体版本与适用条件。

## 四、未采信内容

- 未把第三方文章中的“某模型上下文一定等于有效记忆”“温度为 0 就绝对确定”“JSON Schema 合法就代表业务正确”等说法写成事实。
- 未使用无法回到官方文档的价格、版本、发布日期或 benchmark 数字。
- 未来计划中的功能和模型发布日期不写成已上线能力。

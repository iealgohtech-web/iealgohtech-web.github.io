<!-- date: 2026-12-14 -->
# 机器人 · 每日情报简报（2026-12-14）

> 主题范围：具身智能与人形机器人、机器人操作与抓取、运动规划与导航、机器人基础模型与 VLA 策略学习、灵巧手与执行器、遥操作与数据采集、仿真到真机迁移、多机协作
> 覆盖区间：2026-12-09 ~ 2026-12-14（断档补全 5 天）
> 检索口径：仅收录 2026-12-10 ~ 2026-12-14 内的新条目，论文公开日期按 arXiv v1 提交日；已排除 2026-12-09 简报覆盖条目及窗口外旧闻。

## 一、A级重要进展

| 标题 | 公开日期 | 原始URL | 一句话核心创新 | 等级·类型 |
|---|---|---|---|---|
| Live Imitation：机器人从开机到学会新任务只需数十分钟 [cite:1] | 2026-12-10 | https://arxiv.org/abs/2612.16126 | 将梯度更新与人工接管采集并发执行、每次策略查询都加载最新权重，从随机初始化出发无需离线示教或预训练；9 项真机双臂任务中 7 项在 17-40 分钟达 88-100% 成功率，相同时长下较既有在线模仿/RL 高 12-25 个百分点（论文自报） | S·论文-预印本（尚未同行评审，结论有待验证） |
| PLAMI：冻结 VLA + 通用智能体的长程操作闭环 [cite:2][cite:3] | 2026-12-11 | https://arxiv.org/abs/2612.19034 | 智能体负责规划、监测与干预，VLA 专注高效运动执行；通过结构化执行报告和紧凑视觉摘要诊断失败，仅在必要时直接控制，RoboCasa365 成功率提高 16.7 个百分点、推理成本较基础工具智能体降低 3.6 倍（论文自报） | S·论文-预印本（尚未同行评审，结论有待验证） |
| RePract：把真实装配失败转化为下一轮仿真练习 [cite:4][cite:5] | 2026-12-11 | https://arxiv.org/abs/2612.18043 | 用激光检测识别视觉易漏的倾斜/未就位，将真实失败记录用于筛选可复现故障的仿真模型，再由编码智能体迭代恢复程序并自适应分配练习；Isaac Sim→MuJoCo 六项任务成功率 71.7% 对最强基线 52.3%，真机单轮练习后两项分别 8/10、10/10（论文自报） | A·论文-预印本（尚未同行评审，结论有待验证） |
| Lento 1.0：最小完备接口让开源机器人智能体进入亚秒级闭环 [cite:6][cite:7] | 2026-12-11 | https://arxiv.org/abs/2612.18627 | 提出 Agent-Robot Interface 的倒 U 型偏置-方差规律，以最小完备接口和 6.6k 纯仿真闭环轨迹 SFT 训练 Qwen3.8-27B，无 RL、无真机数据；配合 RUAInfer 实现网络耗时剔除后的真机端到端 0.89 秒延迟，较 GPT-6 Astra 快逾 10 倍（论文自报） | A·论文-预印本（尚未同行评审，结论有待验证） |
| Equations, Not Networks：LLM 从单段视频写出可微机器人动力学 [cite:8] | 2026-12-10 | https://arxiv.org/abs/2612.16265 | 让 LLM 将短视频观察写成紧凑方程代码，再用少量目标轨迹辨识物理常数，并在该可微代理模型中训练 RL 或运行采样规划；6 项仿真运动/操作任务达到真实物理仿真训练控制器相近分数，目标环境交互步数减少 16,521-65,132 倍（论文自报，尚未真机验证） | A·论文-预印本（尚未同行评审，结论有待验证） |
| 宇树 RobotSkills：把人形机器人任务封装成 Agent 可调用技能 [cite:9][cite:10] | 2026-12-11 | https://github.com/unitreerobotics/unitree_robotskills | Apache-2.0 开源官方技能库，每项技能由 SKILL.md 与相关工具代码构成，接入 Codex、Claude Code 等 Agent 后无需逐任务采集数据或训练模型即可执行；首发支持 R1-D、R1-7a、G1-D，发布时含 10 项技能/8 类任务，但尚无标准化成功率 | A·产业官宣/开源 |

## 二、B级增量更新

- [论文-预印本，尚未同行评审] **MIRACLE：跨本体、无动作示教的模仿学习基准**（arXiv:2612.16936，2026-12-10）[cite:11]：用不同控制接口的目标本体共享无动作示教，并系统改变交互需求与初始状态偏移；600 次 Franka 真机试验中，仿真得分 1.00 的检查点在物体交互任务上的真机得分仅 0.00-0.70，暴露 sim-to-real 评估断层。https://arxiv.org/abs/2612.16936
- [论文-预印本，尚未同行评审] **REVEAL：在手操作中由智能体主动寻找可读视角**（arXiv:2612.16866，2026-12-10）[cite:12]：智能体决定物体转向与观察时长，本地抗遮挡位姿策略保持稳定持握；6 个仿真物体平均成功率 70.4% 对最强基线 44.2%，4 个真实物体试验成功率 87.5% 对 66.25%（论文自报）。https://arxiv.org/abs/2612.16866
- [开源-全身遥操作] **宇树 UnifoLM Decoupled WBT**（2026-12-10）[cite:13]：面向 29 自由度 G1 的解耦全身遥操作控制器，下肢与腰部由 RL 策略控制、双臂接收外部关节指令，支持 x86_64/ARM64 部署及 unitree_mujoco 仿真，降低全身示教采集的工程量。https://aigc.news/events/unitreerobotics-unifolm-decoupled-wbt-new-open-source-repository-2026-12-10-e98fa2f3/
- [产业-媒体，未获官方确认] **Tesla Optimus 被报道将在 12 月进行产线压力测试**（2026-12-12）[cite:14]：报道援引非官方消息称，弗里蒙特周产量约 1,000 台，计划在 12 月第三、四周短时提升至 2,000-2,500 台，产品仍仅内部使用；特斯拉未确认该数字，应视作产线信号而非订单或交付证据。https://www.ainvest.com/news/teslas-optimus-sprint-2-500-robots-a-week-none-for-sale-2612/

## 三、开源工具 / Demo / 新产品清单

- **Live Imitation**：开放训练、在线更新与真机学习代码；项目页提供九项双臂任务演示。代码：https://github.com/Aneeshers/live-imitation/tree/master ；项目页：https://aneeshers.github.io/live-imitation/
- **PLAMI**：开放 Plan–Monitor–Intervene 框架代码，项目页给出 13 种工具、消融与 UR5 真机视频。代码：https://github.com/sarapieri/plami ；项目页：https://www.di.ens.fr/willow/research/plami/
- **Lento 1.0 / RUAInfer**：论文声明开放模型权重与推理执行系统；论文标注的项目与代码入口如下，权重许可证及外部复现仍需核对。项目页：https://lento-1.github.io/ ；代码：https://github.com/RLinf/RPent
- **宇树 RobotSkills**：Apache-2.0 官方技能库，支持多种多模态模型和 Agent 框架，技能可整库克隆或单项获取。https://github.com/unitreerobotics/unitree_robotskills
- **MIRACLE**：开放跨本体无动作示教基准及配套仿真/真机评测代码。https://github.com/Alonso94/MIRACLE ；https://github.com/Alonso94/Alfa-d
- **宇树 UnifoLM Decoupled WBT**：开放 G1 29-DoF 解耦全身遥操作栈，包含站立行走、转向、蹲伏、腰部控制与边走边抓等 Demo。https://github.com/unitreerobotics/unifolm-decoupled-wbt
- **RePract**：项目页已提供六类精密装配的跨仿真与真机结果、恢复技能视频及限制说明；截至本次核实标注「Code soon」，尚不能按已开源计。https://repract.github.io/

## 四、本期趋势小结

1. **短期技术走向**：优化目标正从「离线样本效率」转向「部署后的墙钟时间与闭环恢复」。Live Imitation 把训练推进到执行现场，PLAMI 让智能体只在冻结 VLA 失败时介入，RePract 则把真实失败直接变成下一轮仿真练习；三者共同说明，执行反馈本身正在成为最有价值的数据与调度信号。
2. **是否出现新范式苗头**：机器人系统的竞争界面从单一端到端策略扩展到「Agent—技能—控制原语」分层。Lento 用最小完备 ARI 约束模型学习空间，PLAMI 用结构化执行反馈连接通用 Agent 与 VLA，RobotSkills 用 SKILL.md + 工具代码形成可分发生态；这条路线更利于复用与审计，但也把接口完备性、安全权限和失败语义变成新的关键瓶颈。
3. **仿真仍需要真实世界锚定**：RePract 用激光检测筛选能复现真实故障的仿真，Equations, Not Networks 直接让 LLM 生成可微方程，MIRACLE 则用「仿真满分、真机零分」提醒基准断层。仿真效率依然重要，但论文分数必须与真实接触、标定和干预成本一起解读。

## Sources

- [cite:1] [Live Imitation: Robot Learning in Minutes](https://arxiv.org/abs/2612.16126)
- [cite:2] [PLAMI: Efficient Robot Agents for Long-Horizon Manipulation](https://arxiv.org/abs/2612.19034)
- [cite:3] [PLAMI 项目页](https://www.di.ens.fr/willow/research/plami/)
- [cite:4] [Practice to Recover, Learn to Practice（RePract）](https://arxiv.org/abs/2612.18043)
- [cite:5] [RePract 项目页](https://repract.github.io/)
- [cite:6] [Lento 1.0](https://arxiv.org/abs/2612.18627)
- [cite:7] [Lento 1.0 真机延迟与开放权重的二级核验](https://mlq.ai/news/lento-10-open-robot-agent-hits-089s-latency-on-real-hardware/)
- [cite:8] [Equations, Not Networks](https://arxiv.org/abs/2612.16265v1)
- [cite:9] [Unitree RobotSkills 官方仓库](https://github.com/unitreerobotics/unitree_robotskills)
- [cite:10] [Unitree RobotSkills 发布信息核验](https://pandaily.com/unitree-robotskills-open-source-robot-skill-library)
- [cite:11] [MIRACLE](https://arxiv.org/abs/2612.16936)
- [cite:12] [REVEAL](https://arxiv.org/abs/2612.16866)
- [cite:13] [UnifoLM Decoupled WBT 发布核验](https://aigc.news/events/unitreerobotics-unifolm-decoupled-wbt-new-open-source-repository-2026-12-10-e98fa2f3/)
- [cite:14] [Tesla Optimus 12 月产线压力测试报道](https://www.ainvest.com/news/teslas-optimus-sprint-2-500-robots-a-week-none-for-sale-2612/)

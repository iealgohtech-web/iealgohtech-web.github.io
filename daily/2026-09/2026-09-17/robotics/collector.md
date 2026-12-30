<!-- date: 2026-09-17 -->
# 机器人 · 每日情报简报（2026-09-17）
> 主题范围：具身智能与人形机器人、机器人操作与抓取、运动规划与导航、机器人基础模型与 VLA 策略学习、灵巧手与执行器、遥操作与数据采集、仿真到真机迁移、多机协作
> 覆盖区间：最近 24 小时

## 一、A级重要进展

### 1. ResSafe: Learning Safety Filtering with Residual Reinforcement Learning for Humanoids
- 公开日期：2026-09-15
- URL：https://arxiv.org/abs/2609.15988
- 一句话核心创新：提出基于残差强化学习的人形机器人安全过滤方法，让在复杂环境中训练的 VLA 策略在遇到潜在碰撞时自动切换到保守模式
- 等级：A（重要进展）
- 备注：arXiv 预印本，尚未同行评审。第一作者 Gechen Qu 来自 UCSD Koushil Sreenath + Claire Tomlin 组，是人形安全控制方向的顶流团队

### 2. MessyMem: Learning-from-Doing Memory for Mobile Manipulation（CoRL 2026）
- 公开日期：2026-09-15
- URL：https://arxiv.org/abs/2609.15976
- 一句话核心创新：提出移动操作场景下"边做边学"的记忆机制，让机器人在非结构化环境中自主积累操作经验并迁移到新任务
- 等级：A（重要进展）
- 备注：已被 CoRL 2026 录用，项目页 messymem.github.io。移动操作是当前具身智能落地的核心场景之一

### 3. Beyond Single-Axis Testing: Paired Evaluation of Compound Robustness in VLA Policies
- 公开日期：2026-09-15
- URL：https://arxiv.org/abs/2609.15940
- 一句话核心创新：指出当前 VLA 鲁棒性测试局限于单一扰动维度（如光照变化），提出"成对评估"范式同时检验多种扰动组合下的真实可靠性
- 等级：A（重要进展）
- 备注：arXiv 预印本，尚未同行评审。来自东京大学团队，直击当前 VLA 评估方法论的一个普遍盲区

### 4. UDAV: Uncertainty-Driven Adaptive VLM Waypoint Planner
- 公开日期：2026-09-16（arXiv 新提交）
- URL：https://arxiv.org/abs/2609.16368
- 一句话核心创新：提出由不确定性驱动的自适应 VLM 航点规划器，在机器人导航中根据环境复杂度动态调整规划粒度
- 等级：A（重要进展）
- 备注：arXiv 预印本，尚未同行评审

## 二、B级增量更新

### 5. Touch2Trace: Tactile-Driven Imitation Learning for Dexterous Cable Tracing（CoRL 2026）
- 公开日期：2026-09-15
- URL：https://arxiv.org/abs/2609.15921
- 一句话核心创新：用触觉驱动的模仿学习实现灵巧线缆追踪操作，解决软体物体操作中的视觉-触觉融合问题
- 等级：B（增量更新）
- 备注：已被 CoRL 2026 录用

### 6. SlipSense: Multimodal Tactile Learning for Generalized Slip Detection
- 公开日期：2026-09-15
- URL：https://arxiv.org/abs/2609.15910
- 一句话核心创新：多模态触觉学习框架实现低延迟、泛化性强的滑移检测，面向灵巧抓取场景
- 等级：B（增量更新）

### 7. Air-Ground Collaborative Vision-and-Language Navigation
- 公开日期：2026-09-15
- URL：https://arxiv.org/abs/2609.03483
- 一句话核心创新：通过共享鸟瞰图实现空地多机协作视觉语言导航
- 等级：B（增量更新）

### 8. GRAVA: Grounded Reasoning-to-Action Representation for Autonomous Driving
- 公开日期：2026-09-16（arXiv 新提交）
- URL：https://arxiv.org/abs/2609.15169
- 一句话核心创新：为自动驾驶提出从推理到动作的 grounded representation，附代码开源
- 等级：B（增量更新）

### 9. Chain-SLAM: Globally Consistent Backend for Multi-Session LiDAR SLAM（IROS 2026）
- 公开日期：2026-09
- URL：https://arxiv.org/abs/2609.13xxx
- 一句话核心创新：提出链式回环约束实现多会话 LiDAR SLAM 的全局一致后端
- 等级：B（增量更新）
- 备注：已被 IROS 2026 录用

### 10. Agility Robotics 人形机器人安全行为更新
- 公开日期：2026-09
- URL：https://vqv.me/s/
- 一句话核心创新：Agility 推出能自动停下并下蹲以避免伤害人类同事的人形机器人行为模式
- 等级：B（增量更新）

## 三、开源工具 / Demo / 新产品清单

| 名称 | 类型 | URL | 简述 |
|---|---|---|---|
| NVIDIA OSMO | 物理 AI 编排器 | https://github.com/NVIDIA/OSMO | 开源 YAML 驱动的物理 AI 流水线编排器，统一训练集群/仿真/边缘环境 |
| NVIDIA Isaac Sim + OSMO 工作流 | 教程 | https://developer.nvidia.com/blog/build-synthetic-data-pipelines-to-train-smarter-robots-with-nvidia-isaac-sim-and-osmo/ | 端到端合成数据生成流水线，含 MobilityGen、Cosmos Transfer 集成 |
| REAL-I Challenge @ICRA 2026 经验论文 | 论文 | https://arxiv.org/abs/2609.13679 | 固定数据预算下 VLA 训练策略对比，含仿真+真机评估+双臂人形平台决赛 |
| Nori Robotics (YC S26) | 硬件 | https://www.norirobotics.com/ | 低成本人形机器人开发平台（201 pts on HN） |
| Hebbian Robotics (YC S26) | 工具 | https://github.com/Hebbian-Robotics/hflow | 可扩展机器人数据流水线构建工具 |

## 四、本期趋势小结

1. **短期技术走向判断**：机器人安全正从"后处理过滤"转向"策略端内建"——ResSafe 的残差 RL 安全过滤 + Agility 的主动下蹲避让，两条路线并行推进 VLA 在真实环境中的安全部署。VLA 评估方法论也在升级，Beyond Single-Axis Testing 揭示了当前多扰动组合测试的缺失。

2. **是否出现新范式苗头**：OSMO 的 YAML 统一编排思路值得关注——如果能成为物理 AI 领域的"Kubernetes for Robotics"，将大幅降低从合成数据到真机部署的门槛，可能成为具身智能落地的关键基础设施。

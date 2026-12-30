<!-- date: 2026-12-14 -->
# 机器视觉 · 每日情报简报（2026-12-14）

> 主题范围：检测/分割/跟踪、3D 重建与 NeRF/3DGS、位姿估计、SLAM 与视觉里程计、深度估计、事件相机、视觉基础模型与开放词汇、世界模型
> 覆盖区间：2026-12-09 ~ 2026-12-14（断档补全 5 天）
> 检索口径：仅收录 arXiv v1 提交日期或官方公开日期在 2026-12-10 ~ 2026-12-14 内、且未出现在 2026-12-09 简报的新条目；日期以原始论文页 Submission history 为准，指标均为作者自报。

## ⚠️ S级紧急告警【范式候选：世界模型从像素 rollout 走向共享可编辑状态】

| 标题 | 公开日期 | 原始URL | 一句话核心创新 | 等级·类型 |
|---|---|---|---|---|
| DONK：带生成式世界状态的多人世界模型 | 2026-12-10 | https://arxiv.org/abs/2612.17162 | 将多视角视频与显式实体状态放入同一扩散网络联合去噪，再通过共享状态蒸馏实现单步实时生成，使状态读取/编辑能同步传导到所有玩家视角 | S·论文-预印本（未同行评审）[cite:1] |

**为何列为 S：** DONK 同时击中多智能体世界模型的三个断点——跨视角共享物理状态、动作后果一致性、长时实时交互；四人 Rocket League 上兼顾视觉质量、控制、跨视角一致性和一分钟 rollout，并在 Counter-Strike 2 上验证迁移，且论文页声明代码与权重公开。S 级表示“高潜力范式候选”，不代表已被独立复现。

## 一、A级重要进展

| 标题 | 公开日期 | 原始URL | 一句话核心创新 | 等级·类型 |
|---|---|---|---|---|
| ArcheOne-3D：开放场景任意 3D 目标指令定位 | 2026-12-11 | https://arxiv.org/abs/2612.19038 | 以 3D 原生 MLLM 直接从图像与自然语言指令输出结构化 3D 框，可选融合深度，并用 858K 图像、469 万 3D 框和 850 万指令对覆盖七类指令任务 | A·论文-预印本（未同行评审）[cite:2] |
| Echo-RoboWorld：作为通用机器人数据平台的动作条件视频世界模型 | 2026-12-11 | https://arxiv.org/abs/2612.18985 | 将同步末端执行器目标投影到头相机视图引导双臂视频生成，保留原始命令动作与来源审计信息，把同一世界模型用于预训练数据和任务微调数据 | A·论文-预印本（未同行评审）[cite:3] |
| ReMemSplat：基于 Token 记忆检索的长序列流式前馈 3DGS | 2026-12-10 | https://arxiv.org/abs/2612.17335 | 通过高斯空间记忆渲染与 Token 记忆检索，只在未观测或重建不足区域初始化查询，并回写受当前块影响的旧 Token，减少重复高斯和块间相互破坏 | A·论文-预印本（未同行评审）[cite:4] |
| MAGE：用“意外标尺”进行智能体化度量几何估计 | 2026-12-10 | https://arxiv.org/abs/2612.17342 | 让智能体自动识别已知尺寸的物体、检索其物理尺寸分布并把相对几何转成度量深度，从 230 万视频片段构建 10 万帧真实世界度量数据 | A·论文-预印本（未同行评审）[cite:5] |
| Volume Pose Transformer：歧义感知的体素对应 6D 位姿估计 | 2026-12-10 | https://arxiv.org/abs/2612.16380 | 在 3D 生成模型潜特征构成的物体体空间上回归“体素到像素”对应，并用多个参考视角对应场分别表达对称/遮挡造成的多解，再由可见掩码选择 | A·论文-预印本（未同行评审）[cite:6] |
| Unlocking 3D in Video DiTs：SfM 监督的相机适配器 | 2026-12-10 | https://arxiv.org/abs/2612.16999 | 在冻结的 13 亿参数视频 DiT 中仅训练 2.7% 参数，以相机注意力适配器和 SIFT/对极几何验证的稀疏对应损失，把隐含 3D 先验显式转化为可控新视图 | A·论文-CVPR 2026 OpenSUN3D Workshop [cite:7] |
| Dash3R：面向野外行车记录仪视频的视觉里程计与无真值评测 | 2026-12-11 | https://arxiv.org/abs/2612.18840 | 在位姿标注驾驶数据与 2400 万无标注行车片段上联合训练，以 DINOv3 特征上的潜动作世界建模提供自监督，并用轨迹重投影误差评测无真值网络视频 | A·论文-预印本（未同行评审）[cite:8] |
| PaDO：稀疏检测与稠密占据协同的 3D 全景驾驶理解 | 2026-12-10 | https://arxiv.org/abs/2612.16394 | 让检测查询与占据查询在查询层双向更新，并借可学习交互 Token 回写图像特征，再以检测—占据对齐损失统一物体级与体素级监督 | A·论文-AAAI 2027 [cite:9] |

## 二、B级增量更新

- **PersistentMem：长时视频世界模型的持续 3D 记忆**（2026-12-10，https://arxiv.org/abs/2612.16990 ）——通过几何对齐维护持久 RGB-D 记忆，并为后续视频生成重建 3D 几何，重点缓解长 rollout 后重返旧场景时的空间一致性衰减；摘要未给出关键定量提升。B·论文-预印本（未同行评审）。[cite:10]
- **AntiUAV3D：野外单目 3D 无人机检测大规模基准**（2026-12-11，https://arxiv.org/abs/2612.18553 ）——提供 154,480 真实帧与 60 万仿真帧的 3D 框，并提出旋转感知深度模块，真实测试集 3D AP 提升 9.83 点、定位误差降低 1.91 m；价值主要在数据与专用几何改进。B·论文-AAAI 2027。[cite:11]
- **RayCal：从野外视频标定任意相机的通用射线模型**（2026-12-10，https://arxiv.org/abs/2612.16551 ）——无标定靶联合优化连续像素—射线映射、位姿和 3D 路标，通过渐进重跟踪与迭代轨迹准入让匹配和标定互相纠错，复杂畸变下平均角误差最低 0.02°。B·论文-预印本（未同行评审）。[cite:12]
- **LiveSpace：流式空间智能的在线空间记忆与实时推理**（2026-12-11，https://arxiv.org/abs/2612.18693 ）——训练-free 地增量维护 3D 物体实例、空间历史和相机轨迹，查询时按“规划—检索—回答”组合时间窗口与空间记忆，在固定输入预算下优于均匀抽帧；摘要未披露具体准确率。B·论文-预印本（未同行评审）。[cite:13]
- **UMT-DD：可靠性引导异构教师蒸馏的夜间单目深度估计**（2026-12-10，https://arxiv.org/abs/2612.16974 ）——按教师置信度、有效性与分歧选择监督方式，并结合早期光照适配和参考帧几何约束；nuScenes-Night AbsRel 0.1884，部署仍为单帧模型。B·论文-预印本（未同行评审）。[cite:14]
- **MOD-ISP：模块化、开放、可微的 17 级图像信号处理器**（2026-12-11，https://arxiv.org/abs/2612.18891 ）——以 PyTorch 实现 DNG 兼容、GPU 高吞吐 ISP，可独立渲染也可嵌入训练环，在目标显示空间直接监督 RAW 恢复并支持在线增广；属于重要基础设施而非新感知范式。B·论文-预印本（未同行评审）。[cite:15]

## 三、开源工具 / Demo / 数据集清单

- **DONK**：代码 https://github.com/Enderfga/DONK ；权重 https://huggingface.co/Enderfga/DONK ；项目页 https://enderfga.cn/DONK （论文页声明）。
- **ArcheOne-3D**：代码 https://github.com/ArcheOne-AI/ArcheOne-3D （论文页声明）。
- **MOD-ISP**：代码与 Demo https://modisp.github.io/ ，论文给出 `pip install modisp`。
- **ReMemSplat**：项目页 https://cvlab-kaist.github.io/ReMemSplat/ （是否含可运行代码需进入仓库进一步确认）。
- **MAGE**：项目页 https://guangzhaohe.com/mage （数据集是否开放及许可需继续核验）。
- **Volume Pose Transformer**：项目页 https://wiserzhou.github.io/vpt-project-page/ 。
- **Echo-RoboWorld**：项目页 https://waynejin0918.github.io/echo-roboworld-page/ （论文未在摘要中声明代码/权重开放）。
- **Dash3R-Bench**：论文声明发布 clips、真值轨迹、预计算 tracks 与评测代码，原始入口 https://arxiv.org/abs/2612.18840 。
- **RayCal / LiveSpace**：项目页分别为 https://ray-cal.github.io/ 与 https://youngbeomyoo.github.io/LiveSpace/ 。
- **PaDO / AntiUAV3D / PersistentMem / UMT-DD**：本次核验的 arXiv 条目未明确给出公开代码链接。

## 四、本期趋势小结

1. **世界模型的竞争点从“画面像不像”转向“状态是否可读写、可审计、可持续”。** DONK 把实体状态与多视角视频联合生成并允许编辑，PersistentMem 用 RGB-D 维持空间连续性，Echo-RoboWorld 则保留命令动作与来源信息；三者分别对应可编辑物理状态、持久空间记忆、机器人数据治理。[cite:1][cite:3][cite:10]
2. **基础模型正在成为几何数据引擎，而不只是特征提取器。** MAGE 用智能体把互联网物体尺寸转为度量深度监督，Dash3R 用 DINOv3 潜动作世界建模消化无标注行车视频，视频 DiT 相机适配器则把生成模型隐含的 3D 先验显式化；这条线与 Atlas 的“视图即世界表示”相呼应，但本期更强调可标定、可评测的几何约束。[cite:5][cite:7][cite:8]
3. **长序列与在线化成为 3D 表征的共同压力测试。** ReMemSplat 针对流式 3DGS 的重复与块间干扰，LiveSpace 针对流式问答的历史压缩，Dash3R 针对无仪器网络视频；共同方向是有选择地保留、检索和更新，而非把全部历史重新送入模型。[cite:4][cite:8][cite:13]
4. **开放指令 3D 理解与专用几何并未合流为单一方案。** ArcheOne-3D 走通用 MLLM 指令接口，VPT、PaDO、AntiUAV3D 则分别把多解对应、检测—占据对齐、旋转—深度关系写进结构；短期更可能是通用接口加上任务相关几何归纳偏置。[cite:2][cite:6][cite:9][cite:11]

## Sources

- [cite:1] [DONK: Multiplayer World Models with Generative World State](https://arxiv.org/abs/2612.17162)
- [cite:2] [ArcheOne-3D: Grounding Any 3D Object in the Wild](https://arxiv.org/abs/2612.19038)
- [cite:3] [Action-Conditioned Video World Model as a Generalist Robotic Data Platform](https://arxiv.org/abs/2612.18985)
- [cite:4] [Feed-Forward Long Sequence Streaming 3D Gaussian Splatting with Token Memory Retrieval](https://arxiv.org/abs/2612.17335)
- [cite:5] [MAGE: Metric Agentic Geometry Estimation using Accidental Rulers](https://arxiv.org/abs/2612.17342)
- [cite:6] [Volume Pose Transformer: Ambiguity-Aware Volumetric Correspondence for 6D Pose Estimation](https://arxiv.org/abs/2612.16380)
- [cite:7] [Unlocking 3D in Video DiTs: Camera Adapters with SfM Supervision](https://arxiv.org/abs/2612.16999)
- [cite:8] [Dash3R: Learning and Evaluating In-the-wild Dashcam Odometry](https://arxiv.org/abs/2612.18840)
- [cite:9] [PaDO: Bridging Sparse Detection and Dense Occupancy for 3D Panoptic Driving Scene Understanding](https://arxiv.org/abs/2612.16394)
- [cite:10] [PersistentMem: Continual 3D Memory for Long-Horizon Video World Models](https://arxiv.org/abs/2612.16990)
- [cite:11] [AntiUAV3D: A Large-Scale Benchmark for Monocular 3D UAV Detection in the Wild](https://arxiv.org/abs/2612.18553)
- [cite:12] [RayCal: Calibrating Generic Ray Models for Any Camera from Video in the Wild](https://arxiv.org/abs/2612.16551)
- [cite:13] [LiveSpace: Online Spatial Memory and Real-Time Reasoning for Streaming Spatial Intelligence](https://arxiv.org/abs/2612.18693)
- [cite:14] [UMT-DD: Reliability-Guided Heterogeneous Teacher Distillation for Nighttime Monocular Depth Estimation](https://arxiv.org/abs/2612.16974)
- [cite:15] [MOD-ISP: A Modular, Open, and Differentiable Image Signal Processor](https://arxiv.org/abs/2612.18891)

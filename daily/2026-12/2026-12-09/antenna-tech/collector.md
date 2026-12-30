<!-- date: 2026-12-09 -->
# 天线与电磁技术 · 每日情报简报（2026-12-09）

> 主题范围：5G/6G 基站与终端天线、毫米波/太赫兹天线、智能超表面（RIS/IRS）、可重构天线、超材料与光子晶体、柔性/可穿戴天线、MIMO 与 Massive MIMO、波束赋形与相控阵、电磁仿真与优化、射频前端与天线协同设计、卫星通信天线、车载天线
> 覆盖区间：2026-12-03 ~ 2026-12-09（断档补全 6 天）

## 一、A级重要进展

| 标题 | 公开日期 | 原始URL | 一句话核心创新 | 等级·类型 |
|---|---|---|---|---|
| From Reconfigurable Intelligent Surfaces to Reconfigurable Holographic Surfaces: A Comprehensive Survey for Future Wireless Networks | 2026-12-08 | https://arxiv.org/abs/2612.12230 | 首篇系统梳理 RIS 到可重构全息超表面（RHS）演进的综述/教程，并给出 STAR/IOS、有源 RIS、超对角 RIS、堆叠智能超表面、动态超表面天线、共形可变形表面、流体/可移动/夹持天线等形态的统一分类学 | A·论文-预印本（尚未同行评审，结论有待验证） |
| Reconfigurable Beam-Steering Antenna Enabled by a Plasma Metasurface | 2026-12-04 | https://arxiv.org/abs/2612.07789 | 用等离子体管作为可调超原子构建透射式相位梯度孔径，在 10 GHz 实测实现连续双向波束扫描，实测增益约 8–10 dBi，且无需半导体调谐器件 | A·论文-预印本（尚未同行评审，结论有待验证） |
| Phased Array Antenna enabled Beamsteering in Full-Chain FR3 Testbed | 2026-12-07 | https://arxiv.org/abs/2612.10792 | 搭建 10 GHz FR3 全链路收发试验台，自研 1×4 微带贴片阵配合四通道波束赋形器，完成 OTA 16-QAM OFDM 实时波束切换，EVM 9.5–10% | A·论文-预印本（尚未同行评审，结论有待验证） |
| etisalat UAE 350 Gbps sub-terahertz beyond-6G demonstration | 2026-12-07 | https://enmobile.prnasia.com/releases/apac/etisalat-uae-reaches-a-new-milestone-with-350-gbps-sub-terahertz-beyond-6g-demonstration-doubling-last-year-s-achievement-with-khalifa-university-nyu-abu-dhabi-keysight-technologies-and-virginia-diodes-559506.shtml | 在 285 GHz H 波段用双极化并行两路数据流，单链路实现 350 Gbps 空口速率，较去年 145 Gbps 翻倍 | A·官宣 |
| 智能可编程超表面无线能量与信息协同传输理论及方法（西电李龙团队，2026 年度中国通信学会自然科学一等奖） | 2026-12-08 | http://www.cnr.cn/sxpd/dqzs/20261208/t20261208_527896870.shtml | 提出智能可编程超表面的电磁-信息空间联合调控理论，研制国际首套有源放大智能超表面能信同传验证系统，实现"感知-决策-通信-供能"一体化协同传输 | A·官宣 |
| 星载灵活波束通信天线系统关键技术与应用（西电贾永涛团队，2026 年度中国通信学会科技进步一等奖） | 2026-12-08 | http://www.cnr.cn/sxpd/dqzs/20261208/t20261208_527896870.shtml | 突破星载天线灵活波束高通量广域覆盖调控、受限载荷高集成设计与极端环境可靠性，形成自主知识产权体系并应用于北斗、天通、卫星互联网等工程 | A·官宣 |

## 二、B级增量更新

- **Learned Beam Refinement for Full-Duplex Wireless Communication Systems**（2026-12-08，arXiv:2612.12723）：用少量标量自干扰探测测量驱动闭环局部波束细化，Transformer 神经过程代理 + 上分位探测 + 相关性校准早停，避免显式估计高维自干扰信道；28 GHz 相控阵实测数据仿真中，100 时隙服务区间、625 个候选波束对平均仅探测约 11 次，达到 86.7% 中位归一化有效和频谱效率（半双工的 1.59 倍）。https://arxiv.org/abs/2612.12723
- **Morphing-Triggered Two-Timescale Hybrid Beamforming for Flexible Intelligent Metasurfaces**（2026-12-06，arXiv:2612.09690，已被 IEEE Communications Letters 接收）：把柔性智能超表面的形变开销（机械延迟 + CSI 重获取）纳入触发判据，提出形状条件 RF 码本 + 快速数字预编码 + 开销感知触发的两时间尺度控制器；3000 条配对轨迹上 20 km/h 时较固定周期调度增益 0.164 bit/s/Hz（95% CI [0.150, 0.178]）。https://arxiv.org/abs/2612.09690
- **Engineering spatial dispersion in aperiodic metagratings for extremely wide-angle absorption**（2026-12-08，arXiv:2612.13216）：不抑制而是主动工程化空间色散，通过非周期颗粒极化率分布引入电磁非局域性，用仅约 1/10 自由空间波长的无源超光栅实现 TE/TM 双极化超宽角高效吸收，并有实验验证。https://arxiv.org/abs/2612.13216
- **Design and Optimization of a Wearable Microstrip Patch Antenna Using ANN-Assisted Harris Hawks Optimization**（2026-12-06，Electronics 2026, 15(23), 5741）：以 HFSS 数据训练前馈 ANN 代理，结合哈里斯鹰算法优化牛仔布柔性基板（εr=1.7, tanδ=0.024）开槽贴片与 DGS；单天线实测增益 5.66 dBi、S11 −20.72 dB、带宽 80 MHz，1×2 阵增益 10.07 dBi、带宽 170 MHz。https://www.mdpi.com/2079-9292/15/23/5741
- **Federated Learning Strategies for Scalable Distributed Beamforming in LEO Satellite Networks**（2026-12-07，arXiv:2612.11023）：针对低轨卫星难以获取可靠瞬时 CSI 的问题，研究用联邦学习支撑可扩展的分布式波束成形设计。https://arxiv.org/abs/2612.11023

## 三、开源工具 / Demo / 新产品清单

- **etisalat UAE × Khalifa University × NYU Abu Dhabi × Keysight × VDI：285 GHz 双极化 350 Gbps 空口演示**（GITEX GLOBAL 2026 现场，2026-12-07）：面向 beyond-6G 的 sub-THz 超容量层，展示双极化单系统承载两路独立数据流；属系统级 Demo，非开源。https://enmobile.prnasia.com/releases/apac/etisalat-uae-reaches-a-new-milestone-with-350-gbps-sub-terahertz-beyond-6g-demonstration-doubling-last-year-s-achievement-with-khalifa-university-nyu-abu-dhabi-keysight-technologies-and-virginia-diodes-559506.shtml
- **10 GHz FR3 全链路波束赋形试验台**（arXiv:2612.10792）：自研 Rogers RO3003 微带贴片阵 + 商用变频/波束赋形模块组成的收发链路，可作 FR3 原型验证参考；论文未提供公开代码或硬件工程文件。https://arxiv.org/abs/2612.10792
- 本期未检索到本主题相关的开源代码仓库或开源仿真工具正式发布。

## 四、本期趋势小结

1. **短期技术走向**：RIS 研究正从"墙面反射面"向收发机内部的孔径形态迁移——RHS、堆叠智能超表面、动态超表面天线被纳入统一分类；同时调谐机理出现"去半导体化"探索（等离子体管替代 PIN/变容管），系统侧则是 FR3 全链路试验台与 sub-THz 双极化 350 Gbps 演示同步推进，工程验证节奏明显快于往年。
2. **是否出现新范式苗头**：出现弱信号而非成熟范式——"把超表面做成天线本体（RHS/DMA）"与"用气体放电等离子体做可重构相位梯度"两条路线都指向"用物理机制替代器件堆叠"，但均处预印本/实验室阶段，尚无标准化或量产证据。

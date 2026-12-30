<!-- date: 2026-09-14 -->
# 视皮层BCI与医学AI · 每日情报简报（2026-09-14）

> 主题范围：皮层视觉假体、视皮层映射、神经外科穿刺规划、医学多模态AI、MRI灰质建模、Benson14/pRF映射
> 时效说明：本期覆盖 arXiv / bioRxiv / OpenReview / GitHub 及同行评审期刊。条目已核对公开日期，标注日期为来源公开时间。

---

## 一、A级重要进展

- **ReVision Implant：首例短期临床试验预计 2026年10月启动**
  URL: https://glance.eyesoneyecare.com/stories/2026-03-16/revision-implant-secures-fda-breakthrough-device-designation-for-visual-cortical-prosthesis/
  URL2: https://insidebci.com/news/2026-05-27-revision-implant-4-million-seed-occular-cortical-vision-prosthesis/
  一句话创新：枕叶皮层视觉假体 Occular 已获 FDA 突破性设备认定并完成 €4M 超募种子轮，**首例短期临床试验预计 2026 年 10 月启动**。
  等级：A（赛道出现带明确时间表的临床转化节点，且距今仅约一个月）

- **GEM-pRF：GPU 加速的 pRF 映射软件（开源）**
  URL: https://gemprf.github.io/
  一句话创新：面向大规模 fMRI 分析的独立、即插即用群体感受野（pRF）映射软件，通过 GPU 加速生成高精度视网膜拓扑图。
  等级：A（视皮层映射工具链的开源化与可扩展性进展；相关方法论文 Mittal et al., 2025）

- **Nature Eye：超高场 MRI 视网膜拓扑映射的稳健性与可重复性**（2026-06）
  URL: https://www.nature.com/articles/s41433-026-04523-z
  一句话创新：数据表明基于超高场 MRI 的初级视觉皮层视网膜拓扑映射具有高度可重复性。
  等级：A（为个体级 pRF 映射的方法学可靠性提供了同行评审证据）

---

## 二、B级增量更新

- **bioRxiv：计算仿真复现 in vivo 群体感受野估计**（2026-07-14）
  URL: https://www.biorxiv.org/content/10.64898/2026.07.14.738461v1.full.pdf
  一句话：以 V1 的实测 pRF 估计为基准，用计算仿真复现其响应特性，连接模型与实测。
  等级：B（预印本，尚未同行评审）

- **bioRxiv：混合刺激 fMRI 范式设计与验证**（2026-07-20）
  URL: https://www.biorxiv.org/content/10.64898/2026.07.20.739334v1
  一句话：系统操纵刺激参数以改善个体级 pRF 参数的稳定性。
  等级：B（预印本，尚未同行评审）

- **Frontiers：联邦多模态深度学习框架**（2026-03）
  URL: https://www.frontiersin.org/journals/artificial-intelligence/articles/10.3389/frai.2026.1754000/full
  一句话：面向多中心医学影像的多模态深度学习框架，数据不出域即可联合训练。
  等级：B（与医学多模态AI方向相关）

---

## 三、开源工具 / Demo / 新产品清单

- **GEM-pRF**（GPU 加速 pRF / 视网膜拓扑映射软件）：https://gemprf.github.io/

---

## 四、本期趋势小结（视皮层BCI与医学AI）

1. **短期技术走向**：皮层视觉假体从"科研样机"进入带明确时间表的临床准备期（首例短期试验预计 10 月），产业化节奏明显加快；工具侧则出现 GPU 加速的 pRF 映射软件与超高场 MRI 可重复性证据，**映射精度与可靠性正在被当作可测量指标来建设**。
2. **新范式苗头**：本期未见范式级颠覆。值得关注的是"功能映射（pRF/视网膜拓扑）结果的可重复性"开始成为独立研究议题，这将直接影响假体刺激参数设计的可复现性。

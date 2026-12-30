<!-- date: 2026-12-01 -->
# 机器视觉 · 每日情报简报（2026-12-01）
> 主题范围：目标检测/分割/跟踪、3D 重建与 NeRF/3D 高斯泼溅、位姿估计与标定、工业视觉质检、SLAM 与视觉里程计、深度估计、事件相机、视觉基础模型与开放词汇识别
> 覆盖区间：2026-11-17 ~ 2026-12-01（断档补全 15 天）

## 一、A级重要进展

| 标题 | 公开日期 | 原始URL | 一句话核心创新 | 等级·类型 |
|---|---|---|---|---|
| ArgsWorld：自回归扩散统一 3DGS 重建/生成/外推 | 2026-11 | https://arxiv.deeppaper.ai/papers/2611.28792v1 | 自回归扩散直接输出显式 3DGS，提出 3D Self-Forcing Distillation 在生成历史上训练 | A·论文-预印本 |
| HDR-GS：高动态范围新视角合成快 1000 倍 | 2026-11-20 | https://www.ai.jp.net/topic/3d-reconstruction?lang=sc | 双动态范围高斯点云 + 并行可微光栅化，替代慢速 NeRF 管线 | A·论文-预印本 |
| GUSH3R：动态人与静态场景统一 3DGS 单次重建 | 2026-11-11 | https://arxivlens.com/zh/paper/2607.05243-zh-1794645356 | 单目视频前馈同时重建动态人类与静态场景为 3DGS，实时光真实感渲染（WACV 2027 录用） | A·论文-顶会 |
| OccSplat：遮挡感知高斯增密驾驶场景重建 | 2026-11 | https://news.micker.com.cn/items/b4nnafdz6iczi5r7q5q6m0x4s | 用遮挡图识别无高斯支撑区域并补全新高斯原语，直接补几何而非补像素，nuScenes 领先 | A·论文-预印本 |
| OCLDA-GS：对象中心局部形变感知流式 3DGS | 2026-11-17 | https://news.chathome.org/news/oclda-gs-object-centric-local-deformation-aware-gaussian-streaming-J7wjKY34 | 按对象重分配锚点高斯 + 对象级刚体变换校正局部形变，同预算下 PSNR 优于 Instant Gaussian Stream | A·论文-预印本 |

## 二、B级增量更新

- [论文] **SplatAnything 深度解读**（GSNorm，11-05）：高斯间距归一化让前馈 3DGS 跨任意场景，AlphaLab 分析其训练坐标设计与证据边界。
- [论文] **ReTouchGS / Cross3DGS / X-Gaussian / NIRJALA / RAPID / OctreeSplat / AbacusGS / CiGS**（11月）：3DGS 在色彩增强、跨 GPU 训练、X 光/水下/偏振/热成像等方向的批量进展。
- **DepthGS**（IEEE TPAMI）：深度引导 + 自适应正则的高质量曲面重建。

## 三、开源工具 / Demo / 新产品清单（仅本主题相关）

- GUSH3R：项目页 abkeito.github.io/gush3r-page/，WACV 2027 录用。
- 其余多为 arXiv 论文，部分附项目页。

## 四、本期趋势小结

1. **短期技术走向**：3DGS 论文呈"场景专项化"爆发——驾驶（OccSplat）、动态人（GUSH3R）、流式视频（OCLDA-GS）、HDR（HDR-GS）、统一生成（ArgsWorld）各有突破，效率与真实感同步提升。
2. **是否出现新范式苗头**：ArgsWorld 用自回归扩散统一重建/生成/外推，指向"生成式 3D 世界模型"的通用框架；但均为论文自报结果，需独立复现。

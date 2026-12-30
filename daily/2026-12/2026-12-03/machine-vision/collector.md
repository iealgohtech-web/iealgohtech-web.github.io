<!-- date: 2026-12-03 -->
# 机器视觉 · 每日情报简报（2026-12-03）
> 主题范围：目标检测/分割/跟踪、3D 重建与 NeRF/3D 高斯泼溅、位姿估计与标定、工业视觉质检、SLAM 与视觉里程计、深度估计、事件相机、视觉基础模型与开放词汇识别
> 覆盖区间：2026-12-01 ~ 2026-12-03（断档补全 3 天）

## 一、A级重要进展

| 标题 | 公开日期 | 原始URL | 一句话核心创新 | 等级·类型 |
|---|---|---|---|---|
| EcoLGS：经济型语言高斯泼溅用于 3D 语义理解 | 2026-12-02 | https://arxiv.org/abs/2612.03828 | 在压缩 RGB 高斯表示上构建语义特征，降低开放词汇 3D 交互的存储与计算成本 | A·论文-预印本 |
| CalibGS：校准式选择性几何补全 | 2026-12-02 | https://arxiv.org/abs/2612.03163 | 针对 3DGS 在无纹理/稀疏视角下因 SfM 初始化失败的问题，做有校准的几何补全 | A·论文-预印本 |
| PGGR-Splat：可微偏振引导的前馈高斯几何精修 | 2026-12-02 | https://arxiv-troller.com/paper/3409588 | 用偏振互补几何线索修正反射/无纹理表面被"合理渲染"掩盖的几何误差 | A·论文-预印本 |
| GIFSplat：生成先验引导的迭代前馈 3DGS | 2026-12 | https://github.com/EvergardenRJ/Paper/raw/refs/heads/main/docs/CVPR2026/3d_vision/gifsplat_generative_prior-guided_iterative_feed-forward_3d_gaussian_splatting_fr.md | 多步纯前向残差精修 + 冻结扩散模型增强差，DTU 上提升超 2dB，秒级推理无需位姿 | A·论文-顶会 |
| MAPo：动态高斯运动感知时间分区 | 2026-12 | https://github.com/zhaoyang97/Paper-Notes/raw/refs/heads/main/docs/CVPR2026/3d_vision/mapo_motion-aware_partitioning_of_deformable_3d_gaussian_splatting_for_high-fide.md | 按动态分数递归二分高动态高斯并分配独立形变网络，N3DV PSNR 30.79→31.33 且算力持平 | A·论文-顶会 |
| GaussianDWM：3D 高斯驾驶世界模型 | 2026-12 | https://m0rtzz.github.io/paper-notes/CVPR2026/autonomous_driving/gaussiandwm_3d_gaussian_driving_world_model_for_unified_scene_understanding_and_ | 语言增强 3D 高斯作为统一场景表征，任务感知采样输出 3D token 喂给 LLM，统一理解与多模态生成 | A·论文-顶会 |

## 二、B级增量更新

- [论文] **Geometry beneath the Waves**（SIGGRAPH Asia 2026 Posters）：稀疏视角水下 3DGS 的稠密先验。
- [论文] **Toroidal Surface Priors for Compact 3DGS**（SIGGRAPH Asia 2026）：环面表面先验压缩高斯。
- [论文] **PerturbGS**：通过相机扰动实现快速可扩展高斯泼溅，在 Mip-NeRF 360/Deep Blending 上评测。
- [论文] **VO₂ 可重构太赫兹超表面**（Optics Express）：Airy 波束生成与 OAM 复用（交叉主题）。

## 三、开源工具 / Demo / 新产品清单（仅本主题相关）

- GaussianDWM：代码 github.com/dtc111111/GaussianDWM。
- GIFSplat / MAPo：CVPR 2026 论文与解读公开。

## 四、本期趋势小结

1. **短期技术走向**：12-02 arXiv 集中出现 3DGS"退化场景专项"新作（无纹理 CalibGS、反射 PGGR-Splat、语义存储 EcoLGS），CVPR 2026 的 GIFSplat/MAPo/GaussianDWM 则展示"生成先验 + 时间分区 + 语言增强"三条主线。
2. **是否出现新范式苗头**：用语言增强 3D 高斯作为世界模型统一表征（GaussianDWM）与上月 ArgsWorld 呼应，3DGS 作为"世界模型中间表示"的地位进一步巩固；均为论文结果需复现。

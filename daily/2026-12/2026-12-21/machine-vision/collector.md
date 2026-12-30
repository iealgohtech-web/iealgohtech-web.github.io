<!-- date: 2026-12-21 -->
# 机器视觉 · 每日情报简报（2026-12-21）

> 主题范围：检测分割跟踪、3D 重建与 NeRF/高斯泼溅、位姿估计标定、SLAM 与视觉里程计、深度估计、事件相机、视觉基础模型
> 覆盖区间：2026-12-18 ~ 2026-12-21（断档补全 4 天）

## 一、A级重要进展

| 标题 | 公开日期 | 原始URL | 一句话核心创新 | 等级·类型 |
|---|---|---|---|---|
| Atlas：帧级自回归扩散统一 3D 重建与生成 | 2026-12-18 | https://arxiv.org/abs/2612.24283 | 将重建（输入约束强）与生成（无约束）统一为帧级自回归扩散过程，跨多种输入形式与输出目标共享同一模型家族，解决了重建与生成长期分裂的问题 | A·论文-预印本（未同行评审） |
| Orderbench：跨多模态/世界模型/具身 AI 的统一时序因果推理基准 | 2026-12-18 | https://arxiv.org/abs/2612.24283 | 识别时序排序为三类模型家族的自然交集：MLLM 做帧排序、VLA 做任务进度估计、世界模型做未来帧预测；4,000 事件序列覆盖 Daily Life 与 Robot 两领域 | A·论文-预印本（未同行评审） |
| SLAM3R-V2：视频转精确 3D 地图，缓解长期轨迹漂移 | 2026-12 | https://opennieuws.be/nieuws/nieuwe-slam3r-v2-technologie-verbetert-globale-consistentie-bij-3d/ | 在 RGB 视频输入下产出全局一致的 3D 重建，针对性解决长期累计误差导致地图扭曲；这不是新论文发布而是 V2 版本开源与社区关注度提升 | A·开源/工程进展 |

## 二、B级增量更新

- [论文-预印本] **EventGS-SLAM：事件引导的 RGB-D 高斯泼溅 SLAM**（2026-12，https://arxiv.org/abs/2612.06921 ）。用事件相机重建亮度作为共享结构观测，Gaussian mapping 解耦亮度与色度监督，适应运动模糊与低光照；但事件相机硬件普及率仍有限。**B·论文-预印本**。
- [论文-预印本] **EventNeuS：单事件相机自监督 3D 网格重建**（2026-12，https://www.computer.org/csdl/proceedings-article/3dv/2026/731200a073/ ）。首次将 3D SDF + density field 学习与事件流监督结合，脱离 RGB 依赖但分辨率天花板仍需实测。**B·论文-预印本**。
- [论文-预印本] **GEMOR-GS：全局外参校准+在线重定位的高斯 SLAM**（2026-11，https://arxiv.org/abs/2611.13528 ）。解决高斯地图几何精度与可重入性问题，为机器人感知与决策提供更好的外观基础。**B·论文-预印本**。
- [开源 Demo] **LichtFeld Studio：免费开源 3D Gaussian Splatting 训练编辑导出工具**（2026-12，https://podcasts.apple.com/us/podcast/free-gaussian-splatting-software-can-open-source-win/id1878399775 ）。Janusch Patas（MrNeRF）开发，代表开源 3DGS 工具链正在补齐。**B·开源**。

## 三、开源工具 / Demo / 新产品清单

- **SLAM3R-V2**：开源仓库在 GitHub，提供 RGB 视频输入→全局一致 3D 重建的完整 pipeline。
- **LichtFeld Studio**：免费开源 3DGS 应用，支持训练、编辑与导出高斯泼溅文件。
- **EventGS-SLAM**：代码公开于 GitHub，需要 RGB-D + 事件相机硬件。

## 四、本期趋势小结

1. **短期技术走向**：3D 重建与生成的边界正在被 Atlas 这类帧级自回归扩散模型抹平。此前 NeRF/3DGS 专注重建、视频生成专注补帧，两者技术栈分离；Atlas 将两者统一为同一过程的不同约束——这意味着机器视觉的"重建"和世界模型的"生成"可能收敛到一个模型家族。
2. **评估体系升级**：Orderbench 首次把多模态 VLM、世界模型、具身 VLA 放在同一时序因果基准下评测，提醒业界：视觉能力不是孤立指标，必须放在"时间因果链"中检验。这与 12-14 简报中 DONK、JoLI 等工作呼应——评测正在从单帧/单任务走向跨任务统一。
3. **高斯泼溅生态成熟**：EventGS-SLAM、GEMOR-GS、LichtFeld Studio 等开源工具链密集出现，说明 3DGS 正在从论文 toy problem 变成可用的工程基础设施；但事件相机+RGB-D 的硬件组合仍限制了普及度。

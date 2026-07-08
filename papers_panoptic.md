# 全景分割（Panoptic Segmentation）论文清单

> 共 20 篇，涵盖经典奠基论文 + 近3年SOTA（2024-2026）
> 包含图像分割和视频分割两个方向

## 经典奠基论文（2019-2023）

| # | 标题 | 年份 | 会议/期刊 | 核心方法 | 数据类型 | GitHub | 训练代码 | 主要数据集 |
|---|------|------|-----------|----------|----------|--------|----------|------------|
| 1 | Panoptic Feature Pyramid Networks (Panoptic FPN) | 2019 | CVPR | 基于FPN融合语义分割和实例分割，全景分割开山之作 | 图像 | [detectron2](https://github.com/facebookresearch/detectron2) | ✅ | COCO, Cityscapes |
| 2 | Panoptic Segmentation | 2019 | CVPR | 提出全景分割任务定义和PQ指标 | 图像 | - | - | COCO Panoptic |
| 3 | MaskFormer: Per-Pixel Classification is Not All You Need for Semantic Segmentation | 2021 | NeurIPS | 提出mask classification范式，统一语义/实例/全景分割 | 图像 | [maskformer](https://github.com/facebookresearch/maskformer) | ✅ | ADE20K, COCO, Cityscapes |
| 4 | Masked-Attention Mask Transformer (Mask2Former) | 2022 | CVPR | masked attention机制的Transformer，通用图像分割SOTA | 图像 | [Mask2Former](https://github.com/facebookresearch/Mask2Former) | ✅ | COCO, ADE20K, Cityscapes |
| 5 | Panoptic SegFormer: Delving Deeper into Panoptic Segmentation with Transformers | 2022 | CVPR | Transformer-based全景分割，things和stuff解耦设计 | 图像 | [PanopticSegFormer](https://github.com/zhiqi-li/Panoptic-SegFormer) | ✅ | COCO, Cityscapes |
| 6 | kMaX-DeepLab: k-means Mask Transformer | 2023 | CVPR | 将k-means聚类思想融入mask transformer | 图像 | [kMaX-DeepLab](https://github.com/google-research/deeplab2) | ✅ | COCO, Cityscapes |
| 7 | OneFormer: One Transformer to Rule Universal Image Segmentation | 2023 | CVPR | 单模型统一语义/实例/全景分割，query-conditioned机制 | 图像 | [OneFormer](https://github.com/SHI-Labs/OneFormer) | ✅ | COCO, Cityscapes, ADE20K |
| 8 | Mask DINO: Towards A Unified Transformer-based Framework for Detection and Segmentation | 2023 | CVPR | 统一检测与分割的DINO-based架构 | 图像 | [MaskDINO](https://github.com/IDEA-Research/MaskDINO) | ✅ | COCO |
| 9 | Segment Anything (SAM) | 2023 | ICCV | 基础模型，可提示的零样本分割 | 图像 | [segment-anything](https://github.com/facebookresearch/segment-anything) | ✅ | SA-1B |
| 10 | Video Panoptic Segmentation (VPSNet) | 2020 | CVPR | 首次提出视频全景分割任务和VPQ指标 | 视频 | [VPSNet](https://github.com/mcahny/vps) | ✅ | Cityscapes-VPS, VIPER |
| 11 | Video Mask2Former | 2022 | CVPR | Mask2Former扩展到视频，统一视频分割 | 视频 | [Mask2Former](https://github.com/facebookresearch/Mask2Former) | ✅ | YouTube-VIS, Cityscapes-VPS |

## 近3年SOTA论文（2024-2026）

| # | 标题 | 年份 | 会议/期刊 | 核心方法 | 数据类型 | GitHub | 训练代码 | 主要数据集 |
|---|------|------|-----------|----------|----------|--------|----------|------------|
| 12 | Segment Anything Model 2 (SAM 2) | 2024 | arXiv | 视频分割基础模型，memory机制实现流式视频分割 | 图像+视频 | [sam2](https://github.com/facebookresearch/sam2) | ✅ | SA-V, SA-1B |
| 13 | ECLIPSE: Efficient Continual Learning in Panoptic Segmentation with Visual Prompt Tuning | 2024 | CVPR | 持续学习全景分割，仅训练1.3%参数 | 图像 | [ECLIPSE](https://github.com/clovaai/ECLIPSE) | ✅ | ADE20K |
| 14 | A Simple Latent Diffusion Approach for Panoptic Segmentation | 2024 | ECCV | 潜扩散模型用于全景分割，简化架构 | 图像 | - | - | COCO |
| 15 | Scene-Centric Unsupervised Panoptic Segmentation (CUPS) | 2025 | CVPR | 无监督全景分割，运动+深度线索生成伪标签 | 图像 | [cups](https://visinf.github.io/cups) | ✅ | Cityscapes, KITTI |
| 16 | PanSt3R: Multi-view Consistent Panoptic Segmentation | 2025 | ICCV | 多视角一致的3D全景分割 | 图像 | - | - | - |
| 17 | FC-CLIP: Fast-Converging Open-Vocabulary Segmentation | 2024 | ICLR | 单阶段开放词汇分割，快速收敛 | 图像 | [FC-CLIP](https://github.com/bytedance/fc-clip) | ✅ | ADE20K, COCO |
| 18 | SegGPT: Towards Segmenting Everything In Context | 2024 | ICLR | 上下文学习的通用分割模型 | 图像 | [SegGPT](https://github.com/baaivision/Painter) | ✅ | 多数据集联合 |
| 19 | DVIS: Decoupled Video Instance Segmentation | 2023 | ICCV | 解耦视频实例分割，分割-跟踪-细化三阶段 | 视频 | [DVIS](https://github.com/zhang-tao-whu/DVIS) | ✅ | YouTube-VIS, VSPW |
| 20 | Grounded SAM 2: Ground and Track Anything | 2024 | arXiv | 结合Grounding DINO和SAM2的开放世界视频分割与跟踪 | 视频 | [Grounded-SAM-2](https://github.com/IDEA-Research/Grounded-SAM-2) | ✅ | SA-V, COCO |

---

## 技术趋势总结

1. **架构统一化**: Mask2Former → OneFormer → Mask DINO，单一模型统一分割任务
2. **基础模型兴起**: SAM/SAM2 实现零样本分割，改变范式
3. **开放词汇**: FC-CLIP、OpenSeeD 等突破闭集限制
4. **视频分割**: 从图像级扩展到视频级（VPSNet → DVIS → SAM2）
5. **训练效率**: 持续学习(ECLIPSE)、少样本学习、自监督方法涌现
6. **扩散模型**: 潜扩散等生成式方法开始应用于分割任务

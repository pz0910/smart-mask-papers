# 实例分割（Instance Segmentation）论文清单

> 共 20 篇，涵盖经典奠基论文 + 近3年SOTA（2024-2026）
> 包含图像分割和视频分割两个方向

## 经典奠基论文（2017-2023）

| # | 标题 | 年份 | 会议/期刊 | 核心方法 | 数据类型 | GitHub | 训练代码 | 主要数据集 |
|---|------|------|-----------|----------|----------|--------|----------|------------|
| 1 | Mask R-CNN | 2017 | ICCV | 两阶段实例分割开山之作，RoI Align + mask分支 | 图像 | [maskrcnn-benchmark](https://github.com/facebookresearch/maskrcnn-benchmark) | ✅ | COCO |
| 2 | YOLACT: Real-time Instance Segmentation | 2019 | ICCV | 实时实例分割，原型掩码线性组合 | 图像 | [yolact](https://github.com/dbolya/yolact) | ✅ | COCO |
| 3 | SOLOv2: Dynamic and Fast Instance Segmentation | 2020 | NeurIPS | 无anchor/无proposal，动态卷积实例分割 | 图像 | [AdelaiDet](https://github.com/aim-uofa/AdelaiDet) | ✅ | COCO |
| 4 | CondInst: Instance Segmentation with Conditional Convolution | 2020 | ICCV | 条件卷积动态生成实例掩码 | 图像 | [AdelaiDet](https://github.com/aim-uofa/AdelaiDet) | ✅ | COCO |
| 5 | QueryInst: Instances as Queries | 2021 | ICCV | 查询式实例分割，端到端Transformer | 图像 | [QueryInst](https://github.com/hustvl/QueryInst) | ✅ | COCO |
| 6 | Mask2Former: Masked-Attention Mask Transformer | 2022 | CVPR | 通用图像分割架构，统一语义/实例/全景 | 图像 | [Mask2Former](https://github.com/facebookresearch/Mask2Former) | ✅ | COCO, LVIS |
| 7 | OneFormer: One Transformer to Rule Universal Image Segmentation | 2023 | CVPR | 单模型统一分割，task-conditioned query | 图像 | [OneFormer](https://github.com/SHI-Labs/OneFormer) | ✅ | COCO, Cityscapes |
| 8 | Mask DINO: Towards A Unified Transformer-based Framework | 2023 | CVPR | 统一DINO检测器与分割，联合训练 | 图像 | [MaskDINO](https://github.com/IDEA-Research/MaskDINO) | ✅ | COCO |
| 9 | Segment Anything (SAM) | 2023 | ICCV | 可提示分割基础模型，promptable segmentation | 图像 | [segment-anything](https://github.com/facebookresearch/segment-anything) | ✅ | SA-1B |
| 10 | MaskTrack R-CNN: Video Instance Segmentation | 2019 | ICCV | 首次提出视频实例分割（VIS）任务，Mask R-CNN + 跟踪 | 视频 | [MaskTrack-RCNN](https://github.com/youtubevos/MaskTrackRCNN) | ✅ | YouTube-VIS |
| 11 | Propose-Reduce: Video Instance Segmentation | 2021 | ICCV | 候选生成+降低框架的视频实例分割 | 视频 | - | - | YouTube-VIS |

## 近3年SOTA论文（2024-2026）

| # | 标题 | 年份 | 会议/期刊 | 核心方法 | 数据类型 | GitHub | 训练代码 | 主要数据集 |
|---|------|------|-----------|----------|----------|--------|----------|------------|
| 12 | Segment Anything Model 2 (SAM 2) | 2024 | arXiv | 视频分割基础模型，流式memory注意力机制 | 图像+视频 | [sam2](https://github.com/facebookresearch/sam2) | ✅ | SA-V, SA-1B |
| 13 | InstMove: Instance Motion for Object-centric Video Segmentation | 2023 | CVPR | 实例运动建模，物理先验辅助视频实例分割 | 视频 | [InstMove](https://github.com/wjn922/InstMove) | ✅ | YouTube-VIS, BDD100K |
| 14 | DVIS: Decoupled Video Instance Segmentation | 2023 | ICCV | 分割-跟踪-细化三阶段解耦架构 | 视频 | [DVIS](https://github.com/zhang-tao-whu/DVIS) | ✅ | YouTube-VIS |
| 15 | DVIS++: Improved Decoupled Framework for Universal Video Segmentation | 2024 | CVPR | DVIS增强版，引入Online和Referring能力 | 视频 | [DVIS-Plus](https://github.com/zhang-tao-whu/DVIS-Plus) | ✅ | YouTube-VIS, VSPW |
| 16 | S⁴M: Boosting Semi-Supervised Instance Segmentation with SAM | 2025 | ICCV | 半监督实例分割+SAM结合 | 图像 | - | - | COCO |
| 17 | PM-VIS: High-Performance Box-Supervised Video Instance Segmentation | 2024 | arXiv | 框监督视频实例分割，降低标注成本 | 视频 | [PM-VIS](https://github.com/hustvl/PM-VIS) | ✅ | YouTube-VIS |
| 18 | SegGPT: Towards Segmenting Everything In Context | 2024 | ICLR | 上下文学习通用分割，in-context实例分割 | 图像 | [SegGPT](https://github.com/baaivision/Painter) | ✅ | 多数据集联合 |
| 19 | Grounded SAM 2: Ground and Track Anything | 2024 | arXiv | 文本引导的视频实例跟踪与分割 | 视频 | [Grounded-SAM-2](https://github.com/IDEA-Research/Grounded-SAM-2) | ✅ | SA-V, COCO |
| 20 | ECLIPSE: Efficient Continual Learning in Panoptic Segmentation | 2024 | CVPR | 视觉提示微调的持续学习实例分割 | 图像 | [ECLIPSE](https://github.com/clovaai/ECLIPSE) | ✅ | ADE20K |

---

## 技术趋势总结

1. **从两阶段到单阶段**: Mask R-CNN → SOLOv2 → QueryInst，逐步去除候选框依赖
2. **Transformer统一架构**: Mask2Former/OneFormer/DINO 统一分割范式
3. **基础模型时代**: SAM/SAM2 重新定义交互式分割
4. **视频实例分割**: MaskTrack R-CNN → DVIS++ → SAM2，从逐帧到时序一致性
5. **弱监督/半监督**: 框监督、点监督、半监督降低标注成本
6. **开放词汇**: CLIP赋能，突破闭集类别限制

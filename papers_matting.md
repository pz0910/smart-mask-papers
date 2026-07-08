# 实例Matting（Instance Matting）论文清单

> 共 20 篇，涵盖经典奠基论文 + 近3年SOTA（2024-2026）
> 包含图像Matting和视频Matting两个方向

## 经典奠基论文（2017-2023）

| # | 标题 | 年份 | 会议/期刊 | 核心方法 | 数据类型 | GitHub | 训练代码 | 主要数据集 |
|---|------|------|-----------|----------|----------|--------|----------|------------|
| 1 | Deep Image Matting (DIM) | 2017 | CVPR | 首个端到端CNN matting，编码器-解码器+trimap | 图像 | [Deep-Image-Matting](https://github.com/JizhiziLi/Deep-Image-Matting) | ✅ | Adobe Image Matting |
| 2 | Context-Aware Matting | 2019 | ICCV | 双编码器联合估计alpha matte和前景 | 图像 | [Context-Aware-Matting](https://github.com/hustvl/Context-Aware-Matting) | ✅ | Adobe Image Matting |
| 3 | MODNet: Trimap-Free Portrait Matting in Real Time | 2022 | AAAI | 无trimap实时人像matting，轻量级架构 | 图像 | [MODNet](https://github.com/ZHKKKe/MODNet) | ✅ | Adobe, VideoMatte240K |
| 4 | GFM: Bridging Composite and Real in End-to-End Matting | 2022 | IJCV | 端到端双解码器，融合合成与真实数据 | 图像 | [GFM](https://github.com/JizhiziLi/GFM) | ✅ | AM-2k, P3M-10k |
| 5 | HIM: Holistic, Instance and Matting | 2022 | CVPR | 实例Matting开山之作，同时预测实例和alpha | 图像 | [HIM](https://github.com/JizhiziLi/HIM) | ✅ | HIM-100K |
| 6 | RIM: Referring Image Matting (CLIPMat) | 2023 | CVPR | 语言引导的图像matting | 图像 | [RIM](https://github.com/qianc62/RIM) | ✅ | RefMatte |
| 7 | Robust Video Matting (RVM) | 2022 | WACV | 经典视频matting，9.4K⭐，recurrent架构 | 视频 | [RobustVideoMatting](https://github.com/PeterL1n/RobustVideoMatting) | ✅ | VideoMatte240K, AIM |
| 8 | ViTMatte: Boosting Image Matting with Pretrained Plain Vision Transformers | 2024 | Information Fusion | ViT backbone的matting，简洁高效 | 图像 | [ViTMatte](https://github.com/hustvl/ViTMatte) | ✅ | Composition-1k |
| 9 | VMFormer: End-to-End Video Matting with Transformer | 2024 | WACV | Transformer视频matting | 视频 | [VMFormer](https://github.com/xyLyu/VMFormer) | ✅ | VideoMatte240K |
| 10 | VIM: Video Instance Matting (MSG-VIM) | 2024 | WACV | 视频实例matting，多实例同时处理 | 视频 | [MSG-VIM](https://github.com/xyLyu/MSG-VIM) | ✅ | VIM-400 |

## 近3年SOTA论文（2024-2026）

| # | 标题 | 年份 | 会议/期刊 | 核心方法 | 数据类型 | GitHub | 训练代码 | 主要数据集 |
|---|------|------|-----------|----------|----------|--------|----------|------------|
| 11 | MaGGIe: Masked Guided Gradual Human Instance Matting | 2024 | CVPR | 渐进式多实例matting，transformer+稀疏卷积 | 图像 | [maggie-matt](https://maggie-matt.github.io) | ✅ | HIM-100K, Composition-2k |
| 12 | E2E-HIM: Towards End-to-End Human Instance Matting | 2024 | arXiv | 端到端实例matting，去除额外引导 | 图像 | - | - | HIM-100K |
| 13 | In-Context Matting | 2024 | CVPR (Highlight) | 参考引导的matting，in-context学习范式 | 图像 | - | - | Composition-1k |
| 14 | DiffMatte: Image Matting with Diffusion Models | 2024 | ECCV | 扩散模型matting，生成式alpha估计 | 图像 | [DiffMatte](https://github.com/windingwind/DiffMatte) | ✅ | Composition-1k |
| 15 | ZIM: Zero-Shot Image Matting | 2025 | ICCV | 零样本matting，无需特定数据训练 | 图像 | [ZIM](https://github.com/JizhiziLi/ZIM) | ✅ | 多数据集评估 |
| 16 | MP-Mat: Multi-Person Matting | 2025 | ICLR | 3D实例matting，多视角一致性 | 图像 | - | - | - |
| 17 | SDMatte: Interactive Matting with Stable Diffusion | 2025 | ICCV | 扩散模型交互式matting | 图像 | - | - | Composition-1k |
| 18 | MatAnyone: Robust Video Matting with Memory Propagation | 2025 | CVPR | 记忆传播的视频matting，SAM2思路 | 视频 | [MatAnyone](https://github.com/pq-yang/MatAnyone) | ✅ | VideoMatte240K |
| 19 | GVM: Generative Video Matting | 2025 | arXiv | 生成式视频matting | 视频 | - | - | VideoMatte240K |
| 20 | MatAnyone2: Unified Video Matting | 2026 | CVPR (Highlight) | 最新SOTA，统一视频matting框架 | 视频 | - | - | - |

---

## 技术趋势总结

1. **实例Matting兴起**: HIM(CVPR'22)首次定义实例Matting，MaGGIe/E2E-HIM快速发展
2. **基础模型赋能**: SAM + Matting（ZIM）、Diffusion + Matting（DiffMatte/SDMatte）
3. **无Trimap化**: MODNet、SAM-based方法去除trimap依赖
4. **视频实例Matting**: 从单实例RVM到多实例VIM/MatAnyone
5. **语言引导**: RIM/CLIPMat实现文本描述引导matting
6. **零样本泛化**: ZIM等零样本matting突破数据依赖

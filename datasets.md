# 数据集汇总

> 涵盖全景分割、实例分割、实例Matting三个领域所有涉及的数据集

## 全景分割数据集

| 数据集 | 链接 | 规模 | 用途 |
|--------|------|------|------|
| COCO Panoptic | [link](https://cocodataset.org/#download) | 118K训练 + 5K验证 | 全景分割标准基准，80 thing类 + 53 stuff类 |
| Cityscapes | [link](https://www.cityscapes-dataset.com/) | 5K精细标注 + 20K粗标注 | 城市驾驶场景全景分割 |
| ADE20K | [link](http://groups.csail.mit.edu/vision/datasets/ADE20K/) | 20K训练 + 2K验证 | 室内外场景全景分割，150类 |
| Cityscapes-VPS | [link](https://mcahny.github.io/vps/) | 视频版Cityscapes | 视频全景分割 |
| VIPER | [link](https://playing-for-benchmarks.org/) | 254K帧 | 合成驾驶场景视频全景分割 |
| VSPW | [link](https://github.com/happyharrycn/VSPW_code) | 3,536视频 | 视频全景分割，124类 |
| Mapillary Vistas | [link](https://www.mapillary.com/dataset/vistas) | 25K图像 | 全景分割，大规模街景 |
| SA-V (SAM2) | [link](https://segment-anything-2.com/) | 51K视频 | SAM2视频分割数据集 |
| SA-1B (SAM) | [link](https://segment-anything.com/) | 11M图像 | SAM分割基础模型数据集 |

## 实例分割数据集

| 数据集 | 链接 | 规模 | 用途 |
|--------|------|------|------|
| COCO | [link](https://cocodataset.org/) | 118K训练 + 5K验证 | 实例分割标准基准，80类 |
| LVIS | [link](https://www.lvisdataset.org/) | 120K图像 | 大规模长尾实例分割，1203类 |
| YouTube-VIS | [link](https://youtube-vos.org/) | 2,897训练 + 421验证 | 视频实例分割基准 |
| BDD100K | [link](https://bdd-data.berkeley.edu/) | 100K图像 | 多任务自动驾驶数据集 |
| Cityscapes | [link](https://www.cityscapes-dataset.com/) | 5K精细标注 | 城市街景实例分割 |
| ADE20K | [link](http://groups.csail.mit.edu/vision/datasets/ADE20K/) | 20K图像 | 通用场景实例分割 |
| SA-V (SAM2) | [link](https://segment-anything-2.com/) | 51K视频 | 视频实例分割 |
| SA-1B (SAM) | [link](https://segment-anything.com/) | 11M图像 | 基础模型预训练 |

## 实例Matting数据集

| 数据集 | 链接 | 规模 | 用途 |
|--------|------|------|------|
| Adobe Image Matting | [link](https://github.com/foamliu/Deep-Image-Matting) | 431训练 + 50测试 | 经典图像matting基准 |
| Composition-1k | [link](https://sites.google.com/view/deepimagematting) | 1,000合成 | 图像matting评估，前景+背景合成 |
| AM-2k | [link](https://github.com/JizhiziLi/GFM) | 2,000图像 | 人像matting，多样场景 |
| P3M-10k | [link](https://github.com/JizhiziLi/GFM) | 10,421图像 | 隐私保护人像matting |
| HIM-100K | [link](https://github.com/JizhiziLi/HIM) | 100K合成 | 实例matting，多实例场景 |
| RefMatte | [link](https://github.com/qianc62/RIM) | 200K+图像 | 参考引导matting |
| VideoMatte240K | [link](https://github.com/PeterL1n/RobustVideoMatting) | 240K帧 | 视频matting训练 |
| AIM (Adobe Image Matting) | [link](https://github.com/yucornetto/MGMatting) | 313图像 | Matting评估基准 |
| VIM-400 | [link](https://github.com/xyLyu/MSG-VIM) | 400视频 | 视频实例matting基准 |
| Composition-2k | [link](https://maggie-matt.github.io/) | 2,000合成 | MaGGIe多实例matting评估 |

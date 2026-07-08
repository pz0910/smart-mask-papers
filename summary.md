# 智能蒙版论文调研 - 总结报告

## 调研概览

| 领域 | 论文数 | 图像类 | 视频类 | 时间跨度 |
|------|--------|--------|--------|----------|
| 全景分割 | 20 | 15 | 5 | 2019-2026 |
| 实例分割 | 20 | 12 | 8 | 2017-2026 |
| 实例Matting | 20 | 14 | 6 | 2017-2026 |
| **合计** | **60** | **41** | **19** | 2017-2026 |

---

## 推荐实现方案

### 方案一：基于SAM2的统一方案（推荐）

**核心思路**: 以SAM2为基础分割引擎，实现智能蒙版

```
用户交互（点击/框选/文本）
       ↓
   SAM2 / Grounding DINO
       ↓
   像级实例掩码
       ↓
   Alpha Matting 精细化（可选）
       ↓
   输出：实例掩码 + alpha matte
```

**优势**:
- SAM2 已覆盖图像+视频，零样本泛化
- 支持交互式分割（点击、框选、文本）
- 视频流式推理，实时性好
- 社区生态丰富（Grounded-SAM-2, MatAnyone等）

**关键依赖**:
- SAM2: https://github.com/facebookresearch/sam2
- Grounding DINO 1.5: 文本引导
- MatAnyone: 视频matting精化

### 方案二：Mask2Former + Matting Pipeline

**核心思路**: 用Mask2Former做全景/实例分割，再接Matting精化

```
输入图像/视频
       ↓
   Mask2Former (统一全景/实例分割)
       ↓
   实例掩码 + 类别
       ↓
   Matting网络精化（ViTMatte/DiffMatte）
       ↓
   输出：alpha matte
```

**优势**:
- 学术成熟，可复现性强
- COCO/ADE20K/Cityscapes标准评估

**劣势**:
- 需要训练，不如SAM2零样本灵活

### 方案三：轻量级实时方案

**核心思路**: 为移动端/实时场景优化

```
输入图像
       ↓
   SOLOv2 / YOLACT (实时实例分割)
       ↓
   MODNet (轻量matting)
       ↓
   输出：实时掩码
```

**适用场景**: 移动端、实时视频处理

---

## 技术趋势

### 2024-2026关键趋势

1. **基础模型主导**: SAM/SAM2 成为分割领域的"BERT"，几乎所有新工作都基于或对标SAM
2. **统一化架构**: Mask2Former → OneFormer → Mask DINO → SAM2，单一模型覆盖更多任务
3. **开放词汇突破**: FC-CLIP、Grounded-SAM等突破闭集限制，支持任意文本描述的分割
4. **视频分割演进**: 从逐帧处理 → 时序建模 → 流式记忆（SAM2）
5. **扩散模型入局**: DiffMatte、SDMatte将扩散模型引入matting，质量提升
6. **零样本能力**: ZIM（零样本matting）、SAM（零样本分割）降低数据依赖

### 技术路线图

```
2017: Dim（CNN Matting）
  ↓
2019: Mask R-CNN + Panoptic FPN（实例+全景分割定义）
  ↓
2020: SOLOv2 + VPSNet（无proposal + 视频全景）
  ↓
2021: MaskFormer（mask classification范式）
  ↓
2022: Mask2Former + MODNet + HIM（统一架构 + 实例Matting）
  ↓
2023: SAM + OneFormer + Mask DINO（基础模型元年）
  ↓
2024: SAM2 + DiffMatte + FC-CLIP（视频基础模型 + 扩散matting + 开放词汇）
  ↓
2025: MatAnyone + ZIM + SDMatte（记忆传播 + 零样本 + 交互扩散）
  ↓
2026: MatAnyone2（最新视频matting SOTA）
```

---

## 实现建议

### 第一阶段：基础能力
1. 集成SAM2作为基础分割引擎
2. 实现点击/框选交互式分割
3. 支持图像和视频输入

### 第二阶段：智能提升
4. 加入Grounding DINO支持文本引导
5. 集成MatAnyone实现视频matting精化
6. 实现多实例同时分割

### 第三阶段：产品化
7. 优化推理速度（ONNX/TensorRT）
8. 前端交互体验优化
9. 批量处理和导出功能

### 关键代码仓库（优先使用）

| 优先级 | 仓库 | 理由 |
|--------|------|------|
| P0 | SAM2 | 视频分割基础，零样本能力 |
| P0 | Grounding-SAM-2 | 文本引导分割开箱即用 |
| P1 | MatAnyone | 视频matting精化 |
| P1 | ViTMatte | 图像matting精化 |
| P2 | Mask2Former | 全景分割基准模型 |

---

## 文件清单

| 文件 | 说明 |
|------|------|
| `papers_panoptic.md` | 全景分割论文清单（20篇） |
| `papers_instance.md` | 实例分割论文清单（20篇） |
| `papers_matting.md` | 实例Matting论文清单（20篇） |
| `datasets.md` | 数据集汇总表 |
| `github_repos.md` | GitHub仓库汇总表 |
| `summary.md` | 本总结报告 |

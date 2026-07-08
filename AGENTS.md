# Smart Mask Papers — 智能蒙版论文调研

> 当你（AI Agent）在这个项目目录下工作时，请先阅读本文。

---

## 项目目标

梳理全景分割、实例分割、实例Matting三个领域的SOTA论文各20篇，为"智能蒙版"功能提供技术参考。

- **数据类型：** 必须包含视频和图像两类论文
- **时间窗口：** 2020-2026（近6年，重点关注2024-2026）
- **最终交付：** 论文清单 + 数据集汇总 + GitHub仓库汇总 + 总结报告

---

## 调研范围

| 领域 | 篇数 | 关键词 |
|------|------|--------|
| 全景分割 | 20篇 | panoptic segmentation, video panoptic, unified segmentation |
| 实例分割 | 20篇 | instance segmentation, video instance, mask R-CNN, SAM |
| 实例Matting | 20篇 | instance matting, video matting, human matting, alpha matte |

---

## 目录结构

```
smart-mask-papers/
├── AGENTS.md               ← 你正在读的文件
├── 调研架构设计.md           ← 调研流程设计
├── papers_panoptic.md       ← 全景分割论文清单（20篇）
├── papers_instance.md       ← 实例分割论文清单（20篇）
├── papers_matting.md        ← 实例Matting论文清单（20篇）
├── datasets.md              ← 数据集汇总
├── github_repos.md          ← GitHub仓库汇总
└── summary.md               ← 总结与推荐方案
```

---

## 论文信息字段

每篇论文需记录：

| 字段 | 说明 | 必填 |
|------|------|------|
| 标题 | 英文原名 | ✓ |
| 年份 | 发表年份 | ✓ |
| 会议/期刊 | CVPR/ICCV/ECCV/NeurIPS/T-PAMI等 | ✓ |
| 核心方法 | 一句话概括 | ✓ |
| 数据类型 | 图像/视频/两者 | ✓ |
| GitHub地址 | 如有 | ✓ |
| 训练代码 | 是否包含 | ✓ |
| 数据集 | 使用的主要数据集 | ✓ |
| Stars | GitHub Star数 | |

---

## 精读论文标准（选 5-10 篇）

- 发表在顶会/顶刊（CVPR, ICCV, ECCV, NeurIPS, SIGGRAPH）
- 近2年高影响力新作或经典奠基论文
- 有开源代码实现
- 覆盖不同技术路线（Transformer/Diffusion/CNN）
- 覆盖图像和视频两类

---

## 调研方法

1. **arXiv搜索：** 使用关键词矩阵搜索
2. **Papers With Code：** 查看leaderboard和代码实现
3. **顶会论文：** CVPR/ICCV/ECCV 2024-2026 accepted papers
4. **GitHub Trending：** 搜索segmentation/matting相关项目
5. **引用追踪：** 从高引论文的参考文献中发现新论文

---

## GitHub推送规范

调研完成后，推送到 GitHub：

```bash
# 仓库信息
# 用户名: pz0910
# 仓库名: smart-mask-papers
# 描述: 智能蒙版论文调研：全景分割、实例分割、实例Matting SOTA论文汇总
# 可见性: 公开

# 初始化和推送
cd ~/AI_Agents/04_项目/smart-mask-papers
git init
git add .
git commit -m "feat: 智能蒙版论文调研 - 全景分割/实例分割/实例Matting各20篇SOTA"
git remote add origin https://github.com/pz0910/smart-mask-papers.git
git push -u origin main
```

---

## 行为规则

- **格式统一：** 所有论文清单使用相同的表格格式
- **信息准确：** 论文标题、年份、会议必须准确，不确定就标注
- **GitHub优先：** 尽量找到GitHub链接，无GitHub标注"无开源"
- **训练代码：** 明确标注是否包含训练代码（不仅是推理）
- **中文总结：** summary.md 使用中文，结论前置

---

*本项目由 Hermes Agent 创建和维护。*

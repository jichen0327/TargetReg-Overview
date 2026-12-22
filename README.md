# TargetReg

**Single-cell multiomics for gene regulation** · [中文介绍](#中文介绍)

Given a gene and a cell context, which transcription factors and regulatory elements are worth testing first?

TargetReg is a research project that ranks candidate regulators and shows the evidence behind each proposed link. The aim is to help a researcher decide which experiment to run next.

### How it works

| Question | Evidence |
| --- | --- |
| Which genes are active, and which DNA regions are accessible? | Single-cell RNA expression and chromatin accessibility |
| Which transcription factors could bind a region? | DNA sequence, binding motifs and experimental occupancy measurements |
| Which gene might respond to a change in that region? | Genomic context and gene expression responses to experimental perturbations |

The project evaluates these two links separately, then brings them together in a candidate path from a transcription factor through a regulatory element to a target gene. Each path is a hypothesis for experimental follow-up.

### Research focus

- **Data quality** · Align samples and genomic coordinates across assays, and distinguish unmeasured pairs from verified negatives.
- **Multimodal learning** · Combine sequence features with cell-specific expression and accessibility to rank candidates.
- **Evaluation** · Hold candidate sets fixed across comparisons and test whether results transfer across cell contexts.

**Status** · Research in progress. Current work focuses on making genomic regions comparable across datasets. This repository contains a project overview only. Source code, datasets and model weights remain private.

## 中文介绍

**TargetReg 通过单细胞多组学数据，为基因调控实验筛选候选因子。**

给定一个目标基因和细胞背景，研究者往往需要先判断哪些 DNA 区域值得验证，以及哪些转录因子可能通过这些区域参与调控。

项目整合单细胞 RNA 表达、染色质可及性、DNA 序列和结合基序，分别评估转录因子与调控元件的结合证据，以及扰动调控元件后靶基因的表达变化。研究者可以沿着 **转录因子 → 调控元件 → 靶基因** 查看每段关系的支持依据。候选路径仍需实验验证。

研究重点包括跨平台数据对齐、稀疏实验标签下的多模态学习，以及不同细胞背景下的排序评估。当前正在改进不同数据集间调控区域的可比性。

本页仅提供项目介绍。研究代码、数据及模型权重均未公开。

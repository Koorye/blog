---
title: Latent Action调研
date: 2025-11-07 00:00:00
tags: [深度学习,具身智能,世界模型]
categories: 深度学习
description: 本文调研了近期在Latent Action领域的最新进展，涵盖了从输入输出对齐、物理建模、空间理解、多模态融合等多个方面的改进方法。通过分析这些方法的动机和实现细节，我们总结了Latent Action模型在具身智能中的发展趋势和未来方向。
---

## Object-Centric Latent Action Learning (2025.6)

![image.png](https://s2.loli.net/2025/11/07/pHylL92w3BKcuaf.png)

动机：**视觉干扰物**（如动态背景）在潜在动作学习中存在负面影响
方法：预训练视频模型将视频分解为可解释对象槽，通过线性回归选择前景对象槽学习latent

<!-- more -->

## Physical Autoregressive Model for Robotic Manipulation without Action Pretraining (2025.9)

![image.png](https://s2.loli.net/2025/11/07/z1mjtOoyVesWKFC.png)
动机：VLA缺乏**物理**知识
方法：联合图像特征 + 动作特征作为latent（称为**物理token**），通过自回归预测未来的物理token

## Spatial Forcing (2025.10)
## ReconVLA (2025.8)

![image.png](https://s2.loli.net/2025/11/07/lhmkOw5xb6UjAZQ.png)
动机：VLA缺乏**空间**理解
方法：通过**目标检测**器提取物体feature作为latent的**中间监督**

## DreamVLA: A Vision-Language-Action Model Dreamed with Comprehensive World Knowledge (2025.8)

![image.png](https://s2.loli.net/2025/11/07/uhCoywDpaRNGP7e.png)
动机：VLA缺乏对世界的全面理解
方法：将**运动、深度、语义**信息作为latent的中间监督

## BridgeVLA: Input-Output Alignment for Efficient 3D Manipulation Learning with Vision-Language Models (2025.10)

![image.png](https://s2.loli.net/2025/11/07/QcZYVaq89uyUHW4.png)
动机：VLA缺乏**3D**理解
方法：将latent token重排列为voxel，预测**多视角目标点位置**，作为预测动作之前的额外目标

## ContextVLA: Vision-Language-Action Model with Amortized Multi-Frame Context (2025.10)

![image.png](https://s2.loli.net/2025/11/07/Aqyk5rmPWo6z7es.png)

动机：VLA缺乏**多帧历史观察序列理解**，且计算成本高
方法：通过预训练VLM backbone提取时空特征，并采用**平均池化**进行标记融合，最终通过自回归或扩散模型生成动作

# 总结
1. **latent架构改进**：通过slot等机制，提取去噪的前景信息
2. **多模态融合**​：整合视觉、动作、3D信息，构建更丰富的latent空间
3. **时序理解改进**：改进历史信息、未来信息的学习机制
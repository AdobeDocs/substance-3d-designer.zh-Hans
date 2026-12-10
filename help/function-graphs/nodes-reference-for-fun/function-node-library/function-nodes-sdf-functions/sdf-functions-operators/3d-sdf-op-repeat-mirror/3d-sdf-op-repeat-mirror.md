---
title: 重复镜像范围
description: Designer >Substance合成图形>Substance合成图形的节点参考>节点库>SDF 函数>运算符>重复镜像范围
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '248'
ht-degree: 1%
---

# 重复镜像范围

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![重复镜像范围图标](./3d-sdf-op-repeat-mirror.png "重复镜像范围")

**In：** SDF 函数>运算符

</td>
<td width="70%" style="border: 0;" valign="top">

## 描述

在X、Y和Z正或负轴的常规间距上以任意次数镜像和复制SDF形状。<br>此运算符每次重复形状时，也会将其镜像。 这将在形状的原始方向和翻转的副本之间产生交替。

</td>
</tr>
</table>

>[!INFO]
> 
> 要了解有关涉及SDF 函数的概念和工作流的更多信息，请转到专用页面： [使用SDF 函数](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## 输入

| 名称 | 描述 |
| :--- | :--- |
| **SDF** *Float* | 输入SDF形状。 |
| **数量+** *整数3* | 沿正X、Y、Z轴的重复量。<br><br><i>默认值： (2， 0， 0)</i> |
| **数量 —** *整数3* | 沿X、Y、Z轴负值的重复量。<br><br><i>默认值： (2， 0， 0)</i> |
| **间距</b> *Float3* | 每个副本之间的世界空间。<br><br>该间距以立方助手可视化，其大小是X、Y和Z方向上的副本之间的间距。 间距从<b>原点位置开始，**后对称增加。<br><br><i>默认值： (2， 2， 2)</i> |
| **原点位置** *Float3* | 定义将复制的SDF形状的中心。<br><br>原始位置由立方助手的中心位置可视化。<br><br><i>默认值： (0， 0， 0)</i> |
| **P** *Float3* | 变换的世界空间位置。 使用此输入可使用<b>偏移P</b>和<b>旋转P</b>节点来应用其他变换。<br><br><i>默认：未变换的世界空间位置。</i> |

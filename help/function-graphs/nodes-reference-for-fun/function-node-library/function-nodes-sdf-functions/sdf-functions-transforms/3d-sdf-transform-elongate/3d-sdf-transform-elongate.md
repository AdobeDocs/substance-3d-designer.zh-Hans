---
title: 细长
description: Designer >Substance合成图形>Substance合成图形的节点参考>节点库>SDF 函数>变换>拉长
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '134'
ht-degree: 2%
---

# 细长

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![细长的图标](./3d-sdf-transform-elongate.png "细长")

**进入：** SDF 函数>变换

</td>
<td width="70%" style="border: 0;" valign="top">

## 描述

从可调整位置拉长SDF形状。<br>从可调切片开始有效地线性扩展SDF形状的体积。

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
| **延长** *Float3* | X、Y、Z轴上的延伸长度。 |
| **中心位置** *Float3* | 形状将从中被伸长的世界空间位置。<br>即，被伸长的切片的位置。 |
| **P** *Float3* | 变换的世界空间位置。 使用此输入可使用<b>偏移P</b>和<b>旋转P</b>节点来应用其他变换。<br><br><i>默认：未变换的世界空间位置。</i> |

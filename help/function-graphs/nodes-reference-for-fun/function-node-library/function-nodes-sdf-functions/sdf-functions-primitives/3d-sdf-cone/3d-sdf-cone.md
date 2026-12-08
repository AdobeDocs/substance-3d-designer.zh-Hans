---
title: 圆锥体
description: Designer >Substance合成图形>Substance合成图形的节点参考>节点库>SDF 函数>基元>锥形
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '125'
ht-degree: 4%
---

# 圆锥体

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![锥形图标](./3d-sdf-cone.png "锥形")

**In：** SDF 函数>基元

</td>
<td width="70%" style="border: 0;" valign="top">

## 描述

一种Height、半径和位置可调的圆锥的SDF 函数。

</td>
</tr>
</table>

>[!INFO]
> 
> 要了解有关涉及SDF 函数的概念和工作流的更多信息，请转到专用页面： [使用SDF 函数](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## 输入

| 名称 | 描述 |
| :--- | :--- |
| **半径** *Float* | 圆锥底半径。<br><br><i>默认值： 0.5</i> |
| **Height** *Float* | 圆锥顶点从其基础开始的Z-upHeight。<br><br><i>默认值： 1</i> |
| **中心位置** *Float3* | 圆锥旋转轴的世界空间位置。<br><br><i>默认值： (0， 0， 0)</i> |
| **P** *Float3* | 变换的世界空间位置。 使用此输入可使用<b>偏移P</b>和<b>旋转P</b>节点来应用其他变换。<br><br><i>默认：未变换的世界空间位置。</i> |

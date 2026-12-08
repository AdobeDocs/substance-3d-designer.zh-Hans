---
title: 岩石
description: Designer >Substance合成图形>Substance合成图形的节点参考>节点库>SDF 函数>基元>岩石
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '179'
ht-degree: 2%
---

# 岩石

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![摇滚图标](./3d-sdf-rock.png "摇滚")

**In：** SDF 函数>基元

</td>
<td width="70%" style="border: 0;" valign="top">

## 描述

一种使用SDF 函数构建的参数化和随机化岩石形状的SDF 函数。

</td>
</tr>
</table>

>[!INFO]
> 
> 要了解有关涉及SDF 函数的概念和工作流的更多信息，请转到专用页面： [使用SDF 函数](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## 输入

| 名称 | 描述 |
| :--- | :--- |
| <b>最大 小平面</b> *整数* | 岩石的最大刻面数（最多32个）。<br><br><i>默认值： 8</i> |
| **Smoothness** *Float* | 应用于岩石边缘的圆角弧的半径。<br><br><i>默认值： 0</i> |
| **随机性** *Float* | 脸部方向和到中心的距离。<br>因此，值越大，岩石越小。<br><br><i>默认值： 0</i> |
| **种子** *Float* | 为<b>Randomness</b>参数提供种子。<br><br><i>默认值： 0</i> |
| **缩放** *Float* | 岩石形状的全局缩放。<br>在<b>随机性</b>之后和<b>Smoothness</b>之前应用。<br><br><i>默认值： 0.5</i> |
| **中心位置** *Float3* | 岩石轴心的世界空间位置。<br><br><i>默认值： (0， 0， 0.5)</i> |
| **P** *Float3* | 变换的世界空间位置。 使用此输入可使用<b>偏移P</b>和<b>旋转P</b>节点来应用其他变换。<br><i>默认：未变换的世界空间位置。</i> |

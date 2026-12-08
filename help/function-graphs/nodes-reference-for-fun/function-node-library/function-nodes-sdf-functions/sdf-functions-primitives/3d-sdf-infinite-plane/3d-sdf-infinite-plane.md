---
title: 无限平面
description: Designer >Substance合成图形>Substance合成图形的节点引用>节点库>SDF 函数>基元>无限平面
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '138'
ht-degree: 2%
---

# 无限平面

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![无限平面图标](./3d-sdf-infinite-plane.png "无限平面")

**In：** SDF 函数>基元

</td>
<td width="70%" style="border: 0;" valign="top">

## 描述

可调整方向和位置的无限平面的SDF 函数。

</td>
</tr>
</table>

>[!INFO]
> 
> 要了解有关涉及SDF 函数的概念和工作流的更多信息，请转到专用页面： [使用SDF 函数](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## 输入

| 名称 | 描述 |
| :--- | :--- |
| **正常** *Float3* | 控制其方向的无限平面的世界空间法线矢量。<br>矢量已规范化。<br><br><i>默认值： (0， 0， 1)</i> |
| **中心位置** *Float* | 平面的枢轴的世界空间位置，作为沿平面法线与世界原点的距离。<br><br><i>默认值： 0</i> |
| **P** *Float3* | 变换的世界空间位置。 使用此输入可使用<b>偏移P</b>和<b>旋转P</b>节点来应用其他变换。<br><br><i>默认：未变换的世界空间位置。</i> |

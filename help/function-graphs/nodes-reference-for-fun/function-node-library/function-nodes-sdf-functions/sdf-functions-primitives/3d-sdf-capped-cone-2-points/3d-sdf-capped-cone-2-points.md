---
title: 封闭圆锥2点
description: Designer >Substance合成图形>Substance合成图形的节点参考>节点库>SDF 函数>基元>封闭的圆锥2点
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '160'
ht-degree: 2%
---

# 封闭圆锥2点

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![封顶圆锥2点图标](./3d-sdf-capped-cone-2-points.png "封顶圆锥2点")

**In：** SDF 函数>基元

</td>
<td width="70%" style="border: 0;" valign="top">

## 描述

由圆锥的底部和顶部的位置定义的圆锥的SDF 函数。<br>底部和顶部具有可调整的半径。

</td>
</tr>
</table>

>[!INFO]
> 
> 要了解有关涉及SDF 函数的概念和工作流的更多信息，请转到专用页面： [使用SDF 函数](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## 输入

| 名称 | 描述 |
| :--- | :--- |
| **位置基数** *Float3* | 封顶圆锥基底的位置。<br><br><i>默认值： (0， 0， 0)</i> |
| **位置靠上** *Float3* | 封闭圆锥顶部的位置。<br><br><i>默认值： (0， 0， 1)</i> |
| **Radius基** *Float* | 封闭圆锥的基底的半径。<br><br><i>默认值： 0.5</i> |
| **Radius顶部** *Float* | 封闭圆锥顶部的半径。<br><br><i>默认值： 0.2</i> |
| **P** *Float3* | 变换的世界空间位置。 使用此输入可使用<b>偏移P</b>和<b>旋转P</b>节点来应用其他变换。<br><br><i>默认：未变换的世界空间位置。</i> |

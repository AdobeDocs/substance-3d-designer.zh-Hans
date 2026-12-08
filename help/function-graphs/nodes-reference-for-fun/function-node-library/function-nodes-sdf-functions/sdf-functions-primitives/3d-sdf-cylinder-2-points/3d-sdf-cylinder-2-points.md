---
title: 圆柱体2点
description: Designer >Substance合成图形>Substance合成图形的节点参考>节点库>SDF 函数>基本>圆柱体2点
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '135'
ht-degree: 2%
---

# 圆柱体2点

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![圆柱体2点图标](./3d-sdf-cylinder-2-points.png "圆柱体2点")

**In：** SDF 函数>基元

</td>
<td width="70%" style="border: 0;" valign="top">

## 描述

一种用于圆柱体的SDF 函数，该圆柱体的半径可调节，该圆柱体由其起始盘和结束盘的位置限定。

</td>
</tr>
</table>

>[!INFO]
> 
> 要了解有关涉及SDF 函数的概念和工作流的更多信息，请转到专用页面： [使用SDF 函数](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## 输入

| 名称 | 描述 |
| :--- | :--- |
| **开始** *Float3* | 圆柱体起始磁盘的位置。<br><br><i>默认值： (0， 0， 0)</i> |
| **结束** *Float3* | 圆柱体末端磁盘的位置。<br><br><i>默认值： (0， 0， 1)</i> |
| **半径** *Float* | 圆柱半径。<br><br><i>默认值： 0.25</i> |
| **P** *Float3* | 变换的世界空间位置。 使用此输入可使用<b>偏移P</b>和<b>旋转P</b>节点来应用其他变换。<br><br><i>默认：未变换的世界空间位置。</i> |

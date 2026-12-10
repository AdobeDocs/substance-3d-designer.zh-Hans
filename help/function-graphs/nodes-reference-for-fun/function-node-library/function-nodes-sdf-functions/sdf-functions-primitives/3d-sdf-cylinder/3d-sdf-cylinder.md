---
title: 圆柱体
description: Designer >Substance合成图形>Substance合成图形的节点参考>节点库>SDF 函数>基本>圆柱体
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '179'
ht-degree: 3%
---

# 圆柱体

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![圆柱图标](./3d-sdf-cylinder.png "圆柱体")

**In：** SDF 函数>基元

</td>
<td width="70%" style="border: 0;" valign="top">

## 描述

一种SDF 函数，用于具有可调整的Height、半径和边倒圆角的圆柱体。

</td>
</tr>
</table>

>[!INFO]
> 
> 要了解有关涉及SDF 函数的概念和工作流的更多信息，请转到专用页面： [使用SDF 函数](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## 输入

| 名称 | 描述 |
| :--- | :--- |
| **Height** *Float* | 圆柱体从其基础开始的Z-upHeight。<br><br><i>默认值： 1</i> |
| **半径** *Float* | 圆柱半径。<br><br><i>默认值： 0.5</i> |
| **舍入** *Float* | 应用于圆柱边缘的圆角弧的半径。<br><br><i>注意：</i>硬边缘可能出现在圆角半径相交的地方。<br><br><i>默认值： 0</i> |
| **中心点位置（本地）** *Float3* | 圆柱体局部旋转轴的世界空间位置，其中(0， 0， 0)将旋转轴放置在圆柱体的中心。<br><br><i>默认值： (0， 0， -0.5)</i> |
| **中心位置** *Float3* | 圆柱的透视世界空间位置。<br><br><i>默认值： (0， 0， 0)</i> |
| **P** *Float3* | 变换的世界空间位置。 使用此输入可使用<b>偏移P</b>和<b>旋转P</b>节点来应用其他变换。<br><br><i>默认：未变换的世界空间位置。</i> |

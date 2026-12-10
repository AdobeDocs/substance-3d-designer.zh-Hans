---
title: 胶囊
description: Designer >Substance合成图形>Substance合成图形的节点参考>节点库>SDF 函数>基元>胶囊体
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '179'
ht-degree: 3%
---

# 胶囊

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![胶囊体图标](./3d-sdf-capsule.png "胶囊体")

**In：** SDF 函数>基元

</td>
<td width="70%" style="border: 0;" valign="top">

## 描述

用于可调整长度和半径的胶囊体的SDF 函数。<br>该胶囊体是桥接两个球的结果。

</td>
</tr>
</table>

>[!INFO]
> 
> 要了解有关涉及SDF 函数的概念和工作流的更多信息，请转到专用页面： [使用SDF 函数](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## 输入

| 名称 | 描述 |
| :--- | :--- |
| **开始** *Float3* | 起始球体的位置。<br><br><i>默认值： (0， 0， 0)</i> |
| **结束** *Float3* | 结束球体的位置。<br><br><i>默认值： (0， 0， 1)</i> |
| **半径** *Float* | 起始球面和结束球面的半径。<br><br><i>默认值： 0.25</i> |
| <b>开始/结束于tip</b> *布尔值* | 控制<b>Start</b>和<b>End</b>位置是否应位于球面的最末端。<br>即，控制胶囊体的Height是否应包括球面半径。<br><br><i>默认值： False</i> |
| **中心位置** *Float3* | 胶囊体的透视的世界空间位置。<br><br><i>默认值： (0， 0， 0)</i> |
| **P** *Float3* | 变换的世界空间位置。 使用此输入可使用<b>偏移P</b>和<b>旋转P</b>节点来应用其他变换。<br><br><i>默认：未变换的世界空间位置。</i> |

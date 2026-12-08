---
title: 角锥体
description: Designer >Substance合成图形>Substance合成图形的节点参考>节点库>SDF 函数>基元>金字塔
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '131'
ht-degree: 4%
---

# 角锥体

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![金字塔图标](./3d-sdf-pyramid.png "金字塔")

**In：** SDF 函数>基元

</td>
<td width="70%" style="border: 0;" valign="top">

## 描述

一种Height可调、基部尺寸可调、基部位置可调的金字塔的SDF 函数。

</td>
</tr>
</table>

>[!INFO]
> 
> 要了解有关涉及SDF 函数的概念和工作流的更多信息，请转到专用页面： [使用SDF 函数](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## 输入

| 名称 | 描述 |
| :--- | :--- |
| **Height** *Float* | 金字塔顶点从其底部开始的Z-upHeight。<br><br><i>默认值： 1</i> |
| **基本大小** *Float2* | 金字塔底面在X和Y中的大小。<br><br><i>默认值： (1， 1)</i> |
| **基本位置** *Float3* | 金字塔基底的世界空间位置。<br><br><i>默认值： (0， 0， 0)</i> |
| **P** *Float3* | 变换的世界空间位置。 使用此输入可使用<b>偏移P</b>和<b>旋转P</b>节点来应用其他变换。<br><br><i>默认：未变换的世界空间位置。</i> |

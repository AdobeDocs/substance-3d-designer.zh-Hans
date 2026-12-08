---
title: Scale
description: Designer >Substance合成图形>Substance合成图形的节点参考>节点库>SDF 函数>变换>缩放
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '130'
ht-degree: 4%
---

# 缩放

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![缩放图标](./3d-sdf-transform-scale.png "缩放")

**进入：** SDF 函数>变换

</td>
<td width="70%" style="border: 0;" valign="top">

## 描述

均匀缩放SDF形状。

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
| **缩放** *Float* | 统一比例因子。<br><br><i>默认值： 1</i> |
| **中心点位置** *Float3* | SDF形状的局部枢轴的世界空间位置，其中(0， 0， 0)将枢轴放在SDF形状的中心。 <br>定义缩放的原点。<br><br><i>默认值： (0， 0， 0)</i> |
| **P** *Float3* | 变换的世界空间位置。 使用此输入可使用<b>偏移P</b>和<b>旋转P</b>节点来应用其他变换。<br><br><i>默认：未变换的世界空间位置。</i> |

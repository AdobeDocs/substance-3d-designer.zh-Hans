---
title: 水平翻转
description: Designer >Substance合成图形>Substance合成图形的节点参考>节点库>SDF 函数>变换>翻转
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '121'
ht-degree: 4%
---

# 水平翻转

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![翻转图标](./3d-sdf-transform-flip.png "翻转")

**进入：** SDF 函数>变换

</td>
<td width="70%" style="border: 0;" valign="top">

## 描述

将镜像变换应用于输入SDF形状。<br>实质上在所选轴上执行负缩放。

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
| **镜像轴** *整数3* | 使用整数3设置所需的镜像轴。<br>例如， (1， 0， 0)将镜像X轴。<br><br><i>默认值： (1， 0， 0)</i> |
| **P** *Float3* | 变换的世界空间位置。 使用此输入可使用<b>偏移P</b>和<b>旋转P</b>节点来应用其他变换。<br><br><i>默认：未变换的世界空间位置。</i> |

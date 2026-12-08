---
title: 位移
description: Designer >Substance合成图形>Substance合成图形的节点参考>节点库>SDF 函数>变换>偏移
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '86'
ht-degree: 5%
---

# 位移

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![偏移图标](./3d-sdf-transform-offset.png "偏移")

**进入：** SDF 函数>变换

</td>
<td width="70%" style="border: 0;" valign="top">

## 描述

沿矢量偏移SDF形状。

</td>
</tr>
</table>

| 名称 | 描述 |
| :--- | :--- |
| **SDF** *Float* | 输入SDF形状。 |
| **偏移** *Float3* | SDF形状将在X、Y、Z方向偏移的距离。<br><br><i>默认值： (0， 0， 0)</i> |
| **P** *Float3* | 变换的世界空间位置。 使用此输入可使用<b>偏移P</b>和<b>旋转P</b>节点来应用其他变换。<br><br><i>默认：未变换的世界空间位置。</i> |

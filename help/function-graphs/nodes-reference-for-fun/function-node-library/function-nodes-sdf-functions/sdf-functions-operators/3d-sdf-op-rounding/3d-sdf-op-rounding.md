---
title: 舍入
description: Designer >Substance合成图形>Substance合成图形的节点引用>节点库>SDF 函数>运算符>舍入
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '87'
ht-degree: 4%
---

# 舍入

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![舍入图标](./3d-sdf-op-rounding.png "舍入")

**In：** SDF 函数>运算符

</td>
<td width="70%" style="border: 0;" valign="top">

## 描述

展开SDF形状，使其膨胀和平滑其硬边缘。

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
| **半径** *Float* | 应用于形状边缘的圆角弧的半径。<br><br><i>注意：</i>硬边缘可能出现在圆角半径相交的地方。<br><br><i>默认值： 0.05</i> |

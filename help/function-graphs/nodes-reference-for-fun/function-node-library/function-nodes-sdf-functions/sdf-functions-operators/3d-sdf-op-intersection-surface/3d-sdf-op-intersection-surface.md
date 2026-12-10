---
title: 相交曲面
description: Designer >Substance合成图形>Substance合成图形的节点参考>节点库>SDF 函数>运算符>交叉曲面
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '106'
ht-degree: 3%
---

# 相交曲面

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![交集曲面图标](./3d-sdf-op-intersection-surface.png "交集曲面")

**In：** SDF 函数>运算符

</td>
<td width="70%" style="border: 0;" valign="top">

## 描述

返回Thickness可调的基底SDF形状与其他SDF形状相交部分的表面。

</td>
</tr>
</table>

>[!INFO]
> 
> 要了解有关涉及SDF 函数的概念和工作流的更多信息，请转到专用页面： [使用SDF 函数](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## 输入

| 名称 | 描述 |
| :--- | :--- |
| **基本SDF** *Float* | 生成的曲面所基于的SDF形状。 |
| **交叉SDF** *Float* | 与基本SDF形状相交的SDF形状。 |
| **Thickness** *Float* | 生成的表面的Thickness。<br><br><i>默认值： 0.02</i> |

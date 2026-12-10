---
title: 联合倒角
description: Designer >Substance合成图形>Substance合成图形的节点引用>节点库>SDF 函数>运算符>联合倒角
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '103'
ht-degree: 3%
---

# 联合倒角

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![联合倒角图标](./3d-sdf-op-union-chamfer.png "联合倒角")

**In：** SDF 函数>运算符

</td>
<td width="70%" style="border: 0;" valign="top">

## 描述

返回两个SDF形状的附加体积，沿其交叉的边缘具有可调整半径的附加体积。

</td>
</tr>
</table>

>[!INFO]
> 
> 要了解有关涉及SDF 函数的概念和工作流的更多信息，请转到专用页面： [使用SDF 函数](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## 输入

| 名称 | 描述 |
| :--- | :--- |
| <b>SDF 1</b> *Float* | 第一个SDF形状。 |
| <b>SDF 2</b> *Float* | 第二个SDF形状。 |
| **半径** *Float* | 沿形状交叉点的边缘添加的体积的半径。<br><br><i>默认值： 0</i> |

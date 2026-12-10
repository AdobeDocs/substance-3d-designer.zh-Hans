---
title: Morph
description: Designer >Substance合成图形>Substance合成图形的节点参考>节点库>SDF 函数>运算符> Morph
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '104'
ht-degree: 3%
---

# Morph

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![Morph图标](./3d-sdf-op-morph.png "Morph")

**In：** SDF 函数>运算符

</td>
<td width="70%" style="border: 0;" valign="top">

## 描述

根据可调整的混合因子返回基本SDF形状和目标SDF形状之间的线性插值。

</td>
</tr>
</table>

>[!INFO]
> 
> 要了解有关涉及SDF 函数的概念和工作流的更多信息，请转到专用页面： [使用SDF 函数](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## 输入

| 名称 | 描述 |
| :--- | :--- |
| **基本SDF** *Float* | 基本SDF形状。 |
| **目标SDF** *Float* | 目标SDF形状。 |
| **混合因子** *Float* | 用于变形输入形状的混合因子，其中0是基本形状，1是目标形状。 |

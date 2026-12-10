---
title: 壳
description: Designer >Substance合成图形>Substance合成图形的节点引用>节点库>SDF 函数>运算符> Shell
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '86'
ht-degree: 6%
---

# 壳

<table>
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![外壳图标](./3d-sdf-op-shell.png "外壳")

**In：** SDF 函数>运算符

</td>
<td width="70%" style="border: 0;" valign="top">

## 描述

使SDF形状中空，所得包络的Thickness可调整。

</td>
</tr>
</table>

>[!INFO]
> 
> 要了解有关涉及SDF 函数的概念和工作流的更多信息，请转到专用页面： [使用SDF 函数](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## 输入

| 名称 | 描述 |
| :-- | :-- |
| **SDF** *Float* | 输入SDF形状。 |
| **Thickness** *Float* | 壳的Thickness向内和向外应用。<br>壳在Thickness增加时是圆角的。<br><br><i>默认值： 0.02</i> |

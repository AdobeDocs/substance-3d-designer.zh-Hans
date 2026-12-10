---
title: 设置材质
description: 设置SDF材料的base color、粗糙度和金属量。
source-git-commit: 12f97d696789296c9e85fc19a5926e72fc405fbf
workflow-type: tm+mt
source-wordcount: '113'
ht-degree: 7%
---

# 设置材质

<table style="border: 0">
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![设置材料图标](set-material.png "设置材料")

<b>In：</b> 3D函数>材料

</td>
<td width="70%" style="border: 0;" valign="top">

## 描述

设置SDF材料的base color、粗糙度和金属量。

然后，可以在[形状飞溅v2](../../../../../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/shape-splatter-v2/shape-splatter-v2.md)的输出中检索所有飞溅SDF形状的这些值。

</td>
</tr>
</table>

>[!INFO]
> 
> 要了解有关涉及SDF 函数的概念和工作流的更多信息，请转到专用页面： [使用SDF 函数](../../../../../../learning-tutorials/workflows/working-with-sdf-functions/working-with-sdf-functions.md)

## 输入

| 名称 | 描述 |
|----------------------------|----------------------------------|
| **SDF场景** *Float* | 输入SDF场景。 |
| **Base color** *Float3* | 要设置的base color值。 |
| **金属性** *Float* | 要设置的金属值。 |
| **粗糙度** *Float* | 要设置的粗糙度值。 |

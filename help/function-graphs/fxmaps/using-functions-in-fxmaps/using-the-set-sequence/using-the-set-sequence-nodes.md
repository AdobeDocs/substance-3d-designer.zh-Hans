---
helpx_url: "https://helpx.adobe.com/cn/substance-3d-designer/function-graphs/fxmaps/using-functions-in-fxmaps/using-the-set-sequence-nodes.html"
breadcrumb-title: ""
description: 了解如何在FXMaps中使用SetSequence节点创建序列模式和程序化变化。
helpx_creative_field: ""
helpx_description: Designer > Function graphs > FXMaps > Using Functions in FXMaps > Using the SetSequence nodes
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 使用SetSequence节点
user-guide-description: ""
user-guide-title: ""
source-git-commit: 18c89f424367002db13a6cd646228e3795ce3155
workflow-type: tm+mt
source-wordcount: '775'
ht-degree: 0%
---

# 使用Set/Sequence节点

此页面描述了&#x200B;**集**&#x200B;和&#x200B;**序列**&#x200B;节点，并提供了&#x200B;**FX-Maps**&#x200B;上下文中的示例用例。

<table style="border: 0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

## 概述

在&#x200B;**FX-Maps**&#x200B;中使用函数时，有时需要从参数的[Substance函数图形](../../../../function-graphs/the-function-graph/the-function-graph.md)输出值，这样您就可以&#x200B;*将它用于另一个函数中。* 但默认情况下，Substance函数图形仅输出&#x200B;*一个*&#x200B;值：驱动相关参数的值。

</td>
<td width="40%" style="border: 0;" valign="top">

![设置和序列节点](using-the-set-sequence-nodes.resources/image2017-3-17-15-5-5.png "设置和序列节点")

</td>
</tr>
</table>

在这种情况下，可以使用&#x200B;**Set**&#x200B;和&#x200B;**Sequence**&#x200B;节点的组合，这将允许您跨单个或多个函数控制变量。

此过程包括两个步骤：

1. 使用&#x200B;**Set**&#x200B;节点可创建新变量，以便在其他位置调用该变量并为其分配值。
1. **Sequence**&#x200B;节点用于在执行该图形的另一个分支&#x200B;*之前（例如，实际参与输出当前图形的预期值的逻辑），完整地执行步骤1中的逻辑*

<table style="border: 0">
<tr style="border: 0;">
<td width="75%" style="border: 0;" valign="top">

## “集”节点

使用&#x200B;**Set**&#x200B;节点，可以设置新变量并为其分配连接到节点&#x200B;*输入*&#x200B;的类型和值。

变量的&#x200B;*名称*&#x200B;由用户在节点的属性中输入。

默认情况下，此节点设置的变量在此Substance函数图形的&#x200B;*parent*&#x200B;的作用域内是&#x200B;*仅*&#x200B;可访问的 — 例如，承载函数定义的参数的节点。

</td>
<td width="25%" style="border: 0;" valign="top">

![设置节点](using-the-set-sequence-nodes.resources/image2017-3-17-15-12-52.png "设置节点")

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

在此示例中，变量名称已设置为`myVariable`，其值为&#x200B;**1**。

</td>
<td width="40%" style="border: 0;" valign="top">

![设置节点示例](using-the-set-sequence-nodes.resources/image2018-8-30-17-45-35.png "设置节点示例"){zoomable="yes"}

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="75%" style="border: 0;" valign="top">

## “序列”节点

**Sequence**&#x200B;节点通过确保&#x200B;*在第二个分支*&#x200B;之前完全执行第一个分支，使您能够控制Substance函数图形的&#x200B;*执行流*。

然后，*第二个分支*&#x200B;的输出将传递给节点的输出。

</td>
<td width="25%" style="border: 0;" valign="top">

![序列节点](using-the-set-sequence-nodes.resources/image2017-3-17-15-17-38.png "序列节点")

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

在此示例中，**Sequence**&#x200B;节点设置为图形的输出。 因此，函数的输出是&#x200B;**Float**&#x200B;节点输出的&#x200B;**0.5**&#x200B;值。

但是，在此之前将&#x200B;**myVariable**&#x200B;变量设置为浮点值&#x200B;**1.0**。 然后，可以在节点的上下文中使用&#x200B;*其他*&#x200B;处使用此变量。

</td>
<td width="40%" style="border: 0;" valign="top">

![序列节点示例](using-the-set-sequence-nodes.resources/image2018-8-30-17-49-41.png "序列节点示例"){zoomable="yes"}

</td>
</tr>
</table>

**序列**&#x200B;节点可以&#x200B;*链接*&#x200B;以控制图形的执行流。

例如，您可以先&#x200B;*设置*&#x200B;变量，*更新*&#x200B;稍后再更新其值，然后&#x200B;*读取*&#x200B;其最终值，同时确保这些操作以&#x200B;*特定顺序*&#x200B;发生。

![序列节点已链接](using-the-set-sequence-nodes.resources/image2018-8-30-17-52-27.png "序列节点已链接"){width="80%" zoomable="yes" align="center"}

## 变量可见性

请注意，声明的变量是&#x200B;*无法从任何地方访问*&#x200B;的！\
虽然在父级中声明的变量可以在子级访问，但相反的是&#x200B;*不是true*。

因此，在节点中设置的变量在图形级别是&#x200B;*不能*&#x200B;访问的，而在节点级别&#x200B;*设置的变量在其节点的参数函数中是*&#x200B;访问的图形。

例如，此规则位于&#x200B;*公开参数*&#x200B;的核心，公开实际上涉及以下步骤：

1. 创建输入参数
1. 在参数的Substance函数图形中访问它
1. 将其值设置为函数的输出

### 示例

让我们构建一个较小的示例：想象一下我们希望<b>象限</b>节点的<b>旋转</b>值受&#x200B;**颜色/发光度**&#x200B;值的影响：发光度越亮，旋转角度就越多。

<table style="border: 0; table-layout: fixed">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

我们将在&#x200B;**颜色/明度**&#x200B;参数函数中创建所有计算。 此参数将&#x200B;*first*&#x200B;计算，因此其中的任何变量集都可用于其他节点参数。

</td>
<td width="50%" style="border: 0;" valign="top">

![象限属性](using-the-set-sequence-nodes.resources/image2018-8-30-18-1-6.png "象限属性"){zoomable="yes"}

</td>
</tr>
</table>

<table style="border: 0; table-layout: fixed">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

我们的函数将非常简单：明度将是介于&#x200B;**0**&#x200B;和&#x200B;**1**&#x200B;之间的随机值，此值将存储在`myRotation`变量中，然后我们将该值设置为函数的输出。

这意味着&#x200B;**颜色/明度**&#x200B;参数的值将是随机的&#x200B;*，并且*&#x200B;将存储在`myRotation`变量中。

请注意，**位置**&#x200B;属性已由随机值定义，并且使用&#x200B;**迭代**&#x200B;节点获取多个随机放置的图案。

</td>
<td width="50%" style="border: 0;" valign="top">

![象限的颜色/亮度函数](using-the-set-sequence-nodes.resources/image2018-8-30-18-4-46.png "象限的颜色/亮度函数"){zoomable="yes"}

</td>
</tr>
</table>

![散布的图案](using-the-set-sequence-nodes.resources/image2018-8-30-18-5-30.png "散布的图案"){align="center"}

<table style="border: 0; table-layout: fixed;">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

现在`myRotation`变量存在且具有值，让我们访问&#x200B;**图案旋转** Substance的变量函数图形。

</td>
<td width="50%" style="border: 0;" valign="top">

![图案旋转的参数函数菜单](using-the-set-sequence-nodes.resources/image2018-8-30-18-7-57.png "图案旋转的参数函数菜单")

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="75%" style="border: 0;" valign="top">

在函数中，我们使用&#x200B;**GetFloat**&#x200B;节点读取`myRotation`参数的值 — 我们知道该变量包含浮点值 — 并将其设置为函数的输出。

亮度现在还可以控制旋转。

</td>
<td width="25%" style="border: 0;" valign="top">

![图案旋转的Get float输出](using-the-set-sequence-nodes.resources/image2018-8-30-18-10-58.png "图案旋转的Get float输出")

</td>
</tr>
</table>


![旋转图案](using-the-set-sequence-nodes.resources/image2018-8-30-18-12-25.png "旋转图案"){align="center"}

---
helpx_url: "https://helpx.adobe.com/cn/substance-3d-designer/function-graphs/nodes-reference-for-function-graphs/atomic-function-nodes/control-nodes.html"
breadcrumb-title: ""
description: Substance 3D Designer功能图形中的访问控制节点，用于控制流和执行逻辑。
helpx_creative_field: ""
helpx_description: Designer > Function graphs > Nodes reference for function graphs > Control
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 控制
user-guide-description: ""
user-guide-title: ""
source-git-commit: 18c89f424367002db13a6cd646228e3795ce3155
workflow-type: tm+mt
source-wordcount: '502'
ht-degree: 1%
---

# 控制节点

此页面描述了[函数图形](../../../../function-graphs/the-function-graph/the-function-graph.md)的节点，其用途是控制&#x200B;*执行流*。

<table style="border: 0">
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![If...Else node](../../../../assets/IfElse_Node.jpg "If...Else node")

</td>
<td width="75%" style="border: 0;" valign="top">

## If...Else

与编程语言类似，如果……另外引入根据预先定义的条件对结果进行滤波的可能性。

</td>
</tr>
</table>

您将将此节点与[逻辑节点](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/logical-nodes/logical-nodes.md)和[比较节点](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/comparison-nodes/comparison-nodes.md)一起使用，它们将帮助您构建要检查的条件。

+++ 输入连接器

**条件** *布尔值*\
控制节点输出的条件。

**If** *变量类型*\
如果&#x200B;**Condition**&#x200B;为&#x200B;*True*，则节点输出的值。

**Else** *变量类型*\
如果&#x200B;**条件**&#x200B;为&#x200B;*False*，则节点输出的值为。

+++

<table style="border: 0">
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![序列节点](../../../../assets/Sequence_Node.jpg "序列节点")

</td>
<td width="75%" style="border: 0;" valign="top">

## 序列

确保先计算图形的一部分，然后再计算另一个部分。

</td>
</tr>
</table>

这对于控制变量在创建、读取和更新时的状态至关重要。

您可以在本文档的[使用Set/Sequence节点](../../../../function-graphs/fxmaps/using-functions-in-fxmaps/using-the-set-sequence/using-the-set-sequence-nodes.md)页面中了解有关序列节点的更多信息。

+++ 输入连接器

**在**&#x200B;中&#x200B;*变量类型*\
应首先计算的图形部分

**最后** *变量类型*\
应在最后计算的图形部分

+++

<table style="border: 0">
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Whle循环节点](../../../../assets/WhileLoop-Node.jpg "Whle循环节点")

</td>
<td width="75%" style="border: 0;" valign="top">

## 当型循环

执行一次&#x200B;**初始化**&#x200B;分支，然后迭代&#x200B;**退出条件**。 和&#x200B;**循环体**&#x200B;分支，直到&#x200B;**退出条件** 分支返回&#x200B;*True*。

循环完成后，节点将输出&#x200B;**循环主体**&#x200B;的最后迭代的结果。

</td>
</tr>
</table>

循环具有隐含的最大迭代数，可通过将其设置为–1来禁用它。

变量在迭代中保留其值，并且可在退出条件(“退出条件”(Exit Cond.))中访问。\
这意味着您可以为每个迭代添加索引值，并在退出条件中检查其值，以控制所需的循环数。

>[!IMPORTANT]
>
> 连接到&#x200B;**退出条件**&#x200B;的节点 和&#x200B;**循环体**&#x200B;分支无法连接到图形的其他分支。

+++ 输入连接器

**初始化。** *变量类型*\
在第一个迭代之前计算的图形部分 — 即循环的开始。

**退出条件** *布尔值*\
循环停止所需的条件为true。 它会在每个迭代上重新计算。\
*注意：*&#x200B;最大迭代数仍限制为&#x200B;**最大迭代数**&#x200B;参数。

**循环正文** *变量类型*\
从循环中受益的图形。 它会在每个迭代上重新计算。

+++

+++ 参数

**最大 迭代** *整数*\
节点执行的最大迭代数。\
当先满足以下任一条件时，节点停止迭代：达到此最大数目或退出条件变为true 。\
可以通过将值设置为&#x200B;*-1*&#x200B;来禁用此最大值。 此时，只有退出条件才能停止迭代。

正在设置&#39;Max. 迭代的–1提高了小环路的性能，因为跟踪和更新的计数器少了一个。

但是，请注意节点的配置方式，因为这可能会产生&#x200B;**无限循环**，从而可能导致Designer无响应。

+++

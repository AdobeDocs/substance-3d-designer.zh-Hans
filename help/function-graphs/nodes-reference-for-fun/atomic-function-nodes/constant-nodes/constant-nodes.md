---
helpx_url: "https://helpx.adobe.com/cn/substance-3d-designer/function-graphs/nodes-reference-for-function-graphs/atomic-function-nodes/constant-nodes.html"
breadcrumb-title: ""
description: 访问Substance 3D Designer函数图形中的常量节点以定义常量值和参数。
helpx_creative_field: ""
helpx_description: Designer > Function graphs > Nodes reference for function graphs > Constant
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 常数
user-guide-description: ""
user-guide-title: ""
source-git-commit: 18c89f424367002db13a6cd646228e3795ce3155
workflow-type: tm+mt
source-wordcount: '582'
ht-degree: 0%
---

# 常数

常量节点是一种创建静态值的方法，供内部Substance函数图形使用。 与[变量](../../../../function-graphs/variables/variables.md)不同，它们无法在外部修改。

此外，本页还提供了有关每种数据类型和常见用例的一些额外信息。

## 整数

常量整数生成整数，步骤为1。

[可以将它们转换为Float，](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/cast-nodes/cast-nodes.md)，当执行任何比加法、减法和简单比较更复杂的操作时，建议执行此操作。

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![整数类型图标](constant-nodes.resources/fn-constant-integer.png "整数类型图标")

</td>
<td width="80%" style="border: 0;" valign="top">

**整数**

一个整数只有一个组件。 它可用作建立选区的索引，例如：

* 选择以下拉菜单形式呈现给用户的选项。 （请参阅[此页面](../../../../compositing-graphs/manage-parameters/exposing-a-parameter/exposing-a-parameter.md)中的“下拉列表”）
* 选择[多交换机](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/blending/multi-switch/multi-switch.md)节点的输入。

>[!IMPORTANT]
>
> 参数函数中的&#x200B;**负整数**&#x200B;是&#x200B;*不受支持的*。 请参阅[此页面](../../../../technical-issues/parameters-not-working/parameters-not-working-as-expected.md)的“技术问题”部分以获得解决方法。

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![整数2类型图标](constant-nodes.resources/fn-constant-integer2.png "整数2类型图标")

</td>
<td width="80%" style="border: 0;" valign="top">

**整数2**

整数2节点生成包含`(X, Y)`个组件的静态2组件整数向量。\
例如，在[Tile Generator](../../../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/tile-generator/tile-generator.md)中设置X和Y 2D拼贴。

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![整数3类型图标](constant-nodes.resources/fn-constant-integer3.png "整数3类型图标")

</td>
<td width="80%" style="border: 0;" valign="top">

**整数3**

整数3节点生成包含`(X, Y, Z)`个组件的静态3组件整数向量。

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![整数4类型图标](constant-nodes.resources/fn-constant-integer4.png "整数4类型图标")

</td>
<td width="80%" style="border: 0;" valign="top">

**整数4**

整数4节点生成包含`(X, Y, Z, W)`个组件的静态4组件整数向量。

</td>
</tr>
</table>

## float

常数Float生成小数，而不是整数，这意味着它们始终在小数符号之后具有值，可以按小于1的步长递增或递减。 （默认：0.01）

[Float可以转换为整数](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/cast-nodes/cast-nodes.md)，但会向上或向下四舍五入到最接近的整数，这意味着数据和准确性将丢失。

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![Float类型图标](constant-nodes.resources/fn-constant-float.png "Float类型图标")

</td>
<td width="80%" style="border: 0;" valign="top">

**Float**

float具有单个组件，为了简洁起见，名称中省略了(1)。 float非常常见，可用于任何需要以滑块或角度形式精确控制的值。\
您可以在几乎每个Node的参数中找到它。 这也是灰度值的首选数据类型！

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![Float2类型图标](constant-nodes.resources/fn-constant-float2.png "Float2类型图标")

</td>
<td width="80%" style="border: 0;" valign="top">

**Float2**

float2节点生成静态2分量Float向量。 组件命名为`X, Y`。\
它用于[采样坐标](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/sampler-nodes/sampler-nodes.md)和[变换偏移](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/transforms/transforms.md)

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![Float3类型图标](constant-nodes.resources/fn-constant-float3.png "Float3类型图标")

</td>
<td width="80%" style="border: 0;" valign="top">

**Float3**

float3节点生成静态3分量Float向量。 组件命名为`X,Y,Z`。\
它主要用来表示[3D比例坐标](../../../../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/cube-3d/cube-3d.md)，是一种无需Alpha数据即可存储颜色的简单方法。

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![Float4类型图标](constant-nodes.resources/fn-constant-float4.png "Float4类型图标")

</td>
<td width="80%" style="border: 0;" valign="top">

**Float4**

float4生成一个静态4组件FloatVector。组件名为`X,Y,Z,W`。\
这是存储和设置[颜色信息的首选方法，其中XYZW数据表示RGBA值。](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/uniform-color/uniform-color.md)

</td>
</tr>
</table>

## 其他

Substance函数图形内存在另外两种数据类型：布尔值和字符串。 在Designer版本6中，在[文本](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/text/text.md)节点旁引入了字符串。

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![布尔值类型图标](constant-nodes.resources/fn-constant-boolean.png "布尔值类型图标")

</td>
<td width="80%" style="border: 0;" valign="top">

**布尔值**

布尔值是最简单的数据类型，只知道两种状态： `True`或`False`、`1`或`0`。\
它用白色表示。 如果没有[强制转换](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/cast-nodes/cast-nodes.md)或使用[逻辑整数](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/logical-nodes/logical-nodes.md)，则无法在布尔值和节点之间进行交换。

这是使用[If/Else图形](../control-nodes/control-nodes.md#ifelse)控制函数或节点流量的绝佳方法。

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

![字符串类型图标](constant-nodes.resources/fn-constant-string.png "字符串类型图标")

</td>
<td width="80%" style="border: 0;" valign="top">

**字符串**

String节点生成静态String，即一段文本。\
它通常不能与其他函数节点结合使用。 其主要目标是作为[文本节点](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/text/text.md)的最终输出运行。

</td>
</tr>
</table>

---
helpx_url: "https://helpx.adobe.com/cn/substance-3d-designer/function-graphs/nodes-reference-for-function-graphs/atomic-function-nodes/function-nodes.html"
breadcrumb-title: ""
description: 访问Substance 3D Designer函数图形中的函数节点以调用和执行自定义函数图形。
helpx_creative_field: ""
helpx_description: Designer > Function graphs > Nodes reference for function graphs > Function
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 函数
user-guide-description: ""
user-guide-title: ""
source-git-commit: 18c89f424367002db13a6cd646228e3795ce3155
workflow-type: tm+mt
source-wordcount: '408'
ht-degree: 0%
---

# 函数节点

函数节点根据它们所代表的数学函数变换输入值。

虽然它们的输入连接器通常不键入，但它们不支持所有值类型。

## 节点列表

<table style="border: 0">
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![电源节点图标](function-nodes.resources/Pow_Node.jpg "电源节点图标")

</td>
<td width="75%" style="border: 0;" valign="top">

**电源**

返回第一个输入，其值为第二个输入的次方： `X^Y`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![2电源节点图标](function-nodes.resources/2Pow_Node.jpg "2电源节点图标")

</td>
<td width="75%" style="border: 0;" valign="top">

**2Pow**

返回其输入值的幂为2： `2^X`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![方形根节点图标](function-nodes.resources/SquareRoot_Node.jpg "方形根节点图标")

</td>
<td width="75%" style="border: 0;" valign="top">

**平方根**

返回其输入值的平方根： `√X`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![指数节点图标](function-nodes.resources/Exponential_Node.jpg "指数节点图标")

</td>
<td width="75%" style="border: 0;" valign="top">

**指数**

返回其输入值的指数值： `e^X`\
`e`约等于2.7182818。

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![对数节点图标](function-nodes.resources/Logarithm_Node.jpg "对数节点图标")

</td>
<td width="75%" style="border: 0;" valign="top">

**对数**

返回其输入值的自然对数： `ln(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![对数基2节点图标](function-nodes.resources/LogarithmBase2_Node.jpg "对数基2节点图标")

</td>
<td width="75%" style="border: 0;" valign="top">

**对数底2**

返回其输入值的基2对数： `log2(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![绝对节点图标](function-nodes.resources/Absolute_Node.jpg "绝对节点图标")

</td>
<td width="75%" style="border: 0;" valign="top">

**绝对**

返回其输入的绝对值： `abs(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Ceil节点图标](function-nodes.resources/Ceil_Node.jpg "Ceil节点图标")

</td>
<td width="75%" style="border: 0;" valign="top">

**Ceil**

向上舍入其输入值。 它返回不小于X的最小整数： `ceil(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![Floor节点图标](function-nodes.resources/Floor_Node.jpg "Floor节点图标")

</td>
<td width="75%" style="border: 0;" valign="top">

**Floor**

向下舍入其输入值。 它返回不大于X的最大整数： `floor(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![线性插值节点图标](function-nodes.resources/LinearInterpolation_Node.jpg "线性插值节点图标")

</td>
<td width="75%" style="border: 0;" valign="top">

**线性插值**

返回浮点值函数中两个值之间的线性插值： `(1 - X) * A + X * B`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![最小节点图标](function-nodes.resources/Minimum_Node.jpg "最小节点图标")

</td>
<td width="75%" style="border: 0;" valign="top">

**最小值**

返回两个输入值中的最低值： `min(A, B)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![最大节点图标](function-nodes.resources/Maximum_Node.jpg "最大节点图标")

</td>
<td width="75%" style="border: 0;" valign="top">

**最大**

返回两个输入值中的最高值： `max(A, B)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![余弦节点图标](function-nodes.resources/Cosine_Node.jpg "余弦节点图标")

</td>
<td width="75%" style="border: 0;" valign="top">

**余弦**

以弧度返回其输入值的余弦： `cos(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![正弦节点图标](function-nodes.resources/Sine_Node.jpg "正弦节点图标")

</td>
<td width="75%" style="border: 0;" valign="top">

**正弦**

以弧度返回其输入值的正弦： `sin(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![正切节点图标](function-nodes.resources/Tangent_Node.jpg "正切节点图标")

</td>
<td width="75%" style="border: 0;" valign="top">

**正切**

以弧度返回其输入值的正切： `tan(X)`

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![反正切2节点图标](function-nodes.resources/ArcTangent2_Node.jpg "反正切2节点图标")

</td>
<td width="75%" style="border: 0;" valign="top">

**弧形正切2**

返回输入2D矢量与水平方向之间的角度。

它是&#x200B;**笛卡尔**&#x200B;函数的倒数。\
不必像在通常的`atan2`函数中那样切换输入矢量的X和Y分量。

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![绝对节点图标](function-nodes.resources/Absolute_Node.jpg "绝对节点图标")

</td>
<td width="75%" style="border: 0;" valign="top">

**笛卡尔**

将极坐标转换为笛卡尔坐标。

它是&#x200B;**弧正切2**&#x200B;函数的倒数： `Length * Float2(cos(Angle), sin(Angle))`\
极坐标是指距原点的距离，以及距水平线的角度（以弧度为单位）。

</td>
</tr>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![随机节点图标](function-nodes.resources/Random_Node.jpg "随机节点图标")

</td>
<td width="75%" style="border: 0;" valign="top">

**随机**

返回介于0和输入值`X`之间的随机值

</td>
</tr>
</table>

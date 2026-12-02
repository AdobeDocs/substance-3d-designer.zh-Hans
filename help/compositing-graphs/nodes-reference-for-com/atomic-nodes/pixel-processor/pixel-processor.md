---
helpx_url: "https://helpx.adobe.com/cn/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/pixel-processor.html"
breadcrumb-title: ""
description: 使用自定义像素处理器来处理高级纹理操作，可以使用“表达式”节点处理各个像素。
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Pixel processor
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 像素处理器
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: dca782d34e74722a885501029add7863e005a53f
workflow-type: tm+mt
source-wordcount: '359'
ht-degree: 1%
---

# 像素处理器

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![原子节点：像素处理器](../atomic-nodes.resources/comp_pixelprocessor.png "原子节点：像素处理器"){width="200px"}

<b>进入：</b>个原子节点

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

生成图像，其中每个像素的值是指定的[Substance函数图形](../../../../function-graphs/the-function-graph/the-function-graph.md)的结果。

该像素处理器允许您在可选输入上为作为输出返回的每个像素执行自定义函数。

它是迄今为止最通用的节点，因为它允许运行任何数学运算并返回图形内的结果。

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="pixel-processor.resources/pixel-processor-tooltip.gif" alt="像素处理器工具提示" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

与[FX-Map](../../../../function-graphs/fxmaps/fxmaps.md)类似，它需要设置内部功能以执行任何操作。 该像素处理器与FX-Map的区别在于，它没有专注于使用多种功能控制图案形状和放置，而是置入图案。 相反，每个像素并行运行单个函数，其中每个像素不知道其相邻像素的计算结果。

该像素处理器类似于[值处理器](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/value-processor/value-processor.md)，它仅运行于单值，与像素处理器相比可提供很好的优化。

对于习惯于在基于节点的编辑器中创建[着色器](../../../../learning-tutorials/essentials/glossary/glossary.md#s)函数的任何人，该像素处理器应提供熟悉的环境。

>[!TIP]
>
> 有关像素处理器和[Substance函数图形](../../../../function-graphs/the-function-graph/the-function-graph.md)的入门，请参阅下面的[示例项目](#sample-projects)部分。
> 使用这类图形并执行数学运算对于从该节点中取出任何内容都是强制性的。
>
> [值处理器](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/value-processor/value-processor.md)节点也是了解的好起点。
> 
> 我们还建议熟悉[UV](../../../../learning-tutorials/essentials/glossary/glossary.md#u)、[纹理采样](../../../../learning-tutorials/essentials/glossary/glossary.md#t)和矢量的概念。


## 参数

|  |  |
| --- | --- |
| <b>颜色模式</b> *布尔值* | 在灰度图像和彩色输出图像之间切换。 |
| <b>每像素函数</b> *Float/Float4* | 输出图像中每个像素计算的[函数图形](../../../../function-graphs/the-function-graph/the-function-graph.md)Substance。   使用设置为<b>$pos</b>Float的[Get节点2](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/get-nodes/get-nodes.md)可访问当前像素的[规范化](../../../../learning-tutorials/essentials/glossary/glossary.md#n)位置。 |

## 输入连接器

|  |  |
| --- | --- |
| <b>输入图像#</b> *灰度/颜色* | 使用[示例颜色](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/sampler-nodes/sampler-nodes.md)或[示例灰度](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/sampler-nodes/sampler-nodes.md)节点访问指定索引输入中的值。 |


## 示例

*即将推出。*


## 示例项目

<table style="border: 0">
{{sample-pixel-processor}}
{{sample-pixel-processor-convolution}}
{{sample-pixel-processor-loop}}
{{sample-functions-in-sbs-graphs}}
</table>

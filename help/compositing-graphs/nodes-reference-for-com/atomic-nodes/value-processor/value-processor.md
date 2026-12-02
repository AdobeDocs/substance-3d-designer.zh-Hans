---
helpx_url: "https://helpx.adobe.com/cn/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/value-processor.html"
breadcrumb-title: ""
description: 使用值处理器节点通过数学运算处理和处理纹理值以进行自定义调整。
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Value processor
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 值处理器
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: dca782d34e74722a885501029add7863e005a53f
workflow-type: tm+mt
source-wordcount: '170'
ht-degree: 3%
---

# 值处理器

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![原子节点：值处理器](../atomic-nodes.resources/comp_valueprocessor.png "原子节点：值处理器"){width="200px"}

<b>进入：</b>个原子节点

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

计算[Substance函数图形](../../../../function-graphs/the-function-graph/the-function-graph.md)并输出其结果。

它与[像素处理器](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/pixel-processor/pixel-processor.md)类似，不同之处在于它不是计算每个像素的函数，而是计算单个值，使它[在Substance图形](../../../../compositing-graphs/values-compositing-graphs/values-in-substance-compositing-graphs.md)中可用。

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="value-processor.resources/value-processor-tooltip.gif" alt="价值处理器工具提示" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>


>[!TIP]
>
> 此节点是了解[Substance函数图形](../../../../function-graphs/the-function-graph/the-function-graph.md)的良好起点。
> 此外，还要考虑到使用这种图形并执行数学运算对于从这个节点中取出任何东西都是必需的。
> 
> [像素处理器](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/pixel-processor/pixel-processor.md)节点页提供了使用函数图形的有用示例项目。


## 参数

|  |  |
| --- | --- |
| <b>函数</b>值处理器 *任何可用的值类型* | 计算[Substance函数图形](../../../../function-graphs/the-function-graph/the-function-graph.md)以计算输出值。 |

## 输入连接器

|  |  |
| --- | --- |
| <b>输入图像#</b> *灰度/颜色* | 使用[示例颜色](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/sampler-nodes/sampler-nodes.md)或[示例灰度](../../../../function-graphs/nodes-reference-for-fun/atomic-function-nodes/sampler-nodes/sampler-nodes.md)节点访问指定索引输入中的值。 |


## 示例

*即将推出。*

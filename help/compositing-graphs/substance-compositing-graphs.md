---
helpx_url: "https://helpx.adobe.com/cn/substance-3d-designer/substance-compositing-graphs.html"
breadcrumb-title: ""
description: 了解Substance 3D Designer中的Substance合成图形，用于创建程序化纹理和材料工作流程。
helpx_creative_field: ""
helpx_description: Designer > Substance graphs
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Substance 图形
user-guide-description: ""
user-guide-title: ""
source-git-commit: 5dace66171739a8e00f6272f2698c3e293365bb1
workflow-type: tm+mt
source-wordcount: '347'
ht-degree: 1%
---

# Substance 图形

<table>
<tr style="border: 0;">
<td width="20%" style="border: 0;" valign="top">

[![](substance-compositing-graphs.resources/graph-5.png){width="120px"}](https://substance3d.adobe.com/)

</td>
<td width="80%" style="border: 0;" valign="top">

图形是在Substance 3D Designer中创建的图形的主要类型。 其目的是&#x200B;**生成和处理不受设置分辨率、颜色或形状限制的2D图像数据**。 这些模板是用途极为广泛的图像处理和生成工具，而不仅仅是静态的预设置结果。

结果可以表现为简单的黑白图案、只在其他图像上运行并且不单独生成内容的滤镜，或者甚至是具有多个通道的完整材料。

图形是[最广泛支持的图形类型](../before-you-start/overview/overview.md)，可以导出并在大量不同的工作流程中使用。

</td>
</tr>
</table>

## 示例

在下面您可以找到一些常见用例的典型示例。

+++ 简单形状

![图形中的简单形状](substance-compositing-graphs.resources/simpleshape.png "Substance图形中的简单形状"){width="80%" zoomable="yes" align="center"}

通过生成[一段文本](../compositing-graphs/nodes-reference-for-com/atomic-nodes/text/text.md)和[圆盘形状](../compositing-graphs/nodes-reference-for-com/node-library/texture-generators/patterns/shape/shape.md)、[从圆盘中提取边缘](../compositing-graphs/nodes-reference-for-com/node-library/filters/effects/edge-detect/edge-detect.md)以及最后[将它们混合在一起](../compositing-graphs/nodes-reference-for-com/atomic-nodes/blend/blend.md)（将它们设置为最终[输出](../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md)），可以创建贴花的简单蒙版形状。

带有编号的文本或边缘的Thickness可在外部公开，使其成为更动态的图形。

+++

+++ 调整滤镜

![图形中的调整滤镜](substance-compositing-graphs.resources/simplefilter.png "Substance图形中的调整滤镜"){width="80%" zoomable="yes" align="center"}

滤镜图形将法线图作为[输入](../compositing-graphs/nodes-reference-for-com/atomic-nodes/input-color/input-color.md)（使用自定义预览），[将其转换为弯曲](../compositing-graphs/nodes-reference-for-com/node-library/filters/effects/curvature-smooth/curvature-smooth.md)，然后[调整对比度](../compositing-graphs/nodes-reference-for-com/node-library/filters/adjustments/histogram-scan/histogram-scan.md)以创建凸边蒙版作为最终[输出](../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md)。

可以公开“直方图”中设置的对比度值，使其与动态输入槽相结合，成为简单但有用的滤镜。

+++

+++ 完整材料

![图形中的完整材料](substance-compositing-graphs.resources/simplematerial.png "Substance图形中的完整材料"){width="80%" zoomable="yes" align="center"}

更复杂的图形[混合两个基础材质](../compositing-graphs/nodes-reference-for-com/node-library/material-filters/blending-material/material-blend/material-blend.md)。 一个[基础材质](../compositing-graphs/nodes-reference-for-com/node-library/material-filters/pbr-utilities/base-material/base-material.md)保持简单，另一个使用一些自定义输入来添加兴趣。 蒙版用于确定两个材料中的哪一个在设置为最终[输出](../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md)之前出现在哪里。

此示例使用[链接创建模式](../interface/the-graph-view/link-creation-modes/link-creation-modes.md)来简化使用多个链接的过程。

+++

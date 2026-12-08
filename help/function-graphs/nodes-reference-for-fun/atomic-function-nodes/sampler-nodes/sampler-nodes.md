---
helpx_url: "https://helpx.adobe.com/cn/substance-3d-designer/function-graphs/nodes-reference-for-function-graphs/atomic-function-nodes/sampler-nodes.html"
breadcrumb-title: ""
description: 访问Substance 3D Designer函数图形中的sampler节点以对纹理进行采样并提取颜色值。
helpx_creative_field: ""
helpx_description: Designer > Function graphs > Nodes reference for function graphs > Samplers
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 采样器
user-guide-description: ""
user-guide-title: ""
source-git-commit: 18c89f424367002db13a6cd646228e3795ce3155
workflow-type: tm+mt
source-wordcount: '386'
ht-degree: 1%
---

# Sampler节点

这些节点在提供的2D坐标处对输入图像中的值进行采样：

**样本灰色**&#x200B;对灰度图像中输入&#x200B;**位置**&#x200B;处的明亮度值进行采样，并将其输出为&#x200B;**Float**&#x200B;值。

**示例颜色**&#x200B;对彩色图像中的输入&#x200B;**位置**&#x200B;处的RGBA值进行采样，并将其输出为&#x200B;**Float4**&#x200B;值，其中R、G、B和A组件分别映射到X、Y、Z和W组件。

![Sampler节点](sampler-nodes.resources/image2016-1-12-14-45-43.png "Sampler节点"){width="80%" zoomable="yes" align="center"}

<table style="border: 0">
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

坐标从输入的左上角开始，水平和垂直范围介于0和1之间。

超出此范围的位置将根据所选的&#x200B;**寻址模式**&#x200B;进行处理（请参阅下文）。

</td>
<td width="30%" style="border: 0;" valign="top">

![像素坐标](sampler-nodes.resources/samplercoords.png "像素坐标")

</td>
</tr>
</table>

>[!NOTE]
>
> **位置**&#x200B;输入应为Float2值，其中图像的X和Y坐标分别映射到值的X和Y组件

## 参数

+++ 输入图像

用于选择要用于采样的节点输入。

该列表会动态适应当前连接的输入。 这意味着在连接节点输入时会添加条目。

输入的编号从0开始，因此连接到节点第一个输入的图像列为&#x200B;*输入图像0*。

+++

+++ 筛选模式

用于定义在取样图像中的像素由于分辨率差异而无法精确映射到输出图像时如何处理插值。

**最接近**\
像素将在匹配坐标处映射到目标&#x200B;*“原样”*。 如果目标的分辨率较低，则可以完全忽略像素。 如果目标具有更高分辨率，则将映射到覆盖其范围的所有像素。 输出更清晰&#x200B;**，看起来略有&#x200B;*锯齿*。

**筛选**\
对源图像应用筛选处理，以便将其像素映射到目标分辨率，从而使&#x200B;*像素之间的过渡变平滑*。 输出为&#x200B;*更平滑*，看起来略有&#x200B;*模糊*。

+++

+++ 编址模式

控制如何处理`[0;1]`范围之外的位置值。

**重复**\
随着值的增加，在`[0;1]`范围内循环。\
例如：3.4是0.4，-1.7是0.3。

**钳制到边缘**\
将超出范围`[0;1]`的值钳制到其最接近的限制。\
例如：.3.4为1，-1.7为0。

+++

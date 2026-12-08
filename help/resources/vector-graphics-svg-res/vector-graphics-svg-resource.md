---
helpx_url: "https://helpx.adobe.com/cn/substance-3d-designer/resources/vector-graphics-svg-resource.html"
breadcrumb-title: ""
description: 在Substance 3D Designer中导入SVG矢量图形并将其用作资源，以创建程序化材料。
helpx_creative_field: ""
helpx_description: Designer > Resources > Vector graphics (SVG) resource
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 矢量图形 (SVG) 资源
user-guide-description: ""
user-guide-title: ""
source-git-commit: 4ca3aaa4c93c8923641a521ebb09d596e59a7b7c
workflow-type: tm+mt
source-wordcount: '792'
ht-degree: 1%
---

# 矢量图形 (SVG) 资源

Substance 3D Designer通过矢量图形格式（可缩放矢量图形）支持有限类型的SVG和功能集。 SVG文件可以作为外部资源引入，也可以直接在Designer中创建。

导入或创建时，它们的数据将直接序列化到包数据中，因此不需要外部文件。 然后，可以使用[矢量编辑2D 视图](../../resources/vector-graphics-svg-res/vector-editing-tools/vector-editing-tools.md)在工具中编辑它们。

矢量图形可以在Substance图形中使用，例如通过[SVG节点](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/svg/svg.md)，该节点将[栅格化](../../learning-tutorials/essentials/glossary/glossary.md#r)为像素。

>[!TIP]
>
> **Adobe Illustrator文件** (`.ai`)可以导入到Designer中，请参阅下面的[Illustrator文件中的位图资源](#bitmap-resources-from-illustrator-files)。


## 属性

包中的SVG资源具有许多可以自定义的属性。 大多数属性没有主要用途，用于库滤镜，但少数会影响渲染质量。

| 属性名称 | 目的 |
| :-- | :-- |
| **标识符** | 用于引用包中的SVG资源，必须是唯一的。 |
| **文件路径** | 资源引用的SVG文件的磁盘路径。 |
| **描述** | 此资源的[资源管理器](../../interface/the-explorer-window/the-explorer-window.md)和[库](../../interface/the-library/the-library.md)工具提示中显示的说明。 |
| **类别** | 用于[&#128279;](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md)排序和整理[库](../../interface/the-library/the-library.md)中的资源。 |
| **标签** | 用于[&#128279;](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md)排序和整理[库](../../interface/the-library/the-library.md)中的资源。 |
| **作者** | 用于[&#128279;](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md)排序和整理[库](../../interface/the-library/the-library.md)中的资源。 |
| **作者URL** | 用于[&#128279;](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md)排序和整理[库](../../interface/the-library/the-library.md)中的资源。 |
| **标签** | 用于[&#128279;](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md)排序和整理[库](../../interface/the-library/the-library.md)中的资源。 |
| **用户数据** | 可选的额外数据，不用于矢量图形。 |
| **在库中显示** | 确定SVG资源是否应在[库视图](../../interface/the-library/the-library.md)中隐藏。 |
| **矢量图形质量** | 影响渲染品质。 此范围不是线性的，在0.5时达到最佳质量。 |


## SVG创作

由于Designer仅支持一组有限的功能，因此您需要注意所使用的视觉功能。

一般来说，以下条件成立：

* 仅保证简单的基本形状和路径能够正确绘制
* 支持描边，但只生成1像素宽的描边，并忽略描边样式
* 虚线样式一定会断开
* 文本需要转换为要渲染的路径/轮廓
* 不支持以下功能：
  * [复合路径](https://helpx.adobe.com/ie/illustrator/desktop/manage-objects/reshape-transform-objects/create-compound-paths.html)
  * 高级功能，例如渐变
  * CSS属性的样式元素


## 建议的导出选项

每个应用程序的导出选项略有不同：

<table style="border: 0">
<tr style="border: 0">
<td width="70%" style="border: 0" valign="top">

### Adobe Illustrator

如果您注意以下选项，[Adobe Illustrator](https://www.adobe.com/cn/products/illustrator.html)允许对您的SVG导出进行最大程度的控制。

* **另存为**，*不是*“导出为”！
* **描边**&#x200B;不受良好支持，请使用`Object > Path > Outline Stroke`以可靠地显示它们。
* **SVG配置文件**&#x200B;无关紧要，但`Tiny`配置文件将（大部分）默认为绝对正确的设置
* **字体**：转换为轮廓
* **CSS属性：**&#x200B;任何选项&#x200B;*除*“样式元素”之外
* **保留Illustrator编辑功能**：未选中
* **响应**：未选中

右侧的图像显示了推荐的导出选项。

>[!IMPORTANT]
>
> 画板可能会影响生成的SVG文件的结果。 某些Illustrator文件模板会引入多个画板。\
> 尝试仅保留一个已正确裁剪的画板，并在画板窗口中将其保存为SVG时进行选择。

</td>
<td width="30%" style="border: 0" valign="top">

![SVG导出选项](vector-graphics-svg-resource.resources/svg-export-options-ai.jpg "IllustratorSVG导出选项"){zoomable="yes" align="center"}
*单击以放大*

</td>
</tr>
</table>

### Inkscape

Inkscape可本机存储为SVG，但对文件格式的控制较少。 Inkscape文件将主要在应用程序中本地运行，但存在一些限制：

* 在Substance 3D Designer中，描边仅以1px宽度显示，使用&#x200B;**路径>描边到路径**&#x200B;可使描边正常工作，
* 文本将不起作用，请使用&#x200B;**路径>对象到路径**&#x200B;来获取要使用的文本。

### Adobe Photoshop

Photoshop的SVG导出器(`File > Export > Export as..`)非常有限，目前无法为Substance 3D Designer生成正确的结果。 您可以获取形状和路径信息，但样式始终保存为Elements，这样不兼容。

它可用于简单的黑白形状蒙版，解决方法是使用[Alpha拆分](../../compositing-graphs/nodes-reference-for-com/node-library/filters/channels/alpha-split/alpha-split.md)从SVG提取Alpha。

或者，也可以将Photoshop导出的SVG[导入](../../resources/importing-linking-and-new/importing-linking-and-new-resources.md)，这样您就可以[在应用程序内本地编辑样式信息。](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/svg/svg.md)

>[!TIP]
>
> 可在Designer中导入&#x200B;**Photoshop文件** (`.psd`)，其中的图层将被提取并转换为[位图资源](../bitmap-resource/bitmap-resource.md)。\
> 图层中存在的任何矢量图形都将被栅格化。
>
> 在专用页面中了解更多信息： [导入Photoshop文件](../psd-resource/psd-resource.md)。



## 来自Illustrator文件的位图资源

<table style="border: 0;">
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![ai-filetype-icon.png](vector-graphics-svg-resource.resources/ai-filetype-icon.png){width="64"}

</td>
<td width="70%" style="border: 0;" valign="top">

可将Adobe Illustrator (`.ai`)文件导入Designer。 这些文件中包含的画板将被提取、栅格化并转换为位图资源。

此方法涉及栅格化画板，其中所有视觉特征都保持不变（渐变、描边、图案、效果……） 但代价是丢弃矢量信息。

在专用页面中了解更多信息： [导入Illustrator文件](../ai-artboard-resource/ai-artboard-resource.md)

</td>
</tr>
</table>

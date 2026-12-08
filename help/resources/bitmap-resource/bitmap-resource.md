---
helpx_url: "https://helpx.adobe.com/cn/substance-3d-designer/resources/bitmap-resource.html"
breadcrumb-title: ""
description: 了解如何在Substance 3D Designer中导入、创建和使用位图资源以创建基于纹理的材料。
helpx_creative_field: ""
helpx_description: Designer > Resources > Bitmap resource
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 位图资源
user-guide-description: ""
user-guide-title: ""
source-git-commit: 321f200d947104d22d1df19522750b4cb060bbf0
workflow-type: tm+mt
source-wordcount: '545'
ht-degree: 1%
---

# 位图资源

位图资源是[包](../../learning-tutorials/essentials/glossary/glossary.md#p)中的资源。

它可以通过[位图图形](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/bitmap/bitmap.md)用于Substance节点，作为[Baker](../../bakers/bakers.md)中的输入进行馈送，直接作为[3D 视图](../../interface/3d-view/3d-view.md)中的纹理进行应用……


## 存储

位图通常是Designer处理的最大的资源。 因此，您最好了解Designer如何处理这两个主要文件类型的文件。

### 在Substance 3D文件中(SBS)

位图在SBS中的存储方式取决于您是否[链接或导入这些位图](../../resources/importing-linking-and-new/importing-linking-and-new-resources.md)，请确保您首先熟悉该概念。\
可以使用[位图绘画工具](../../resources/bitmap-resource/bitmap-painting-tools/bitmap-painting-tools.md)编辑创建或导入的位图。

与SVG(矢量图形)资源不同，位图始终存储在外部：
* **链接的**&#x200B;位图在其磁盘上的当前位置被就地引用，而Designer将对那个位置的引用保留在包数据中。
* 新包中的&#x200B;**创建或导入的**&#x200B;位图将保存在临时位置，直到包文件保存到磁盘为止。 保存到磁盘后，位图将存储在包旁边的`<package_name>.resources`文件夹中。

### 在Substance 3D资源中(SBSAR)

在[SBSAR文件](../../compositing-graphs/publishing-asset-files/publishing-substance-3d-asset-files-sbsar.md)中，图形结果中主要涉及的位图已&#x200B;*嵌入*&#x200B;该文件中。 这意味着它们会对最终的SBSAR文件大小产生很大影响。

>[!TIP]
>
> 有关此影响的更多信息，请参阅[最佳实践](../../learning-tutorials/essentials/best-practices/best-practices.md)部分的[文件大小缩减准则](../../learning-tutorials/essentials/best-practices/filesize-reduction-gui/filesize-reduction-guidelines.md)页面。\
> 该页面提供了最大程度减少嵌入到SBSAR文件中的位图文件大小的建议。


## 文件类型、颜色模式和分辨率

虽然支持许多图像文件类型，但请选择最适合您用例的图像文件类型。\
相关标准包括：
* **压缩：**&#x200B;无损与有损压缩，以及对文件大小的影响。
* **位深度：**&#x200B;支持平滑渐变、浮点精度和HDR图像。
* **色彩模式：** RGB、RGBA、灰度。


## 属性

包中的位图资源具有许多可以自定义的属性。\
大多数属性没有主要用途，用于库过滤器，但少数属性会影响文件大小。

| 名称 | 描述 |
| :-- | :-- |
| **标识符** | 用于引用包中的位图资源，必须是唯一的。 |
| **文件路径** | 资源引用的位图的磁盘路径。 |
| **描述** | 此资源的[资源管理器](../../interface/the-explorer-window/the-explorer-window.md)和[库](../../interface/the-library/the-library.md)工具提示中显示的说明。 |
| **类别** | 用于[&#128279;](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md)排序和整理[库](../../interface/the-library/the-library.md)中的资源。 |
| **标签** | 用于[&#128279;](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md)排序和整理[库](../../interface/the-library/the-library.md)中的资源。 |
| **作者** | 用于[&#128279;](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md)排序和整理[库](../../interface/the-library/the-library.md)中的资源。 |
| **作者URL** | 用于[&#128279;](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md)排序和整理[库](../../interface/the-library/the-library.md)中的资源。 |
| **标签** | 用于[&#128279;](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md)排序和整理[库](../../interface/the-library/the-library.md)中的资源。 |
| **用户数据** | 可选的额外数据，不用于位图。 |
| **在库中显示** | 确定是否应在[库视图](../../interface/the-library/the-library.md)中隐藏位图。 |
| **位图格式** | 无论是Raw还是Jpeg，都对SBSAR文件的大小有着非常大的影响。 请参阅我们的[文件大小缩减准则](../../learning-tutorials/essentials/best-practices/filesize-reduction-gui/filesize-reduction-guidelines.md)以了解详情。 |
| **位图压缩品质** | 仅对Jpeg压缩产生影响，决定品质/文件大小平衡。 |


## 来自Photoshop和Illustrator文件的位图资源

<table style="border: 0;">
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

![psd-filetype-icon.png](bitmap-resource.resources/psd-filetype-icon.png){width="64"}
![ai-filetype-icon.png](bitmap-resource.resources/ai-filetype-icon.png){width="64"}

</td>
<td width="70%" style="border: 0;" valign="top">

Adobe Photoshop (`.psd`)和Adobe Illustrator (`.ai`)文件可以导入到Designer中。 这些文件中包含的图层和画板将被提取并转换为位图资源。

在专用页面中了解更多信息：
* [导入Photoshop文件](../psd-resource/psd-resource.md)
* [导入Illustrator文件](../ai-artboard-resource/ai-artboard-resource.md)

</td>
</tr>
</table>

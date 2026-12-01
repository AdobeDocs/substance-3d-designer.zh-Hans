---
helpx_url: "https://helpx.adobe.com/cn/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/bitmap.html"
breadcrumb-title: ""
description: 使用“位图”节点可以导入位图图像，并将其用作Substance合成图形中的纹理。
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Bitmap
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 位图
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: dca782d34e74722a885501029add7863e005a53f
workflow-type: tm+mt
source-wordcount: '656'
ht-degree: 0%
---

# 位图

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![原子节点：位图](../atomic-nodes.resources/comp_bitmap.png "原子节点：位图"){width="200px"}

<b>进入：</b>个原子节点

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

将[位图资源](../../../../resources/bitmap-resource/bitmap-resource.md)加载到图形中。

此节点用于将[位图](../../../../learning-tutorials/essentials/glossary/glossary.md#b)导入您的图形中，或用于创建一个新的位图以用于[位图绘画工具](../../../../resources/bitmap-resource/bitmap-painting-tools/bitmap-painting-tools.md)。

创建此节点有几种方法，所有这些方法都需要您了解[链接和导入资源之间的区别。](../../../../resources/importing-linking-and-new/importing-linking-and-new-resources.md)

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="bitmap.resources/bitmap-tooltip.gif" alt="位图工具提示" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

您可以从头开始创建节点，也可以将受支持图形视图的[位图](../../../../learning-tutorials/essentials/glossary/glossary.md#b)拖放到节点中。

>[!TIP]
>
> 可以使用[2D 视图](../../../../interface/2d-view/2d-view.md)停放区中的[位图绘画](../../../../resources/bitmap-resource/bitmap-painting-tools/bitmap-painting-tools.md)绘制所生成或导入的8位位位图。

>[!IMPORTANT]
>
> 此节点依赖于外部资源，因此在使用它们时需要注意以下几点：
> 
> * 位图节点可以返回彩色或灰度，但即使资源是灰度位图，也默认为彩色。 这可能会影响图形性能和复杂性，因此请始终确保根据需要切换到“灰度”[颜色模式](#parameters)。
> * 删除位图节点不会删除[包](../../../../learning-tutorials/essentials/glossary/glossary.md#p)中的[位图资源](../../../../resources/bitmap-resource/bitmap-resource.md)，您必须在[资源管理器](../../../../interface/the-explorer-window/the-explorer-window.md)中手动执行此操作。
> * 另一方面，删除资源管理器中的[位图资源](../../../../resources/bitmap-resource/bitmap-resource.md)时要小心：由于它保留在缓存中，因此它仍然可以在该会话的图形中使用，但下次加载[包](../../../../learning-tutorials/essentials/glossary/glossary.md#p)时，该资源将被标记为缺失。
> * 当图形[已准备就绪](../../../../learning-tutorials/essentials/glossary/glossary.md#c)时，位图分辨率将在图形内固定为它的分辨率，而不是基于它的原始大小。 建议确保Bitmap节点的“Output size”[基参数](../../../../learning-tutorials/essentials/glossary/glossary.md#b)使用“Absolute”[继承方法](../../../../learning-tutorials/essentials/glossary/glossary.md#i)，并且在该节点后跟一个设置为“相对于父代”的[变换2D](../../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/transformation-2d/transformation-2d.md)节点（即宿主图形的分辨率）。


## 参数

|  |  |
| --- | --- |
| <b>色彩模式</b><br>布尔值 | 确定节点的输出类型，以返回彩色或灰度。 |
| <b>PKG资源路径</b><br>字符串 | 节点引用的[位图资源](../../../../resources/bitmap-resource/bitmap-resource.md)的路径。   建议不要手动键入，而是从资源管理器复制资源并将其粘贴到参数文本字段中，或者将位图资源直接从[节点](../../../../interface/the-explorer-window/the-explorer-window.md)拖放到图形中的Bitmap资源管理器上。 |
| <b>调整大小模式</b><br>整数 | 控制如何在输出画布中调整位图的大小：<ul><li><b>拉伸：</b>拉伸位图以完全填充画布。</li><li><b>保持长宽比：</b>缩放图像以适合画布，同时保持原始长宽比。</li><li><b>不调整大小：</b>不缩放位图。 如果位图比画布大，则会裁剪该位图。</li></ul> |
| <b>调整方法</b><br>整数 | 调整位图大小时筛选位图的方法：<ul><li><b>平滑：</b>应用双线性的筛选将像素内插到其相邻像素中，以获得更平滑但更模糊的外观。</li><li><b>最接近：</b>按原样应用最接近像素的值，使外观更加清晰且呈锯齿状。</li></ul> |
| <b>对齐</b><br>整数 | 当位图未填充时，在输出画布中定位该位图的方法：<ul><li><b>居中：</b>将位图与输出画布中心对齐</li><li><b>左上：</b>将位图与输出画布的左上角对齐</li></ul><i>注意：</i>当<b>调整大小模式</b>设置为<code>拉伸时，将忽略此参数</code>. |
| <b>填充颜色</b><br>Float4 | 当位图未覆盖整个输出时，用于填充空白空间的颜色。<br><br><i>注意：</i>当<b>调整大小模式</b>设置为<code>拉伸时，将忽略此参数</code>. |


## 其他功能

### 位图绘画工具

位图可以在Designer中进行编辑。 了解有关[此部分](../../../../resources/bitmap-resource/bitmap-painting-tools/bitmap-painting-tools.md)中编辑工具的更多信息。

### UDIM上下文

在UDIM上下文中使用Substance图形时，引用设置为UDIM模板的位图资源的位图节点将自动为当前UDIM 平铺选择正确的图像。


## 示例

<table style="table-layout:fixed">
    <tr style="border: 0;">
        <td style="border: 0;">
            <img src="bitmap.resources/bitmap-stretch.png" class="modal-image" alt="调整大小模式：拉伸" />
            <i>调整大小模式：拉伸</i>
        </td>
        <td style="border: 0;">
            <img src="bitmap.resources/bitmap-keep-aspect-ratio.png" class="modal-image" alt="调整大小模式：保持长宽比" />
            <i>调整大小模式：保持长宽比</i>
        </td>
        <td style="border: 0;">
            <img src="bitmap.resources/bitmap-no-resize.png" class="modal-image" alt="调整大小模式：不调整大小" />
            <i>调整大小模式：不调整大小</i>
        </td>
    </tr>
</table>

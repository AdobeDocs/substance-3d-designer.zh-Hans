---
helpx_url: "https://helpx.adobe.com/cn/substance-3d-designer/substance-compositing-graphs/exporting-bitmaps.html"
breadcrumb-title: ""
description: 了解如何从Substance合成图形导出纹理和位图，以便在外部应用程序和工作流程中使用。
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Exporting Bitmaps
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 导出位图
user-guide-description: ""
user-guide-title: ""
source-git-commit: 4ca3aaa4c93c8923641a521ebb09d596e59a7b7c
workflow-type: tm+mt
source-wordcount: '601'
ht-degree: 2%
---

# 导出位图

<table style="table-layout: fixed; border: 0;">
<tr style="border: 0;">
<td width="30%" style="border: 0;" valign="top">

本页介绍了Substance 3D Designer如何导出为多种不同的位图文件格式，以及如何批量导出多个UV拼贴。如果要[导出到PSD文件](../exporting-psd-files/exporting-psd-files.md)，请为此创建一个单独的专用页。

</td>
<td width="70%" style="border: 0;" valign="top">

![导出简化](exporting-bitmaps.resources/exportflow.png "导出简化")

</td>
</tr>
</table>


## 导出概念

导出位图时，最好记住下列要点：

* 您&#x200B;**从图形**&#x200B;导出，而不是从包导出。 包不会自行生成图像内容。
* 导出的位图数（和分辨率）由图形的&#x200B;**输出**&#x200B;决定。
* 已为所有输出/位图设置Filetype。
* 导出不同于[发布](../publishing-asset-files/publishing-substance-3d-asset-files-sbsar.md)，请确保您充分理解其中的差异！

## 显示“导出输出”对话框

准备好导出后，有两种方法可访问导出对话框：

<table style="table-layout: fixed; border: 0;">
<tr style="border: 0;">
<td style="border: 0;" valign="top">

在[资源管理器](../../interface/the-explorer-window/the-explorer-window.md)窗口中，右键单击要导出的图形，然后选择&#x200B;**“将输出导出为位图”**

![](exporting-bitmaps.resources/export-explorer.gif){zoomable="yes"}

</td>
<td style="border: 0;" valign="top">

在[图形视图](../../interface/the-graph-view/the-graph-view.md)中，单击“工具”按钮![](exporting-bitmaps.resources/tools-button.png)并选择&#x200B;**“导出输出……”**

![](exporting-bitmaps.resources/export-graph.gif){zoomable="yes"}

</td>
</tr>
</table>

## 导出纹理

默认情况下，“导出输出”对话框打开到“纹理”选项卡，通过该选项卡，您可以导出图形的纹理输出。
它为您提供了用于自定义导出的选项。

1. **目标：**&#x200B;要保存的所有文件的位置。
2. **格式：**&#x200B;文件类型用于所有导出的文件。
3. **模式：**&#x200B;基于元数据关键字生成文件类型的泛型方法。 为了验证，下面显示了基于第一个输出的文件名示例。\
   下面列出了所有可用选项：
   * `$(graph)` — 当前图形的名称
   * `$(identifier)` — 当前输出的标识符
   * `$(description)` — 当前输出的说明
   * `$(label)` — 当前输出的标签
   * `$(user\_data)` — 当前输出的自定义用户数据
   * `$(group)` — 当前输出的输出组
   * `$(colorspace)` — 当前输出的色彩空间（仅适用于&#x200B;*OCIO*&#x200B;和&#x200B;*AdobeACE* [色彩管理](../../color-management/color-management.md)模式）
4. **输出：**&#x200B;打开或关闭图形中的特定输出和输出组。 按钮可以全部打开或关闭。 仅更改一个位图时有用。
5. **自动导出：**&#x200B;切换按钮，用于在更改后立即启用自动重新导出图形输出。 仅适用于当前图形。 可能很重且速度较慢，具体取决于设置。
6. **导出：**&#x200B;使用当前设置导出，或关闭对话框。

![导出输出对话框](exporting-bitmaps.resources/fromgraph-1.png "导出输出对话框"){align="center"}

>[!INFO]
> 
> 纹理将按照图形中计算的分辨率导出，该分辨率通常继承自图形的父分辨率。 转到[输出大小](../../compositing-graphs/output-size/output-size.md)页面，了解有关如何在图形中计算图像分辨率的更多信息。

## 批量纹理

在Designer中使用UV拼贴网格时，“导出”对话框的使用方式略有不同，允许一次批量导出多个UV拼贴。 确保您了解此工作流程，并且已将[图形](../../compositing-graphs/substance-compositing-graphs.md)正确分配给一个或多个UV磁贴。\
使用“批处理”选项卡还可以更快地以不同于工作（父）分辨率的分辨率导出图形。

使用上面详述的相同方法启动对话框，只需确保右键单击资源管理器中分配了UV磁贴的图形&#x200B;*上的*，或者使用“工具”按钮时&#x200B;*在图形视图中打开了分配了UV磁贴的特定图形*。

1. **批处理纹理：**&#x200B;请确保选择此选项卡，而不是标准&#x200B;**纹理**&#x200B;选项卡，否则选项2-3将不可用。
2. **UV 平铺：**&#x200B;与输出一样，允许您打开或关闭特定UV 平铺的导出。
3. **[输出大小](../../compositing-graphs/output-size/output-size.md)：**&#x200B;覆盖导出分辨率，允许您以最大大小导出时更小、更高效率地工作。

![批量导出输出对话框](exporting-bitmaps.resources/batch.png "批量导出输出对话框"){align="center"}

## MaterialX

转到[专用页面](../export-materialx/export-materialx.md)，了解如何将图形输出导出为[MaterialX](../../learning-tutorials/essentials/glossary/glossary.md#m)。

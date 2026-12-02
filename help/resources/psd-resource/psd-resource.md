---
hold: true
title: 导入Photoshop文件
description: Designer >资源>导入Photoshop文件
source-git-commit: 2b17a030b82d3a96f02aa4c0c1bef76c6526df65
workflow-type: tm+mt
source-wordcount: '641'
ht-degree: 0%
---

# 导入Photoshop文件

<table style="border: 0;">
<tr style="border: 0;">
<td width="15%" style="border: 0;" valign="top">

<img src="psd-resource.resources/psd-filetype-icon.png" alt="Adobe Illustrator文件图标">

</td>
<td width="85%" style="border: 0;" valign="top">

Designer支持将Adobe Photoshop文件(`.psd`)的画布和图层提取到[位图资源](../../resources/bitmap-resource/bitmap-resource.md)中。

[图层](https://helpx.adobe.com/cn/photoshop/desktop/create-manage-layers/get-started-layers/layers-overview.html)是Photoshop文件中图稿的单个组件。 每个图层都被提取到一个单独的位图资源中。

</td>
</tr>
</table>


## 导入图层

<table style="border: 0;">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

可通过以下任一方式触发图层提取：
* 正在将`.psd`文件放入资源管理器中的包或文件夹中
* 正在将`.psd`文件放入图形
* 使用资源管理器中包或文件夹的上下文菜单中的&#x200B;**链接>位图**&#x200B;操作

将会打开&#x200B;**选择图像**&#x200B;对话框，允许您选择要提取到位图资源的图层。\
Photoshop文件的顶部项目是画布，即图稿的拼合版本。 其他项目为各个图层。

**完整帧**&#x200B;选项允许在完整画布的范围内提取图层，而不是提取其离散定界框。\
这对于保留到达画布边界的图层的相对位置非常有用。

>[!INFO]
> 
> 图层提取由名为`psdparse`的专用工具完成。 在加载`.psd`文件时调用它，并将列在系统正在运行的进程中。

</td>
<td width="40%" style="border: 0;" valign="top">

<img class="modal-image" src="psd-resource.resources/psd-layer-import-dialog.png" alt="“选择图像”对话框中的图层提取">

</td>
</tr>
</table>

<table style="border: 0;">
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

### 图层到位图资源

位图资源将在一个以`.psd`文件命名且具有专用图标的文件夹中创建，并将以Photoshop文件中的图层命名。

每个位图资源都是相应图层的[栅格化](../../learning-tutorials/essentials/glossary/glossary.md#r)，即该图层的分辨率。 即矢量和文本渲染为像素。\
这同样适用于拼合的画布，该画布以`.psd`文件命名。

将图形中的位图资源用作[位图节点](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/bitmap/bitmap.md)时，可以使用nodes的&#x200B;**调整大小模式**&#x200B;参数来控制如何以二次幂分辨率将图层映射到纹理。

“位图”节点是以可以适合图层的最小二次幂分辨率自动创建的，其&#x200B;**调整大小模式**&#x200B;参数默认设置为`Stretch`。

</td>
<td width="30%" style="border: 0;" valign="top">

<img class="modal-image" src="psd-resource.resources/psd-layer-explorer.png" alt="“选择图像”对话框中的图层提取">

</td>
</tr>
</table>

>[!NOTE]
> 
> 如果Photoshop文件使用系统上未安装的&#x200B;*字体*，则图层将被栅格化，并缺少字形。\
> 在这种情况下，您可能需要安装字体，或在导入之前在Photoshop中将文本栅格化为像素。

### 将图层文件作为标识符

位图资源的文件名指向图层的栅格化版本。 E.g. 路径为`<psd_file_path>/my_layer.png`的位图资源引用了图层`my_layer`。

这意味着这些资源的工作方式与常规位图资源相同，并且对`.psd`文件中的图层重新排序不会断开与其相应位图资源的链接。

有关Designer如何处理对`.psd`文件的更改的详细信息，请参阅下面的[自动刷新](#auto-refresh)部分。


## 自动刷新

在Photoshop中编辑并保存源`.psd`文件时，会自动重新提取其图层并自动更新相应的位图资源。

但是，对图层数量或名称的更改不会考虑在内。 更具体地说：
* 位图资源的名称在初始导入期间设置，在图层名称更改时不会更新。
* 删除或重命名的图层会导致在相应的位图资源上引发`Linked file not found`警告。 仍可手动删除资源。
* 添加的图层不会自动导入。 您可以重新导入`.psd`文件以将新图层提取到位图资源中。

## 库中的Photoshop文件

如果Photoshop文件位于[添加到库](../../interface/preferences-window/project-settings/project-settings.md#library)的位置，并且[设置库过滤器以使其可发现](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md)，则可以将这些文件列在Designer的库中。

如果&#x200B;**在Photoshop文档中显示图层**&#x200B;设置位于项目设置中添加的位置列表上方，则还会列出Photoshop文件的图层。

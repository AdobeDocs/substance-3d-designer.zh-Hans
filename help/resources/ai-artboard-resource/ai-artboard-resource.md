---
hold: true
title: 导入Illustrator文件
description: Designer >资源>导入Illustrator文件
source-git-commit: 2b17a030b82d3a96f02aa4c0c1bef76c6526df65
workflow-type: tm+mt
source-wordcount: '604'
ht-degree: 0%
---

# 导入Illustrator文件

<table style="border: 0;">
<tr style="border: 0;">
<td width="15%" style="border: 0;" valign="top">

<img src="ai-artboard-resource.resources/ai-filetype-icon.png" alt="Adobe Illustrator文件图标">

</td>
<td width="85%" style="border: 0;" valign="top">

Designer支持将Adobe Illustrator文件(`.ai`)的画板提取到[位图资源](../../resources/bitmap-resource/bitmap-resource.md)中。

[画板](https://helpx.adobe.com/cn/illustrator/desktop/create-manage-artboards/add-edit-artboards/introduction-to-artboards.html)是Illustrator文件中的各个画布。 每个画板都被提取到一个单独的位图资源中。

</td>
</tr>
</table>

>[!NOTE]
>
> 此功能在Linux上不可用。\
> 在该平台上，`.ai`文件作为通用资源导入，引用画板的现有包将加载，位图资源将引发`Linked file not found`警告。

## 导入画板

<table style="border: 0;">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

可通过以下任一方式触发画板提取：
* 正在将`.ai`文件放入资源管理器中的包或文件夹中
* 正在将`.ai`文件放入图形
* 使用资源管理器中包或文件夹的上下文菜单中的&#x200B;**链接> Illustrator文件**&#x200B;操作

将打开&#x200B;**选择图像**&#x200B;对话框，允许您选择要提取到位图资源的画板。

>[!INFO]
> 
> 画板提取由名为`aiserver`的专用工具完成。 在会话中首次加载`.ai`文件时调用此函数，并将列在系统正在运行的进程中。

</td>
<td width="40%" style="border: 0;" valign="top">

<img class="modal-image" src="ai-artboard-resource.resources/ai-artboard-import-dialog.png" alt="“选择图像”对话框中的画板提取">

</td>
</tr>
</table>

<table style="border: 0;">
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

### 画板到位图资源

将在一个以带有专用图标的`.ai`文件命名的文件夹中创建位图资源，并将以Illustrator文件中的画板命名。

每个位图资源都是相应画板的[栅格化](../../learning-tutorials/essentials/glossary/glossary.md#r)，即该画板的分辨率。 即，矢量被渲染为像素。

将图形中的资源用作[位图节点](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/bitmap/bitmap.md)时，可以使用节点的&#x200B;**调整大小模式**&#x200B;参数来控制将画板映射到纹理的方式，其分辨率为二次幂。

“位图”节点是以可适应画板的最小二次幂分辨率自动创建的，其&#x200B;**调整大小模式**&#x200B;参数默认设置为`Stretch`。

</td>
<td width="30%" style="border: 0;" valign="top">

<img class="modal-image" src="ai-artboard-resource.resources/ai-artboard-explorer.png" alt="“选择图像”对话框中的画板提取">

</td>
</tr>
</table>

>[!NOTE]
> 
> 如果Illustrator文件使用了系统上未安装的&#x200B;*字体*，则画板将进行栅格化，并显示缺少的字形。\
> 在这种情况下，您可能需要在导入之前在Illustrator中安装字体或将文本转换为轮廓。

### 索引为标识符

位图资源通过其索引指向`.ai`文件中的画板。\
这意味着两件事：
* 在Illustrator文件中重命名画板不会更改Designer中位图资源的名称。
* 重新排序或删除`.ai`文件中的画板将导致位图资源指向不同的画板，这会造成混乱，因为位图资源名称不会更改。

有关Designer如何处理对`.ai`文件的更改的详细信息，请参阅下面的[自动刷新](#auto-refresh)部分。

## 自动刷新

在Illustrator中编辑并保存源`.ai`文件时，将自动重新提取其画板，并自动更新相应的位图资源。

但是，对画板数量或名称的更改不会考虑在内。 更具体地说：
* 位图资源的名称在初始导入期间设置，当画板名称更改时不会更新。
* 删除画板会导致在相应的位图资源上引发`Linked file not found`警告。 仍可手动删除资源。
* 添加的画板不会自动导入。 您可以重新导入`.ai`文件，以将新的画板提取到位图资源中。

## 库中的Illustrator文件

如果Illustrator文件位于[添加到库](../../interface/preferences-window/project-settings/project-settings.md#library)的位置，并且[设置库过滤器以使其可发现](../../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md)，则可以将这些文件列在Designer的库中。

如果&#x200B;**在Photoshop文档中显示图层**&#x200B;设置位于项目设置中添加的位置列表上方，则还会列出Illustrator文件的画板。

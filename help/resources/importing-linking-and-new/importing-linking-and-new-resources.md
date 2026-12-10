---
helpx_url: "https://helpx.adobe.com/cn/substance-3d-designer/resources/importing-linking-and-new-resources.html"
breadcrumb-title: ""
description: 了解如何在Substance 3D Designer中为您的材料项目导入、链接和创建新资源。
helpx_creative_field: ""
helpx_description: Designer > Resources > Importing, linking and new resources
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 导入、链接和新资源
user-guide-description: ""
user-guide-title: ""
source-git-commit: 69c74526c4f4c672e998f67d950ec2a63ada08ae
workflow-type: tm+mt
source-wordcount: '643'
ht-degree: 1%
---

# 导入、链接和新资源

Designer支持3种导入或创建资源以在项目中使用的模式。

所有方法都可以从资源管理器中包或文件夹项目的上下文菜单中访问。

也可将[支持的资源](../resources.md#resource-types)拖放到包中以触发导入过程。
如果可以导入资源，系统将提示您选择导入模式。 否则，将链接资源。

不支持资源或不支持[提取](#extracted-resources)的文件被链接为[常规资源](../resources.md#resource-types)。


## 新资源

创建新资源意味着将从头开始创建包中的资源。

其中包括位图、矢量图形和3D 场景资源。 新资源将在您的包中创建，您可以在Designer中进行编辑。

创建的位图和矢量图形对导入的资源的工作方式相同。 对于位图，Designer在包旁边的`<package_name>.resources`中创建一个文件。

可以使用`Scene > Create 3D resource from current scene`操作从3D 视图创建3D 场景资源。\
该资源仅存在于作为场景说明的包数据中，这可能会引用外部文件，如3D场景和纹理。


## 导入的资源

导入资源意味着源文件被复制到`<package_name>.resources`文件夹中的SBS文件旁边（位图），或者直接序列化到包数据中(矢量图形)。
然后，该副本将用作包中的资源。

可以使用2D 视图中的[位图绘画工具](../../resources/bitmap-resource/bitmap-painting-tools/bitmap-painting-tools.md)，在Designer中编辑导入的位图。 使用[矢量编辑工具](../../resources/vector-graphics-svg-res/vector-editing-tools/vector-editing-tools.md)导入的SVG文件也是如此。

导入的资源&#x200B;**不再链接**&#x200B;到其原始源文件：对源文件的更改不会转移到导入的副本。

在[AxF 文件](../../resources/axf-appearance-exchange/axf-appearance-exchange-format.md)的情况下，此过程会更加复杂；Substance图形和位图资源是从AxF包创建的。 但是，所有这些文档仍然可以在其各自的编辑器中编辑：图形视图或2D 视图。

>[!WARNING]
>
> 对于新包，在保存包之前，导入资源和新资源不会保存到磁盘上。 在此之前，所有东西都生活在临时位置，并在Designer关闭时丢失。


## 链接的资源

链接资源意味着Designer将引用磁盘上其原始位置的源文件。 该源文件为&#x200B;**只读**，由资源上的挂锁图标表示。

链接资源&#x200B;**与其源文件保持同步**：如果修改了源文件，Designer将自动重新加载并更新包中的资源。

因此，正在edited in Photoshop的位图、正在Illustrator中编辑的矢量图形或正在3D应用程序中编辑的3D 场景可以链接到您的包，并将在保存源文件时自动在Designer中更新。


## 提取的资源

某些文件可以导入到Designer中，而它们的内容则可提取到可在包中使用的资源中。

其中包括：

* [Photoshop文件(PSD)](../../resources/psd-resource/psd-resource.md)：图层的位图资源。
* [Illustrator文件(AI)](../../resources/ai-artboard-resource/ai-artboard-resource.md)：画板中的位图资源。
* [AxF 文件](../../resources/axf-appearance-exchange/axf-appearance-exchange-format.md)：来自材料数据和纹理的Substance图形和位图资源。


## 正在删除资源

从包中删除资源时，将显示&#x200B;**确认项删除**&#x200B;对话框。 如果在删除过程中有任何项被&#x200B;*其他资源引用* — 如[图形](../../compositing-graphs/substance-compositing-graphs.md)中使用的[图形实例](../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md)和[位图资源](../../resources/bitmap-resource/bitmap-resource.md) — 则对话框将包括这些项中的&#x200B;*警告和列表*。

>[!WARNING]
>
> Designer无法跟踪对&#x200B;*当前未加载*&#x200B;的其他包中的资源的引用。
>
> 因此，我们建议注意删除资源并采取行动以防止断开其他包中的依赖关系。
> 这些操作包括&#x200B;*删除这些资源的所有使用者*。

![“正在使用的已删除资源”警告](importing-linking-and-new-resources.resources/confirm-item-removal.png "“正在使用的已删除资源”警告"){width="512px" align="center" zoomable="yes"}

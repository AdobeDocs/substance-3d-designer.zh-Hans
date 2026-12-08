---
helpx_url: "https://helpx.adobe.com/cn/substance-3d-designer/interface.html"
breadcrumb-title: ""
description: 了解Substance 3D Designer工作区界面，包括视图、面板和自定义选项。
helpx_creative_field: ""
helpx_description: Designer > Workspace
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 工作区
user-guide-description: ""
user-guide-title: ""
source-git-commit: 68f4e265ed6bfff47965698b9cee1dfe444bc5b6
workflow-type: tm+mt
source-wordcount: '528'
ht-degree: 1%
---

# 工作区

工作区被分成单独的区域，称为<b>停靠</b>，该区域可以[调整Designer主窗口的大小、移动和取消停靠](../interface/customizing-your-wor/customizing-your-workspace.md)到浮动停靠区中。

Designer的默认停放布局如下：

![Substance 3D Designer主窗口](interface.resources/interface-main-window.jpg "Substance 3D Designer主窗口")

>[!NOTE]
>
> 界面缩放
> 
> Designer从OS *获取用户界面元素*&#x200B;的特定比例。 因此，对用户界面缩放比例的任何调整都应在操作系统的显示设置中完成。
> 
> 对于Windows系统：为了确保在Designer中正确应用显示设置，请&#x200B;*注销*&#x200B;您的操作系统用户会话，然后在更改这些设置后重新登录。

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

## 主菜单和工具栏

主工具栏可让您访问额外的菜单，如[首选项窗口](../interface/preferences-window/preferences-window.md)，并且有几个按钮可用于快速创建新的图形和包。

</td>
<td style="border: 0;" valign="top">

![主菜单和工具栏](interface.resources/interface-main-toolbar.png "主菜单和工具栏")

</td>
</tr>
</table>

* <b>文件： </b>用于创建新的包和资源，以及保存和关闭当前正在处理的包。 此菜单中的功能也可用作此工具栏上的快速按钮。
* <b>编辑： </b>提供“撤消”和“重做”功能（可通过下面的“快速”按钮使用），以及对[首选项](../interface/preferences-window/preferences-window.md)的访问权限，用于深度内自定义。
* <b>工具：</b>控制Substance 引擎并允许您访问插件管理器。
* <b>Windows：</b>用于隐藏或显示任何窗口（某些窗口默认处于隐藏状态），并将窗口布局重置回默认设置。
* <b>帮助： </b>提供对额外信息和在线资源的访问，例如Substance学院或此文档网站。

## 主菜单和工具栏

![主菜单和工具栏](interface.resources/interface-main-toolbar.png "主菜单和工具栏")

主工具栏是多个功能、设置和信息的访问点，例如[首选项](../interface/preferences-window/preferences-window.md)。

它还提供了一些基本功能的按钮：
* 创建新的图形
* 加载包
* 保存所有包
* 使用下拉历史记录堆叠撤消和重做操作

>[!NOTE]
>
>在&#x200B;**macOS**&#x200B;上，主菜单被移至macOS菜单栏。

<table style="border: 0; table-layout: fixed">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

## 资源管理器

![资源管理器](interface.resources/interface-explorer.png "资源管理器"){zoomable="yes"}

资源管理器窗口是管理[包](../before-you-start/overview/what-is-a-3d-file/what-is-a-substance-3d-file.md)及其[资源](../resources/resources.md)的主要方式。 这是开始和结束每个工作会话的位置。

[了解详情→](the-explorer-window/the-explorer-window.md)

</td>
<td width="50%" style="border: 0;" valign="top">

## 库

![库](interface.resources/interface-library.png "库"){zoomable="yes"}

通过库停靠，可以默认访问Designer库中包含的所有内容以及您的[自定义内容](../interface/the-library/managing-custom-content/managing-custom-content-and-filters.md)。

[了解详情→](the-library/the-library.md)

</td>
</tr>
</table>


## 图形视图

图形视图停放是Substance 3D Designer中最重要的窗口。 它显示Designer中可用的任何类型图形的节点网络（[Substance图形](../compositing-graphs/substance-compositing-graphs.md)、[Substance函数图形](../function-graphs/function-graphs.md)、[FX-Map图形](../function-graphs/fxmaps/fxmaps.md)），并允许您生成和编辑这些节点。

[了解详情→](the-graph-view/the-graph-view.md)

![图形视图](interface.resources/interface-graph-view.png "图形视图")

<table style="border: 0; table-layout: fixed">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

## 2D 视图

该2D 视图是用于查看视口输出和位图资源的节点。 它提供了多种视图模式和检查工具。

[了解详情→](2d-view/2d-view.md)

![2D 视图](interface.resources/interface-2d-view.png "2D 视图"){zoomable="yes"}

</td>
<td width="50%" style="border: 0;" valign="top">

## 3D 视图

3D视图提供了用于预览材料的3D 场景可视化，其中包含适用于不同光照条件的可替换环境。 展示我们内部的3D渲染器。

[了解详情→](3d-view/3d-view.md)

![3D 视图](interface.resources/interface-3d-view.png "3D 视图"){zoomable="yes"}

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="70%" style="border: 0;" valign="top">

## 属性

“属性”停放是一个上下文相关的属性列表，其中包含可调整的参数和原始数据，用于在资源管理器、图形视图和3D视图中检查和编辑内容的属性。

[了解详情→](properties/properties.md)

</td>
<td width="30%" style="border: 0;" valign="top">

![属性](interface.resources/interface-properties.png "属性"){zoomable="yes"}

</td>
</tr>
</table>

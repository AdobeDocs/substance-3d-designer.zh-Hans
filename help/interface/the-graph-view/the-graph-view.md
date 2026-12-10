---
helpx_url: "https://helpx.adobe.com/cn/substance-3d-designer/interface/the-graph-view.html"
breadcrumb-title: ""
description: 了解如何使用Substance 3D Designer中的图形视图创建和编辑基于节点的材料图形。
helpx_creative_field: ""
helpx_description: Designer > Interface > Graph view
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 图形视图
user-guide-description: ""
user-guide-title: ""
source-git-commit: a4c2e2345b8c0a83ad95ebf3a88dedb2867e878c
workflow-type: tm+mt
source-wordcount: '3778'
ht-degree: 0%
---

# 图形视图

此页显示Substance 3D Designer的图形视图停靠区。

图形视图是[Substance 3D Designer](https://www.adobe.com/cn/products/substance3d-designer.html)的主窗口，您可以在其中创作和编辑图形。 该图形视图有两个主要区域：顶部工具栏提供对某些功能的快速访问，以及放置节点的实际图形区域。

该图形视图用于所有图形类型，但在[Substance图形](../../compositing-graphs/substance-compositing-graphs.md)、[函数图形](../../function-graphs/function-graphs.md)和[FX-Map图形](../../function-graphs/fxmaps/fxmaps.md)之间略有不同，主要是在工具栏区域。

## 视口导航

可使用以下操作导航图形：

+++ 平移

使用<b>MMB/Ctrl+RMB</b>平移图形视图。 在触控板上（仅限macOS），使用<b>两指轻扫</b>。

![在图形视图中平移](the-graph-view.resources/navigating-pan.gif "在图形视图中平移"){width="512px"}

+++

+++ 缩放

使用<b>MouseWheel / Alt + RMB</b>放大光标在图形视图中的位置。 在触控板上（仅限macOS），使用<b>双指捏合/双指轻扫，同时按住Cmd</b>。

![放大图形视图](the-graph-view.resources/navigating-zoom.gif "放大图形视图"){width="512px"}

>[!NOTE]
>
> 缩放方向
> 
> 每种缩放方法都会与另一种方法反转：
> 
> * 鼠标滚轮&#x200B;*拉近*&#x200B;图形视图的距离
> * 按住Alt+RMB并向上拖动&#x200B;*推送*&#x200B;图形视图
> 
> 可在[首选项](../../interface/preferences-window/preferences-window.md)中反转缩放方向。

+++

+++ 聚焦

使用<b>F键</b>关注所选图形，如果未选择任何内容，则关注整个节点。
链接将被忽略：帧中只考虑节点。

![聚焦于图形视图](the-graph-view.resources/navigating-focus.gif "聚焦于图形视图"){width="512px"}

+++

+++ 导航大头针

您可以使用带有<b>F2键</b>的<b>导航大头针</b>跳转到图形的关键部分。 查看[&#128279;](../../interface/the-graph-view/graph-items/graph-items.md)下面的[图形项](#graph-items)。

![在图形视图中使用导航大头针](the-graph-view.resources/navigating-pins.gif "在图形视图中使用导航大头针"){width="512px" zoomable="yes"}

+++

## 移动对象

单击对象（即节点或图形项）上的LMB，然后按住并拖动光标以在图形周围<b>移动节点</b>。 如果选择了多个对象，则所有选定对象都将随光标下的对象一起移动。

如果在移动对象时，光标<b>到达视图的边框</b>，则图形视图将沿光标的方向平移。 请注意，当光标远离边框时，平移速度会更快。\
这同样适用于跨图形视图边框绘制选择框。

默认情况下，对象在移动时<b>捕捉到网格</b>。 在移动对象时按住Ctrl (Windows) / ⌘ (macOS)可禁用该捕捉。

## 图形项目

有几种助手对象可用于组织和导航图形，尤其是在节点发展为复杂的网络时，这种网络可能难以读取：

* <b>点节点</b>允许您重新路由和合并连接，并可用作<b>门户</b>来隐藏长连接或笨重的连接；
* <b>帧</b>可帮助您对具有可见标题和颜色编码的节点进行分组；
* 通过<b>注释</b>，您可以跟踪节点或节点组的用途，并创建任何其他有用的批注；
* 通过<b>导航大头针</b>，可以快速跳转到图形中的目标点。

>[!NOTE]
>
> 有关此文档的[图形项](../../interface/the-graph-view/graph-items/graph-items.md)部分的详细信息。

## 图形上下文菜单

在图形的空白区域单击RMB时，会出现上下文菜单，并可包含以下选项：

| Option | 描述 |
|---|---|
| **添加节点** | 打开Node菜单以在图形中添加节点。 |
| **添加注释** | 添加无父级的[注释](../../interface/the-graph-view/graph-items/graph-items.md)图形对象。 |
| **添加帧** | 添加[帧](../../interface/the-graph-view/graph-items/graph-items.md)图形对象。 |
| **添加大头针** | 添加[大头针](../../interface/the-graph-view/graph-items/graph-items.md)图形对象。 |
| **添加点节点** | 添加[点](../../interface/the-graph-view/graph-items/graph-items.md)节点。 |
| **在3D视图中查看输出** | 通过匹配用法将所有图形的输出分配给[3D视图](../../interface/3d-view/3d-view.md)中的材料。 请参阅下面的[与3D视图交互](#interacting-with-the-3d-view)。 |
| **在3D视图中重置和查看输出** | 在[3D视图](../../interface/3d-view/3d-view.md)中重置材料，并通过匹配用法将所有图形的输出分配给该材料。 请参阅下面的[与3D视图交互](#interacting-with-the-3d-view)。 |
| **在2D 视图中查看输出** | 在[2D 视图](../../interface/2d-view/2d-view.md)中显示图形的一个输出。 请参阅下面的[与2D 视图交互](#interacting-with-the-2d-view)。 |
| **计算节点缩略图** | 触发图形中所有节点的结果计算（将存储在[图像缓存](../../interface/preferences-window/preferences-window.md)中），并使用其第一个输出作为其缩略图。 |
| **清除节点缩略图** | 清除包含图形中所有节点结果的[图像缓存](../../interface/preferences-window/preferences-window.md)，这又会清除该节点的缩略图。 |
| **保存包** | 保存包含此图形的程序包。 |
| **粘贴** | 将当前复制到剪贴板中的节点（包括其上游连接）粘贴到光标所在位置。 如果光标不在视口中，则会将节点放在视口的中心。 |
| **粘贴时不包含链接** | 将当前复制到剪贴板中的节点（不包括其上游连接）粘贴到光标所在位置。 如果光标不在视口中，则会将节点放在视口的中心。 |
| **全选** | 选择图形中的所有节点。 |
| **上一个大头针** | 导航到图形中的上一个[大头针](../../interface/the-graph-view/graph-items/graph-items.md)对象。 |
| **下一个大头针** | 导航到图形中的下一个[大头针](../../interface/the-graph-view/graph-items/graph-items.md)对象。 |
| **复制选区** | 将所选节点、连接和参数值复制到剪贴板。 |
| **删除选区** | 删除所选节点。 |
| **删除并重新链接** | 如果可能，删除所选节点并通过从上游节点到下游节点的直接连接来替换它们。 |
| **复制选区** | 在光标所在位置复制同一图形中的选定节点（包括其上游连接）。 如果光标不在视口中，则会将节点放在视口的中心。 |
| **复制没有链接的选区** | 在光标所在位置复制同一图形中的选定节点（不包括其上游连接）。 如果光标不在视口中，则会将节点放在视口的中心。 |
| **选择上游节点** | 选择选定节点上游的所有节点。 |
| **选择下游节点** | 选择所选节点下游的所有节点。 |
| **交换链接** | 交换选定输入和输出连接器对之间的连接。<br><br>仅当选择包含两个链接或三个节点（其中两个节点连接到同一第三个节点的输入）时才可用。 |
| **禁用节点/选择** | 禁用所选节点，以便它们不会影响流结果。 请参阅下面的&#x200B;**禁用节点**。 |

## 使用节点

图形主要是一些节点，这些节点可以采集、生成和修改数据，然后将其输出为图形的结果。 使用节点涉及以下概念和操作。

### 创建和管理节点

无论图形类型如何，都可以用5种方式将图形放置到节点中：

+++ 从节点工具栏

单击或拖动<b>节点工具栏</b>上的图标。 只能以这种方式放置[个原子节点](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/atomic-nodes.md)。

![从工具栏创建原子节点](the-graph-view.resources/node-creation-toolbar.gif "从工具栏创建原子节点"){width="512px" zoomable="yes"}

+++

+++ 添加节点操作

右键单击图形的空白区域，然后选择<b>添加node</b>。 只能以这种方式放置[个原子节点](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/atomic-nodes.md)。

![通过右键单击图形创建原子节点](the-graph-view.resources/node-creation-rightclick.gif "通过右键单击图形创建原子节点"){width="512px" zoomable="yes"}

+++

+++ 从库

将缩览图从<b>图库视图</b>拖动到图形视图中。 此方法适用于[所有类型的节点，包括节点实例](../../compositing-graphs/nodes-reference-for-com/node-library/node-library.md)。

![从库创建节点](the-graph-view.resources/node-creation-library.gif "从库创建节点"){width="512px" zoomable="yes"}

+++

+++ 节点菜单

按<b>空格键</b>访问<b>节点菜单</b>。

![使用空格键菜单创建节点](the-graph-view.resources/node-creation-spacebar.gif "使用空格键菜单创建节点"){width="512px" zoomable="yes"}

+++

+++ 键盘快捷键

使用映射到节点的<b>键盘快捷键</b>。 映射在[首选项窗口](../../interface/preferences-window/preferences-window.md)中执行。

将在光标在图形视图中的位置创建节点。\
如果光标不在视口中，则在视口的中心创建节点。

![使用键盘快捷键创建节点](the-graph-view.resources/node-creation-shortcuts.gif "使用键盘快捷键创建节点"){width="512px"}

+++

如果在选择另一个节点时放置了某个节点，则Designer将尝试自动将新节点连接到旧节点。\
此自动连接始终将新节点&#x200B;*置于*&#x200B;工作流中的旧节点之后。

删除节点有两种方法，具体取决于您希望如何处理丢失的链接：

+++ 删除

选择一个节点并按<b>删除</b>，或右键单击并选择<b>删除选区</b>。 这将断开所有现有连接，从而可能导致功能损坏。

![删除节点](the-graph-view.resources/node-deletion-delete.gif "删除节点"){width="512px"}

+++

+++ 删除并重新链接

选择一个节点并按<b>Backspace</b>，或右键单击并选择<b>删除并重新链接</b>。 这将在可能的情况下尝试保留链接，从而防止功能损坏。

![删除并重新链接节点](the-graph-view.resources/node-deletion-backspace.gif "删除并重新链接节点"){width="512px" zoomable="yes"}

+++

<table>
<tr style="border: 0;">
<td width="100.00%" style="border: 0;" valign="top">

### 节点菜单

按图形视图中的<b>空格键</b>可显示“节点”菜单。

此菜单通过搜索界面提供对[库](../../interface/the-library/the-library.md)中所有节点的访问，并允许收藏的节点显示在列表顶部。

您可以使用箭头键浏览搜索结果。 列表&#x200B;*循环*，这样在第一个项目上使用“向上”箭头键就可以转到最后一个项目。

搜索为&#x200B;*模糊*，这意味着它原谅搜索词中的细微差异。 例如，“颜色”与“颜色”、“标准化”与“标准化”等。

如果在图形中选择了&#x200B;*单个*&#x200B;节点，或者通过拖动节点连接器生成了“节点”菜单，则搜索结果将根据输出类型自动&#x200B;*筛选*。\
例如，对于“灰度”类型的输出，仅列出具有“[主输入](../../compositing-graphs/inheritance-compositing/inheritance-in-substance-compositing-graphs.md)”类型的“灰度”节点。

</td>
<td width="33.33%" style="border: 0;" valign="top">

![图形视图：节点菜单](the-graph-view.resources/graph-node-menu_fuzzy-search.png "图形视图：节点菜单")

</td>
</tr>
</table>

### 选择节点

您可以选择一个或多个节点来复制它们、删除它们、在图形中移动它们等。

若要选择&#x200B;*单个*&#x200B;节点，请将光标置于该节点上，然后单击LMB。

要选择&#x200B;*多个*&#x200B;节点，有以下几种方法可用：

+++ One-by-one

![逐个选择节点](the-graph-view.resources/node-selection-onebyone.gif "逐个选择节点"){width="512px"}

按住<b>Ctrl</b>，然后在节点上单击<b>LMB</b>。 未选中的节点&#x200B;*已添加*&#x200B;到选择中，而选中的节点已从选择中&#x200B;*已删除*。

+++

+++ 选择框

单击图形中的空白区域上的<b>LMB</b>，*按住，然后拖动*&#x200B;光标以绘制一个选择框。 释放LMB时，会选择框中至少部分包括的节点&#x200B;**。

![选择带选择框的节点](the-graph-view.resources/node-selection-box.gif "选择带选择框的节点"){width="512px" zoomable="yes"}

+++

+++ 上游 

单击节点上的<b>人民币</b>并选择<b>选择上游节点</b>选项：将选择节点以及作为连接到节点&#x200B;*输入*&#x200B;的流的一部分的所有节点；

![选择上游节点](the-graph-view.resources/node-selection-upstream.gif "选择上游节点"){width="512px" zoomable="yes"}

+++

+++ 下游

单击节点上的<b>RMB</b>并选择<b>选择下游节点</b>选项：将选择节点以及作为连接到节点&#x200B;*输出*&#x200B;的流的一部分的所有节点。

![选择下游节点](the-graph-view.resources/node-selection-downstream.gif "选择下游节点"){width="512px" zoomable="yes"}

+++

### 节点上下文菜单

在节点上单击RMB时，会出现上下文菜单，其中可包含以下选项：

| Option | 描述 |
|---|---|
| **在2D 视图中查看输出** | 在[2D 视图](../../interface/2d-view/2d-view.md)中显示某个节点的输出。 请参阅下面的[与2D 视图交互](#interacting-with-the-2d-view)。 |
| **以3D视图查看** | 通过匹配用法将[3D 视图](../../interface/3d-view/3d-view.md)中的所有节点输出分配给材料。 请参阅下面的[与3D视图交互](#interacting-with-the-3d-view)。 |
| **重置并在3D视图中查看** | 在[3D视图](../../interface/3d-view/3d-view.md)中重置材料，并通过匹配用法将节点的所有输出分配给该材料。 请参阅下面的[与3D视图交互](#interacting-with-the-3d-view)。 |
| **以3D视图查看输出** | 通过匹配用法将特定节点输出分配给[3D视图](../../interface/3d-view/3d-view.md)中的材料。<br><br>可用于[图形实例](../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md)节点。 |
| **添加注释** | 创建一个[注释](../../interface/the-graph-view/graph-items/graph-items.md)图形对象并将其父级到此节点。 |
| **添加帧** | 创建一个[帧](../../interface/the-graph-view/graph-items/graph-items.md)图形对象并使其适合选定的节点。 |
| **将信息复制到剪贴板** | 将节点的唯一标识符(UID)复制到剪贴板。 |
| **公开参数** | 显示此节点的[公开节点参数](../../compositing-graphs/manage-parameters/exposing-a-parameter/exposing-a-parameter.md)对话框。 |
| **创建** | 为该节点的每个输入和/或输出创建输入和/或输出节点。<br><br>可用于[图形实例](../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md)节点。 |
| **打开引用** | 将此图形[&#128279;](../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md)引用的加载为单独的图形视图选项卡。<br><br>可用于[图形实例](../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md)节点。 |
| **在上下文中打开引用** | 在当前图形的上下文中将此图形[&#128279;](../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md)引用的图形视图加载为现有选项卡中的痕迹导航。在[首选项](../../interface/preferences-window/preferences-window.md)中选中&#x200B;**启用上下文编辑**&#x200B;后，<br><br>可用于[图形实例](../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md)节点。 |
| **从所选内容创建图形** | 将所选节点复制到新图形中。 |
| **复制选区** | 将所选节点、连接和参数值复制到剪贴板。 |
| **删除选区** | 删除所选节点。 |
| **删除并重新链接** | 如果可能，删除所选节点并通过从上游节点到下游节点的直接连接来替换它们。 |
| **复制选区** | 在同一图形中复制选定节点，包括其上游连接。 |
| **复制没有链接的选区** | 在同一图形中复制选定节点，不包括其上游连接。 |
| **选择上游节点** | 选择选定节点上游的所有节点。 |
| **选择下游节点** | 选择所选节点下游的所有节点。 |
| **交换链接** | 交换选定输入和输出连接器对之间的连接。<br><br>当选择包含两个链接时可用。 |
| **禁用节点/选择** | 禁用该节点或选定的节点，以便它们不会影响流结果。 请参阅下面的&#x200B;**禁用节点**。 |

>[!IMPORTANT]
>
> 如果在将光标&#x200B;*放在节点*&#x200B;上时单击了&#x200B;*人民币*，则无论当前节点中是否选择了其他图形&#x200B;**，这些上下文菜单选项中的几个都将以该&#x200B;*节点*&#x200B;为目标。
> 
> 因此，为了获得一致的可预测结果，建议始终将光标放在节点上，该节点是您实际要用上下文菜单操作作为目标的选择的一部分。

### 连接节点

一个节点A的&#x200B;*输出连接器*&#x200B;可以连接到另一个节点B的&#x200B;*输入连接器*，这将导致节点B使用A的数据输出执行其计算。

>[!NOTE]
>
> 所有连接器都&#x200B;*不必*&#x200B;连接。 将连接器保留为空会导致以下情况：
> 
> * 对于&#x200B;*输入*&#x200B;连接器：节点将回退到为该输入设置的默认值；
> * 对于&#x200B;*输出*&#x200B;连接器：计算图形时会忽略并丢弃数据。

您可以按&#x200B;*任意顺序*&#x200B;单击每个连接器上的LMB，以<b>创建</b>一个新链接。

![连接节点](the-graph-view.resources/links-create.gif "连接节点"){width="512px" zoomable="yes"}

此外，如果在选择节点A的同时创建节点B，则节点A的&#x200B;*第一输出*&#x200B;将自动连接到节点B的&#x200B;*主输入*。

![自动连接到主输入](the-graph-view.resources/links-primaryinput.gif "自动连接到主输入"){width="512px" zoomable="yes"}

可以在&#x200B;*现有*&#x200B;链接上执行以下操作：

+++ 删除

通过单击链接上的<b>LMB</b>并按&#x200B;*Delete*<b>、</b>删除链接，或者按住Alt键并单击任何包含链接的连接。 按住Alt键单击可删除该连接上的所有链接。

![删除链接](the-graph-view.resources/links-delete.gif "删除链接"){width="512px"}

+++

+++ 复制

通过按住<b>Ctrl</b>、在连接器上单击<b>LMB</b>并拖动光标来复制链接。 单击其他连接器上的LMB以连接链接。

![正在复制链接](the-graph-view.resources/links-duplicate.gif "正在复制链接"){width="512px"}

+++

+++ 移动

按住<b>Shift</b>，在连接器上单击<b>LMB</b>，然后拖动光标，可以选取链接并将链接从连接器移动到另一个文档。 单击其他连接器上的<b>LMB</b>以连接链接。

![移动链接](the-graph-view.resources/links-move.gif "移动链接"){width="512px"}

+++

### 正在禁用节点

>[!NOTE]
>
> 这仅适用于[图形](../../compositing-graphs/substance-compositing-graphs.md)。

可以禁用节点，以便它们在图形中&#x200B;*无效*，但不需要断开连接或删除。

禁用的节点具有下列行为：

* 它们具有![](the-graph-view.resources/graph-badge-disabled.png) <b>已禁用</b>徽章、*虚线轮廓*&#x200B;和内部&#x200B;*重路由*&#x200B;链接而不是缩略图；
* 节点将输出在其&#x200B;*主输入*&#x200B;中接收的数据；
* 禁用的节点可以&#x200B;*链接在一起*；
* 它们的属性和连接是&#x200B;*未修改的*；
* 其禁用状态为&#x200B;*已保存*，并且在会话间持续存在；
* 在发布到SBSAR时，生成的文件将&#x200B;*考虑了*&#x200B;节点的禁用状态 — 即，您所看到的是您获得的内容。

您可以使用<b>Shift+D</b>击键，或者在图形中右键单击并选择上下文菜单中的<b>禁用节点/禁用选择</b>项，来禁用一个节点或一组选定的节点。

![正在禁用节点](the-graph-view.resources/node-disabling.gif "正在禁用节点"){width="512px"}

>[!IMPORTANT]
>
> 只能禁用符合以下条件的节点：
> 
> * 节点至少具有&#x200B;*一个输入*
> * 节点只有&#x200B;*一个输出*
> * 主输入和输出的&#x200B;*类型*&#x200B;必须&#x200B;*匹配* — 即灰度到灰度，颜色到颜色
> * 所有选定节点都必须具有&#x200B;*相同状态* — 即，必须启用所有节点，相同的规则适用于启用节点

## 与2D 视图交互

>[!NOTE]
>
> 这仅适用于[图形](../../compositing-graphs/substance-compositing-graphs.md)。

要在[2D 视图](../../interface/2d-view/2d-view.md)中显示节点输出，请双击节点上的LMB，或单击节点上的RMB，然后在上下文菜单中选择[在2D 视图中查看输出](#interacting-with-the-2d-view)选项。 如果节点有多个输出，请在子菜单中选择所需的输出。

您可以通过单击[图形视图](https://substance3d.adobe.com/)的空白区域上的RMB，然后在上下文菜单中选择[在2D 视图中查看输出](#interacting-with-the-2d-view)选项来显示2D 视图中的任何图形输出。 如果图形有多个输出，请在子菜单中选择所需的输出。

## 与3D视图交互

>[!NOTE]
>
> 这仅适用于[图形](../../compositing-graphs/substance-compositing-graphs.md)。

若要在[3D视图](../../interface/3d-view/3d-view.md)中应用节点输出，请在节点上单击RMB，然后在上下文菜单中选择<b>在3D视图中视图</b>选项。 如果节点有多个输出，请在子菜单中选择所需的输出。 然后，选择当前在3D视图中使用的着色器的目标通道。

（*[仅限图形](../../compositing-graphs/substance-compositing-graphs.md)*）您可以通过单击图形视图中空白区域的RMB，然后在上下文菜单中选择<b>在3D视图中查看输出</b>选项，来应用3D视图中的所有图形输出。 确保图形中存在一个或多个[输出](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md)节点，并且该节点[设置正确](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md)。

## 工具栏

>[!NOTE]
>
> 完整列表仅适用于[图形](../../compositing-graphs/substance-compositing-graphs.md)。 其他图形类型具有这些选项中的&#x200B;*个有限集*。

### 图形工具

主工具栏可在每个图形类型中找到，并提供常规功能以及切换其他工具栏的可见性。 您可以找到以下函数：

![](the-graph-view.resources/graphtools-focusselection.png) **焦点选择** (F)\
将视图集中在选区上，如果选区为空，则聚焦整个场景。

![](the-graph-view.resources/graphtools-resetzoom.png) **重置缩放** (Z)\
将当前缩放级别恢复到默认状态，并将视图置于图形的中间。 可能意味着放大或缩小。

![](the-graph-view.resources/graphtools-exportview.png) **导出图形视图**\
</b>以1:1的分辨率将完整图形导出为图像。 用于共享整个图形的屏幕截图。

![](the-graph-view.resources/graphtools-nodeinfo.png) **节点信息**\
*— 显示连接器名称：*&#x200B;切换节点上每个单独连接器的名称显示。\
*— 显示节点徽章：*&#x200B;在所有节点上切换节点徽章。\
*— 显示节点大小：*&#x200B;切换节点分辨率显示（仅限[图形](../../compositing-graphs/substance-compositing-graphs.md)）。\
*— 显示计时：*&#x200B;切换每个节点的毫秒计时的显示（仅限[图形](../../compositing-graphs/substance-compositing-graphs.md)）。\
*— 缩小时限制文本缩放：*&#x200B;使[图形项](../../interface/the-graph-view/graph-items/graph-items.md)的文本保持固定的屏幕大小，超过缩放阈值，这样在缩小时文本仍清晰可见。

![](the-graph-view.resources/image2020-6-26-16-26-52.png) **节点查找器** (Ctrl+F)\
启用工具以查找图形中的节点、公开参数和其他变量。 在[专用页面](../../interface/the-graph-view/node-finder/node-finder.md)中了解更多信息。

![](the-graph-view.resources/graphtools-highlightflow.png) **高光流**\
突出显示当前选定节点之前或之后连接的所有节点。 适用于跟踪节点的复杂路径。

![](the-graph-view.resources/graphtools-nodepalette.png) **节点调板**\
显示或隐藏节点工具栏，请参阅下文。

![](the-graph-view.resources/graphtools-rectanglelinks.png) **矩形链接**\
在节点间的圆角或矩形链接之间切换。 不适用于[FX-Maps。](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/fx-map/fx-map.md)

![](the-graph-view.resources/graphtools-nodealignment.png) **节点对齐工具**\
启用工具以排列图形中的选定节点。 在[专用页面](../../interface/the-graph-view/node-alignment-tools/node-alignment-tools.md)中了解更多信息。

#### 仅限图形

![](the-graph-view.resources/graphtools-parentsize.png) **主页大小**\
切换显示父分辨率控制设置，请参阅下文。

![](the-graph-view.resources/graphtools-linkmodes.png) **链接创建模式** (1， 2， 3)\
在“标准”(1)、“材料”(2)和“紧凑材料”(3)链接创建模式之间进行选择，以便单独或批量链接连接器。 在[专用页面](../../interface/the-graph-view/link-creation-modes/link-creation-modes.md)中了解更多信息。

![](the-graph-view.resources/graphtools-timing.png) **计时控件**\
用于重置所有节点和重置所有计时。

![](the-graph-view.resources/graph-cleaner.jpg) **工具**\
*— 清理：*&#x200B;删除属于未连接到[输出](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md)节点的流的所有节点。\
*— 导出输出：*&#x200B;打开[位图导出接口](../../compositing-graphs/exporting-bitmaps/exporting-bitmaps.md)。\
*— 重新导出输出：*&#x200B;再次执行上一个导出操作。\
*-PSD 导出器：*&#x200B;打开[PSD 导出器](../../compositing-graphs/exporting-psd-files/exporting-psd-files.md)接口。

![](the-graph-view.resources/graphtools-cache.png) **节点映像缓存**\
</b>切换节点图像缓存切换的显示，请参阅下文。

![](the-graph-view.resources/graph-cleaner.jpg) **删除未使用的节点**\
</b>显示用于删除图形中未使用的节点的选项，请参阅下文。

### 节点调板

节点工具栏因图形类型而异：

[![节点调板](the-graph-view.resources/graphtools-nodepalette-substance.png)](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/atomic-nodes.md)<br>
<b>[图形](../../compositing-graphs/substance-compositing-graphs.md)：</b>查看[原子节点](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/atomic-nodes.md)和[图形项](../../interface/the-graph-view/graph-items/graph-items.md)。


![图形项调色板](the-graph-view.resources/graphtools-nodepalette-function.png "图形项调色板")<br>
<b>[函数图形](../../function-graphs/function-graphs.md)Substance：</b>请参阅[图形项](../../interface/the-graph-view/graph-items/graph-items.md)。


![FX-Map调色板](the-graph-view.resources/graphtools-nodepalette-fxmap.png "FX-Map调色板")<br>
<b>[图形](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/fx-map/fx-map.md)：</b>查看[图形项。](../../interface/the-graph-view/graph-items/graph-items.md)

### 主页大小

![主页大小工具栏](the-graph-view.resources/graphtools-parentsize.png "主页大小工具栏")

此工具栏仅在[图形](../../compositing-graphs/substance-compositing-graphs.md)中可用，并设置了图形&#x200B;*父级*&#x200B;的[输出大小](../../compositing-graphs/output-size/output-size.md)，如果它使用&#x200B;*相对于父代* [继承方法](../../compositing-graphs/inheritance-compositing/inheritance-in-substance-compositing-graphs.md)，则会影响图形的输出大小。

默认情况下，水平和垂直大小是链接的，但对于非正方形纹理，大小可以&#x200B;*未链接*。 也可以将值重置为默认值256 x 256。

### 节点映像缓存

![节点映像缓存设置](the-graph-view.resources/graph-toolbar-node-cache.png "节点映像缓存设置")

在计算[Substance节点](../../compositing-graphs/substance-compositing-graphs.md)中的图形时，此切换缓存的使用。

计算节点时，其输出图像存储在内存（即缓存）中，因此如果此图形不受更改的影响，则在重新计算节点时可以&#x200B;*重新使用它们*。 这意味着只重新计算实际更改的图形部分。

此缓存的内存存储限制可在[首选项](../../interface/preferences-window/preferences-window.md)的<b>常规</b>部分的<b>内存</b>部分下更改。

启用此选项会大幅提高计算的整体响应速度，但代价是显着增加Designer的内存使用量。

### 移除未使用的节点

![删除未使用的节点下拉菜单](the-graph-view.resources/graph-cleaner-menu.jpg "删除未使用的节点下拉菜单")

在迭代图形并尝试操作时，某些对最终结果没有影响的节点可能会落在后面。 由于在图形渲染的第一阶段评估所有计算，因此这会增加杂乱和浪费。

![](the-graph-view.resources/graph-cleaner.jpg)移除未使用的节点</b>工具将删除&#x200B;*在输出*&#x200B;节点中结束的流中&#x200B;*不是*&#x200B;的所有节点。 唯一的例外是&#x200B;*输入*&#x200B;节点，因为删除这些节点将更改引用此图形的[实例化](../../compositing-graphs/creating-compositing-gra/graph-instances-sub-gra/graph-instances-sub-graphs.md)的接口。

![移除未使用的节点](the-graph-view.resources/graph-cleaner.gif "移除未使用的节点")

第一个选项仅将清理应用于&#x200B;*当前*&#x200B;图形。

如果当前图形是[Substance图形](../../compositing-graphs/substance-compositing-graphs.md)，则会启用第二个选项，使您可以在清理过程中&#x200B;*包括所有node参数函数*。 这意味着，如果控制节点参数值的[函数图形](../../function-graphs/function-graphs.md)具有未使用的图形，则也将按照相同的规则清除该节点。

完成清理后，将显示报告对话框。 您将在<b>控制台</b>中找到更多详细信息，如标记为`GraphCleaner`的日志。 这些日志将包括每个图形和参数函数中已删除的节点数。

可作为&#x200B;*单个*&#x200B;操作在所有受影响的图形上撤消清理。

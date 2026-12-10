---
helpx_url: "https://helpx.adobe.com/cn/substance-3d-designer/interface/the-graph-view/graph-items/frame.html"
breadcrumb-title: ""
description: 使用图形视图中的帧来组织和分组节点，以提高视觉清晰度。
helpx_creative_field: ""
helpx_description: Designer > Interface > Graph view > Graph items > Frame
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 取景框
user-guide-description: ""
user-guide-title: ""
source-git-commit: 4ca3aaa4c93c8923641a521ebb09d596e59a7b7c
workflow-type: tm+mt
source-wordcount: '1717'
ht-degree: 1%
---

# 取景框

<table>
<tr style="border: 0;">
<td width="25.00%" style="border: 0;" valign="top">

![图形项：帧](../graph-items.resources/graphatomic_frame.png "图形项：帧"){width="200px"}

</td>
<td width="75.00%" style="border: 0;" valign="top">

帧通过对该图形中的对象进行视觉分组并允许您轻松地同时移动所有这些对象，来简化图形的可读性和版面。

例如，可以对帧进行命名和着色，以便在概览时清楚地显示图形的结构，这在图形复杂性增加时非常有帮助。

它们还可以被加注，从而作为说明为什么某些节点以特定方式建立的文档工具。

</td>
</tr>
</table>

## 外观

帧会以不同的视觉样式显示自身，让您了解是否可以与它交互以及如何与它交互，具体取决于鼠标光标的位置或它是否是选区的一部分。

+++ 默认值

默认情况下，此帧为圆角矩形，并填充在其&#x200B;**帧颜色**&#x200B;属性中选择的颜色。 随后将在帧的轮廓上应用该颜色的深色调。

在&#x200B;**标题**&#x200B;属性中设置的标题在帧的左上角以灰色显示。

![帧（默认状态）](frame.resources/graph-frames-default.png "帧（默认状态）"){width="512px" align="center"}

+++

+++ 标头悬停

将鼠标悬停在帧顶部时，会显示标题栏。

可以通过拖动标题栏或其标题来移动帧。

![帧（悬停状态）](frame.resources/graph-frames-hover.png "帧（悬停状态）"){width="512px" align="center"}

+++

+++ 选定项

选中后，帧的轮廓会以蓝色突出显示。 轮廓变得更粗。

![帧（选定状态）](frame.resources/graph-frames-selected.png "帧（选定状态）"){width="512px" align="center"}

+++

## 创建帧

可以通过以下任一方式以任何图形类型添加帧：

+++ 节点菜单

按图形视图中的&#x200B;**空格键**&#x200B;打开&#x200B;**节点菜单**，然后在列表中选择“帧”项。

在搜索字段中键入`frame`以呈现该项并更快地找到它。

+++

+++ 快捷键

如果将键盘快捷键映射到[首选项](../../../../interface/preferences-window/preferences-window.md)中的“帧”项，则在图形视图具有焦点时按该快捷键。

+++

+++ 上下文菜单

在图形视图中，按任何对象或空白空间上的<b>人民币</b>并选择<b>添加帧</b>选项。

+++

+++ 图形工具栏

在图形视图工具栏中，单击<b>节点调板</b>中的“帧”按钮。

+++

+++ 库

在“库”中，选择&#x200B;**图形项目**&#x200B;类别，然后将“帧”项目拖放到图形视图中。

+++

### 取景选择

如果在创建帧时图形中的选区处于活动状态，则该帧将自动调整为完全包括所选对象。

因此，使用键盘快捷键创建帧可以更快地将帧放在图形中。

![帧：取景选择](frame.resources/graph-frames_creation.gif "帧：取景选择"){zoomable="yes" align="center"}

>[!TIP]
>
> 创建帧后，其“标题”属性会自动获得焦点，以便您可以立即编辑帧的标题。

<table>
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

### 随机着色

创建帧时，其颜色默认设置为随机色相。

此行为可在[首选项](../../../../interface/preferences-window/preferences-window.md#graph)的&#x200B;**图形**&#x200B;部分中使用专用选项进行切换：“创建新帧时使用随机颜色”。

</td>
<td width="40%" style="border: 0;" valign="top">

![图形-帧-random-colors.gif](frame.resources/graph-frames-random-colors.gif){zoomable="yes"}

</td>
</tr>
</table>


## 处理帧

<table>
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

可以通过拖动帧的标题栏或标题栏来<b>平移</b>，或通过拖动其任何边框或边角来<b>调整大小</b>。

该图突出显示用于平移（蓝色）和调整大小（黄色）的交互区域。

</td>
<td width="40%" style="border: 0;" valign="top">

![帧：交互区域](frame.resources/graph-frames_interaction-zones.png "帧：交互区域")

</td>
</tr>
</table>

<table>
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

### 捕捉

默认情况下，移动或调整大小时，帧会捕捉为中等网格。

按住<b>Ctrl</b> (Windows) / <b>Cmd</b> (macOS)键可将此捕捉转换为小网格以进行更精细的调整。

</td>
<td width="40%" style="border: 0;" valign="top">

![帧：网格捕捉](frame.resources/graph-frames_grid-snapping.gif "帧：网格捕捉"){zoomable="yes"}

</td>
</tr>
</table>

## 属性

选择帧后，[属性](../../../../interface/properties/properties.md)停靠区中提供以下属性：

+++ 标题

**标题**&#x200B;位于帧的左上方。 可使用&#x200B;**标题可见性**&#x200B;属性打开或关闭标题的可见性。

可以将字幕的大小锁定为最小屏幕大小，以便在缩小图形时保持可读性。 您可以通过选中[帧](../../../../interface/the-graph-view/the-graph-view.md)工具栏的&#x200B;**信息**&#x200B;下拉列表中的“图形视图标题”选项来执行此操作。

![帧：标题](frame.resources/graph_frames_title.gif "帧：标题"){zoomable="yes"}

+++

+++ 描述

**描述**&#x200B;是可选的附加文本，可用于对帧的内容进行批注。

可以使用HTML标记设置文本的格式。 通过单击![](frame.resources/graph-frames_html-markup-button.png) **HTML标记**&#x200B;按钮来切换此格式。

请在下面的“描述”部分中了解更多信息。

![帧：描述](frame.resources/graph-frames_description.gif "帧：描述"){zoomable="yes"}

+++

+++ 颜色

**帧颜色**&#x200B;用于填充图形视图中的帧。 创建帧时，默认情况下，颜色为[随机设置](#random-coloring)。

使用拾色器编辑颜色。 颜色的Alpha 通道控制帧的&#x200B;*不透明度*，其中值为0表示帧完全透明。

![帧：颜色](frame.resources/graph-frames_colour.gif "帧：颜色"){zoomable="yes"}

+++

## 描述

可以使用将置入帧内的文本对帧进行批注。 文本与左侧对齐，从帧的左上角开始。 使用帧的[描述](#properties)属性编辑该文本。

<table>
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

### 标准

<b>Title</b>以粗体显示，位于帧的左上方。 可以打开或关闭字幕的可见性。

其大小可以锁定在最小屏幕大小下，因此在图形缩小时保持可读性。 您可以通过选中[帧](../../../../interface/the-graph-view/the-graph-view.md)工具栏的<b>信息</b>下拉列表中的“图形视图标题”选项来执行此操作。

</td>
<td width="40%" style="border: 0;" valign="top">

![帧（默认描述）](frame.resources/graph-frames-descr.png "帧（默认描述）"){zoomable="yes"}

</td>
</tr>
</table>

<table>
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

### HTML格式设置

可以使用帧&#x200B;**Description**&#x200B;属性中的HTML标记来设置文本的格式。 必须在该属性中使用![](frame.resources/graph-frames_html-markup-button.png) **HTML标记**&#x200B;按钮启用格式设置。

</td>
<td width="40%" style="border: 0;" valign="top">

![帧（HTML格式说明）](frame.resources/graph-frames-descr-html.png "帧（HTML格式说明）"){zoomable="yes"}

</td>
</tr>
</table>

您可以在帧的“描述”属性中复制并粘贴此示例，以为您自己测试此功能：

```
<h2>HTML formatting</h2>

<p>This is a description formatted using <b>HTML markup</b>.</p>

<p>Formattig text makes it more <i>pleasant</i>, <font color="#CC8822">impactful</font> and <code>clearly structured</code> for users.</p>

<p><img src="image_filepath">  Images are also supported! <sup>How nice!</sup></p>
```

以下是设置文本格式的有用标记列表：

+++ 设置标签HTML

|                          |                                             |
|--------------------------|---------------------------------------------|
| 粗体 | `<b>...</b>` |
| 斜体 | `<i>...</i>` |
| 颜色 | `<font color="#4A567C">...</font>` |
| 段落 | `<p>...</p>` |
| 换行符 | `<br>` |
| 标题 | `<h1>...</h1>`、`<h2>...</h2>`等 |
| 图像 | `<img src="{path_to_image}">` |
| 上标 | `<sub>...</sub>` |
| 无序列表（项目符号） | `<ul>   <li>...</li>   <li>...</li>  </ul>` |
| 有序列表（数字） | `<ol>   <li>...</li>   <li>...</li>  </ol>` |
| 代码 | `<code>...</code>` |


+++

## 包含规则

如果对象符合其包含规则，则将其视为帧中的包含对象。 这些规则因对象和特殊情况而异。 它们如下所示。

每个插图中的黄色符号表示一个点或区域，它们需要完全位于帧的边界内，对象才能包含在该帧中。

+++ 节点

<table style="border: 0">
<tr style="border: 0;">
<td width="75%" style="border: 0;" valign="top">

已使用&#x200B;**中心点**。

节点下方显示的徽章、连接器和信息均被忽略。

</td>
<td width="25%" style="border: 0;" valign="top">

![包含帧： nodes](frame.resources/frame_inclusion_node.png "包含帧： nodes")

</td>
</tr>
</table>

+++

+++ 停靠节点

<table style="border: 0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

已使用&#x200B;*主机*&#x200B;节点的&#x200B;**中心点**。

主机节点是节点停靠到的节点。

如果将多个节点停靠在一个链中，则整个链将使用最后一个停靠节点的主机节点。

</td>
<td width="40%" style="border: 0;" valign="top">

![帧包含：停靠节点](frame.resources/frame_inclusion_node_docked.png "帧包含：停靠节点")

</td>
</tr>
</table>

+++

+++ 高节点

<table style="border: 0">
<tr style="border: 0;">
<td width="75%" style="border: 0;" valign="top">

节点可以是不同的Height，这取决于其输入或输出连接器的数量。

当连接器被显示或隐藏、添加或删除时，节点的Height会从其&#x200B;*中心*&#x200B;进行调整。

</td>
<td width="25%" style="border: 0;" valign="top">

![帧包含：高节点](frame.resources/frame_inclusion_node_tall.png "帧包含：高节点")

</td>
</tr>
</table>

+++

+++ 点节点

使用点的&#x200B;**中心点**。\
连接器、门户图标和名称都将被忽略。

![帧包含：点节点](frame.resources/frame_inclusion_dot.png "帧包含：点节点")

+++

+++ 注释


<table style="border: 0; table-layout: fixed">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

使用了注释的&#x200B;*定界框*（黄色轮廓）的&#x200B;**中心点**。

父注释不遵循注释的包含规则。\
而是使用&#x200B;*父*&#x200B;节点的<b>中心点</b>。

节点下方显示的徽章、连接器和信息均被忽略。

</td>
<td width="50%" style="border: 0;" valign="top">

![帧包含：注释](frame.resources/frame_inclusion_comment.png "帧包含：注释")

</td>
</tr>
</table>

![帧包含：父注释](frame.resources/frame_inclusion_comment_parented.png "帧包含：父注释"){width="256px"}

+++

+++ 图钉

使用大头针图标的&#x200B;**提示**。

![帧包含：导航大头针](frame.resources/frame_inclusion_pin.png "帧包含：导航大头针")

+++

+++ 帧

<table style="border: 0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

使用嵌套帧的&#x200B;**定界框**。

这意味着嵌套帧必须完全在其他帧的范围内才能包含在后者中。

标题将被忽略。

</td>
<td width="40%" style="border: 0;" valign="top">

![帧包含：嵌套帧](frame.resources/frame_inclusion_frame.png "帧包含：嵌套帧")

</td>
</tr>
</table>

+++

## 使尺寸适合内容

![帧：大小适合内容](frame.resources/graph-frames_fit-size-to-content.png "帧：大小适合内容")

在图形中进行调整时，帧可能无法再顺畅地适应其内容。 在这种情况下，可以自动调整帧的位置和大小，以便其通过填充一个中等网格单元而调整到其内容的范围。

为此，请单击帧标题栏或标题栏上的&#x200B;**人民币**（请参阅[外观](#appearance)），然后在上下文菜单中选择<b>适合内容大小</b>选项。

>[!NOTE]
>
> 如果至少&#x200B;*一个*&#x200B;图形对象符合帧的[包含规则](../../../../interface/the-graph-view/graph-items/frame/frame.md)，则该选项可用。

<table style="border: 0">
<tr style="border: 0;">
<td style="border: 0;" valign="top">

### 适合描述文本

如果帧有描述，则对其进行调整以使用描述旁边的任何空白区域（如果可能）。

如果没有包含对象能容纳在该空间内，则进一步调整帧的Height以容纳描述。

</td>
<td style="border: 0;" valign="top">

![帧：大小适合内容（带说明）](frame.resources/graph-frames_fit-description.png "帧：大小适合内容（带说明）")

</td>
</tr>
</table>

+++ 示例

![帧：大小适合内容(GIF)](frame.resources/graph-frames_fit-size-to-content.gif "帧：大小适合内容(GIF)"){width="80%" align="left" zoomable="yes"}

+++

## 自动扩展

![帧：自动扩展](frame.resources/graph-frames_auto-expand.png "帧：自动扩展")

随着图形的增长，可能需要重新排列帧的内容。 节点可能会移动以便为添加留出空间，也可能需要将内容隔开更多以提高可读性。

为方便这些调整，在移动[包含的对象](#inclusion-rules)时，可能会自动扩展帧：在移动对象时随时按住<b>Shift</b>，以便自动调整帧边框来将该对象保留在其边界内。

这同样适用于可能包含多个对象的选区。 在这种情况下，将同时调整每个对象的主机帧。

如果对象未被帧的边界完全封闭，但仍满足其[包含规则](#inclusion-rules)，则只要按下<b>Shift</b>键，帧就会被调整为用一个中等网格单元格的额外填充来完全封闭。

>[!NOTE]
>
> 虽然在移动期间可随时按下或释放<b>Shift</b>键以触发或取消帧的自动调整，但在完成移动时必须按住&#x200B;*Shift*&#x200B;键以有效地应用调整。

+++ 示例

![帧：自动扩展(GIF)](frame.resources/graph-frames_auto-expand.gif "帧：自动扩展(GIF)"){width="80%" align="left" zoomable="yes"}

+++

## 独立与帧和内容交互

<table style="border: 0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

在移动帧之前，按住`Alt` (Windows、Linux) / `⌥` (macOS)，以独立于内容移动它。
移动帧时，帧的内容将保持不变。

</td>
<td width="40%" style="border: 0;" valign="top">

![帧：仅移动帧](frame.resources/graph-frames-move-frame-only.gif "帧：仅移动帧"){zoomable="yes"}

</td>
</tr>
</table>

<table style="border: 0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

在绘制选框选区以忽略选区中的帧之前，按住`Alt` (Windows、Linux) / `⌥` (macOS)。\
只有帧的内容会添加到选择中。

</td>
<td width="40%" style="border: 0;" valign="top">

![帧：仅选框选择内容](frame.resources/graph-frames-marquee-select-content-only.gif "帧：仅选框选择内容"){zoomable="yes"}

</td>
</tr>
</table>

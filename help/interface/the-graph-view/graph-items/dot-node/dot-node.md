---
helpx_url: "https://helpx.adobe.com/cn/substance-3d-designer/interface/the-graph-view/graph-items/dot-node.html"
breadcrumb-title: ""
description: 在Substance 3D Designer中使用点节点和门户节点创建连接点并整理图形流。
helpx_creative_field: ""
helpx_description: Designer > Interface > Graph view > Graph items
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 点节点（也称为门户）
user-guide-description: ""
user-guide-title: ""
source-git-commit: a1a8bdb1edb8783023191adc10e4351c7e510782
workflow-type: tm+mt
source-wordcount: '567'
ht-degree: 0%
---

# 点节点（也称为门户）

<table>
<tr style="border: 0;">
<td width="25%" style="border: 0;" valign="top">

![图形项： Dot node （也是Portal）](../graph-items.resources/graphatomic_dot.png "图形项： Dot node （也是Portal）"){width="200"}

</td>
<td width="75%" style="border: 0;" valign="top">

**点**&#x200B;节点是一个助手，它允许您通过重新路由和分组连接来简化和清理图形。 对于许多长连接通过其它连接或图形运行的IP地址尤其有用。

一对“点”节点可以作为&#x200B;**门户**&#x200B;来隐藏远距离连接，或用于路由连接可能具有挑战性的地方。

</td>
</tr>
</table>

## 创建点节点

可以通过以下任何方式添加任何图形类型的点节点：

+++ 在链接上插入

悬停连接时按住&#x200B;**Alt**&#x200B;键可显示“点”节点预览，然后单击LMB可在该位置的连接上添加“点”节点。

![插入点节点](dot-node.resources/dot-node-insert-optim.gif "插入点节点"){zoomable="yes" align="center"}

+++

+++ 节点连接器

从节点连接器拖动新连接时按&#x200B;**Alt**&#x200B;键，以便在该位置插入点节点。

您可以继续拖动新连接，并重复该操作以您喜欢的方式路由该连接。

![点：从连接器创建](dot-node.resources/graph-dot_create-from-connector.gif "点：从连接器创建"){width="80%" zoomable="yes" align="center"}

+++

+++ 节点菜单

按&#x200B;**空格键**&#x200B;显示&#x200B;**节点菜单**，然后选择“点”项或在搜索字段中键入`dot`以呈现该项并更快地找到它。

![节点菜单中的点节点](dot-node.resources/dot-node-insert-menu.png "节点菜单中的点节点"){width="80%" zoomable="yes" align="center"}

+++

>[!TIP]
>
> 创建“点”节点时，其“名称”属性会自动获得焦点，以便您可以立即编辑节点的名称。

<table style="border: 0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

## 合并链接

在将“点”节点移动到与“点”节点来自相同源的链接上时，按住&#x200B;**Alt**&#x200B;可将它们合并在一起。

</td>
<td width="40%" style="border: 0;" valign="top">

![合并链接](dot-node.resources/dot-node-congrenate-links-optim.gif "合并链接"){zoomable="yes"}

</td>
</tr>
</table>

## 门户

<table style="border: 0">
<tr style="border: 0;">
<td width="15%" style="border: 0;" valign="top">

![点节点作为入口 — 图标](dot-node.resources/dot-node-portal.png "点节点作为入口 — 图标")

</td>
<td width="85%" style="border: 0;" valign="top">

点节点可以作为&#x200B;**门户**&#x200B;用来在图形中长距离发送数据，而不会产生影响可读性的繁琐的长链接。 这有效地隐藏了Dot节点之间的链接。

</td>
</tr>
</table>

![点节点作为门户](dot-node.resources/dot-node-portal-demo.gif "点节点作为门户"){width="80%" zoomable="yes" align="center"}

### 创建门户

当发射机点节点被命名时，在两个点节点（发射机和接收机）之间自动创建入口。 点节点命名是通过在其&#x200B;**Name**&#x200B;属性中设置唯一标识符来完成的。

当图形中存在一个或多个命名的Dot节点时，可通过以下方式将任何Dot节点作为接收器连接到该节点：

* 在接收机的输入和发射机的输出之间建立链路；
* 在接收方的&#x200B;**输入门户**&#x200B;属性中选择发射方的名称。

复制或复制接收器可将它们与发射器的连接保留为入口。

### 正在识别门户

用作入口的点节点在用作入口的连接器旁有一个无线信号图标。

选择用作入口的任何“点”节点时，会以虚线的形式显示与其他入口的隐藏连接。

### 删除门户

当发射器的&#x200B;**名称**&#x200B;被清除或隐藏的连接被删除时，入口将被删除：

* 选择一个门户，然后选择隐藏的连接并将其删除；
* 选择接收器，然后按“属性”中&#x200B;**输入门户**&#x200B;下拉列表旁边的&#x200B;**X**&#x200B;按钮。

>[!IMPORTANT]
>
> [图形](../../../../function-graphs/fxmaps/fxmaps.md)不支持将点节点用作门户。

<table style="border: 0; table-layout: fixed">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

### 教程

我们已经制作了一个关于“点”节点作为门户的专用教程，单击缩览图即可在YouTube上观看它。

</td>
<td width="50%" style="border: 0;" valign="top">

[![dot-node-portal-tutorial.jpg](dot-node.resources/dot-node-portal-tutorial.jpg)](https://www.youtube.com/watch?v=n8ihB3YBRPo)

</td>
</tr>
</table>

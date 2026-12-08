---
helpx_url: "https://helpx.adobe.com/cn/substance-3d-designer/interface/the-graph-view/link-creation-modes.html"
breadcrumb-title: ""
description: 了解图形视图中的链接创建模式，以便高效地连接节点。
helpx_creative_field: ""
helpx_description: Designer > Interface > The graph view > Link creation modes
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 链接创建模式
user-guide-description: ""
user-guide-title: ""
source-git-commit: 4bc8119f74d46907451904f1824a73608cec762c
workflow-type: tm+mt
source-wordcount: '424'
ht-degree: 0%
---

# 链接创建模式

在图形中，可以使用以下三种模式之一连接节点：

<table style="table-layout:fixed">
<tr style="border: 0;">
<td style="border: 0;" valign="top">

![链接创建模式：标准](link-creation-modes.resources/link-creation-mode-standard.gif "链接创建模式：标准"){zoomable="yes"}\
*单击以放大*

</td>
<td style="border: 0;" valign="top">

![链接创建模式：材料](link-creation-modes.resources/link-creation-mode-material.gif "链接创建模式：材料"){zoomable="yes"}\
*单击以放大*

</td>
<td style="border: 0;" valign="top">

![链接创建模式：压缩材料](link-creation-modes.resources/link-creation-mode-compact-material.gif "链接创建模式：压缩材料"){zoomable="yes"}\
*单击以放大*

</td>
</tr>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

![](link-creation-modes.resources/link-creation-mode-icon-standard.png) **标准** (1)

不执行任何条件。

</td>
<td style="border: 0;" valign="top">

![](link-creation-modes.resources/link-creation-mode-icon-material.png) **材料** (2)

根据用途匹配输入和输出。

如果两个模式中只有其中一个有用法，则连接将像在标准模式中那样执行。

</td>
<td style="border: 0;" valign="top">

![](link-creation-modes.resources/link-creation-mode-icon-compact.png) **压缩材料** (3)

与材料相同。

属于同一&#x200B;*组*&#x200B;的输入和输出被折叠。

</td>
</tr>
</table>

您可以随时在图形工具栏中通过单击![](link-creation-modes.resources/link-creation-mode.png) **链接创建模式**&#x200B;按钮或使用上面列出的键盘快捷键在模式之间切换。

在&#x200B;**材料**&#x200B;和&#x200B;**压缩材料**&#x200B;模式中，禁止使用&#x200B;*不匹配用法*&#x200B;的输入和输出之间的连接。

## 模式

|                 | ![link-creation-mode-icon-standard.png](link-creation-modes.resources/link-creation-mode-icon-standard.png)<br>Standard | ![link-creation-mode-icon-材料.png](link-creation-modes.resources/link-creation-mode-icon-material.png)<br>材料 | ![link-creation-mode-icon-compact.png](link-creation-modes.resources/link-creation-mode-icon-compact.png)<br>压缩材料 |
|-----------------|-------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------|
| **输入** | 所有输入均可见。 | 所有输入均可见 | 每组仅1个输入 |
| **输出** | 所有输出均可见。 | 所有输出均可见 | 每组仅1个输出 |
| **链接** | 所有链接都可见。 | 所有链接均可见 | 每个组仅1个链接（绿色） |
| **连接** | 一个接一个地连接链接。 | 可以根据匹配的用法将多个链接作为一个多链接材料组连接在一起。<br>如果一端存在用法，则连接为标准连接。 | 可将多个链接作为一个单链接材料组连接在一起。 |

{style="table-layout:fixed"}

## 分配组

<table>
<tr style="border: 0;">
<td width="75%" style="border: 0;" valign="top">

您应该将组分配给图形的&#x200B;**输入**&#x200B;和&#x200B;**输出**&#x200B;节点，以便使用&#x200B;**材料**&#x200B;和&#x200B;**压缩材料**&#x200B;模式。

通过在&#x200B;**组**&#x200B;属性中填充组名称，可以在节点的&#x200B;**属性**&#x200B;参数中分配组。 组可以是任何字符串值，如果链接共享的&#x200B;*完全相同*（区分大小写），则将对链接进行分组。

引用某个图形的图形实例上的&#x200B;*用深色胶囊体*&#x200B;括起来，以直观方式表示该节点的分组输入和输出。

</td>
<td width="25%" style="border: 0;" valign="top">

![节点](link-creation-modes.resources/link-creation-mode-group-node.png "上的组胶囊体"){zoomable="yes"}上的组胶囊体

</td>
</tr>
</table>

![组属性](link-creation-modes.resources/link-creation-mode-group.png "组属性"){zoomable="yes" align="center"}\
*单击以放大*

## 与使用情况匹配的链接

链接分组后，需要将各个输入与输出匹配。 这是通过&#x200B;**输入**&#x200B;和&#x200B;**输出**&#x200B;节点的&#x200B;**用法**&#x200B;属性完成的。 如果输入和输出&#x200B;*之间的使用率匹配*，则将创建链接。 如果未找到匹配的用法，则不会建立链接。

![用法属性](link-creation-modes.resources/link-creation-mode-usage.png "用法属性"){zoomable="yes" align="center"}\
*单击以放大*

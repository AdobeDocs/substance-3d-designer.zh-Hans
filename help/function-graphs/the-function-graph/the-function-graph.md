---
helpx_url: "https://helpx.adobe.com/cn/substance-3d-designer/function-graphs/the-function-graph.html"
breadcrumb-title: ""
description: 了解Designer中用于创建自定义函数和可重用Substance网络的Node函数图形。
helpx_creative_field: ""
helpx_description: Designer > Substance function graphs > The Substance function graph
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: Substance功能图形
user-guide-description: ""
user-guide-title: ""
source-git-commit: 5dace66171739a8e00f6272f2698c3e293365bb1
workflow-type: tm+mt
source-wordcount: '395'
ht-degree: 0%
---

# 与图形的相似之处

乍一看，Substance功能图形与Substance图形非常相似，工作流程也几乎相同。

![函数图形](the-function-graph.resources/image2015-12-18-11-29-28.png "Substance函数图形")Substance

## 导航类似

在Substance功能图形中，可以按照在Substance图形中执行的方式创建和组织节点。

您可以用相同的方式访问节点：

* 从库
* 按空格键或Tab键
* 右键单击并使用“添加节点”菜单

### 工作流程类似

与在图形中一样，您也将通过链接一系列节点来构建函数，每个节点均使用前一个节点生成的结果。

输出将定义参数值或像素处理器节点的输出。

## 与图形的区别

### 节点

Substance功能图形中的可用节点与在Substance图形中会遇到的节点完全不同。 您可以在[此处](../nodes-reference-for-fun/nodes-reference-for-function-graphs.md)查看目录。

### 输出

与图形相反，函数只能有一个输出。

需要注意的另一点是，没有特定的输出节点用于插入最终结果。 相反，您可以直接标记为输出，即生成预期结果的节点：

![Substance函数图形的输出节点](the-function-graph.resources/image2015-12-18-13-49-43.png "Substance函数图形的输出节点"){width="80%" align="center" zoomable="yes"}


#### 如何定义输出节点？

要定义输出，只需右键单击生成预期输出的节点，然后单击&#x200B;*设置为输出节点：*

![定义输出节点](the-function-graph.resources/setoutputnode.gif "定义输出节点"){width="80%" align="center" zoomable="yes"}

>[!WARNING]
>
> **请仔细检查生成的结果类型**
> 
> 如果您注意到&#x200B;*设置为输出节点*&#x200B;呈灰显状态，则表示该节点生成的值不同于参数或像素处理器所需的值。

<table border="0">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

对于图形，可以导入在另一个图形中创建的函数。 可以通过右键单击参照图形并选择“打开参照”来打开它：

</td>
<td width="40%" style="border: 0;" valign="top">

![打开引用的Substance函数图形](the-function-graph.resources/image2017-6-27-10-44-55.png "打开引用的Substance函数图形"){zoomable="yes"}

</td>
</tr>
</table>

如果您有一个包含多个函数的SBS，您可以将其直接拖放到Substance函数图形中，并在显示的列表中选择要导入的函数：

![从包中删除Substance函数图形](the-function-graph.resources/sbsdrag.gif "从包中删除Substance函数图形"){width="80%" align="center" zoomable="yes"}

---
helpx_url: "https://helpx.adobe.com/cn/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/curve.html"
breadcrumb-title: ""
description: 使用“曲线”节点可通过可自定义的曲线调整纹理值，以实现精确的颜色和亮度控制。
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Curve
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 曲线
user-guide-description: ""
user-guide-title: ""
source-git-commit: c388146ea8751b2e33126d66a0a7c9543103de0b
workflow-type: tm+mt
source-wordcount: '608'
ht-degree: 2%
---

# 曲线

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![原子节点：曲线](../atomic-nodes.resources/comp_curve.png "原子节点：曲线"){width="200px"}

<b>进入：</b>个原子节点

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

使用自定义曲线重新映射图像中的值。

该节点提供了到图像色调重新映射的界面，类似于其他2D图像编辑应用程序。 用户可以放置点并调整贝塞尔曲线以重新映射输入，可以是灰度或彩色。当与渐变过渡一起使用以将其重新映射到特定Height配置文件时，该功能特别有用，它允许对斜面配置文件等进行非常精确的建模。

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="curve.resources/curve-tooltip.gif" alt="曲线工具提示" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

与大多数其他节点不同，“曲线”节点不具有带有滑块和参数的典型标准界面，而是提供成熟的曲线编辑器。 有关如何使用它的信息，请参阅下面可展开的部分。

[但是，这确实意味着Curve节点中的所有参数都不能公开到子图](../../../../compositing-graphs/manage-parameters/exposing-a-parameter/exposing-a-parameter.md)。 此处的唯一选项是使用[多开关](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/blending/multi-switch/multi-switch.md)在不同的曲线配置文件之间切换。



## 参数

|  |  |
| --- | --- |
| <b>应用/公开曲线</b> *布尔值* | 允许将用户曲线复制到输出，而不是将其应用于输入图像 |
| <b>曲线寻址</b> *布尔值* | 此参数确定如何处理输入中[0， 1]范围之外的HDR像素：最多可夹持或折叠[0， 1]。 |
| <b>曲线</b> *曲线键数组* | 用于映射输入灰度值的自定曲线。   可以使用[曲线编辑器](#curve-editor)进行编辑。 |

## 曲线编辑器

### 创建和移动点

要创建点，只需双击“曲线”视图上的任意位置：

![](curve.resources/createmovepoint.gif)

### 控制点影响

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

为了得到精确的结果，曲线节点为每个点提供了不同的模式：

</td>
<td style="border: 0;" valign="top">

![](curve.resources/curvepointsmodes.gif){zoomable="yes"}

</td>
</tr>
</table>

![](curve.resources/reset.png){width="20px"}将点模式重置为默认值。

![](curve.resources/lock.png){width="20px"}锁定/解锁2个贝塞尔曲线处理程序，以便用户可以一起或独立移动它们。

![](curve.resources/bezier_both.png){width="20px"}点的两侧由贝塞尔曲线处理程序控制。

![](curve.resources/bezier_r.png){width="20px"}点的右侧由贝塞尔曲线处理程序控制，而左侧保持平坦。

![](curve.resources/bezier_l.png){width="20px"}点的左侧由贝塞尔曲线处理程序控制，而右侧保持平坦。

![](curve.resources/flat.png){width="20px"}点边保持平坦

### 显示输入直方图

通过单击“![](curve.resources/histogram.png){width="20px"}”，可以显示/隐藏输入的直方图。

![](curve.resources/input_histogram.png)

### 单独控制每个通道（颜色输入）

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

当输入颜色节点时，您可以调整每个通道的曲线：

只需在右上方的下拉菜单中选择要调整的曲线：

</td>
<td style="border: 0;" valign="top">

![](curve.resources/channels_curves.png){zoomable="yes"}

</td>
</tr>
</table>

在“RGB曲线”模式下，单击“![](curve.resources/channels.png){width="20px"}”可切换各个声道曲线。



### 对齐、镜像和翻转

如果右键单击曲线视图，将会显示更多选项。

* **顶部对齐：**&#x200B;将所选点与最高的点水平对齐。
* **居中对齐：**&#x200B;将所选点水平对齐到选区的平均Height。
* **下对齐：**&#x200B;将所选点与最低点水平对齐。
* **水平/垂直分布：**&#x200B;在所选轴上分布点
* **水平/垂直翻转：**&#x200B;根据所选轴翻转所选点。
* **水平/垂直镜像：**&#x200B;根据所选轴镜像整个曲线

### 键盘快捷键

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

<b>LMB +拖动</b>

绘制一个选择框。

</td>
<td style="border: 0;" valign="top">

![](curve.resources/lmb_drag.gif){zoomable="yes" align="right"}

</td>
</tr>
</table>

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

<b>按住Shift并拖动</b>

限制X或Y轴上的移动。

</td>
<td style="border: 0;" valign="top">

![](curve.resources/shift_drag.gif){zoomable="yes" align="right"}

</td>
</tr>
</table>

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

<b>Alt + LMB +拖动</b>

暂时断开手柄可单独移动它们。

</td>
<td style="border: 0;" valign="top">

![](curve.resources/alt_lmb_drag.gif){zoomable="yes" align="right"}

</td>
</tr>
</table>

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

### 调整曲线的构图

调整处理程序时，您可能会遇到一个处理程序越过曲线视图的情况。

在这种情况下，可以使用![](curve.resources/fit.png){width="20px"}按钮使大小适合内容。

![](curve.resources/frame.png){width="20px"}按钮将缩放级别重置为1。

</td>
<td style="border: 0;" valign="top">

![](curve.resources/adjust_frame.gif){zoomable="yes" align="right"}

</td>
</tr>
</table>


## 输入连接器

|  |  |
| --- | --- |
| <b>输入</b> *灰度/颜色*&#x200B;主要 | 要处理的图像。 |


## 示例

*即将推出。*

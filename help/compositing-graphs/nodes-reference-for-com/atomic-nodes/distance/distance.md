---
helpx_url: "https://helpx.adobe.com/cn/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/distance.html"
breadcrumb-title: ""
description: 使用“距离”节点计算形状中的距离图，以创建蒙版和程序化效果。
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Distance
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 距离
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: dca782d34e74722a885501029add7863e005a53f
workflow-type: tm+mt
source-wordcount: '395'
ht-degree: 8%
---

# 距离

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![原子节点：距离](../atomic-nodes.resources/comp_distance.png "原子节点：距离"){width="200px"}

<b>进入：</b>个原子节点

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

查找蒙版中最近白色像素的位置，并从该位置输出渐变，或者输出源图像中该位置的颜色。

此节点从输入最大值超过0.5灰度值的任何像素创建向外线性渐隐（渐变）。

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="distance.resources/distance-tooltip.gif" alt="距离工具提示" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

不断扩大的外向渐隐一旦遇见另一小区，就会终止：它们永远不会重叠。 在内部，这会实际计算和显示到最接近像素> 0.5的距离，并将距离节点设置为固定/最大值。

可选的源映射允许将单元格与从次输入图的纹理合并。

距离节点并不是一个容易掌握的节点，但主要使用情形是以可靠的方式扩展现有蒙版（与模糊和调整对比度相比），生成Voronoi类型的噪声单元，以及用尖锐的线性轮廓斜切现有形状（稍后可以重新映射）。

有关详细信息，请参阅以下[示例](#examples)。



## 参数

|  |  |
| --- | --- |
| <b>颜色模式</b> *布尔值* | 在灰度图像和彩色输出图像之间切换。 同时更改“源输入”输入类型。 |
| <b>最大距离</b> *Float* | 调整最大距离以检测蒙版中最接近的边框，以像素为单位。 |
| <b>合并源/距离</b> *布尔值* | 确定可选的“源输入”与最终单元格的组合方式。<ul data-preserve-html="true"> <li data-preserve-html="true"><i>合并：</i>将“源输入”值与渐隐线性蒙版合并。 如果连接了“源输入”输入，则其值与计算的距离相结合。</li> <li data-preserve-html="true"><i>仅源：</i>仅从“源输入”生成纯色。</li> </ul> |
| <b>距离模式</b> *整数* | 选择计算所提取蒙版中到最接近边框的距离的方法：<ul data-preserve-html="true"> <li data-preserve-html="true"><i>欧几里德：</i>平方X/Y差的总和。</li> <li data-preserve-html="true"><i>曼哈顿：</i> X/Y差值绝对值的总和。</li> <li data-preserve-html="true"><i>切比雪夫：</i>X/Y差异的最大绝对值数。</li> </ul>  <div><img alt="距离模式示例" class="" data-preserve-html="true" id="root_content_flex_items_position_position-par_table_copy_copy_copy_row-yj03rtt-column-0i13nfd_image" src="distance.resources/distance-comparison.jpg" title="距离模式示例"/></div> |

## 输入连接器

|  |  |
| --- | --- |
| <b>蒙版输入</b> *灰度*&#x200B;主要 | 灰度蒙版，应计算其距离值的边界。   使用阈值0.5从图像中提取二进制蒙版，其中高于该阈值的所有值都是白色，而低于该阈值的所有值都是黑色。 |
| <b>源输入</b> *彩色/灰度* | 可选灰度图像，应从其中复制“蒙版输入”最近边框的像素值。 |


## 示例

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

![](distance.resources/distance-ex01.gif)

</td>
<td style="border: 0;" valign="top">

![](distance.resources/distance-ex02.gif)

</td>
<td style="border: 0;" valign="top">

![](distance.resources/distance-ex03.gif)

</td>
</tr>
</table>

---
helpx_url: "https://helpx.adobe.com/cn/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/directional-warp.html"
breadcrumb-title: ""
description: 使用定向翘曲节点将方向扭曲应用于用于创建流和运动效果的纹理。
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Directional warp
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 定向翘曲
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: dca782d34e74722a885501029add7863e005a53f
workflow-type: tm+mt
source-wordcount: '231'
ht-degree: 9%
---

# 定向翘曲

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![原子节点：方向变形](../atomic-nodes.resources/comp_directionalwarp.png "原子节点：方向变形"){width="200px"}

**<b>进入：</b>个原子节点**

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

根据强度图在指定方向上置换像素，可能会产生变形效果。

以用户设置方向扭曲输入，并乘以用户设置强度图。 它的工作方式与“变形”类似，但只是朝着特定的方向进行。

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="directional-warp.resources/directional-warp-tooltip.gif" alt="定向变形工具提示" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

“变形”节点是一个相当简单但有用的节点，可以用作其他更高级效果的良好基础。 还有更高级的替代项，例如其他感兴趣的相关节点是[斜率模糊](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/blurs/slope-blur/slope-blur.md)和[矢量变形](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/effects/vector-warp/vector-warp.md)。



## 参数

|  |  |
| --- | --- |
| <b>强度</b> *Float* | 设置变形的强度。 |
| <b>变形角度</b> *Float* | 设置变形效果的角度（以转角数为单位）。 |
| <b>输入筛选模式</b> *布尔值* | 控制是否使用最接近或双线性的筛选对<b>输入</b>采样。 |
| <b>强度图偏移</b> *Float* | 此值从<b>强度输入</b>图像值中减去。 |

## 输入连接器

|  |  |
| --- | --- |
| <b>输入</b> *灰度/颜色*&#x200B;主要 | 应用变形效果的灰度或彩色输入图像。 |
| <b>强度输入</b> *灰度* | 定义应应用于<b>输入</b>图像的变形量的灰度图像。 |


## 示例

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

![定向翘曲 — 示例1](directional-warp.resources/dir-warp.gif "定向翘曲 — 示例1"){zoomable="yes"}

</td>
<td style="border: 0;" valign="top">

![定向翘曲 — 示例2](directional-warp.resources/dir-warp02.gif "定向翘曲 — 示例2"){zoomable="yes"}

</td>
<td style="border: 0;" valign="top">

![定向翘曲 — 示例3](directional-warp.resources/dir-warp03.gif "定向翘曲 — 示例3"){zoomable="yes"}

</td>
</tr>
</table>

---
helpx_url: "https://helpx.adobe.com/cn/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/emboss.html"
breadcrumb-title: ""
description: 使用“浮雕”节点在纹理上创建浮雕效果，以向表面细节添加深度和浮雕。
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Emboss
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 浮雕效果
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: dca782d34e74722a885501029add7863e005a53f
workflow-type: tm+mt
source-wordcount: '258'
ht-degree: 9%
---

# 浮雕效果

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![原子节点：浮雕](../atomic-nodes.resources/comp_emboss.png "原子节点：浮雕"){width="200px"}

<b>进入：</b>个原子节点

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

根据指定的光源方向照亮图像中形状的侧面，以此应用浮雕效果。

即，该节点基于两个输入执行简单的二维着色，模拟光落在具有Height和深度变化的表面上。

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="emboss.resources/emboss-tooltip.gif" alt="浮雕工具提示" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

此节点不常用于类似PBR的项目，但它可用于某些需要在纹理中使用简单、烘焙的光照的情况。 或者，[具有光泽的浮雕](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/effects/emboss-with-gloss/emboss-with-gloss.md)和[Uber浮雕](../../../../compositing-graphs/nodes-reference-for-com/node-library/filters/effects/uber-emboss/uber-emboss.md)提供类似但更广泛的功能。



## 参数

|  |  |
| --- | --- |
| <b>强度</b> *Float* | 调整照明效果的全局强度。   设置“Height”映射的强度，从而设置光照效果的强度 |
| <b>光线角度</b> *Float* | 设置模拟光线的角度。   定义浮雕图像高光的照明角度 |
| <b>突出显示颜色</b> *Float/Float4* | 设置面向光源角度的区域颜色。   设置突出显示的输入图像（如果颜色为彩色）。 |
| <b>阴影颜色</b> *Float/Float4* | 设置背向光源角度的区域的颜色。   设置浮雕图像的阴影区域的颜色。 |

## 输入连接器

|  |  |
| --- | --- |
| <b>输入</b> *灰度/颜色*&#x200B;主要 | 提供基础的未着色颜色。 将其视为一种扩散色或基色纹理。 |
| <b>强度输入</b> *灰度* | 表示用于计算表面光线的高度图。 黑是低，白色是高。 |


## 示例

*即将推出。*

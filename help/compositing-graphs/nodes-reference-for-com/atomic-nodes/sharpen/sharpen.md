---
helpx_url: "https://helpx.adobe.com/cn/substance-3d-designer/substance-compositing-graphs/nodes-reference-for-substance-compositing-graphs/atomic-nodes/sharpen.html"
breadcrumb-title: ""
description: 使用“锐化”节点来增强纹理细节和边缘，以创建清晰、定义的表面细节。
helpx_creative_field: ""
helpx_description: Designer > Substance compositing graphs > Nodes reference for Substance compositing graphs > Atomic nodes > Sharpen
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 锐化
user-guide-description: ""
user-guide-title: ""
hold: true
source-git-commit: dca782d34e74722a885501029add7863e005a53f
workflow-type: tm+mt
source-wordcount: '143'
ht-degree: 4%
---

# 锐化

<table>
<tr style="border: 0;">
<td style="border: 0; width:33.33%; vertical-align:top" width="33.33%" valign="top">

![原子节点：锐化](../atomic-nodes.resources/comp_sharpen.png "原子节点：锐化"){width="200px"}

<b>进入：</b>个原子节点

</td>
<td style="border: 0; width:66.66%; vertical-align:top" width="66.66%" valign="top">

## 描述

锐化节点对输入执行锐化操作。 它是对图像应用最后锐化修饰的有用节点。

</td>
</tr>
</table>

<table>
<tr style="border: 0">
<td style="border: 0; width: 15%" width="15%"></td>
<td style="border: 0; text-align: center" align="center"><img src="sharpen.resources/sharpen-tooltip.gif" alt="锐化工具提示" /></td>
<td style="border: 0; width: 15%" width="15%"></td>
</tr>
</table>

从数学上讲，它与Photoshop的“USM锐化”非常相似，尽管名称不同。 它适用于基色地图之类的东西，但应该避免在法线图和金属地图等地图上使用。

## 输入

<b>输入</b> *彩色/灰度*（主要）\
应锐化的图像。

## 参数

<b>强度</b> *Float*\
设置锐化效果的强度。

<b>穿透Alpha</b> *布尔值*（当彩色图像连接到<b>输入</b>时可用）\
确定图像的Alpha 通道是应该锐化还是应该保持原样不变。

## 示例

![锐化节点 — 示例1](sharpen.resources/sharpen-ex.png "锐化节点 — 示例1")

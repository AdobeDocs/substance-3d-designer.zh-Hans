---
helpx_url: ""
breadcrumb-title: ""
description: 使用位移弹出窗口可快速调整应用于3D 场景网格的位移和曲面细分。
helpx_creative_field: ""
helpx_description: ""
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 3D 视图-位移弹出窗口
user-guide-description: ""
user-guide-title: ""
source-git-commit: 4ca3aaa4c93c8923641a521ebb09d596e59a7b7c
workflow-type: tm+mt
source-wordcount: '501'
ht-degree: 2%
---

# 位移弹出窗口

<table style="margin-top: 32px; margin-bottom: 32px">
    <tr style="vertical-align: top; border: 0">
        <td style="border: 0">
            <p>3D 视图工具栏中可用的位移弹出窗口为网格的位移和曲面细分提供了直接控件。</p>
            <p>有三个参数：<ul>
                <li>高度比例</li>
                <li>高度级别</li>
                <li>曲面细分</li></ul>
        </td>
        <td style="width: 60%; margin-left: 32px; border: 0">
            <img src="./displacement.resources/3d-view-displacement-popup-mograph.gif" alt="3D 视图中的位移弹出窗口" />
        </td>
    </tr>
</table>

## 高度比例

顶点沿其法线的最大位移距离，以场景单位表示。<br>
这是在高度图中行进的距离，值为1.0。

当图形连接到材料且该图形包括带有以下项的[输出node](../../../compositing-graphs/nodes-reference-for-com/atomic-nodes/output/output.md)
<code>heightScale</code> 用法，则弹出窗口中的Height缩放参数对于该材料是&#x200B;*禁用*
因为它目前由图形驱动。

>[!TIP]
> 
>使用[Height到正常世界单位](../../../compositing-graphs/nodes-reference-for-com/node-library/filters/normal-map/height-normal-world-units/height-to-normal-world-units.md)节点，并且其“Height深度”参数与“Height比例”值匹配
>确保使用位移时正确进行着色。

## 高度级别

高度图中用作位移Height *中点*的灰度值。
即用作0.0海拔的阈值。

低于该阈值的值导致顶点向后移位，而高于阈值的值导致
顶点被赶出家园。

## 曲面细分

曲面细分涉及通过在其段上添加网格来细分单个脸部顶点，然后连接
所有顶点的中心是新顶点，因此1个脸部将变为&#x200B;**6**。

该参数定义应递归细分脸部的次数。

曲面细分参数的&#x200B;*作用域*&#x200B;随当前使用的&#x200B;*渲染器*而变化：可以应用它
每个网格或每个材料。

### 每个网格

使用[光栅器](../3d-renderers/3d-renderers.md#rasterizer)或[GPU路径跟踪器](../3d-renderers/3d-renderers.md#gpu-path-tracer)渲染器时，场景中的每个网格对象都有一个&#x200B;*单独的对象*
细分值。

细分是基于上下文的：优化方式使它仅具有&#x200B;*非均匀Height值*或
将细分*非平坦高度图*，而不考虑参数值。

>[!TIP]
>
>该曲面细分技术涉及准备步骤，该准备步骤运行而不考虑实际发生的任何曲面细分。 （即`Tessellation factor = 1`）
>对于高多边形网格，此步骤可能很耗时，并且会在使用位移时显着影响性能。
>
>如果无需曲面细分，则可以通过在[场景浏览器](../scene-browser/scene-browser.md#scene-tree)中列出的`Mesh`对象的属性中将&#x200B;**细化级别**&#x200B;参数设置为`0`来完全禁用该技术。

### 每个材料

使用[OpenGL](../3d-renderers/3d-renderers.md#opengl)渲染器时，场景中的每个材料都有一个&#x200B;*单独的*细分值，该值包括
已应用于*使用该材料的所有脸部*。

细分不是上下文的：曲面被细分指定的次数，而不管其当前值如何
Height值或纹理。

## 正在可视化曲面细分

您可以通过检查网格的&#x200B;**线框**&#x200B;来可视化曲面细分结果。<br>
显示每个渲染器线框的步骤说明如下：

### 光栅器/GPU路径跟踪器

使用 <img src="../3d-view.resources/3d-view-scene-toolbar-render-settings.png" width="22" /> **渲染器设置**
 按钮，然后在“Properties”（属性）停靠区中，转到&#x200B;**“Render settings”（渲染设置）>“Diagnostic mode”（诊断模式）**，然后选择&#x200B;**线框
 (世界空间)**&#x200B;选项。

### OpenGL

使用 <img src="../3d-view.resources/3d-view-scene-toolbar-wireframe.png" width="22" /> **线框**
 按钮。

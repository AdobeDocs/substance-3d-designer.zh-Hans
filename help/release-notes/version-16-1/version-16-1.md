---
title: 版本16.1
description: 查看Substance 3D Designer版本16.1的发行说明，了解新增功能、改进和错误修复。
source-git-commit: c388146ea8751b2e33126d66a0a7c9543103de0b
workflow-type: tm+mt
source-wordcount: '1737'
ht-degree: 0%
---

# 版本16.1

此16.1版本提供了全新的图形设计，提高了可读性；提供了原生MaterialX导出以在任何兼容的管道中使用您的材料；并导入了Illustrator文件以直接在图形中重用您的矢量图稿。 它还为位图引入了新的大小调整选项。

*发行日期：2026年12月8日*

<img src="./version-16-1.resources/version-16-1-banner.png" alt="Substance 3D Designer版本16.1横幅" style="margin-top: 32px; margin-bottom: 32px">


## 新图形设计

图形是每个Designer工作流程的核心，它全新的外观呈现！

重新设计了节点、连接器和颜色，使图形&#x200B;**更易于阅读**，无论您是浏览大型图形的经验丰富的用户还是刚开始使用Designer。 建筑材料从未有这么好的感觉。

<img class="modal-image" style="display: block; margin: auto; margin-top: 32px; margin-bottom: 32px" src="./version-16-1.resources/version-16-1-graph-before-after.png" alt="Designer 16.0和16.1中的图形设计" />

### 现代化的外观

* **节点**&#x200B;现在具有圆角、更细的边框和更清晰的标题。
* 已重新设计&#x200B;**连接器**，包括折叠、分组和“添加输入”连接器。
* **选择和悬停状态**&#x200B;已重新设计，因此您始终知道正在与什么交互。
* **禁用、停靠和空节点**&#x200B;具有要一目了然的专用外观。
* **刷新的调色板**&#x200B;可帮助您快速区分节点类型，在缩小时，项状态颜色保持完全可见。

新设计适用于所有图形类型：Substance图形、功能图形和FX-Map图形。

<table style="margin-top: 32px; margin-bottom: 32px; table-layout: fixed">
    <tr style="border: 0">
        <td style="border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-graph-substance.png" alt="图形的新设计" /><br><i>图形</i>
        </td>
        <td style="border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-graph-function.png" alt="功能图形的新设计" /><br><i>函数图形</i>
        </td>
        <td style="border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-graph-fxmap.png" alt="适用于图形的新设计" /><br><i>图形</i>
        </td>
    </tr>
</table>

### 交互更流畅

搜索也经过改良： [搜索栏](../../interface/the-graph-view/node-finder/node-finder.md)现在&#x200B;**始终位于图形右上角**，模糊搜索返回更相关的结果。
生活质量的一些改进也加快了日常图形编辑速度：

* **在光标位置**&#x200B;创建了添加了快捷键的节点。
* 悬停时项目高亮显示，悬停的节点显示在重叠节点的顶部。
* 使用`F`键构图会忽略选定的连接并聚焦于选定的节点。
* 可以使用&#x200B;**随机帧**&#x200B;创建新颜色。
* 在绘制选择框时按住`Alt`可将帧排除在选择范围之外。
* **显示连接器名称**&#x200B;选项现在在FX-Map图形中可用。


## MaterialX导出

[MaterialX](https://materialx.org/)是用于表示丰富材料和外观开发内容的开放标准，在DCC、游戏引擎和渲染器中广泛受到支持，并且可通过USD移植。

在Designer 16.0[&#128279;](../version-16-0/version-16-0.md#openpbr-support)中引入了OpenPBR支持之后，您现在可以&#x200B;**将您的Substance图形导出为MaterialX材料**。 在Designer中创作一次材料，然后只需单击几下即可将其导入到任何MaterialX管道中。

<img style="display: block; margin: auto; margin-top: 32px; margin-bottom: 32px" src="./version-16-1.resources/version-16-1-materialx-render.png" alt="从Designer导出为MaterialX并在其他应用程序中渲染的材料" />

### 将图形导出为MaterialX

<table style="border: 0">
    <tr style="vertical-align: top; border: 0">
        <td width="50%" style="border: 0">
            <p>右键单击资源管理器中的Substance图形并选择<b>导出为MaterialX</b>，或在“导出输出”窗口中打开新的<a href="../../compositing-graphs/export-materialx/export-materialx.md">MaterialX选项卡</a>。</p>
            <p>Designer会与图形的所有纹理一起生成一个<code>.mtlx</code>文件：</p>
            <ul>
                <li>为纹理映射选择<b>专用文件夹</b>。</li>
                <li>根据图形的材质模型</b>检查输出<b>，以便导出的材料有效。</li>
                <li>支持<b>位移</b>。</li>
            </ul>
        </td>
        <td width="50%" style="text-align: right; margin-left: 32px; border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-materialx-export-tab.png" alt="在“资源管理器”上下文菜单中导出为MaterialX" />
        </td>
    </tr>
</table>

>[!NOTE]
>
>为了给新选项卡腾出空间，“导出输出”窗口的现有选项卡已重命名： **从图形**&#x200B;现在为&#x200B;**纹理**，**批处理**&#x200B;现在为&#x200B;**批处理纹理**。

<img class="modal-image" src="./version-16-1.resources/version-16-1-materialx-comp.png" alt="从Designer导出为MaterialX并在其他应用程序中渲染的材料" />
<i>材料在Designer中渲染，导出为.matx文件，然后使用Arnold在Autodesk Maya中渲染。</i>


## Illustrator文件导入

将您的矢量图稿直接导入Designer！ Adobe Illustrator文件(`.ai`)现在可以[用作位图资源](../../resources/ai-artboard-resource/ai-artboard-resource.md)，就像[Photoshop文档](../../resources/psd-resource/psd-resource.md)一样。

徽标、贴花、标签、图案……继续在Illustrator中进行设计，并重新使用您的图稿作为无限材质变化的起点。

### 链接Illustrator文件

<table style="border: 0">
    <tr style="vertical-align: top; border: 0">
        <td width="60%" style="border: 0">
            <p>通过资源管理器中的<b>链接&gt; Illustrator文件</b>链接</a> <code>.ai</code>文件，或者直接将其拖放到资源管理器或图形中。<a href="../../resources/importing-linking-and-new/importing-linking-and-new-resources.md#linked-resources"></p>
            <p>如果文件包含多个画板，则<b>选择图像</b>对话框允许您选择所需的画板。 每个画板都成为自己的资源，嵌套在资源管理器中其<code>.ai</code>文件下，与Photoshop文档的图层现在相同。</p>
            <p><a href="../../interface/preferences-window/project-settings/project-settings.md">项目设置</a>的“库”部分中的<b>“在Photoshop文档中显示图层”</b>选项现在也适用于Illustrator画板。</p>
        </td>
        <td width="40%" style="text-align: right; margin-left: 32px; border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-illustrator-explorer.png" alt="资源管理器中的Illustrator画板" />
        </td>
    </tr>
</table>

<img class="modal-image" style="display: block; margin: auto; margin-top: 32px; margin-bottom: 32px" src="./version-16-1.resources/version-16-1-illustrator-select-artboards.png" alt="列出Illustrator文件画板的“选择图像”对话框" />

### 在图形中使用画板

在位图节点中栅格化画板，这些节点是使用画板的&#x200B;**本机分辨率**&#x200B;创建的，并且使用&#x200B;**节点**&#x200B;的格式对其进行渲染。 结合新的[位图调整大小选项](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/bitmap/bitmap.md#parameters)，您的图稿完全按照您想要的方式放置。

由于`.ai`文件已链接，因此保存在Illustrator中的更改将在Designer中&#x200B;**自动重新加载**，因此您可以继续迭代图稿，而无需重新导入。 Photoshop文档的图层也是如此。

>[!NOTE]
>
>Illustrator文件导入仅适用于Windows和macOS。


## 位图调整大小选项

位图很少与图形的大小匹配。 [位图](../../compositing-graphs/nodes-reference-for-com/atomic-nodes/bitmap/bitmap.md)节点现在可让您完全控制位图如何适合其输出，因此徽标、贴花和其他非方形图像可保持其比例。

<table style="margin-top: 32px; margin-bottom: 32px; table-layout: fixed">
    <tr style="border: 0">
        <td style="border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-bitmap-stretch.png" alt="位图节点：拉伸调整大小模式" /><br><i>拉伸</i>
        </td>
        <td style="border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-bitmap-keep-aspect-ratio.png" alt="位图节点：保持长宽比调整模式不变" /><br><i>保持长宽比</i>
        </td>
        <td style="border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-bitmap-no-resize.png" alt="位图节点：无调整大小模式" /><br><i>不调整大小</i>
        </td>
    </tr>
</table>
<table style="border: 0">
    <tr style="vertical-align: top; border: 0">
        <td width="60%" style="border: 0">
            <p>Bitmap节点上提供了新参数：</p>
            <ul>
                <li><b>调整大小模式</b>控制位图在输出中的大小方式：<i>拉伸</i>完全填充输出（上一行为和默认设置），<i>保持长宽比</i>对位图进行缩放以适合其比例，以及<i>不调整大小</i>使位图保持原始大小。</li>
                <li><b>对齐方式</b>将位图定位在输出的<i>中心</i>或输出的<i>左上</i>角（如果位图未填充）。</li>
                <li><b>填充颜色</b>填充位图周围的空白区域。</li>
            </ul>
            <p><b>调整大小方法</b>参数仍允许您在<i>平滑</i>和<i>最接近</i>的筛选之间进行选择，并且在未调整大小时禁用此选项。</p>
        </td>
        <td width="40%" style="text-align: right; margin-left: 32px; border: 0">
            <img class="modal-image" src="./version-16-1.resources/version-16-1-fabric.png" alt="织物" />
        </td>
    </tr>
</table>

>[!NOTE]
>
>从Photoshop图层和Illustrator画板创建的位图节点现在使用两个与图层或画板的本机分辨率相匹配的分辨率的强大功能，就像其他位图一样。


## 其他更改

### 矢量图形编辑

SVG资源的[矢量编辑工具](../../resources/vector-graphics-svg-res/vector-editing-tools/vector-editing-tools.md)已得到增强，包括改进的形状和路径生成器、新的构造笔行为、优化的形状和路径修改器，以及完全支持锁定形状的长宽比。

### 图形图标

现在，使用我们新的内部[3D渲染器](../../interface/3d-view/3d-renderers/3d-renderers.md)生成图形图标以获得更准确的预览，并将鼠标悬停在“属性”中的图标可显示更大的预览。


## 发行说明

### 16.1.0

*（2026年12月8日发布）*

### 已添加

* [3D 视图]平移场景时，将相机保持在鼠标光标下
* [3D 视图]使用OpenPBR材料而非ASM加载场景文件
* [3D 视图]将“GPU 路径追踪”重命名为“GPU路径跟踪器”
* [位图]向位图节点添加调整大小选项（调整大小模式、对齐方式、填充颜色）
* [Bitmap]更新位图节点参数说明
* [引擎]更新至版本9.7.0
* [导出]将图形导出为MaterialX
* [导出]隐藏色彩空间组合框
* [导出]将“批处理”选项卡重命名为“批处理纹理”
* [导出]将“从图形”选项卡重命名为“纹理”
* [图形]使图形的外观和交互现代化
* [图形]更新Substance图形外观
* [图形]更新函数图形外观
* [图形]更新FX-Map图形外观
* [图形]使用快捷键时在光标位置添加节点
* [图形]允许在创建帧时使用随机颜色（色相）
* [图形]在缩小时显示完整项目状态颜色
* [图形]在其他节点的上方显示悬停的节点
* [图形]按住Alt键时不将帧包括在选择框中
* [图形]悬停时突出显示项目
* [图形]使用“F”键构建对象框架时，忽略所选连接
* [图形]搜索栏始终显示在右上方
* [图形]为FX-Map图形启用“显示连接器名称”图形信息选项
* [导入]导入Illustrator .ai文件并栅格化位图节点中的画板
* [导入]渲染Illustrator画板时使用节点格式
* [导入]使链接位图资源在用户界面中保持一致
* [导入]将“在Photoshop文档中显示图层”设置扩展到Illustrator画板
* [导入]改进父/子资源（Photoshop图层、Illustrator画板）的资源管理器布局
* [导入]当源文件更改时，自动重新加载Illustrator画板和Photoshop图层资源
* [参数]允许对枚举参数使用并排按钮
* [Player]支持Illustrator资源
* [属性]将工具提示添加到图形图标以进行更大规模的预览
* [属性]使用新的图形渲染器生成3D 视图图标
* [属性]将“NormalXYZ”色彩空间属性重命名为“DirectX/OpenGL”
* [搜索]使搜索工具始终在图形中可见
* [SVG]转换小工具的游标反馈
* [SVG]增强的路径生成器
* [SVG]增强的形状生成器
* [SVG]完全支持锁定形状的长宽比
* [第三方]更新到Qt 6.8.9
* [USD导出]使用纹理的原点命名导出的纹理，而不是通用名称

### 修复

* [2D 视图]“保持缩放”选项未正确恢复
* [2D 视图]切换UDIM以使用不可用的位图集时崩溃
* [3D 视图] 0和1的“调整级别”值会生成相同的结果
* [3D 视图]关闭Designer时崩溃
* [3D 视图]导出的GLB/GLTF场景损坏
* [3D 视图]从“从当前场景创建3D资源”创建的资源没有放在“&lt;pkg>/Resources”中
* [3D 视图]在特定情况下初始化期间使用内存垃圾绘制视口
* [辅助功能]导出输出对话框中不会自动宣布状态消息（仅限Windows）
* [辅助功能]“图案”旁边的“菜单”按钮在“导出输出”对话框中缺少标签（仅限Windows）
* [Content]高度挤出：“Normal format”参数的编辑器类型错误
* [崩溃]导入Python内置模块时的启动崩溃（仅限Windows）
* [引擎]混合节点：HDR蒙版被固定在使用编辑后的裁剪区域的GPU引擎上
* [资源管理器] “新建&lt;资源>”在“资源”中创建资源，而不考虑所单击的文件夹
* [导出]“导出输出”对话框在打开时显示“加载失败”消息
* [图形]当resize方法为“Nearest”时，使用两个资源的幂对Bitmap节点产生错误结果
* [图形]撤消重命名可能会在幽灵实例上触发更新路径对话框
* [I/O] “选择图像”对话框中无.webp和.surface文件的缩览图
* [导入]缩览图在“选择图像”对话框中不居中（仅限macOS）
* [库]计算图形缩略图时的随机崩溃
* [PSD]扩展名为。PSD（大写）的文件无法导入为.psd
* [资源]将包链接为资源还会链接其内容
* [搜索]修复模糊搜索问题
* [SVG]形状和路径绘制预览会忽略当前的填充颜色和描边颜色
* [UI] “增效工具管理器”对话框没有标题栏，无法移动（仅限macOS）
* [UI]在上下文中编辑时，曲线键卡住

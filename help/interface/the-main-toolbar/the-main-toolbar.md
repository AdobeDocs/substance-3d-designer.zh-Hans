---
helpx_url: "https://helpx.adobe.com/cn/substance-3d-designer/interface/the-main-toolbar.html"
breadcrumb-title: ""
description: 了解Substance 3D Designer中的主工具栏，以访问工作流程的常用工具和命令。
helpx_creative_field: ""
helpx_description: Designer > Interface > Main toolbar
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 主工具栏
user-guide-description: ""
user-guide-title: ""
source-git-commit: dc5c3de1463b822490c6c4270642b7f6fcbbafd3
workflow-type: tm+mt
source-wordcount: '876'
ht-degree: 3%
---

# 主工具栏

![interface-main-toolbar.png](the-main-toolbar.resources/interface-main-toolbar.png)

Designer主窗口顶部的主工具栏分为两部分：主菜单和快速访问按钮。 也可以通过&#x200B;**文件**&#x200B;和&#x200B;**编辑**&#x200B;菜单访问所有快速访问按钮功能。

>[!NOTE]
>
> 在&#x200B;*macOS*&#x200B;上，主菜单被移至macOS菜单栏。


## 快速访问按钮

| 图标 | 操作 | 描述 |
|:--|:--|:--|
| ![](the-main-toolbar.resources/newsubstance.png) | **新图形** | 打开[新建图形](../../compositing-graphs/creating-compositing-gra/creating-a-substance-compositing-graph.md)窗口。 |
| ![](the-main-toolbar.resources/open.png) | **打开** | 打开现有[Substance包(.SBS、.SBSAR、.SBSASM)](../../before-you-start/overview/overview.md)。 |
| ![](the-main-toolbar.resources/saveall.png) | **全部保存** | 保存[资源管理器](../../interface/the-explorer-window/the-explorer-window.md)中列出的所有包。 |
| ![](the-main-toolbar.resources/undo.png) | **撤消** | 撤消上一个操作。 |
| ![](the-main-toolbar.resources/redo.png) | **重做** | 重做上一个撤消的操作。 |

## 文件

| 操作 | 描述 |
|:--|:--|
| **新建** | 打开子菜单以创建图形或包。 <ul><li><b>新图形：</b>为您显示<a href="../../compositing-graphs/creating-compositing-gra/creating-a-substance-compositing-graph.md">新图形</a>窗口，通过此窗口可设置新的<a href="../../compositing-graphs/substance-compositing-graphs.md">Substance图形</a></li><li><b>新Substance函数图形：</b>创建具有<a href="../../function-graphs/function-graphs.md">函数图形</a>的新包</li><li><b>空：</b>创建空包。</li></ul> |
| **打开** | 打开现有[Substance包(.SBS、.SBSAR、.SBSASM)](../../before-you-start/overview/overview.md)。 |
| **最近的包** | 显示最近打开的包的列表。 单击条目将其打开。 |
| **打开上一个会话包** | 打开上一个会话关闭或结束时打开的所有包。 |
| **全部保存** | 保存所有打开的包，包括后台加载的包。 |
| **全部关闭** | 关闭所有打开的包。 |
| **重新加载资源** | 强制Designer重新加载[所有资源，包括位图和SVG数据](../../resources/importing-linking-and-new/importing-linking-and-new-resources.md)。 |
| **退出** | 关闭Substance 3D Designer。 |

## 编辑

| 操作 | 描述 |
|:--|:--|
| **撤消** | 撤消上一个操作。 |
| **重做** | 重做上一个撤消的操作。 |
| **首选项** | 打开[首选项](../preferences-window/preferences-window.md)。 |

## 工具

| 操作 | 描述 |
|:--|:--|
| **取消渲染** | 停止引擎的当前操作。 可用于中止不需要的繁重操作。 |
| **挂起引擎** | 挂起引擎。 这样可以加快编辑复杂的[图形](../../compositing-graphs/substance-compositing-graphs.md)。 |
| **切换引擎** | 打开窗口以选择渲染引擎。 选项包括：<ul><li><b>GPU引擎：</b>DirectX(Windows)/OpenGL(macOS、Linux)。</li><li><b>CPU引擎：</b>霓虹灯(Apple Silicon)/SSE（所有其他）</li></ul> |
| **Substance Player** | 管理Designer与Substance Player的集成： <ul><li><b>找到播放器：</b>让Designer知道播放器的安装位置。</li><li><b>下载播放器：</b>打开Substance Player文档的<a href="https://helpx.adobe.com/substance-3d-player/home.html">页面</a>，可以在此页面下载播放器。</li></ul> |
| **插件管理器** | 打开[增效工具管理器](../../scripting/plugin-manager/plugin-manager.md)窗口，您可以在其中安装、加载和卸载[适用于Substance 3D Designer的Python增效工具。](../../scripting/scripting.md) |


## Windows

| 操作 | 描述 |
|:--|:--|
| **新资源管理器** | 打开新的资源管理器停放。 您可以打开多个资源管理器坞站。 |
| **新3D 视图** | 打开新的3D 视图停放。 您可以打开多个3D 视图坞站。 |
| **新建库视图** | 打开新的库停放。 您可以打开多个库停放区。 |
| **Python编辑器** | 打开用于[评估和创建脚本](../../scripting/scripting.md)的Python编辑器。 |
| **重置布局** | 将工作区重置为默认布局。 所有窗口将重新排列，某些窗口可能会再次隐藏。 在程序布局有问题时使用。 |
| **取消最大化窗口** | 当任何面板为&#x200B;*最大化*&#x200B;时，此选项会将其取消最大化并恢复布局，就像窗口被最大化之前的&#x200B;*一样* |
| **资源管理器** | 显示/隐藏[资源管理器](../the-explorer-window/the-explorer-window.md)。 |
| **图形** | 显示/隐藏[图形窗口](../../interface/the-graph-view/the-graph-view.md)。 |
| **参数** | 显示/隐藏[属性](../properties/properties.md)。 |
| **控制台** | 显示/隐藏控制台窗口。 |
| **3D 视图** | 显示/隐藏[3D 视图](../../interface/3d-view/3d-view.md)。 |
| **依赖关系管理器** | 显示/隐藏[依赖关系管理器](../../interface/dependency-manager/dependency-manager.md)。 |
| **2D视图** | 显示/隐藏[2D 视图](../2d-view/2d-view.md)。 |
| **库** | 显示/隐藏[库窗口。](../../interface/the-library/the-library.md) |
| **主工具栏** | 显示/隐藏主工具栏（仅限快速访问按钮）。 |

>[!NOTE]
>
> 要了解有关Designer的面板管理、其自定义功能和工作流程增强功能的更多信息，请转至本文档的[自定义您的工作区](../../interface/customizing-your-wor/customizing-your-workspace.md)页面。

## 帮助

| 操作 | 描述 |
|:--|:--|
| **Tutorials** | 打开[Substance 3D教程](https://substance3d.adobe.com/tutorials/)网站（原为Substance学院）。 |
| **发行说明** | 打开包含最新版本更改日志的窗口。 |
| **技术要求** | 向您显示运行应用程序的技术要求。 |
| **文档** | 在[此文档](https://www.adobe.com/go/Substance-3D-doc-Designer_cn)上打开默认Web浏览器。 |
| **脚本文档** | 在本地Python API文档中打开Web浏览器。 |
| **论坛** | 在我们的[支持社区](https://forum.substance3d.com/)论坛上打开您的Web浏览器，以与社区联系并提问。 |
| **报告错误** | 打开错误报告窗口。 |
| **导出日志** | 将当前日志文件导出为压缩(.zip)文件，以便向技术支持部门提供。 |
| **提供反馈** | 在Adobe的[支持社区](https://www.adobe.com/go/Substance-3D-feedback-Designer_cn)主页上打开Web浏览器。 |
| **Substance 3D资源** | 浏览订户（以前为Substance Source）的[收费3D内容](https://substance3d.adobe.com/assets)。 |
| **Substance 3D社区资源** | 允许您浏览[免费社区资源](https://substance3d.adobe.com/community-assets/)（以前是Substance share）。 |
| **管理我的帐户** \* | 为您的Adobe帐户打开网页。 |
| **登录/注销** \* | 用于登录/注销Adobe帐户。 |
| **主屏幕** | 显示[主屏幕](../../interface/home-screen/home-screen.md)对话框。 |
| **新增功能** | 显示一个屏幕，其中突出显示添加到Designer最新版本中的功能 |
| **欢迎屏幕** \* | 显示一个屏幕，引导新用户了解Designer的用途及其在[Substance 3D生态系统](https://helpx.adobe.com/cn/substance-3d.html)中的位置 |
| **合作伙伴** | 允许您访问Designer中我们的合作伙伴针对第三方集成的免责声明和声明。 |
| **关于Substance 3D Designer** | 显示有关应用程序及其组件的信息，如版本号。 |

\*：这些选项仅在通过[Adobe Creative Cloud桌面版](https://creativecloud.adobe.com/en/apps/download/creative-cloud)安装的Designer版本中可用，该版本需要[Substance 3D订阅](https://www.adobe.com/cn/creativecloud/plans.html?amp%3Bplan=individual#filter=3dar)。

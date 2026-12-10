---
helpx_url: "https://helpx.adobe.com/cn/substance-3d-designer/interface/3d-view/scene-browser.html"
breadcrumb-title: ""
description: 使用场景浏览器导航和管理视口中的3D 场景元素、材料和对象。
helpx_creative_field: ""
helpx_description: Designer > Interface > 3D view > Scene browser
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: 场景浏览器
user-guide-description: ""
user-guide-title: ""
source-git-commit: 5dace66171739a8e00f6272f2698c3e293365bb1
workflow-type: tm+mt
source-wordcount: '789'
ht-degree: 1%
---

# 场景浏览器

3D视图的场景浏览器列出了场景中的所有元素及其层次结构。

它提供了用于选择对象、切换对象的可见性以及选择哪个材料应[覆盖场景材料](../../../learning-tutorials/workflows/working-with-3d-scenes/overriding-scene-materials/overriding-scene-materials.md)的控件。

由于Designer使用[USD](https://openusd.org/release/index.html)来描述和管理其场景，因此可以在该场景树中找到其术语和概念。

通过单击[3D视图场景工具栏](../../../interface/3d-view/3d-view.md)中的专用切换按钮![](scene-browser.resources/sceneBrowser-toggleButton.png)可显示该视图。

![场景浏览器 — 已加载3D 场景](scene-browser.resources/loaded3DScene.png "场景浏览器 — 已加载3D 场景"){zoomable="yes"}

## 场景树

<table>
<tr style="border: 0;">
<td width="70.00%" style="border: 0;" valign="top">

场景浏览器显示以分层树状结构排列的对象列表。

对象与其他对象有父子关系，最高为场景的根。 父对象有一个箭头按钮，用于展开或折叠其子对象的列表。

某些对象具有一些属性，选中时可在[属性](../../../interface/properties/properties.md)停靠区中显示和编辑：环境、相机、光照、`Mesh`对象和材料[覆盖](../../../learning-tutorials/workflows/working-with-3d-scenes/overriding-scene-materials/overriding-scene-materials.md)。

</td>
<td width="30.00%" style="border: 0;" valign="top">

![场景浏览器 — 场景树](scene-browser.resources/sceneBrowser-sceneTree.png "场景浏览器 — 场景树"){zoomable="yes"}

</td>
</tr>
</table>

将光标置于树中的任意项目上几秒钟，以显示工具提示，其中包含下列信息：

* <b>路径：</b>场景中对象的完整路径。
* <b>类型名称：</b>对象的USD类型。
* <b>文档：</b>有关对象作为场景元素的详细信息。

网格包含其他信息：顶点计数、脸部计数和UV计数。

### 由Designer添加的对象

<table>
<tr style="border: 0;">
<td width="70.00%" style="border: 0;" valign="top">

Designer会将一些对象添加到任何加载的场景中。 由Designer添加的对象以<b>粗体</b>标记。

使用“光照”、“环境”和“相机”菜单中的“编辑……”操作时，无论场景中是否存在其他光照、相机或环境，这些对象都是正在编辑的对象。

[导出](../../../learning-tutorials/workflows/working-with-3d-scenes/exporting-scenes/exporting-scenes.md)时，场景中包含这些对象。

</td>
<td width="30.00%" style="border: 0;" valign="top">

![场景浏览器 — Designer添加的对象以粗体列出](scene-browser.resources/sceneBrowser-addedByDesigner.png "场景浏览器 — Designer添加的对象以粗体列出"){zoomable="yes"}

</td>
</tr>
</table>

* <b>相机：</b>场景的默认相机。 这是唯一可在Designer中与之交互的相机。 已加载场景中包含的任何相机都会添加为默认相机的预设。
* <b>环境：</b>场景的默认环境。 任何应用于场景环境的纹理都将仅应用于该环境。 同样，环境旋转也只会影响该环境。\
  当加载的场景包含一个或多个环境光（在USD中[DomeLight](https://openusd.org/release/user_guides/schemas/usdLux/DomeLight.html)）时，将自动禁用默认环境以不干扰场景的环境光照。
* <b>点光#：</b>如果在“光源”>“编辑属性”中启用了任何Designer点光，则每个点光都会添加到场景中。

## 在场景中切换对象

### 所有类型

可以在场景中启用和禁用任何对象。 禁用后，对象不再对场景起作用：它不强制转换阴影、发光或反射光线。

父对象的状态会传递到其子对象，因此禁用父对象也会禁用其子对象。

通过单击对象的眼睛按钮![](scene-browser.resources/sceneBrowser-eyeButton.png)或单击对象的上下文菜单，可以切换对象的可见性。 该菜单提供了更多用于管理场景对象可见性的操作：

* <b>隐藏：</b>禁用所选对象。
* <b>显示：</b>启用所选对象。

某些操作会具体影响网格的可见性：

* <b>仅显示：</b>禁用除选定设备及其子设备之外的所有网格。
* <b>全部显示：</b>启用所有网格。

父对象具有以下附加操作：

* <b>隐藏子项：</b>递归禁用选定对象的所有子项。
* <b>显示子级：</b>递归启用选定对象的所有子级。
* <b>展开所有子项：</b>递归展开所选对象下的所有子项列表。
* <b>折叠所有子项：</b>递归折叠所选对象下的所有子项列表。

![场景浏览器 — 正在切换对象可见性](scene-browser.resources/sceneBrowser-toggleVisibility.gif "场景浏览器 — 正在切换对象可见性"){zoomable="yes"}

### 环境

任何环境光(DomeLight)的可见性可以用与其他对象相同的方式启用和禁用。

禁用环境光后，其对场景的光照作用也将被禁用。

如果启用了多个环境光，则它们的光照贡献是&#x200B;*累加*。

![场景浏览器 — 切换环境可见性](scene-browser.resources/sceneBrowser-toggleEnvLights.gif "场景浏览器 — 切换环境可见性"){zoomable="yes"}

### 光源

场景中的任何光源也是如此：您可以单独切换每个光源。

![场景浏览器 — 切换光照可见性](scene-browser.resources/sceneBrowser-toggleLights.gif "场景浏览器 — 切换光照可见性"){zoomable="yes"}

## 连接的材料

场景浏览器还允许您将任何被覆盖的材料连接到3D材料的[材料菜单](../../../interface/3d-view/3d-view.md)中由Designer列出的另一个视图。

<table>
<tr style="border: 0;">
<td style="border: 0;" valign="top">

Designer列出的材料是至少在一个网格上使用的场景树中的材料对象。

当[覆盖](../../../learning-tutorials/workflows/working-with-3d-scenes/overriding-scene-materials/overriding-scene-materials.md)这些材料中的任意一个时，将由Designer创建一个带有数字后缀的副本。

被覆盖的材料在其上下文菜单中提供了一个附加项：“[已连接材料](../../../learning-tutorials/workflows/working-with-3d-scenes/overriding-scene-materials/overriding-scene-materials.md)”子菜单列出可用于覆盖此材料的所有其他可用材料。

</td>
<td style="border: 0;" valign="top">

![场景浏览器 — 已连接的材料](scene-browser.resources/sceneBrowser-connectedMaterial.png "场景浏览器 — 已连接的材料"){zoomable="yes"}

</td>
</tr>
</table>

---
title: 导出为 MaterialX
description: Designer >Substance合成图形>导出到MaterialX
source-git-commit: 9df21860b983579a237f73a2de3cf3cec43f02e5
workflow-type: tm+mt
source-wordcount: '1243'
ht-degree: 1%
---

# 导出为 MaterialX


<table style="border: 0;">
<tr style="border: 0;">
<td width="75%" style="border: 0;" valign="top">

Designer可以将Substance图形的输出导出到MaterialX文件。

MaterialX标准用于以可移植的、可交换的格式描述表面或体积块的外观，供3D渲染器用于着色。\
外观由具有可扩展的标准图形库的节点定义。

它使用[XML](../../learning-tutorials/essentials/glossary/glossary.md#x)格式，并受许多应用程序和渲染器的支持，包括Autodesk Maya、Pixar RenderMan和NVIDIA Omniverse。

了解详情： [官方网站](https://materialx.org/)

</td>
<td width="25%" style="border: 0;" valign="top">

![MaterialX徽标](export-materialx.resources/materialx-logo.png){width="256"}

</td>
</tr>
</table>


## 如何导出到MaterialX

<table style="border: 0;">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

导出到MaterialX是从[导出输出](../exporting-bitmaps/exporting-bitmaps.md#displaying-the-export-outputs-dialog)对话框完成的。\
可以通过资源管理器中的专用操作直接访问`MaterialX`选项卡。

选定的图形输出将包含在导出的MaterialX文件中，但前提是它们满足以下&#x200B;*全部*&#x200B;要求：

1. 输出已启用
2. 输出连接到图形中的节点
3. 输出具有至少一个包含在目标材料定义中的已定义用法
4. 输出提供一个在目标材料定义中使用它时支持的类型的值

对于不满足这些要求的已启用的输出，将引发警告。 将鼠标悬停在警告上以详细了解此问题。

要求3和要求4将在下一节中详细说明。

</td>
<td width="40%" style="border: 0;" valign="top">

<img class="modal-image" src="export-materialx.resources/materialx-export-explorer.png" alt="资源管理器中的MaterialX导出选项" />

</td>
</tr>
</table>

### “导出”对话框

<table style="border: 0;">
<tr style="border: 0;">
<td width="60%" style="border: 0;" valign="top">

**导出输出**&#x200B;对话框的`MaterialX`选项卡允许您设置将所选图形输出导出到MaterialX文件。

导出选项如下所示。

`Outputs`部分列出嵌套在其组下的图形输出。\
每个输出按其标识符列出，任何不满足上面列出的要求的输出旁边都有一个警告图标。 将鼠标悬停在图标上以详细了解此问题。

如果未检查任何输出，或者没有符合要求的输出，则将禁用`Export MaterialX`按钮。

与`Textures`和`Batch textures`选项卡类似，设置保存在承载图形的SBS文件中，因此导出选项将在会话和系统之间保留。

</td>
<td width="40%" style="border: 0;" valign="top">

<img class="modal-image" src="export-materialx.resources/materialx-export-dialog.png" alt="MaterialX导出对话框" />

</td>
</tr>
</table>

| Option | 描述 |
|:--|:--|
| **MaterialX文件** | 要导出的MaterialX文件的路径。<br><br>可以手动编辑字段，如果路径无效并禁用“`Export MaterialX`”按钮，则会引发错误。<br>`.mtlx`扩展名会自动添加到文件名中。 |
| **地图文件夹** | 将纹理映射导出到的文件夹的名称。<br>如果保留为空，则默认情况下将以MaterialX文件命名。<br><br>此路径为&#x200B;*相对*&#x200B;并支持以下运算符：<br>`/`向下遍历文件夹层次结构，<br>`../`向上遍历文件夹层次结构，<br>`.`指定当前位置。<br><br>如果指定的位置当前不存在，则会自动创建它。<br>无效路径引发错误并禁用`Export MaterialX`按钮。 |
| **格式** | 导出的纹理映射的文件格式。 请确保选择一种支持纹理所需精度的格式。 |
| **图案** | 用于为导出的纹理映射命名的模式。<br><br>通过单击字段的箭头按钮可以使用宏。<br><br>默认情况下，`{usages}`宏集追加所有输出用法，用下划线`_`分隔。<br><br>下面的&#x200B;**模式**&#x200B;字段提供不带扩展名的导出纹理名称的预览。 选择输出以显示其文件名预览。 |

## 遵守目标材料定义

为了确保与目标渲染器兼容，导出的MaterialX文件必须定义符合指定材料定义的材料属性。

这可以通过检查每个输出的以下内容来实施：

>[!INFO]
>
>目前，Designer *仅*&#x200B;支持[OpenPBR](../../learning-tutorials/essentials/glossary/glossary.md#o)作为MaterialX导出的材料定义。

### 用法

<table style="border: 0;">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

[输出节点](../nodes-reference-for-com/atomic-nodes/output/output.md)具有`Usages`属性，该属性定义输出应连接到哪些材料属性。

对于OpenPBR，在[此处](../../interface/3d-view/material-properties/material-properties.md#openpbr)列出了这些属性的使用标识符。

例如，对于要连接到材料的“Specular粗糙度各向异性”属性的输出，它必须具有`specularRoughnessAnisotropy`用法。

</td>
<td width="50%" style="border: 0;" valign="top">

<img class="modal-image" src="export-materialx.resources/materialx-output-usages.png" alt="MaterialX导出对话框中的输出使用情况" />

</td>
</tr>
</table>

如果输出具有&#x200B;*多个*&#x200B;受支持的用法，则只要其值的类型兼容，它就会连接到导出的MaterialX文件中的所有相应属性。 （请参阅以下内容）\
如果输出具有&#x200B;*否*&#x200B;支持的用途，则输出将在导出的MaterialX文件中完全不存在。

如果多个输出的用法为&#x200B;*相同*，则只有&#x200B;*第一个*&#x200B;输出将连接到导出的MaterialX文件中的相应属性。\
输出顺序在[图形属性](../graph-parameters/graph-parameters.md#outputs)中定义。

### 值类型

<table style="border: 0;">
<tr style="border: 0;">
<td width="50%" style="border: 0;" valign="top">

输出的值由其连接的节点定义。

此值的类型必须为&#x200B;*兼容*，并且具有与输出连接的材料属性的类型。\
对于OpenPBR，这些类型在[此处](../../interface/3d-view/material-properties/material-properties.md#openpbr)列出。

对于图像，值可映射到以下类型：
* 颜色： `float3`，`vector3`
* 灰度： `float`

对于原始值（例如，来自[常量](../nodes-reference-for-com/node-library/values/constant.md)节点的类型），将严格按原样应用类型。

</td>
<td width="50%" style="border: 0;" valign="top">

<img class="modal-image" src="export-materialx.resources/materialx-output-value-type.png" alt="MaterialX导出中的输出值类型" />
<i>MaterialX导出中的输出值类型： <code>Color</code>可映射到Base color类型，<code>float</code>与金属性类型匹配，<code>Color</code>无法映射到Specular粗糙度类型并引发警告。</i>

</td>
</tr>
</table>


## 技术规格

Designer使用MaterialX **版本1.38**。

使用“材料”`surfacematerial`和“曲面”`surfaceshader`作为输入来定义材料。\
该着色器有一个专用的`SurfaceGraph`作为输入，其中包含导出的输出。

### 纹理和价值

对于每个图形输出，`input`将添加到`surfaceshader`中并根据材料属性键入。

如果为图形输出提供了&#x200B;*纹理*，则该输入将连接到引用该纹理的`SurfaceShader_ND_open_pbr_surface_surfaceshader`子图中的`UsdUVTexture`节点。

+++ 纹理输入示例

```
<open_pbr_surface name="Surface" type="surfaceshader">
    <input name="base_color" type="color3" output="base_color_rgb" nodegraph="SurfaceShader_ND_open_pbr_surface_surfaceshader" />
</open_pbr_surface>
<nodegraph name="SurfaceShader_ND_open_pbr_surface_surfaceshader">
<UsdUVTexture name="base_color_ImageTexture" type="multioutput" nodedef="ND_UsdUVTexture_23">
    <input name="file" type="filename" value="openpbr_coat/baseColor.png" />
    <input name="st" type="vector2" nodename="base_color_PrimvarReader" />
</UsdUVTexture>
<geompropvalue name="base_color_PrimvarReader" type="vector2" nodedef="ND_geompropvalue_vector2">
    <input name="geomprop" type="string" value="st" />
</geompropvalue>
<output name="base_color_rgb" type="color3" output="rgb" nodename="base_color_ImageTexture" />
```

+++

如果为图形输出提供&#x200B;*原始值*，则直接为该输入提供常量。

+++ 值输入示例

```
<open_pbr_surface name="Surface" type="surfaceshader">
    <input name="base_metalness" type="float" value="0.65" />
</open_pbr_surface>
```

+++

### 位移

如果图形的输出具有`height`用法，且其值为&#x200B;*纹理*，则“材料”`surfacematerial`将具有额外的“几何”`displacementshader`输入。\
该着色器有一个专用的`DisplacementGraph`作为输入，其中包含使用`height`的导出输出。

+++ DisplacementGraph示例

```
  <displacement name="Geometry" type="displacementshader" nodedef="ND_displacement_float">
    <input name="displacement" type="float" output="displacement_out" nodegraph="DisplacementGraph" />
  </displacement>
  <nodegraph name="DisplacementGraph">
    <subtract name="geometry_height_subtract" type="float" nodedef="ND_subtract_float">
      <input name="in2" type="float" value="0.5" />
      <input name="in1" type="float" output="r" nodename="geometry_height_ImageTexture" />
    </subtract>
    <UsdUVTexture name="geometry_height_ImageTexture" type="multioutput" nodedef="ND_UsdUVTexture_23">
      <input name="file" type="filename" value="openpbr_coat/height.png" />
      <input name="st" type="vector2" nodename="geometry_height_Place2d" />
    </UsdUVTexture>
    <place2d name="geometry_height_Place2d" type="vector2" nodedef="ND_place2d_vector2">
      <input name="offset" type="vector2" value="0, 0" />
      <input name="pivot" type="vector2" value="0, 0" />
      <input name="rotate" type="float" value="0" />
      <input name="scale" type="vector2" value="1, 1" />
      <input name="texcoord" type="vector2" nodename="geometry_height_PrimvarReader" />
    </place2d>
    <texcoord name="geometry_height_PrimvarReader" type="vector2" nodedef="ND_texcoord_vector2" />
    <output name="displacement_out" type="float" nodename="geometry_height_subtract" />
  </nodegraph>
```

+++

>[!NOTE]
>
>材料的`Height scale`属性（用于控制位移效果的强度）当前未导出到MaterialX，请参阅下面的[限制](#limitations)。

### 色彩管理

为确保在不同渲染器之间视觉的一致性，由Designer导出的MaterialX文件为纹理和值定义色彩空间。

#### 工作色彩空间

它在标题中定义，可用于所有未指定显式色彩空间的输入。

```
<materialx version="1.38" colorspace="lin_rec709_scene">
```

#### 纹理和值的色彩空间

大多数情况下，输入将定义`colorspace`属性以指定值或纹理的色彩空间。\
此属性将覆盖标头中定义的工作色彩空间。

对于&#x200B;**纹理**，它在文件路径旁边的`UsdUVTexture`输入级别定义。

```
# Base color
<UsdUVTexture name="base_color_ImageTexture" type="multioutput" nodedef="ND_UsdUVTexture_23">
  <input name="file" type="filename" value="openPBRCoat/baseColor.tif" colorspace="srgb_rec709_scene" />
  <input name="st" type="vector2" nodename="base_color_PrimvarReader" />
(...)
# Metalness
<UsdUVTexture name="base_metalness_ImageTexture" type="multioutput" nodedef="ND_UsdUVTexture_23">
      <input name="file" type="filename" value="openPBRCoat/metalness_metallic.tif" colorspace="raw" />
      <input name="st" type="vector2" nodename="base_metalness_PrimvarReader" />
    </UsdUVTexture>
```

对于&#x200B;**值**，它在常量值旁边的`surfaceshader`输入级别定义，并且仅针对&#x200B;*渲染的颜色*&#x200B;定义。 （即，省略了`raw`色彩空间。）

```
<open_pbr_surface name="Surface" type="surfaceshader">
  <input name="base_color" type="color3" value="0.2, 0.35, 0.6" colorspace="srgb_rec709_scene" />
  <input name="base_metalness" type="float" value="0.65" />
```

#### 色彩空间和色彩管理系统

纹理和值主要使用两种色彩空间，具体取决于它们是&#x200B;*原始数据*（例如，正常、粗糙度、金属度）还是&#x200B;*渲染的颜色*（例如，base color、发射颜色）。\
虽然`raw`始终用于原始数据，但渲染颜色的色彩空间取决于Designer中使用的色彩管理系统(CMS)。

导出的MaterialX文件中所用的色彩空间摘要：

| CMS | 工作色彩空间 | 数据输入 | 颜色输入 |
|:--|:--|:--|:--|
| **旧版** | `lin_rec709_scene` | `raw` | `srgb_rec709_scene` |
| **OCIO** | 从配置文件 | `raw` | 从配置文件 |


### 限制

**Height缩放**

如果图形定义使用`heightScale`的输出，则Designer当前无法将此值导出为“Geometry”`displacementshader`的`scale`输入。\
因此，目前应在文件或使用文件的MaterialX图形编辑器中手动设置此值。

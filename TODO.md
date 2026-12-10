---
source-git-commit: 47c41fe42fd87d402ccf62160887ac33a1d6395f
workflow-type: tm+mt
source-wordcount: '585'
ht-degree: 0%
---
# 待办事项


## 常规

### 工具

* [ 目录页的]模板+基于当前层次结构更新页面的脚本
* [ ]将现有节点页更新为提供的模板

### 附加项

* [ ]图形图例
* [ ]教程链接（While循环……）
* [ ]快捷键：为macOS添加触摸板快捷键
* [ AdobeDocs上Python API文档的]个入口点
* [ “文档弹出”页面中的]示例
* [ ]技术问题>应用程序无法启动：在Windows上手动安装VC Redist
* [ ]术语表：
  * [ ] HDR
  * [ ]金属性/金属
  * [ ] HDR
  * [ ]Specular
  * [ ]高度图
  * [ ]不透明度
  * [ ]弗鲁斯特姆
  * [ ]正切空间
  * [ ]种子/随机种子
  * [ ] FX-Map
  * [ ]像素处理器
  * [ ]预设
  * [ ]栅格化
* [ ]更新AGENTS.md和技能以管理：
  * [ ]图像：居中，缩放
  * [ ]个表格：自动/固定版面，文本对齐方式
* [ ] DESIGNER-12465： `Refine level`参数在高度图不存在或平时无效
* [ ] DESIGNER-12652：将用户指向OpenGL渲染器的性能疑难解答指南
* [ ] DESIGNER-11866： Tonemapping函数
* [ ] DESIGNER-10655：为像素处理器和FX映射添加示例+对示例项目的引用

### 更改

* [ ]重新构建[使用样条](help/learning-tutorials/workflows/working-with-path-and-splines/working-with-path-and-spline-tools.md)以优先调整样条
* [ ]更新`values-in-compositing-graphs`页面以说明新的常量值节点（并删除对黄色大纲的提及）
* [X]更新[Substance-compositing-nodes中的连接器图形视觉效果。md](/help/compositing-graphs/inheritance-compositing/inheritance-in-substance-compositing-graphs.md)
* [ ]决定是在[navigation-view.md](help/interface/the-graph-view/graph-items/navigation-pin/navigation-pin.md)和[the-navigation-view.md](help/interface/the-graph-view/the-graph-view.md)大头针上重复图形大头针gif，还是只在其中的一个页面上显示。
  * [ ]完成此操作后，从“大头针”页面中删除[旧gif](help/interface/the-graph-view/graph-items/navigation-pin/navigation-pin.resources/graph-pin_jumping.gif)。
* [ ]更新[3d-场景-resource.md](help\resources\3d-scene-resource\3d-scene-resource.md)页（旧gif、名为网格的场景、有关场景UDIM状态的过时信息）
* [ ]在“P”输入部分更新[working-with-sdf-functions.md](help\learning-tutorials\workflows\working-with-sdf-functions.md)页面，其中GIF已更改，需要相应地更新描述
* [ ]在节点参考页面、刷新面板视觉对象（不是节点）中，它们并未机械过时，而是看起来非常过时（例如，渐变和色阶）

### 修复

* [ ]修复[overview.md](help/getting-started/overview/overview.md)中图标的大小
* [ ]修复`BnW spots 2`页中的损坏图像
* [ ]修复节点页中第一个示例图像的链接(例如， 新噪声)
* [X]确认在[manage-parameters.md](help/compositing-graphs/manage-parameters/manage-parameters.md)的结尾是否应该存在空列

### 调查

* [ ]前/后组件


## 版本16.1

### 图形重新设计

* [X]合成图形
  * [X]个原子节点
  * [ ]个相关页面
* [ ]函数图形：
  * [ ]个原子节点
  * [ ]个类别颜色
* [ ] FX-Maps
* [X]图形视图视觉效果
* [X]个图形项
* [X]节点查找器

### 学习中心（`learning`分支）

- [X]了解哪些阻止下载SBS文件（在[此处](https://adobe-3di.slack.com/archives/CMF1JGMLY/p1790005804708379)询问）
- [X]了解如何在不面向公众或包含在ToC中的情况下实时测试页面：
  - 页面：将`hold: true`添加到首页
  - ToC：在ToC项目上添加`{hide-from-toc}`标记
- [X]浏览示例列表的筛选选项：微型网站？ （[示例](https://experienceleague.adobe.com/zh-hans/tools/campaign-error-codes)）
  - 评估是否有应用程序内库
- [ ]自动生成示例项
  - [ ]从文件收录元数据(JSON、YAML、...) —>使用SBS信息(使用图形属性+元数据（如果存在）)
  - [ 从SBS版本填充]最小版本
    - [ ]设置和查询每个Designer版本的SBS版本引用
  - [X]内嵌缩略图（单击可放大）
  - [X] `Beginner-friendly`标记
- [ ]为示例作者提供SBS验证工具
- [X]提及可从3D资源（含活动订阅）下载的SBS文件

#### 附加项

* [X]登陆页面

词汇表的微网站？

### 导入`.ai`个文件

* [X]添加`.ai`资源页
* [X]添加`.psd`资源页
* [X]更新`bitmap-resource`页
* [X]更新`vector-graphics`页
* [X]更新`resources`页

### MaterialX导出

* [X]添加`export-materialx`页
* [X]更新`exporting-bitmaps`页
* [X]更新`glossary`页
* [X]详细介绍色彩空间的处理

### 其他

* [X]更新`bitmap`原子节点页以包含新参数
* [X]用新的修改键更新`frame`页以忽略选框选区中的帧
* [X]在`version-16-1`页面中添加指向新内容的链接
* “随机帧颜色”首选项中的[X]新选项
* [ ]使用新的交互可视化更新`vector-editing-tools`页面视觉效果
* [X]将“GPU 路径追踪”重命名为“GPU路径跟踪器”

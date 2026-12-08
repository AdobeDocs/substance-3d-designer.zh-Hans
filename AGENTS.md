---
source-git-commit: cf20f309f28927258bf28a9cef3123650eb55c4a
workflow-type: tm+mt
source-wordcount: '795'
ht-degree: 0%
---
# AGENTS.md

此文件是AI代理和代码助理资料库指南的共享源。

## Substance 3D Designer文档

此存储库包含在Markdown中编写并发布在[Adobe Experience League](https://experienceleague.adobe.com/docs/substance3d-designer.html?lang=en)上的Substance 3D Designer文档。 没有应用程序构建步骤。 内容旁边包含小型Python创作实用程序及其单元测试。

## 存储库结构

* `help/` — 文档页面、可重用的包含和媒体。
* `help/guide/TOC.md` — 目录。 页面条目使用存储库根目录相对链接(`/help/...`)；分组条目可以是带有节锚点的纯标签。 `TOC.md`还带有页树元数据(`user-guide-title`、`breadcrumb-title`、`nudge`)。
* `help/assets/` — 共享资源，包括图标和模板以及旧版图像。 将新的特定于页面的媒体放入使用页面的`.resources`文件夹，而不是此处；保留共享资源及其引用。
* `help/learning-tutorials/essentials/glossary/glossary.md` — 词汇表，使用字母标题锚点（如`#a`和`#m`）按字母顺序排列。
* `help/_includes/snippets.md` — 可重复使用的片段，包括用`{{sample-<slug>}}`引用的示例目录行。
* `metadata.md` — 存储库级别的前台内容（云/解决方案/产品ID、`git-repo`等） 每`TOC.md`继承一次。 仅对存储库范围的元数据更改进行编辑；页面特定的元数据属于页面自己的头条。
* `redirects.csv`、`linkcheckexclude.json`、`markdownlint_custom.json`、`pipeline.opts` — 发布pipeline配置（重定向、链接检查异常、lint规则覆盖、管道选项）。
* `.agents/skills/` — 针对Experience League标记页面和节点引用页面的存储库本地创作技能。
* `scripts/generate-sample.py` - Python实用程序，用于添加或替换示例片段、插入其目录引用并将其下载内容和插图复制到目录的resources文件夹中。
* `tests/test_generate_sample.py` — 样本生成器的单元测试。
* `fix-image-names.py` — 一次性实用程序，使用括号后缀重命名`help/assets`个图像（例如，`foo(1).png`→`foo_1.png`），并重写每个Markdown引用以匹配。 不是任何常规工作流程的一部分；仅在此类文件名再次出现时手动运行。

## 文件夹/目录约定

遵循现有部分的文件夹布局，而不是从目录标签导出路径。 某些现有目录使用缩短名称或历史名称，而某些页面直接位于节文件夹中。

* 新建独立页面通常使用`<page-name>/<page-name>.md`，名称为kebab大小写。
* 节点引用页使用更严格的按节点文件夹约定，如下所述。
* 特定于页面的媒体（图像、GIF、视频）位于`<md-file-name>.resources/`中的Markdown文件旁边。

添加或移动可导航页面时，请同时更新`help/guide/TOC.md`和受影响的内部链接。 可重用的包含不是导航页。 更改现有已发布页面的路径时检查`redirects.csv`。

## 节点引用页

节点库树（例如`help/compositing-graphs/nodes-reference-for-com/node-library/<category>/<node>/<node>.md`）是具有不同布局的不同页面类型：图标/说明HTML表，后跟定位的`## Inputs` / `## Outputs` / `## Parameters`表(`#inputs`/`#outputs`/`#parameters`)和`## Examples`库。 它们使用&#x200B;**最小**&#x200B;正文（仅`title` + `description`），而不是下面的一般内容页面块（以`.../texture-generators/patterns/shape-splatter-v2/shape-splatter-v2.md`为模型）。 嵌入的媒体（图标，例如图像/GIF）位于页面旁边的同级`<node-name>.resources/`文件夹中，相对引用。 对于完整创作模板，请使用`generate-node-documentation`技能（如果存在）。

## 页面前页

保留现有页面的正文，除非该任务需要更改元数据。 较新的页面只能使用`title`和`description`；许多常规内容页面保留此旧块：

```yaml
---
helpx_url: "https://helpx.adobe.com/substance-3d-designer/<section>/<page>.html"
breadcrumb-title: ""
description: <one/two sentence SEO description>
helpx_creative_field: ""
helpx_description: Designer > <Section> > <Page>
helpx_experience_level: ""
helpx_learn_topic: ""
helpx_tags: ""
title: <Page title>
user-guide-description: ""
user-guide-title: ""
---
```

保持`description`准确而简洁 — 它用于SEO/搜索片段。

## 内容创作规则

* 英语是真理的来源；所有其他语言都从它平移。
* 指向其他文档页面的所有链接都必须是&#x200B;**相对**&#x200B;链接；指向外部资源的所有链接都必须是&#x200B;**绝对**&#x200B;链接。
* 使用Experience League的自定义扩展/gotcha在GitHub风格的Markdown中编写内容，记录在[此处](https://experienceleague.adobe.com/zh-hans/docs/contributor/contributor-guide/writing-essentials/markdown)。 在编辑`help/`下的页面之前，请先阅读`.agents/skills/write-experience-league-markdown/SKILL.md`；此外，请阅读`.agents/skills/generate-node-documentation/SKILL.md`以了解节点引用更改。
* 每个提交的更改都会通过CI中的自动Lint检查和链接验证（请参阅下文） — 在假定应用了规则或链接需要修复之前，请检查`markdownlint_custom.json`和`linkcheckexclude.json`。

## 验证/CI

* `.github/workflows/validate-articles.yml`在面向`main`的PR上运行，推送到`main`，手动发送和包含`retest`的PR注释，调用共享的`Adobe-Enterprise-Docs/workflows`可重用工作流来链接Markdown并验证链接。 此存储库中没有用于发布验证的本地等效脚本 — CI是这些检查的真值来源。
* 对于示例生成器的更改，请从存储库根目录运行`python3 -m unittest discover -s tests -p 'test_generate_sample.py'`。 生成器及其测试需要PyYAML (`import yaml`)；没有依赖关系清单。 这些测试与文章验证工作流程是分开的。
* `.github/workflows/mirror.yml`在推送时将`main`镜像到公共存储库；它是基础结构，而不是内容更改需要触及的内容。
* `markdownlint_custom.json`扩展共享的`markdownlint.json`规则集并禁用多个与Experience League的自定义标记扩展（例如内联HTML、非标准强调）冲突的规则(MD005、MD007、MD018、MD032、MD033、MD034、MD037、MD040)。 不要“修复”内容以满足这些已禁用的规则。
* `linkcheckexclude.json`将链接检查器应跳过的链接模式（当前为`example.com`/`example-end.com`）列入白名单。

## 工作惯例

* 这是包含大量发行说明的文档 — 发行说明位于`help/release-notes/`下，每个版本有一个文件夹（例如，`version-16-0`），以及`all-changes`和`old-versions`聚合页面。 添加新版本时，请按照现有版本文件夹作为模板进行操作。
* 若要使用该实用程序添加示例，请运行`python3 scripts/generate-sample.py <sample.yml>`。 YAML需要非空字符串字段`Title`、`File` （`.sbs`或`.zip`）、`Description`、`Illustration` （`.png`、`.jpg`或`.jpeg`）和`Minimum version` (`<int>.<int>.<int>`)。 资源路径是相对于YAML文件解析的。 在替换现有样本或资源之前，实用程序会提示。
* 保持`help/_includes/snippets.md`中的示例定义、`help/learning-tutorials/all-samples/all-samples.md`中的引用及其`all-samples.resources/`目录中的资源同步。 保留`<!-- sample-item -->`插入标记。

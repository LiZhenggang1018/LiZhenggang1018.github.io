# Agent Guidelines for Academic Pages (academicpages.github.io, v.0.9.x)

**This file contains important information for coding agents working in this repo.**

`academicpages.github.io` is a Jekyll theme for academic, professional, and personal portfolio-oriented websites. The the typical use pattern is to "Use this template" to "Create a new repository" (see [Creating a repository from a template](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-repository-from-a-template)) where the user will then make their own edits to customize the template to create their own personal GitHub pages website. 

If a user has created a personal website, there is **no need** to create a pull request back to the `academicpages.github.io` repository.

## 工程规则：_posts 目录文件登记

每当有新的 `.md` 文件添加到 `_posts/` 目录下时，必须同步完成以下两步，保证新文章在博客目录中可见：

1. 将新文件名的超链接条目追加到 `_posts/0_目录.md` 列表末尾。
2. 将同样的超链接条目追加到 `_pages/year-archive.md` 列表末尾（该页渲染在 `https://lizhenggang1018.github.io/year-archive/`）。

> `0_目录.md` 文件名用数字 `0` 开头，使其在 GitHub 文件树按字节序排序时排在所有文章（首字符为大写字母或中文）之前，始终显示在第一个。

超链接统一指向 GitHub 仓库 blob 页，格式如下（文件名中空格编码为 `%20`、`&` 编码为 `%26`）：

```markdown
- [<文件名>](https://github.com/LiZhenggang1018/LiZhenggang1018.github.io/blob/master/_posts/<URL编码后的文件名>.md)
```

> 两处列表内容保持一致，`_posts/0_目录.md` 与 `_pages/year-archive.md` 的条目需同步更新。

## 工程规则：_posts 新增 md 时自动修复加粗渲染问题

`_posts/` 下的 `.md` 由外部网页工具自动导出，常出现「`**`（加粗）与代码 token/特殊符号混用导致 GitHub 预览渲染裸露或错乱」的问题。每当新增 `.md` 文件到 `_posts/` 目录时，必须自动扫描并修复此类问题。

### 触发场景（需修复）

`**...**` 包裹的内容属于以下情况时，GitHub/CommonMark 无法正确渲染为加粗，会裸露成字面 `**` 或错乱：

1. **内侧有空白的**：闭合 `**` 前有空格（如 `**[[unlikely]] **`）——CommonMark 规定闭合分隔符前不得有空白。
2. **包裹代码 token 的**：编译选项/属性/宏/关键字等，如 `**-O3**`、`**attribute((always_inline))**`、`**[[likely]]**`、`**__restrict**`、`**-fno-rtti**`、`**[[no_unique_address]] **`。
3. **紧贴标点导致 flanking 判定失败的**：`**` 一侧紧邻 `-`、`(`、`[`、`_` 等非字母数字字符。
4. **内侧结尾是全角标点、且闭合 `**` 后紧跟汉字**：如 `**谦逊：**你不是...`、`**学会批评。**诀窍...`。此时闭合 `**` 前是标点（`：。，？！；、`），后跟汉字而非空白/标点，右侧 flanking 判定失败 → 裸露 `**`。这是网页工具导出中文加粗时的**高频隐蔽问题**，务必检查。

### 修复方式

统一把被包裹的**代码 token 改为行内反引号（`` `xxx` ``）**，去掉 `**` 加粗——这既符合代码语义，也绝不触发分隔符规则：

| 现状（易错） | 修复为 |
|---|---|
| `**-O3**` | `` `-O3` `` |
| `**attribute((always_inline))**` | `` `attribute((always_inline))` `` |
| `**[[likely]] [[unlikely]] **` | `` `[[likely]]` `` `` `[[unlikely]]` `` |
| `// **error: xxx**`（代码注释内） | ``// `error: xxx` `` |
| `**谦逊：**你不是...`（内侧结尾全角标点） | `谦逊：你不是...`（去加粗）或 `**谦逊**：你不是...`（标点移出） |
| `**学会批评。**诀窍...` | `**学会批评**。诀窍...`（句号移到加粗外） |

> 若确需加粗的代码，用 ``**`xxx`**`` 且 `**` 内侧不留空格。纯文本加粗（非代码）保持 `**文本**`、首尾不留空格即可；**加粗内容内部结尾不要带全角标点**，应把 `：。，` 移到 `**` 之外。

### 扫描与校验

用正则提取所有 `**...**` 配对，逐条检查：

1. 内侧是否有首尾空白；
2. 是否是代码 token（`-O[0-9]`、`attribute`、`[[...]]`、`__xxx`、`-f...`、`builtin_`、`-W...` 等）；
3. **内侧最后一个字符是否为全角标点（`：。，？！；、）】」`），且闭合 `**` 后是否紧跟非空白字符（尤其是汉字）**。

命中即按上表修复（代码 token 改反引号；纯文本中文加粗则把结尾标点移出 `**` 或整体去加粗）。

建议的正则参考（PowerShell）：
```powershell
# 检查内侧结尾是全角标点的加粗
Select-String -Path <file> -Pattern '\*\*[^*]*[：。，？！；、）】」]\*\*'
```

**注意排除误报**：
- Markdown 链接文字里的 `**`（如 `**HOPL4**](...)`）不是问题，不要误改。
- 中文正文里恰好含 `**` 字样的（如 `光斑占画面高度比例 `）不要误改。

修复后须确认：全仓（排除 `_posts/0_目录.md` 目录索引）无「`**` 包裹代码 token 且内侧含空白/紧贴标点」的残留，再按单文件策略提交推送。

## 工程规则：_posts 文章配图插入

图片素材放在 `images/src/<文章名>/`，需要插入到 `_posts/<文章名>.md` 对应位置。图片文件名已命名为可与正文对应处文字匹配，插入时以 md 中对应文字行作为锚点。

### 素材引用与编码

- **优先直接引用，不复制二进制**：若图片已在远端 git 跟踪（`git ls-files "images/src/*"` 可见、`git ls-tree HEAD images/src/` 有条目），直接引用 `/images/src/<文章>/<图片名>`，不要复制或新增二进制文件。公司内网网关会 403 拦截二进制 push（PNG 即使 30KB 也被拒），而纯文本可正常推送。
- **URL 必须百分号编码**：图片名常含空格/`&`/中文。空格→`%20`、`&`→`%26`、中文→UTF-8 百分号，否则 Markdown 遇空格会断链。用 Python `urllib.parse.quote(seg, safe="")` 逐路径段编码（保留 `/` 分隔）。

### 不要使用 kramdown 专有属性

- `![alt](url){: .align-center }` 是 **kramdown 专有语法**，GitHub 网页端（GFM）不识别，会把 `{: .align-center }` 原样显示为字面文字。改用 HTML：`<div align="center"><img ... /></div>` 或缩进内联 `<img>`。

### HTML 块前后必须留空行（关键）

- `<div align="center"><img ... /></div>` 是**列 0 的 HTML 块**。若其后**紧跟正文且无空行**，CommonMark/GFM 会把紧随的行当作该 HTML 块的内容**原样输出、不再解析 Markdown**，表现为链接变字面 `[文字](url)`、加粗 `**xx**` 失效、列表失效等「图片后文本乱码」。
- 同理，缩进内联 `<img>`（HTML 块）后若紧跟 `\t- 列表` 且无空行，后续列表也会被 HTML 块吞掉变纯文本。
- 规则：**任何图片 HTML 行（`<div>` 或 `<img>`）的前后都各留一个空行**，与其后的 Markdown 内容充分分隔。

### 列表内插图必须与上下文同缩进（关键）

- 若插入点位于 **tab/空格缩进的列表项内部**，绝不能插入列 0 的 `<div>` 块。列 0 的块级元素会**终止列表**，导致其后的缩进文本失去列表归属、被当作**缩进代码块**，表现为「图片之后的原有文本格式全部错乱」。
- 正确做法：改为与上下文**同缩进**的内联 `<img src="..." alt="..." style="display:block;margin:0 auto;max-width:100%;height:auto" />`，使其归属所在列表项，不打断列表。顶层段落间的图可用列 0 的 `<div align="center">` 包裹。

### 验证

- 本地无 Jekyll 时，用 `markdown-it-py`（CommonMark 渲染，接近 GitHub）检查：`<pre><code>` 出现次数不应因插图而增加；渲染出的 `<img` 数应与插入图片数一致，且图片不出现在 `<pre><code>` 内。
- 修复后确认全仓 `_posts/*.md` 无 `{: .align` 字面残留，再按单文件策略提交推送。

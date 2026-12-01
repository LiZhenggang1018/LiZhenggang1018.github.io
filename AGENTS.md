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

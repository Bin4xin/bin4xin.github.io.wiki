# Wiki Quick Start

> Wiki 开发文档书写规范与快速上手指南。

---

## 文档书写规范

- 统一在 Git 各项目对应的 Wiki 上面书写开发文档
- **不要**在 Wiki 界面中直接编写文档，需要将 Wiki（如 `{github-repos}.wiki.git`）clone 到本地进行编写
- 使用 **Markdown** 格式书写文档，推荐使用 Typora 编辑器
- 文件名即是文档标题，文件名需要清晰、有意义
- 不要随意建目录，注意目录的分类、概括性，尽量不使用多层级目录
- Wiki 首页 `Home.md` 用于书写项目的全局信息与整体架构
- 侧边栏页面 `_Sidebar.md` 用于组织全站目录索引
- 各链接不要带 `.md` 后缀，只需要文件名即可，否则会打开成 md 原文件
- 附件资源放在 `uploads` 目录下，根据不同归类，可以新建不同的子目录

---

## Wiki 介绍

GitHub 中每个代码库有一个 Wiki 功能，可以方便的为项目编写相关的 Wiki，并且提供了一个可视化编辑界面来编写文档。

> [!NOTE]
> Wiki 的可见性和编辑权限取决于仓库的公开状态及你的仓库角色。

---

## Clone 到本地

```bash
git clone ${代码仓库}.wiki.git

# 示例：
git clone https://github.com/Bin4xin/bin4xin.github.io.wiki.git
```

然后就会看到一个 `${代码仓库}.wiki.git` 的目录，接下来就可以在本地进行编写，然后通过 Git 提交管理。

> [!TIP]
> - 本地构建站点请参考 [Jekyll Quick Start](../构建/构建-Jekyll-Quick-Start)。
> - 也可以参考 [sentrylab-blog Quick Start](../构建/构建-sentrylab-blog-Quick-Start) 了解站点运行方式。

---

## 目录结构

一个标准的 wiki 目录结构如下：

```
.
├── uploads/
├── 文档目录1/
├── 文档目录2/
├── _Sidebar.md
└── Home.md
```

| 文件/目录 | 说明 |
|-----------|------|
| `Home.md` | Wiki 首页，存放项目介绍与全局导航 |
| `_Sidebar.md` | Wiki 全局侧边栏，用于组织常用页面链接 |
| `uploads/` | Wiki 的附件资源上传路径，里面可以新建子目录 |

> [!NOTE]
> 本页写作规范参考自 [《基于 GitLab Wiki 的开发文档书写规范》](https://www.xiaojun1024.com/archives/186)。
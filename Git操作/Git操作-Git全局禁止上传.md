# Git 全局忽略文件

> 通过全局 `.gitignore` 配置，禁止特定文件类型提交到仓库。

---

## 禁止特定文件（如 .DS_Store）

### 1. 将文件加入全局 .gitignore

```bash
echo .DS_Store >> ~/.gitignore_global
```

### 2. 将全局 .gitignore 注册到 Git 配置

```bash
git config --global core.excludesfile ~/.gitignore_global
```

---

## 禁止整个文件夹

在 `.gitignore` 文件中添加以下内容：

```gitignore
_site/
.sass-cache/
.jekyll-cache/
```

---

> [!TIP]
> - `.DS_Store` 是 macOS 系统自动生成的目录描述文件，对项目无意义，建议全局忽略。
> - `.gitignore_global` 对所有本地仓库生效，适合配置通用的忽略规则。
> - 单个项目的忽略规则请在项目根目录的 `.gitignore` 中配置。

---

## 参考链接

- [Git 官方文档 - .gitignore](https://git-scm.com/docs/gitignore)
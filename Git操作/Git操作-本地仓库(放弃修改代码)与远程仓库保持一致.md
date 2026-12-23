# 本地仓库与远程仓库保持一致

> 放弃本地修改，强制覆盖为远程最新代码。

---

## 适用场景

在使用 Git 的过程中，有些时候我们只想要 Git 服务器中最新版本的项目，对本地的修改不做任何理会。这在自动化部署项目中很有作用，比如用 SaltStack 部署 web 项目，强制覆盖可以保持与服务器内容一致。

---

## 操作步骤

### 1. 拉取远程所有分支

```bash
git fetch --all
```

### 2. 重置本地到远程最新版本

```bash
git reset --hard origin/main
```

> [!TIP]
> 如果主分支名称为 `master`，请将 `main` 替换为 `master`。

### 3. 拉取最新代码

```bash
git pull
```

---

## 注意事项

> [!WARNING]
> 重置操作会 **丢弃所有本地未提交的修改**。执行前请确认工作区内容已备份或不再需要。

> [!TIP]
> - 可以将 `git config` 替换为 `git config --global`，为所有仓库设置默认配置。
> - 执行 `pull` 时也可以添加 `--rebase`、`--no-rebase` 或 `--ff-only` 参数覆盖默认行为。

---

## 参考链接

- [Git pull 强制覆盖本地文件](https://blog.csdn.net/tmtongming/article/details/73178997)
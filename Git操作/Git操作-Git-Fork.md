# Git Fork

> Fork 仓库操作指南。

---

## 什么是 Fork？

Fork 是 GitHub 提供的一种仓库复制机制。当你 Fork 一个仓库时，会在你的 GitHub 账户下创建该仓库的完整副本（包括代码、分支和提交历史），你可以在此副本上自由修改而不影响原始仓库。

---

## Fork 操作步骤

### 1. Fork 仓库

在 GitHub 上打开目标仓库页面，点击右上角的 **Fork** 按钮。

![Fork 按钮位置](https://docs.github.com/assets/cb-33721/images/help/repository/fork_button.png)

### 2. 克隆 Fork 后的仓库到本地

```bash
git clone https://github.com/YOUR_USERNAME/REPO.git
cd REPO
```

### 3. 配置上游仓库

```bash
git remote add upstream https://github.com/ORIGINAL_OWNER/REPO.git
```

### 4. 验证远程仓库配置

```bash
git remote -v
```

输出示例：

```
origin    https://github.com/YOUR_USERNAME/REPO.git (fetch)
origin    https://github.com/YOUR_USERNAME/REPO.git (push)
upstream  https://github.com/ORIGINAL_OWNER/REPO.git (fetch)
upstream  https://github.com/ORIGINAL_OWNER/REPO.git (push)
```

---

## Fork 后的工作流程

1. **同步上游更新** → 参考 [Fork 后保持与上游仓库同步](./Git操作-Git如何Fork后保持与上游仓库同步)
2. **创建特性分支** → `git checkout -b feature-name`
3. **提交修改** → `git add . && git commit -m "description"`
4. **推送并创建 PR** → `git push origin feature-name`，然后在 GitHub 上发起 Pull Request

---

> [!TIP]
> - Fork 后建议立即配置上游仓库（`upstream`），方便后续同步。
> - 在发起 Pull Request 前，先同步上游仓库的最新代码，减少合并冲突。
> - Fork 的仓库与原始仓库是独立的，原始仓库的删除不会影响你的 Fork。

---

## 参考链接

- [GitHub Docs - Fork a repo](https://docs.github.com/cn/pull-requests/collaborating-with-pull-requests/working-with-forks/fork-a-repo)
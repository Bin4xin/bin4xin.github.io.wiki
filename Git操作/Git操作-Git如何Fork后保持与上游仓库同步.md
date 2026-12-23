# Fork 后同步上游仓库

> Fork 仓库后，如何将上游（原仓库）的最新更新同步到你的仓库。

---

## 操作步骤

### 1. 查看当前远程仓库地址

```bash
git remote -v
```

输出示例：

```
origin  https://github.com/YOUR_USERNAME/REPO.git (fetch)
origin  https://github.com/YOUR_USERNAME/REPO.git (push)
```

### 2. 配置上游仓库路径

```bash
git remote add upstream https://github.com/ORIGINAL_OWNER/REPO.git
```

### 3. 抓取上游仓库的修改

```bash
git fetch upstream
```

### 4. 合并上游修改到本地

```bash
git merge upstream/main
```

> [!WARNING]
> 只有确认两个分支确实来自独立历史且需要合并时，才使用以下命令：
>
> ```bash
> git merge upstream/main --allow-unrelated-histories
> ```

### 5. 推送到你的远程仓库

此时本地仓库已与上游同步，如需同步你的 GitHub 远程仓库：

```bash
git push
```

---

> [!TIP]
> - 建议定期同步上游仓库，保持你的 Fork 版本为最新。
> - 如果主分支名称为 `master`，请将上述命令中的 `main` 替换为 `master`。
> - 同步前建议先提交或暂存本地修改，避免冲突。

---

## 参考链接

- [GitHub Docs - Syncing a fork](https://docs.github.com/cn/pull-requests/collaborating-with-pull-requests/working-with-forks/syncing-a-fork)
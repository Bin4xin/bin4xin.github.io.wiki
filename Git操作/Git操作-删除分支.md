# 删除 Git 分支

> 删除本地与远程分支的操作步骤与注意事项。

---

## 查看所有分支

```bash
git branch -a
```

输出示例：

```
* main
  remotes/origin/HEAD -> origin/main
  remotes/origin/about
  remotes/origin/gh-pages
  remotes/origin/main
  remotes/origin/master
```

---

## 删除远程分支

假设需要删除 `master` 与 `about` 分支：

> [!NOTE]
> 如果你当前正处于要删除的分支上，请先切换分支：
>
> ```bash
> git checkout main
> ```

```bash
git push origin --delete about
# To https://github.com/Bin4xin/bin4xin.github.io.git
#  - [deleted]         about

git push origin --delete master
#  - [deleted]         master
```

---

## 删除本地分支

```bash
git branch -d branch-name
```

例如：

```bash
git branch -d about
git branch -d master
```

---

## 验证结果

```bash
git branch -a
```

```
* main
  remotes/origin/HEAD -> origin/main
  remotes/origin/gh-pages
  remotes/origin/main
```

---

> [!TIP]
> - `git branch -d` 只能删除已合并的分支，如需强制删除请使用 `git branch -D`。
> - 删除远程分支后，其他人需要执行 `git fetch -p` 同步分支状态。
>
> **常见错误**
>
> `error: unable to push to unqualified destination: remoteBranchName`
>
> 表示其他人已经删除了该分支，使用 `git fetch -p` 同步分支即可。
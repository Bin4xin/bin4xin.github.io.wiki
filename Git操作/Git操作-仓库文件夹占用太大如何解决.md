# 清理 Git 仓库体积

> 排查并清理 .git 历史中的大文件，压缩仓库体积。

---

## 问题现象

查看仓库文件夹占用情况：

```bash
$ du -d 1 -h
 56K	./_includes
604K	./_posts
  48K	./_primaryindex
  56K	./_layouts
  96K	./_drafts
 8.0K	./_plugins
 8.0K	./.github
273M	./.git        # ⚠️ .git 占用过大
 40M	./assets
315M	.
```

---

## Step 0：配置 .gitignore

> [!TIP]
> 提交前请检查项目根目录的 `.gitignore`，并尽量避免提交不必要的大型二进制文件。
>
> 更多内容参见 [Git 全局忽略文件](https://github.com/Bin4xin/bin4xin.github.io/wiki/Git%E6%93%8D%E4%BD%9C-Git%E5%85%A8%E5%B1%80%E7%A6%81%E6%AD%A2%E4%B8%8A%E4%BC%A0)

```gitignore
.DS_Store
Gemfile.lock
*.swp
*~

# Editor directories and files
.bundle
vendor
.idea
.vscode
_site
.sass-cache
.jekyll-cache
.jekyll-metadata
*.suo
*.ntvs*
*.njsproj
*.sln
*.sw*
```

---

## Step 1：查找大文件

```bash
git rev-list --objects --all | grep "$(git verify-pack -v .git/objects/pack/*.idx | sort -k 3 -n | tail -5 | awk '{print$1}')"
```

> [!TIP]
> 可以适当加大范围 `tail -5` → `tail -500`，方便排查哪些文件是历史已上传而当下不再需要的。

---

## Step 2：删除大文件

假设需要删除 `backup/归档.zip`：

```bash
git filter-branch --force --prune-empty --index-filter \
  'git rm -rf --cached --ignore-unmatch backup/归档.zip' \
  --tag-name-filter cat -- --all
```

> [!TIP]
> 如果确认整个文件夹已不再使用，可以直接删除文件夹（如 `backup`）。

---

## Step 3：重复执行

重复 Step 2 的命令，清理所有不需要的历史文件。以下是实际清理记录示例：

```bash
git filter-branch -f --index-filter 'git rm --cached --ignore-unmatch chrome-linux.zip'
git filter-branch --force --prune-empty --index-filter 'git rm -rf --cached --ignore-unmatch static' --tag-name-filter cat -- --all
git filter-branch --force --prune-empty --index-filter 'git rm -rf --cached --ignore-unmatch assets/img/blog/2016/' --tag-name-filter cat -- --all
git filter-branch --force --prune-empty --index-filter 'git rm -rf --cached --ignore-unmatch assets/img/events/' --tag-name-filter cat -- --all
git filter-branch --force --prune-empty --index-filter 'git rm -rf --cached --ignore-unmatch _site/' --tag-name-filter cat -- --all
git filter-branch --force --prune-empty --index-filter 'git rm -rf --cached --ignore-unmatch backup' --tag-name-filter cat -- --all
```

---

## Step 4：强制推送仓库

> [!WARNING]
> `git push --force --all` 会重写远程分支历史。推送前请备份仓库、与协作者确认，并确认操作的是目标仓库。

```bash
git push --force --all
```

---

## Step 5：清理本地仓库

> [!WARNING]
> 删除 `refs/original` 会移除 `filter-branch` 的恢复引用。请确认历史清理结果正确且备份可用后再执行。

```bash
rm -rf .git/refs/original/
git reflog expire --expire=now --all
git gc --prune=now
```

---

## 效果对比

操作后从 **315M** 减少到 **87M**：

```bash
$ du -d 1 -h
 56K	./_includes
604K	./_posts
  48K	./_primaryindex
  56K	./_layouts
  96K	./_drafts
 8.0K	./_plugins
 8.0K	./.github
  46M	./.git        # ✅ 从 273M → 46M
  40M	./assets
  87M	.             # ✅ 从 315M → 87M
```

---

## 参考链接

- [解决 github 项目体积过大的问题](https://juejin.cn/post/6844903848864137229)
# ⬆️ Git Push

> Git 提交与推送操作指南。

---

## 命令行操作

### 基本流程（Linux / macOS / Windows Git Bash）

**1. 暂存文件**

```bash
git add .
```

**2. 提交更改**

```bash
git commit -m "[`date +%Y/%m/%d/%T`]<操作:移除/修复/更新>::修改说明>: commit by `git config --global --list|grep user.name|awk -F"=" '{print $2}'`"
```

| 字段 | 说明 |
|------|------|
| `` [`date +%Y/%m/%d/%T`] `` | Linux 时间戳 |
| `<移除::.DS_Store>` | 操作类型 + 修改内容，格式为 `<操作:移除/修复/更新/新增>::本次修改的文件>` |
| `commit by ...` | 取出操作人信息 |

**3. 推送到远程**

```bash
git push
```

---

## 一次完整的 Push

```bash
# 从远程仓库抓取修改
git fetch
# 合并远程修改到本地
git merge
# 暂存所有文件
git add .
# 提交
git commit -m "[`date +%Y/%m/%d/%T`]<更新::说明>: commit by `git config --global --list|grep user.name|awk -F"=" '{print $2}'`"
# 推送
git push
```

---

## Git on IDEA

- Git 在 IDEA 中似乎不能直接使用命令模板提交、推送
- 可以添加提交模板加上时间戳
  - [参考链接](https://blog.csdn.net/Q748893892/article/details/102460868)

> 💡 **Tips:** 全新的仓库若希望修改默认的 master 分支，可以使用 `git branch -M main` 修改分支名称。

---

## Git 初始化

```bash
echo "# project-name" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin git@github.com:username/repo.git
git push
```

---

## 🔗 参考

- [Git 官方文档 - git-push](https://git-scm.com/docs/git-push)
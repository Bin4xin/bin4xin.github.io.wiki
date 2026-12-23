# Git 贡献指南

> 向开源项目贡献代码的完整流程。

---

## 贡献流程概览

```
Fork 仓库 → Clone 到本地 → 创建特性分支 → 修改代码 → Push 到自己的仓库 → 发起 Pull Request
```

---

## 详细步骤

### Step 1：Fork 目标仓库

在 GitHub 上打开目标仓库页面，点击右上角的 **Fork** 按钮。

> 更多参考：[Git Fork](./Git操作-Git-Fork)

### Step 2：Clone 到本地

```bash
git clone https://github.com/YOUR_USERNAME/REPO.git
cd REPO
```

### Step 3：配置上游仓库

```bash
git remote add upstream https://github.com/ORIGINAL_OWNER/REPO.git
```

### Step 4：创建特性分支

```bash
git checkout -b feature/your-feature-name
```

> [!TIP]
> 分支命名建议：`feature/功能描述`、`fix/问题描述`、`docs/文档更新`。

### Step 5：修改代码并提交

```bash
# 暂存修改
git add .

# 提交
git commit -m "[2022/01/09/16:13:13]<添加::feature-description>commit by YOUR_NAME"
```

> 提交信息格式：`[时间]<操作::相关文件>commit by 操作人.`

### Step 6：推送到你的仓库

```bash
git push origin feature/your-feature-name
```

### Step 7：发起 Pull Request

1. 在 GitHub 上打开你的 Fork 仓库页面
2. 点击 **Compare & pull request** 按钮
3. 填写 PR 标题和描述，说明你做了什么修改
4. 点击 **Create pull request**

---

## PR 描述模板

```markdown
### 修改内容

- 简要描述你的修改

### 修改原因

- 说明为什么需要这个修改

### 测试说明

- 描述你如何测试了这些修改

### 相关 Issue

- 关闭 #issue-number
```

---

## 同步上游最新代码

在发起 PR 之前，建议先同步上游仓库的最新代码：

```bash
# 切换到 main 分支
git checkout main

# 拉取上游最新代码
git fetch upstream

# 合并到本地
git merge upstream/main

# 推送到你的远程仓库
git push origin main

# 切换回特性分支并 rebase
git checkout feature/your-feature-name
git rebase main
```

---

> [!TIP]
> - 一个 PR 只做一件事，保持修改范围小且聚焦。
> - PR 描述要清晰明了，方便维护者理解你的意图。
> - 遵循目标项目的代码风格和贡献规范（通常在 `CONTRIBUTING.md` 中说明）。
> - 保持耐心，维护者可能需要时间来 review 你的 PR。
> - 如遇合并冲突，先同步上游代码再解决冲突。

---

## 参考链接

- [GitHub Docs - Creating a pull request](https://docs.github.com/cn/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request)
- [GitHub Docs - About pull requests](https://docs.github.com/cn/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests)
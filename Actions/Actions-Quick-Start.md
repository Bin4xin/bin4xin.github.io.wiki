# GitHub Actions Quick Start

> 快速上手 GitHub Actions，创建并运行您的第一个自动化工作流。

---

## Introduction

您可以理解 Actions 是针对这个仓库的自动化运行流程。

以下示例向您展示了如何自动触发作业、它们运行的位置以及它们如何与存储库中的代码进行交互。

---

## Creating Your First Workflow

### Step 1：创建工作流目录

创建 `.github/workflows` 目录。

### Step 2：创建配置文件

在 `.github/workflows` 目录下，创建一个名为 `github-actions-demo.yml` 的文件。更多参阅 "[Creating new files](https://docs.github.com/cn/github/managing-files-in-a-repository/creating-new-files)"。

### Step 3：编写工作流内容

将以下 YAML 内容复制到 `github-actions-demo.yml` 文件中：

```yaml
name: GitHub Actions Demo
run-name: ${{ github.actor }} is testing out GitHub Actions 🚀
on: [push]
jobs:
  Explore-GitHub-Actions:
    runs-on: ubuntu-latest
    steps:
      - run: echo "🎉 The job was automatically triggered by a ${{ github.event_name }} event."
      - run: echo "🐧 This job is now running on a ${{ runner.os }} server hosted by GitHub!"
      - run: echo "🔎 The name of your branch is ${{ github.ref }} and your repository is ${{ github.repository }}."
      - name: Check out repository code
        uses: actions/checkout@v4
      - run: echo "💡 The ${{ github.repository }} repository has been cloned to the runner."
      - run: echo "🖥️ The workflow is now ready to test your code on the runner."
      - name: List files in the repository
        run: |
          ls ${{ github.workspace }}
      - run: echo "🍏 This job's status is ${{ job.status }}."
```

### Step 4：提交工作流

滚动到页面底部并选择 **为此提交创建新分支并启动拉取请求**。然后，要创建拉取请求，请单击 **Propose new file**。

![Commit workflow file](https://docs.github.com/assets/cb-67235/images/help/repository/actions-quickstart-commit-new-file.png)

工作流文件提交到存储库后，文件中定义的 `on: [push]` 会在仓库有推送事件时触发并运行您的工作流。

---

## Viewing Your Workflow Results

### 1. 查看工作流程

在左侧边栏中，单击您要查看的工作流程。

![工作流程列表](https://docs.github.com/assets/cb-13492/images/help/repository/actions-tab.png)

### 2. 查看运行实例

从工作流运行列表中，单击您要查看的运行的名称。

![工作流运行名称](https://docs.github.com/assets/cb-55861/images/help/repository/actions-quickstart-workflow-sidebar.png)

### 3. 查看作业详情

在 **Jobs** 下，单击 **Explore-GitHub-Actions** 作业。

![找到工作](https://docs.github.com/assets/cb-57054/images/help/repository/actions-quickstart-run-name.png)

### 4. 查看日志

日志显示每个步骤的处理方式。展开任何步骤以查看其详细信息。

![示例工作流结果](https://docs.github.com/assets/cb-57054/images/help/repository/actions-quickstart-run-name.png)

### 5. 查看文件列表

例如，您可以查看存储库中的文件列表：

![示例操作详细信息](https://docs.github.com/assets/cb-46973/images/help/repository/actions-quickstart-job.png)

### 6. 展开步骤详情

日志显示每个步骤的处理方式。展开任何步骤以查看其详细信息。

![日志显示](https://docs.github.com/assets/cb-102539/images/help/repository/actions-quickstart-logs.png)

---

> [!TIP]
> - 工作流文件必须放在 `.github/workflows` 目录下才能被 GitHub 识别。
> - `on` 字段定义了触发工作流的事件类型。
> - `jobs` 下可以定义多个作业，每个作业可以运行在不同的操作系统上。
> - `steps` 中的每个步骤按顺序执行。

---

## 参考链接

- [Quickstart for GitHub Actions](https://docs.github.com/cn/actions/quickstart)
- [Workflow syntax for GitHub Actions](https://docs.github.com/cn/actions/using-workflows/workflow-syntax-for-github-actions)
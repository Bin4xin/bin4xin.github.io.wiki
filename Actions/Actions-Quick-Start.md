## Introduction

您可以理解Actions是针对这个仓库的自动化运行流程；

以下示例向您展示了如何自动触发作业、它们运行的位置以及它们如何与存储库中的代码进行交互。

## Creating your first workflow

1.创建`.github/workflows`目录
2. 在 `.github/workflows` 目录下，创建一个名为 `github-actions-demo.yml` 的文件，更多参阅"[Creating new files](https://docs.github.com/cn/github/managing-files-in-a-repository/creating-new-files)"
3. 将以下 YAML 内容复制到 `github-actions-demo.yml` 文件中：
   

```yaml
name: GitHub Actions Demo
{%- ifversion actions-run-name %}
run-name: {% raw %}${{ github.actor }}{% endraw %} is testing out GitHub Actions 🚀
{%- endif %}
on: [push]
jobs:
  Explore-GitHub-Actions:
    runs-on: ubuntu-latest
    steps:
      - run: echo "🎉 The job was automatically triggered by a {% raw %}${{ github.event_name }}{% endraw %} event."
      - run: echo "🐧 This job is now running on a {% raw %}${{ runner.os }}{% endraw %} server hosted by GitHub!"
      - run: echo "🔎 The name of your branch is {% raw %}${{ github.ref }}{% endraw %} and your repository is {% raw %}${{ github.repository }}{% endraw %}."
      - name: Check out repository code
        uses: {% data reusables.actions.action-checkout %}
      - run: echo "💡 The {% raw %}${{ github.repository }}{% endraw %} repository has been cloned to the runner."
      - run: echo "🖥️ The workflow is now ready to test your code on the runner."
      - name: List files in the repository
        run: |
          ls {% raw %}${{ github.workspace }}{% endraw %}
      - run: echo "🍏 This job's status is {% raw %}${{ job.status }}{% endraw %}."
```
4. 滚动到页面底部并选择**为此提交创建新分支并启动拉取请求**。 然后，要创建拉取请求，请单击 **Propose new file**。

![Commit workflow file](https://docs.github.com/assets/cb-67235/images/help/repository/actions-quickstart-commit-new-file.png)

工作流文件提交到存储库后，文件中定义的内容是的`on: [push]`所以会只要仓库有推送时间就会触发 `push` 事件并运行您的工作流。

## Viewing your workflow results

1. 在左侧边栏中，单击您要查看的工作流程。

![左侧边栏中的工作流程列表](https://docs.github.com/assets/cb-13492/images/help/repository/actions-tab.png)

2. 从工作流运行列表中，单击您要查看的运行的名称。

![工作流运行的名称](https://docs.github.com/assets/cb-55861/images/help/repository/actions-quickstart-workflow-sidebar.png)

3. 在 **Jobs** 下，单击 **Explore-GitHub-Actions** 作业。

![找到工作](https://docs.github.com/assets/cb-57054/images/help/repository/actions-quickstart-run-name.png)

4. 日志显示每个步骤的处理方式。 展开任何步骤以查看其详细信息。

![示例工作流结果](https://docs.github.com/assets/cb-57054/images/help/repository/actions-quickstart-run-name.png)

5. 例如，您可以查看存储库中的文件列表：

![示例操作详细信息](https://docs.github.com/assets/cb-46973/images/help/repository/actions-quickstart-job.png)

6. 日志显示每个步骤的处理方式。 展开任何步骤以查看其详细信息。

![日志显示](https://docs.github.com/assets/cb-102539/images/help/repository/actions-quickstart-logs.png)


## REF

- [Quickstart for GitHub Actions](https://docs.github.com/cn/actions/quickstart)
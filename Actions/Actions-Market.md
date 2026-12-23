# GitHub Actions 市场

> 探索 GitHub Marketplace 中的 Actions，复用社区与官方发布的工作流组件。

---

## 什么是 GitHub Marketplace？

[GitHub Marketplace](https://github.com/marketplace?type=actions) 是一个集中的平台，提供数千个社区和官方发布的 Actions，您可以直接在工作流中引用，无需从零编写。

---

## 如何使用 Marketplace 中的 Actions

### 1. 搜索 Action

前往 [GitHub Marketplace - Actions](https://github.com/marketplace?type=actions)，按关键词搜索所需功能。

### 2. 查看 Action 详情

在 Action 页面中，您可以查看：
- 使用说明与参数文档
- 版本历史与更新日志
- 社区评分与使用统计

### 3. 在工作流中引用

在 `.yml` 工作流文件中使用 `uses` 字段引用：

```yaml
- name: Checkout code
  uses: actions/checkout@v4
```

---

## 常用官方 Actions

| Action | 说明 |
|--------|------|
| [`actions/checkout`](https://github.com/actions/checkout) | 检出仓库代码到 Runner |
| [`actions/cache`](https://github.com/actions/cache) | 缓存依赖与构建产物 |
| [`actions/setup-node`](https://github.com/actions/setup-node) | 配置 Node.js 环境 |
| [`actions/setup-python`](https://github.com/actions/setup-python) | 配置 Python 环境 |
| [`actions/setup-java`](https://github.com/actions/setup-java) | 配置 Java 环境 |
| [`actions/setup-go`](https://github.com/actions/setup-go) | 配置 Go 环境 |
| [`actions/upload-artifact`](https://github.com/actions/upload-artifact) | 上传构建产物 |
| [`actions/download-artifact`](https://github.com/actions/download-artifact) | 下载构建产物 |

---

## 使用示例

### 部署到 GitHub Pages

```yaml
- name: Deploy to GitHub Pages
  uses: peaceiris/actions-gh-pages@v3
  with:
    github_token: ${{ secrets.GITHUB_TOKEN }}
    publish_dir: ./public
```

### 发送 Slack 通知

```yaml
- name: Slack Notification
  uses: 8398a7/action-slack@v3
  with:
    status: ${{ job.status }}
    fields: repo,message,commit,author
  env:
    SLACK_WEBHOOK_URL: ${{ secrets.SLACK_WEBHOOK_URL }}
  if: always()
```

---

> [!TIP]
> - 优先选择 **官方发布** 或 **星标数高** 的 Actions，确保安全性和稳定性。
> - 使用 `@v4` 等版本标签锁定主版本号，避免自动更新导致兼容性问题。
> - 定期检查 Action 的更新日志，及时升级到最新版本。
> - 注意 Actions 的权限设置，避免授予不必要的 `permissions`。

---

## 参考链接

- [GitHub Marketplace - Actions](https://github.com/marketplace?type=actions)
- [GitHub Docs - Using actions](https://docs.github.com/cn/actions/using-workflows/workflow-syntax-for-github-actions#jobsjob_idstepsuses)
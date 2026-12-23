# 隐藏 GitHub 邮箱地址

> GitHub 邮箱隐私保护设置与本地 Git 配置。

---

## Step 1：确保您的 Email 处于保护状态

> [!IMPORTANT]
> 如果您勾选了 `Keep my email addresses private`，请完成以下本地配置，否则推送会被拒绝：
>
> `! [remote rejected] master -> master (push declined due to email privacy restrictions)`

1. 确保您的 GitHub 账户处于登录状态
2. 前往 [Emails Settings](https://github.com/settings/emails)
3. 找到 `Keep my email addresses private` 复选框，确保处于 **勾选状态**

![Email Privacy](https://docs.github.com/assets/cb-31265/images/help/settings/email_privacy.png)

---

## Step 2：重新配置您的本地 Email 信息

勾选复选框后，页面会有 Tips 提示您的代理邮件地址，一般格式为：

```
ID+USERNAME@users.noreply.github.com
```

在终端中配置 Email：

```bash
git config --global user.email "ID+USERNAME@users.noreply.github.com"
```

---

## Step 3：验证配置

```bash
git config --global --list
```

确认输出中的 `user.email` 已更新为代理邮件地址。

---

## Step 4：正常使用

配置完成后，您就可以正常进行 `git push` 等操作了。

---

## 参考链接

- [Meaning of the GitHub message: push declined due to email privacy restrictions](https://stackoverflow.com/questions/43378060/meaning-of-the-github-message-push-declined-due-to-email-privacy-restrictions)
- [Setting your commit email address](https://docs.github.com/cn/account-and-profile/setting-up-and-managing-your-personal-account-on-github/managing-email-preferences/setting-your-commit-email-address#about-commit-email-addresses)
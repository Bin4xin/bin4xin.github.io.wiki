### 首先需要确保您的Email处于保护状态

> 请注意：如果您勾选了`Keep my email addresses private`，那么请一定要进行下面的本地配置否则会报错：
>
> `! [remote rejected] master -> master (push declined due to email privacy restrictions)`


- 首先确保您的GitHub账户处于登录状态，然后点击此处[emails settings](https://github.com/settings/emails)
- 其次找到`Keep my email addresses private`复选框栏目，确保改复选框处于勾选状态（如下图）

![](https://docs.github.com/assets/cb-31265/images/help/settings/email_privacy.png)

### 重新配置您的本地Email信息

- 然后您勾选复选框后，有Tips会提示您的代理邮件地址，一般以这样的形式：
  - `ID+USERNAME@users.noreply.github.com`

在您的Terminal终端中配置Email：[^1]

```terminal
git config --global user.email "ID+USERNAME@users.noreply.github.com"
```

您可以通过以下命令查看是否配置成功[^2]

```terminal
git config --global --list
```

- 最后您就可以进行`git push`等操作了。

### REF

[^1]: [Meaning of the GitHub message: push declined due to email privacy restrictions](https://stackoverflow.com/questions/43378060/meaning-of-the-github-message-push-declined-due-to-email-privacy-restrictions)
[^2]: [Setting your commit email address](https://docs.github.com/cn/account-and-profile/setting-up-and-managing-your-personal-account-on-github/managing-email-preferences/setting-your-commit-email-address#about-commit-email-addresses)
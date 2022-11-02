
### Git本地放弃修改的代码

Git本地放弃修改的代码，强制覆盖本地代码；在使用Git的过程中，有些时候我们只想要git服务器中的最新版本的项目，对于本地的项目中修改不做任何理会，就需要用到Git pull的强制覆盖，具体代码如下：

```bash
$ git fetch --all
```
```bash
$ git reset --hard origin/master
```
```bash
$ git pull
```

`Git pull`的强制覆盖本地文件在自动化部署项目中很有作用，比如用SaltStack部署web项目，强制覆盖可以保持与服务器内容一致。

```
您可以将 "git config" 替换为 "git config --global" 以便为所有仓库设置
缺省的配置项。您也可以在每次执行 pull 命令时添加 --rebase、--no-rebase，
或者 --ff-only 参数覆盖缺省设置。

已经是最新的。
```

- [参考](https://blog.csdn.net/tmtongming/article/details/73178997)
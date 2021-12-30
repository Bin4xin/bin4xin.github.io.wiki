Git全局禁止一些文件上传到仓库

- 如`.DS_Store`

1. 将 `.DS_Store` 加入全局的 `.gitignore` 文件，执行命令：
```bash
echo .DS_Store >> ~/.gitignore_global
```

2. 将这个全局的 `.gitignore` 文件加入Git的全局config文件中，执行命令：
```bash
git config --global core.excludesfile ~/.gitignore_global
```

- 或者禁止整个文件夹：

```
_site/
.sass-cache/
.jekyll-cache/
```
- 命令行：

```bash
git add .
git commit -m "[`date +%Y/%m/%d/%T`]<移除::.DS_Store>: commit by `git config --global --list|grep user.name|awk -F"=" '{print $2}'`"
#Linux
#[`date +%Y/%m/%d/%T`]Linux时间戳；
#<移除::.DS_Store> 需要修改的；思路为：<[操作:移除/修复/更新/etc..]::本次上传修改的文件/.DS_Store>
#commit by `git config --global --list|grep user.name|awk -F"=" '{print $2}'` 取出操作人

#Windows
> (windows Git Bash) git commit -m "[`date +%Y/%m/%d/%T`]<测试::GitBash on MSWin>: commit by `git config --global --list|grep user.name|awk -F"=" '{print $2}'`"
#[SCS-1.0-dev bfc8df8] [2021/12/07/13:59:59]<测试::GitBash on MSWin>: commit by sentryCyberSec
git push -u origin main
```

```bash
echo "# ladder" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin git@github.com:Bin4xin/ladder.git
git push -u origin main
```

- Git on IDEA
    - Git在IDEA中似乎不能包裹命令提交、推送；
    - 添加模版加上时间戳；
    - [参考链接](https://blog.csdn.net/Q748893892/article/details/102460868)

> *TIPS:* 
> 
> 全新的仓库若希望修改默认的master分支可以：`git branch -M main`修改分支名称master为main。


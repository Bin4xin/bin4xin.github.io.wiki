### sentinel blog quick start

如果您阅读了：[Jekyll-Quick-Start](./构建-Jekyll-Quick-Start)并成功启动了demo，那么就可以直接在对应的文件夹里生成`Markdown`文档来生成文章了；

### 文件夹对应的访问地址

- [BLOG](https://sentrylab.cn/blog/) 
  - 相关技术博客对应仓库文件位置[`_posts/blog`](https://github.com/Bin4xin/bin4xin.github.io/tree/main/_posts/blog)，下面不赘述，以此类推；
- [TOPS](https://sentrylab.cn/top/) 
  - 相关博客置顶
- [DAILY](https://sentrylab.cn/daily/) 
  - 相关日常闲谈文章
- [ABOUT](https://sentrylab.cn/about/) 
  - 个人研究文章
  
### Markdown语法

您可以自行搜索相关语法；

我这里推荐部分常用Markdown的外链文章供参考：

- [写作利器——Markdown语法指南基础篇](https://jelly.jd.com/article/6163a42e2685d0019947afa4)
- [文档](https://daringfireball.net/projects/markdown/syntax)
- [官方文档](https://markdown.com.cn/basic-syntax/)

### liquid语法

并补充一些jekyll常用的liquid解析代码：

- `{% raw %}`

假设您有一些liquid语法想要展示，那么在不适用转移符号的情况下（因为您不转义的情况下就被解析成H5或者其他正常代码了），可以使用以下代码：

```
{% raw %}
{% include some.html %}{% endinclude %}
{% endraw %}
```

- `{% highlight %}`

Jekyll内置了一些代码高亮语法，除了在Markdown中使用\`\`\`这样的语法代码之外，还可以这样使用：

```
{% highlight python %}
_variable = "本阿信"
# 索引数值
# print(_variable[1]+_variable[2])
# print(_variable[::-1])
{% endhighlight %}
```

以上。
# ⚡ sentrylab-blog Quick Start

> 哨兵博客快速开始，了解文件夹结构、Markdown 语法与 Liquid 模板语法。

---

## 前置条件

如果您阅读了 [Jekyll Quick Start](./构建-Jekyll-Quick-Start) 并成功启动了 demo，那么就可以直接在对应的文件夹里生成 Markdown 文档来生成文章了。

---

## 文件夹对应的访问地址

| 栏目 | 访问地址 | 仓库文件位置 | 说明 |
|------|----------|-------------|------|
| [BLOG](https://bin4xin.github.io/blog/) | `/blog` | [`_posts/blog`](https://github.com/Bin4xin/bin4xin.github.io/tree/main/_posts/blog) | 技术博客文章 |
| [TOPS](https://bin4xin.github.io/top/) | `/top` | `_posts/top` | 博客置顶文章 |
| [DAILY](https://bin4xin.github.io/daily/) | `/daily` | `_posts/daily` | 日常闲谈文章 |
| [ABOUT](https://bin4xin.github.io/about/) | `/about` | `_posts/about` | 个人研究文章 |

---

## Markdown 语法

推荐参考以下资源：

- [写作利器——Markdown 语法指南基础篇](https://jelly.jd.com/article/6163a42e2685d0019947afa4)
- [Markdown 官方文档](https://daringfireball.net/projects/markdown/syntax)
- [Markdown 中文官方文档](https://markdown.com.cn/basic-syntax/)

---

## Liquid 语法

Jekyll 使用 Liquid 模板引擎，以下是一些常用的语法。

### `{% raw %}` 转义

如果您有一些 Liquid 语法想要展示，可以使用 `{% raw %}` 标签包裹，防止被解析：

```
{% raw %}
{% include some.html %}{% endinclude %}
{% endraw %}
```

### `{% highlight %}` 代码高亮

Jekyll 内置了一些代码高亮语法，除了在 Markdown 中使用 \`\`\` 之外，还可以使用：

```
{% highlight python %}
_variable = "本阿信"
# 索引数值
# print(_variable[1]+_variable[2])
# print(_variable[::-1])
{% endhighlight %}
```

---

## 🔗 参考

- [Jekyll Quick Start](./构建-Jekyll-Quick-Start)
- [如何利用本仓库生成文章](./构建-如何利用本仓库生成文章)
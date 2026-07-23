# 🚀 Jekyll Quick Start

> 本地搭建 Jekyll 环境，运行 demo 并预览博客页面。

---

## 环境要求

直接编译，ECMAScript 6，因此必须安装 **Ruby >= 2.0** 和 **Node.js**。

---

## 安装步骤

### 1. 安装 Node.js

```bash
yum install nodejs
```

### 2. 安装 Ruby 2.2.4 和 RubyGems

**Step 1：安装依赖包**

```bash
yum install gcc-c++ patch readline readline-devel zlib zlib-devel
yum install libyaml-devel libffi-devel openssl-devel make
yum install bzip2 autoconf automake libtool bison iconv-devel sqlite-devel
```

**Step 2：编译 Ruby 2.2.4 源码**

```bash
wget -c https://cache.ruby-lang.org/pub/ruby/2.2/ruby-2.2.4.tar.gz
```

**Step 3：安装 RubyGems**

```bash
wget -c https://rubygems.org/rubygems/rubygems-2.4.8.tgz
ruby setup.rb
```

### 3. 安装 Bundle 和 Build

```bash
gem install bundle
gem install build
```

### 4. Fork 并构建项目

```bash
bundle install
jekyll build
```

---

## 运行 Demo

在博客文件夹根目录下执行：

```bash
jekyll serve -P 80
# 或
bundle exec jekyll server -P 80
```

> 💡 在 macOS BigSur v11.2 下测试无任何问题。

---

## 💡 Tips

> Jekyll 在本地安装的目的一般是用来方便预览网页，但其真正方便的地方是可以结合 GitHub Pages 来快速搭建一个自己的博客页，省去了自己购买服务器和维护服务器的精力。
>
> Jekyll 有很多模板可供选择，一般会将要发表的文章以 `.md` 的格式存放在 `_posts` 目录下，对应网站则会自动生成一篇文章，并会套用模板中的 CSS 样式，以达到美化界面的效果。

---

## 🔗 参考

- [Jekyll for Linux - 服务器部署历程](https://bin4xin.github.io/blog/2019/jekyll/in/linux/)
- [QUICK START](https://bin4xin.github.io/usage/)
- [Markdown 语法介绍与批注](https://bin4xin.github.io/top/2021/sentry-lab-markdown-usage/)
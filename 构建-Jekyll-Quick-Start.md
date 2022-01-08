### Jekyll Demo

直接编译，ECMAScript6，因此必须安装 ruby >= 2.0 和 nodejs.

- 1.安装 nodejs `yum install nodejs`
- 2.安装 ruby 2.2.4 and rubygems
    - Step 1: Install Required Packages
    - Step 2: Compile ruby 2.2.4 source code
    - Step 3: Install rubygems

```bash
yum install gcc-c++ patch readline readline-devel zlib zlib-devel
yum install libyaml-devel libffi-devel openssl-devel make
yum install bzip2 autoconf automake libtool bison iconv-devel sqlite-devel

wget -c https://cache.ruby-lang.org/pub/ruby/2.2/ruby-2.2.4.tar.gz

wget -c https://rubygems.org/rubygems/rubygems-2.4.8.tgz
ruby setup.rb
```

3. 安装 bundle 和 build

```bash
gem install bundle
gem install build
```

4. Fork mirrors source code

```bash
bundle install
jekyll build
```

在MacOS BigSur v11.2下测试无任何问题，之后在博客文件夹根目录下`jekyll serve -P 80` 或`bundle exec jekyll server -P 80`即可运行demo，可参考：

- [~~markdown语法介绍与批注~~](https://about.sentrylab.cn/news/sentry-lab-markdown-usage/)
- [Jekyll for linux.服务器部署历程](https://www.sentrylab.cn/blog/2019/jekyll/in/linux/)
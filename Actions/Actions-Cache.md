# GitHub Actions 缓存

> 了解 GitHub Actions 的缓存机制与最佳实践，加速工作流运行。

---

## 什么是 Actions 缓存？

GitHub Actions 缓存允许您在工作流运行之间存储和恢复依赖项及构建产物，从而减少重复下载和构建的时间。

常见的缓存场景包括：
- 包管理器依赖（`node_modules`、`pip` 缓存、`Maven` 仓库等）
- 构建产物（编译输出、打包文件等）
- 工具链缓存（Ruby gems、Go modules 等）

---

## 使用 `actions/cache`

GitHub 官方提供了 [`actions/cache`](https://github.com/actions/cache) Action 来管理缓存。

### 基本用法

```yaml
- name: Cache node modules
  uses: actions/cache@v4
  with:
    path: ~/.npm
    key: ${{ runner.os }}-node-${{ hashFiles('**/package-lock.json') }}
    restore-keys: |
      ${{ runner.os }}-node-
```

### 参数说明

| 参数 | 说明 |
|------|------|
| `path` | 需要缓存的目录路径 |
| `key` | 缓存的唯一标识，通常使用文件哈希值 |
| `restore-keys` | 缓存未命中时的回退匹配规则 |

---

## 缓存策略

### 1. 基于依赖文件哈希

```yaml
key: ${{ runner.os }}-npm-${{ hashFiles('**/package-lock.json') }}
```

当 `package-lock.json` 变化时，缓存自动失效并创建新缓存。

### 2. 按操作系统区分

```yaml
key: ${{ runner.os }}-cache-${{ hashFiles('**/requirements.txt') }}
```

不同操作系统使用不同的缓存。

### 3. 回退匹配

```yaml
restore-keys: |
  ${{ runner.os }}-npm-
```

精确匹配失败时，按前缀匹配恢复最近的缓存。

---

## 完整示例

### Node.js 项目

```yaml
name: Node.js CI
on: [push]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Cache npm
        uses: actions/cache@v4
        with:
          path: ~/.npm
          key: ${{ runner.os }}-node-${{ hashFiles('**/package-lock.json') }}
          restore-keys: |
            ${{ runner.os }}-node-

      - run: npm ci
      - run: npm test
```

### Python 项目

```yaml
name: Python CI
on: [push]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Cache pip
        uses: actions/cache@v4
        with:
          path: ~/.cache/pip
          key: ${{ runner.os }}-pip-${{ hashFiles('**/requirements.txt') }}
          restore-keys: |
            ${{ runner.os }}-pip-

      - run: pip install -r requirements.txt
```

---

## 内置缓存支持

部分官方 Action 已内置缓存功能，无需额外配置：

| Action | 启用缓存参数 |
|--------|-------------|
| `actions/setup-node` | `cache: 'npm'` |
| `actions/setup-python` | `cache: 'pip'` |
| `actions/setup-java` | `cache: 'maven'` / `cache: 'gradle'` |
| `actions/setup-go` | `cache: true` |

示例：

```yaml
- uses: actions/setup-node@v4
  with:
    node-version: '20'
    cache: 'npm'
```

---

> [!TIP]
> - 缓存有效期为 **7 天**，超过后自动清除。
> - 缓存按分支隔离，不同分支的缓存互不影响（`default` 分支的缓存对所有分支可见）。
> - `key` 越精确越好，避免使用过于宽泛的匹配规则。
> - 合理使用 `restore-keys` 回退机制，提高缓存命中率。

---

## 参考链接

- [actions/cache 官方仓库](https://github.com/actions/cache)
- [GitHub Docs - Caching dependencies](https://docs.github.com/cn/actions/use-caching-and-dependency-management/caching-dependencies-to-speed-up-workflows)
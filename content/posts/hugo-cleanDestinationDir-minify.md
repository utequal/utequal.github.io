---
title: "hugo --cleanDestinationDir --minify 详解"
description: "逐项拆解 hugo 构建命令里 --cleanDestinationDir 与 --minify 两个参数：清理规则、配置等价写法、实测结果与常见踩坑点。"
date: 2026-12-14
draft: false
slug: "hugo-clean-destination-dir-minify"
tags: ["Hugo", "构建", "性能优化", "部署"]
categories: ["技术笔记"]
---

## 一句话结论

`hugo --cleanDestinationDir --minify` = **先按源文件把 public 目录里的“孤儿文件”删掉，再把渲染出的 HTML/XML/JSON/CSS/JS/SVG 压缩成最小体积**，是发版构建（production build）的常用组合。

两个参数互不依赖，可以单用：

| 参数 | 作用对象 | 解决的问题 | 是否改变页面内容 |
| --- | --- | --- | --- |
| `--cleanDestinationDir` | 输出目录（默认 `public/`） | 旧页面、已删静态资源残留 | 不改变，只删除多余文件 |
| `--minify` | 输出文件内容 | 体积过大、传输量高 | 不改变语义，只改格式 |

下文所有行为均以 **Hugo v0.172.0** 在本地实测为准，并对照官方文档。

---

## 一、前置背景：Hugo 默认并不清空 public

这是理解 `--cleanDestinationDir` 的前提。Hugo 每次构建只做“覆盖写”，**不做“删除”**：

- 同一路径的文件会被新内容覆盖；
- 但源文件已删除、permalink 改过、文章被设为 `draft`、`expiryDate` 过期、`publishDate` 改到未来 —— 这些情况原来生成的文件**仍留在 `public/`**；
- 官方解释这是有意为之：避免误删你手工放进 `public/` 的东西（如 `CNAME`、`_redirects`）。

后果很直接：本地 `public/` 会越积越多，上传到服务器后旧链接依然能访问，出现“删了文章但线上还在”的现象。`--cleanDestinationDir` 就是官方给的自动化解法。

---

## 二、`--cleanDestinationDir`

### 1. 它到底删什么

构建时遍历输出目录，**逐个文件与本次构建的产物（含 `static/` 里的静态资源）比对**，凡是比对不上的一律删除，包括你自己手工塞进 `public/` 的文件；删空的目录也一并清掉。

实测（删掉 `content/two.md`，手工新建 `public/extra.txt` 与 `public/sub/keep.html` 后构建）：

| 文件 | 来源 | `--cleanDestinationDir` 后 |
| --- | --- | --- |
| `two/index.html` | 已删除文章的旧产物 | 被删除 |
| `extra.txt` | 手工放入 public | 被删除 |
| `sub/keep.html` | 手工放入 public 子目录 | 被删除 |
| `CNAME` | 来自 `static/CNAME` | 保留 |
| `one/index.html` | 本次正常渲染 | 保留 |

**关键推论：凡是想长期留在 `public/` 里、但不在 `static/` 中的文件（`CNAME`、`_redirects`、`robots.txt`、`ads.txt`、各种站点验证文件），都不能靠“事后手工拷贝”维持，要么放进 `static/`，要么显式写进保留规则。**

### 2. 保留规则：`keepDirs` / `keepFiles`

v0.167.0 起，该能力从根级布尔开关升级为对象配置，并新增了保留白名单，**默认保护**：

- `keepDirs`：`{**/,}.*` —— 目录名以点开头的目录（含 `.git`、`.well-known` 等），其下内容整体保留；
- `keepFiles`：`{**/,}.{git,gitignore,gitattributes}` —— 各级 `.git`、`.gitignore`、`.gitattributes` 文件。

需要额外保留时这样写（注意：**你设置的值会替换默认值，不会叠加**，所以要连同默认模式一起写上）：

```toml
[build.cleanDestinationDir]
  enable = true
  keepDirs = ['{**/,}.*']
  keepFiles = ['{**/,}.{git,gitignore,gitattributes}', 'CNAME', '_redirects']
```

```yaml
build:
  cleanDestinationDir:
    enable: true
    keepDirs:
      - '{**/,}.*'
    keepFiles:
      - '{**/,}.{git,gitignore,gitattributes}'
      - CNAME
      - _redirects
```

路径相对 `public/` 计算；多语言多主机项目里相对各语言的子目录。更稳妥的通用做法仍是把这些文件放进 `static/`，让它们成为构建产物的一部分。

### 3. 配置等价物与版本变化

- CLI：`--cleanDestinationDir`（布尔型，可写 `--cleanDestinationDir=false` 临时关闭）；
- 推荐配置：`build.cleanDestinationDir.enable = true`（v0.167.0 起）；
- 旧写法：根级 `cleanDestinationDir = true`，**v0.167.0 起已弃用**，仍能用但会提示迁移；
- CLI 优先级高于配置文件，用于“仅这一次构建”的临时覆盖。

### 4. 边界情况（都与文档一致，已实测）

- `public/` 不存在时不会报错，等同于首次构建，直接创建；
- 目标目录里没有可删文件时什么都不做，可无脑常开；
- 早期文档写着“`static/` 不存在则该设置不生效”，v0.167.0 已修复该缺陷，现在没有 `static/` 也会正常清理；
- 只作用于**磁盘输出目录**；`hugo server` 默认把结果渲染到内存，该参数对它基本没有实际意义。

---

## 三、`--minify`

### 1. 支持范围

底层用 [`tdewolff/minify`](https://github.com/tdewolff/minify)，按扩展名处理：**HTML、XML（含 RSS/sitemap）、JSON、CSS、JS、SVG**。其他格式（图片、字体、PDF、Markdown 原文等）原样输出。

默认压缩动作：删注释、去标签间多余空白、去掉属性值两侧引号、`DOCTYPE` 小写、CSS/JS 去空白与注释、数字精度压缩等。

实测同一页面（`single.html` 模板渲染结果，119 字节 → 113 字节）：

```html
<!-- 压缩前 -->
<!DOCTYPE html><html><head><title></title></head><body><h1></h1><h1 id="one">One</h1>
<p>hello one</p>
</body></html>
```

```html
<!-- 压缩后 -->
<!doctype html><html><head><title></title></head><body><h1></h1><h1 id=one>One</h1><p>hello one</p></body></html>
```

更值得注意的是它**能安全地保留哪些东西**（实测）：

- `<pre>` 内的空格与换行完整保留，`<pre>` 外的连续空格被塌缩；
- 普通 HTML 注释被删除；
- 页面占比越大效果越明显，单页示例只能说明动作，不代表真实压缩率。

### 2. 配置等价物

`--minify` 等价于把 `minify.minifyOutput` 置为 `true`，并**覆盖配置文件中的取值**（配置里写 `false` 也会被这一参数打开）。默认配置：

```yaml
minify:
  disableCSS: false
  disableHTML: false
  disableJS: false
  disableJSON: false
  disableSVG: false
  disableXML: false
  minifyOutput: false        # --minify 会把这里覆盖成 true
  tdewolff:
    css: { inline: false, precision: 0, version: 0 }
    html:
      keepComments: false
      keepSpecialComments: true
      keepDefaultAttrVals: true
      keepDocumentTags: true
      keepEndTags: true
      keepQuotes: false
      keepWhitespace: false
      templateDelims: ['', '']
    js: { keepVarNames: false, precision: 0, version: 2022 }
    json: { keepNumbers: false, precision: 0 }
    svg: { keepComments: false, keepNamespaces: ['', 'x-bind'], precision: 0 }
    xml: { keepWhitespace: false }
```

只想压 HTML、不碰 JS（避免 JS 压缩引发兼容问题）：

```toml
[minify]
  minifyOutput = true
  disableJS = true
```

想让生产构建默认压缩、又不想每次都敲参数，就把上面放进 `config/production/` 下，然后 `hugo -e production`。

### 3. 需要留心的坑

- **前端框架模板语法**：页面里含 `{{ }}` 之类会被误当模板而报错时，用 `tdewolff.html.templateDelims` 指定分隔符；
- **条件注释**：`keepConditionalComments` 已废弃，改由 `keepSpecialComments` 控制，普通条件注释可能被删，需要保留时用 `<!--! ... -->` 形式；
- **JS 压缩**：`js.version` 默认按 2022 语法处理，若站点要照顾老浏览器，可下调版本或直接 `disableJS`；
- **调试成本**：压缩后源码不可读，定位线上问题建议保留一份未压缩产物（例如 `hugo --destination public-debug` 单独构建）；
- **只压内容不压图片**：`.jpg`/`.webp` 这类需要走 Hugo 的图片处理（`images.Resize` 等）或外部工具，`--minify` 管不到；
- **CSS/JS 的内联与内嵌资源**：`css.inline` 仅供内部使用，改它无效。

---

## 四、两个参数一起用时

1. 渲染阶段按需压缩：输出内容在写盘时就已经是压缩版；
2. 写盘过程中同步做清理：输出目录里比对不上的文件被删除；
3. 构建结束打印统计，可观察效果：

```text
                  │ EN
──────────────────┼────
 Pages            │  8
 Static files     │  1
 Cleaned          │  0
Total in 37 ms
```

两者顺序上互不干扰：清理看的是“文件是否存在”，压缩改的是“文件内容”，所以组合使用不需要考虑先后依赖。

---

## 五、推荐用法

日常发版：

```bash
# 两个参数等价于 hugo build，以下三种写法等价
hugo --cleanDestinationDir --minify
hugo build --cleanDestinationDir --minify
hugo build --cleanDestinationDir --minify --gc   # 顺便清理未使用的缓存文件，CI 上更省空间
```

`hugo server` 本地验证压缩效果（预览时确认没有样式/脚本被压坏）：

```bash
hugo server --minify --disableFastRender
```

CI（GitHub Actions 片段）：

```yaml
- name: Build
  run: hugo build --cleanDestinationDir --minify --gc --logLevel warn
```

## 六、速查

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 删了文章，线上还能打开 | Hugo 不删旧产物 | 构建加 `--cleanDestinationDir` |
| `CNAME` / `_redirects` 构建后消失 | 不在 `static/` 且未列入 `keepFiles` | 放进 `static/`，或配置 `keepFiles` |
| 加了 `keepFiles` 但 `.git` 没了 | 自定义值替换了默认值 | 把默认模式一起写上 |
| 页面样式错乱、脚本报错 | minify 压坏了敏感内容 | `disableJS`/`disableCSS`，或调 `templateDelims` |
| `--minify` 没压缩 JSON 接口文件 | 输出格式不在支持列表（或 `disableJSON`） | 检查扩展名与 `minify` 配置 |

## 参考

- [hugo build 命令与全部参数](https://gohugo.io/commands/hugo_build/)
- [Configure build：cleanDestinationDir / keepDirs / keepFiles](https://gohugo.io/configuration/build/)
- [Configure minify：tdewolff 各子项默认值](https://gohugo.io/configuration/minify/)
- [Deploy with FTP：为何部署前必须清理孤儿文件](https://gohugo.io/host-and-deploy/deploy-with-ftp/)
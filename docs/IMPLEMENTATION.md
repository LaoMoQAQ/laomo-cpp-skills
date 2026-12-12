# 博客实现与部署说明

> 正式站点：<https://blog.laomos.top/>
> 备用地址：<https://laomo-cpp-skills.laomo-qaq-qaq.workers.dev/>（绑定自定义域名后仍可访问）
> 仓库：<https://github.com/LaoMoQAQ/laomo-cpp-skills>
> 本文记录这套博客**是怎么搭起来、怎么构建、怎么上线**的，以及踩过的坑。

---

## 0. 一句话总览

Hugo 生成静态站点 → 推到 GitHub `main` → Cloudflare Workers 自动拉代码、跑 `hugo --minify`、用 `wrangler` 把 `public/` 当静态资源上传。

```
本地 G:\My blog
   │  hugo server（本地预览）
   │  git commit / git push（走 Clash 代理 7890）
   ▼
GitHub  LaoMoQAQ/laomo-cpp-skills  (main 分支)
   │  Cloudflare 监听 main 分支的 push
   ▼
Cloudflare Workers 构建环境
   │  1. git clone + 拉取 submodule（主题）
   │  2. 安装 Hugo（pin 0.168.0）
   │  3. 执行 hugo --minify  → 产出 public/
   │  4. npx wrangler deploy  → 上传 public/ 作为静态资源
   ▼
https://blog.laomos.top/          ← 自定义域名（见 2.8）
```

**技术栈**

| 项目 | 版本 / 说明 |
| --- | --- |
| 静态生成器 | Hugo **0.168.0 extended**（本地） |
| 主题 | [Hugo Theme Stack](https://github.com/CaiJimmy/hugo-theme-stack) **v4.0.3** |
| 主题引入方式 | git submodule，固定在 `3e123a3` |
| 托管 | Cloudflare **Workers**（不是 Pages） |
| 域名 | `blog.laomos.top`（Spaceship 购买，DNS 托管在 Cloudflare） |
| 本地环境 | Windows + PowerShell，Git 走 Clash 代理 `127.0.0.1:7890` |

---

# 第一部分：GitHub 板块

## 1.1 分支策略

只有 `main` 一个长期分支，直接推。Cloudflare 监听 `main` 的 push，推上去就自动构建部署。

```powershell
git add -A
git commit -m "说明"
git push origin main
```

因为网络原因，push 要带代理：

```powershell
git -c http.proxy=http://127.0.0.1:7890 `
    -c https.proxy=http://127.0.0.1:7890 `
    push origin main
```

> 偶尔会报 `TLS connect error: unexpected eof while reading`，是代理抖动，重试两三次即可，不是仓库问题。

## 1.2 目录结构与每个文件的职责

```
G:\My blog\
├─ hugo.toml                    主配置（语言、菜单、高亮、评论）
├─ wrangler.toml                Cloudflare Workers 部署配置
├─ .gitignore                   排除构建产物
├─ .gitattributes               强制脚本 LF、字体 binary
├─ .gitmodules                  主题 submodule 定义
│
├─ content\                     ← 文章，一篇一个文件夹（见 1.9）
│  ├─ about\                    关于我
│  │  └─ index.md
│  └─ cpp\
│     ├─ _index.md              分类首页（标题「C++ 资源库」）
│     ├─ csp-bancs\
│     │  └─ index.md            CSP-J/S 算法板子
│     └─ dfs-order\
│        └─ index.md            DFS 序学习记录
│
├─ archetypes\
│  └─ default.md                ★ hugo new 用的模板
│
├─ assets\scss\
│  ├─ custom.scss               ★ 全部自定义样式（覆盖主题）
│  └─ prebuilt.css              ★ 编译好的样式快照（构建兜底用）
│
├─ layouts\_partials\head\
│  ├─ style.html                ★ 覆盖主题：SCSS 三级降级编译
│  └─ custom-font.html          ★ 覆盖主题：去掉 Google Fonts 外链
│
├─ bin\
│  ├─ build.sh                  ★ Cloudflare 构建脚本（可选但推荐）
│  └─ update-prebuilt.sh        ★ 改完 SCSS 后重新生成 prebuilt.css
│
├─ static\
│  ├─ favicon.ico
│  └─ fonts\                    ★ 自托管 JetBrains Mono
│     ├─ jetbrains-mono-latin-400.woff2
│     └─ jetbrains-mono-latin-700.woff2
│
├─ themes\hugo-theme-stack\     ← submodule，不要手改
│
├─ public\                      ← 构建产物，已 gitignore
└─ resources\_gen\              ← Hugo 资源缓存，已 gitignore
```

带 ★ 的是本项目自己加的，其余是 Hugo 约定或主题自带。

> **重要**：`themes/hugo-theme-stack/` 是 git submodule，**任何对主题的修改都会被 `git submodule update` 冲掉**。
> 要改主题行为，一律用「在 `layouts/` 下放同名覆盖文件」的方式，Hugo 会优先用项目根目录的版本。

## 1.3 主题为什么用 submodule

Hugo 找主题的顺序是 `themes/<theme>/`，Cloudflare 构建时也要能拿到这份主题代码。
用 submodule 的好处是：主题代码不进主仓库，体积小，且版本锁定。

```ini
# .gitmodules
[submodule "themes/hugo-theme-stack"]
	path = themes/hugo-theme-stack
	url = https://github.com/CaiJimmy/hugo-theme-stack.git
```

**代价**：克隆时必须带 `--recurse-submodules`，否则主题目录是空的。

```powershell
# 首次克隆
git clone --recurse-submodules https://github.com/LaoMoQAQ/laomo-cpp-skills.git

# 已经克隆过，补拉主题
git submodule update --init --recursive
```

Cloudflare 那边是会拉 submodule 的，这点已由线上正常运行验证过。

当前锁定版本：

```powershell
$ git submodule status
 3e123a30b79b5d52a3a8e88a9dd678fcfd28e418 themes/hugo-theme-stack (v4.0.3)
```

## 1.4 为什么 `public/` 必须 gitignore

这是踩过的一个真实事故。

**现象**：`content/cpp/learncpp.md` 早就删了（提交 `343d79e`），但线上 `/cpp/learncpp/` 一直能访问，返回 200。

**原因**：`public/` 被提交进了仓库。Cloudflare 构建时先 `git clone`（此时仓库里带着**旧的** `public/`），再跑 `hugo --minify`。Hugo 默认**不会删除**目标目录里多余的文件，于是旧的 `learncpp/index.html` 被原样保留，一起上传上线。

雪上加霜的是，仓库里那份 `public/` 其实是本地 `hugo server` 的开发产物——里面带着 `livereload.js` 和 `localhost:1313` 的链接，根本不是能上线的版本。

**修复**：

```gitignore
public/
resources/_gen/
```

```powershell
git rm -r --cached public resources .hugo_build.lock
```

`resources/_gen/` 一起排除——它还有另一个副作用，见第二部分 2.3。

## 1.5 `.gitattributes`：两个必须写死的规则

```gitattributes
# 构建脚本必须在 Linux 下用 LF 换行
bin/*.sh   text eol=lf

# 字体是二进制，别让 Git 做任何换行转换
*.woff2    binary
*.woff     binary
*.ico      binary
```

**为什么必须加**：本机 `core.autocrlf=true`。Git 默认会把 `.sh` 里的 LF 转成 CRLF 提交。一旦脚本变成 CRLF，在 Linux 构建机上 bash 会报：

```
$'\r': command not found
```

这种错误信息极具误导性，看起来像是脚本语法错误。加了 `eol=lf` 后，仓库里存的永远是 LF。

验证方法：

```powershell
# 直接读 git 索引里的版本，而不是工作区
git show :bin/build.sh > "$env:TEMP\check.sh"
$b = [System.IO.File]::ReadAllBytes("$env:TEMP\check.sh")
```

## 1.6 关键提交一览

| 提交 | 内容 |
| --- | --- |
| `d5a5252` | 修复 Cloudflare 构建失败：覆盖 `style.html`，改用 `css.Sass` |
| `2fdb960` | 三级降级 + `prebuilt.css` 兜底 + `bin/` 脚本 |
| `560dbf6` | 代码块字号叠加、清理残留页、修复语言/日期配置 |
| `d34c6ab` | 复制按钮显示策略（触屏常驻） |
| `7e9d1e8` | 收窄页面宽度、下调字号，避免贴边 |

## 1.7 本地开发流程

```powershell
cd "G:\My blog"

# 预览（带草稿、热更新），访问 http://localhost:1313/
hugo server -D

# 构建生产版本（和 Cloudflare 用同一条命令）
hugo --minify
```

**改样式后的固定动作**：

```powershell
# 1. 改 assets/scss/custom.scss
# 2. 本地看一眼
hugo server -D
# 3. ★ 重新生成兜底快照（否则线上可能用到旧样式，见 2.4）
bash bin/update-prebuilt.sh
# 4. 提交
git add -A; git commit -m "..."; git push origin main
```

## 1.8 新增文章 / 新增分类

**新增文章**——用 `hugo new`，它会自动建好目录并套用 `archetypes/default.md`：

```powershell
hugo new content/cpp/新文章/index.md
```

> 目录名用英文短横线风格（`dfs-order`），它决定 URL（`/cpp/dfs-order/`）。
> 中文标题写在 front matter 的 `title` 里。

生成的文件长这样：

```
content/cpp/新文章/
└─ index.md
```

```yaml
---
title: "标题"
description: "一句话摘要"
date: 2026-12-11
math: true
tags: []
---
```

`math: true` 开启该页的 KaTeX 公式渲染。写好之后：

```powershell
hugo server -D          # 本地看效果
git add -A; git commit -m "新增文章：xxx"; git push origin main
```

**新增分类**：

1. 建目录 `content/新分类/`
2. 建 `_index.md`（注意是下划线开头，这是分类首页，不是文章）：

```yaml
---
title: "新分类名"
layout: "list"
---
```

3. 在 `hugo.toml` 的 `mainSections` 里加上，否则首页不显示该分类的文章：

```toml
[params]
  mainSections = ["cpp", "新分类"]
```

---

## 1.9 文章结构：一篇一个文件夹（页面包）

### 为什么要这样

以前文章是单个 `.md` 文件，图片只能放 `static/` 或写成绝对路径，一篇文章的配图和正文就分散在两处。
现在改成**一篇一个文件夹**：正文、图片、视频都在一起，删文章时整个目录删掉，不会留下孤儿图片。

```
content/cpp/dfs-order/
├─ index.md          正文
├─ tree.png          配图，直接写 ![](tree.png)
└─ demo.mp4          视频，直接写 <video src="demo.mp4">
```

### 唯一的硬规则：文件名必须是 index.md

Hugo 只把名为 `index.md` 的文件认作「叶子包」（leaf bundle），同目录的其他文件才会成为这篇的**页面资源**。

| 写法 | 结果 |
| --- | --- |
| `content/cpp/demo/index.md` | URL `/cpp/demo/`，`demo/` 里的图片可用 ✓ |
| `content/cpp/demo/demo.md` | URL `/cpp/demo/demo/`，图片挂不上 ✗ |

第二种我实测过：图片没被识别，页面地址还多套了一层。所以**不要用文章名当文件名**。

> `_index.md` 是完全不同的东西——它代表「分类首页」，不能放文章内容。

### 怎么引用同目录的文件

不用写任何路径前缀，直接写文件名：

```markdown
![示意图](tree.png)

<video controls src="demo.mp4"></video>
```

图片会被主题的渲染钩子接管（自动带上宽高属性、懒加载、点击放大）：
渲染结果是 `src="/cpp/demo/tree.png"`。

视频用原始 HTML 的 `<video>` 即可。相对路径 `demo.mp4` 会相对于页面地址 `/cpp/demo/` 解析，最终指向 `/cpp/demo/demo.mp4`。
也可以用主题自带的 shortcode：

```markdown
{{< video src="demo.mp4" >}}
```

> 用 `<video>` 原始标签要求 `hugo.toml` 里 `[markup.goldmark.renderer] unsafe = true`（本站已开启）。

### 注意：整个文件夹都会被打包上传

Hugo 会把页面包里的**所有**文件复制到产物，**包括没被引用的**。
所以废弃的图片、写错的草稿视频一定要删掉，否则白占体积、拖慢部署。

### 视频的现实限制

想直接放视频文件，得先看 Cloudflare Workers 的两条硬限制（官方文档）：

| 限制 | 值 |
| --- | --- |
| 单个静态资源文件大小 | **25 MiB** |
| 静态资源是否支持 Range 请求 | **不支持**（返回 `200` 全量，无 `Accept-Ranges`） |

第二条影响最大：**Safari 播放视频需要 Range 请求**，拖动进度条也依赖它。
放在 Workers 上的视频，Safari 可能放不出来，其它浏览器多半也不能拖进度。

因此建议：

| 视频类型 | 放哪 |
| --- | --- |
| 几秒的短演示、GIF 转 MP4（10 MiB 以内） | 放进页面包，够用 |
| 稍长的录屏、讲解视频 | 传到 B 站 / YouTube，用主题的嵌入 shortcode |
| 大文件、需要拖动进度 | 不要放 Workers，用 R2 或外链 |

主题自带的嵌入 shortcode（`themes/hugo-theme-stack/layouts/_shortcodes/`）：

```markdown
{{< bilibili BV1xx411c7mD >}}
{{< youtube 视频ID >}}
{{< tencent 视频ID >}}
```

### 从旧的单文件文章迁移

```powershell
# 以 csp-bancs 为例
New-Item -ItemType Directory content\cpp\csp-bancs
git mv content/cpp/csp-bancs.md content/cpp/csp-bancs/index.md
```

用 `git mv` 而不是手动移动，Git 才能识别成重命名、保住文件历史。

**URL 不会变**：`csp-bancs.md` 和 `csp-bancs/index.md` 都产出 `/cpp/csp-bancs/`。
本站迁移时做过逐文件哈希对比：42 个产物文件内容完全一致，零差异。

---

# 第二部分：Cloudflare 板块

## 2.1 部署模式：Workers，不是 Pages

这个站用的是 **Cloudflare Workers + 静态资源绑定**，不是 Pages。区别很关键：

- 构建命令里用的是 `npx wrangler deploy`，靠根目录的 `wrangler.toml` 决定上传哪个目录
- 静态资源目录由 `wrangler.toml` 的 `[assets] directory` 指定

```toml
# wrangler.toml
name = "laomo-cpp-skills"
compatibility_date = "2024-04-05"

[assets]
directory = "./public"
not_found_handling = "404-page"
```

也就是说：**Hugo 只管往 `public/` 里生成，wrangler 负责把 `public/` 发布出去。**

### `not_found_handling` 必须显式配置

这是踩过的坑：`not_found_handling` 默认值是 `none`，此时请求匹配不到文件，
Workers 会返回一个 **空响应体的 404**，Hugo 生成的 `public/404.html` 根本不会被使用。

表现：Hugo 里改好了 404 模板、本地预览正常，但线上一访问不存在的地址就是一片空白，
而且响应长度是 0 字节。

```toml
not_found_handling = "404-page"
```

设为 `404-page` 后，匹配不到时会把请求重写到最近的 `404.html`，同时保持 404 状态码。
模板见 `layouts/404.html`。

```powershell
# 验证：应返回 404 且响应体非空
try { Invoke-WebRequest "https://blog.laomos.top/随便乱写/" -UseBasicParsing | Out-Null } catch {
    $r = $_.Exception.Response
    [int]$r.StatusCode
}
```

> `html_handling` 保持默认的 `auto-trailing-slash` 即可：`foo/index.html` 用带斜杠的 URL 访问，
> 和 Hugo 的输出结构天然匹配。

## 2.2 构建配置

Cloudflare 面板 → Workers 和 Pages → `laomo-cpp-skills` → 设置 → 构建：

| 配置项 | 值 |
| --- | --- |
| 构建命令 | `hugo --minify`（**推荐改成 `bash bin/build.sh`**，见 2.5） |
| 部署命令 | `npx wrangler deploy` |
| 根目录 | `/` |
| 构建变量 | `HUGO_VERSION` = `0.168.0` |

触发方式：`main` 分支 push 后自动构建。构建大约 40 秒环境初始化 + 几秒编译。

## 2.3 核心故障：Cloudflare 的 Hugo 是「标准版」

这是整个项目最坑的一个问题，值得完整记录。

### 现象

构建失败，红色 `最近的构建失败`，日志停在这样一行下面：

```
10:56:42.706  hugo v0.168.0-...  linux/amd64   BuildDate=...   VendorInfo=gohugoio
10:56:42.706  WARN  deprecated: css.Sass: libsass was deprecated in Hugo v0.153.0 ...
```

真正的错误在 WARN 下面，被日志滚屏挡住了。

### 定位

注意版本号里**没有 `+extended`**：

```
Cloudflare:  hugo v0.168.0-e27a676...  linux/amd64
本地:        hugo v0.168.0-e27a676...+extended windows/amd64
```

Stack 主题的样式入口是 `assets/scss/style.scss`，主题原本用 `toCSS` 编译它：

```go-html-template
{{ $sass := resources.Get "scss/style.scss" }}
{{ $style := $sass | toCSS | minify | resources.Fingerprint "sha256" }}
```

`toCSS` 走 **libsass**，而 **libsass 只存在于 Hugo extended 版**。标准版没有它，于是：

```
TOCSS: failed to transform "/scss/style.scss" (text/x-scss).
Check your Hugo installation; you need the extended version to build
SCSS/SASS with transpiler set to 'libsass': this feature is not available
in your current Hugo version
```

本地下载标准版 Hugo 可以 100% 复现，同样的报错。

### 为什么之前一直"看起来正常"

因为仓库里误提交了 `resources/_gen/`——那是 Hugo 的**资源编译缓存**。缓存命中时，Hugo 直接复用上次编译好的 CSS，**根本不会去调 libsass**，所以构建"成功"了。

一旦缓存被清理（或被 CI 忽略），问题立刻暴露。所以这不像是某次改动引入的新问题，而是**一直潜伏、直到缓存失效才爆发**。

> **教训**：`resources/_gen/` 绝对不要进仓库。它会把"编译失败"伪装成"编译成功"，等缓存失效时炸得更突然。

## 2.4 解决方案：三级降级

核心思路：**不管构建机是什么版本、装没装 Dart Sass，都不要让构建失败。**

覆盖 `layouts/_partials/head/style.html`（项目根目录优先于主题）：

```go-html-template
{{- $sass := resources.Get "scss/style.scss" -}}
{{- $style := false -}}

{{- /* 1. libsass：extended 版 Hugo 内置，最快 */ -}}
{{- if not $style -}}
    {{- $cand := css.Sass (dict "transpiler" "libsass" "outputStyle" "compressed") $sass -}}
    {{- with try $cand.RelPermalink -}}
        {{- if not .Err -}}{{- $style = $cand -}}{{- end -}}
    {{- end -}}
{{- end -}}

{{- /* 2. dartsass：标准版 Hugo + 构建机上的 sass 命令 */ -}}
{{- if not $style -}}
    {{- $cand := css.Sass (dict "transpiler" "dartsass" "outputStyle" "compressed") $sass -}}
    {{- with try $cand.RelPermalink -}}
        {{- if not .Err -}}{{- $style = $cand -}}{{- end -}}
    {{- end -}}
{{- end -}}

{{- if $style -}}
    {{- $style = $style | resources.Fingerprint "sha256" -}}
    <link rel="stylesheet" href="{{ $style.RelPermalink }}">
{{- else -}}
    {{- /* 3. 兜底：读预编译好的 assets/scss/prebuilt.css */ -}}
    {{- $prebuilt := resources.Get "scss/prebuilt.css" -}}
    {{- if $prebuilt -}}
        {{- warnf "SCSS 无法编译，回退到 prebuilt.css" -}}
        {{- $prebuilt = $prebuilt | resources.Fingerprint "sha256" -}}
        <link rel="stylesheet" href="{{ $prebuilt.RelPermalink }}">
    {{- else -}}
        {{- errorf "SCSS 无法编译，且找不到 prebuilt.css" -}}
    {{- end -}}
{{- end -}}
```

### 关键坑：Hugo 的资源转换是「惰性的」

这一点必须单独讲，否则这段代码根本写不对。

`css.Sass` 调用本身**不会报错**，即使转译器不可用。真正的错误发生在你访问结果的时候——`.RelPermalink`、`.Content` 这类属性才会触发实际编译。

所以这样写是没用的：

```go-html-template
{{/* ✗ 错误：css.Sass 不抛错，try 抓不到 */}}
{{ with try (css.Sass (dict "transpiler" "libsass") $sass) }}
    {{ with .Err }}...{{ end }}
{{ end }}
```

必须把 `try` 包在**属性访问**上：

```go-html-template
{{/* ✓ 正确 */}}
{{ $cand := css.Sass (dict "transpiler" "libsass") $sass }}
{{ with try $cand.RelPermalink }}
    {{ if not .Err }}{{ $style = $cand }}{{ end }}
{{ end }}
```

### 三条路径的实测结果

每次构建前都先清空 `resources/_gen`，确保三条路径独立复现：

| 环境 | 转译器 | 产物文件名 | 大小 |
| --- | --- | --- | --- |
| extended 版 Hugo | libsass | `style.<hash>.css` | 60,456 B |
| 标准版 + Dart Sass | dartsass | `style.<hash>.css` | 59,744 B |
| 标准版 + 无 Sass | 兜底 | `prebuilt.<hash>.css` | 60,456 B |

> 前两种大小不同是正常的：libsass 和 dart-sass 的输出格式有细微差异。但两种都会用 `style.` 前缀，所以**只看文件名分不出转译器**，只能分出「编译成功」和「用了兜底」。

### 补充实验：缓存是怎么把失败藏起来的

为了确认「`resources/_gen` 会掩盖编译失败」这个判断，做了对照实验：

```powershell
# 步骤 1：用 extended 版构建一次，让 resources/_gen 写入编译缓存
Remove-Item "resources\_gen" -Recurse -Force
hugo --minify -d "$env:TEMP\m1"
#   → 产物 style.<hash>.css，无警告（正常编译）

# 步骤 2：紧接着用标准版 Hugo 构建（它没有 libsass）
& "$env:TEMP\hugo-std\hugo.exe" --minify -d "$env:TEMP\m2"
#   → 产物仍是 style.<hash>.css，依然没有任何警告
```

标准版明明编译不了 SCSS，却**静默成功**并输出了 `style.*`——因为它命中了步骤 1 写下的缓存，压根没调用转译器。

这就是为什么当初线上构建失败时，很难一眼看出问题：本地用 extended 版跑得通，缓存一提交，CI 上就"看起来也通"，直到某次缓存失效才集中爆发。

**结论**：`resources/_gen/` 必须 gitignore，它是"假成功"的源头。

### 当前线上走的是哪条路

产物文件前缀能区分「真实编译」和「兜底」：

| 文件名 | 含义 |
| --- | --- |
| `style.<hash>.css` | 真实编译成功（路径 1 libsass 或路径 2 dartsass） |
| `prebuilt.<hash>.css` | 触发了兜底快照（路径 3） |

当前线上是：

```
/scss/style.2a5ca823db389938089260c8a1cb5ce7fe528754bf741b64b86ade82b35b386f.css
```

前缀是 `style`，说明**编译真的成功了**，生产环境从未用过兜底。

进一步佐证：线上 CSS 是 **59,831 B**，与本地 dartsass 产物的 59,744 B 非常接近，而与 libsass 的 60,456 B 差距明显。

至于具体是 libsass 还是 dartsass，仅凭产物内容**区分不出来**——两种转译器对 `@font-face` 的引号处理实测完全一致（都输出 `font-family:"JetBrains Mono"`、`url("/fonts/...")`）。

但可以确定：Cloudflare 装的是标准版 Hugo，它没有 libsass，所以只能是 **dartsass（路径 2）** 在起作用——即构建环境里能调用到 `sass` 命令。

> 这是从「标准版不可能用 libsass」+「编译确实成功了」两条事实推出的结论，不是从构建日志直接确认的。如果哪天线上变成 `prebuilt.*` 前缀，说明构建环境的 `sass` 没了，届时按 2.5 切到 `bash bin/build.sh` 即可根治。

**文件名前缀就是判断依据**：

- `style.*` → 走了真实编译（路径 1 或 2），最理想
- `prebuilt.*` → 触发了兜底（路径 3），样式是快照

线上当前是：

```
/scss/style.2a5ca823...css   ← 前缀 style，说明实时编译成功
```

也就是说生产环境**没有**用到兜底。在标准版 Hugo 下，这只能说明构建机的 `PATH` 上有 `sass`（dart-sass），走了路径 2。

## 2.5 可选加固：`bin/build.sh`

虽然现在能用，但依赖"构建镜像恰好有 sass"这件事并不稳妥。`bin/build.sh` 把这件事变得明确：

```bash
bash bin/build.sh
```

它做的事：

1. 下载 **Dart Sass 1.80.4**（linux-x64）并加入 `PATH` → 让标准版 Hugo 能用 dartsass
2. 下载 **Hugo extended 0.168.0**（linux-amd64）并加入 `PATH` → 自带 libsass，更优
3. 最后执行 `hugo --minify`

两个下载都带重试，任一失败都只 WARN 不中断，保证脚本本身不会成为新的失败点。

**怎么启用**：Cloudflare 面板 → 构建配置 → 构建命令，把

```
hugo --minify
```

改成

```
bash bin/build.sh
```

> 不改也能跑（靠路径 2）。改了的收益是：环境变量 `HUGO_VERSION` 升级时行为和本地一致，且不依赖镜像里有没有 sass。

## 2.6 兜底样式 `prebuilt.css` 的维护

`assets/scss/prebuilt.css` 是一份「提前编译好的完整样式快照」，60KB。它在路径 3 被使用。

**必须记住的规则**：

> **改了 `custom.scss` 或主题 SCSS 的任何东西，就重新生成一次 `prebuilt.css`。**

否则万一哪天构建机没了 sass、又没有 extended，线上就会用上**旧样式**——而且构建是成功的，你不会收到任何报错，只是页面长得不对。

```bash
bash bin/update-prebuilt.sh
```

脚本会检查本地 Hugo 是否为 extended 版（不是就直接报错退出），编译到一个临时目录，把生成的 CSS 拷成 `assets/scss/prebuilt.css`。

## 2.7 缓存

线上响应带 `cf-cache-status: HIT`，也就是走了 Cloudflare 边缘缓存。正常情况部署完成后几十秒内会自动刷新。

如果改了代码、部署也成功了，但浏览器看到的还是旧样子：

1. 确认 `Deployments` 里最新一条是成功的、且提交号对得上
2. 对比 CSS 文件的哈希是否变了：`浏览器查看页面源码 → 搜 style.min.` 
   - 哈希变了 = 新版本已上线 = 本地缓存问题，`Ctrl+F5`
   - 哈希没变 = 部署没生效或构建失败

---

## 2.8 自定义域名：blog.laomos.top

站点原地址是 `laomo-cpp-skills.laomo-qaq-qaq.workers.dev`，后来绑定了自有域名 `blog.laomos.top`（域名在 Spaceship 购买，DNS 托管到 Cloudflare）。

**当前状态：已上线**（2026-12-12 完成）。实测结果：

| 检查项 | 结果 |
| --- | --- |
| NS | `chance.ns.cloudflare.com` / `ophelia.ns.cloudflare.com` |
| `https://blog.laomos.top/` | HTTP 200，证书有效 |
| canonical | `https://blog.laomos.top/cpp/dfs-order/` |
| sitemap / RSS | 全部为 `blog.laomos.top` |
| CSS / 字体 | HTTP 200，根相对路径正常加载 |
| 旧地址 workers.dev | 仍可用，可作备用 |

### 两条地址的分工

| 位置 | 作用 |
| --- | --- |
| `hugo.toml` 的 `baseURL` | 决定页面里的 canonical、`og:url`、`sitemap.xml`、RSS 的绝对地址 |
| Cloudflare Workers 的自定义域名 | 决定哪个域名能访问到这个 Worker |

两处都要配，缺一个就会出现「域名能打开但 canonical 还指向 workers.dev」这类不一致。

### 三处容易填错的地方

实测走完整个流程，这三个地方卡过：

**1. 添加站点时只填根域名**

```
✓  laomos.top
✗  blog.laomos.top      ← 会变成一个不存在的站点
```

博客地址是 `blog.laomos.top`，但**托管 DNS 的站点必须是根域 `laomos.top`**，子域是从它派生出来的。

**2. 绑定自定义域名时只填子域名部分**

Workers → 设置 → 域和路由 → 添加自定义域的弹窗里，输入框标签是「**子域名 (optional)**」，
右侧会自动补上 `.laomos.top`：

```
✓  blog         →  合成 blog.laomos.top
✗  blog.laomos.top  →  合成 blog.laomos.top.laomos.top
```

**3. 注册商的「停放页记录」要删掉**

Cloudflare 扫描 DNS 时会导入注册商的停放页记录（本例是两条 A 记录，指向 `54.149.79.189` / `34.216.117.25`，
打开是 Spaceship 的 `Parking Page`）。Worker 不需要 A 记录，这些要删掉，
否则根域会显示停放页。

### 待优化（不影响使用）

- **HTTP 不自动跳 HTTPS**：实测 `http://blog.laomos.top/` 返回 200 而非 301。
  建议在 Cloudflare → SSL/TLS → 边缘证书 → 打开「**始终使用 HTTPS**」。
- **根域 `laomos.top` 目前无记录**：直接访问会解析失败。想让根域跳转到博客，
  可在 Rules → Redirect Rules 里加一条 `laomos.top/*` → `https://blog.laomos.top/:suffix`（301）。
  （不需要加 A 记录，Worker 没有固定 IP。）

### 为什么改 baseURL 不会把站搞坏

站内 CSS、字体、图片用的都是**根相对路径**（`/scss/...`、`/fonts/...`），所以同一份构建在 workers.dev 和新域名上都能正常显示。
只有 canonical / og / sitemap / RSS 这几处是绝对地址。

这也意味着可以**先改 baseURL 再配 DNS**：DNS 生效前用旧地址访问一切正常，DNS 一通过新域名立刻就是对的。

### 完整步骤（从零开始）

**第 1 步：把域名添加为 Cloudflare 的一个站点**

1. 登录 Cloudflare → 「添加站点」→ 输入 `laomos.top`（注意：只填根域名，不要填 `blog.`）
2. 选 **Free** 套餐即可
3. Cloudflare 会给两条 nameserver，例如：

```
xxx.ns.cloudflare.com
yyy.ns.cloudflare.com
```

**第 2 步：在 Spaceship 改 NS**

1. 登录 Spaceship → 域名列表 → `laomos.top` → **Nameservers**
2. 改成「自定义 / 使用自定义 nameservers」
3. 填入上一步 Cloudflare 给的两条，删掉 Spaceship 默认的
4. 保存

> Spaceship 改 NS 后通常几分钟到几小时生效；Cloudflare 面板上的站点状态会从 *Pending* 变成 *Active*，同时会给你发邮件。
> **必须等到 Active 才能继续下一步。**

**第 3 步：给 Worker 绑自定义域名**

1. Cloudflare → Workers 和 Pages → `laomo-cpp-skills`
2. **设置 → 域和路由 / Domains & Routes → 添加 → 自定义域**
3. 填 `blog.laomos.top`，确认

Cloudflare 会自动创建所需的 DNS 记录（一条指向 Worker 的 CNAME/AAAA），**不需要手动加**。

**第 4 步：改 `hugo.toml`**

```toml
baseURL = "https://blog.laomos.top/"
```

改完构建、推送，等 CI 部署完成。

**第 5 步：验证**

```powershell
Invoke-WebRequest "https://blog.laomos.top/" -UseBasicParsing | Select-Object StatusCode
```

再打开任一文章页，查看源码确认：

```html
<link rel="canonical" href="https://blog.laomos.top/cpp/dfs-order/">
```

canonical 是 `blog.laomos.top` 就对了。

### 常见问题

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 访问新域名 522 / 1001 | 站点还是 *Pending*（NS 未生效） | 等 NS 生效，或在 Cloudflare 用 DNS 检查工具确认 |
| 能打开但样式错乱 | `baseURL` 与访问域名不一致 | 改 `baseURL` 并重新部署 |
| canonical 仍是 workers.dev | 改了配置但没重新部署 | 推送代码，确认部署成功 |
| 想临时回退 | workers.dev 地址仍然可用 | 直接把 `baseURL` 改回去再推一次 |

> `*.workers.dev` 子域在绑定自定义域名后**默认仍然可访问**，相当于多了一个备用入口。
> 如果不想让它暴露，可以在 Worker 设置里关掉 workers.dev 路由。

### 关于 .top 域名

`.top` 本身是正规 gTLD，但国内部分网络环境对这个后缀比较敏感（少数 DNS 会拦截）。如果发现个别网络打不开，可以自己挂个备用域名，或用 workers.dev 地址临时访问。

---

# 第三部分：样式是怎么实现的

所有自定义样式集中在 `assets/scss/custom.scss`（约 290 行，全中文注释）。它是在主题编译流程**之后**被 `@import` 进 `style.scss` 的，所以能覆盖主题的任何规则。

## 3.1 字体

原来用 `@import url('https://fonts.googleapis.com/...')` 引 Google Fonts，有两个问题：

- **外链慢**：国内基本连不上，代码块先渲染成 Consolas，等字体到位再跳一次（FOUC）
- **`@import` 位置限制**：Sass 会把它塞到打包结果最前面，反而容易触发层叠顺序问题

改成**自托管**：

```scss
@font-face {
    font-family: "JetBrains Mono";
    font-weight: 400;
    font-display: swap;
    src: url("/fonts/jetbrains-mono-latin-400.woff2") format("woff2");
}
```

字体文件在 `static/fonts/`，构建时直接复制到 `public/fonts/`。
另外覆盖了 `layouts/_partials/head/custom-font.html`，把主题原本加载 Lato 的 `<link>` 换成这两个字体的 `preload`——正文已经用系统中文黑体，Lato 根本用不到。

## 3.2 代码块：去掉底色 + 修复字号叠加

**去掉底色**：这是最初的需求，"代码框生硬的独立背景色"要和卡片融合。

```scss
.article-content pre,
.article-content code,
.article-content .highlight,
.article-content .highlight > .chroma,
.article-content pre.chroma,
.article-content .highlight table {
    background-color: transparent !important;
    border: none !important;
}
```

**修复字号叠加**（一个隐蔽的 bug）：原本的选择器组里同时写了 `.highlight`、`.chroma`、`pre.chroma`、`code`，而它们在 DOM 里是**互相嵌套**的：

```
.highlight > .chroma > table > td > pre.chroma > code
```

这组规则统一是 `font-size: 0.9em`，而 `em` 相对父元素计算，于是**层层相乘**。用浏览器 computed style 实测每一层的实际字号（视口 1440px）：

| 元素 | 计算后字号 |
| --- | --- |
| `.highlight` | 15.3px |
| `.highlight > .chroma` | 13.77px |
| `pre.chroma` | 11.9px |
| `code`（最终渲染） | **10.71px** |

也就是说，本来想设成 14.4px 的代码，实际只有 **10.7px**——这就是代码看起来特别小的原因。

正确做法是**只在一层定基准**，子孙全部 `1em` 继承：

```scss
.article-content .highlight {
    font-size: var(--code-font-size) !important;  /* 只在这里设 */
}

.article-content .highlight pre,
.article-content .highlight code,
.article-content .highlight .lnt,
.article-content .highlight td {   /* 注意要包含 td，行号在表格里 */
    font-size: 1em !important;
    line-height: inherit !important;
}
```

修复后实测，四层全部收敛到同一个值：

| 元素 | 改前 | 改后 |
| --- | --- | --- |
| `.highlight` | 15.3px | 14px |
| `.highlight > .chroma` | 13.77px | 14px |
| `pre.chroma` | 11.9px | 14px |
| `code`（最终渲染） | 10.71px | **14px** |

> **踩坑提醒**：这里必须把 `td` 也一起重置。代码块的行号表是 `<table><td><pre>` 结构，漏掉 `td` 的话，行号那列会再被正文表格规则（0.92em）缩一次，导致行号和代码对不齐。

**修复右侧溢出**：主题给 `.highlight` 加了负边距和 `width: 100% + 2×card-padding`，把它顶到卡片边缘。去掉底色后就不需要贴边了，必须复位，否则代码块比正文宽，右边被卡片裁掉：

```scss
.article-content .highlight {
    margin: 1.5rem 0 !important;
    width: auto !important;
    max-width: 100%;
    padding: 0 0 0 1rem !important;
    overflow-x: auto;              /* 长行在块内滚动，不撑破页面 */
    border-left: 3px solid rgba(255, 255, 255, 0.15) !important;
}
```

## 3.3 一个容易踩的 CSS 变量坑

```scss
/* ✗ 错误：整条声明会失效 */
:root {
    --code-font-family: "JetBrains Mono", Consolas, monospace !important;
}
```

`!important` 在自定义属性（CSS 变量）里是**无效的**。它会被原样写进变量值，导致 `--code-font-family` 这条声明整体失效，后续所有 `font-family: var(--code-font-family)` 全部 fallback。

变量里**不要**写 `!important`。

## 3.4 排版与留白

| 变量 | 值 | 说明 |
| --- | --- | --- |
| `--article-font-size` | 14.5px / 15px（≥768px） | 中文正文，整体偏紧凑 |
| `--article-line-height` | 1.8 | |
| `--code-font-size` | 13px | 等宽字体字面偏宽，略小于正文 |
| `--container-padding` | 16 / 24 / 40px | 随屏幕放大 |
| `--main-top-padding` | 48 / 64 / 72px | 卡片上方留白 |
| `--main-bottom-padding` | 48 / 64 / 72px | 卡片下方留白（主题原本没有） |

> 字号是逐步调下来的：16.5→16→15.5→16→15px。最初的 16.5/17.5px 配 952px 宽的卡片，
> 中文一行能塞 50+ 字，读起来反而累。现在 15px 正文 + 792px 卡片，一行约 45 字，是舒适的区间。

**上下边距**：主题只定义了 `--main-top-padding`（35px，xl 档 50px），
**底部完全没有内边距**——页面内容直接贴到视口底边，非全屏（窗口较矮）时尤其明显。

```scss
:root {
    --main-top-padding: 48px;
    --main-bottom-padding: 48px;   /* 主题没有这个变量，这里新增 */
}

@media (min-width: 768px) {
    :root { --main-top-padding: 64px; --main-bottom-padding: 64px; }
}

@media (min-width: 1280px) {
    :root { --main-top-padding: 72px; --main-bottom-padding: 72px; }
}

/* 容器本身补底部留白（主题只设置了 padding-top） */
.container.main-container {
    padding-bottom: var(--main-bottom-padding);
}

/* 视口较矮（非全屏）时收一点，避免上下留白吃掉可视区域 */
@media (max-height: 800px) {
    :root { --main-top-padding: 40px; --main-bottom-padding: 40px; }
}
```

实测：底部留白从 **0px** 变为 72px（视口 917px）/ 40px（视口 650px）。

**页面宽度**：主题 `.container.compact` 在 1400px 视口下会吃满 1280px，两侧只剩 60px，卡片几乎顶到窗口边缘。按档位收窄：

```scss
.container.compact {
    @media (min-width: 768px)  { max-width: 780px; }
    @media (min-width: 1024px) { max-width: 1000px; }
    @media (min-width: 1280px) { max-width: 1120px; }
    @media (min-width: 1536px) { max-width: 1180px; }
}
```

效果（1440px 视口）：

| | 改前 | 改后 |
| --- | --- | --- |
| 容器 | 1280px | 1120px |
| 两侧留白 | 65px | 145px |
| 卡片 | 952px | 792px |

**标题层级**：主题没有给正文 h2 设定字号，用的是浏览器默认值 **24px**（1.5em × 16px 基字号）——恰好和文章大标题 `.article-title` 的 24px 撞车，标题和章节看不出主次。实测对照：

| 元素 | 主题默认 | 当前 |
| --- | --- | --- |
| 文章大标题 | 24px | 24px |
| 正文 h2 | 24px（撞车） | 18px |
| 正文 h3 | 18.72px | 16px |
| 正文 | 16px | 15px |

## 3.5 修复过的零碎问题

| 问题 | 原因 | 处理 |
| --- | --- | --- |
| 页面出现 5 条突兀横线 | `csp-bancs.md` 里残留 `---` | 删除 5 处，代码块后补空行 |
| 每篇底部有空白灰卡片 | 开启 disqus 但没配 `shortname` | `comments.enabled = false` |
| 日期显示 `October 16, 2026` | `languageCode` 已弃用；缺 `[languages]` 块 | 改用 `locale` + 声明 `zh` |
| 复制按钮手机点不到 | 主题只在 `:hover` 显示 | `@media (hover: none)` 常驻 |
| 表格字号规则误伤代码块 | `table` 选择器命中了行号表 `lntable` | 限定 `.article-content > table` |
| 大屏内容整体偏右、右侧死白 | `.container` 居中，而卡片只占容器右侧 | 宽屏给容器负左侧外边距，整体左移 |
| 个人介绍页正文空白 | Goldmark 默认丢弃原始 HTML | `markup.goldmark.renderer.unsafe = true` |

---

## 3.6 宽屏偏置：为什么内容要往左挪

这是一个容易被忽略、但宽屏下很明显的问题。

主题的 `.container` 是 `margin: auto` 居中的，而卡片只占容器的**右侧**——左边是一栏固定宽度的侧边栏。结果就是：容器居中，但视觉重心明显偏右。

实测（改动前，卡片右边缘到窗口右边缘的距离）：

| 视口 | 卡片右侧死白 |
| --- | --- |
| 1440px | 199px |
| 1900px | 399px |
| 2560px | 729px |

屏幕越宽越难看。

**做法**：在足够宽的屏幕上，给容器一个负的 `margin-left`，把整块内容左移。

```scss
.container.compact {
    @media (min-width: 1440px) {
        margin-left: calc((100vw - 1180px) / 2 - 48px);
        margin-right: auto;
    }
    @media (min-width: 1600px) {
        margin-left: calc((100vw - 1180px) / 2 - 120px);
    }
    @media (min-width: 1920px) {
        margin-left: calc((100vw - 1180px) / 2 - 220px);
    }
    @media (min-width: 2400px) {
        margin-left: calc((100vw - 1180px) / 2 - 320px);
    }
}
```

`(100vw - 1180px) / 2` 就是居中时的左边距。减掉一个偏置量就左移；偏置量始终小于左边距，所以内容不会被推出左边缘。

> **踩坑**：最初写的是 `max(24px, calc(...))` 加兜底，结果规则**完全没生效**。因为 libsass 不认 CSS 的 `max()` 函数，会静默丢弃整条声明——不报错，产物里就是没有这条规则。查这类"样式写了但没效果"的问题，直接去编译后的 CSS 里搜一下最省事。

实测效果（视口 1904px，即窗口 1920px）：

| | 改前 | 改后 |
| --- | --- | --- |
| 卡片右边缘 | 1485px | 1375px |
| 卡片右侧死白 | 419px | 529px |
| 左侧呼吸位 | 345px | 235px |

内容整体左移了 110px，左侧留白从 345px 收到 235px，视觉重心回到左边。
右侧留白变多是有意为之——单栏正文本来就需要右侧留白，总比挤在中间好。

---

## 3.7 个人介绍页 `/about/`

一个独立页面，不复用文章模板。

**涉及四个文件**：

| 文件 | 作用 |
| --- | --- |
| `content/about.md` | 页面内容 |
| `layouts/about.html` | 页面布局（`layout: "about"` 指定） |
| `assets/scss/custom.scss` 第 8 节 | 样式 |
| `hugo.toml` 的 `[[menu.main]]` | 侧边栏导航入口 |

**为什么不直接用主题的 `single.html`**：主题单页会渲染文章头部（大标题 + 日期 + 阅读时长 + 标签 + 评论）。对一篇"个人介绍"来说这些元信息是噪音。`layouts/about.html` 自己排了个更宽松的开场，只保留标题和一句话简介。

front matter 里两个开关：

```yaml
readingTime: false   # 不显示"阅读时长：N 分钟"
comments: false      # 关闭评论区
```

**关键坑：Goldmark 会丢弃原始 HTML**

第一次构建时，介绍页正文**完全空白**。原因是在 Markdown 里写了 `<p class="about-lead">` 这类标签，而 Hugo 的 Goldmark 渲染器默认 `unsafe = false`，会**静默丢弃**所有原始 HTML，只在日志里留一行：

```
WARN  Raw HTML omitted while rendering "content/about.md"
```

而且这行 WARN 很容易被其它日志淹没——页面出来是空的，但构建"成功"。

修复：

```toml
[markup]
  [markup.goldmark.renderer]
    unsafe = true
```

本站内容全部自己撰写，不存在注入风险。开启后 Markdown 里可以直接用 HTML 做排版。

> 排查提示：以后任何页面出现"内容不完整 / 某段不见了"，先去构建日志搜 `Raw HTML omitted`。

**样式要点**：卡片里的 `h3` 必须清掉主题给正文标题加的左侧竖线和负边距，否则每个卡片标题都像是缩进了一层的子标题：

```scss
.about-card h3 {
    margin: 0 0 0.4em;
    padding-inline-start: 0;
    margin-inline-start: 0;
    border-inline-start: none;
}
```

**关键坑：自定义布局必须沿用 `article-page` 这个 body class**

主题把卡片外观和正文文字颜色都挂在 `.article-page` 祖先选择器上：

```css
.article-page .main-article { background / border-radius / box-shadow / overflow }
.article-page .main-article .article-content { color: var(--card-text-color-main) }
```

`layouts/about.html` 一开始只写了 `{{ define "body-class" }}about-page{{ end }}`，结果：

| 现象 | 原因 |
| --- | --- |
| 关于页没有卡片背景（透明，和其它页不一致） | `.article-page .main-article` 匹配不上 |
| 深色模式下 `h2`、`strong` 变成纯黑看不见 | `.article-content` 的 color 规则匹配不上，一路继承 body 的默认黑色 |

**浅色模式下完全看不出来**——黑色文字在浅色背景上很正常，
只有切到深色才暴露。这类"只在暗色下坏掉"的问题，光看浅色截图是发现不了的。

正确写法：

```go-html-template
{{ define "body-class" }}about-page article-page{{ end }}
```

两个 class 各管一摊：`article-page` 负责主题的卡片与文字颜色，`about-page` 负责我们自己的介绍页样式。

> 通用规律：**任何自定义 body-class 的页面，只要用了 `.main-article` / `.article-content` 这套结构，
> 就必须把 `article-page` 一起写上**，否则会丢卡片、丢文字颜色。

排查方法（深色下把偏暗的文字全揪出来）：

```js
// 在页面控制台运行：切换暗色后执行
[...document.querySelectorAll('p,h1,h2,h3,span,strong,time,a')]
  .filter(e => !e.children.length && e.textContent.trim())
  .filter(e => {
    const m = getComputedStyle(e).color.match(/\((\d+), (\d+), (\d+)/);
    return m && (0.2126*+m[1] + 0.7152*+m[2] + 0.0722*+m[3]) / 255 < 0.45;
  })
  .forEach(e => console.log(e.tagName, e.className, getComputedStyle(e).color, e.textContent.slice(0, 20)));
```

注意要**跳过代码高亮区域**（`pre` / `.chroma`），那里的 `span` 用的是 Chroma 语法色，本来就偏暗。
也要只看**叶子元素**——`li`、`section` 这类容器自身颜色往往是黑的，但里面文字是正常的。

---

## 3.8 侧边栏导航

```toml
[menu]
  [[menu.main]]
    identifier = "home"
    name = "文章"
    url = "/"
    weight = 1
    [menu.main.params]
      icon = "home"

  [[menu.main]]
    identifier = "about"
    name = "关于我"
    url = "/about/"
    weight = 2
    [menu.main.params]
      icon = "user"
```

`icon` 取主题自带的图标名，可用列表看 `themes/hugo-theme-stack/assets/icons/*.svg` 的文件名。

当前页自动高亮由主题负责（`IsMenuCurrent` / `HasMenuCurrent`），不需要额外配置。404 页也会带上这个菜单。

---

## 3.9 阅读时长：为什么不能用 `.ReadingTime`

Hugo 内置的阅读时长算法是：

```
ReadingTime = ceil(WordCount / 212)
```

**212 是英文阅读速度**（约 200 wpm），而 `WordCount` 靠**空格**分词。这两点叠加，对中文文章完全失效。

实测本站 `csp-bancs.md`：

| 指标 | 数值 |
| --- | --- |
| 正文真实内容 | 229 个汉字 + 82 个英文词 |
| 合理阅读时长 | 约 1~2 分钟 |
| Hugo 的 `WordCount` | **2610** |
| Hugo 的 `ReadingTime` | **13 分钟** |

差了 6~13 倍。原因是双层偏差：

1. **中文没有空格**——一整段连续中文被算成 1 个词
2. **代码块也被计数**——`int`、`main`、`return`、`vector` 每个都被当成一个英文单词

第一点可以用一个最小实验验证：写一段 90 个汉字、没有空格的文字，

```
W:1  RT:1
```

`WordCount` 是 **1**。

第二点才是本站的主因：这篇文章共 34 个代码块、405 行非空代码，
而说明文字只有 229 个汉字。Hugo 把代码里的每个标识符都当成了一个英文单词。

> 注意这是 `.ReadingTime` 这个**数据本身**的问题，不是显示层能修的。所以只能在模板里自己算。

### 自定义算法

**关键原则：代码必须计入，而且要单独计速度。**

第一版算法把代码完全排除了，只统计文字——这对《CSP-J/S 常用板子》这种**以代码为主体**的文章是错的：
正文只有 229 个汉字，却配着 405 行代码，只按文字算会得出"2 分钟"，明显不合理。

现在文字和代码分别计时，再相加：

`layouts/_partials/helper/reading-time.html`：

```go-html-template
{{- /* ========== 1. 文字部分 ========== */ -}}
{{- $text := replaceRE `(?s)<pre.*?</pre>` "" $page.Content -}}
{{- $text = replaceRE `(?s)<code.*?</code>` "" $text | plainify -}}

{{- $hanCount := len (findRE `\p{Han}` $text) -}}
{{- $wordCount := countwords (replaceRE `\p{Han}` " " $text) -}}
{{- $textChars := add $hanCount (int (math.Floor (mul $wordCount 1.6))) -}}

{{- /* ========== 2. 代码部分 ========== */ -}}
{{- /* 跳过行号列（含 class=lnt 的那一半 <pre>），只统计真正的代码 */ -}}
{{- $codeChars := 0 -}}
{{- range $pres := findRE `(?s)<pre.*?</pre>` $page.Content -}}
    {{- if not (findRE `lnt` $pres 1) -}}
        {{- $codeChars = add $codeChars (len ($pres | plainify)) -}}
    {{- end -}}
{{- end -}}

{{- /* ========== 3. 合计 ========== */ -}}
{{- $textMinutes := div (float $textChars) 300 -}}
{{- $codeMinutes := div (float $codeChars) 1000 -}}
{{- $minutes := int (math.Ceil (add $textMinutes $codeMinutes)) -}}
```

三个关键系数：

| 系数 | 取值 | 理由 |
| --- | --- | --- |
| 中英换算 | 英文词 × **1.6** | 中文信息密度高，1 个汉字 ≈ 1.6 个英文单词 |
| 文字速度 | **300 字/分钟** | 偏保守的中文速度（普通阅读 400~500，技术文打折扣） |
| 代码速度 | **1000 字符/分钟** | 约每分钟 40 行中等长度代码，属于"理解型阅读"而非扫视 |

### 坑：行号列会被重复统计

Stack 主题开了 `lineNos`，**每个代码块渲染成两个 `<pre>`**：

```html
<td class=lntd><pre class=chroma><code><span class=lnt>1</span>...</code></pre></td>   <!-- 行号 -->
<td class=lntd><pre class=chroma><code class=language-cpp>...</code></pre></td>        <!-- 代码 -->
```

直接遍历所有 `<pre>` 会把行号也数进去，实测**虚高 10.4%**（行号列 1223 字符 vs 代码列 10548 字符）。
所以要跳过含 `lnt` 的那一半。

### 实测结果

| 项目 | 数值 | 换算 |
| --- | --- | --- |
| 汉字 | 229 | |
| 英文词 | 82 | ×1.6 = 131 |
| 有效文字字数 | 360 | ÷300 = **1.2 分钟** |
| 代码字符 | 9421（已排除 34 个行号列） | ÷1000 = **9.4 分钟** |
| **合计** | | **11 分钟** |

对比三种口径：

| 口径 | 结果 | 问题 |
| --- | --- | --- |
| Hugo 原生 | 13 分钟 | 把代码当英文单词数（int/main/return 各算 1 词） |
| 只算文字（第一版） | 2 分钟 | 完全忽略 405 行代码 |
| **文字 + 代码（当前）** | **11 分钟** | 两项分速计算 |

代码占总时长的 **85%**，这符合这篇文章的实际构成。

### 科学计数函数要确认版本支持

用到的 `math.Floor` / `math.Ceil` / `math.Round` 需要 Hugo 0.154+。当前 0.168.0 正常。更早版本可以用 `int` 截断代替。

### 怎么接入

覆盖 `layouts/_partials/article/components/details.html`，把

```go-html-template
{{ T "article.readingTime" $Page.ReadingTime }}
```

改成

```go-html-template
{{ T "article.readingTime" (partial "helper/reading-time.html" $Page) }}
```

`readingTime: false` 的页面（如 `/about/`）仍然会跳过这一块，因为该判断在更外层。

---

## 3.10 日期格式：英文显示与本地化陷阱

需求：日期用英美格式（`October 16, 2026`），但站点语言仍是中文。

Hugo 有两套日期格式化方式，**行为完全不同**：

| 写法 | 是否本地化 | zh-CN 下输出 |
| --- | --- | --- |
| `.Date \| time.Format "Jan 2, 2006"` | **会** | `10月 16, 2026` ❌ |
| `.Date.Format "Jan 2, 2006"` | **不会** | `Oct 16, 2026` ✓ |

**关键**：`time.Format` 会把月份名按当前语言替换掉，`.Date.Format` 才是纯粹的 Go 时间布局。

所以想输出英文日期，必须用 **`.Date.Format`**：

```go-html-template
<time datetime='{{ $Page.Date.Format "2006-01-02T15:04:05Z07:00" }}'>
    {{- $Page.Date.Format "January 2, 2006" -}}
</time>
```

要改的模板有两处（第三处可选）：

| 文件 | 位置 |
| --- | --- |
| `layouts/_partials/article/components/details.html` | 文章页头部、首页卡片 |
| `layouts/_partials/article-list/compact.html` | 分类页 / 标签页列表 |
| `hugo.toml` 的 `dateFormat.published` | 仍可保留，但不再被这两个模板使用 |

**不影响的东西**：

- `<html lang="zh-CN">` 不变（由 `locale` 决定）
- 阅读时长文案「阅读时长: N 分钟」不变
- 「暗色模式」「切换菜单」等界面文案不变

只是这一处元信息的呈现语言变了，SEO 和可访问性都不受影响。

---

# 第四部分：排查手册

## 构建失败

**第一步：看完整日志**。Cloudflare 的日志面板会滚动，错误常常被 WARN 挡住，点「下载日志」看全文。

**第二步：本地复现**。用和服务器同版本的**标准版** Hugo 构建：

```powershell
hugo --minify
```

如果本地 extended 版能过、服务器不行，八成是 `extended` 差异。

**第三步：清缓存再试**。

```powershell
Remove-Item "resources\_gen" -Recurse -Force
hugo --minify
```

## 页面样式不对

按这个顺序查：

1. **CSS 文件前缀是什么**
   - `style.*` → 编译成功
   - `prebuilt.*` → 用了快照，说明 `prebuilt.css` 过期了 → 跑 `bash bin/update-prebuilt.sh`
2. **`custom.scss` 有没有被编译进去**：搜产物 CSS 里有没有 `--code-font-size`
3. **是不是浏览器缓存**：`Ctrl+F5`

## 页面莫名存在（删了源码还在线）

旧构建产物残留在 `public/` 里。检查：

```powershell
git ls-files public        # 应该为空
```

非空说明 `public/` 又被提交了，执行 `git rm -r --cached public`。

## 部署成功但线上没变化

1. 确认 `Deployments` 最新一条的提交号 = 本地 `git rev-parse --short HEAD`
2. 对比页面源码里的 CSS 哈希有没有变
3. 等一两分钟（边缘缓存）

---

# 附录：环境自检

```powershell
hugo version                    # 需要 extended（本地）
git submodule status            # 主题是否就位
git ls-files public             # 应为空
Get-ChildItem static\fonts      # 两个 woff2
(Get-Item assets\scss\prebuilt.css).Length   # 应为 6 万字节左右
```

```bash
# Git Bash / WSL
hugo --minify                                              # 能构建
grep -c "extended" <(hugo version)                         # 本地应为 1
```

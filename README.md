# LaoMo's Blog

> 记录日常与学习 —— <https://blog.laomos.top/>

个人博客的完整源码。基于 Hugo 生成静态站点，推送到 GitHub 后由 Cloudflare Workers 自动构建部署。

![Hugo](https://img.shields.io/badge/Hugo-0.168.0%20extended-FF4088?logo=hugo&logoColor=white)
![Theme](https://img.shields.io/badge/Theme-Stack%20v4.0.3-1abc9c)
![Deploy](https://img.shields.io/badge/Deploy-Cloudflare%20Workers-F38020?logo=cloudflare&logoColor=white)

---

## 技术栈

| 项目 | 说明 |
| --- | --- |
| 静态生成器 | [Hugo](https://github.com/gohugoio/hugo) 0.168.0 extended |
| 主题 | [Stack](https://github.com/CaiJimmy/hugo-theme-stack) v4.0.3（git submodule） |
| 托管 | Cloudflare Workers（静态资源，自定义域名 `blog.laomos.top`） |
| 评论 / 搜索 | 暂未启用 |

## 目录结构

```
.
├─ content/                 文章（一篇一个文件夹，详见下文）
│  ├─ about/index.md        关于页
│  ├─ cpp/_index.md         分类首页
│  ├─ cpp/csp-bancs/index.md
│  └─ cpp/dfs-order/index.md
├─ assets/
│  ├─ scss/custom.scss      全部自定义样式
│  ├─ scss/prebuilt.css     编译好的样式快照（构建兜底）
│  └─ icons/                补充图标
├─ layouts/                覆盖主题的模板（403/404、页脚、阅读时长、TOC 布局等）
├─ bin/
│  ├─ build.sh              Cloudflare 构建脚本（可选）
│  └─ update-prebuilt.sh    改完 SCSS 后重新生成兜底样式
├─ static/fonts/            自托管 JetBrains Mono
├─ themes/hugo-theme-stack/ 主题（submodule，不要手改）
├─ hugo.toml                站点配置
├─ wrangler.toml            Cloudflare 部署配置
└─ docs/IMPLEMENTATION.md   实现与部署说明（踩过的坑都记在这里）
```

## 本地开发

需要 **Hugo extended** 版（标准版编译不了 SCSS）。

```bash
# 克隆（submodule 必须带上）
git clone --recurse-submodules https://github.com/LaoMoQAQ/laomo-cpp-skills.git
cd laomo-cpp-skills

# 预览
hugo server -D

# 构建生产版本
hugo --minify
```

> Windows 下 Git 推送受网络影响时走代理：
> `git -c http.proxy=http://127.0.0.1:7890 push origin main`

## 写文章

一篇一个文件夹（页面包），这样正文和配图可以放在一起：

```bash
hugo new content/cpp/文章目录名/index.md
```

```
content/cpp/文章目录名/
├─ index.md        正文（文件名必须是 index.md）
├─ 示意图.png
└─ 演示.mp4
```

正文里直接用文件名引用，不用写路径：

```markdown
![示意图](示意图.png)

<video controls src="演示.mp4"></video>
```

**删除文章**：删掉整个文件夹，提交推送即可。

## 部署

推送到 `main` 分支后，Cloudflare 自动拉代码 → `hugo --minify` → `wrangler deploy` 上传 `public/`。

```
本地 → GitHub main → Cloudflare Workers → https://blog.laomos.top/
```

改了样式（`assets/scss/`）之后，记得同步兜底快照：

```bash
bash bin/update-prebuilt.sh
```

## 更多

完整的实现细节、配置说明和踩坑记录见 **[docs/IMPLEMENTATION.md](docs/IMPLEMENTATION.md)**，包括：

- Cloudflare 镜像的 Hugo 是标准版、编译不了 SCSS 的问题与三级降级方案
- 阅读时长的算法（为什么不能直接用 `.ReadingTime`）
- 日期格式本地化的坑（`time.Format` vs `.Date.Format`）
- 404 页在 Workers 上不生效（`not_found_handling`）
- 自定义域名的接入步骤

## 致谢

主题 [Stack](https://github.com/CaiJimmy/hugo-theme-stack) 由 [Jimmy Cai](https://jimmycai.com) 设计；字体 [JetBrains Mono](https://www.jetbrains.com/lp/mono/) 与图标 [Tabler Icons](https://tabler-icons.io/) 均遵循各自的开放许可。

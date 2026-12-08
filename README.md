# xiaoshanzhou.cn — 个人网站

个人主页 `xiaoshanzhou.cn` 的完整静态镜像。原站是 WordPress + Astra + Elementor 搭的，这里把渲染后的页面、样式、脚本和全部媒体资源一并导出，不依赖数据库和 PHP，直接用浏览器打开就能跑。

## 页面

| 文件 | 页面 | 内容 |
| --- | --- | --- |
| `index.html` | Home | 个人简介、平台图标旋转环、简历下载 |
| `travel.html` | Travel | 7 国 56 城、目的地卡片 |
| `moment-2.html` | Moment | LIFE / GAME / TRAVEL 影像归档 |
| `music.html` | Music | 黑胶唱片机、Jay / Pop / Classic 歌单 |
| `project.html` | Project | 分类筛选（Python / Java / C++ / Digital Media / Big Data / OQM / Startup）与项目卡片 |
| `contact.html` | Contact | 联系方式 |
| `pay.html` | pay | 支持创作者与产品页 |

## 技术构成

- **主题**：Astra 4.11
- **页面构建**：Elementor 3.30.3
- **字体**：Orbitron（标题）、Roboto / Roboto Slab（正文），全部已本地化到 `wp-content/uploads/elementor/google-fonts/`
- **导航**：Elementor HTML 小部件手写的 `<div class="navbar">`，主题自带的 `<header>` 通过自定义 CSS 隐藏

目录保持 WordPress 原生结构（`wp-content/`、`wp-includes/`），所以 Elementor 生成的相对路径无需改动。

## 本地预览

```bash
python -m http.server 8000
# 打开 http://localhost:8000
```

不要直接双击 `index.html`：Elementor 的图片懒加载和轮播依赖 `http://` 协议，`file://` 下部分图片不会显示。

## 与原站的差异

只有一处：导航栏 `<a class="active">` 原站写死在 Home 项上，导致任何页面打开时高亮都停在 Home。此镜像按所在页面重新标了 active。

## 已知问题（原站本身如此，非镜像缺失）

- Travel 页部分目的地卡片底图空白：`upload-images/2023/02/bg-01.jpg` 在源服务器返回 404
- Moment 页视频区域显示 `Failed to load video`：视频地址由 JS 运行时注入，源站同样报错
- 依赖 WordPress 后端的交互（AJAX 表单、搜索、评论）在静态环境下不可用

## 部署

仓库根目录已放 `.nojekyll`，可直接用 GitHub Pages 托管（Settings → Pages → Deploy from branch → `main` / root）。

## 版权

页面内容、文案、照片与设计归**周啸山**所有，未经许可请勿转载或商用。代码部分以 MIT 协议开源，详见 [LICENSE](LICENSE)。

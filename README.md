# Liqi Liu · 無限進步！

个人主页与[尺素项目页](https://liu-657667.github.io/dsh-github-pr-report/)使用原生 HTML、CSS 和同站图片。GitHub Pages 直接提供这些文件，无构建步骤、运行时 API、外部字体或跟踪脚本。

## 本地查看

在仓库根目录运行 `python3 -m http.server 8000 --bind 127.0.0.1`，分别打开 [首页](http://127.0.0.1:8000/) 和 [尺素](http://127.0.0.1:8000/dsh-github-pr-report/)。从首页进入项目，再通过页眉返回原位置。用 Tab 检查跳转链接和焦点。

## 修改内容

- `index.html` 放个人介绍、项目、近期动态与开源协作。`dsh-github-pr-report/index.html` 放四个模块的功能、安装步骤和更新日志。
- 近期动态是手工精选的静态记录。按需在发布或重要合并后更新，按上海时间倒序。使用 GitHub 的 `published_at` 和 `merged_at`，每条链接到对应 Release 或 PR，同时更新选摘日期。可从[全部合并 PR](https://github.com/search?q=author%3Aliu-657667+is%3Apr+is%3Amerged&type=pullrequests)复核。
- 下载链接跟随发布渠道。只有已提供稳定发行的插件使用 `releases/latest`，预发布应用与源码发行保留 `releases`。历史记录和图注保留实际版本。
- 发布时核对稳定包、校验文件和实际功能，同步更新两页及[中英文个人资料](https://github.com/liu-657667/liu-657667)。个人资料不放截图。使用版本号的场合限于发行记录、历史记录与截图来源。
- 两页共用 `assets/ink.css`。五档墨色分别用于标题、正文、次要文字、分隔和衬底。朱砂用于印记、链接交互与焦点。洇开只在支持悬停、未要求减少动态效果时出现。各页的 `style.css` 负责本页布局。

## 图片和出处

- 首页团扇与分享图取自大都会艺术博物馆藏南宋佚名[《雪景待渡图》](https://www.metmuseum.org/art/collection/search/36007)，馆藏号 13.100.117，John Stewart Kennedy Fund, 1913。[馆藏数据](https://collectionapi.metmuseum.org/public/collection/v1/objects/36007)标为 Public Domain。使用 DP153496，缩小并调整为淡墨色调。信笺、山影和纸纹沿用本站的 CSS 和矢量素材。
- `assets/og-home.jpg` 与 `assets/og-silkletter.jpg` 为 1200 × 630 的独立分享图。各页的 canonical、og:url 与 og:image 均使用对应的公开 HTTPS 地址。
- 尺素截图来自 2026-12-24 Mac 版 DeepSeek Harness 真机验收，候选版与 v1.0.0 正式版的运行代码一致。首页展示宿主窗口，项目页展示收件箱、仓库、CI 诊断与周报。公开数据均为历史快照。更新前核对版本、图注及替代文字，检查画面和文件元数据，避免公开个人或工作区信息。
- `assets/silkletter/` 只保留等比缩小的 WebP。按首页和项目页的实际显示宽度提供不超过两倍的图片，点图可放大。历史记录中的 [v0.4.0 界面](https://github.com/liu-657667/dsh-github-pr-report/blob/003e3c0ac0e7ed47881c1641e184aff046960706/docs/silkletter-v040-preview.png)来自项目文档，使用示例数据渲染。
- MacSoul 历史图来自[开发者预览版总览](https://github.com/liu-657667/macsoul/blob/main/docs/screenshots/v0.1/overview.png)，展示内置模拟数据。仅缩小和转码。
- Glass Arcana contributors 使用 OpenAI 图像工具生成的三张候选牌图沿用项目衍生文件，仅作展示缩放。参阅[来源与限制](assets/glass-arcana/ARTWORK-NOTICE.md)和 [CC BY 4.0](assets/glass-arcana/CC-BY-4.0.txt)，限实际可授权权利。

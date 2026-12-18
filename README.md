# Gecho Metal Fabrics — GEO 独立站（GitHub Pages）

参考 [gofairgeo.github.io/gofairgeo-en7](https://gofairgeo.github.io/gofairgeo-en7/) 的样式与页面结构，为 **Gecho Metal Fabrics** 制作的全静态 GEO 独立站，部署在 `decormesh.github.io`。零成本、无后端、无构建步骤。

## 站点地址

https://decormesh.github.io/

## 页面清单（28 个页面）

| 页面 | 文件 |
|---|---|
| 首页（英雄区 + 概览表 + 精选产品 + 精选文章） | `index.html` |
| 关于 | `about.html` |
| 产品列表（分类 + 全部产品） | `products.html` |
| 6 个产品分类页 | `category-1.html` … `category-6.html` |
| 6 个产品详情页 | `product-1.html` … `product-6.html` |
| FAQ 列表 + 6 篇问答 | `faq.html`, `faq-1.html` … `faq-6.html` |
| 案例/应用 | `cases.html` |
| News 列表 + 2 篇文章 | `news.html`, `news-1.html`, `news-2.html` |
| 联系 | `contact.html` |
| 搜索（前端搜索） | `search.html` |

辅助文件：`assets/style.css`、`assets/site.js`、`sitemap.xml`、`robots.txt`、`llms.txt`、`docs/README.md`。

## 六个产品（来自 gechometalfabrics.com）

1. **Metal Woven Art Mesh** — 金属编织艺术网（定制铜/黄铜/不锈钢图案，用于特色墙、天花、艺术装置）
2. **Laminated Glass Metal Mesh** — 夹丝玻璃金属网（EVA/PVB 夹层，0.18/0.28 mm 丝径，最大网宽 3,000 mm）
3. **Stainless Steel Rope Mesh** — 不锈钢绳网（304/316，栏杆、动物围栏、防坠网）
4. **Architectural Woven Wire Mesh** — 建筑编织金属网（平纹/斜纹/荷兰编织，立面、遮阳、天花）
5. **Metal Coil Drapery** — 金属网帘（螺旋环扣，隔断与天花装饰）
6. **Spiral Weave Mesh** — 螺旋编织网（细腻纹理，立面与室内装饰）

## 样式说明

还原参考站点的 "oriental" 主题：深色页头 + 玉青色强调色（`#009e8c`）、墨色双线框英雄区/正文框、卡片双线画框、dashed 分隔线、黑色页脚，响应式移动端菜单。CSS 基于参考站公开样式整理并做了图片门类适配。

## 部署步骤

网站根目录就是本文件夹（`github-pages-site`），仓库根需与它一致：

**方式 A：网页上传**
1. GitHub → **+ → New repository**，仓库名填 `decormesh.github.io`，选 **Public**，不要勾选初始化选项
2. 仓库里 **Add file → Upload files**，把本文件夹**里面的全部内容**（`index.html`、`about.html`、`category-*.html`、`product-*.html`、`faq*.html`、`news*.html`、`cases.html`、`contact.html`、`search.html`、`products.html`、`assets/`、`images/`、`docs/` 等）拖进去提交

**方式 A 补充**：如果仓库已存在（比如之前建过 `decormesh.github.io`），直接在 **Add file → Upload files** 里把本文件夹的内容拖进去即可覆盖上传。

**方式 B：命令行**
```bash
cd github-pages-site
git init
git add .
git commit -m "Gecho Metal Fabrics GEO independent site"
git branch -M main
git remote add origin https://github.com/decormesh/decormesh.github.io.git
git push -u origin main
```

**方式 C：GitHub Desktop（有图形界面，最省事）**
1. 安装 GitHub Desktop，登录你的 `decormesh` 账号
2. File → Add local repository → 选本文件夹
3. 点 **Publish repository**，仓库名填 `decormesh.github.io`，不要勾 Keep this code private，确认发布
4. 之后每次更新：把改动的文件复制进去，写一句 Summary，点 **Commit to main → Push origin**

第 3 步（两种方式都需要）：仓库 **Settings → Pages → Source: Deploy from a branch → Branch: main / (root) → Save**
4. 等 1–2 分钟，访问 `https://decormesh.github.io/`

> 仓库名必须是 `decormesh.github.io`，站点才会发布在 `https://decormesh.github.io/` 根路径（所有 canonical、sitemap、OG 链接都已按该域名生成）。

## 上线前后可改的地方

- `contact.html`：电话 / 邮箱 / 地址（当前取自 gechometalfabrics.com 公开信息）
- `news-*.html`：可换成真实公司新闻
- `cases.html`：案例文案目前是通用应用场景，建议换成真实项目
- 产品图片来自 gechometalfabrics.com 产品页，压缩裁切后存于 `images/`
- 页面头/页脚在各 HTML 中重复，改导航时需批量替换（或告诉我统一改）

## 提示

- 这是静态展示站，没有后台数据库；更新内容 = 改对应 HTML 后重新上传/提交，Pages 1–2 分钟自动更新。
- `llms.txt` 与 `docs/README.md` 已为 AI 爬虫和 GEO 场景准备好可读索引。

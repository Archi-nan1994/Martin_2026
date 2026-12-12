# 云犀设计（parametric-design.cn）旧站静态存档

存档时间：2026-12-12
来源：http://www.parametric-design.cn/（阿里云·速成美站，站点 ID 10235985）

## 内容

| 文件 | 原路径 | 说明 |
| --- | --- | --- |
| index.html | / | 首页（云犀设计工作室介绍、科研成果、课程体系） |
| sy.html | /sy | 首页副本（同 index，站点导航里的「首页」） |
| aiszjz.html | /aiszjz | AI 数字建筑 |
| ghcshsj.html | /ghcshsj | GH 参数化设计 |
| jzkyzt.html | /jzkyzt | 建筑科研专题 |
| jzkyrm.html | /jzkyrm | 建筑科研 1V1 辅导 |

- `assets/` 下是全部 CSS、字体、图片（共 100+ 个文件，约 86 MB），已全部本地化，断网也能正常显示。
- 页面为渲染后的 DOM 快照，已去掉速成美站的框架脚本，纯静态，可直接丢到 GitHub Pages / Gitee Pages / 任何静态托管。

## 已知差异

- 页面顶部的 Banner 是视频（原站用阿里云播放器），存档保留了封面首帧，视频本身不包含。
- 「了解更多」按钮指向的 PDF 已一并抓取到 `assets/www.parametric-design.cn/filedownload/`。
- 导航下拉菜单、轮播自动播放等交互依赖原站 JS，存档中不再生效（内容与版式完整）。

## 部署到 GitHub Pages

1. 新建仓库（Public），把本目录所有文件推到默认分支根目录。
2. Settings → Pages → Source 选 `Deploy from a branch`，分支 `main`、目录 `/ (root)`。
3. 等 1–2 分钟，访问 `https://<用户名>.github.io/<仓库名>/`。
4. 若绑定自定义域名，注意本存档的链接都是相对路径，可放在任意子路径下运行。
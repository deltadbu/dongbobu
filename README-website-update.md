# 网站专栏整合更新：Classics 与 Martine

仓库：deltadbu/dongbobu（main 分支）。

本包含上一次 classics 更新及本次 Martine 更新，一次解压即可。只将文件解压到**现有仓库根目录**，不要用本包替换整个仓库。

- 首页 index.html、zh.html 已更新。
- classics/ 保留三个经典系列的 HTML、PDF 和全部资料。
- Martine/ 包含中英文专栏目录、两集各自中英文 HTML/PDF、所有原配图及第二集 MP4 动画。
- books/ 只包含四个旧 HTML 的跳转页，原有 books/ 中 PDF、LOA.pdf、图像及视频均保留，旧 PDF 直链依旧有效。
- sitemap.xml 将旧绘本 HTML URL 替换为 Martine/ 内的新 canonical URL，新增两个专栏目录。
- 新目录使用现有仓库的大小写：Martine/（首字母大写）。

本包基于公开仓库当时的根文件版本和所有原绘本文件校验值生成。如果主页随后有其他更新，先合并新的栏目修改。

示例（从您已经存在的仓库目录操作）：

    git pull --ff-only
    unzip -o /path/to/website-series-update.zip -d .
    git add index.html zh.html sitemap.xml classics/ Martine/ books/pearl-01.html books/pearl-01-en.html books/pearl-02.html books/pearl-02-en.html
    git diff --cached --stat
    git commit -m "Organize Classics and Martine series"
    git push origin main


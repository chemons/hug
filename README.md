# 有一个拥抱，正在寄往你那里

双击 index.html 可离线预览。也可以在上一级目录运行 `python -m http.server 8000`，打开 http://localhost:8000/love-hug/ 。

## 编辑

用 UTF-8 打开 index.html，搜索原句直接修改。五个 template 依次对应四幕和成功画面，第二幕三条留言在 notes 数组里，<br> 表示换行。刷新后从头开始。

## 图片

两张 PNG 均由用户提供，原文件为 assetsmiffymiffy.png 和 assetshello-kittyhello-kitty.png，已原样复制到 assets/miffy/miffy.png 和 assets/hello-kitty/hello-kitty.png。公开发布授权未核实。旧 SVG 未使用。替换时保留路径和大小写，透明图请移除 index.html 中两条包含 clip-path 的样式，白底新图需重新调整裁剪轮廓。信封和爱心为内嵌 SVG。
## 免费发布

1. 登录 GitHub，创建名为 love-hug 的 Public 仓库。免费公开部署意味着任何人都可能看到网页和源码，请先确认愿意公开。
2. 选择 uploading an existing file 或 Add file → Upload files。解压后把 index.html、README.md 和整个 assets 文件夹一起拖入，提交到 main。不要只上传压缩包。确认仓库根目录直接可见 index.html，逐层打开两个图片目录核对文件名和大小写。
3. Settings → Pages → Build and deployment → Deploy from a branch，选 main 和 / (root)，保存。等 Actions 部署成功，从 Pages 的 Visit site 复制 https://用户名.github.io/love-hug/ ，可用时勾选 Enforce HTTPS。
4. 在站点网址后分别追加 assets/miffy/miffy.png 与 assets/hello-kitty/hello-kitty.png，确认能直接看到图片。换图后按 pictures 的实际路径检查。若 404，检查分支、目录层级、大小写和扩展名，路径前不要添加斜杠。重新提交并等待部署完成。
5. 用 iPhone Safari 和微信聊天内链接各打开一次，检查安全区和底部按钮。乱序点亮三颗心，连续抱两次，分别走完两个结尾，检查再看一遍后状态清空。开启系统减弱动态效果再测一遍。Android Chrome 同样验证。微信若有旧缓存可在网址末尾加 ?v=3。


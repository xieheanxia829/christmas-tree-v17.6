# christmas-tree-v17.6 · 手势交互 3D 圣诞树

在线体验（GitHub Pages，建议 Chrome / Edge）：https://xieheanxia829.github.io/christmas-tree-v17.6/

## 这是什么

基于 Three.js 0.160 与 MediaPipe tasks-vision 0.10.3 的粒子圣诞树（Grand Luxury Tree v17.6.5），单文件 `index.html` 运行：粒子树、螺旋灯串、五角星顶饰、雪花与发光祝福文字，侧栏可调密度、雪花、字体与背景音乐。

## 怎么玩

- 鼠标：拖拽画面旋转圣诞树；右侧/左侧面板调粒子密度、雪花数量、祝福文字与字体。
- 键盘：`空格` 聚合 / `Z` 散开 / `X` 拍照；方向键微调旋转。
- 手势（需摄像头）：捏合可拖动圣诞树，挥手/握拳切换形态，手离镜头 20–30cm、光线充足、手部略倾斜效果最好。
- 浏览器不给摄像头权限时自动降级为键盘 + 鼠标模式。

## 关于网络

- 手势模型已放进仓库（`hand_landmarker.task`），页面通过 jsDelivr 镜像加载，不再走 Google 服务器，国内网络也能识别手势。
- Three.js 与 MediaPipe 运行时仍走 jsDelivr CDN；Google Fonts 被墙时自动回落到系统字体，不影响功能。

## 来源

代码由飞书文档《12.13号圣诞树代码🎄V17.6版本》整理并修复（原文档导出时丢了 5 处换行，会导致整段脚本语法错误），另做了照片色调映射修复（v17.6.5-c）。

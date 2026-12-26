# 平抛运动 · 互动讲义（高中物理）

课堂用网页版互动讲义，iPad + Apple Pencil 使用，无平台水印。

- 在线地址：https://moxiaoxxx.github.io/
- 主屏图标：assets/icon180.png
- index.html 是本机母版 `D:\claude working\物理\互动讲义WebApp\平抛运动_互动讲义.html` 的发布副本；改动请改本机母版后重新发布，不要直接改这里。

## 在 iPad 上使用

1. Safari 打开 https://moxiaoxxx.github.io/
2. 点「分享」→「添加到主屏幕」，之后从主屏图标全屏打开即可上课。
3. 手写笔迹存在 Safari 本地（localStorage，按域名隔离），清除网站数据会清掉笔迹。

## 更新方式

改完本机母版后，在 `D:\claude working\物理\互动讲义WebApp\` 运行 `powershell -File .\publish_github.ps1`（等价于把母版复制成 index.html 推到本仓库 main 分支），约半分钟后 Pages 自动重新发布。

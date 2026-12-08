# Grand Luxury Tree v17.6.5 · 3D 手势圣诞树

纯单文件 `index.html`（Three.js + MediaPipe Hands），打开即可看，鼠标拖动旋转、滚轮缩放，空格聚合 / Z 散开 / X 抓照片，手势需要摄像头。

在线：https://guiminkai.github.io/grand-tree/

## 来源与改动

- 原始代码：https://github.com/Hwescon/christmas-tree-v17.6 （Grand Luxury Tree v17.6.5，署名为原作者，见其 README）
- 本仓库只做了一处改动：把依赖的 `https://cdn.jsdelivr.net` 换成 `https://fastly.jsdelivr.net`。原因是 `cdn.jsdelivr.net` 在国内多数网络下 TLS 握手失败，页面会一直停在 SYSTEM INITIALIZING，换镜像后实测可正常加载。

## 依赖

- three@0.160.0、@mediapipe/tasks-vision@0.10.3（jsDelivr 镜像）
- hand_landmarker 模型（storage.googleapis.com）
- Google Fonts

外网不通时页面会卡在初始化界面，属正常现象，不是代码报错。
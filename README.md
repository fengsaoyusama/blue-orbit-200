# 蓝星航站 · BLUE ORBIT

[进入三维展厅](https://fengsaoyusama.github.io/blue-orbit-200/)　·　[观看一分钟概念片](https://fengsaoyusama.github.io/blue-orbit-200/#film)

![蓝星航站入口](cover.jpg)

这是一个面向青少年的航空航天科普互动中心概念设计。展厅按 12.5 米 × 16 米、净高 4.5 米设想，以悬浮地球为中心，连接飞行实验室、轨道舷窗和月面科考区。展项用三维模型示意，尺寸仅供体验空间关系。

## 漫游

- 点击「自动漫游」浏览全馆，或在下拉菜单选择展区。
- 电脑可用 W、A、S、D 行走，拖动鼠标环顾。左右方向键转身，上下方向键进退。
- 手机可滑动环顾，点地面前进，或按住方向按钮连续移动。推荐横屏观看。

使用支持 WebGL 的浏览器打开 `index.html` 即可。三维场景、贴图和脚本随页面载入。点击右上角「看短片」可在展厅中观看 60 秒概念片。离线观看时将 `blue-orbit.mp4` 和网页保存在同一文件夹。

在线默认播放约 5 MB 的流畅版，播放器左上角可以切换到 1080p 高清版。

## 素材与技术

- 地球表面来自 Reto Stöckli（NASA/GSFC）的 [Blue Marble](https://science.nasa.gov/svs/blue-marble-a-seamless-image-mosaic-of-the-earth-wms/)。
- 云层采用 [Three.js 示例纹理](https://github.com/mrdoob/three.js/blob/r160/examples/textures/planets/earth_clouds_1024.png)。
- 展厅由 Three.js r160 实时渲染，许可见 [THREE-LICENSE.txt](THREE-LICENSE.txt)。舷窗及展墙背景由 AI 生成，用于概念展示。


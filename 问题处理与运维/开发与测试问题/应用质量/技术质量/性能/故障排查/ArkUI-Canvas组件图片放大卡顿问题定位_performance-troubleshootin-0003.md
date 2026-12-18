# ArkUI-Canvas组件图片放大卡顿问题定位

## 问题现象

在浏览图片时，双击图片放大，放大过程中明显感到卡顿不流畅。

## 定位过程

1. 复现问题，找到发生卡顿的问题页面，使用ArkUI Inspector抓取当前页面的组件结构，发现应用使用Canvas组件绘制当前页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/AsC56S_DS9GXWSoXIVSa2g/zh-cn_image_0000002762688108.png?HW-CC-KV=V1&HW-CC-Date=20261218T030521Z&HW-CC-Expire=31536000000&HW-CC-Sign=C1D05650B69317742794D4BE9D32279D342332C0CAE5AF8A6E68DB716E9377F4 "点击放大")

2. 使用DevEco Profiler中的Frame模板抓取整个复现流程的Trace，由于是双击后放大图片，在应用包名泳道搜索关键字H:DispatchTouchEvent找到第二个type=1的Trace点，此时为双击事件识别成功，可作为问题分析的起点。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/e6wumC8ATIa0jOqxridv4A/zh-cn_image_0000002762848058.png?HW-CC-KV=V1&HW-CC-Date=20261218T030521Z&HW-CC-Expire=31536000000&HW-CC-Sign=666F3CAD0B94621931D7EB140DA2FBD6BEA92138CC7DCA236AC526AB1B4F007B "点击放大")

3. 查看render_service进程中的H:PreferredFrameRate，鼠标悬停可查看此时屏幕刷新率为90Hz。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/hYtDPUC2RTSgpKyXmeEcFQ/zh-cn_image_0000002792206921.png?HW-CC-KV=V1&HW-CC-Date=20261218T030521Z&HW-CC-Expire=31536000000&HW-CC-Sign=5CB72B50995836577D220AA5F69AAAD8B9633F969FE8AB10CAD6BE53AB7CC3F0 "点击放大")

4. 应用发生卡顿的页面是用[Canvas](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-components-canvas-canvas)组件绘制的，因此搜索关键字H:FrameNode[Canvas][id:xxx]::RenderTask，发现应用侧渲染Canvas组件周期为100ms，换算成刷新率仅为10Hz，远低于当前屏幕刷新率90Hz，因此使用体验非常卡顿。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/yYsNTztsTam2_53g7-BHiA/zh-cn_image_0000002762848074.png?HW-CC-KV=V1&HW-CC-Date=20261218T030521Z&HW-CC-Expire=31536000000&HW-CC-Sign=661F323B653BC69947FCB0C0E977C46DAFE17EF5DE9F7973EAA3F021BE59097C "点击放大")

## 分析结论

双击放大图片时，应用组件渲染的频率过低，远小于屏幕刷新率，导致放大过程异常卡顿丢帧问题。

## 修改建议

GPU并行计算能力优于CPU，更适用于绘制图片，建议应用侧参考[GPU后端Canvas的创建与显示](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/canvas-get-result-draw-c#gpu后端canvas的创建与显示)创建GPU后端Canvas，提高绘制性能，减少卡顿。


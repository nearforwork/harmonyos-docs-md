# ArkUI-Canvas组件图片放大卡顿问题定位

## 问题现象

在浏览图片时，双击图片放大，放大过程中明显感到卡顿不流畅。

## 定位过程

1. 复现问题，找到发生卡顿的问题页面，使用ArkUI Inspector抓取当前页面的组件结构，发现应用使用Canvas组件绘制当前页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/AsC56S_DS9GXWSoXIVSa2g/zh-cn_image_0000002762688108.png?HW-CC-KV=V1&HW-CC-Date=20261211T092735Z&HW-CC-Expire=31536000000&HW-CC-Sign=C3E1A75CCAF32077841783C2878B8C1E2C856F721EA51630BAD1C49DEA874841 "点击放大")

2. 使用DevEco Profiler中的Frame模板抓取整个复现流程的Trace，由于是双击后放大图片，在应用包名泳道搜索关键字H:DispatchTouchEvent找到第二个type=1的Trace点，此时为双击事件识别成功，可作为问题分析的起点。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/e6wumC8ATIa0jOqxridv4A/zh-cn_image_0000002762848058.png?HW-CC-KV=V1&HW-CC-Date=20261211T092735Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F50440D8495CECA9519982B3C176D3897491C0D7A34B3767D5F47798CBDFBEA "点击放大")

3. 查看render_service进程中的H:PreferredFrameRate，鼠标悬停可查看此时屏幕刷新率为90Hz。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/hYtDPUC2RTSgpKyXmeEcFQ/zh-cn_image_0000002792206921.png?HW-CC-KV=V1&HW-CC-Date=20261211T092735Z&HW-CC-Expire=31536000000&HW-CC-Sign=72D67A38ABD4C84BB5E383883F9CC31B1F21D70B976B5CECD1E5313C2A094007 "点击放大")

4. 应用发生卡顿的页面是用[Canvas](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-components-canvas-canvas)组件绘制的，因此搜索关键字H:FrameNode[Canvas][id:xxx]::RenderTask，发现应用侧渲染Canvas组件周期为100ms，换算成刷新率仅为10Hz，远低于当前屏幕刷新率90Hz，因此使用体验非常卡顿。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/yYsNTztsTam2_53g7-BHiA/zh-cn_image_0000002762848074.png?HW-CC-KV=V1&HW-CC-Date=20261211T092735Z&HW-CC-Expire=31536000000&HW-CC-Sign=26B079E90BF667B3B2ECDEDBB4356925684263E359D230BA5CFEBFB897B9A414 "点击放大")

## 分析结论

双击放大图片时，应用组件渲染的频率过低，远小于屏幕刷新率，导致放大过程异常卡顿丢帧问题。

## 修改建议

GPU并行计算能力优于CPU，更适用于绘制图片，建议应用侧参考[GPU后端Canvas的创建与显示](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/canvas-get-result-draw-c#gpu后端canvas的创建与显示)创建GPU后端Canvas，提高绘制性能，减少卡顿。


# 应用首次启动，隐私政策内容加载延迟

## 问题现象

首次打开应用，隐私政策内容加载慢，空白了一段时间后才显示。

## 背景知识

* ArkUI Inspector: ArkUI Inspector是DevEco Studio提供的[布局分析](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-arkui-inspector)工具，可用于查看应用在真机上的UI显示效果，能够快速分析定位状态变量、组件嵌套层次、UI界面布局存在的问题等。

* DevTools: Web组件支持使用DevTools工具调试前端页面。DevTools是一个Web前端开发调试工具，提供了电脑上调试移动设备前端页面的能力。开发者通过[setWebDebuggingAccess](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-webview-webviewcontroller#setwebdebuggingaccess)接口开启Web组件前端页面调试能力，利用DevTools工具可以在电脑上调试移动设备上的前端网页，设备需为4.1.0及以上版本。更多详细内容可参阅[使用DevTools工具调试前端页面](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/web-debugging-with-devtools)。

* DevEco Profiler Launch分析： [冷启动分析：Launch分析](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-launch-overview)是DevEco Profiler工具提供的冷启动场景性能分析能力，可以拆解应用冷启动过程，抓取不同阶段的耗时数据，帮助开发者快速分析启动过程的耗时瓶颈，识别出导致启动缓慢的原因。

* Web加载相关的Trace关键字:

  |描述|线程|Trace关键字|
  |:------------|:--------------|:---------------------------------------------------|
  |应用收到手指离开屏幕的事件|应用主线程|H:DispatchTouchEvent xxx type=1|
  |web组件创建|应用主线程|H:NWebImpl | CreateNWeb|
  |加载url|应用主线程|H:NavigationControllerImpl::LoadURLWithParams | url=|
  |开始加载网页|应用包名:render|H:NavigationBodyLoader::StartLoadingBody|
  |网页加载完成|应用包名:render|H:RenderFrameImpl::didStopLoading|
  |渲染输出|CompositorGpuTh|SkiaOutputSurfaceImplOnGpu::SwapBuffers|

## 问题定位

1. 使用ArkUI Inspector获取应用启动时隐私政策页面组件布局，可知隐私政策内容为Web页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/afaZDtx5R6-6fMjox3U3YA/zh-cn_image_0000002658914385.png?HW-CC-KV=V1&HW-CC-Date=20261211T092735Z&HW-CC-Expire=31536000000&HW-CC-Sign=96B7606F53A4E228CDC9508CD5BA43B2277F61A9C5DDA32CA3EAE32B540CBB52 "单击放大")

2. 通过DevTools工具获取隐私政策页面url。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/48DHBN_BR86Hkhrr4rrZlw/zh-cn_image_0000002658794427.png?HW-CC-KV=V1&HW-CC-Date=20261211T092735Z&HW-CC-Expire=31536000000&HW-CC-Sign=39630B0501B50F02B3AC0E826BCC227065645497BBE0D6E34C91D35BD677310C "单击放大")

3. 使用DevEco Profiler Launch分析，抓取应用启动过程Trace。
   * 搜索关键字H:NWebImpl | CreateNWeb找到Web组件创建的时间点4.874s。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0b/v3/OYFOm9gUQ7ydT3nOID1eCA/zh-cn_image_0000002628555066.png?HW-CC-KV=V1&HW-CC-Date=20261211T092735Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F0E0FA418D6E49E15F492D61704A36D9AF771EBF39D4C1FA9931F8F628A3E55 "单击放大")

   * 搜索关键字H:NavigationControllerImpl::LoadURLWithParams | url=www.***.com找到应用开始加载url的时间点4.900s。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/Z0CCfkIpQ6iwJkHMbXQhuA/zh-cn_image_0000002628395160.png?HW-CC-KV=V1&HW-CC-Date=20261211T092735Z&HW-CC-Expire=31536000000&HW-CC-Sign=A88B01FE4F8BB81ECDA4A36C0E40B73A83A6E7C73D2326170F179CD048CE3731 "单击放大")

   * 搜索关键字H:NavigationBodyLoader::StartLoadingBody | url=www.***.com找到应用开始加载网页的时间点6.232s。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/RuHpXnOpQ_CM3BboNu3qxw/zh-cn_image_0000002658914389.png?HW-CC-KV=V1&HW-CC-Date=20261211T092735Z&HW-CC-Expire=31536000000&HW-CC-Sign=3F1C8404D6CFDD5117D933FD9F3C461C038A906809BA9C6A34D1985A94BE7B1C "单击放大")

   * 搜索关键字H:RenderFrameImpl::didStopLoading找到网页加载完成的时间点6.380s。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/05N1AvmeRbyx-ppQ9cVcNw/zh-cn_image_0000002658794431.png?HW-CC-KV=V1&HW-CC-Date=20261211T092735Z&HW-CC-Expire=31536000000&HW-CC-Sign=2816ECDA6D1BDF16784927558A82FBC114BE7CCC77A5F25199737B1DC0FE4CB3 "单击放大")

   * 搜索关键字：网页加载完成后的第一个SkiaOutputSurfaceImplOnGpu::SwapBuffers找到开始显示网页的时间点6.409s。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/-2F5ev_pQkCu-v7ebvVl1g/zh-cn_image_0000002628555068.png?HW-CC-KV=V1&HW-CC-Date=20261211T092735Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D5B24BD44B75E9D10BB51EF2907FF065BF611D4A7746B8741DC198AA62C582F "单击放大")

4. 计算各阶段耗时并分析耗时过长的部分。
   * 导航流程耗时： H:NavigationControllerImpl::LoadURLWithParams到H:NavigationBodyLoader::StartLoadingBody耗时，表示通过url找到网页过程耗时较多，可通过预连接优化。

   * html解析、子资源下载到页面加载完成耗时： H:NavigationBodyLoader::StartLoadingBody到H:RenderFrameImpl::didStopLoading耗时，与网页有关，可使用DevTools分析网页侧性能。可以看到性能选项中的网络部分存在一个长时间网络请求，点击请求，在下方摘要中显示内容下载耗时477ms，导致页面显示延迟。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/GwioMl5VTkOxFdkGtorPsA/zh-cn_image_0000002628395162.png?HW-CC-KV=V1&HW-CC-Date=20261211T092735Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A69E27EC2F45193303455281F25DE02D2057DFD5B29B40A74737353D539AA38 "单击放大")

## 分析结论

1. 页面路由导航时间较长。
2. html解析、子资源下载到页面加载完成耗时较长。

## 修改建议

1. 针对页面路由导航耗时，可以使用[预解析和预连接优化](https://developer.huawei.com/consumer/cn/doc/doccenter-app-quality/bpta-web-develop-optimization#预解析和预连接优化)。
2. 针对html解析、子资源下载到页面完成加载耗时，可以通过[预下载优化](https://developer.huawei.com/consumer/cn/doc/doccenter-app-quality/bpta-web-develop-optimization#预下载优化)提前下载页面所需的资源。


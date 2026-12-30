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

1. 使用ArkUI Inspector获取应用启动时隐私政策页面组件布局，可知隐私政策内容为Web页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/afaZDtx5R6-6fMjox3U3YA/zh-cn_image_0000002658914385.png?HW-CC-KV=V1&HW-CC-Date=20261230T011906Z&HW-CC-Expire=31536000000&HW-CC-Sign=AB3F5F66B6A897D53C765EECB1DC8718AC48FE8DEF0C6E3C8180C248125E5C5C "单击放大")

2. 通过DevTools工具获取隐私政策页面url。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/48DHBN_BR86Hkhrr4rrZlw/zh-cn_image_0000002658794427.png?HW-CC-KV=V1&HW-CC-Date=20261230T011906Z&HW-CC-Expire=31536000000&HW-CC-Sign=B55634E2880CC44192D65DFBCE25AFE0AB89249E2D657A258F62D530C42A1FA8 "单击放大")

3. 使用DevEco Profiler Launch分析，抓取应用启动过程Trace。
   * 搜索关键字H:NWebImpl | CreateNWeb找到Web组件创建的时间点4.874s。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0b/v3/OYFOm9gUQ7ydT3nOID1eCA/zh-cn_image_0000002628555066.png?HW-CC-KV=V1&HW-CC-Date=20261230T011906Z&HW-CC-Expire=31536000000&HW-CC-Sign=CBD0B8303E1D4AC58F7B4EE5B0C22E7CC11BFD20B0B98EB0F110FADCAA9B4F9C "单击放大")

   * 搜索关键字H:NavigationControllerImpl::LoadURLWithParams | url=www.***.com找到应用开始加载url的时间点4.900s。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/Z0CCfkIpQ6iwJkHMbXQhuA/zh-cn_image_0000002628395160.png?HW-CC-KV=V1&HW-CC-Date=20261230T011906Z&HW-CC-Expire=31536000000&HW-CC-Sign=0359E0F09CD2F10AB78F1135DC5F00740040EC1538BAA44C74FCB7F9887DC836 "单击放大")

   * 搜索关键字H:NavigationBodyLoader::StartLoadingBody | url=www.***.com找到应用开始加载网页的时间点6.232s。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/RuHpXnOpQ_CM3BboNu3qxw/zh-cn_image_0000002658914389.png?HW-CC-KV=V1&HW-CC-Date=20261230T011906Z&HW-CC-Expire=31536000000&HW-CC-Sign=7BBB0AF292C2710AF0AC8178B0907250751720F652D4698F311ABF2798F1FB79 "单击放大")

   * 搜索关键字H:RenderFrameImpl::didStopLoading找到网页加载完成的时间点6.380s。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/05N1AvmeRbyx-ppQ9cVcNw/zh-cn_image_0000002658794431.png?HW-CC-KV=V1&HW-CC-Date=20261230T011906Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C56A75FDB84FA3E9B975E3B926F4B097D521544C6EB8A3C47740414E0712AF5 "单击放大")

   * 搜索关键字：网页加载完成后的第一个SkiaOutputSurfaceImplOnGpu::SwapBuffers找到开始显示网页的时间点6.409s。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/-2F5ev_pQkCu-v7ebvVl1g/zh-cn_image_0000002628555068.png?HW-CC-KV=V1&HW-CC-Date=20261230T011906Z&HW-CC-Expire=31536000000&HW-CC-Sign=C927480274BEAE8FBA3A7278C7EF037F298BAAC16E6E708F56FBD311EEF61EDE "单击放大")

4. 计算各阶段耗时并分析耗时过长的部分。
   * 导航流程耗时： H:NavigationControllerImpl::LoadURLWithParams到H:NavigationBodyLoader::StartLoadingBody耗时，表示通过url找到网页过程耗时较多，可通过预连接优化。

   * html解析、子资源下载到页面加载完成耗时： H:NavigationBodyLoader::StartLoadingBody到H:RenderFrameImpl::didStopLoading耗时，与网页有关，可使用DevTools分析网页侧性能。可以看到性能选项中的网络部分存在一个长时间网络请求，点击请求，在下方摘要中显示内容下载耗时477ms，导致页面显示延迟。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/GwioMl5VTkOxFdkGtorPsA/zh-cn_image_0000002628395162.png?HW-CC-KV=V1&HW-CC-Date=20261230T011906Z&HW-CC-Expire=31536000000&HW-CC-Sign=E5F98AFCBED05E751A84429623B502BE48B9728A85BB73B7E5855E3447A22C9C "单击放大")

## 分析结论

1. 页面路由导航时间较长。
2. html解析、子资源下载到页面加载完成耗时较长。

## 修改建议

1. 针对页面路由导航耗时，可以使用[预解析和预连接优化](https://developer.huawei.com/consumer/cn/doc/doccenter-app-quality/bpta-web-develop-optimization#预解析和预连接优化)。
2. 针对html解析、子资源下载到页面完成加载耗时，可以通过[预下载优化](https://developer.huawei.com/consumer/cn/doc/doccenter-app-quality/bpta-web-develop-optimization#预下载优化)提前下载页面所需的资源。


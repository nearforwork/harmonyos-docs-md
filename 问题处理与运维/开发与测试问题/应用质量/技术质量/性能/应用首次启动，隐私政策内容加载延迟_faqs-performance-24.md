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

1. 使用ArkUI Inspector获取应用启动时隐私政策页面组件布局，可知隐私政策内容为Web页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/vyPutPHxR0ynL86k6aOBWg/zh-cn_image_0000002658914385.png?HW-CC-KV=V1&HW-CC-Date=20261125T081907Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B713701B781B4B6734D21589063E255DC4837F63A0F2C1A8E3737EAA147A5D0 "点击放大")

2. 通过DevTools工具获取隐私政策页面url。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/Br_wAL-BRryGMquSSGz5VQ/zh-cn_image_0000002658794427.png?HW-CC-KV=V1&HW-CC-Date=20261125T081907Z&HW-CC-Expire=31536000000&HW-CC-Sign=603C0BE22F34EC261D5A2CC63782E4B8ACB003992BDF2BAC6B10F6FFACEB8CD1 "点击放大")

3. 使用DevEco Profiler Launch分析，抓取应用启动过程Trace。
   * 搜索关键字H:NWebImpl | CreateNWeb找到Web组件创建的时间点4.874s。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/5lAi6jBcS1-VtEurWbOIQQ/zh-cn_image_0000002628555066.png?HW-CC-KV=V1&HW-CC-Date=20261125T081907Z&HW-CC-Expire=31536000000&HW-CC-Sign=67287E09594B4D56C4AA8842C1D2CE3638809693B1C049D974367BC8B3882BC1 "点击放大")

   * 搜索关键字H:NavigationControllerImpl::LoadURLWithParams | url=www.***.com找到应用开始加载url的时间点4.900s。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/KFpEYIbDRxWft8zyFThXBg/zh-cn_image_0000002628395160.png?HW-CC-KV=V1&HW-CC-Date=20261125T081907Z&HW-CC-Expire=31536000000&HW-CC-Sign=560EFB77E02FDD0A61C0195E2FDE2196E6B4805EBC882364E9DAEDDB08D5343D "点击放大")

   * 搜索关键字H:NavigationBodyLoader::StartLoadingBody | url=www.***.com找到应用开始加载网页的时间点6.232s。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/_mDo9WK0TDGWDE3N98J_SQ/zh-cn_image_0000002658914389.png?HW-CC-KV=V1&HW-CC-Date=20261125T081907Z&HW-CC-Expire=31536000000&HW-CC-Sign=5C5F7DC1EB2718FDE528DA77121157022895B338A67AF2C3C12A9CB35D624EAA "点击放大")

   * 搜索关键字H:RenderFrameImpl::didStopLoading找到网页加载完成的时间点6.380s。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/04/v3/rWn_vRXTQ7OTwze88P86xw/zh-cn_image_0000002658794431.png?HW-CC-KV=V1&HW-CC-Date=20261125T081907Z&HW-CC-Expire=31536000000&HW-CC-Sign=137FCECA1F138AEAB00611F699E78BC1DAA5784DECECDE49D99C4F0F4E4E9B1F "点击放大")

   * 搜索关键字：网页加载完成后的第一个SkiaOutputSurfaceImplOnGpu::SwapBuffers找到开始显示网页的时间点6.409s。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/ueGLZkR8SCOmeIFYIHryJg/zh-cn_image_0000002628555068.png?HW-CC-KV=V1&HW-CC-Date=20261125T081907Z&HW-CC-Expire=31536000000&HW-CC-Sign=A020EBF1691BDBFCEDEC2AF76FD6EABDCA4111C8E7367F6AAC5D09AA88E6E0CC "点击放大")

4. 计算各阶段耗时并分析耗时过长的部分。
   * 导航流程耗时： H:NavigationControllerImpl::LoadURLWithParams到H:NavigationBodyLoader::StartLoadingBody耗时，表示通过url找到网页过程耗时较多，可通过预连接优化。

   * html解析、子资源下载到页面加载完成耗时： H:NavigationBodyLoader::StartLoadingBody到H:RenderFrameImpl::didStopLoading耗时，与网页有关，可使用DevTools分析网页侧性能。可以看到性能选项中的网络部分存在一个长时间网络请求，点击请求，在下方摘要中显示内容下载耗时477ms，导致页面显示延迟。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/2LDbZFepSqKlOCJBHOgDtg/zh-cn_image_0000002628395162.png?HW-CC-KV=V1&HW-CC-Date=20261125T081907Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC2BBD7B135717046E9E0EC09372EA1440C38BB541C6C2D9C90FE4056EBC96DB "点击放大")

## 分析结论

1. 页面路由导航时间较长。
2. html解析、子资源下载到页面加载完成耗时较长。

## 修改建议

1. 针对页面路由导航耗时，可以使用[预解析和预连接优化](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-web-develop-optimization#section29621418112311)。
2. 针对html解析、子资源下载到页面完成加载耗时，可以通过[预下载优化](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-web-develop-optimization#section11708113212514)提前下载页面所需的资源。


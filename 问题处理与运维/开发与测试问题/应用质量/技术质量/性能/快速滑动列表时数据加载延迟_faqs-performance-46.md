# 快速滑动列表时数据加载延迟

## 问题现象

在快速滑动列表页时，数据需要等待一段时间才会显示。

## 背景知识

* [DevEco Profiler](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-profiler)：集成在DevEco Studio中的性能调优工具，提供场景化的性能调优功能体验，可以检测应用的性能指标、录制Trace信息，通过分析Trace数据能够发现代码中的性能瓶颈，进而优化性能。
* [@Reusable装饰器](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-reusable)：@Reusable装饰器标记的自定义组件支持视图节点、组件实例和状态上下文的复用，避免重复创建和销毁，提升性能。
* [组件复用](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-component-reuse)：在应用开发时，组件复用是优化UI性能，确保应用流畅的重要手段。合理使用可复用组件，一方面，可以避免频繁创建和销毁对象的过程，减少内存回收的频率；另一方面，复用缓存中的组件可以直接绑定数据进行显示，与创建新视图相比，降低了计算开销，提升了显示效率。

## 问题定位

1. 使用DevEco Profiler的Frame模板抓取应用列表页快速滑动后加载内容的Trace。在应用包名主泳道的H:APP_LIST_FLING泳道找到抛滑过程结束的时间点。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/CZEjI9OeTzK1_44My_RtjA/zh-cn_image_0000002658914517.png?HW-CC-KV=V1&HW-CC-Date=20261218T030521Z&HW-CC-Expire=31536000000&HW-CC-Sign=E58B80BC37CF7E192E212DD23BB5D3FA0281BB375A6D5F61BDD3A3E59CA0FE58 "单击放大")

2. 查看应用包名主泳道发现在结束抛滑过程后存在耗时Trace点。可以明显看到Stack、Scroll、List组件的测量任务耗时较长。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/ZeYgu0UhTPS-SNmh0PdoYA/zh-cn_image_0000002628395286.png?HW-CC-KV=V1&HW-CC-Date=20261218T030521Z&HW-CC-Expire=31536000000&HW-CC-Sign=5809ED4CD79C4B5C22F8FED8A1B1E951257A12D41DF942FD78D4643496528F5E "单击放大")

3. 结合ArkUI Inspector中看到的页面组件结构，可以发现列表中的每一项都是由相同类型的元素和布局构成，列表项组件名为XXXView。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/G9ooYYwKStmF1f8NTmOdsw/zh-cn_image_0000002658794563.png?HW-CC-KV=V1&HW-CC-Date=20261218T030521Z&HW-CC-Expire=31536000000&HW-CC-Sign=6D992E15D4482CE5AB9940A01AEE6BC93F9E7B956A25B3433F4C53387EAE3689 "单击放大")

4. 根据组件名搜索关键字H:CustomNode:BuildRecycle XXXView，可以看到组件复用13次，平均每次复用时耗时7.9ms，耗时较长。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/64sh690gTNagKyuyH9Cr2w/zh-cn_image_0000002628555198.png?HW-CC-KV=V1&HW-CC-Date=20261218T030521Z&HW-CC-Expire=31536000000&HW-CC-Sign=62955C531D656D658BCDE3426FC89EAE483777AA3723414FF248A27677452381 "单击放大")

5. 框选单次复用的Trace，在下方Slices中过滤关键字H:Create，可以看到在此过程中创建了27个子组件。结合ArkUI Inspector查看页面组件结构，组件嵌套层数为17层，且其中包含大量并未在当前页面中展示的节点。因此是页面整体组件嵌套层级复杂且复用组件中节点过多导致绘制耗时。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/XhS2G8g8QY2CX6B423ADIQ/zh-cn_image_0000002658914519.png?HW-CC-KV=V1&HW-CC-Date=20261218T030521Z&HW-CC-Expire=31536000000&HW-CC-Sign=375E9163D7E1E17735E84D2C373287B3DFB4D4AEE969623C8A2427E8C3FD44D5 "单击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/aqva8HruRY-PsPOazdi0zg/zh-cn_image_0000002628395288.png?HW-CC-KV=V1&HW-CC-Date=20261218T030521Z&HW-CC-Expire=31536000000&HW-CC-Sign=B845C4EC3788AA9D756CB2BE5450570DD78BF8DA1257F9B4CE6295A615A83B39 "单击放大")

## 分析结论

页面整体组件嵌套层级复杂且复用组件中节点过多导致绘制耗时。

## 修改建议

* [组件嵌套优化](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-component-nesting-optimization)，避免冗余的嵌套或者使用扁平化布局来优化嵌套层次。
* 参考高负载场景分帧渲染中的[滑动场景](https://developer.huawei.com/consumer/cn/doc/doccenter-app-quality/bpta-dispose-highly-loaded-component-render#滑动场景)，在业务需要一次性加载大量数据时采用分帧渲染，减少卡顿。


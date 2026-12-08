# Web加载完成时延分析

## 概述

Web加载完成时延是从页面请求开始到页面视口内容加载完成的耗时。建议该时长控制在900ms以内，以满足[应用或元服务应用内点击操作完成快](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/performance-delay#section2406192820717)的要求，较低的加载完成时延能让用户感知到页面加载响应及时。本文主要介绍了Web页面的加载流程及关键Trace点、性能分析工具、加载完成时延分析方法、并总结了常见导致加载完成时延过高的原因与解决方案。

## Web加载流程

Web页面加载流程包括Web组件初始化，请求对应的网页资源后解析HTML与CSS文件、执行JS脚本构建出渲染树，同时网络进程会并行下载其他资源，然后系统会根据渲染树进行布局计算，确定每个元素在页面中的大小与位置，通过光栅化将几何信息转化为像素信息最后合成送显，对应泳道图如下图所示。

**图1** Web页面加载泳道图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/EFm0wJYMRdGdDMbZKwQ1xQ/zh-cn_image_0000002829343295.png?HW-CC-KV=V1&HW-CC-Date=20261208T090630Z&HW-CC-Expire=31536000000&HW-CC-Sign=932A11014AD7D38958BB6759B75BFC1FA245C108F02ABA9CBA0899B7413C6DC5)

**表1** Web页面加载关键Trace点

|编号|Web网页加载流程拆解|关键Trace|
|:-|:----------|:----------------------------------------------------------------------------------------------|
|①|点击事件|最后一个DispatchTouchEvent到组件初始化前|
|②|Web组件初始化|H:NWebImpl | CreateNWeb到导航流程前|
|③|导航流程|NavigationControllerImpl::LoadURLWithParams到NavigationBodyLoader::OnStartLoadingResponseBody结束|
|④|DOM&CSSOM解析|CSSParserImpl::parseStyleSheet和ParseHTML解析，扣除HTMLDocumentParser::RunScriptsForPausedTreeBuilder|
|⑤|等待网络资源下载|Render主线程ThrottlingURLLoader::OnReceiveResponse前的空闲|
|⑥|JS编译与执行|EvaluateScript 和 v8.callFunction|
|⑦|绘制|ThreadProxy::BeginMainFrame扣除v8执行|
|⑧|光栅化&合成|从ProxyImpl::NotifyReadyToCommitOnImpl开始到SwapBuffers结束|
|⑨|点击响应结束点|NotifyFrameSwapped，UnloadOldFrame/第一个SkiaOutputSurfaceImplOnGpu::SwapBuffers|
|⑩|完成时延结束|最后一个SkiaOutputSurfaceImplOnGpu::SwapBuffers|

## Web加载性能分析工具

### DevEco Profiler

DevEco Profiler是DevEco Studio提供的场景化调优工具，开发者可通过该工具来确定Web加载完成时延的大小。DevEco Profiler基础使用开发者可参考[DevEco Profiler调优工具简介](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-profiler)，具体如何确定Web加载完成时延请参见[使用Profiler确认加载完成时延](#使用profiler确认加载完成时延)。

### DevTools

DevTools是一个Web前端开发调试工具，提供在电脑上调试移动设备前端页面的功能。开发者可参考以下文档使用DevTools调试工具：[使用DevTools工具调试前端页面](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/web-debugging-with-devtools)。

## Web加载性能分析方法

**图2** Web加载完成时延分析流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/3wHVSbwBTP-3dLqj4mSJZw/zh-cn_image_0000002829303247.jpg?HW-CC-KV=V1&HW-CC-Date=20261208T090630Z&HW-CC-Expire=31536000000&HW-CC-Sign=E1E7B4903C1286BAA6EC6105263A895A36125CDDB5C04D1CC982E7F97F636655)

1. 确定是否存在时延问题。使用DevEco Profiler或录屏工具辅助分析，确认Web组件加载完成时是否存在时延问题。若存在问题，则执行后续分析逻辑。

2. 确认关键性能瓶颈：使用DevTools分析，关注关键泳道及其中的关键性能问题，了解程序的耗时情况。

3. 根据问题点选择合适的优化策略。针对程序的耗时问题，选择合适的优化方法。

4. 查看优化效果。优化后重新抓取Trace，检查加载完成时延是否不超过900毫秒。如果未达成目标，则从其他方向继续优化。

### 使用Profiler确认加载完成时延

1. 使用Profiler抓取Trace，根据场景确定起止点。

   a. 确定Web加载完成时延Trace起点。点击切换到新的Web页面，以DispatchTouchEvent, type=1为起点。Web页面初始化加载以H:NWebImpl | CreateNWeb为起点。该Trace点位于应用主线程泳道内。该泳道负责应用主逻辑、接收多模信号、生成帧、分发子信号等。对应图3中的红色旗标处。

   **图3** Web页面初始化加载起点

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/trnTy5rMS_WTjg9i7jk9VA/zh-cn_image_0000002800943366.png?HW-CC-KV=V1&HW-CC-Date=20261208T090630Z&HW-CC-Expire=31536000000&HW-CC-Sign=0016691D8FACC6FDC5FB4719FEE3A06AB35B54F58674D58F809F2285FBE30B12)

   b. 确定Web加载完成时延Trace结束点。最后一个SkiaOutputSurfaceImplOnGpu::SwapBuffers为终点。该Trace点位于CompositorGpuTh泳道内。该泳道负责GPU光栅化处理，生成信号送图形子系统执行渲染。对应图4的紫色旗标处。

   **图4** Web页面初始化加载终点

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/-gDJNA9KQZK2TSjpGR566Q/zh-cn_image_0000002800783438.png?HW-CC-KV=V1&HW-CC-Date=20261208T090630Z&HW-CC-Expire=31536000000&HW-CC-Sign=E972949067FEEEB5600285F70A71A65CCAA8C08605BD03F91597D7EEA4DA3515)
2. 缩小Trace图，找到起点和终点，选中起点到终点范围内的Trace图，可查看当前Web页面的点击完成时延。如果该区域内加载完成时延超过900毫秒，使用下文介绍的DevTools进行性能分析。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/TC844muRS0KJSq3iWYU46Q/zh-cn_image_0000002829343297.png?HW-CC-KV=V1&HW-CC-Date=20261208T090630Z&HW-CC-Expire=31536000000&HW-CC-Sign=C1617A995DC40A7E0812EEC22D4899AD8A88ECA24924AE2782ACB06DCA750DFC)

### 使用DevTools分析耗时区域

开发者可通过DevTools中的Performance选项卡录制Trace，根据录制后Trace进行分析，分析流程如下。

1. 确认泳道的起止点，起点位于黄虚线处（0ms位置），终点为视口内容完全渲染上屏。

   **图5** 确定泳道起始点

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/CNSt6hq2RsaUPRTRNkCz2w/zh-cn_image_0000002829303249.png?HW-CC-KV=V1&HW-CC-Date=20261208T090630Z&HW-CC-Expire=31536000000&HW-CC-Sign=E973633056A2A2AAF113D3D68F48B86F2173CF0961703BAEDED2A37CB7220955)

   **图6** 确定泳道结束点

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/Awp5ujSSQoO1wodLBwYK8Q/zh-cn_image_0000002800943368.png?HW-CC-KV=V1&HW-CC-Date=20261208T090630Z&HW-CC-Expire=31536000000&HW-CC-Sign=F5FFF52E3E2B4760DE3EACC876D045F3D0F2DF0F4D812F174E01BF5FD9BCA17E)
2. 常用泳道概览。DevTools提供了多个泳道为开发者提供性能分析数据，常用泳道如下图所示。![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/d7o1Fx3ITJa5s2iucaLRDw/zh-cn_image_0000002800783440.png?HW-CC-KV=V1&HW-CC-Date=20261208T090630Z&HW-CC-Expire=31536000000&HW-CC-Sign=C60662EA898D73CA65ADD1544D307163A0995B1D2A6FBFE66DFC40BEF93A8644)

   由于Web加载完成时延主要问题集中在静态资源请求与主线程任务执行，因此，需要重点关注以下泳道。
   * Main（主要）泳道：显示主线程上的任务活动情况，包括脚本执行、样式计算、布局和绘制等。

   * NetWork（网络）泳道：显示页面在加载过程中发出的所有网络请求，帮助开发者分析页面加载性能，找出加载缓慢的资源以便进行优化。

   * Frame（帧）泳道：显示每一帧的渲染情况，包括帧率与渲染时间，可以检测到页面中的卡顿和掉帧现象。

   * Animation（动画）泳道：显示动画的执行情况。

3. 根据Web加载阶段进行分析，查看每个阶段内是否存在对应的常见问题。

### 各阶段异常根因分析及优化方法

以下按照[Web加载流程](#web加载流程)进行区域划分，并梳理了常见问题产生的阶段与对应解决方案。

**DOM&CSSOM解析**（分析Main泳道）

常见问题

1. 页面渲染阻塞，通常由同步JavaScript加载引起。开发者需了解源码，并在代码中采用异步加载或延迟加载JavaScript脚本。

2. CSS文件加载缓慢会导致内容无样式或页面闪烁。页面渲染时，表现为先无样式再缓慢显示样式，或页面内容快速且不稳定地变化。常见的解决方案包括：将CSS内嵌到HTML以减少外部CSS请求数量，压缩CSS文件，使用CDN加速加载，以及使用缓存。

3. 除以上针对特殊问题的优化方案外，还有其他通用优化方案，如[预渲染优化](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-web-develop-optimization#预渲染优化)、[同层渲染](https://developer.huawei.com/consumer/cn/doc/doccenter-capabilities/web-same-layer)等。

**网络资源下载**（分析NetWork泳道）

常见问题

1. 某些网络请求会阻塞UI渲染，导致关键资源加载缓慢。业务侧需根据页面显示需求，分析并优化影响页面加载时延的关键请求，例如使用CDN、[预取POST请求优化](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-web-develop-optimization#预取post请求优化)等。

   **图7** 网络请求阻塞UI渲染示意Trace图

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/NJp86DSGTtOEiSqgZXe7NQ/zh-cn_image_0000002829343299.png?HW-CC-KV=V1&HW-CC-Date=20261208T090630Z&HW-CC-Expire=31536000000&HW-CC-Sign=7FE85588632EF0D4491732028067E2B489EFD7542BB33FF898D42858EA4B0EDB)
2. 网络请求过多、服务器响应慢、无强依赖关系接口串行请求。此时的优化方案如下：

   a. 懒加载，减少文件大小，提高加载速度。

   b. 合并和压缩CSS、JavaScript等资源文件，减少请求数量。

   c. 使用浏览器缓存和CDN缓存静态资源，减少请求。

   d. 懒加载非首屏内容或用户交互后才需要加载的内容，减少初始请求数量。

   **图8** 网络请求数量过多示意Trace图

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/71EqWPOTQ_y-eZxZQ2Ur_w/zh-cn_image_0000002829303251.png?HW-CC-KV=V1&HW-CC-Date=20261208T090630Z&HW-CC-Expire=31536000000&HW-CC-Sign=E6C3274C81F44831994484294E2AAEDC74FD6E581A7E29482C5CFC94CC679E26)

   **图9** 服务器响应网络请求过慢示意Trace图

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/01/v3/OlkP073jT6ubrYbnXmQ3_g/zh-cn_image_0000002800943370.png?HW-CC-KV=V1&HW-CC-Date=20261208T090630Z&HW-CC-Expire=31536000000&HW-CC-Sign=083F59AF31429F418C2B1FD1907AE5029E3CA573E37BBCB3E1BB65AA1A317D0F)

   **图10** 无强依赖接口串行请求示意Trace图

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/w0LqR99-TAm86kXQx1jl5g/zh-cn_image_0000002800783442.png?HW-CC-KV=V1&HW-CC-Date=20261208T090630Z&HW-CC-Expire=31536000000&HW-CC-Sign=811409ECE39086A011BC34D7D48684BD43BA8A509B4F02D2FA973FCFD200EA06)

**JS编译与执行**（分析Main泳道）

常见问题

1. 主线程任务执行稀疏，频繁发生任务切换和上下文切换。如下图所示，红框内任务执行情况稀疏，而红框右侧存在任务执行，表明该区域内的主线程任务执行受到其他因素阻塞，通常是由于网络请求过慢或定时器导致的任务滞后。建议检查空白区域对应时间范围内的网络请求，以确定是否存在网络请求缓慢问题。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/ZcK5CrdjQf2x9d3wtAXVmw/zh-cn_image_0000002829343301.png?HW-CC-KV=V1&HW-CC-Date=20261208T090630Z&HW-CC-Expire=31536000000&HW-CC-Sign=D811F0C4E0C98A4747BCBC6C9F5D87520ECB49A9F65F1D3F92918D9214FA17F2)
2. 长任务会阻塞UI渲染。JS脚本执行时会阻止HTML解析，导致页面白屏或显示未渲染完成的内容。脚本执行时间过长可能由脚本过大或算法时间复杂度过高引起。开发者需要排查脚本内容，延后不必要的脚本执行，优先保障视口内的内容加载。可采取的通用方案包括：[预编译JavaScript生成字节码缓存（Code Cache）](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-web-develop-optimization#预编译javascript生成字节码缓存code-cache)、减少冗余JavaScript代码，推迟非必要JavaScript代码执行，利用代码分割只加载当前页面需要的代码等。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/ymahFqASQdK1b_9X2lsHXw/zh-cn_image_0000002829303253.png?HW-CC-KV=V1&HW-CC-Date=20261208T090630Z&HW-CC-Expire=31536000000&HW-CC-Sign=E44F3DCA6BB11712775DC05BAC1A213AAAB76B72DB9458BC818FB4229C17B56E)

## 优化实践案例

### 案例一

**问题描述**

某应用详情页面加载完成时延高于900ms，实测加载完成时延2351ms。

**问题Trace**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/qxyS3_VRShOdaIusFtn1pQ/zh-cn_image_0000002800943372.png?HW-CC-KV=V1&HW-CC-Date=20261208T090630Z&HW-CC-Expire=31536000000&HW-CC-Sign=CB5D0A094D89707FF86099B81DF802E188587C338A91F8B44D07B999334F0846)

**加载流程分析**

图中标号为页面加载流程顺序。应用侧请求网页地址后，进入网络资源下载（区域①的网络泳道），此时网络泳道出现大量资源文件请求，页面持续白屏（观察页面截图区域），表明应用侧存在初始页面资源加载时网络并发过多的问题。请求的资源在主线程上执行（区域①的主要泳道），执行过程中发出网络请求到区域②的接口，publishDetailV2() 接口耗时较长。请求结束后，执行回调函数（区域③的主要泳道）。该回调中接着请求了一个网络请求（区域④的网络泳道），getPublishDetailRecommendList() 接口同样耗时较长。请求执行完成后，执行对应的回调函数（区域⑤的主要泳道），随后触发大量网络请求（区域⑥与区域⑧）。

**根因分析**

1. 初始加载时大量的CSS和JS加载、耗时530ms左右（区域①）。

2. 部分接口串行请求（区域②中的publishDetailV2()与getPublishDetailRecommendList()），主线程任务稀疏（区域②、区域④对应的主要区域任务火焰图）。

3. getPublishDetailRecommendList()接口网络等待与内容下载时间过长，一次加载了大量数据（区域④）。

4. 加载了大量图片（网络泳道内的绿色区域），图片之间的串行加载和下载耗时较长（区域②、④、⑥、⑧）。

**优化方案**

1. 根据业务需求，选择合并与压缩JS和CSS文件，减少网络请求次数和文件大小。检查代码，移除非必要首屏加载的CSS和JS文件，并延迟这些文件的加载时机。

2. 预取POST网络请求。提前调用publishDetailV2()与getPublishDetailRecommendList()。

3. 优化getPublishDetailRecommendList()接口请求，采用分页加载，每次加载固定数量的数据。

4. 优化页面组件加载图片的逻辑，确定业务逻辑上所有图片资源是否都需要首屏加载。

   a. 头部Banner组件可加载首张图、显示完后再加载后续图。

   b. 底部列表组件可使用占位图，在滑动期间再加载图片。
5. 其他通用优化方案。

   a. [预启动Web渲染进程](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-web-develop-optimization#预启动web渲染进程)，节省后续启动Web组件拉起渲染进程的时间，加快页面加载速度。

   b. 使用CDN加速静态资源请求，包括图片和脚本文件等。

   c. Web缓存可优化200毫秒左右。此页面为模块详情页，页面布局的CSS和JS为固定样式。HTML、CSS和JS可缓存到本地，后续打开页面可缩短加载时延。

### 案例二

**问题描述**

某应用优惠券详情页面使用Web组件加载，实测加载完成时延为1552ms，远高于900ms。

**问题Trace特点**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/kip0Os42SWSenOi5X1BrQQ/zh-cn_image_0000002800783444.png?HW-CC-KV=V1&HW-CC-Date=20261208T090630Z&HW-CC-Expire=31536000000&HW-CC-Sign=36FCDD78F298C9499C39DBB37985C7889FDC625F87190141330074352C0A179F)

**加载流程分析**

根据Trace图，页面加载后请求一个接口和一段JS脚本。该脚本触发大量网络请求和任务回调。屏幕在区域①到600多毫秒处持续白屏，等待JavaScript脚本执行。执行完成后，页面进入骨架屏阶段（区域③）。此阶段有多个长排队请求，服务器处理时间较长（浅灰色区域）。

* getUserInformation()接口耗时1.2s，其中在等待520ms，请求耗时680ms。

* getHisComboMealResource()接口耗时1.9s，其中等待630ms，请求耗时1.3s。

**根因分析**

1. JS执行阻塞了首屏加载，加载阶段耗时长（达到了600多ms的空屏）。

2. 接口请求耗时较长（图中网络泳道内的浅灰色区域表示请求发出后等待响应的时间，可以看到大多数接口的等待响应时间都很长，可能是由于硬件限制），导致主线程加载阶段的任务变得稀疏，影响了整体完成时间。

**优化方案**

1. 此页面为固定页面，可以考虑在首页预加载Web，以便跳转后快速渲染。

2. 可从如下方面尝试优化网络请求。

   a. 网络请求数量优化，减少接口数量合并网络请求，从而降低服务器网络负载。

   b. 后端检查getHisComboMealResource()方法耗时较长的原因，并优化后端处理逻辑。

## 总结

本文提供了Web页面加载时延分析与优化的方法，涵盖Web页面加载流程、性能分析工具与方法，并通过两个案例结合分析方法进行实操，帮助开发者掌握Web页面加载性能提升的方法。


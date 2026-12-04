# Web点击响应时延分析

下图为在ArkTS侧使用Web组件加载Web页面时的效果。当用户点击字块后，动画效果延迟较长时间才触发。点击操作响应时延的性能指标衡量起点为用户点击应用元素的时间，终点为应用界面开始发生变化的时间，变化时间应控制在100ms以内，以确保操作响应及时，维持用户流畅体验。开发者可以通过录屏辅助测试，使用DevEco Profiler工具量化点击响应时延，判断是否存在需要优化的问题。

**图1**场景动画   
![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/EGTwTAMZRj-y19TGeB7Hrg/zh-cn_image_0000002229451169.gif?HW-CC-KV=V1&HW-CC-Date=20261130T080535Z&HW-CC-Expire=31536000000&HW-CC-Sign=06DFC9ECE6BCD1AFB8D3FBC6C601783700060378CB350C6E85C1159245E3BFCF "点击放大")

## 问题定位流程

### Web网页整体加载流程与关键Trace点

**图2**Web网页整体加载泳道图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/m3lN5i-bQJWnyScBFbg4EA/zh-cn_image_0000002194010888.png?HW-CC-KV=V1&HW-CC-Date=20261130T080535Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A1CDE7772EDB4C91800F20A479421684283D28C2A2F4A21A34DDF688A5C4E3A "点击放大")

|Web网页加载流程拆解|关键Trace|
|:----------|:----------------------------------------------------------------------------------------------|
|点击事件|最后一个DispatchTouchEvent到组件初始化前|
|Web组件初始化|NWebImpl|CreateNWeb到导航流程前|
|导航流程|NavigationControllerImpl::LoadURLWithParams到NavigationBodyLoader::OnStartLoadingResponseBody结束|
|DOM&CSS解析|CSSParserImpl::parseStyleSheet和ParseHTML解析，扣除HTMLDocumentParser::RunScriptsForPausedTreeBuilder|
|JS编译+执行|EvaluateScript 和 v8.callFunction|
|等待网络资源下载|render主线程ThrottlingURLLoader::OnReceiveResponse前的空闲|
|点击响应结束点|NotifyFrameSwapped，UnloadOldFrame/第一个SkiaOutputSurfaceImplOnGpu::SwapBuffers|
|绘制|ThreadProxy::BeginMainFrame扣除v8执行|
|光栅化&合成|从ProxyImpl::NotifyReadyToCommitOnImpl开始到SwapBuffers结束|
|完成时延结束|最后一个SkiaOutputSurfaceImplOnGpu::SwapBuffers|

### 使用DevEco Profiler工具抓取Trace

使用Profiler工具分析卡顿和丢帧场景的方法可以参考[Frame分析](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-insight-session-frame)。对于响应时延类问题，首先确认响应的起止点，确定区域位置和具体操作。

1. 确认起点：如果是由点击触发，则首先定位到应用侧的DispatchTouchEvent，如下图虚线所示：

   **图3**Trace起点

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/U90wH2hFQpe81E3YJWt4qw/zh-cn_image_0000002193851272.png?HW-CC-KV=V1&HW-CC-Date=20261130T080535Z&HW-CC-Expire=31536000000&HW-CC-Sign=E124BC8F13C7C71688E596C87F4D60AE3994D4914A0C13C090FAECAAFEE825E9 "点击放大")
2. 确认终点：选择连续稳定发出的第一帧vsync信号作为终点，而非不稳定vsync信号，是因为非连续的vsync信号不一定触发界面上的渲染行为。本文旨在分析从应用元素点击到应用界面开始变化的点击时延问题，因此选择连续稳定渲染的第一帧vsync信号作为终点。

   **图4**Trace终点

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/axb1lFIrQ12OF2qC1q4_CQ/zh-cn_image_0000002193851276.png?HW-CC-KV=V1&HW-CC-Date=20261130T080535Z&HW-CC-Expire=31536000000&HW-CC-Sign=8BF63F1488256ED6C66971CE21F8336BB9DF1204D9E95AB732CF2C2D510EC32E "点击放大")

   从图中可以看出，后续动画已经达到最大帧率，说明无响应发生在图中区域内。
3. 分析中途出现的H:ReceiveVsync信号可以发现，在无响应阶段出现了几帧，但每帧的耗时并不长。应用侧也是如此，说明在UI绘制过程中没有高负载。

   **图5**Trace帧率分析

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/4W9l0FA9Sx6B09Ie1OFzNQ/zh-cn_image_0000002193851300.png?HW-CC-KV=V1&HW-CC-Date=20261130T080535Z&HW-CC-Expire=31536000000&HW-CC-Sign=78EAEFAEF1EAC5351ED3FB185A72D8BD39BB209D22A4F7FCBAB46982ABE354A7 "点击放大")
4. 在此过程中，应用长时间占用CPU，原因可能是进行了大量的计算。

   **图6**可能耗时原因

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d/v3/6f2Srsi9QhiNFmf9Vrf8Pw/zh-cn_image_0000002193851280.png?HW-CC-KV=V1&HW-CC-Date=20261130T080535Z&HW-CC-Expire=31536000000&HW-CC-Sign=DFA2186A1DBFE5FA913D10D74A5EF35F8CFF8024770215B7B43220A15F537377 "点击放大")

经过前面的分析，应用侧发现Web侧可能产生了大量计算。此时，需要使用DevTools工具进行进一步分析。

### 使用DevTools进行分析

参考此链接使用DevTools调试前端页面：[使用DevTools工具调试前端页面](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/web-debugging-with-devtools)。

抓取的DevTools泳道图如下图所示，本章节分析可能发生的异常区域：

**图7**DevTools泳道图区域划分   
![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1/v3/SAP3CnfZRZiGYMGXHp5Cgw/zh-cn_image_0000002193851264.png?HW-CC-KV=V1&HW-CC-Date=20261130T080535Z&HW-CC-Expire=31536000000&HW-CC-Sign=70BA2EE509E13B9DA40A5687978C8B0C73407BC8DA886F321EDA4CE4D6131C75 "点击放大")

* 区域1：该处为起点，输入Event搜索点击事件。
* 区域2：该处为组件加载区域，主要是JS执行。
* 区域3：该处为响应终点，Frame泳道第一帧送显。
* 区域4：该区域为动画区域，负责执行动画。
* 区域5：该区域为空白，通常是由于setTimeout等延迟函数导致。

由于此页面不涉及网络交互，因此未标记网络区域等部分区域，后续将提供示例。

## 常见问题分析实例

在H5页面点击切换场景中，Web组件已初始化，点击事件由Web内部处理。该过程主要发生在下图的1、2、3、4区域。

**图8**DevTools泳道图区域划分   
![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/yCUd3vgcTjqlKcKwA0Gb9w/zh-cn_image_0000002194010892.png?HW-CC-KV=V1&HW-CC-Date=20261130T080535Z&HW-CC-Expire=31536000000&HW-CC-Sign=1F7115AF5637CB7A835DF84E9A2DEFB4AFCFEE4282AE9722476548B5FC87A1C4 "点击放大")

当点击时会执行以下流程：

1. Web导航等待主页面渲染出第一个非空白帧。
2. 主页面主资源下载解析渲染，之后子资源交错下载解析渲染。
3. 主资源渲染完成，若为非空白帧，唤起导航动画，页面响应。
4. 主资源渲染完成，若为空白帧，Web会丢弃，后续子资源渲染出的第一个非空白帧，唤起导航动画，页面响应。

响应慢通常由以下原因导致：

1. 主资源渲染组件结构复杂，耗时较高。
2. 主资源为空，子资源动态加载，导致第一帧显示延迟。

本文将分别介绍组件加载异常、网络异常、动画异常和空白区域异常。

### 组件加载区域异常分析

对应下图中的区域2：可以记录此段内容的加载耗时。

**图9**DevTools泳道图区域划分   
![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/LxVs958DTQaNpXy8PK6qhA/zh-cn_image_0000002229451141.png?HW-CC-KV=V1&HW-CC-Date=20261130T080535Z&HW-CC-Expire=31536000000&HW-CC-Sign=F8349C07657416B2D28EB250B2840265301233D4176218855BD4F8C886310A05 "点击放大")

此处异常点通常为：

1. 区域耗时较长，例如区域2耗时约290ms，是一个优化点。
2. 多个区域涉及加载渲染组件，这可能是动态加载组件，时延较高。此时，可以观察到大量调用的myFun1，点击左下方可跳转到源码：

**图10**DevTools泳道图区域划分   
![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/cGMbWldLSF6YeHNCS8M54w/zh-cn_image_0000002194010856.png?HW-CC-KV=V1&HW-CC-Date=20261130T080535Z&HW-CC-Expire=31536000000&HW-CC-Sign=5599F784ECBAD742706E8E766742629699B1465F42CF8719D78680D5FBEB0E51 "点击放大")

源码耗时如下图所示：

**图11**源码耗时

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/jyypcjWhTrusNBOeEEVO0A/zh-cn_image_0000002229451173.png?HW-CC-KV=V1&HW-CC-Date=20261130T080535Z&HW-CC-Expire=31536000000&HW-CC-Sign=E104DF17F6DA1D4125BFB67C26AA17DC0B3F26CA6A01F8BFD3C732147BA27983 "点击放大")

如图所示，源码处会显示具体方法的耗时。此时可以发现myFun1()方法采用了递归，大幅增加了CPU的运算耗时，导致响应延时。将递归方法myFun1优化为循环方法myFun2，时间复杂度从O(2^n)降低到O(n)，在该场景下能显著减少耗时。经测试，myFun2的实际耗时在微秒级别，无法使用DevTools工具统计，建议使用其他方法进行函数耗时统计分析。

### 网络区域异常分析

网络耗时占比异常通常发生在响应阶段，表现为网络请求完成后执行JavaScript或任务时阻塞线程，导致整体耗时显著增加。具体见图中的区域2：

**图12**DevTools泳道图区域划分   
![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/ANF53_txQUisa0-GdqIGKQ/zh-cn_image_0000002229336685.png?HW-CC-KV=V1&HW-CC-Date=20261130T080535Z&HW-CC-Expire=31536000000&HW-CC-Sign=56D699BEC96A8BA09B5A6A978339F340B3033145C4ED3DD9FB94C3C434AF6854 "点击放大")

### 动画区域异常分析

如果区域4中测试的响应时间的Trace起点到终点的时间相差很大，动画区域可能会出现异常。常见的异常包括页面背景色为透明，动画曲线呈现先慢后快的特点，导致动画弹出起点时透明度在视觉上没有变化。

**图13**DevTools泳道图区域划分   
![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/XYFYbEX_RJ2C3vSgB24ukQ/zh-cn_image_0000002193851284.png?HW-CC-KV=V1&HW-CC-Date=20261130T080535Z&HW-CC-Expire=31536000000&HW-CC-Sign=86A2FDFD0486DB1DB04767156FFED563ACB87BB274A4BEE58E2F149791DF4B2E "点击放大")

### 空白区域异常分析

对应下图中的区域5：

**图14**DevTools泳道图区域划分   
![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/zVUYYMsTSdaWrVZmSjXebw/zh-cn_image_0000002229336681.png?HW-CC-KV=V1&HW-CC-Date=20261130T080535Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B5A89EF952EC85528FAA90B83D102C811BFF378324E4E2B830C8B9DE80D886C "点击放大")

此处的异常点通常为：

1. 网络请求时间过长，导致页面元素无法及时渲染显示。
2. 定时器等待后，可在空白区域找到与定时器相关的函数执行。

发现代码中有await delayFun(500)这种定时器延迟函数，优化方法是移除冗余延迟函数。

经过上述分析步骤的优化，此时再次调用DevTools进行分析：

**图15**优化后的泳道图   
![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/GRIyiWrhQJu5E9AbW5EaOg/zh-cn_image_0000002229451149.png?HW-CC-KV=V1&HW-CC-Date=20261130T080535Z&HW-CC-Expire=31536000000&HW-CC-Sign=119B647CC00B094BCDA7ECEAA8E7AEAAEB30F8D5318934936533FAA4D1796404 "点击放大")

可以看出耗时明显减少，回归正常水平。

## 总结

通过以上步骤，使用录屏、Trace工具和DevTools分析，可以定位并解决Web页面点击响应时延问题。


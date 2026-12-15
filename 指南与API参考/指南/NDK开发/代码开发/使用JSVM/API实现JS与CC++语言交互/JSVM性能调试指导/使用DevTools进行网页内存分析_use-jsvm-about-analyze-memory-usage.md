# 使用DevTools进行网页内存分析

## 开启DevTools

DevTools为Chrome浏览器自带工具，[下载](https://www.google.com.hk/intl/en_uk/chrome/)并启动Chrome浏览器后，在需要进行内存分析的页面按下F12或者Shift+Ctrl+I启动DevTools开发者工具。

## 获取js堆内存快照

在内存界面下选择堆快照，点击获取快照即可对当前页面进行一次内存快照。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/9WJv9-NLQWyPBxge6mYkww/zh-cn_image_0000002834386617.png?HW-CC-KV=V1&HW-CC-Date=20261215T061715Z&HW-CC-Expire=31536000000&HW-CC-Sign=B7F19337143193163B30848BA427A8756953F26D1B4AAFC03E73FCA80F9C23C7)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/eh1KWG0ZR7KPB926Ymb_WQ/zh-cn_image_0000002805986928.png?HW-CC-KV=V1&HW-CC-Date=20261215T061715Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B98448266E7A45E3CED9DE5FC028B762B5C2B77CA185194A40889A19C0302CB)

## 堆快照分析

### 摘要(Summary)

摘要展示当前内存快照的概览。其中：

* 构造函数(Constructor)：表示对象的构造器。
* 距离(Distance)：与GCroot的引用链距离。当出现同一类对象距离不同的情况，要注意代码逻辑可能出现问题。
* 对象计数(Object Count)：跟在构造器后方的灰色数字，表示当前构造器所构造的对象总数。
* 浅层大小(Shallow Size)：对象自身占用的内存大小。
* 保留大小(Retained Size)：当一个对象被释放后，系统虚拟机可以释放的总内存。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/rdxEdAfZS0aNgqhhKOcOfg/zh-cn_image_0000002834466611.png?HW-CC-KV=V1&HW-CC-Date=20261215T061715Z&HW-CC-Expire=31536000000&HW-CC-Sign=5BF5249E282D8B40A88540F10EE8E6ED67023CCFFCC4C236B0861AC49E3F1D47)

在摘要界面的右侧有一个选择栏，用户可以选择查看特定的对象，例如下图中选择"在快照2和快照3之间分配的对象"，这样生成的摘要可以用于定位内存问题发生的位置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/pL2sfqzET-qEfU3F0ebFUw/zh-cn_image_0000002806146858.png?HW-CC-KV=V1&HW-CC-Date=20261215T061715Z&HW-CC-Expire=31536000000&HW-CC-Sign=A2A43BE326A044BD10A1A3DC5CD49416E5D774A213A9371D7DDE141E1B2742A6)

### 比较(Comparison)

在比较(Comparison)中可以将当前快照与另一个快照比较，跟踪对象属性和内存占用的变化。其中：

* 构造函数：对象的构造器。
* 新对象数(New)：该对象构造器下有多少新的对象被创建。
* 已销毁(Deleted)：该对象构造器下有多少新对象被销毁。
* 增量(Delta)：新对象与被删除对象的差值。
* 分配大小(Alloc Size)：两份快照间分配的内存大小。
* 已释放大小(Freed Size)：两份快照间释放的内存大小。
* 大小增量(Size Delta)：分配大小和已释放大小的差值。

可以根据比较界面不同快照间的差异分析内存问题。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/h36O-O4pTyayBD5REHmvmg/zh-cn_image_0000002834386619.png?HW-CC-KV=V1&HW-CC-Date=20261215T061715Z&HW-CC-Expire=31536000000&HW-CC-Sign=CEFC65C62F08EA2E906081FF861A8D09508F5FD11BA3F2C02C4FB0F0DE7BDF26)

### 控制(Containment)

控制(Containment)提供了一个自上而下的树形界面，该界面允许浏览和探索堆内存中的内容。我们可以用它来分析任意变量的引用情况。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/hrtSjwmJQXWsRmxvW2UIYg/zh-cn_image_0000002805986930.png?HW-CC-KV=V1&HW-CC-Date=20261215T061715Z&HW-CC-Expire=31536000000&HW-CC-Sign=DE624288D3BF38048DA3048B7FBBFDBF522041EF99BC9C5085C68B4BF9E128A3)

### 统计信息(Statistics)

统计信息(Statistics)用一个饼图展示各个类型对象的内存占用比例。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/6Ke9OgMUR-2GtAFVQ7kafA/zh-cn_image_0000002834466613.png?HW-CC-KV=V1&HW-CC-Date=20261215T061715Z&HW-CC-Expire=31536000000&HW-CC-Sign=AC63BFAF122E8A027778BBC02708DCB340ABA77FB5931B3554E702D8D40AA0BA)

## 内存泄漏分析流程

1. 打开一个可能存在内存泄漏问题的页面并启用DevTools。下图展示的页面来自GitHub上的[memory-leak-simulation](https://github.com/Buchatech/JavaScript-Memory-Leak-Simulation)项目，该网页通过设置全局数组并不断向其推入'memory leak'字符串来模拟内存泄漏场景。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/HL4eQpqCR7OIIXB8k2MVfw/zh-cn_image_0000002806146860.png?HW-CC-KV=V1&HW-CC-Date=20261215T061715Z&HW-CC-Expire=31536000000&HW-CC-Sign=96726A7F2723C0143FB3605E46CDD3E51E5B0D5B24585836C8440EE308445B8E)
2. 在性能界面录制可能导致内存泄漏的用户操作，以识别引起内存泄漏的用户操作或组件。下图显示，网页已加载完毕，但内存仍在持续上升，表明可能存在内存泄漏问题。对于包含大量动态组件和频繁DOM操作的网页，内存曲线可能呈起伏状态。持续观察内存起伏的最低值变化，若最低值逐渐上升，怀疑网页存在内存泄漏问题。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/2CFzbWYmS3-zt1sXUndwpQ/zh-cn_image_0000002834386621.png?HW-CC-KV=V1&HW-CC-Date=20261215T061715Z&HW-CC-Expire=31536000000&HW-CC-Sign=B38C045BB95F476FA0A86540627F35E3F52BC3A362913EC0557FB0A1659F846A)
3. 我们对这个网页进行第一次堆快照，发现Array占用了28M内存，基于该对象的内存占用显著高于正常值(通常在几MB范围内)，可以判断该对象可能存在内存泄漏问题。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/xgm3fo5OTkaP_xMnvRFcvA/zh-cn_image_0000002805986932.png?HW-CC-KV=V1&HW-CC-Date=20261215T061715Z&HW-CC-Expire=31536000000&HW-CC-Sign=1A0D372904D638BEC471A0D7B6E9FE6FBD9B57CCE39F8032C30654018254B37F)
4. 对网页进行可能会造成内存泄漏的操作，操作完成后进行第二次堆快照，然后选择两个快照间分配的对象，观察到Array构造器新产生约16MB内存占用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/FipSNoMeQfe5fyh3Sa4rOw/zh-cn_image_0000002834466615.png?HW-CC-KV=V1&HW-CC-Date=20261215T061715Z&HW-CC-Expire=31536000000&HW-CC-Sign=E5A929D31C51FA37280DC4AA11BF8115C6BB676A7EE18270F1B438168AD7996A)
5. 查看**比较(comparison)**，选择快照3并使用快照2作为比较对象，观察到Array构造器新产生了4030个对象，占用了16.1MB空间，但只释放了184B空间，根据此结果，确定内存泄漏发生在Array中。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/Wof3y-w2R2q42eEesNnxTw/zh-cn_image_0000002806146862.png?HW-CC-KV=V1&HW-CC-Date=20261215T061715Z&HW-CC-Expire=31536000000&HW-CC-Sign=23D358E5787C70CA0C0C0334FBDEBA695ECA486578CCB394448449085A0A7360)
6. 录制1-2分钟的堆快照来获得包含时间轴的摘要视图，这与性能界面中的视图类似。使用此视图可以分析是哪个动作造成了内存占用的变化。录制快照时选择"时间轴上的分配情况"选项，点击录制。完成想要测试的动作后，停止录制即可生成内存堆时间轴视图。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/XR1Ie051Tau-aKMoWs2DMA/zh-cn_image_0000002834386623.png?HW-CC-KV=V1&HW-CC-Date=20261215T061715Z&HW-CC-Expire=31536000000&HW-CC-Sign=03E268CA6AA48F2DDD1480E0DC04ECCB8F97EFF3998D49BFFF091EF440749459)
7. 在结果的时间轴上，使用左键滑动选择想要查看的区域，即可查看选定时间段内的内存分配情况。从下图中框选部分可以看到，在选定时间内，Array构造器产生了两千个新对象。利用该功能，可以明确不同操作对内存的影响。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/aFnHCFAGQNmUjcXPvhz3qA/zh-cn_image_0000002805986934.png?HW-CC-KV=V1&HW-CC-Date=20261215T061715Z&HW-CC-Expire=31536000000&HW-CC-Sign=82A8E0AE1DE7714E33B6E4BE5760BD161145164C1C1CA41D37A7AEC84E21225E)


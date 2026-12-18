# 使用DevTools进行网页内存分析

## 开启DevTools

DevTools为Chrome浏览器自带工具，[下载](https://www.google.com.hk/intl/en_uk/chrome/)并启动Chrome浏览器后，在需要进行内存分析的页面按下F12或者Shift+Ctrl+I启动DevTools开发者工具。

## 获取js堆内存快照

在内存界面下选择堆快照，点击获取快照即可对当前页面进行一次内存快照。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/5hCav61oQv-T8TCong6U6w/zh-cn_image_0000002810365394.png?HW-CC-KV=V1&HW-CC-Date=20261217T121125Z&HW-CC-Expire=31536000000&HW-CC-Sign=EFED746256B583574DFD82A9E8B465A5D453461B27DAF871DC0B2688647DA0B4)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/nj5GcG5SQouvcNuxGb76UQ/zh-cn_image_0000002838525293.png?HW-CC-KV=V1&HW-CC-Date=20261217T121125Z&HW-CC-Expire=31536000000&HW-CC-Sign=3A97C4BBDF03E473FAA12029206630229D88290E27F46E9CB7425B6EAF1FECE6)

## 堆快照分析

### 摘要(Summary)

摘要展示当前内存快照的概览。其中：

* 构造函数(Constructor)：表示对象的构造器。
* 距离(Distance)：与GCroot的引用链距离。当出现同一类对象距离不同的情况，要注意代码逻辑可能出现问题。
* 对象计数(Object Count)：跟在构造器后方的灰色数字，表示当前构造器所构造的对象总数。
* 浅层大小(Shallow Size)：对象自身占用的内存大小。
* 保留大小(Retained Size)：当一个对象被释放后，系统虚拟机可以释放的总内存。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/PxIrKmlASwK-ye-BlwwV5w/zh-cn_image_0000002810525390.png?HW-CC-KV=V1&HW-CC-Date=20261217T121125Z&HW-CC-Expire=31536000000&HW-CC-Sign=EDC7D65F6859C5A2D32EED9E75A5015C78CF8E269A0E8260DED4097A4AFCCF97)

在摘要界面的右侧有一个选择栏，用户可以选择查看特定的对象，例如下图中选择"在快照2和快照3之间分配的对象"，这样生成的摘要可以用于定位内存问题发生的位置。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/nP0tv5lUT5ihjVXFRfqw1w/zh-cn_image_0000002838485323.png?HW-CC-KV=V1&HW-CC-Date=20261217T121125Z&HW-CC-Expire=31536000000&HW-CC-Sign=759C0D0A805D1B2132A0E882CAB24FB84855E52D179BF2B5B2E8BC7D51EFE8CB)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/kY1_wHzrTo2aM9jafijr0A/zh-cn_image_0000002810365396.png?HW-CC-KV=V1&HW-CC-Date=20261217T121125Z&HW-CC-Expire=31536000000&HW-CC-Sign=3427EE3B433CCFDE467BE49E6D39218D7F3CCE0A31C7FD5A1099E43BE58A2B74)

### 控制(Containment)

控制(Containment)提供了一个自上而下的树形界面，该界面允许浏览和探索堆内存中的内容。我们可以用它来分析任意变量的引用情况。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/4CNHZ027TGivFaZBppRgMA/zh-cn_image_0000002838525295.png?HW-CC-KV=V1&HW-CC-Date=20261217T121125Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F11F01A34FBB7E144CBBD87B2ABEEA3F01F0C4D0AAC7689614D0B853723883B)

### 统计信息(Statistics)

统计信息(Statistics)用一个饼图展示各个类型对象的内存占用比例。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/Y8peZXv6QbSrt1HIRYsSSg/zh-cn_image_0000002810525392.png?HW-CC-KV=V1&HW-CC-Date=20261217T121125Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F6D010D878906717726929186C3E16AAA78C147028EB4E8470C499EEE07C9DE)

## 内存泄漏分析流程

1. 打开一个可能存在内存泄漏问题的页面并启用DevTools。下图展示的页面来自GitHub上的[memory-leak-simulation](https://github.com/Buchatech/JavaScript-Memory-Leak-Simulation)项目，该网页通过设置全局数组并不断向其推入'memory leak'字符串来模拟内存泄漏场景。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/x39fLFoMSKKXKdknxxyi5A/zh-cn_image_0000002838485325.png?HW-CC-KV=V1&HW-CC-Date=20261217T121125Z&HW-CC-Expire=31536000000&HW-CC-Sign=05262FD6FF91408B3F0732D832CA4EB0FC91BA6857E77961E5178989D597A3E4)
2. 在性能界面录制可能导致内存泄漏的用户操作，以识别引起内存泄漏的用户操作或组件。下图显示，网页已加载完毕，但内存仍在持续上升，表明可能存在内存泄漏问题。对于包含大量动态组件和频繁DOM操作的网页，内存曲线可能呈起伏状态。持续观察内存起伏的最低值变化，若最低值逐渐上升，怀疑网页存在内存泄漏问题。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/4U3fUo3fQPGeFgf9zuMylA/zh-cn_image_0000002810365398.png?HW-CC-KV=V1&HW-CC-Date=20261217T121125Z&HW-CC-Expire=31536000000&HW-CC-Sign=608EF9A2E264525E77AB534FC215E5624CB4D684B56B19F8B643A6880D89D070)
3. 我们对这个网页进行第一次堆快照，发现Array占用了28M内存，基于该对象的内存占用显著高于正常值(通常在几MB范围内)，可以判断该对象可能存在内存泄漏问题。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/FWJC3e-pTJ-9lA2s7krUBQ/zh-cn_image_0000002838525297.png?HW-CC-KV=V1&HW-CC-Date=20261217T121125Z&HW-CC-Expire=31536000000&HW-CC-Sign=D063AD7FA1934A7082B984FE6BDDB9F162D3DECA6FA5C2C419DFD4D7AFCD4493)
4. 对网页进行可能会造成内存泄漏的操作，操作完成后进行第二次堆快照，然后选择两个快照间分配的对象，观察到Array构造器新产生约16MB内存占用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/vexf76F7SQOx-bpMU_qX-w/zh-cn_image_0000002810525394.png?HW-CC-KV=V1&HW-CC-Date=20261217T121125Z&HW-CC-Expire=31536000000&HW-CC-Sign=37DCFC0C776A7257F7D4D319045CD18C7CF5D8743B9933FA8F85CC4093B86A74)
5. 查看**比较(comparison)**，选择快照3并使用快照2作为比较对象，观察到Array构造器新产生了4030个对象，占用了16.1MB空间，但只释放了184B空间，根据此结果，确定内存泄漏发生在Array中。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/DM-fLxOgQmW0jFY25V_Hiw/zh-cn_image_0000002838485327.png?HW-CC-KV=V1&HW-CC-Date=20261217T121125Z&HW-CC-Expire=31536000000&HW-CC-Sign=F5B326C2D2D00E7F0EA0C1039B4017E74BDE5CB62FD5025E55FBFF7CBB12524D)
6. 录制1-2分钟的堆快照来获得包含时间轴的摘要视图，这与性能界面中的视图类似。使用此视图可以分析是哪个动作造成了内存占用的变化。录制快照时选择"时间轴上的分配情况"选项，点击录制。完成想要测试的动作后，停止录制即可生成内存堆时间轴视图。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/PX5SiTQ-SIeMZCgBmlNf7g/zh-cn_image_0000002810365400.png?HW-CC-KV=V1&HW-CC-Date=20261217T121125Z&HW-CC-Expire=31536000000&HW-CC-Sign=5ACA0CCCA0538B988D4157A28879751ABDDF386B52A7A2AF67EB488FC21266D5)
7. 在结果的时间轴上，使用左键滑动选择想要查看的区域，即可查看选定时间段内的内存分配情况。从下图中框选部分可以看到，在选定时间内，Array构造器产生了两千个新对象。利用该功能，可以明确不同操作对内存的影响。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/7g6_RDQtTV-YcIc3P5ZQNA/zh-cn_image_0000002838525299.png?HW-CC-KV=V1&HW-CC-Date=20261217T121125Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E110820AA70AAA2389B6F533713821820F29E0C79314D29ACCAA7A4CA0573A3)


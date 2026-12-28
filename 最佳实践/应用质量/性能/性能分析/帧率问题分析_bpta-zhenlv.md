# 帧率问题分析

> 说明
>
> 本文章依赖的AppAnalyzer工具仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外）。

帧率问题指的是应用在运行时，画面刷新频率未能达到流畅体验的标准，导致用户感受到卡顿或延迟。

《应用性能体检建议》中针对滑动帧率问题的指标有[应用或元服务内滑动操作响应快](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/performance-delay#section1767913186810)、[应用或元服务应用内滑动过程流畅](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/performance-frame-rate#section159268494256)，当前AppAnalyzer工具已支持（或等效支持）上述指标项。

## 丢帧问题原理

在定位应用丢帧问题前，需要了解HarmonyOS中图形渲染的流程，便于分析卡顿的阶段和原因。

HarmonyOS图形系统采用统一渲染模式，遵循流水线模式。90Hz刷新率下，每个Vsync周期是11.1ms。60Hz刷新率下，每个Vsync周期是16.7ms。120Hz刷新率下，每个Vsync周期是8.3ms。

**图1** 90Hz刷新率渲染流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/KIovyFNMSFKnUfUlRclxoQ/en-us_image_0000003600141963.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=63935F803AE1C02FD929A70D52B2BE4C9492DDE7DF872431307803F8D210DA62)

在整个渲染流程中，应用侧首先响应屏幕点击等输入事件，处理后提交给Render Service。Render Service协调GPU等资源处理，最终将图像送到屏幕上显示。

1. 应用侧处理用户的屏幕点击等输入事件，生成界面描述数据结构。数据包括UI元素的位置、大小、资源、绘制指令及动效属性。

2. Render Service是图形栈中负责界面内容绘制的模块，主要职责是对接ArkUI框架，支撑ArkUI应用的界面显示，包括控件和动效等UI元素。Render Service的RenderThread线程在Vsync信号触发下进行UI绘制，绘制过程包含三个阶段：动效、描画和提交。

3. Display是显示屏幕的抽象概念，既包括实际的物理屏，也包括虚拟屏。

其中应用侧的渲染流程如下图所示，了解ArkUI的渲染流程有助于定位应用侧的卡顿问题。如下图所示：

**图2** ArkUI渲染管线结构与Frame Insight性能打点

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/09/v3/qHIYQFbfRXS74SOjPuenPg/en-us_image_0000003600082037.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=2869BD5B2F76BF8D502665009245320A2DAC879CEC8D6F960B1BC8E8D814A93E)

* Animation：动画阶段，动画过程中会修改相应的FrameNode节点，触发脏区标记。在特定场景下，会执行用户侧ETS代码实现自定义动画。

* Events：事件处理阶段，例如手势事件处理。手势处理过程中会修改FrameNode节点，触发脏区标记。在特定场景下，会执行用户侧ETS代码实现自定义事件。

* UpdateUI：自定义组件（@Component）在首次创建挂载或状态变量变更时会标记为需要重建状态。在下一次Vsync到来时，执行重建流程，生成相应的组件树结构和属性样式修改任务。

* Measure：布局包装器执行相关的大小测算任务，确定UI元素的尺寸。

* Layout：布局包装器执行相关的布局任务，确定UI元素的位置。

* Render：绘制任务包装器执行相关的绘制任务，完成后标记请求刷新RSNode绘制。

* SendMessage：请求刷新界面绘制，确保界面更新。

应用侧和Render Service侧可能出现卡顿，最终用户会观测到丢帧。我们将这两种情况分别命名为AppDeadlineMissed和RenderDeadlineMissed。AppDeadlineMissed通常由应用逻辑代码处理效率低引起，RenderDeadlineMissed则可能由界面结构复杂或GPU渲染负载高导致。这两个故障模型在Frame模板中可以直观地看到。相关故障模型如下面两幅图所示：

**图3** 应用卡顿导致丢帧的故障模型

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/xbW62JvXRNqFv3djev4tVA/en-us_image_0000003600141984.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=9916933FE0F53A68E9035D7C1991F8C102233FA783362A4B0503912E598F2E45)

**图4** Render Service卡顿导致丢帧的故障模型

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/emVrI4VvTj6Ttb5KNFRLpg/en-us_image_0000003600201526.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=5AF9EA8C6F1E62514FC00F08511AF90C30BAEFFCCDFFBB92199ECDA4599FC44E)

## 丢帧问题思路分析

下图展示了解决丢帧问题的简要流程：

**图5** 丢帧问题处理流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/zWUx6luiST-9oEsHGQMMlA/en-us_image_0000003600082038.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=226F7352A4DEA2DDD31EDA4B265088B8B56E10C3C9F9379771B53622F9F4F491)

从上图可以看到处理丢帧问题可以采用以下步骤：

1. 识别卡顿：首先使用[应用与元服务体检](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-app-analyzer)检测滑动场景是否存在性能问题，如果检测存在丢帧，会得到相应的体检报告。

2. 查看建议：在体检报告中，可以看到工具定位出的故障位置，优化建议等。

3. 分析原因：根据工具的建议，结合代码逻辑，分析判断产生性能问题的原因。也可以结合代码分析Trace、查看函数调用栈等定位丢帧原因。

4. 选择优化方案：根据分析的丢帧原因，选择适合的优化方案。

5. 验证优化效果：优化完成后需要重新测试验证丢帧问题是否得到解决。

本文以"[HMOS世界](https://gitcode.com/harmonyos_samples/hmosworld#hmos世界)"应用的首页列表为例，介绍通过Frame分析、定位和解决卡顿问题的全过程。为了便于演示，列表初始加载了1000条数据。

在滑动列表时，会逐渐出现卡顿现象。接下来，我们将介绍如何分析并解决卡顿问题。

**图6** "HMOS世界"首页长列表示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/8pXWcny4SbqBmlg1winAyA/en-us_image_0000003600141985.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=1FEF57C50A3E599A1EB28B364E7F971BC65A719D2BE0D8D1EB270625617F5C1D)

### 第1步：丢帧问题检测

**使用AppAnalyzer检测性能问题**

首先使用AppAnalyzer工具进行性能问题检测，AppAnalyzer是DevEco Studio中提供的检测评分工具，用于测试并评价HarmonyOS应用或元服务的质量，能快速提供评估结果和改进建议，当前支持的测试类型包括兼容性、性能、UX测试和最佳实践等。因为本文主要是介绍丢帧问题的分析，所以下面重点介绍了使用AppAnalyzer对列表滑动响应和滑动过程中的流畅性能检测，具体使用可参考《[应用与元服务体检](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-app-analyzer)》。

在进行规则体检或场景化体检之前，先要确保[使用本地真机运行应用](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-run-device)，并根据[配置调试签名](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-signing)章节进行签名，再编译生成HAP或HSP。

1. 在DevEco Studio中启动AppAnalyzer工具，详细请参考：[AppAnalyzer](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-performance-detection#appanalyzer)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/WhHpvMckRgygEbTHvDvB3w/en-us_image_0000003600201527.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE7A156C08D540861EA686512F32B6504E1A18472082E930BF8A9009545BF2B3)
2. 执行滑动场景体检。选择场景化体检，然后点击"手动性能页面滑动体检"，工具会进行准备，自动编译、安装、运行当前工程，需要保持手机解锁状态。

   a. 当提示"准备完成，请操作手机至检测页面"等内容时，需要在手机应用中找到待检测的滑动页面，然后点击开始按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/0iY7i0NKTnKwga9JJWsIVA/en-us_image_0000003600082039.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=D56C623E92790C70A81616D5D0A758FF12671624BCD173584766C13C12F2FEDE)

   b. 等待工具录制准备，当提示"体检中，请操作手机"时，在手机上的待检测页面执行滑动若干次。等待剩余时间结束或点击暂停按钮，再点击停止完成本次检测。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1/v3/yiOHLOwHT3epvUR83zVanQ/en-us_image_0000003600141986.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=74208C8FFB5B91E4B73368D0CFD41B35BC15046E9AFE9B05291FA53A9AEA87E4)
3. 生成性能体检报告。工具分析后，若检测未通过如下所示。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/4T7qmA9iQG2nQdc3UB4pqg/en-us_image_0000003600201528.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=F8A1CE426BED43E1B11304E9399F6A684FFD50FB4D01FEBB87822D8674FFCE98)

> 说明
>
> AppAnalyzer在以下场景中可能检测不到丢帧：
>
> 页面中视频播放或动画运行时存在补帧，此时检测页面内的UI滑动组件。例如视频播放页中的滑动评论区，对评论区进行滑动场景检测，可能识别不了丢帧。

### 第2步：丢帧问题分析

AppAnalyzer在详情报告中会显示具体的故障原因，并提供相应的优化建议。此处列举以下问题原因进行说明：

**问题1：UI线程应用自身方法耗时长**

UI线程方法耗时过长会导致滑动卡顿，工具会将耗时长的函数方法名、总耗时、平均耗时、执行次数等，以表格形式呈现出来。

当开发者点击函数超链接，可以直接跳转到代码行，当开发者点击总耗时列的超链接，可以跳转到profiler并看到函数内部Callstack泳道。开发者可以根据表格信息检视代码进行优化。

具体有以下三种情况：

* 如果函数的单次调用耗时长（查看平均耗时），说明是函数本身耗时长，开发者自行优化函数，将函数放到子线程或者进行缓存，开发者可参考[其他主线程优化思路](https://developer.huawei.com/consumer/cn/doc/doccenter-app-quality/bpta-time-optimization-of-the-main-thread#其他主线程优化思路)。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/Yv8IR1MjRYi-2mAxVNVNFA/en-us_image_0000003600082040.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=18310813502868E78595FBD015A8AE8709AF23EB7F04DA46CCCDF4A6E688C1FA)
* 如果函数本身耗时不长，但是函数调用次数多（例如在高频回调里打日志等操作）

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/e7DScxseTtizMI_oHuzLTQ/en-us_image_0000003600141987.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=1BF3249ACE2B679862481FB2BAF70790CE501F067E35B6878F9490D4611B688C)

  确认函数是不是每次都要调用，能否通过一些全局或者缓存的方式降低调用次数，避免高频回调，开发者可参考[高频回调场景](https://developer.huawei.com/consumer/cn/doc/doccenter-app-quality/bpta-time-optimization-of-the-main-thread#高频回调场景)。
* 如果方法名aboutToBeDeleted调用次数过多，如下图所示：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/LLZlkcnUTpSLKoiUQURGNQ/en-us_image_0000003600201529.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=A32BE85B642ED8FDA32FB8739DE96E99571F31055C64C905D29301B79C156672)

  此时需要点击**总耗时**列的超链接，打开trace向前排查主线程是否有阻塞。如下图所示也是因为前面的主线程阻塞导致的，因为destroy只会发生在idle，如果主线程阻塞一直没有idle，就会积压；

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/R2tbEzT3TlOl-wirWRwOuw/en-us_image_0000003600082041.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=3411371734ACBCD4ED9C9C585D5C53596381C459C15ECA6FDBF71F8B3CFF2C80)

  解决方案：可以采用并行化，或者缓存的方式来优化业务逻辑。开发者可参考[其他主线程优化思路](https://developer.huawei.com/consumer/cn/doc/doccenter-app-quality/bpta-time-optimization-of-the-main-thread#其他主线程优化思路)。

  设置子线程优先级的方法有两种，具体可参考：[Priority](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-taskpool#priority)和[QoS开发指导](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/qos-guidelines)。

**问题2：组件未有效复用**

工具通过实时检测组件的复用情况，有效避免组件对象在运行过程中被频繁创建与销毁，从而减少内存回收的频率，提升整体性能。

在测试结果列表中，工具会明确标识出滑动等高频操作中存在创建行为的组件，这些组件可能存在优化空间，建议结合"[自定义组件复用开发实践](https://developer.huawei.com/consumer/cn/doc/doccenter-capabilities/arkts-component_reuse)"机制进行相应调整。组件的复用更新流程与常规状态管理更新方式保持一致，具体可参考[学习UI范式状态管理](https://developer.huawei.com/consumer/cn/doc/doccenter-capabilities/arkts-state-management)。各种复用问题的分析优化可参考[组件复用问题诊断分析](https://developer.huawei.com/consumer/cn/doc/doccenter-capabilities/arkts-diagnosis-component-reuse-issues)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/CVGCWUT5ROiA47OjkFnvNw/en-us_image_0000003600141988.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=A2F03058DC9C6B838F89D4D1A553CB477A33E17D59703D30FF902EF4C29809CC)

**问题3：图片纹理过大**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/lXVzXQoTRCiAnpQMmWUWnQ/en-us_image_0000003600201530.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B2E38A5DAB39BBCC3BA3CD6CF852098DC87ED5B770EF15134FB95280883EFC3)

开发者可以根据**图片组件所在源码文件** ，以及**图片来源**中的路径信息，查找图片并修改；

**图片来源**有5种：

* 代码工程rawfile目录图片路径，可通过点击图片来源超链接直接在IDE中预览。

* 代码工程media目录图片路径，可通过点击图片来源超链接直接在IDE中预览。

* 沙箱图片路径，是应用的独立沙箱空间存储位置。

* 共享媒体库目录图片路径，可被多个应用或用户共同访问的媒体文件存储位置。

* 网络图片路径，可通过点击图片来源超链接直接在浏览器中预览。

**源图尺寸**显示源图的宽(px)×高(px)。

**目标尺寸**显示实际Image组件的宽(px)×高(px)。

**超出尺寸占比**表示源图超过目标尺寸的程度。

图片大纹理检测尺寸大于256*256像素且超出组件尺寸10%的图片建议开发者优化，针对不同来源与种类的图片可以采取每行对应的优化建议进行修改。例如，针对IDE中存放的本地图片可参考[图片资源加载优化](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-texture-compression-improve-performance)，针对沙箱类型的图片可以设置Image组件的[autoResize](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-image#autoresize)为true来让源图尺寸贴近组件尺寸，针对网络图片可以采取webp的压缩手段缩小图片体积，针对Gif图片可以降低每帧分辨率。

### 第3步：验证优化效果

使用合理的优化方案修改工程后，可以再次使AppAnalyzer进行测试，验证优化后的效果。当没有异常信息报告时，表明这次优化达到了预期。

如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/90XC9DpJSV-mF6ZJr9EeIA/en-us_image_0000003600082042.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=C226C737C929E3D614B00AE12BF7ECF107CCD1E330D10A5FA9E51D908FCE191E)

如果问题仍未解决，可以根据建议，进一步分析Trace定位问题，然后选择优化方式。

### 使用Trace分析定位丢帧问题

**录制Frame模板**

发现卡顿丢帧问题后，创建Frame模板进行录制。在录制期间，复现卡顿丢帧场景。具体操作步骤请参见[性能问题定位：深度录制](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/deep-recording)。

录制完成后，在时间轴上拖动鼠标选定要查看的时间段，例如2.5秒的时间区段。选中Frame主泳道，查看Statistics栏，可以发现应用在这个时间段内丢失了16帧，丢帧率为7%。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/QfGYlgfuTmGPV4KHbXsD8A/en-us_image_0000003600141989.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=D4882F5A33E5C14234E81F005A46263803D4ED14C5043718ACE17129AB6146AA)

**认识卡顿帧**

使用Frame Profiler录制了一段Trace。在时间轴上拖动鼠标选定要查看的时间段，选择了一个2.5秒的时间区段。选中Frame主泳道，查看下面的Statistics栏，发现应用在这个时间段内丢失了16帧，丢帧率为7%。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/i-oS1h5eTIywWZ7dp-xvUg/en-us_image_0000003600201531.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=0AC808622383F08800BACF30F3EDD23DA789A9631479FFFDEB5EFC8DCA3A008F)

丢帧问题可能出现在Render Service或App侧。上图中的丢帧主要出现在应用帧，针对这种现象，继续分析，放大右侧图表，选中超时帧查看详细数据。期望时间为8.3毫秒（当前设备为120赫兹），而实际处理时间为8.9毫秒。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/A7gudzfFRBqUGAXoZFHiEA/en-us_image_0000003600082043.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=8A809D34E1C61EE84D99349C914605AC89C33C297476C640277919A098451826)
> 说明
>
> 在"RS Frame"和"App Frame"标签的泳道中，正常完成渲染的帧显示为绿色，出现卡顿的帧显示为红色。其中期望结束时间点之前的部分为浅红色（两条白色竖线区间），超出期望结束时间的部分为深红色，异常帧显示为黄色。

发现问题后，我们接着分析丢帧问题。应用丢帧的原因包括应用本身、系统和硬件层。不同卡顿原因在Trace中的表现各异，识别这些原因需要丰富的经验。

**分析丢帧原因**

分析丢帧问题时，结合App主进程和Render Service渲染进程的Trace数据，先排查系统异常，再分析应用原因。开发者可按以下步骤定位问题：

**1 看线程状态和运行核，看是否被其他进程抢占资源，排除系统侧运行异常。**

从下图可以看到，应用线程大部分时间处于Running状态，无特殊异常，运行在CPU10和CPU11上。

**图7** 丢帧处应用主线程状态

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/0fIoZzeOQMqF1E-W-QG0wQ/en-us_image_0000003600141990.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=83E125CCF13FC90A8A96A964A42AEF1A90A6007238ABFCB860586C2F2D254BA4)

查看关键任务是否在小核上以低频运行。从图8的CPU Slice和Frequency泳道中，可以看到丢帧处的应用线程和前面正常帧类似，主要运行在大核上（该设备0~3号CPU为小核，4~11号CPU为大核）。将鼠标悬停在Frequency泳道上，可以查看CPU的运行频率。

**图8** 丢帧处应用主线程运行核

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/O2gidzj_SoWr__YAUZNYEA/en-us_image_0000003600201532.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=34D6A7D6AF4BB7B0B488453B24162D628D059C9E09A6F399DF08817FC579DA41)

通过分析，应用线程在CPU大核上正常运行，且频率正常。因此，可以排除系统异常。

如果应用线程运行出现以下问题，开发者可以进行[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/?channel=ICS0000)反馈异常。

* 执行频率较低。

* 线程在小核上工作。

* 线程频繁在Running和Runnable之间切换。

* 线程频繁在Running和Sleep之间切换。

* 不重要的线程占用了大核。

> 说明
>
> 出于兼顾高性能、低功耗的需求，多核工程机常采用异构架构设计，根据CPU频率，区分大中小核等。

**2 找到Trace中每一帧耗时的部分，大致定位是App侧问题还是RS侧问题，并结合Trace标签，初步定位原因。**

通过Frame泳道，可以快速发现丢帧位置并完成初步定界：

* App侧出现红色，需要审视UI线程的处理逻辑是否过于复杂或低效，以及是否被其他任务抢占资源。

* 如果是Render Service帧处理出现红色，需要审视是否是界面布局过于复杂。可以借助DevEco Studio内的ArkUI Inspector、HiDumper等工具进一步分析，参考[布局嵌套过深](#布局嵌套过深)示例。

前面示例中的丢帧主要出现在应用侧。针对这种丢帧现象，继续分析。放大右侧图表，选中超时的帧（220#帧）查看详细数据。期望处理时间为8.3ms（当前设备为120Hz），而实际处理时间为8.9ms。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/9ES6eibZT6Wv7SfTTtmCRw/en-us_image_0000003600082044.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=C71708A972312054EF9B436FBC866C3D4B4EA2D06F86E28B0CA0F76BACD2CBAB)

接下来通过Trace查看每一帧的具体耗时，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/w4wLEKA3TB-476ZartWwOg/en-us_image_0000003600141991.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=0CABA9CB2E12B7DFAC5E3E0E85BB64F33EDB66A03ABAB2B243FF783AAFA335D3)图标跳转到卡顿帧应用侧Trace详情，如下图所示。开发者，可以点击泳道信息区的收藏按钮，将应用帧处理的泳道收藏置顶，防止上下文信息丢失。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/j-bmV-0ESpafBtEeOP_SsA/en-us_image_0000003600201533.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=5DAA8CF7EB1CF53338DADE2D6222B67F4A620D12B63143A376A791F0BCC3D7D3)

从上图可见，每个卡顿帧下均通过BuildLazyItem方法构建列表项，且耗时较长。可以推断，列表懒加载时，Item绘制时间较长是导致卡顿的主要原因。在ArkUI Component泳道上，直观可见自定义组件ArticleView的绘制频率高且耗时，频繁绘制组件可能影响应用的帧率。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/1uSNR5zUS1q5O_b3Se-PFg/en-us_image_0000003600082045.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=C3789FB8ED0041505D806411DE52C2681C631152883CE4FA814CF672318E0D19)

在Frame模板中，要查看ArkUI Component泳道，需在泳道录制前手动勾选，如图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/0d6hSsVBRG-pQkmyCqZqqw/en-us_image_0000003600141992.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC62D804702ABBB77BE669360375653737C39CB76CB1847D059016113A07B9B3)

**3 查看ArkTS函数调用栈信息，排查应用代码。**

可以结合Frame Profiler工具，选择ArkTS Callstack泳道查看热点函数，方便地跳转到源码，定位绘制时间较长的自定义组件。如下图所示，可以看到自定义组件ArticleCardView的绘制频繁。下面以220#帧为例子，通过热点函数可以看到其中initialRenderView()和__lazyForEachItemGenFunction()这两个方法比较耗时，占比分别达到52.7%和22.9%，其中绿色的"ArkTS"表示双击该行可以跳转到应用源码。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/lG7fiIP5SC6XaLCP_2G9sA/en-us_image_0000003600201534.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=A782172CE10A1128AB4C27E03F1EC64E7751C8AC24E2B8C7A4E73BB856E9C982)

以initialRenderView函数的耗时为例进行分析，展开函数后，可以看到主要耗时在列表项ListItem的子组件ArticleCardView的创建上。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/bhitGDsQSDWCFEWG1O7xPA/en-us_image_0000003600082046.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=79FB25F40BB32A388B6F4DE8F91A4A3B799E9FB23326AD116FA684FBC35BE9DD)

展开组件函数调用链进行详细分析，通过查看函数调用可以发现，使用了@Prop变量。@Prop装饰的变量会对父组件传入的状态值进行深拷贝，如果@Prop装饰器装饰的变量为复杂对象、类或其类型数组时，会增加状态创建时间并占用大量内存。双击跳转到源码，可以看到自定义组件ActionButtonView中确实使用了@Prop装饰器变量。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/F7R5_zODR-mEfEqyXHYjyw/en-us_image_0000003600141993.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=F4E7B7E512396D0D560450623C70C2AC3DD2E712BE1D9D8EF31B940A2E25131B)

其它函数的详细调用和耗时情况在此不再一一列举。

**选择优化方案**

选择优化方案需要一些经验的积累，开发者可以参考一些[性能优化](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-performance-optimization)的最佳实践，来选择相应的优化方法。

对丢帧问题进行优化。根据前面的分析结果，从两方面解决卡顿问题：

* 使用组件复用能力@Reusable来减少组件的频繁创建。可复用组件从组件树上移除时，会进入到一个回收缓存区。后续创建新组件节点时，会复用缓存区中的节点，节约组件重新创建的时间。

* 简化组件创建的逻辑，使用更高效的@Builder来构建列表项Item的子组件，替代原有@Component自定义组件的方式。此外使用@Builder以后，就不需要使用@Prop变量了，从而减少了数据的深拷贝耗时。

优化后的示例代码如下：

```TypeScript
@Component
struct DiscoverView {
  // ...

  build() {
    List() {
      ForEach(this.dataSource, (item: LearningResource) => {
        ListItem() {
          ArticleCardView()
            .reuseId('article')
        }
      }, (item: LearningResource) => item.id.toString())
    }
  }
}

// ...
// Add @Reusable Decorator Use Component Reuse
@Reusable
@Component
export struct ArticleCardView {
  // ...
  aboutToReuse(params: Record<string, Object>): void {
    // ...
  }
  Row() {
    ActionButtonBuilder()
    ActionButtonBuilder()
    ActionButtonBuilder()
  }
  build() {
    // ...
  }
}


// Build subcomponents using @Builder
@Builder
function ActionButtonBuilder() {
  // ...
}
```

## 常见丢帧问题

下面列举了一些常见的丢帧问题及其对应的Trace，并提供了一些优化方案，便于开发者识别和定位问题。

### 自定义动画丢帧问题

在播放或生成动画时，画面停滞导致帧率降低的现象称为动画丢帧。

播放动画时，系统必须在一个刷新周期内完成动画曲线计算和组件布局绘制。建议使用系统提供的动画接口，设置曲线类型、终点位置和时长，即可满足常用动画需求，减轻UI主线程的负载。

下面使用了自定义动画，动画曲线的计算过程可能会增加UI线程的负载，从而导致丢帧。

```TypeScript
@Entry
@Component
struct AnimationDemo1 {
  @State widthSize: number = 200;
  @State heightSize: number = 100;
  @State flag: boolean = true;

  computeSize() {
    let duration = 2000;
    let period = 16;
    let widthSizeEnd = 0;
    let heightSizeEnd = 0;
    if (this.flag) {
      widthSizeEnd = 100;
      heightSizeEnd = 50;
    } else {
      widthSizeEnd = 200;
      heightSizeEnd = 100;
    }
    let doTimes = duration / period;
    let deltaHeight = (heightSizeEnd - this.heightSize) / doTimes;
    let deltaWidth = (widthSizeEnd - this.widthSize) / doTimes;
    for (let i = 1; i <= doTimes; i++) {
      let t = period * (i);
      setTimeout(() => {
        this.heightSize = this.heightSize + deltaHeight;
        this.widthSize = this.widthSize + deltaWidth;
      }, t);
    }
    this.flag = !this.flag;
  }


  build() {
    Column() {
      Button('click me')
        .onClick(() => {
          let delay = 500;
          setTimeout(() => {
            this.computeSize();
          }, delay);
        })
        .width(this.widthSize)
        .height(this.heightSize)
        .backgroundColor(0x317aff)
    }.width('100%')
    .margin({ top: 5 })
  }
}
```

使用Frame Profiler录制Trace，可以看到动画帧率为63fps，而当前设备支持120Hz的刷新率。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/aHk-E0mFTBuxphs9hdD2yQ/en-us_image_0000003600201535.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=062B284758AB4821CF035210BB3FD63FDFF26BB03E173D12BE594211B71CB71A)

建议开发者使用系统属性动效API实现动效功能，下面以属性动画为例：

```TypeScript
@Entry
@Component
struct AnimationDemo2 {
  @State widthSize: number = 200;
  @State heightSize: number = 100;
  @State flag: boolean = true;

  build() {
    Column() {
      Button('click me')
        .onClick(() => {
          if (this.flag) {
            this.widthSize = 100;
            this.heightSize = 50;
          } else {
            this.widthSize = 200;
            this.heightSize = 100;
          }
          this.flag = !this.flag;
        })
        .width(this.widthSize)
        .height(this.heightSize)
        .backgroundColor(0x317aff)
        .animation({
          duration: 2000,
          curve: Curve.Linear,
          delay: 500,
          iterations: 1,
          playMode: PlayMode.Normal
        })
    }
    .width('100%')
    .margin({ top: 5 })
  }
}
```

使用Frame Profiler录制优化后的Trace，动画帧率提升至116.9fps。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/D45u64svRqKZ2S4_RXrDog/en-us_image_0000003600082047.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B21D0C727A3964872921CCCB1D6087FF9B9D0CBA9248306F161CE58547F727E)

### 布局嵌套过深

视图的嵌套层次会影响应用性能。在120Hz刷新率的设备上，每8.3ms刷新一帧。如果视图嵌套层次多，可能无法在8.3ms内完成屏幕刷新，导致丢帧卡顿，影响用户体验。推荐移除多余嵌套层次，使用相对布局（RelativeContainer），缩短组件刷新时间。

以下示例在列表中加载了2000条数据，子组件ChildComponent的布局嵌套了20层Stack组件。

```TypeScript
class MyDataSource implements IDataSource {
  private dataArray: string[] = [];

  public pushData(data: string): void {
    this.dataArray.push(data);
  }

  public totalCount(): number {
    return this.dataArray.length;
  }

  public getData(index: number): string {
    return this.dataArray[index];
  }

  registerDataChangeListener(listener: DataChangeListener): void {
  }

  unregisterDataChangeListener(listener: DataChangeListener): void {
  }
}

@Entry
@Component
struct StackDemo1 {
  // The LazyForEach data initialization process is omitted here.
  private data: MyDataSource = new MyDataSource();

  build() {
    List() {
      LazyForEach(this.data, (item: string) => {
        ListItem() {
          ChildComponent({ item: item })
        }
        .reuseId('child')
      }, (item: string) => item)
    }.cachedCount(5)
  }
}

@Reusable
@Component
struct ChildComponent {
  @State item: string = '';

  aboutToReuse(params: Record<string, Object>): void {
    this.item = params.item as string;
  }

  build() {
    Stack() {
      Stack() {
        // Stack nesting is omitted here
        Text(this.item)
          .fontSize(50)
          .margin({ left: 10, right: 10 })
      }
      // ...
    }
  }
}
```

使用Frame Profiler进行录制，直接查看应用侧的Trace数据，具体分析步骤请参见前面的丢帧问题分析思路章节。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e/v3/GC2E4iaMTley6TU-U9WGow/en-us_image_0000003600141994.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=BFFC48EAC352E592E855D97A177675CFEA496EE335A7906B21882D70A1ED1DCB)

结合卡顿帧对应时间段的Trace数据，定位到FlushLayoutTask耗时过长。其作用是重新测量和布局所有Item，Measure方法耗时较长。卡顿原因可能是布局处理逻辑复杂或低效。

开发者可以使用ArkUI Inspector，在DevEco Studio上查看应用在真机上的UI显示效果。利用ArkUI Inspector工具，开发者可以快速定位布局问题或其他UI相关问题。效果图如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/h9-bLuhyS3CdQi2r6zfZLw/en-us_image_0000003600201536.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A4EF80F9E945E0069FE20C5C3E835D2E8104D26D07DDD113D435AFD5A64DEFF)

可以直观看到Item的嵌套较深。接下来，减少不必要的嵌套以解决丢帧问题。示例代码如下：

```TypeScript
@Reusable
@Component
struct ChildComponent {
  @State item: string = '';

  aboutToReuse(params: Record<string, Object>): void {
    this.item = params.item as string;
  }

  build() {
    Stack() {
      Text(this.item)
        .fontSize(50)
        .margin({ left: 10, right: 10 })
    }
  }
}
```

再次使用Frame Profiler进行录制，可以看到丢帧问题已经解决。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/detpadj1RDi9gr2si9TTLA/en-us_image_0000003600082048.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA0AB6FE0A260385693E9E5657A848B7A3470272A5097A734C8580894EEC2951)

### 主线程中执行冗余和耗时操作

避免在主线程中执行冗余或耗时操作，这可能导致UI渲染阻塞，引起界面卡顿或掉帧，尤其在高频回调中。参考[主线程耗时操作优化](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-time-optimization-of-the-main-thread)。

## 丢帧问题优化建议

图形渲染流程包括两个关键步骤：应用侧生成界面描述数据结构，Render Service进行绘制。这两个步骤中可能出现AppDeadlineMissed和RenderDeadlineMissed卡顿。AppDeadlineMissed通常由应用逻辑处理代码效率低下引起，可结合Trace数据和热点函数分析；RenderDeadlineMissed可能由界面结构复杂或GPU负载过大引起，可使用ArkUI Inspector工具和HiDumper命令行工具辅助分析。

针对常见的丢帧问题，以下列出了一些优化建议：

* 尽量减少布局的嵌套层数，[合理使用布局组件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-layout-optimization-guidance#合理使用布局组件)，使用[相对布局 (RelativeContainer)](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-layout-development-relative-layout)来减少层级。

* 使用[组件复用](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-best-practices-long-list#组件复用)减少组件的重复创建与渲染。

* 合理管理状态变量，精准控制组件更新范围，避免冗余刷新。具体参考[学习UI范式状态管理](https://developer.huawei.com/consumer/cn/doc/doccenter-capabilities/arkts-state-management)。

* 使用LazyForEach加载长列表，具体优化方法可以参考[长列表加载丢帧优化](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-best-practices-long-list)。

* 使用系统提供的动画接口，避免动画丢帧。

* 优化主线程中的耗时操作，具体可以参考[主线程耗时操作优化](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-time-optimization-of-the-main-thread)。


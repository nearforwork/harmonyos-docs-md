# 开发态快速定位AppFreeze冻屏

## 概述

当应用发生冻屏时，开发者通常会观察到以下现象：

1. 界面无响应：应用界面点击无效、画面静止、无法响应用户操作（如滑动、点击按钮等）。
2. 系统弹窗提示：持续超过3秒后，系统会上报警告；超过6秒后，系统判定为冻屏并弹出"应用未响应"对话框，提示用户等待或关闭应用。
3. 应用闪退或强制终止：若冻屏状态持续，系统为保障整体流畅度，可能会强制终止该应用进程，导致应用闪退。
4. 日志特征：在系统或应用日志中会出现特定的故障类型关键字，如THREAD_BLOCK_6S（应用主线程冻屏超时）、APP_INPUT_BLOCK（用户输入响应超时）。

本文将通过高频冻屏场景及分析案例，协助开发者快速定位冻屏问题。

## 高频冻屏场景

### THREAD_BLOCK_6S（应用主线程冻屏超时）

* **触发条件**
  1. 如果主线程超过3秒未执行判活检测任务，系统会上报THREAD_BLOCK_3S警告事件，并抓取一次瞬时堆栈（Warning栈）。
  2. 如果主线程超过6秒仍未执行判活检测任务，系统则判定主线程已冻屏，上报THREAD_BLOCK_6S主线程冻屏事件，并抓取最终堆栈（Error栈）。
  3. 两个事件匹配后，系统会生成完整的应用冻屏日志，并通常会强制终止应用。
* **根本原因**

  这表明应用主线程长时间阻塞，无法处理新任务。常见原因包括在主线程执行耗时计算、同步网络请求、大文件IO或复杂UI渲染。此外，死锁或消息队列中高优先级任务过多，也会导致系统无法及时调度watchdog任务。

### APP_INPUT_BLOCK（用户输入响应超时）

* **触发条件**

  如果应用侧的回执超时，系统即判定为用户输入响应超时，上报APP_INPUT_BLOCK故障。
* **根本原因**

  主线程繁忙或阻塞，导致无法及时处理输入事件。

## 标准化排查流程

冻屏检测会生成故障日志，其中包含冻屏堆栈（3s Warning栈和6s Error栈）。

1.**获取冻屏日志**

通过DevEco Studio的底部FaultLog模块或触发冻屏现象时DevEco Studio右下提示框直接跳转至FaultLog。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/sSle_SzUSjmBzFHIsRuOcg/zh-cn_image_0000002800685256.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=A670404A516D75A21101742D92690D909A2F643F5C05B2E09222A6F8E2C862C9 "单击放大")

2.**查看信息分析故障类型**

进入Fault Analysis页签查看Freeze type。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/M-qM4vLMQsalm3anuQY7ng/zh-cn_image_0000002800685264.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=65063C94BD18D6A4E90BE541230D3BF3F0CF2FB4560A4822130F5DE23002251F "单击放大")

* THREAD_BLOCK_6S：应用主线程冻屏超时（前台6秒，后台21秒）。
* APP_INPUT_BLOCK：用户输入响应超时。

3. **分析主线程堆栈**

查看Sampling Stack定位故障指向，根据场景不同会存在没有采样栈的情况，有采样栈时需要检查采样栈是否一致。

* 采样栈一致：主线程阻塞需要分析堆栈信息。
* 采样栈不一致：如果占比超30%采样栈相同则确认为主线程繁忙，分析30%以上的堆栈定位；没有超30%采样栈时建议结合APMS大数据分析。
* 没有采样栈场景：查看3s/6s Compare页签对比3s和6s堆栈是否一致，一致时确认为主线程阻塞，分析3s/6s堆栈定位。不一致时说明主线程任务还在执行，无法确认卡死栈，需结合APMS大数据分析。

4.**优化代码修复问题**

结合指向的业务路径和系统负载信息，推断导致主线程繁忙或阻塞的业务代码逻辑并优化修复。

冻屏问题的标准化排查流程如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/OTwbyzDiRUGAN8PUb-nk1A/zh-cn_image_0000002829085175.jpg?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A9C8DC0D544F34FD8FE101481B39D81A39704B2E62B191522FAD69770EEFA2D "单击放大")

## 冻屏分析案例

### 案例背景

开发者测试应用时（如点击按钮、滑动屏幕、按键），应用界面完全无反应，仿佛"冻结"了一般。持续等待约5秒后，系统终止应用进程或弹出"应用无响应"提示框。

### 分析流程

1. **配置获取App冻屏增强日志**

   查看采样栈数据之前，需要在AppScope/app.json5文件中配置如下环境变量，获取App冻屏增强日志。

   ```screen
   "appEnvironments": [
     {
       "name": "DFX_APPFREEZE_LOG_OPTIONS",
       "value": "mainthread_sampling:enable"
     }
   ]
   ```

2. **查看FaultLog**

   打开FaultLog窗口，双击app冻屏日志，查看FaultLog头部的Event、Timestamp及Reason字段可以初步定位场景。

   如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/zhNv0hPbTkOsmkEDFe2FKQ/zh-cn_image_0000002829205117.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=9BBE2921C12A83A1B8960EC72249AB1B51290CF072843A1525960F37233D39A6 "单击放大")

3. **查看** **Fault Analysis**

   Fault Info右侧会出现Fault Analysis页签，点击Fault Analysis页签，会展示结构化的日志信息。

   查看Freeze type确认场景为THREAD_BLOCK_6S（主线程卡死超时）。

   如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/XcCo9aq_QYuQD5QO_mUbog/zh-cn_image_0000002829085169.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=67B30CAF423BD3F44161BB48750240E72FF199608168C22695F310C92D627220 "单击放大")

   **对比3秒（Warning）和6秒（Error）的堆栈**
   * 3秒和6秒的栈不一致：说明线程仍在执行业务代码，可能是任务过重导致主线程繁忙，需结合采样栈进一步确认。如下图所示： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/W8acqiFpQu2YaXO4Qde3ew/zh-cn_image_0000002800525302.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB456420833AB6BE431DCDE468E30B7CEB6C994C499BA1C2A246CB6257843933 "单击放大")

4. **分析Sampling Stack**

   Sampling Stack页签展示应用堆栈（绿色标识）和系统堆栈（蓝色标识）。如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/iUK_nnUITRu74R0UK6JR-Q/zh-cn_image_0000002800525310.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE4BB2483A1A78BEB40E599B14D74BF38ABEFA586602438B0857916CEF49687C "单击放大")

   点击切换图表类型按钮，可切换到堆栈火焰图，并通过不同颜色标识堆栈类型。其中红色代表异常堆栈，图中异常堆栈指向业务Page，结合前面步骤3s/6s堆栈不一致的场景，此时需要定位Page中导致主线程繁忙的业务逻辑。如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/whglik0lTAe6SP4uCdFHHQ/zh-cn_image_0000002800685250.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=61DD83818D94660E5B8F5036F0EB26796E57299DDB6625B7DE383D721642C3A3 "单击放大")

   开发者检查对应业务代码后，可发现两处导致主线程繁忙的严重问题。

   1. 这是一个空循环，在主线程上持续运行3秒**，**循环体内没有任何操作，纯粹占用CPU资源。在此期间，主线程完全阻塞，无法响应任何UI事件、触摸输入或渲染更新。

   2. 超大规模的同步I/O操作。

   如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/HFtu9Ry7S-aSPSFv5qFiwA/zh-cn_image_0000002829085167.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=ADB4CB3E709C9BAF190A76B46567C3C80A3FDEF78D719339A7D1DB815F7F28FB "单击放大")

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/vlDw3TUzT4qW19goe1KsWA/zh-cn_image_0000002829205111.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=6113F34A9463722A7B12CAA2A99EA66AB72792BF76BFDA95346A5E9895EEE1CB)

### 优化修复

1. 移除忙等待循环。

2. 使用异步API替代同步API。

3. 根据实际需求设置合理的循环次数。

如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/zwR7QEWfSLqPoTcnx_G_jw/zh-cn_image_0000002800525308.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=58D4355CC7B8112C5A5D8DCBBFBF015431A191F79605378FF96358D751F9D10D "单击放大")

## 常见修复建议

根据问题特征，冻屏根因可分为以下几类：

1. 应用代码问题：如执行耗时函数、内存泄漏导致频繁GC、高优先级任务过多。优化方法包括将耗时操作移至子线程、减少内存泄漏、合理控制任务优先级。
2. 死锁问题：堆栈显示持锁等待。需检查代码中的锁使用，避免循环等待。
3. 调度问题：trace显示主线程长时间runnable。需调整任务优先级或联系调度域协助。
4. 系统库或IO问题：堆栈卡在系统库调用或IO操作。需排查系统库接口的耗时或IO阻塞情况。


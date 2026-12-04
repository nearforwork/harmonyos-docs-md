# FaultLog

当应用运行发生错误使应用进程终止时，应用将会抛出错误日志以通知应用崩溃的原因，开发者可通过查看错误日志分析应用崩溃的原因及引起崩溃的代码位置。

FaultLog由系统自动从设备进行收集，包括如下几类故障信息：

* AppFreeze：应用冻屏。
* CPP Crash：C/C++运行时崩溃。
* JS Crash：JS运行时崩溃。
* System Freeze：系统无响应。
* [ASan](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-asan)（Address-Sanitizer）：C/C++内存错误检测。
* [HWASan](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-hwasan)（Hardware-Assisted Address Sanitizer）：硬件辅助的C/C++内存错误检测。
* [TSan](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-tsan)（ThreadSanitizer）：C/C++线程数据竞争检测。
* [UBSan](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-ubsan)（Undefined Behavior Sanitizer）：C/C++未定义行为检测。

> 说明
>
> 调试模式（debug和attach）下，DevEco Studio会屏蔽当前工程的AppFreeze和System Freeze等超时检测，避免调试过程出现超时检测影响开发者调试。
>
> 当前支持屏蔽的AppFreeze故障类型：
>
> * THREAD_BLOCK_3S/THREAD_BLOCK_6S：应用主线程卡死检测，卡住3秒/6秒。
> * APP_INPUT_BLOCK：输入响应超时。
>
> 当前支持屏蔽的System Freeze故障类型：
>
> * LIFECYCLE_TIMEOUT：app、ability生命周期切换超时。

## 查看FaultLog日志

### 查看设备历史抛出的FaultLog日志

点击鸿蒙电脑DevEco Studio底部![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f/v3/v5dJqfnxQS2Rtgf8C6v3-A/zh-cn_image_0000002820681109.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=D851BEF02E35AB284FB63BFE25D29CD4B2907454106ABCF85314840D46286A26 "点击放大")图标打开日志面板，选择FaultLog，将显示当前选中设备抛出的所有FaultLog日志。

FaultLog故障信息左侧按照**应用/元服务包名 > 故障类型 > 故障时间**结构组成，选中具体的故障日期，则会在右侧展示详细的故障信息，并对部分关键信息进行高亮展示，便于开发者进行故障定位。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/_w_wkXCCR5GSn17gcF7WdA/zh-cn_image_0000002820681105.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=97EBF1B15CC380C97B142D538D25C5FDF3B673EFCA140F4346E86E65EB681B6D)

### 查看设备实时抛出的FaultLog日志

当设备抛出FaultLog日志时，DevEco Studio将会弹出消息提示框，点击**Jump To Log**即可跳转至FaultLog窗口查看日志信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/8wI1m9J2TxmXomM4kDkLTA/zh-cn_image_0000002820681107.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B08F1071ED9EA20889BEA8007AB932783D79FABCEE16D1F782A4348CE9E9A51)

### 自动定位到最新FaultLog日志

在FaultLog窗口点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/c6XRxNZxSMGTp0ybDc6NEA/zh-cn_image_0000002820681113.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=E8332CD27B2DB4A07FC19E8D1332887A30EC9ADB05F5497A0377AB2F322DEF51)按钮，将自动选中当前最新的日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/WbiUL98rQbGLC3sBQyrLJA/zh-cn_image_0000002791841178.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=213A0F28D051EDEAF9DE2C7A0C32E5060BAA7DFDE809139D67A4E01D48B9F75A)

### 跳转至引起错误的代码行

若抛出的FaultLog中的堆栈信息中的链接或偏移地址指向的是当前工程中的某行代码，该段信息将会被转换为超链接形式，点击后可跳转至对应代码行。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/As7R90mQRUKHpUDCoRUMbg/zh-cn_image_0000002791841174.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=9BC05CEB5364E4F47B4D91CDD32908A28D9BEE9BA2587AFA499082E227393A7E)

## 导出日志

开发者可将当前显示的日志信息保存到本地，以便进一步分析。可根据需要选择保存当前选中节点的日志或保存所有日志。

* 保存当前选中节点的日志：
  * 在当前选中节点右键点击**导出故障日志** 。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/UJWSCdIjQISiEiCpOilhTw/zh-cn_image_0000002820681111.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=76E56F69DEE64F0A9773C09578F53D1E75E9265AE5F7DE5F8633FB2C9012208A)
  * 点击**导出** 按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/s3jlH7VaRcqIxs5CVWH10w/zh-cn_image_0000002791841176.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=446831013132885C31202D03E383BF4CA3F5E352E82CBB70AD5BC8322F7B2F15)，弹出子选项后进一步点击**导出选中的故障日志** 。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/fP_-omijRh2cxFz1Tc95dg/zh-cn_image_0000002820681115.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=FEAAE229DA10F515525A5DBD1860EB84AD9D8B1A71CB17DED1B6FB69A1A1ED56)

* 保存所有日志：点击**导出** 按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/6rQwhnoXQSKbiTLB5lsSCw/zh-cn_image_0000002791841170.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=54ADD251CD0A94F7DBF3F3D6A78205A45E1E4154BEFA79CBDC8A6CAF7A74CB6C)，弹出子选项后进一步点击**导出所有故障日志** 。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/lwD-utR9TNSazjXmhLce3w/zh-cn_image_0000002791841172.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=425792B354ABA9BDD41F59BC92B76255877B32D6DC15C5267D4688178A0897EE)


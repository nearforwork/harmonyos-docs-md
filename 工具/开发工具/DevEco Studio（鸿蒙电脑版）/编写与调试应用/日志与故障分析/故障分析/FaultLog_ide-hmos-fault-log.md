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

点击鸿蒙电脑DevEco Studio底部![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/EcEd05y6RjqO8Jh6_OtLlw/zh-cn_image_0000002827031117.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=81171CB2F9827E98120FA8016733D67A7790F64E49FC5556D32EEBDA93D9C169 "单击放大")图标打开日志面板，选择FaultLog，将显示当前选中设备抛出的所有FaultLog日志。

FaultLog故障信息左侧按照**应用/元服务包名 > 故障类型 > 故障时间**结构组成，选中具体的故障日期，则会在右侧展示详细的故障信息，并对部分关键信息进行高亮展示，便于开发者进行故障定位。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/YzXTUAE-TVe8ORxg2XUKow/zh-cn_image_0000002798751154.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=2CB783F3569B482794E669F5E51AE0DCD739BA2E7552ACA9CD922BEEEB41F92E)

### 查看设备实时抛出的FaultLog日志

当设备抛出FaultLog日志时，DevEco Studio将会弹出消息提示框，点击**Jump To Log**即可跳转至FaultLog窗口查看日志信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/e1Vfzmc6SLy4tnQbpJXD5Q/zh-cn_image_0000002827191073.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=70207F9CAA4E109AFF9796EB3855F81BD7C758DF492C6677C3FA3F86B4A4F21E)

### 自动定位到最新FaultLog日志

在FaultLog窗口点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/jWYJ3zSUQ3Oy5wj90uNuuw/zh-cn_image_0000002827031121.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=0BFFEE73DCDD34D55D1E0EF8DFC79773237615D27D1A1158FB4B33EB35AC0812)按钮，将自动选中当前最新的日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/LUV9_mGoQ66Wp40r0VQbfA/zh-cn_image_0000002827191081.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=761706EA784294E344CE265FD54B5DB502DCC5711115FB4DC3D8CC1088642B37)

### 跳转至引起错误的代码行

若抛出的FaultLog中的堆栈信息中的链接或偏移地址指向的是当前工程中的某行代码，该段信息将会被转换为超链接形式，点击后可跳转至对应代码行。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/w2bus7YKRSu5bI7SAglVFw/zh-cn_image_0000002798591238.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=2191953CA369FF6132D3C04451C676D0504DCD435C523780117605ED6A5D44F9)

## 导出日志

开发者可将当前显示的日志信息保存到本地，以便进一步分析。可根据需要选择保存当前选中节点的日志或保存所有日志。

* 保存当前选中节点的日志：
  * 在当前选中节点右键点击**导出故障日志** 。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/VIcBJhGmRu675nGUXNwgiw/zh-cn_image_0000002798751152.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=4944C84F6C3BDE6AACE25D28E229AA180D01F8C4C5D455D453C7E8DC817A6153)
  * 点击**导出** 按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/uNPbt3nhQOaV2QLH03PCpg/zh-cn_image_0000002798591234.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=3553A349E127B513D1170D52BDCA370971FAACF5168BA75BD3B6BC4A773AF4E9)，弹出子选项后进一步点击**导出选中的故障日志** 。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/zIgQwlQWQReeVV1ChHUCtg/zh-cn_image_0000002827191077.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=4156ADA9DE305696ED8400157A95C6CDE0C3108ED1809FDD49AE4A27AE0B7F0E)

* 保存所有日志：点击**导出** 按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/JMkPbH2uT7eGm8Yr4k8G9w/zh-cn_image_0000002798591232.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA1D8CE9C9CC3F6A2549049187A370E10D4B32C76E29717B0E5DCD1DF613B948)，弹出子选项后进一步点击**导出所有故障日志** 。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/tnVXXQyXTteV_6xRKfO-_g/zh-cn_image_0000002827031125.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=F968B9784D8EA9834CC5F26F9FA9A68715D1CDDF1B5ACF5B77ED214C108E1EBD)


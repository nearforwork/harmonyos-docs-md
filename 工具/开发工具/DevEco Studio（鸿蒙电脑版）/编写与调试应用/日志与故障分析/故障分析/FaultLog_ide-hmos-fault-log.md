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

点击鸿蒙电脑DevEco Studio底部![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/Fwqb3oxdQg-datH2WGVKdA/zh-cn_image_0000002827031117.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=C9FE3DD9A7FC2B71C4E3DED0434B2BEDC1BD8670FF055381FA5FF042CFDCCA53 "单击放大")图标打开日志面板，选择FaultLog，将显示当前选中设备抛出的所有FaultLog日志。

FaultLog故障信息左侧按照**应用/元服务包名 > 故障类型 > 故障时间**结构组成，选中具体的故障日期，则会在右侧展示详细的故障信息，并对部分关键信息进行高亮展示，便于开发者进行故障定位。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0d/v3/TQWIN_NfRd6GkYlTzA0fRQ/zh-cn_image_0000002798751154.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=C4A68DEA88D64A0160DB7ADAEB2B7BBCF63287FFABA01657F0F190B8A83A20FA)

### 查看设备实时抛出的FaultLog日志

当设备抛出FaultLog日志时，DevEco Studio将会弹出消息提示框，点击**Jump To Log**即可跳转至FaultLog窗口查看日志信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/pz_jf8KsRx2tkSCDjkmPFg/zh-cn_image_0000002827191073.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=AEAD4A840152A56950D8A14EADE4B2B512CAA97ABCD36CCA958908E98BB8EE88)

### 自动定位到最新FaultLog日志

在FaultLog窗口点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/fI8WK_GpRACUH2y__c0UPg/zh-cn_image_0000002827031121.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=31A49BC74FA73A18C7FAA9AC47019EAA37CA2ED2CBDC7E0B8E456B925BBE79B8)按钮，将自动选中当前最新的日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/dwsFfcYgQ26ifw4VI4r-Ew/zh-cn_image_0000002827191081.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=8BFD980CA6F1592DDD802AEEBC3C66781CCEDC5B05423E9D4829E92C982CCF7E)

### 跳转至引起错误的代码行

若抛出的FaultLog中的堆栈信息中的链接或偏移地址指向的是当前工程中的某行代码，该段信息将会被转换为超链接形式，点击后可跳转至对应代码行。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/vgJDjZfRS3uefhees0mb4A/zh-cn_image_0000002798591238.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=E5558CB611CE014343A2BEDC8D4BD8F6DD3849F8B26FA27B79999F29D161678C)

## 导出日志

开发者可将当前显示的日志信息保存到本地，以便进一步分析。可根据需要选择保存当前选中节点的日志或保存所有日志。

* 保存当前选中节点的日志：
  * 在当前选中节点右键点击**导出故障日志** 。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/euXhKVpMR8-3l714zG7aSg/zh-cn_image_0000002798751152.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=28449E6F8207A2BFC7C7812BB0781407B60E29467FA929328EBACD5424BA3DBD)
  * 点击**导出** 按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/s7kMKTvbQsy609FfYjqYpw/zh-cn_image_0000002798591234.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=EAF1076C32F13271ED36276FD518E7BACDCB8B2AF43F015D0F8304C8A2BCBA1A)，弹出子选项后进一步点击**导出选中的故障日志** 。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/9CFxyw_LSwaPixO0TsNNgg/zh-cn_image_0000002827191077.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=2C3F2E28E2B43A438AB70F31F63B71AB40593E44134C260FE17016F41254033A)

* 保存所有日志：点击**导出** 按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/eVUcG1FvSq2kT1ZmOJ6mrg/zh-cn_image_0000002798591232.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=270A8CA26E7126972D36031073A13880304BCD8BAD89910756140A9ECA2FA5D5)，弹出子选项后进一步点击**导出所有故障日志** 。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/BWiIjKCrSt-yochlVxCWUA/zh-cn_image_0000002827031125.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E8AFDF69B0A707A2E7B568BD54A5EC93BA278BC1DE2072F7E2A4C3F7127C16B)


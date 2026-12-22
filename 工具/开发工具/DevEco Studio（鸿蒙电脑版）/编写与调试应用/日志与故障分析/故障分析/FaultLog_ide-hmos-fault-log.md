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

点击鸿蒙电脑DevEco Studio底部![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/tw9dwhOxSKiCgTe2JHIeRQ/zh-cn_image_0000002810167140.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=7232EED739E70B89A1F3A94BAE6D48181B322233147FDBB9FB14C665FB32FA48 "单击放大")图标打开日志面板，选择FaultLog，将显示当前选中设备抛出的所有FaultLog日志。

FaultLog故障信息左侧按照**应用/元服务包名 > 故障类型 > 故障时间**结构组成，选中具体的故障日期，则会在右侧展示详细的故障信息，并对部分关键信息进行高亮展示，便于开发者进行故障定位。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/mTVED_DDRSK8Vjyc0g_nVA/zh-cn_image_0000002838447069.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=B0355167792F8A7E2419BB6AACDFBA0086BC00A0D32F9F5EB8347D14AD3AA175)

### 查看设备实时抛出的FaultLog日志

当设备抛出FaultLog日志时，DevEco Studio将会弹出消息提示框，点击**Jump To Log**即可跳转至FaultLog窗口查看日志信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/Q6VUaZrRTsqqA439GKISJg/zh-cn_image_0000002810167138.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=E436A58DBD4AE4573ADB65FCCA34FAB8482E0509F86A99A227B8C60FF2199636)

### 自动定位到最新FaultLog日志

在FaultLog窗口点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/m_Wb0qNkSgWn9KLlh6cCbw/zh-cn_image_0000002810327124.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=0FC44BFB5AFD6421C971A7253B9163EE797205FC1C74C2DBBC6EFC21E8A4A82C)按钮，将自动选中当前最新的日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/i9bT3JlHRHmwYeeNdJ_JTg/zh-cn_image_0000002838447063.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=30130D431499E2CFD6262E6A67E9EE66A7536C8912FCBD5BA3013D66635ADE12)

### 跳转至引起错误的代码行

若抛出的FaultLog中的堆栈信息中的链接或偏移地址指向的是当前工程中的某行代码，该段信息将会被转换为超链接形式，点击后可跳转至对应代码行。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/C-ApY_-LR_yrhiuqB8u04w/zh-cn_image_0000002838447065.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=E3E5E556221875F8DACE12E300AE4F7A295F33A8660B096E37E3FB3BF6B0E92B)

## 导出日志

开发者可将当前显示的日志信息保存到本地，以便进一步分析。可根据需要选择保存当前选中节点的日志或保存所有日志。

* 保存当前选中节点的日志：
  * 在当前选中节点右键点击**导出故障日志** 。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/YbyTcTkaScye6-rGxOYrLw/zh-cn_image_0000002838367057.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D9A74E5E9188EF92E287688BF5A157388893FC635338A2C85834E3C9984C68B)
  * 点击**导出** 按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/72Hl5m_GQ46Ya5TrI1e9Ag/zh-cn_image_0000002810327122.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=B30993AE3FFA6482CC74F93B6939E1E39471BED7B6F2C0CDA2240E4C2238667C)，弹出子选项后进一步点击**导出选中的故障日志** 。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/UnPc4qfrTr-T4WsVFf5Iog/zh-cn_image_0000002838367053.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=C292FA01F5FDCD3CDB896D55B77C100203C4A38561FEF6454B00F4D071597FD7)

* 保存所有日志：点击**导出** 按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/ydOeIxjSQZ2vmuRKXjMLKw/zh-cn_image_0000002838367055.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E10DB9D5EAEBC65D3C420451CDA85DF94B5F44DBF228FAC5F52D04F3A0DBB33)，弹出子选项后进一步点击**导出所有故障日志** 。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/P4vPzVg-Q--xrhV4VPsiJA/zh-cn_image_0000002838447067.png?HW-CC-KV=V1&HW-CC-Date=20261219T031106Z&HW-CC-Expire=31536000000&HW-CC-Sign=2AFC504147932E516A4650DBD48D39EB2D85750A386A2B82CACD7DFE5052445C)


# FaultLog

当应用运行发生错误导致应用进程终止时，应用将会抛出错误日志以通知应用崩溃的原因，开发者可通过查看错误日志分析应用崩溃的原因及引起崩溃的代码位置。

FaultLog由系统自动从设备进行收集，包括如下几类故障信息：

* [AppFreeze](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-faultlog-appfreeze)
* CPP Crash
* JS Crash
* System Freeze
* [ASan](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-asan)
* [HWASan](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hwasan)
* [TSan](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-tsan)
* [UBSan](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-ubsan)

> 说明
>
> 调试模式（debug和attach）下，DevEco Studio会屏蔽当前工程的App Freeze和System Freeze等超时检测，避免调试过程出现超时检测影响开发者调试。
>
> 当前支持屏蔽的App Freeze故障类型：
>
> * THREAD_BLOCK_3S/THREAD_BLOCK_6S：应用主线程卡死检测，卡住3秒/6秒。
> * APP_INPUT_BLOCK：输入响应超时。
>
> 当前支持屏蔽的System Freeze故障类型：
>
> * LIFECYCLE_TIMEOUT：app、ability生命周期切换超时。

## 查看FaultLog日志

### 查看设备历史抛出的FaultLog日志

打开FaultLog窗口，将显示当前选中设备抛出的所有FaultLog日志。

FaultLog故障信息左侧按照**应用/元服务包名 > 故障类型 > 故障时间**结构组成，选中具体的故障日期，则会在右侧展示详细的故障信息，并对部分关键信息进行高亮展示，便于开发者进行故障定位。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/BEqMTghBQB-OD6LgsnWHOQ/zh-cn_image_0000002792863822.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=C558A793BCCBC9D4E2C45C7200D51EC1D74E71B80D1EE234DF9247CF5D3B75B0)

### 查看设备实时抛出的FaultLog日志

当设备抛出FaultLog日志时，DevEco Studio将弹出消息提示框，点击**Jump to Log**即可跳转至FaultLog窗口查看日志信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/yOUuQNaURQOjudiA5-fj3Q/zh-cn_image_0000002821743729.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=EA951106E0E3C6BA3D71FA02E47591476304269B4BC640BC7AB19E7A055A7D5E)

### 跳转至引起错误的代码行

若抛出的FaultLog中的堆栈信息中的链接或偏移地址指向的是当前工程中的某行代码，该段信息将会被转换为超链接形式，点击后可跳转至对应代码行。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/hsWV429MReSa0wzglmcWxA/zh-cn_image_0000002792863824.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=63150C96FB8FC9F03D12240070132B9492F486EA86FCE9CD5FCFE4E231430D21)

## 导出日志

开发者可将当前显示的日志信息保存到本地，以便进一步分析。可根据需要选择保存当前选中节点的日志或保存所有日志。

* 保存当前选中节点的日志：
  * 在当前选中节点右键点击**Export FaultLog** 。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/q92OwJn9SjWdyP0vbdAaBw/zh-cn_image_0000002821743733.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=53DDF07FD45B788EE064E9222386329EEDE7E47BAFD580611AD313D4F54BD082)
  * 点击Export FaultLog按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0f/v3/eIGHcdGkSDm6S3cCQwospQ/zh-cn_image_0000002793023786.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D869A7C6C3FD3745DD2045B180C6A3FB934E90F54FA7889A8A170D723860F6C)，弹出子选项后进一步点击**Export Selected FaultLog** 。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/iae0MeT1TcizWhRS4mUBjw/zh-cn_image_0000002821823735.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C3A7D29F76ABFB1AD566615A7118B738D59EC88B259D15F7365734613DD5DF6)
* 保存所有日志：点击Export FaultLog按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/YacJcQyZQkCPs05MUl902A/zh-cn_image_0000002821743727.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=F7A049B692428766AFA4A7E8369F967DE01E3E31587FA3764F09F5D3ADF6CD21)，弹出子选项后进一步点击**Export All FaultLog**。


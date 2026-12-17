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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/ci2H21Q_Sxmy2mi3LMuc8g/zh-cn_image_0000002792863822.png?HW-CC-KV=V1&HW-CC-Date=20261217T034402Z&HW-CC-Expire=31536000000&HW-CC-Sign=323354BFC64C99356766AF573766121B7AC8CBEB407929D59FE00EC71C8054F7)

### 查看设备实时抛出的FaultLog日志

当设备抛出FaultLog日志时，DevEco Studio将弹出消息提示框，点击**Jump to Log**即可跳转至FaultLog窗口查看日志信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/Halzqv6XRGaL__xr2lxz9Q/zh-cn_image_0000002821743729.png?HW-CC-KV=V1&HW-CC-Date=20261217T034402Z&HW-CC-Expire=31536000000&HW-CC-Sign=516FE086E2959B5978F3D227AEDDF53895EACBAF5F67D9D68D90861ED34BFA36)

### 跳转至引起错误的代码行

若抛出的FaultLog中的堆栈信息中的链接或偏移地址指向的是当前工程中的某行代码，该段信息将会被转换为超链接形式，点击后可跳转至对应代码行。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/DXs1XcZ4R82XPFbUOCR_7w/zh-cn_image_0000002792863824.png?HW-CC-KV=V1&HW-CC-Date=20261217T034402Z&HW-CC-Expire=31536000000&HW-CC-Sign=01E6033D8DFFC6610367D300081B2561C2D61266543E54B90383A9C9BB0761E6)

## 导出日志

开发者可将当前显示的日志信息保存到本地，以便进一步分析。可根据需要选择保存当前选中节点的日志或保存所有日志。

* 保存当前选中节点的日志：
  * 在当前选中节点右键点击**Export FaultLog** 。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/6kdy8xoaSiCDH-_uJdHSlQ/zh-cn_image_0000002821743733.png?HW-CC-KV=V1&HW-CC-Date=20261217T034402Z&HW-CC-Expire=31536000000&HW-CC-Sign=073F5C3D83A05335EBA60BAFDB0AEA65DB1D312C692B19B04D9E511AD0EC2ED9)
  * 点击Export FaultLog按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/0nElnfeFQpCebNos03sBQQ/zh-cn_image_0000002793023786.png?HW-CC-KV=V1&HW-CC-Date=20261217T034402Z&HW-CC-Expire=31536000000&HW-CC-Sign=096572F2528A031191259FDFF3F3A54FAF073F8B586365E65498029712007283)，弹出子选项后进一步点击**Export Selected FaultLog** 。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8/v3/Y7_6wQCnSReuWQntnVK0ew/zh-cn_image_0000002821823735.png?HW-CC-KV=V1&HW-CC-Date=20261217T034402Z&HW-CC-Expire=31536000000&HW-CC-Sign=F200DA082C30E9E7A0F033E1C9F659D696B57D9652B930996547F06565FCD22C)
* 保存所有日志：点击Export FaultLog按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/gi5idxUyQGmARsHyXU0icg/zh-cn_image_0000002821743727.png?HW-CC-KV=V1&HW-CC-Date=20261217T034402Z&HW-CC-Expire=31536000000&HW-CC-Sign=E039244A21B67ED6C7BB3F0A234E597B54D91114EF85C2D35B5811594AC33BF5)，弹出子选项后进一步点击**Export All FaultLog**。


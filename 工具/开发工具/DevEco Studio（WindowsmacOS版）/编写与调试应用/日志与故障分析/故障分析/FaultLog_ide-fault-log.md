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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/sJzK8UjASVudlF-CuSawaw/zh-cn_image_0000002838712197.png?HW-CC-KV=V1&HW-CC-Date=20261219T031101Z&HW-CC-Expire=31536000000&HW-CC-Sign=FE45AF7572C4A0F9D01EF90D5B4E40AE37FD6C448227F61D2A18998F2DEAF92F)

### 查看设备实时抛出的FaultLog日志

当设备抛出FaultLog日志时，DevEco Studio将弹出消息提示框，点击**Jump to Log**即可跳转至FaultLog窗口查看日志信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/PAKN4KllSfGAl82uLFnRrQ/zh-cn_image_0000002810432268.png?HW-CC-KV=V1&HW-CC-Date=20261219T031101Z&HW-CC-Expire=31536000000&HW-CC-Sign=A504285EAECF66B53190EB9C47C7ABAA9F86241BCED6080D192EB1A009FAD3BB)

### 跳转至引起错误的代码行

若抛出的FaultLog中的堆栈信息中的链接或偏移地址指向的是当前工程中的某行代码，该段信息将会被转换为超链接形式，点击后可跳转至对应代码行。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/ELiQm1nfQZOVo0_lxvSDDQ/zh-cn_image_0000002838592179.png?HW-CC-KV=V1&HW-CC-Date=20261219T031101Z&HW-CC-Expire=31536000000&HW-CC-Sign=A3F8FBEFD32E00C915DD415F52054E6FE25903A69762E80D06B3FB4A3962B68A)

## 导出日志

开发者可将当前显示的日志信息保存到本地，以便进一步分析。可根据需要选择保存当前选中节点的日志或保存所有日志。

* 保存当前选中节点的日志：
  * 在当前选中节点右键点击**Export FaultLog** 。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c/v3/LkWjWk13QCaO_upKDcWLBA/zh-cn_image_0000002810592262.png?HW-CC-KV=V1&HW-CC-Date=20261219T031101Z&HW-CC-Expire=31536000000&HW-CC-Sign=FE905B4DC7614B6BF7312A90DEA9384F1E3DF4F8657FFC4783D3CBF9D2D35294)
  * 点击Export FaultLog按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/m595WaXiQseW3RQYEx9tyA/zh-cn_image_0000002810432266.png?HW-CC-KV=V1&HW-CC-Date=20261219T031101Z&HW-CC-Expire=31536000000&HW-CC-Sign=2051F8CCFDA87757C69AB2C9EEEEEC8BB3A5BC49E7879C3EDEAD0944206F235E)，弹出子选项后进一步点击**Export Selected FaultLog** 。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/Ly1PoahMRHGPJRDfWI4Udg/zh-cn_image_0000002810592264.png?HW-CC-KV=V1&HW-CC-Date=20261219T031101Z&HW-CC-Expire=31536000000&HW-CC-Sign=2D1028D583ED73CB7ED40896EA6346CB4B7620B2792F8F80E0F9D8D222478C48)
* 保存所有日志：点击Export FaultLog按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/RiiIax9QRhKEMYf22W9ihw/zh-cn_image_0000002838592181.png?HW-CC-KV=V1&HW-CC-Date=20261219T031101Z&HW-CC-Expire=31536000000&HW-CC-Sign=E3C03F108D883B07396950B8A6951B691B5F1099128433FD6CFCE95B13F344B1)，弹出子选项后进一步点击**Export All FaultLog**。


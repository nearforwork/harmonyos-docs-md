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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/xb_zyX0cQi6Zge66CacZxg/zh-cn_image_0000002792863822.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=7674FC758722A65A4DF3E7D3A6D4CB47D08CA26AFC2629463E5EADECAD793318)

### 查看设备实时抛出的FaultLog日志

当设备抛出FaultLog日志时，DevEco Studio将弹出消息提示框，点击**Jump to Log**即可跳转至FaultLog窗口查看日志信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/UTODYaRCSByxsmkylSl4gQ/zh-cn_image_0000002821743729.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=AC67CBAAFE77A9FCCC70D99173AFF954D61C3CEAC6698A00CC74F9DD61385459)

### 跳转至引起错误的代码行

若抛出的FaultLog中的堆栈信息中的链接或偏移地址指向的是当前工程中的某行代码，该段信息将会被转换为超链接形式，点击后可跳转至对应代码行。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/dNu71iMhQm24x0wTdWXQFw/zh-cn_image_0000002792863824.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=E7BBEB513C2C13706374F0AC513C070798CA6D9FCE52A0C6180649684BCCF83D)

## 导出日志

开发者可将当前显示的日志信息保存到本地，以便进一步分析。可根据需要选择保存当前选中节点的日志或保存所有日志。

* 保存当前选中节点的日志：
  * 在当前选中节点右键点击**Export FaultLog** 。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/VjA3Eb-1Tfie8Yh_YCcsZg/zh-cn_image_0000002821743733.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=569F832418E89735BF35E4EA687104CE8EDB5C3D2617F4DE28BE67F89931F2D4)
  * 点击Export FaultLog按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/CYSOsH1RRVi5pOgNEQtYXw/zh-cn_image_0000002793023786.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=CD06B7235ECB721B3E2EFDADF1EE19C54D090B578B8C352ACDB0AADD2B5B2081)，弹出子选项后进一步点击**Export Selected FaultLog** 。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/JK6XXhPiTmqprBDQCoT-vg/zh-cn_image_0000002821823735.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=2BA2E172FAB2D97BE73C0606940F325EDBDFD4815FD60C483BD629ACE4DB0F9C)
* 保存所有日志：点击Export FaultLog按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/A1MHUNs2TOGCmtGoh5-lZQ/zh-cn_image_0000002821743727.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=4B6E407584DFED1CE46456199F288332BC1920F86C34403C324A6C518E1B2C6E)，弹出子选项后进一步点击**Export All FaultLog**。


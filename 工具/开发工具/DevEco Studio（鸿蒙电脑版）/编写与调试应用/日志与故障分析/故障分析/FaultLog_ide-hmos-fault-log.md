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

点击鸿蒙电脑DevEco Studio底部![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/EO35ZmQ9RFS9AzC_yXuVxw/zh-cn_image_0000002810167140.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=E6E73BF31FAE4C7562C095D482A43DDE9683C9F9F2633261BF306442B5CAB02F "单击放大")图标打开日志面板，选择FaultLog，将显示当前选中设备抛出的所有FaultLog日志。

FaultLog故障信息左侧按照**应用/元服务包名 > 故障类型 > 故障时间**结构组成，选中具体的故障日期，则会在右侧展示详细的故障信息，并对部分关键信息进行高亮展示，便于开发者进行故障定位。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/in3I0HEuQrCvWkzVF3wWvA/zh-cn_image_0000002838447069.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=D829D01EFDEB145D2672CC41ED64E3058853C6EAC36B480A526D851B0116A475)

### 查看设备实时抛出的FaultLog日志

当设备抛出FaultLog日志时，DevEco Studio将会弹出消息提示框，点击**Jump To Log**即可跳转至FaultLog窗口查看日志信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/ps4CzX5GTW-EDYtds6b8wA/zh-cn_image_0000002810167138.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE7E2171B50D6A2EDE219762CDE36A95F00877AF05A283826220CF49CECD4224)

### 自动定位到最新FaultLog日志

在FaultLog窗口点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/rhdDTnQXScSwGi7OeNYWjg/zh-cn_image_0000002810327124.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=1E9090D00D6E9EF3219C729DAE1A442FCA1006197CA12D325DC501C07B1C2D69)按钮，将自动选中当前最新的日志。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/942YLjgVQs2ELKmWPZNsSg/zh-cn_image_0000002838447063.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=61911BA31B9183ACF7AF5CBDDAE65A6920656E3E7594AAF1E35CD3400FB6319C)

### 跳转至引起错误的代码行

若抛出的FaultLog中的堆栈信息中的链接或偏移地址指向的是当前工程中的某行代码，该段信息将会被转换为超链接形式，点击后可跳转至对应代码行。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/5SySsiPORcKpZgzTWEIRSw/zh-cn_image_0000002838447065.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C28DC23D039565434E77A2496A2906A77C512D6ADA56FA1ABE3461D74CCA2AC)

## 导出日志

开发者可将当前显示的日志信息保存到本地，以便进一步分析。可根据需要选择保存当前选中节点的日志或保存所有日志。

* 保存当前选中节点的日志：
  * 在当前选中节点右键点击**导出故障日志** 。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/75VT9PipSi6zM0WfGBThFg/zh-cn_image_0000002838367057.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=8001792FB339E4CAA67CAE9B4577C0393BCEDBD4E6C6DA94237B1664D2C9CD5D)
  * 点击**导出** 按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/efBPXqKgQaqaAla1A4u8Bw/zh-cn_image_0000002810327122.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=BF099DE69123AE56710DF8040353571E172FCA1DFDAA0A441527D8582D18414A)，弹出子选项后进一步点击**导出选中的故障日志** 。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/87976fkJTyOCB7ed_G-UzA/zh-cn_image_0000002838367053.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=D001F1CD18A76E0C6DA327571CFF1D437867CF716F2595CEE84802FB6E414BCB)

* 保存所有日志：点击**导出** 按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/TVABIfehT6Cq6c4avpe1-A/zh-cn_image_0000002838367055.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=F8CA539F3FB56ECDB9DCFEDB00E4454F9AA3D8A4BE3F6BD2FDD93954342D7341)，弹出子选项后进一步点击**导出所有故障日志** 。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/iNVR7xb-ScO3vaJSSmxUEQ/zh-cn_image_0000002838447067.png?HW-CC-KV=V1&HW-CC-Date=20261229T071837Z&HW-CC-Expire=31536000000&HW-CC-Sign=26ED1B828EB88C85966EBC4A657E08A28A352832BAC5713CCC4F2479B585B555)


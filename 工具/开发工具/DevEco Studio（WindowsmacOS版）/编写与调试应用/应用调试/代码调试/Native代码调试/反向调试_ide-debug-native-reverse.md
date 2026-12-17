# 反向调试

针对C/C++开发场景，DevEco Studio在提供基础调试能力的基础上，同时提供反向调试能力，帮助开发者更好地理解代码和更迅速定位问题。

反向调试是指在调试过程中可以回退到历史行和历史断点，查看历史调试信息，包括线程、堆栈和变量信息。支持的调试操作为：

* 进入/退出反向调试模式
* 反向Step Over回退到历史行
* 反向Resume执行到历史断点
* 在程序执行历史的记录点上查看全局、静态、局部变量值

## 前提条件

在**File > Settings** （macOS为**DevEco Studio > Preferences/Settings** ）**> Build,Execution,Deployment > Debugger > C++ Debugger** 设置界面，勾选**Enable time travel debug**开启C++反向调试开关。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/4PdUvMm_R-6V0VKC73MAOw/zh-cn_image_0000002792862666.png?HW-CC-KV=V1&HW-CC-Date=20261217T034403Z&HW-CC-Expire=31536000000&HW-CC-Sign=AF7E8F000A092BC8861F5507FDE76928EA3A9CB69133BFAD1BE2ED1ED0F9CF38)

## 操作步骤

1. 设置断点，进入调试模式。
2. 开启反向调试开关后，在Debugger中会出现反向调试相关按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/m_dIcYNkQ_SqiOIvc_7RHg/zh-cn_image_0000002793022630.png?HW-CC-KV=V1&HW-CC-Date=20261217T034403Z&HW-CC-Expire=31536000000&HW-CC-Sign=E02843453B4FED861CAB8D5234534123E2ABA4470399310780AD629DF41DA000)

   需要查看历史调试信息时，点击"Open Time Travel Debug"按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/zzXvkJKkQIGrLm4tQRDIQg/zh-cn_image_0000002821742575.png?HW-CC-KV=V1&HW-CC-Date=20261217T034403Z&HW-CC-Expire=31536000000&HW-CC-Sign=79849CB7443272A8250AC27FC966874790611C01107CE4B2ADD5889F6C7ACE9A)进入反向调试模式，您可以在此模式下进行调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/CaynYMjGQbGhjVUpoqK3lA/zh-cn_image_0000002793022638.png?HW-CC-KV=V1&HW-CC-Date=20261217T034403Z&HW-CC-Expire=31536000000&HW-CC-Sign=11957E5DCB892D9EDCC01D480E44F00330D71F1628996FB8396D81ADBBD6F9BA)

   其中，操作按钮说明如下：
   * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/Bo9nBaRmTVmfma2FN0M7kw/zh-cn_image_0000002821822577.png?HW-CC-KV=V1&HW-CC-Date=20261217T034403Z&HW-CC-Expire=31536000000&HW-CC-Sign=266AC6D34D4870CD5C001D4384FDB4F042A9BC700E5DB1F82F9CEFD54BD91AD9)：退出反向调试模式。
   * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/mlhbu9j8QsGmOpituqb3qA/zh-cn_image_0000002821742577.png?HW-CC-KV=V1&HW-CC-Date=20261217T034403Z&HW-CC-Expire=31536000000&HW-CC-Sign=FAF12C32F878BFBFF40F2A7BAAD6EE6EE8D2ACC1A24E64EFEC56101F9024FD33)：切换当前高亮行到下一个历史断点，并显示断点相关信息。
   * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/7v3L3AXKR3uQ92Fh0hHznw/zh-cn_image_0000002792862660.png?HW-CC-KV=V1&HW-CC-Date=20261217T034403Z&HW-CC-Expire=31536000000&HW-CC-Sign=1E8B0329218CA21E9132EF3B3044C45A06AAF6DE3B340F986F6187B89C957E61)：切换当前高亮行到上一个历史断点，并显示断点相关信息。
   * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/22ZZBBsBRhKPXzI6KBqIaw/zh-cn_image_0000002793022632.png?HW-CC-KV=V1&HW-CC-Date=20261217T034403Z&HW-CC-Expire=31536000000&HW-CC-Sign=EFDBB23CE89526661D7DE8241AFD9050F62A087CD3661186929CB6F81BEBBBB6)：切换当前高亮行到下一个历史行，并显示历史行相关信息。
   * ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/D_MI9n0_QRyVPEbovbXEPw/zh-cn_image_0000002792862670.png?HW-CC-KV=V1&HW-CC-Date=20261217T034403Z&HW-CC-Expire=31536000000&HW-CC-Sign=B923C746B17F1335FC3130EB9D2ABB5984A70D5D2EE9DB8BCC8716B91ED3A8F8)：切换当前高亮行到上一个历史行，并显示历史行相关信息。

> 说明
>
> 某些功能在反向调试模式下无法使用，此时会根据您的行为进行对应提示。


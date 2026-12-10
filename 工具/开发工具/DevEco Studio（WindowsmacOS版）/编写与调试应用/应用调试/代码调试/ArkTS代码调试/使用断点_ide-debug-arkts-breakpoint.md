# 使用断点

DevEco Studio ArkTS代码调试支持行断点、日志断点等多种类型的断点，这些断点可以触发不同的操作。

## 行断点

行断点是最常见的类型，用于在指定的代码行暂停应用的执行，在暂停时，可以检查变量，对表达式求值，然后逐行执行，以确定运行时错误的原因。

如需添加行断点，请按以下步骤操作：

1. 找到需要暂停执行的代码行。
2. 点击该代码行的左侧边线，或将光标置于该行上并按**Ctrl + F8** （macOS为**Command+F8**）。

   当设置断点时，相应的代码行旁边会出现一个红点，如图。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/hithqpqjRTuOng0hFpKjmQ/zh-cn_image_0000002793023456.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=C48B7A83686FC1C18816FCBE6ED7C0C6AE8310719AD0E581776537AC6AD2695B)

   在设置的断点红点处，单击鼠标右键，在Condition中可以设置条件断点，此类断点仅在满足特定条件时暂停应用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/jEh3ovjMSZ-cwrG0aXNMVg/zh-cn_image_0000002793023462.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=5F5C6A25A68A866D1CB424118D697D8783FD8C6E96997142F4021FCCCC30DE76)

3. 点击Debug图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/vk00CCTLQ8O2cu7RYlaRVg/zh-cn_image_0000002821823399.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=1FE6A0C8E20892FEBE5E75BA2882195E7C4FDFD8E47B5B33B7DC59B48BEC2D00)，开始调试。如果您的应用已经在运行，请点击Attach Debugger to Process图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/DURwE80KT22XEUsi2em4Wg/zh-cn_image_0000002793023452.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=0082BDB31787918B26D6C30881EB4510EFF124A539224603D24DA180EA20754D)。

   当应用运行到断点处，会在断点处停住，并高亮显示。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/oKAXIh7OQiOsT016Wcu_Hw/zh-cn_image_0000002793023458.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=236830EF4E719202657D74B5AA4A67A4E5C6F69C25BE1ACB91C95CB346262D02)

## 日志断点

在[BreakPoints](#section168791742202819)某个断点的配置中，勾选以下类型的Log，可以使进程运行到断点时在Console窗口打印相应日志。

* 勾选**"Breakpoint hit"message**，程序运行到断点时，打印"Breakpoint reached"。
* 勾选**Stack trace**，程序运行到断点时，打印当前线程的堆栈。
* 勾选**Evaluate and log**，并添加表达式，程序运行到断点时，打印表达式的值。

> 说明
>
> 未勾选Enable的断点不会打印日志，未勾选Suspend execution的断点会打印日志，不满足所设置的Condition的断点不会打印日志。

## 临时断点

在[BreakPoints](#section168791742202819)某个断点的配置中，勾选**Remove once hit**，该断点只生效一次，生效后该断点会被删除。

## 函数断点

从DevEco Studio 6.0.0 Beta2版本开始，支持在ArkTS代码中设置函数断点。

函数断点也叫方法断点或符号断点，使用函数名设置断点，当程序运行到对应函数时，中断进程。

在[BreakPoints](#section168791742202819)中，点击**+ > ArkTS Symbolic Breakpoints**，在弹出窗口中填写函数名，添加函数断点。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/DFBVI4IbSN6YevN9pExL1g/zh-cn_image_0000002821743387.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=E6E27C0DBF7FBD7C5589F06670DC35AFA9BF843E3F5C70113D509DB9E11E1394) ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/GEwwbX26ToyXAVpFOVBjRQ/zh-cn_image_0000002821743383.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=245E40699015E716DB3BE0ACFB20CC7AE27C5A31904C7CCC22C50B66B4523D12)
> 说明
>
> DevEco Studio 6.0.1 Release及以下版本，调试过程中如果命中在C++断点，则无法添加和移除ArkTS函数断点，6.0.2 Beta1及以上版本，支持添加和移除。

## 异常断点

异常断点会在应用执行时发生异常的地方暂停应用。

在[BreakPoints](#section168791742202819)中，勾选**ArkTS/JS Exception Breakpoints**，开启异常断点。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/sbTO4XZPR9GkbLQgvO3TaQ/zh-cn_image_0000002821823395.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=D6DFE28FD86140B7E0B61334A0F91EEDF76FC1BC1A6ACFBD65EB206D80488952)

当调试应用程序中出现异常时，会在异常处高亮，并且代码左侧有![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/plYE9IhwRj2kw9uXgx28Cw/zh-cn_image_0000002821823407.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=6CEB0CF65660032792928FD130E0B6DCCA11008994864B89015C93DE34136CF6)标志，并展示当前Frames和Variable，以及错误信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/1eCucxizScSWjkp3CqigRQ/zh-cn_image_0000002821823389.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=88F342B0FA4A6D300F4A30E1F2ED48805E4CA3ECA6E7E5EBC3241F6110FE2C5A)

## 断点管理

在设置的程序断点红点处，单击鼠标右键。然后单击**More** 或按快捷键**Ctrl+Shift+F8** （macOS为**Shift+Command+F8**），可以管理断点。

或者在"Debug"窗口中点击**View Breakpoints** 图标![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/lVwFEs0gSo2pXqPnEPGjvg/zh-cn_image_0000002793023444.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=03D82CAB1F870F69F00A36F65744127799CCBCEDA729BDD20C3C69E7FC5349F3)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/4azKXRNERleJ0SkkYBHtTQ/zh-cn_image_0000002821743399.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=A4621F4E16125A2542B5530E9C7BEC34C47F9E0CF27728D4FAEB9A1578C16448)


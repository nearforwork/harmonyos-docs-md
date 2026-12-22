# 代码实时检查及快速修复

## 实时检查

编辑器会实时地进行代码分析，如果输入的语法不符合编码规范，或者出现语义语法错误，将在代码中突出显示错误或警告，将鼠标放置在错误代码处，会提示详细的错误信息。

对于ArkTS代码，从DevEco Studio 4.0 Release版本开始，当compileSdkVersion≥10时，编辑器代码实时检查支持ArkTS性能语法规范检查。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/kxCiD2PRRX6itzzs12gotQ/zh-cn_image_0000002838712133.png?HW-CC-KV=V1&HW-CC-Date=20261219T031101Z&HW-CC-Expire=31536000000&HW-CC-Sign=4350D0D2A94849D8B968BD6775F67C5C46691EFA5621A9CACC91C51AF862657A)
> 说明
>
> 当前compileSdkVersion≥10且arkTSVersion≥1.1（默认）时，ArkTS严格类型检查支持实时检查。

对于C/C++代码，可通过内置的Clang-Tidy或自定义的Clang-Tidy对代码进行实时检查，实时检查前需完成选项配置，配置操作请参考[Clang-Tidy代码检查（C/C++）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-clang-tidy)。

## 代码快速修复

DevEco Studio支持代码快速修复能力，辅助开发者快速修复ArkTS或C++代码问题。

**查看告警信息：** 使用双击**Shift** 快捷键打开文件查询框，输入**problems**打开问题工具面板；双击对应告警信息，可以查看告警的具体位置及原因。

**快速修复：** 将光标放在错误告警的位置，可在弹出的悬浮窗中查看问题描述和对应修复方式；单击**M** **ore actions**可查看更多修复方法。或是在页面出现灯泡图标时，可点击图标并根据相应建议，实现代码快速修复。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/wTnUFT8eQmW_RZrpK6P2ig/zh-cn_image_0000002810592198.png?HW-CC-KV=V1&HW-CC-Date=20261219T031101Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA3598E397152D1D869BABC3C92A83540C722916A96F545345D68C905B9C2B05)

**C++快速修复使用演示**

下面通过示例展示C++代码中快速修复功能的使用方法。

* 光标悬浮在switch表达式的条件变量处，点击灯泡图标，在下拉菜单中选择**Create missing switch cases** ，完成缺失的case条件补充。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/UWRYoHe9SRq85F3b-E1DlA/zh-cn_image_0000002810432204.gif?HW-CC-KV=V1&HW-CC-Date=20261219T031101Z&HW-CC-Expire=31536000000&HW-CC-Sign=9D5B9301769AE3909A553479753E5811BCEFA865DD940808E83A3E0EA23AB055)
* 点击构造函数名称，左侧出现红色灯泡后，点击灯泡图标选择**Create new constructor 'xxx'** 生成构造函数。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/4ZeMw3VzS-e7DXtlJo8eKg/zh-cn_image_0000002838592115.gif?HW-CC-KV=V1&HW-CC-Date=20261219T031101Z&HW-CC-Expire=31536000000&HW-CC-Sign=97CACB8846D514278B4AC5B3DE1127DC82F012D5C4A036B0A8922B43CC235DBD)


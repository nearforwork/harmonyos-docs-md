# 代码实时检查及快速修复

## 实时检查

编辑器会实时地进行代码分析，如果输入的语法不符合编码规范，或者出现语义或语法错误，将在代码中突出显示错误或警告，将鼠标移动到错误代码处，会提示详细的错误信息。

## 代码快速修复

鸿蒙电脑DevEco Studio支持快速修复能力，辅助开发者快速修复ArkTS、C++代码或资源文件问题。

**查看告警信息：** 点击编辑器底部![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/ssEBqe3gQ4OajklTIpQAdA/zh-cn_image_0000002838366993.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=A83851E9BD7E9D2DF6C03CC9BF4BBFF98D295777964407E75A6CD07FA866B1B5)图标，打开问题工具面板。双击对应告警信息，可以查看警告的具体位置及原因。

**快速修复：** 将光标放在错误警告的位置，可在弹出的悬浮窗中查看问题描述和对应修复方式。单击**更多操作**可查看更多修复方法，或是当页面出现灯泡图标时，点击图标并根据相应建议，实现代码快速修复。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/vSIBa5vbQw-sJocP_imUHQ/zh-cn_image_0000002810167068.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=53669E8ECC8A037745DABC03D8ED000B7B13B295B1CF12795E7508884BB1825A)

### ArkTS代码快速修复使用演示

下面通过示例展示ArkTS代码中快速修复功能的使用方法。

* 光标悬浮在未引入的变量处，点击灯泡图标，在下拉菜单中选择**Add import from XXX** ，完成导入语句补充。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/LV-cvoEXSJ69WRe2OIhdvg/zh-cn_image_0000002810327058.gif?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F4B0E209C92D4CA36076CDD8F488ADDA72B4D92C3220EA2C11DAE706555B295)
* 光标悬浮在拼写错误的变量名处，点击灯泡图标，在下拉菜单中选择**Change spelling to XXX**，自动修复拼写错误。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7/v3/femjRnbESR63ptYWgKLLGQ/zh-cn_image_0000002838447001.gif?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=D9BF788C24C82C3EDD55442547A17DE6B0D982617AEAA2DE3D5637F970F44F99)

### .json5文件快速修复使用演示

* 在模块级build-profile.json5文件中，当输入错误的**apiType** 时出现快速修复提示。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/q0wRmBjQTD6aBHeqAftBQA/zh-cn_image_0000002838446997.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=52264F86FE335867398B67EEA5B2762267D1476C01A9312FE71A6638F0D1C4D9)
* 在工程级build-profile.json5文件中，当输入错误的**compatibleSdkVersion**版本时出现快速修复提示。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/f7lHqPUVQkaHr3CYjlgt0g/zh-cn_image_0000002838366987.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=A766C1CBE75AFB526D28FC0B1E95CB554CBA73142F05D7284EAE61359855CE61)


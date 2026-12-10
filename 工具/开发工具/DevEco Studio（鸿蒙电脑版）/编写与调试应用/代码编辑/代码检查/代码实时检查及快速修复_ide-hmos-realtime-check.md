# 代码实时检查及快速修复

## 实时检查

编辑器会实时地进行代码分析，如果输入的语法不符合编码规范，或者出现语义或语法错误，将在代码中突出显示错误或警告，将鼠标移动到错误代码处，会提示详细的错误信息。

## 代码快速修复

鸿蒙电脑DevEco Studio支持快速修复能力，辅助开发者快速修复ArkTS、C++代码或资源文件问题。

**查看告警信息：** 点击编辑器底部![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e/v3/yKbu8sM3ThKwrRNY8t1PEg/zh-cn_image_0000002827191033.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=19A90F79153D4498A30BA2E7E3C565E6F05F66E7BF8CA02F0CF7EBD4067438C1)图标，打开问题工具面板。双击对应告警信息，可以查看警告的具体位置及原因。

**快速修复：** 将光标放在错误警告的位置，可在弹出的悬浮窗中查看问题描述和对应修复方式。单击**更多操作**可查看更多修复方法，或是当页面出现灯泡图标时，点击图标并根据相应建议，实现代码快速修复。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/do5qxKZiTMeKovvOmdge2A/zh-cn_image_0000002827031079.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=175A8876D0C595E5DAE6E4CA6F0944E9AECA6778B5D5D561EBD1A236AAE293F3)

### ArkTS代码快速修复使用演示

下面通过示例展示ArkTS代码中快速修复功能的使用方法。

* 光标悬浮在未引入的变量处，点击灯泡图标，在下拉菜单中选择**Add import from XXX** ，完成导入语句补充。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/VoYl256uTuGhMIQulY_JqQ/zh-cn_image_0000002798591192.gif?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=21CBCCA935C28CDC2A1B3391EFFA709E04FEEF1216395CCBC8BBDCF2ABA3C8BE)
* 光标悬浮在拼写错误的变量名处，点击灯泡图标，在下拉菜单中选择**Change spelling to XXX**，自动修复拼写错误。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/B474-z9pRxqcHAp07UDWWA/zh-cn_image_0000002827191035.gif?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=C8B27378375B09A3B781AE4FC68DED2270282BDDF52B426A02348805598D59CB)

### .json5文件快速修复使用演示

* 在模块级build-profile.json5文件中，当输入错误的**apiType** 时出现快速修复提示。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/dP8sBPGKQCmNN_u60Grzzg/zh-cn_image_0000002798751106.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=BA3FBE27494FF6D37FE212F6B7FA8C8039EDE4B0E44385275F112D998AFAD33B)
* 在工程级build-profile.json5文件中，当输入错误的**compatibleSdkVersion**版本时出现快速修复提示。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/VLKSj4aBRR-z6ppEG-1AFw/zh-cn_image_0000002798751108.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=32BF87194926444C1557FBBF35352FA0F030F98A5ECDAE86744CBF136554D3CA)


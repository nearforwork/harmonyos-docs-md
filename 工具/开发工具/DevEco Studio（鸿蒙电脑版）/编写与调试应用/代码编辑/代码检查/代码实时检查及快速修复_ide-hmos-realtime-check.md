# 代码实时检查及快速修复

## 实时检查

编辑器会实时地进行代码分析，如果输入的语法不符合编码规范，或者出现语义或语法错误，将在代码中突出显示错误或警告，将鼠标移动到错误代码处，会提示详细的错误信息。

## 代码快速修复

鸿蒙电脑DevEco Studio支持快速修复能力，辅助开发者快速修复ArkTS、C++代码或资源文件问题。

**查看告警信息：** 点击编辑器底部![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/dM7-6W9KR7yr1_AQXxSsEQ/zh-cn_image_0000002827191033.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=471F6E837B178035C2475DFED5355A30147B68348D0DE5EB17E1655B8E0A90F8)图标，打开问题工具面板。双击对应告警信息，可以查看警告的具体位置及原因。

**快速修复：** 将光标放在错误警告的位置，可在弹出的悬浮窗中查看问题描述和对应修复方式。单击**更多操作**可查看更多修复方法，或是当页面出现灯泡图标时，点击图标并根据相应建议，实现代码快速修复。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/WYt1Glm7S_SWPoaBYEG1iw/zh-cn_image_0000002827031079.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF1B3D7EC5E5771A2D08C7F140841CCC31FC3B27C0782968C1FEE274E86C86B7)

### ArkTS代码快速修复使用演示

下面通过示例展示ArkTS代码中快速修复功能的使用方法。

* 光标悬浮在未引入的变量处，点击灯泡图标，在下拉菜单中选择**Add import from XXX** ，完成导入语句补充。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/4JnlysBmRQuIDfrKwcU4EA/zh-cn_image_0000002798591192.gif?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=70AEB4D1750D304211E7BBFB0DE52F38978847AE7FE948502468F9ED757B20BB)
* 光标悬浮在拼写错误的变量名处，点击灯泡图标，在下拉菜单中选择**Change spelling to XXX**，自动修复拼写错误。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/5lvSxXZqQp-pNu0Dmg5khA/zh-cn_image_0000002827191035.gif?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=4300D040FE00E6ECB536ED594677F23DFBB8057EA30DFC72F9FA7AAB7274D61D)

### .json5文件快速修复使用演示

* 在模块级build-profile.json5文件中，当输入错误的**apiType** 时出现快速修复提示。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/oLsrIas1QbuIyR4maTe9hA/zh-cn_image_0000002798751106.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=F744DBEF44266318F1E02ED7CE9B1798AE05B3911FEAF74003E927A4CE26691B)
* 在工程级build-profile.json5文件中，当输入错误的**compatibleSdkVersion**版本时出现快速修复提示。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/obe8QaJFQey8B6y-ZoSy6Q/zh-cn_image_0000002798751108.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=3513CCE248D0F022FAD1806E01F7F799774F4135C782FEF3A21548CE12B36641)


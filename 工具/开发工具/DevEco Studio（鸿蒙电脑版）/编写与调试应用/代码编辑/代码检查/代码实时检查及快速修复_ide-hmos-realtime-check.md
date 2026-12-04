# 代码实时检查及快速修复

## 实时检查

编辑器会实时地进行代码分析，如果输入的语法不符合编码规范，或者出现语义或语法错误，将在代码中突出显示错误或警告，将鼠标移动到错误代码处，会提示详细的错误信息。

## 代码快速修复

鸿蒙电脑DevEco Studio支持快速修复能力，辅助开发者快速修复ArkTS、C++代码或资源文件问题。

**查看告警信息：** 点击编辑器底部![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/R-lcl46SRiqRmcnjcUDDUA/zh-cn_image_0000002820680979.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=3F8936AF75A143FC340CE8222B77C2545B8644B3E91640D554C31B73ED1ED761)图标，打开问题工具面板。双击对应告警信息，可以查看警告的具体位置及原因。

**快速修复：** 将光标放在错误警告的位置，可在弹出的悬浮窗中查看问题描述和对应修复方式。单击**更多操作**可查看更多修复方法，或是当页面出现灯泡图标时，点击图标并根据相应建议，实现代码快速修复。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/_SR2INI4RpiCjWDWLGcl-Q/zh-cn_image_0000002820720983.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=32D684776BBFF2B460D049A7FFB64C459F682D051BF8551316F371D2379A14BE)

### ArkTS代码快速修复使用演示

下面通过示例展示ArkTS代码中快速修复功能的使用方法。

* 光标悬浮在未引入的变量处，点击灯泡图标，在下拉菜单中选择**Add import from XXX** ，完成导入语句补充。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/u6jPcKbpSyiNa7r-jzb04w/zh-cn_image_0000002791841046.gif?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=71083A5C6958147482F26CBAA9B07203DA722D593A7C7B9B5C6E62788E25B035)
* 光标悬浮在拼写错误的变量名处，点击灯泡图标，在下拉菜单中选择**Change spelling to XXX**，自动修复拼写错误。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/xcZKY-4gQaG0W9c-yjuL_A/zh-cn_image_0000002820680981.gif?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=45C70F6D559B009C17AECCA5C7AD7628FEC1B7ABA2E0C010DD8EBB2446F474B0)

### .json5文件快速修复使用演示

* 在模块级build-profile.json5文件中，当输入错误的**apiType** 时出现快速修复提示。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/sCaCORqsQsK3XqdMJ46_vw/zh-cn_image_0000002791841048.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=8C8F76F03A4FB9BB4CF5606DCE854508DB9ABDEB2B427147B7F3F24AD0B0E931)
* 在工程级build-profile.json5文件中，当输入错误的**compatibleSdkVersion**版本时出现快速修复提示。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/7uUb91IfS8qzywV3LjHDHg/zh-cn_image_0000002791841044.png?HW-CC-KV=V1&HW-CC-Date=20261128T013711Z&HW-CC-Expire=31536000000&HW-CC-Sign=789FF3E112919830437CA0375FFC74BAD1A8D61B27A04A1C91F1F2276272BF3B)


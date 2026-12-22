# 代码实时检查及快速修复

## 实时检查

编辑器会实时地进行代码分析，如果输入的语法不符合编码规范，或者出现语义或语法错误，将在代码中突出显示错误或警告，将鼠标移动到错误代码处，会提示详细的错误信息。

## 代码快速修复

鸿蒙电脑DevEco Studio支持快速修复能力，辅助开发者快速修复ArkTS、C++代码或资源文件问题。

**查看告警信息：** 点击编辑器底部![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/LrTVJi4pSKykMRVNe2H-MQ/zh-cn_image_0000002838366993.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=CF7A14E01DC95C0AE2571461BC6238D2CC8B3EAFDE4E95CA3103804ABFA87BCA)图标，打开问题工具面板。双击对应告警信息，可以查看警告的具体位置及原因。

**快速修复：** 将光标放在错误警告的位置，可在弹出的悬浮窗中查看问题描述和对应修复方式。单击**更多操作**可查看更多修复方法，或是当页面出现灯泡图标时，点击图标并根据相应建议，实现代码快速修复。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/nj2MVMqPR4eNg7ksGZ1Ksg/zh-cn_image_0000002810167068.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=A25DC40CA1197D4415E137C0333060460B5F887CE8D823D5D1690B8A86F0FBFB)

### ArkTS代码快速修复使用演示

下面通过示例展示ArkTS代码中快速修复功能的使用方法。

* 光标悬浮在未引入的变量处，点击灯泡图标，在下拉菜单中选择**Add import from XXX** ，完成导入语句补充。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/J9hexBACT4egpJ6ADdJKPQ/zh-cn_image_0000002810327058.gif?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=83DA200AB083077BC871D9774045524962B2E3CAF263F9BE9DF9F5DB52180937)
* 光标悬浮在拼写错误的变量名处，点击灯泡图标，在下拉菜单中选择**Change spelling to XXX**，自动修复拼写错误。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/SeoC1z3FQs6bpGuISbmB9A/zh-cn_image_0000002838447001.gif?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=389280DAA38F778172FA4E00157D71C4C89E3BA1F45254F990F02F3D36AF2145)

### .json5文件快速修复使用演示

* 在模块级build-profile.json5文件中，当输入错误的**apiType** 时出现快速修复提示。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/ssOyp3vwSb2IaDCzCSwsrw/zh-cn_image_0000002838446997.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=FE6FE4B9B2DA2CB09212F79CDAA5A7181785E14961E66F8CD0B1163302FD9238)
* 在工程级build-profile.json5文件中，当输入错误的**compatibleSdkVersion**版本时出现快速修复提示。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/D486q9iFQt6Hl8PlZPZQVA/zh-cn_image_0000002838366987.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=7885584B7EE31A9BAD815AE3A8666067E83C90965AC47E6A90438BCEFB674C07)


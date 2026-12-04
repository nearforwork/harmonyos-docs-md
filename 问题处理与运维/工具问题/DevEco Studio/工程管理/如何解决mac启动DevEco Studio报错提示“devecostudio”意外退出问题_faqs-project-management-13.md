# 如何解决mac启动DevEco Studio报错提示"devecostudio"意外退出问题

**问题描述**

Mac启动DevEco Studio时，"DevEco Studio"意外退出。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/IeHA_4fjR1qoOAgJl74hbw/zh-cn_image_0000002654797799.png?HW-CC-KV=V1&HW-CC-Date=20261201T073120Z&HW-CC-Expire=31536000000&HW-CC-Sign=847B879C08C3500FF2AEE137C7B7C56EF66DE0B294C6D1F28F6E12A63D42EA97)

**解决方案**

问题根因：异常修改了JetBrains启动脚本中的环境变量，导致Java虚拟机无法启动，DevEco Studio无法打开，弹窗显示错误。

规避措施：删除启动脚本 /Users/{USER_NAME}/Library/LaunchAgents/jetbrains.vmoptions.plist，然后重启 Mac。


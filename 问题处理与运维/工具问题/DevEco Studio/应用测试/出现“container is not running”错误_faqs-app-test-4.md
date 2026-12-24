# 出现"container is not running"错误

**问题现象**

在HarmonyOS设备上运行命令"hdc -n shell param set persist.ace.testmode.enabled 1"时，出现错误提示"container is not running"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/j-GIDDGATyCEKejybFbBJQ/zh-cn_image_0000002654798185.png?HW-CC-KV=V1&HW-CC-Date=20261224T062307Z&HW-CC-Expire=31536000000&HW-CC-Sign=ABC504E7F14687E02756CBBA13121260F49BB653F4C32397F2D7309C3012BEF6)

**解决措施**

在DevEco Studio中运行一个测试用例，推包到设备上，然后运行命令hdc -n shell param set persist.ace.testmode.enabled 1。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/90O9HCyyS9ax2p4fsz3UUA/zh-cn_image_0000002624638724.png?HW-CC-KV=V1&HW-CC-Date=20261224T062307Z&HW-CC-Expire=31536000000&HW-CC-Sign=50672349C354578D423DFB8E97ADB6B6219DA3963DC1B9A926EDCE8709A557BF)


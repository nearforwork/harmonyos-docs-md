# 出现"container is not running"错误

**问题现象**

在HarmonyOS设备上运行命令"hdc -n shell param set persist.ace.testmode.enabled 1"时，出现错误提示"container is not running"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/j-GIDDGATyCEKejybFbBJQ/zh-cn_image_0000002654798185.png?HW-CC-KV=V1&HW-CC-Date=20261225T062446Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D2FF0A7F422C1FC770097A2BD3AB27F7ECEA0352E2E75E479273AF62B136A0A)

**解决措施**

在DevEco Studio中运行一个测试用例，推包到设备上，然后运行命令hdc -n shell param set persist.ace.testmode.enabled 1。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/90O9HCyyS9ax2p4fsz3UUA/zh-cn_image_0000002624638724.png?HW-CC-KV=V1&HW-CC-Date=20261225T062446Z&HW-CC-Expire=31536000000&HW-CC-Sign=A3F3AC2B8A2F62F9FEB80BD7065FD5B529E84EB8556434F018F747E676CD0DCF)


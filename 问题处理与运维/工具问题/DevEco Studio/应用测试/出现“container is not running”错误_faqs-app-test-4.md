# 出现"container is not running"错误

**问题现象**

在HarmonyOS设备上运行命令"hdc -n shell param set persist.ace.testmode.enabled 1"时，出现错误提示"container is not running"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/j-GIDDGATyCEKejybFbBJQ/zh-cn_image_0000002654798185.png?HW-CC-KV=V1&HW-CC-Date=20261230T011925Z&HW-CC-Expire=31536000000&HW-CC-Sign=26DCC4B41C719036CFEC9BD50ECD0EB9A04212A1C2D2A08ED1971FF156B95108)

**解决措施**

在DevEco Studio中运行一个测试用例，推包到设备上，然后运行命令hdc -n shell param set persist.ace.testmode.enabled 1。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/90O9HCyyS9ax2p4fsz3UUA/zh-cn_image_0000002624638724.png?HW-CC-KV=V1&HW-CC-Date=20261230T011925Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD9EB92C7EAA6763C0ED6985633A3F11DD57A540B74A7EAB92C21A8EA765BEC8)


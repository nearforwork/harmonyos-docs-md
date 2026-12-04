# 多Module应用通过startAbility()启动时报错

**原因**

在同一个工程和设备中存在多个模块，并且这些模块之间存在调用关系，但并非所有HAP包都已安装到设备中。

**解决措施**

单击Run > Edit Configurations，在Deploy Multi Hap/Hsp中，勾选Deploy Multi Hap/Hsp Packaqes，选择多个模块。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/FchVbTv7TP-aljJWcKjFMA/zh-cn_image_0000002654795245.png?HW-CC-KV=V1&HW-CC-Date=20261204T072908Z&HW-CC-Expire=31536000000&HW-CC-Sign=5EBEEBC630777529391FA56F964C7D67F14529219E99AB0D096B30FB4E1C6FE1 "点击放大")

**参考链接**

[设置HAP安装方式](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-run-debug-configurations#section531811771410)

[module.json5配置文件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/module-configuration-file)


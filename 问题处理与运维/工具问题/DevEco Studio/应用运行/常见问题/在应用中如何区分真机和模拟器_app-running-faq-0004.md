# 在应用中如何区分真机和模拟器

**Q：在调试应用代码时，如何判断当前运行的设备是真机还是模拟器？**

**A** ：在应用中，使用[@ohos.deviceInfo](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-device-info)模块的productModel属性来区分真机和模拟器。模拟器上，productModel的值为emulator。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/qdPoBBETQjKnnnN_VaGCng/zh-cn_image_0000002802047223.png?HW-CC-KV=V1&HW-CC-Date=20261201T073122Z&HW-CC-Expire=31536000000&HW-CC-Sign=58FC739974805533C698E96853CFEA8A4F59A48D3D23B3B48305C321C74E427C "点击放大")


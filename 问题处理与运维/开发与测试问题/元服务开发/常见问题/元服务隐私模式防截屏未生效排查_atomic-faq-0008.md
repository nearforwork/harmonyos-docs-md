# 元服务隐私模式防截屏未生效排查

**Q：元服务使用window.setWindowPrivacyMode(true)设置窗口为隐私模式未生效，依然可以截屏，如下图：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/ogKJrORHT9CrT-jvQ2jmmg/zh-cn_image_0000002802134195.png?HW-CC-KV=V1&HW-CC-Date=20261230T011906Z&HW-CC-Expire=31536000000&HW-CC-Sign=240476CBEE88E55C2A6FAFDA106888808A7B84036658790D4537F3647264E0C7 "点击放大")

**A** ：setWindowPrivacyMode需要权限[ohos.permission.PRIVACY_WINDOW](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/permissions-for-all#ohospermissionprivacy_window)，[module.json5配置文件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/module-configuration-file)中没有添加此权限会导致窗口隐私模式不生效，需要在module.json5配置文件的requestPermissions标签中声明ohos.permission.PRIVACY_WINDOW权限。


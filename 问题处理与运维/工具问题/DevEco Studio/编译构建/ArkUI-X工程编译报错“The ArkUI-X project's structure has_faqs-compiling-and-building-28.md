# ArkUI-X工程编译报错"The ArkUI-X project's structure has been changed"

**问题现象**

使用DevEco Studio 4.0.0.700及以上版本打开ArkUI-X历史工程时，工程同步或构建会提示"ERROR: The ArkUI-X project's structure has been changed. Migrate and adapt the project as instructed in FAQs."。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/C_SfrmhcRxGMaexoT-bfMA/zh-cn_image_0000002654837807.png?HW-CC-KV=V1&HW-CC-Date=20261230T011925Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B7BB4587AEA69799067C69FFC31F364B2BD75E73CB2DF54244369696B6F6983)

**解决措施**

出现该提示的原因是在旧版本的ArkUI-X工程模板中，ArkUI-X工程标识（"crossplatform": true）配置在工程目录下build-profile.json5中，在DevEco Studio 4.0.0.700及以上版本需要在工程目录下.arkui-x/arkui-x-config.json5文件中配置ArkUI-X工程模块、工程标识等信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/GiMLqsiLT5a1W1iDlJU4fA/zh-cn_image_0000002624478496.png?HW-CC-KV=V1&HW-CC-Date=20261230T011925Z&HW-CC-Expire=31536000000&HW-CC-Sign=2E05F4E07D0834AB138BC5CE34E23DB06A8D4180589717B855CF827C226F0B08)

配置位置变更后，使用历史工程模板的开发者，如果使用DevEco Studio 4.0.0.700及以上版本，需手动迁移适配新的工程结构。迁移步骤如下：

1. 删除工程目录下build-profile.json5中的ArkUI-X工程标识（"crossplatform": true）。
2. 在工程下.arkui-x目录中新建arkui-x-config.json5文件，配置内容为 "crossplatform": true, "modules"中配置工程中所有ArkUI-X模块的module name。

   工程迁移后结构如下：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/Xbo7bsiGQeKKbtBmraDYMQ/zh-cn_image_0000002654797855.png?HW-CC-KV=V1&HW-CC-Date=20261230T011925Z&HW-CC-Expire=31536000000&HW-CC-Sign=CC4AD95EE328491A41EFF1FD1FED59284CD8F9CB28C0BA1A550B5D82552D7C0F)

3. 迁移完成后，点击菜单栏 File > Sync and Refresh Project 同步工程，然后重新编译构建。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/8qrK8S_nTTubO04dU_OgCg/zh-cn_image_0000002624638400.png?HW-CC-KV=V1&HW-CC-Date=20261230T011925Z&HW-CC-Expire=31536000000&HW-CC-Sign=970259E69422B8C0702824821B29633A5885BDDAEC0A0389B70BDA6B7F0F43D4)


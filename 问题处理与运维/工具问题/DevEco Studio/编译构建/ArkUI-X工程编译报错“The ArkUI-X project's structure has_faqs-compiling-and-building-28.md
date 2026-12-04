# ArkUI-X工程编译报错"The ArkUI-X project's structure has been changed"

**问题现象**

使用DevEco Studio 4.0.0.700及以上版本打开ArkUI-X历史工程时，工程同步或构建会提示"ERROR: The ArkUI-X project's structure has been changed. Migrate and adapt the project as instructed in FAQs."。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/C_SfrmhcRxGMaexoT-bfMA/zh-cn_image_0000002654837807.png?HW-CC-KV=V1&HW-CC-Date=20261201T073121Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B6519FCE0908FD18371DF95AE8820881F9848166A71B09C615092A0C37EBE06)

**解决措施**

出现该提示的原因是在旧版本的ArkUI-X工程模板中，ArkUI-X工程标识（"crossplatform": true）配置在工程目录下build-profile.json5中，在DevEco Studio 4.0.0.700及以上版本需要在工程目录下.arkui-x/arkui-x-config.json5文件中配置ArkUI-X工程模块、工程标识等信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/GiMLqsiLT5a1W1iDlJU4fA/zh-cn_image_0000002624478496.png?HW-CC-KV=V1&HW-CC-Date=20261201T073121Z&HW-CC-Expire=31536000000&HW-CC-Sign=7201BA2D1DF44EFD20C3673A45EAE129C0617E76755EDB771207A6A059C816C4)

配置位置变更后，使用历史工程模板的开发者，如果使用DevEco Studio 4.0.0.700及以上版本，需手动迁移适配新的工程结构。迁移步骤如下：

1. 删除工程目录下build-profile.json5中的ArkUI-X工程标识（"crossplatform": true）。
2. 在工程下.arkui-x目录中新建arkui-x-config.json5文件，配置内容为 "crossplatform": true, "modules"中配置工程中所有ArkUI-X模块的module name。

   工程迁移后结构如下：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/Xbo7bsiGQeKKbtBmraDYMQ/zh-cn_image_0000002654797855.png?HW-CC-KV=V1&HW-CC-Date=20261201T073121Z&HW-CC-Expire=31536000000&HW-CC-Sign=31ECC4335E4326C7DAEB00788FBA1B6D3BB11BBB5674FB7D608E6CB60F2A5864)

3. 迁移完成后，点击菜单栏 File > Sync and Refresh Project 同步工程，然后重新编译构建。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/8qrK8S_nTTubO04dU_OgCg/zh-cn_image_0000002624638400.png?HW-CC-KV=V1&HW-CC-Date=20261201T073121Z&HW-CC-Expire=31536000000&HW-CC-Sign=824E88F47D42BAC72333A378915A4CAB0A5C8A675E258B2939CD8A65BE0CD425)


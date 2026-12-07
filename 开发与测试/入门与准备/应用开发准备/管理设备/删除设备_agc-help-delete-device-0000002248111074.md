# 删除设备

当后续不再使用某个已注册的设备时，您可以将该设备从列表中删除。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入"开发者管理"页面。
2. 左侧导航栏选择"ID、证书和Profile > 设备"，进入"设备"页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/pfY1TjGJTy6YerN786jr6w/zh-cn_image_0000002753359057.png?HW-CC-KV=V1&HW-CC-Date=20261207T073830Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD45F4ADC5CF208AA7032F6390945782BD8A578AA1ABDE24F957E5BE0FCF495D)

3. 勾选一个或多个需要删除的设备，点击"批量删除设备"，在弹出窗口中点击"确认"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/syFAmGRuTxeG1pUu7whpjQ/zh-cn_image_0000002723761794.png?HW-CC-KV=V1&HW-CC-Date=20261207T073830Z&HW-CC-Expire=31536000000&HW-CC-Sign=1F3DFAA2E4272449515D9E32620A5C60B4D7C70621A89E50D5CC77CC4CC88A68)

   若提示"部分设备已被HarmonyAppProvision使用，无法删除"，表示设备已被Profile绑定。参考如下操作解绑：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/uatY_P8USOOO6M3B8IkSow/zh-cn_image_0000002748529899.png?HW-CC-KV=V1&HW-CC-Date=20261207T073830Z&HW-CC-Expire=31536000000&HW-CC-Sign=0A49ACB38154654D35707307EC4E5FD7C33C8D869A85AA7D1E4BEB9648AA65E6)

   1. 左侧菜单选择"Profile"。
   2. 点击待解绑的Profile的"编辑设备"。
   3. 取消勾选待删除的设备，将设备与Profile解绑。
4. 返回设备列表，可查看设备删除情况。
   * 如设备在添加后一年内被删除，该设备将置灰显示且不再可用，效果如下图所示，但仍占用此一年的设备名额。设备添加时间满一年后，该已被删除的设备将被自动从列表中清除，清除后该设备不再占用设备名额。如设备在添加一年后被删除，该设备将直接从列表中清除，也不再占用设备名额。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/7LuXDpuPRamnR4JqaiskkA/zh-cn_image_0000002723762954.png?HW-CC-KV=V1&HW-CC-Date=20261207T073830Z&HW-CC-Expire=31536000000&HW-CC-Sign=EA0C82F5D7E359E711DF70A1F38AE9888BC08CA5C2D7EE8053996668A61D635A)

   * 如您想重新添加在一年内被删除的、置灰显示的设备，可以通过[添加单个设备](https://developer.huawei.com/consumer/cn/doc/app/agc-help-add-device-0000002283189937#ZH-CN_TOPIC_0000002719088602__li116281013114813)或者[批量导入设备](https://developer.huawei.com/consumer/cn/doc/app/agc-help-add-device-0000002283189937#ZH-CN_TOPIC_0000002719088602__li142073458288)的方式，重新编辑新的设备名称，输入原UDID，即可添加成功。**需要注意的是，设备的注册时间依然以首次添加时间为准。**


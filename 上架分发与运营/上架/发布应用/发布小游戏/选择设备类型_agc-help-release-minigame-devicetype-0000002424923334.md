# 选择设备类型

请为小游戏选择发布设备，在小游戏成功上架至华为应用市场后，玩家可以在支持的设备上体验小游戏。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入应用管理页面，点击左上角选择待上架的小游戏。左侧导航栏选择"元服务上架 > 应用信息"，右侧页面进入"基本信息"区域。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/Y59lJVnaSYmCnzNL-NPF1A/zh-cn_image_0000002748529105.png?HW-CC-KV=V1&HW-CC-Date=20261207T073831Z&HW-CC-Expire=31536000000&HW-CC-Sign=048BF34493923AE70341B73A32D01EBE5249478291FE0E4F900138FE44751B46)
2. 请根据小游戏软件包module.json5配置文件中[deviceTypes标签](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/module-configuration-file#devicetypes标签)的枚举值勾选对应的设备类型。 说明
   > * 小游戏上架前，请谨慎选择设备类型。小游戏成功上架后，仅支持增加设备，不支持删除已选择的设备。
   > * 若设备类型包含"手机"设备，即使module.json5配置文件中未声明"平板"设备，小游戏也会默认兼容发布到"平板"设备。


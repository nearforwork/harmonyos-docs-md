# PC应用状态栏接入与气泡提示实现常见问题

**Q：** **HarmonyOS PC应用接入状态栏后应该如何配置才能实现在鼠标悬停时弹出气泡提示？**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/enAYdlZ8SuiSEK6844WZxQ/zh-cn_image_0000002794565045.png?HW-CC-KV=V1&HW-CC-Date=20261201T073117Z&HW-CC-Expire=31536000000&HW-CC-Sign=79351B84AFB81C75F7365622E418454432ACF0C7A5EC867505BA19A4F10F9D74 "点击放大")

**A**：配置步骤如下：

1. 参考应用接入状态栏[开发步骤](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/statusbar-extension-guide#开发步骤)，先调用[statusBarManager.QuickOperation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/statusbar-extension-manager#quickoperation)构建左键业务弹窗信息，以下为关键代码：

   ```ts
   // 构建点击状态栏图标时弹出的快捷操作窗口
   let operation: statusBarManager.QuickOperation = {
     abilityName: 'MyStatusBarViewAbility',
     title: 'Test Demo',
     height: 300,
     moduleName: 'entry'
   };
   ```

   完整接入示例可参考官方教程：[接入状态栏开发](https://developer.huawei.com/consumer/cn/codelabsPortal/carddetails/tutorials_StatusBarExtensionKit)。
2. 将上述[statusBarManager.QuickOperation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/statusbar-extension-manager#quickoperation)的moduleName参数设置为所在模块对应module.json5中module-name字段。要实现鼠标悬停于状态栏时弹出气泡提示，则当前moduleName不可缺省，若未配置moduleName参数，该参数默认为''，则鼠标悬停时不会显示气泡提示，如下图：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/PAm_oJtUS7ymhlWaLOZ0hw/zh-cn_image_0000002794645267.png?HW-CC-KV=V1&HW-CC-Date=20261201T073117Z&HW-CC-Expire=31536000000&HW-CC-Sign=D3A0F79B8062B2EBD080C41E212BFBBA01347C17EEB708B1F73A216A4C373572)
3. 设置状态栏悬停气泡展示内容：需在接入状态栏提供的模块名对应/moduleName/src/main目录下的module.json5文件中，找到对应的abilities-label字段，修改该关键字对应的value值。注意：状态栏label和应用窗口对应的名称是相同字段。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/U24JGaagT32XlOueOgs7zg/zh-cn_image_0000002765046558.png?HW-CC-KV=V1&HW-CC-Date=20261201T073117Z&HW-CC-Expire=31536000000&HW-CC-Sign=1989BE03E06D4320C87078E9EC62DD73F3BB209D2A62AC6A4BF8DD4273758C28 "点击放大")

**Q：PC端应用的系统托盘图标，是否支持根据鼠标左键或右键点击，分别弹出不同的快捷菜单？**

**A** ：系统托盘图标能够识别左键操作：[statusBarManager.QuickOperation](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/statusbar-extension-manager#quickoperation)，但暂不支持快捷菜单的控制。支持右键操作：[statusBarManager.StatusBarGroupMenu](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/statusbar-extension-manager#statusbargroupmenu)，弹出快捷菜单。

**Q：状态栏托盘图标是否支持闪烁或动态改变图标样式？**

**A** ：当前没有接口直接提供图标闪烁的能力。可以通过白图标和正常图标交替出现的方式模拟闪烁效果，调用[statusBarManager.updateStatusBarIcon](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/statusbar-extension-manager#statusbarmanagerupdatestatusbaricon)接口实现图标更新。


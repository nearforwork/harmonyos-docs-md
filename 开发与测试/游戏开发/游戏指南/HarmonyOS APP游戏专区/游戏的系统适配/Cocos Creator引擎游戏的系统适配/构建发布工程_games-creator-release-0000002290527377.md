# 构建发布工程

完成游戏适配后，需从Cocos Creator引擎中构建发布工程。此处以Cocos Creator 2.4.15引擎为例。

1. 在Cocos Creator 2.4.15顶部菜单选择"项目 > 构建发布"，在弹出的"构建发布"窗口填写配置项后，其中：
   * "发布平台"请选择"HarmonyOS Next"。
   * "应用名称ID"请填写游戏包名。获取方式请参见[获取游戏包名](https://developer.huawei.com/consumer/cn/doc/games-guides/games-creator-preparation-0000002290527373#section177836993213)。
   * "js引擎"请选择"JSVM"。

   完成后点击"构建"，构建发布工程。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/lajBguzESGyRr0GdM0LYXQ/zh-cn_image_0000002382174613.png?HW-CC-KV=V1&HW-CC-Date=20261211T004032Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD0B27F868C390A47CE5C28D94C1934E85ABA1410B2546472AD0691DEA347D85)

   * Cocos Creator 2.X工程相对游戏项目路径为build\jsb-link\frameworks\runtime-src\proj.harmonyos-next。
   * Cocos Creator 3.X工程相对游戏项目路径为native\engine\harmonyos-next。
2. 在DevEco Studio中打开工程，工程目录结构说明如下：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/EpSCDmmgQXylC8MTvnhRQg/zh-cn_image_0000002652915208.png?HW-CC-KV=V1&HW-CC-Date=20261211T004032Z&HW-CC-Expire=31536000000&HW-CC-Sign=CDD16CFBCF596E6ABAE0C3CE7AEF7E12CA1DDF3F0B21147286350B146B35A1EC)


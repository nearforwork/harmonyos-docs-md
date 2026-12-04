# 构建发布工程

完成游戏适配后，需从Cocos Creator引擎中构建发布工程。此处以Cocos Creator 2.4.15引擎为例。

1. 在Cocos Creator 2.4.15顶部菜单选择"项目 > 构建发布"，在弹出的"构建发布"窗口填写配置项后，其中：
   * "发布平台"请选择"HarmonyOS Next"。
   * "应用名称ID"请填写游戏包名。获取方式请参见[获取游戏包名](https://developer.huawei.com/consumer/cn/doc/games-guides/games-creator-preparation-0000002290527373#section177836993213)。
   * "js引擎"请选择"JSVM"。

   完成后点击"构建"，构建发布工程。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/lajBguzESGyRr0GdM0LYXQ/zh-cn_image_0000002382174613.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=AFA1AFC95AF2A3FBA1C89E68EC500AF276B843A1FC6083F5ED89FD6DF9FED598)

   * Cocos Creator 2.X工程相对游戏项目路径为build\jsb-link\frameworks\runtime-src\proj.harmonyos-next。
   * Cocos Creator 3.X工程相对游戏项目路径为native\engine\harmonyos-next。
2. 在DevEco Studio中打开工程，工程目录结构说明如下：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/EpSCDmmgQXylC8MTvnhRQg/zh-cn_image_0000002652915208.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A9766499FDE575793526F0DEC1FDABE1BE052301DED2E254B20CEFD880DF466)


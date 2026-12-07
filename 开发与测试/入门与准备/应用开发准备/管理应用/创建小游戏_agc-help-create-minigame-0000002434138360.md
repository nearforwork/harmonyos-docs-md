# 创建小游戏

APP ID是应用开发与发布的关键要素，是识别应用的唯一标识。如需在华为应用市场发布小游戏，或者使用HarmonyOS 开发者中心提供的各类服务，首先要创建小游戏，从而为小游戏生成一个独一无二的APP ID。

## 前提条件

您已[注册华为开发者账号](https://developer.huawei.com/consumer/cn/doc/start/registration-and-verification-0000001053628148)并[实名认证](https://developer.huawei.com/consumer/cn/doc/start/itrna-0000001076878172)。

## 操作步骤

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入开发者管理页面。
2. 在左侧导航栏选择"ID、证书和Profile > APP ID"，进入"APP ID"页面，左上角下拉选择"HarmonyOS"，再点击右上角"创建"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/WPeLuag8TraJ2UIc2DG3dw/zh-cn_image_0000002723832184.png?HW-CC-KV=V1&HW-CC-Date=20261207T073830Z&HW-CC-Expire=31536000000&HW-CC-Sign=18E13E0B9094C110BC24148A05568BD1C8ED0D01AD87B7249988D201558BB335)

3. 进入"新建APP ID"页面，填写小游戏信息，完成后点击"确认"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/9D6si_mXSdSf1vQo0TnPug/zh-cn_image_0000002753431947.png?HW-CC-KV=V1&HW-CC-Date=20261207T073830Z&HW-CC-Expire=31536000000&HW-CC-Sign=1516942F6C76610F3E084A45F22D429436A1549A0C3B5861ECAF361E1A2EB226)

   |参数|说明|
   |:-----|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
   |应用类型|选择"元服务"。|
   |应用名称|小游戏在华为应用市场详情页展示的名称。 名称中不能含有"黄赌毒"等低俗敏感字样，且不能与其他开发者的在架HarmonyOS NEXT应用/元服务/小游戏相同。如提示名称已被占用，请更换新的名称。如果发现有人侵权盗版，可通过[互动中心](https://developer.huawei.com/consumer/cn/message-center/myMessage)提起申诉。 关于小游戏名称的更多要求，请参考[元服务信息审核规范](https://developer.huawei.com/consumer/cn/doc/app/50129)。|
   |应用分类|选择"小游戏"。 > 说明 > 应用分类设置后不支持修改，请谨慎选择。|
   |支持设备|选择小游戏发布后运行的设备，默认选择手机。 > 说明 > * 小游戏只支持手机、平板和PC/2in1设备。 > * 请根据您软件包里声明的设备（即module.json5配置文件中["deviceTypes"标签](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/module-configuration-file#devicetypes标签)的枚举值）勾选对应的支持设备，确保软件包里声明的设备范围大于等于HarmonyOS 开发者中心上勾选的支持设备范围。 > * 在小游戏发布前，您都可以在应用信息页面修改支持设备，支持由单设备改为多设备，或多设备改为单设备。但是小游戏一旦发布，升级时仅允许增加设备类型，不支持删除原有在架小游戏已选择的设备类型。例如，在架小游戏支持的设备类型为"手机"，升级应用时您无法取消勾选"手机"选项。|
   |默认语言|华为应用市场客户端应用详情页中应用相关描述的默认语言，请您根据实际情况选择。如果该应用没有提供本地化语言的应用信息，则应用信息将以默认语言显示。|
   |应用所属项目|为小游戏选择所属的项目。 * 如需将小游戏添加到已有项目，点击下拉框进行选择。 * 如需将小游戏添加到新项目，直接在框中填写新项目名称。|

4. 小游戏APP ID创建成功后进入应用详情页。
   * 您可参考页面向导，继续执行后续操作。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/wnn3cDcnQxys0Uu1Hg8B0Q/zh-cn_image_0000002723673542.png?HW-CC-KV=V1&HW-CC-Date=20261207T073830Z&HW-CC-Expire=31536000000&HW-CC-Sign=FA0321C6878C62C3F01AC8DA93529014E72AC964A01ACC6F8E1FFA8AF1CDF567)

   * 您可以在此查看小游戏的APP ID等详细信息，或者修改小游戏的名称、支持设备、默认语言等。小游戏创建成功后，HarmonyOS 开发者中心会为您自动生成包名，格式为"com.atomicservice.*[appid]* "，不支持手动修改。 注意
     > * 小游戏必须申请"存储空间管理"服务，若未申请该服务会导致小游戏运行出现问题，申请方式请参见[存储空间管理服务](https://developer.huawei.com/consumer/cn/doc/app/agc-help-release-minigame-acl-and-ability-0000002425276004#section17374114165216)。如需使用其他华为开放能力，具体操作请参考[管理接入的华为开放能力](https://developer.huawei.com/consumer/cn/doc/app/agc-help-open-capability-0000002465058093)。
     > * 小游戏必须申请JSVM权限，若未申请该权限会导致小游戏运行出现问题，申请方式请参见[申请JSVM权限](https://developer.huawei.com/consumer/cn/doc/app/agc-help-release-minigame-acl-and-ability-0000002425276004#section93665432464)。如需使用其他ACL权限，具体操作请参考[管理ACL权限](https://developer.huawei.com/consumer/cn/doc/app/agc-help-apply-acl-0000002394212138)。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/1cKhkx0eS-W3tGfw-CaIpw/zh-cn_image_0000002753273317.png?HW-CC-KV=V1&HW-CC-Date=20261207T073830Z&HW-CC-Expire=31536000000&HW-CC-Sign=2E8332A4619AFFA2F2571A6E9C96B15AC269D26EE5D7FF0EB3C8AE122BBC3721)
5. 返回APP ID列表，创建的小游戏会展示在列表中。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/rAF4v9pUTU-pNruXR2czhQ/zh-cn_image_0000002753433225.png?HW-CC-KV=V1&HW-CC-Date=20261207T073830Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C28F9A27574EA43A9481C74078CC572FEFAD65843CCDC4EF8867D683DD2D195)


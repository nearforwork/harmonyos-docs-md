# 配置本地化基础信息（应用名称、图标）

您可以添加应用支持的语言，并配置对应语言的本地化信息。

例如，当您设置简体中文为默认语言，并且只配置中文的本地化信息，那么应用在所有设置的发布国家或地区的信息都将显示中文。如果您还设置了英文的本地化信息，那么语言设置为英文的用户就能看到英文的信息。在支持英文但不支持中文的国家或地区，也都会显示英文。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入"应用管理"页面。
2. 左上角筛选要发布的应用。
3. 左侧导航选择"应用上架 > 应用信息"。
4. 进入"可本地化基础信息"区域，配置语言。 默认展示创建应用时设置的默认语言，点击"管理语言列表"，在"语言选择"弹窗中勾选需要添加的语言。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/wZIe2KbRSQSVRFlREev2ug/zh-cn_image_0000002757039117.png?HW-CC-KV=V1&HW-CC-Date=20261210T030631Z&HW-CC-Expire=31536000000&HW-CC-Sign=255D0F97F179DB9106420A3856AEB7EC8C0954F3EBD4A0313317E29B9F60BBAD)

   当您配置多种语言后，您需要在"语言"下拉列表中依次选择配置的语言，为每种语言配置对应的应用名称和应用图标。如果您没有配置，则系统将使用默认语言配置的信息。
   * 当某语言的右侧显示绿色对勾图标，则表示该语言的本地化基础信息已填写并保存完毕。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/cRgMA-QLSaSRAbryBPveaw/zh-cn_image_0000002719090352.png?HW-CC-KV=V1&HW-CC-Date=20261210T030631Z&HW-CC-Expire=31536000000&HW-CC-Sign=268D911E440631EDA227C384D55B22B7AFC26C37589FC183471ABEBEFF1436F2)

   * 当还有语言对应的本地化信息尚未完善，则会有红色字体进行提示。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/VWf-05XxTD-3to1crSCFbw/zh-cn_image_0000002748530259.png?HW-CC-KV=V1&HW-CC-Date=20261210T030631Z&HW-CC-Expire=31536000000&HW-CC-Sign=8D33298E0CC20733290563236CEE2CA062FD1865E77456355FA3B1D066D86BB5)

5. 填写应用名称。 应用名称默认为创建应用时设置的应用名称。若修改应用名称，应用名称必须满足如下条件：

   * 应用名称必须与软件包中的应用名称一致，且需符合[应用信息审核规范](https://developer.huawei.com/consumer/cn/doc/doccenter-submission/50104#section1729024510210)。
   * 当您的应用发布地区包含中国大陆时，应用名称不能与本账号下、同一语言、同一设备类型的HarmonyOS应用的名称相同。
   * 当您的应用发布地区包含中国大陆时，应用名称不能与其他开发者名下的HarmonyOS应用/元服务的名称相同。

   > 说明
   >
   > 应用名称属于知识产权范畴，重名可能导致侵权纠纷，给您带来不必要的法律风险。请选择独特且具有辨识度的名称，既能体现应用的特色，又能避免侵权风险。如果有提示应用名称被占用，请更换名称。如果发现名称被侵犯盗版，可通过[互动中心](https://developer.huawei.com/consumer/cn/message-center/myMessage)提起申诉。
6. 上传应用图标。若应用支持多种设备，需要选择不同设备的页签进行配置，以下截图仅为示例。应用图标必须与软件包中的应用图标一致，且需符合[应用信息审核规范](https://developer.huawei.com/consumer/cn/doc/doccenter-submission/50104#section1729024510210)与[素材规范](https://developer.huawei.com/consumer/cn/doc/app/agc-help-app-visual-asset-spec-0000002277607976)。 说明
   > * 运动手表和智能手表共用一套素材，统一在"手表"页签上传。
   > * 智慧屏设备素材请在"大屏"页签上传。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/sJjQyu_zR1WwtfiF-6LNDQ/zh-cn_image_0000002748610333.png?HW-CC-KV=V1&HW-CC-Date=20261210T030631Z&HW-CC-Expire=31536000000&HW-CC-Sign=C9CE3888ED485E28FE0A6FF172DB3C269FB3EBE6E3B65C5D85843E25A0AF25DD)


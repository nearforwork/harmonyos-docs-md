# 配置本地化基础信息（名称、图标）

请选择游戏支持的语言，并依次为不同语言配置对应的本地化信息。

例如，游戏设置"简体中文"为默认语言，且仅配置"简体中文"的本地化信息，则游戏在发布的国家或地区都展示"简体中文"的本地化信息。若还配置"英式英语"的本地化信息，那么默认语言设置为"英式英语"的用户设备展示"英式英语"的本地化信息，在支持"英式英语"语言但不支持"简体中文"语言的国家或地区，用户设备展示"英式英语"的本地化信息。

## 前提条件

已按照[应用信息审核规范](https://developer.huawei.com/consumer/cn/doc/app/50104#section1729024510210)和[素材规范](https://developer.huawei.com/consumer/cn/doc/agc-help-app-visual-asset-spec-0000002277607976)，按照不同设备类型，提前准备支持语言的游戏图标。

## 操作步骤

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，点击"应用管理"，左上角筛选待发布的游戏。
2. 左侧导航栏选择"分发 > 应用上架 > 应用信息"。
3. 进入右侧页面的"可本地化基础信息"区域，配置语言。 默认展示创建游戏时设置的默认语言，点击"管理语言列表"，在"语言选择"弹窗中勾选需要添加的语言。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/QLHmfshwSquABnNuz-ySNg/zh-cn_image_0000002735472502.png?HW-CC-KV=V1&HW-CC-Date=20261126T093230Z&HW-CC-Expire=31536000000&HW-CC-Sign=3765653F9A0D56A0F64B7BC24CE63341A6F8A9A63BD4292170F16FF5EAFE9F7F)

   当您配置多种语言后，您需要在"语言"下拉列表中依次选择配置的语言，为每种语言配置对应的游戏名称和游戏图标。如果您没有配置，则系统将使用默认语言配置的信息。
   * 当某语言的右侧显示绿色对勾图标，则表示该语言的本地化基础信息已填写并保存完毕。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/Tt0RdurrSVemSiqqsBSHow/zh-cn_image_0000002718929360.png?HW-CC-KV=V1&HW-CC-Date=20261126T093230Z&HW-CC-Expire=31536000000&HW-CC-Sign=56F643E6433526FA1A7BA3F2BDF234CFFE11CA12FB06506852536ECB1807326D)

   * 当还有语言对应的本地化信息尚未完善，则会有红色字体进行提示。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/DsTQqvY7SEqF9SwQwwnBXw/zh-cn_image_0000002718929362.png?HW-CC-KV=V1&HW-CC-Date=20261126T093230Z&HW-CC-Expire=31536000000&HW-CC-Sign=ABB97E7B60C06A6A93F374F5786D34CDADF31EE2A152C0F37D1E59C6EAABB246)

4. 填写游戏名称。 游戏名称默认为创建游戏时设置的游戏名称。若修改游戏名称，游戏名称必须满足如下条件：

   * 游戏名称必须与软件包中的游戏名称一致。
   * 当您的游戏发布地区包含中国大陆时，游戏名称不能与本账号下、同一语言、同一设备类型、同一应用类型（HarmonyOS应用/元服务）的HarmonyOS应用/元服务的名称相同。
   * 当您的游戏发布地区包含中国大陆时，游戏名称不能与其他开发者名下的HarmonyOS应用/元服务的名称相同。 说明
     >
     > 应用名称属于知识产权范畴，重名可能导致侵权纠纷，给您带来不必要的法律风险。请选择独特且具有辨识度的名称，既能体现应用的特色，又能避免侵权风险。如果有提示游戏名称被占用，请更换名称。如果发现名称被侵犯盗版，可通过[互动中心](https://developer.huawei.com/consumer/cn/message-center/myMessage)提起申诉。
5. 上传游戏图标。 若游戏支持多种设备，需要选择不同设备的页签进行配置。

   以下截图仅为示例，游戏图标必须与软件包中的游戏图标一致。 说明
   > * 运动手表和智能手表共用一套素材，统一在"手表"页签上传。
   > * 智慧屏设备素材请在"大屏"页签上传。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/JlvK28cjSLG4Q3P_hzQq-A/zh-cn_image_0000002748529185.png?HW-CC-KV=V1&HW-CC-Date=20261126T093230Z&HW-CC-Expire=31536000000&HW-CC-Sign=886FFDCEA6B87BF1D0D2C9D0FB7553BDE184FF650E3C11F1D64AD2804981E669)


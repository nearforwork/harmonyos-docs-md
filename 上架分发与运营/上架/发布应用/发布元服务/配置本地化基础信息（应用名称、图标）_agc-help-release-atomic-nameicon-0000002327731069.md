# 配置本地化基础信息（应用名称、图标）

您可以添加元服务支持的语言，并配置对应语言的本地化信息。

例如，当您设置简体中文为默认语言，并且只配置中文的本地化信息，那么元服务在所有设置的发布国家或地区的信息都将显示中文。如果您还设置了英文的本地化信息，那么语言设置为英文的用户就能看到英文的信息。在支持英文但不支持中文的国家或地区，也都会显示英文。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入"应用管理"页面。
2. 左上角筛选要发布的元服务。
3. 左侧导航选择"元服务上架 > 应用信息"。
4. 进入"可本地化基础信息"区域，配置语言。 默认展示创建元服务时设置的默认语言，点击"管理语言列表"，在"语言选择"弹窗中勾选需要添加的语言。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/f3lB1uVjQHimj1k48G1Kxw/zh-cn_image_0000002727642000.png?HW-CC-KV=V1&HW-CC-Date=20261126T093230Z&HW-CC-Expire=31536000000&HW-CC-Sign=55E87304C5B2AE5D935608CF6CC43176F2ED18DF75428247FBE3E9D333F2A8AC)

   当您配置多种语言后，您需要在"语言"下拉列表中依次选择配置的语言，为每种语言配置对应的应用名称和应用图标。如果您没有配置，则系统将使用默认语言配置的信息。
   * 当某语言的右侧显示绿色对勾图标，则表示该语言的本地化基础信息已填写并保存完毕。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/EY5pcKzJRQ2XuOJqbwt-Mw/zh-cn_image_0000002748609815.png?HW-CC-KV=V1&HW-CC-Date=20261126T093230Z&HW-CC-Expire=31536000000&HW-CC-Sign=935C8D96D97329436C4A82EB2998A7F5042BA67864E94BBB0215E5233233386F)

   * 当还有语言对应的本地化信息尚未完善，则会有红色字体进行提示。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/Hewki0fCTheuMVvlAmnlNA/zh-cn_image_0000002748609819.png?HW-CC-KV=V1&HW-CC-Date=20261126T093230Z&HW-CC-Expire=31536000000&HW-CC-Sign=06C7A7F37ED0FC94FBE7ED7694E8BEAC4430CD922FEDFA65904265EF898C681A)

5. 填写元服务名称。 元服务名称默认为创建元服务时设置的应用名称。若修改元服务名称，元服务名称必须满足如下条件：

   * 元服务名称必须与软件包中的名称一致，且需符合[元服务信息审核规范](https://developer.huawei.com/consumer/cn/doc/doccenter-submission/50129#section1044419377214)。
   * 元服务名称不能与本账号下、同一语言、同一设备类型的元服务的名称相同。
   * 元服务名称不能与其他开发者名下的HarmonyOS应用/元服务的名称相同。

   > 说明
   >
   > 应用名称属于知识产权范畴，重名可能导致侵权纠纷，给您带来不必要的法律风险。请选择独特且具有辨识度的名称，既能体现应用的特色，又能避免侵权风险。如果有提示应用名称被占用，请更换名称。如果发现名称被侵犯盗版，可通过[互动中心](https://developer.huawei.com/consumer/cn/message-center/myMessage)提起申诉。
6. 上传元服务图标。若元服务支持多种设备，需要选择不同设备的页签进行配置，以下截图仅为示例。元服务图标必须与软件包中的图标一致，且需符合[元服务信息审核规范](https://developer.huawei.com/consumer/cn/doc/doccenter-submission/50129#section1044419377214)与[素材规范](https://developer.huawei.com/consumer/cn/doc/app/agc-help-app-visual-asset-spec-0000002277607976)。 说明
   > * 运动手表和智能手表共用一套素材，统一在"手表"页签上传。
   > * 智慧屏设备素材请在"大屏"页签上传。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/WERTgxc8T4C4sVAEGPmH9g/zh-cn_image_0000002718929922.png?HW-CC-KV=V1&HW-CC-Date=20261126T093230Z&HW-CC-Expire=31536000000&HW-CC-Sign=B32D8777BF8D5D57F2A50D11C7ED491AE2EEE9B320052758C66DA7524908848B)


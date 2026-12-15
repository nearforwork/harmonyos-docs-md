# 开通云存储服务

首次使用云存储服务前，需要先开通此服务。如果已经开通，可跳过本步骤。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console#/)，进入"应用管理"页面。

2. 在左上角的应用列表中点击"切换至项目"，选择需要开通云存储服务的项目。

3. 在左侧导航栏选择"开放能力配置 > 云存储"，进入云存储页面，点击"立即开通"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/19OXRIqsQfivtY38ay5Thw/zh-cn_image_0000002834466027.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=E72E09E48526939C109B071CC7EE99027BB4FCE2DFE0A7A1207BF55E5558BAA9)
4. 在引导界面输入存储实例名称并设置默认数据处理位置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/qkehoPJZROKSKXIsiKaPew/zh-cn_image_0000002806146276.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=18B5B9332E0534D07C7862FF0F47B6DDB74DCB0526DFEA644607A92118BBD9F1)

   |参数|说明|
   |:-------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------|
   |存储实例|存储实例名称必须符合以下条件： - 只能包含英文小写字母、数字、中划线（-）。 - 只能以数字或字母开头和结尾。 - 要求不少于3个字符，并且不能超过57个字符。 - 不能为IP地址。 - 不能包含连续两个及以上中划线（-）。 - 名称全局唯一，创建后，不能修改。|
   |默认数据处理位置|云存储支持启用多个数据处理位置，具体请参见[设置数据处理位置](https://developer.huawei.com/consumer/cn/doc/app/agc-help-data-location-0000002277923065#section154810363471)。如当前项目已设置数据处理位置，则此处无需再设置。|

5. 点击"下一步"，进入默认安全策略展示界面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/m_xpCVGoQwWm6biVkgGbDg/zh-cn_image_0000002834386035.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=141A304CF6ED7D0EB8244BAAFBCB48F544FAB32F34A4C77D8201DD059B45F0F7)
   > 说明
   >
   > 默认安全策略将允许经过身份验证的用户执行所有读写操作，开通服务时无法修改安全策略。服务开通后，开发者可制定更合适的安全策略来保护其用户数据。关于如何修改安全策略，请参见[安全规则](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-Guides/agc-cloudstorage-securityrules-overview-0000001054966859)。
6. 点击"完成"，开通云存储成功。

   服务开通成功后，HarmonyOS 开发者中心将为开发者创建一个默认存储实例，默认存储实例的名称即为步骤4中配置的存储实例名称+"-五位随机数字字母"的组合，如"bucket001-2wezr"。
7. 如果开发者已启用多个数据处理位置，当需要在不同的数据处理位置管理云存储时，可在云存储页面选择"数据处理位置"下拉选项进行切换。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/dHHSv4dsSsKFndzOG2UGuQ/zh-cn_image_0000002805986348.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A4EC2DDC0B58613B12D469BCBEB1EF4508B8ADC86EA790B8A53DA49ADDAF0B3)


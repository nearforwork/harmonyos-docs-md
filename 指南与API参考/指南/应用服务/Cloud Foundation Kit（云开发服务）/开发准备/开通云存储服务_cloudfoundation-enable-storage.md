# 开通云存储服务

首次使用云存储服务前，需要先开通此服务。如果已经开通，可跳过本步骤。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console#/)，进入"应用管理"页面。

2. 在左上角的应用列表中点击"切换至项目"，选择需要开通云存储服务的项目。

3. 在左侧导航栏选择"开放能力配置 > 云存储"，进入云存储页面，点击"立即开通"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/kI0YwHbeTeaO27pfNt4iwA/zh-cn_image_0000002812745964.png?HW-CC-KV=V1&HW-CC-Date=20261221T083056Z&HW-CC-Expire=31536000000&HW-CC-Sign=A9CF630AF2BA6229B62EC7148ED1A64436FE36BD7E0F9AA305259AAD97F5C219)
4. 在引导界面输入存储实例名称并设置默认数据处理位置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/mcJHs4jMRESx76_r2pJLpw/zh-cn_image_0000002840745807.png?HW-CC-KV=V1&HW-CC-Date=20261221T083056Z&HW-CC-Expire=31536000000&HW-CC-Sign=46191F460DE3267A099470F529D9098EA9ACF7EADC9D137E9C86910803DAF049)

   |参数|说明|
   |:-------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------|
   |存储实例|存储实例名称必须符合以下条件： - 只能包含英文小写字母、数字、中划线（-）。 - 只能以数字或字母开头和结尾。 - 要求不少于3个字符，并且不能超过57个字符。 - 不能为IP地址。 - 不能包含连续两个及以上中划线（-）。 - 名称全局唯一，创建后，不能修改。|
   |默认数据处理位置|云存储支持启用多个数据处理位置，具体请参见[设置数据处理位置](https://developer.huawei.com/consumer/cn/doc/app/agc-help-data-location-0000002277923065#section154810363471)。如当前项目已设置数据处理位置，则此处无需再设置。|

5. 点击"下一步"，进入默认安全策略展示界面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/0WOis3MbQWGxqEZxWaOqtA/zh-cn_image_0000002840625817.png?HW-CC-KV=V1&HW-CC-Date=20261221T083056Z&HW-CC-Expire=31536000000&HW-CC-Sign=0661E56340081D1526C3D27F1315C7070DDEB344F0DDFBABEA271486B0962238)
   > 说明
   >
   > 默认安全策略将允许经过身份验证的用户执行所有读写操作，开通服务时无法修改安全策略。服务开通后，开发者可制定更合适的安全策略来保护其用户数据。关于如何修改安全策略，请参见[安全规则](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-Guides/agc-cloudstorage-securityrules-overview-0000001054966859)。
6. 点击"完成"，开通云存储成功。

   服务开通成功后，HarmonyOS 开发者中心将为开发者创建一个默认存储实例，默认存储实例的名称即为步骤4中配置的存储实例名称+"-五位随机数字字母"的组合，如"bucket001-2wezr"。
7. 如果开发者已启用多个数据处理位置，当需要在不同的数据处理位置管理云存储时，可在云存储页面选择"数据处理位置"下拉选项进行切换。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/5ETxoPXMRaWnf0ButSbbrw/zh-cn_image_0000002812585962.png?HW-CC-KV=V1&HW-CC-Date=20261221T083056Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C04763444ADE0E304BDE7B13EB396E33543F461A67162A60026002DA9376FC6)


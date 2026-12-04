# 开通云存储服务

首次使用云存储服务前，需要先开通此服务。如果已经开通，可跳过本步骤。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console#/)，进入"应用管理"页面。

2. 在左上角的应用列表中点击"切换至项目"，选择需要开通云存储服务的项目。

3. 在左侧导航栏选择"开放能力配置 > 云存储"，进入云存储页面，点击"立即开通"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/r_RNAbAKS4ati5uh_vn-Rg/zh-cn_image_0000002798152586.png?HW-CC-KV=V1&HW-CC-Date=20261130T072731Z&HW-CC-Expire=31536000000&HW-CC-Sign=A81BE9CC7E7D8B4511C9B19C0FF93D12D029C706972605F0FC5451A207ABF81B)
4. 在引导界面输入存储实例名称并设置默认数据处理位置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/0Whxu6Y6TQuZ1MvJxoLbFg/zh-cn_image_0000002797992656.png?HW-CC-KV=V1&HW-CC-Date=20261130T072731Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD819DD8CC3B8264F1F4B068E6B5619E36F8A5896BFA74B90A806570935A3613)

   |参数|说明|
   |:-------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------|
   |存储实例|存储实例名称必须符合以下条件： - 只能包含英文小写字母、数字、中划线（-）。 - 只能以数字或字母开头和结尾。 - 要求不少于3个字符，并且不能超过57个字符。 - 不能为IP地址。 - 不能包含连续两个及以上中划线（-）。 - 名称全局唯一，创建后，不能修改。|
   |默认数据处理位置|云存储支持启用多个数据处理位置，具体请参见[设置数据处理位置](https://developer.huawei.com/consumer/cn/doc/app/agc-help-data-location-0000002277923065#section154810363471)。如当前项目已设置数据处理位置，则此处无需再设置。|

5. 点击"下一步"，进入默认安全策略展示界面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/2RGVp2jQTX6u8e1OVQyfCw/zh-cn_image_0000002826632523.png?HW-CC-KV=V1&HW-CC-Date=20261130T072731Z&HW-CC-Expire=31536000000&HW-CC-Sign=85099FF5A568ECB0E95E799D09A6FB97EE684765C292C79F86876E09C6632145)
   > 说明
   >
   > 默认安全策略将允许经过身份验证的用户执行所有读写操作，开通服务时无法修改安全策略。服务开通后，开发者可制定更合适的安全策略来保护其用户数据。关于如何修改安全策略，请参见[安全规则](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-Guides/agc-cloudstorage-securityrules-overview-0000001054966859)。
6. 点击"完成"，开通云存储成功。

   服务开通成功后，HarmonyOS 开发者中心将为开发者创建一个默认存储实例，默认存储实例的名称即为步骤4中配置的存储实例名称+"-五位随机数字字母"的组合，如"bucket001-2wezr"。
7. 如果开发者已启用多个数据处理位置，当需要在不同的数据处理位置管理云存储时，可在云存储页面选择"数据处理位置"下拉选项进行切换。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/T-HSZNkrS1SPHS46b8rU7g/zh-cn_image_0000002826512583.png?HW-CC-KV=V1&HW-CC-Date=20261130T072731Z&HW-CC-Expire=31536000000&HW-CC-Sign=80985E9C5E0C76AB8CAB46C6B9C8F1B21691FEF96D21C9BE4951E644A446E7AD)


# SaaS服务

购买SaaS服务后，华为会通知服务供应商开通SaaS服务实例。服务成功开通后，您便可以开始使用SaaS服务。同时，您还可以变更购买的SaaS服务的套餐规格。在服务实例过期或关闭后，您也可以选择续费或重新购买。

## 查看

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入"开发者管理"页面。
2. 左侧导航栏选择"财务结算 > 费用 > 订单管理"，进入"已购服务"页签。
3. 选择"交付方式"为"SaaS服务"进行筛选。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/Je3PzqisRYyg04c8Flxjkg/zh-cn_image_0000002729772950.png?HW-CC-KV=V1&HW-CC-Date=20261126T022830Z&HW-CC-Expire=31536000000&HW-CC-Sign=732AC5AFBAAB861A5A84E74687597CBCC272EC480CB39A8B9C5A49698AE54CD7)

   已购服务列表中的SaaS服务订单的各状态含义如下。

   |状态|含义|
   |:---|:----------------------------------------------------------------------------------------------------------------------------------------------|
   |开通中|已购买但还未开通成功的订单。|
   |开通失败|已购买但是开通失败的订单，您可以针对该状态订单[重试开通](#section20102162623216)。|
   |已开通|已购买并开通成功的服务订单，您可以[变更规格](#section1377205119814)或[续费服务](#section8240202312611)以延长服务使用有效期。 > 说明 > 当您变更规格或续费失败后，订单状态会分别变为"已开通（变更规格失败）"和"已开通（续费失败）"。|
   |已过期|已购买开通但已过期的服务订单，您可以[续费服务](#section8240202312611)以延长服务使用有效期。 > 说明 > 当您续费失败后，订单状态会变为"已过期（续费失败）"。|
   |已关闭|已过期且已超过过期后订单关闭周期的服务订单，您可以重新购买后继续使用。|

4. 点击SaaS服务订单右侧"详情"，可查看服务基本信息、当前规格、资源配额及相关订单。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/AAXr12xKSveSoSPQMCDTAQ/zh-cn_image_0000002727595566.png?HW-CC-KV=V1&HW-CC-Date=20261126T022830Z&HW-CC-Expire=31536000000&HW-CC-Sign=9BCF7F1F6AEAA241558F4AD23B0FA7C55782CA1AEF5051B8252C5B087CB4AD4E "点击放大")

## 变更规格及续费

### 续费服务

当您的服务订单处于"已开通"或"已过期"状态时，您可以选择续费服务以继续使用SaaS服务。

续费方式如下：

1. 在已购服务列表筛选出状态为"已开通"或"已过期"的SaaS服务订单，点击操作列的"详情"。 说明
   > * 续费操作在当前有效期基础上续费，即在当前有效期基础上延期。
   > * 如续费失败，您可以点击右侧"详情"，在详情页点击"重试通知"；若重试仍不成功，您可以点击"反馈问题"反馈。
   > * 已购服务订单关闭周期默认为一年，即SaaS服务实例过期一年后未续费则会关闭。订单一经关闭，系统会通知服务商释放资源。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/UXIEB8-xRaSTXV6vLvA3Yw/zh-cn_image_0000002759332129.png?HW-CC-KV=V1&HW-CC-Date=20261126T022830Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B6445BB098ECC1A5B84EF0C7DB4DA5B695D207242DEE638D6FE969C78820B3C)
2. 进入服务详情页，点击页面右上角"续费"。 注意
   >
   > 当您的SaaS服务实例即将到期或已经到期时，HarmonyOS 开发者中心会以邮件、消息和短信的方式通知您，请您在收到通知后及时续费。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/7ptKlHP4QKSXHx-9ip3J2w/zh-cn_image_0000002757315157.png?HW-CC-KV=V1&HW-CC-Date=20261126T022830Z&HW-CC-Expire=31536000000&HW-CC-Sign=296A0C003E7ED82CC61D7FA3F11C0A777978E1CD35AAA1A6CC76427A0C7CFA43)
3. 进入服务商品详情页，增加购买时长后再次购买以续费。

### 变更规格

当您已购买的正式服务的规格已经不能满足您的使用需求，您可以选择变更服务规格。
> 说明
>
> * 只有购买了正式服务且该服务支持规格变更的情况下，您才可以变更服务规格。
> * 如变更规格失败，您可以点击右侧"详情"，在详情页点击"重试通知"；若重试仍不成功，您可以点击"反馈问题"进行反馈。

1. 在已购服务列表，点击"已开通"服务订单右侧"详情"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/flb1c_EZQ-yRANqxDOjTcg/zh-cn_image_0000002729933534.png?HW-CC-KV=V1&HW-CC-Date=20261126T022830Z&HW-CC-Expire=31536000000&HW-CC-Sign=E7784E7A1690ABEB27E69B39E31B563E1135FF2FBF1B3573B6EC8268D8359058)

2. 进入服务详情页，点击右上角"变更规格"。 注意
   > * 当您由价格较高规格套餐更换为价格较低规格套餐时，不会退还差价。
   > * 当您由价格较低规格套餐更换为价格较高规格套餐时，应该补充支付的价格为： [(当前规格套餐价格-原规格套餐价格)*（当前周期剩余天数/当前周期总天数+剩余周期数）]*折扣-代金券金额。

3. 进入服务商品详情页，变更商品规格后再次购买。

## 重新购买

当您的服务订单处于"已关闭"状态时，您可以重新购买SaaS服务。

1. 进入已购服务列表，点击"已关闭"服务订单右侧"详情"。
2. 进入服务详情页，点击顶部提示栏中的"服务商品详情页"链接。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/yARmvmcsRtWxaFfmHQiDSQ/zh-cn_image_0000002727595572.png?HW-CC-KV=V1&HW-CC-Date=20261126T022830Z&HW-CC-Expire=31536000000&HW-CC-Sign=237691F2718B3BE2525470AA60DA74F3440D70C8958B91E53B99CE71DC6150A3)

3. 在服务商品详情页，重新购买服务。 注意
   >
   > 当您的SaaS服务实例即将关闭或已经关闭时，HarmonyOS 开发者中心会以邮件、消息和短信的方式通知您，请您在收到通知后及时续费。

## 重试开通

当您购买服务成功但服务却开通失败时，您可以进入已购服务列表，点击状态为"开通失败"服务订单右侧的"详情"，点击顶部提示中的"重试开通"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/q5-02TRsTIe4g_zbUy_kXw/zh-cn_image_0000002757235259.png?HW-CC-KV=V1&HW-CC-Date=20261126T022830Z&HW-CC-Expire=31536000000&HW-CC-Sign=C8AA6425A4A8F6AA0CC42AC04DC0A8ED216E94AD6A6674DECE15E7117A40DAAE)

点击后订单状态将会变为"开通中"，直到HarmonyOS 开发者中心返回并刷新重试开通结果。若您多次重试开通后仍失败，您也可以点击订单右侧"反馈问题"填写问题详情并提交后等待运维人员处理。 说明
>
> 您反馈的开通失败问题将在1个工作日内在"我的消息"得到回复，请及时关注。

## 使用SaaS服务

由于SaaS服务的软件及其相关的数据集中托管于云端，您通过网页即可访问并使用SaaS服务。依托HarmonyOS 开发者中心，您也可以免登跳转到SaaS服务开始使用。

1. 进入已购服务列表，点击"已开通"服务订单右侧"详情"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/eZ2jwYIrQD2zfJanU6a34Q/zh-cn_image_0000002729774502.png?HW-CC-KV=V1&HW-CC-Date=20261126T022830Z&HW-CC-Expire=31536000000&HW-CC-Sign=332CBDFAD2975741F02F384A723C0680773DA926EFF92B94E5B9648CBFD96723)

2. 进入服务详情页，在"资源配额"区域点击"前往使用"。 说明
   >
   > 免登跳转仅允许团队账号持有者使用，团队成员不可点击"前往使用"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/GTbSyPuoTFWfSGxWRlmhAA/zh-cn_image_0000002727755432.png?HW-CC-KV=V1&HW-CC-Date=20261126T022830Z&HW-CC-Expire=31536000000&HW-CC-Sign=350F95D92E9ED5D4B2C8552F3D77B8BF10ED05B79EFB91778DF6FDFC4A1D4F69)
3. 在跳转网页使用SaaS服务。


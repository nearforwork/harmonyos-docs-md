# 准备游戏信息

## 获取APP ID

APP ID是快游戏的唯一标识，在HarmonyOS 开发者中心创建快游戏后生成。APP ID将在多个服务中使用，您需提前记录下APP ID。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入开发者管理页面。在左侧导航栏选择"ID、证书和Profile > APP ID"，进入"APP ID"页面，左上角下拉选择"Android"，在APP ID列表中找到并点击选择需要查询信息的快游戏。
2. 在应用详情页面下即可获取快游戏的APP ID。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/o2q_WGOZRCSRsbg0NsYa4Q/zh-cn_image_0000002399803477.png?HW-CC-KV=V1&HW-CC-Date=20261229T054031Z&HW-CC-Expire=31536000000&HW-CC-Sign=7FA6A567EE1B25C5EC9D20707A10D976EB548721B65CAFADD7E95AA841087720)

## 获取游戏公钥和私钥

若在服务端对账号登录数据进行加签、验签，您需提前记录下游戏公钥和游戏私钥。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入应用管理页面，在左上角筛选需要查询信息的快游戏。
2. 选择"开放能力配置 > 游戏服务"，记录下游戏公钥与游戏私钥。
   * 游戏公钥：RSA公钥，可验证华为游戏服务器的验签结果。
   * 游戏私钥：RSA私钥，可对登录数据进行加签，并传递给华为游戏服务器。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/vYZETDzCSYWJFqEm8VYUiw/zh-cn_image_0000002366163684.png?HW-CC-KV=V1&HW-CC-Date=20261229T054031Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F43B9FE69BC83DF9B7C86023A72B68D5870E39CE66FB7AD4E8644DD28A3D0BA)

## 获取支付公钥

若快游戏需在服务端对购买返回数据进行验签，以保证数据未被篡改，您需提前记录下支付公钥。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入应用管理页面，在左上角筛选需要查询信息的快游戏。
2. 选择"盈利 > 应用内支付服务"，若首次设置应用内支付服务的配置项，请点击"设置"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/QOmw0y5ZQ42e27mjFcl4YA/zh-cn_image_0000002399683577.png?HW-CC-KV=V1&HW-CC-Date=20261229T054031Z&HW-CC-Expire=31536000000&HW-CC-Sign=71BD8A1FCDC45F0C05BC3BFEC985FC56030D087AD7979AD3F5DC499322ADD47A)

3. 在"应用内支付服务 > 应用配置"页面记录快游戏的支付公钥。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/SHZavTwQSZagfsYpVTl2eg/zh-cn_image_0000002366003784.png?HW-CC-KV=V1&HW-CC-Date=20261229T054031Z&HW-CC-Expire=31536000000&HW-CC-Sign=2832228BD9612990173C064EF7BDC5A579164461D967AD9D646B46FBD2BDD913)

## 获取支付ID

支付ID是由华为开发者联盟给开发者分配，即商户ID。支付ID、商户ID和开发者ID三者相同。用于开发中对merchantId参数的设置。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入开发者管理页面。
2. 在"生态服务"卡片内选择"支付"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/2gKksSa5TDW1amsm7Oqogg/zh-cn_image_0000002399803481.png?HW-CC-KV=V1&HW-CC-Date=20261229T054031Z&HW-CC-Expire=31536000000&HW-CC-Sign=44E4465FFF27AF3B5123F7DF8531D4B6091B7AE151FE4BA67B3F3934865D47C5)

3. 点击"获取支付信息"打开"获取支付信息"窗口。 说明
   >
   > 如果在"支付"页面没有找到需要使用支付ID的应用，表示应用尚未申请支付服务，请检查是否已为应用申请支付服务。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/09/v3/SVn3aoOpRr-HWtcIlWsHcw/zh-cn_image_0000002366163688.png?HW-CC-KV=V1&HW-CC-Date=20261229T054031Z&HW-CC-Expire=31536000000&HW-CC-Sign=2A6DD1B8C7A29D2B103F7D2B2C790A5111EC781500FD90958FB077F66275D2F3)
4. 在"获取支付信息"窗口获取支付ID，即商户ID。支付ID、商户ID和开发者ID三者相同。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/JK-onZqoQU-y1YjyDK_1Pg/zh-cn_image_0000002399683581.png?HW-CC-KV=V1&HW-CC-Date=20261229T054031Z&HW-CC-Expire=31536000000&HW-CC-Sign=0067E68878A590AFC0742E2B48A591E5DEAF96D261900A19A180A5B933489ECE)

## 获取项目ID

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入开发者管理页面。在左侧导航栏选择"ID、证书和Profile > APP ID"，进入"APP ID"页面，左上角下拉选择"Android"，在APP ID列表中找到并点击选择需要查询信息的快游戏。
2. 点击"项目管理"，记录项目下的"项目ID"信息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/o4beY9TgR2ebSZqtjauU6g/zh-cn_image_0000002594221392.png?HW-CC-KV=V1&HW-CC-Date=20261229T054031Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B70A92DA146BDC4A52A807DAF23C75A8E1C6AB814F5AF513B838C0F45E90CBA)

## 获取Client ID

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入开发者管理页面。在左侧导航栏选择"ID、证书和Profile > APP ID"，进入"APP ID"页面，左上角下拉选择"Android"，在APP ID列表中找到并点击选择需要查询信息的快游戏。
2. 在应用详情页面下即可记录应用下的"Client ID"信息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/5lNMUxNsRxqnHF3sgVbEVQ/zh-cn_image_0000002624620861.png?HW-CC-KV=V1&HW-CC-Date=20261229T054031Z&HW-CC-Expire=31536000000&HW-CC-Sign=9AB03AD5D98BC320A958B4960E902DA1F08F58114DDD4D1B7A8CA1BB4FCA0F45)


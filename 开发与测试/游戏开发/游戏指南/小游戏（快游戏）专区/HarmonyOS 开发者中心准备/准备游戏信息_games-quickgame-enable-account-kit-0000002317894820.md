# 准备游戏信息

## 获取APP ID

APP ID是快游戏的唯一标识，在HarmonyOS 开发者中心创建快游戏后生成。APP ID将在多个服务中使用，您需提前记录下APP ID。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入开发者管理页面。在左侧导航栏选择"ID、证书和Profile > APP ID"，进入"APP ID"页面，左上角下拉选择"Android"，在APP ID列表中找到并点击选择需要查询信息的快游戏。
2. 在应用详情页面下即可获取快游戏的APP ID。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/o2q_WGOZRCSRsbg0NsYa4Q/zh-cn_image_0000002399803477.png?HW-CC-KV=V1&HW-CC-Date=20261210T113231Z&HW-CC-Expire=31536000000&HW-CC-Sign=D7E0D4F0E466E1E4DA54F99D7D0CBD0C809CCAF42C94059474159F52F3F09840)

## 获取游戏公钥和私钥

若在服务端对账号登录数据进行加签、验签，您需提前记录下游戏公钥和游戏私钥。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入应用管理页面，在左上角筛选需要查询信息的快游戏。
2. 选择"开放能力配置 > 游戏服务"，记录下游戏公钥与游戏私钥。
   * 游戏公钥：RSA公钥，可验证华为游戏服务器的验签结果。
   * 游戏私钥：RSA私钥，可对登录数据进行加签，并传递给华为游戏服务器。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/vYZETDzCSYWJFqEm8VYUiw/zh-cn_image_0000002366163684.png?HW-CC-KV=V1&HW-CC-Date=20261210T113231Z&HW-CC-Expire=31536000000&HW-CC-Sign=0842FBC7ACAF275A49D9D0D73FBAA3B8FC2297F5E181E6D705D783056CB3C3E9)

## 获取支付公钥

若快游戏需在服务端对购买返回数据进行验签，以保证数据未被篡改，您需提前记录下支付公钥。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入应用管理页面，在左上角筛选需要查询信息的快游戏。
2. 选择"盈利 > 应用内支付服务"，若首次设置应用内支付服务的配置项，请点击"设置"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/QOmw0y5ZQ42e27mjFcl4YA/zh-cn_image_0000002399683577.png?HW-CC-KV=V1&HW-CC-Date=20261210T113231Z&HW-CC-Expire=31536000000&HW-CC-Sign=B9C3A850C2DBF8AF9BB4E07635122C6CCAAA7605A36EA8EF9F43FBA43E1226FA)

3. 在"应用内支付服务 > 应用配置"页面记录快游戏的支付公钥。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/SHZavTwQSZagfsYpVTl2eg/zh-cn_image_0000002366003784.png?HW-CC-KV=V1&HW-CC-Date=20261210T113231Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D8AA1AA25D6858C4FA54663B2C77F1F09858294A29115A59472E0234E94D169)

## 获取支付ID

支付ID是由华为开发者联盟给开发者分配，即商户ID。支付ID、商户ID和开发者ID三者相同。用于开发中对merchantId参数的设置。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入开发者管理页面。
2. 在"生态服务"卡片内选择"支付"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/2gKksSa5TDW1amsm7Oqogg/zh-cn_image_0000002399803481.png?HW-CC-KV=V1&HW-CC-Date=20261210T113231Z&HW-CC-Expire=31536000000&HW-CC-Sign=9330A2E908731686029474FC0919A0D1984004297331591DB5C87896EA34A968)

3. 点击"获取支付信息"打开"获取支付信息"窗口。 说明
   >
   > 如果在"支付"页面没有找到需要使用支付ID的应用，表示应用尚未申请支付服务，请检查是否已为应用申请支付服务。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/09/v3/SVn3aoOpRr-HWtcIlWsHcw/zh-cn_image_0000002366163688.png?HW-CC-KV=V1&HW-CC-Date=20261210T113231Z&HW-CC-Expire=31536000000&HW-CC-Sign=B036B275E242544B0794EC83381D3B43A11DEA84A088D8B0F743276A520338ED)
4. 在"获取支付信息"窗口获取支付ID，即商户ID。支付ID、商户ID和开发者ID三者相同。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/JK-onZqoQU-y1YjyDK_1Pg/zh-cn_image_0000002399683581.png?HW-CC-KV=V1&HW-CC-Date=20261210T113231Z&HW-CC-Expire=31536000000&HW-CC-Sign=9CF2FE9DEAC550C68FB1FF266AD6A8B809AC96FB5AEF3BE1C85E4F8A54A6042C)

## 获取项目ID

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入开发者管理页面。在左侧导航栏选择"ID、证书和Profile > APP ID"，进入"APP ID"页面，左上角下拉选择"Android"，在APP ID列表中找到并点击选择需要查询信息的快游戏。
2. 点击"项目管理"，记录项目下的"项目ID"信息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/o4beY9TgR2ebSZqtjauU6g/zh-cn_image_0000002594221392.png?HW-CC-KV=V1&HW-CC-Date=20261210T113231Z&HW-CC-Expire=31536000000&HW-CC-Sign=BDF26008C5876C4302083C4222DEC9465073182AF571BD9E181F1AB52F6ED198)

## 获取Client ID

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入开发者管理页面。在左侧导航栏选择"ID、证书和Profile > APP ID"，进入"APP ID"页面，左上角下拉选择"Android"，在APP ID列表中找到并点击选择需要查询信息的快游戏。
2. 在应用详情页面下即可记录应用下的"Client ID"信息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/5lNMUxNsRxqnHF3sgVbEVQ/zh-cn_image_0000002624620861.png?HW-CC-KV=V1&HW-CC-Date=20261210T113231Z&HW-CC-Expire=31536000000&HW-CC-Sign=45FCDEA99009747B36435B0E569570FA7CBB81443882A9E4F367ED3D8DEF5082)


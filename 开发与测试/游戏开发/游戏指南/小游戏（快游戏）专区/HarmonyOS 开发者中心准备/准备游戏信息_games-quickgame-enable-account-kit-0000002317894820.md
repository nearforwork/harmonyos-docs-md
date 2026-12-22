# 准备游戏信息

## 获取APP ID

APP ID是快游戏的唯一标识，在HarmonyOS 开发者中心创建快游戏后生成。APP ID将在多个服务中使用，您需提前记录下APP ID。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入开发者管理页面。在左侧导航栏选择"ID、证书和Profile > APP ID"，进入"APP ID"页面，左上角下拉选择"Android"，在APP ID列表中找到并点击选择需要查询信息的快游戏。
2. 在应用详情页面下即可获取快游戏的APP ID。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/o2q_WGOZRCSRsbg0NsYa4Q/zh-cn_image_0000002399803477.png?HW-CC-KV=V1&HW-CC-Date=20261222T061831Z&HW-CC-Expire=31536000000&HW-CC-Sign=7F30BCA1F01D5F2B32924FFD16DA3DC142CC832BC4193C0131BB8F16983B8296)

## 获取游戏公钥和私钥

若在服务端对账号登录数据进行加签、验签，您需提前记录下游戏公钥和游戏私钥。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入应用管理页面，在左上角筛选需要查询信息的快游戏。
2. 选择"开放能力配置 > 游戏服务"，记录下游戏公钥与游戏私钥。
   * 游戏公钥：RSA公钥，可验证华为游戏服务器的验签结果。
   * 游戏私钥：RSA私钥，可对登录数据进行加签，并传递给华为游戏服务器。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/vYZETDzCSYWJFqEm8VYUiw/zh-cn_image_0000002366163684.png?HW-CC-KV=V1&HW-CC-Date=20261222T061831Z&HW-CC-Expire=31536000000&HW-CC-Sign=91DE178E37AE616417BCD1195E853514EFC92882CA95349E4069BD1049EB0AB8)

## 获取支付公钥

若快游戏需在服务端对购买返回数据进行验签，以保证数据未被篡改，您需提前记录下支付公钥。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入应用管理页面，在左上角筛选需要查询信息的快游戏。
2. 选择"盈利 > 应用内支付服务"，若首次设置应用内支付服务的配置项，请点击"设置"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/QOmw0y5ZQ42e27mjFcl4YA/zh-cn_image_0000002399683577.png?HW-CC-KV=V1&HW-CC-Date=20261222T061831Z&HW-CC-Expire=31536000000&HW-CC-Sign=2730565011508D0BFF29F29EA38B31A03FE124744B86FECED02EBB8A5869DF7F)

3. 在"应用内支付服务 > 应用配置"页面记录快游戏的支付公钥。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/SHZavTwQSZagfsYpVTl2eg/zh-cn_image_0000002366003784.png?HW-CC-KV=V1&HW-CC-Date=20261222T061831Z&HW-CC-Expire=31536000000&HW-CC-Sign=23FEFEF16747A608852720FC62FC07F0869467FCF1532248E2319D90E8372A64)

## 获取支付ID

支付ID是由华为开发者联盟给开发者分配，即商户ID。支付ID、商户ID和开发者ID三者相同。用于开发中对merchantId参数的设置。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入开发者管理页面。
2. 在"生态服务"卡片内选择"支付"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/2gKksSa5TDW1amsm7Oqogg/zh-cn_image_0000002399803481.png?HW-CC-KV=V1&HW-CC-Date=20261222T061831Z&HW-CC-Expire=31536000000&HW-CC-Sign=4BC5A9062B8D8FDA825690C7F3706F89550E6E29AFF1710A4348767EBE138F55)

3. 点击"获取支付信息"打开"获取支付信息"窗口。 说明
   >
   > 如果在"支付"页面没有找到需要使用支付ID的应用，表示应用尚未申请支付服务，请检查是否已为应用申请支付服务。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/09/v3/SVn3aoOpRr-HWtcIlWsHcw/zh-cn_image_0000002366163688.png?HW-CC-KV=V1&HW-CC-Date=20261222T061831Z&HW-CC-Expire=31536000000&HW-CC-Sign=D6F4417743F8ADE23F547BA3C7AC693E98FF56C72B64099C56A0C84F882F0E08)
4. 在"获取支付信息"窗口获取支付ID，即商户ID。支付ID、商户ID和开发者ID三者相同。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/JK-onZqoQU-y1YjyDK_1Pg/zh-cn_image_0000002399683581.png?HW-CC-KV=V1&HW-CC-Date=20261222T061831Z&HW-CC-Expire=31536000000&HW-CC-Sign=83A19AD571A0F7A01C2E774D8CC61BB2A56B352AB0094A412C6DE30D89ECE240)

## 获取项目ID

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入开发者管理页面。在左侧导航栏选择"ID、证书和Profile > APP ID"，进入"APP ID"页面，左上角下拉选择"Android"，在APP ID列表中找到并点击选择需要查询信息的快游戏。
2. 点击"项目管理"，记录项目下的"项目ID"信息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/o4beY9TgR2ebSZqtjauU6g/zh-cn_image_0000002594221392.png?HW-CC-KV=V1&HW-CC-Date=20261222T061831Z&HW-CC-Expire=31536000000&HW-CC-Sign=49D26F602A78FBE7B50107668AAE74C4E9AFF400F9915BB08D8A66523BA039D3)

## 获取Client ID

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入开发者管理页面。在左侧导航栏选择"ID、证书和Profile > APP ID"，进入"APP ID"页面，左上角下拉选择"Android"，在APP ID列表中找到并点击选择需要查询信息的快游戏。
2. 在应用详情页面下即可记录应用下的"Client ID"信息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/5lNMUxNsRxqnHF3sgVbEVQ/zh-cn_image_0000002624620861.png?HW-CC-KV=V1&HW-CC-Date=20261222T061831Z&HW-CC-Expire=31536000000&HW-CC-Sign=1386C419AF7F5314518F123EBBA526363B5F5700314919703631C72CD4B5C489)


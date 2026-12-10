# 创建API客户端凭证

API客户端凭证是HarmonyOS 开发者中心用于管理用户访问Connect API的身份凭据，您可以给不同角色创建不同的API客户端凭证，使不同角色可以访问对应权限的Connect API。在访问某个API前，必须创建有权访问该API的API客户端凭证。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)，选择"开发者管理"。
2. 在左侧导航栏选择"ID、证书和Profile > 凭证 > 开发者级凭证"，点击"API客户端凭证"版块右上角"创建"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/b91jMv2VQCy-ffie8vei2Q/zh-cn_image_0000002407235049.png?HW-CC-KV=V1&HW-CC-Date=20261210T113233Z&HW-CC-Expire=31536000000&HW-CC-Sign=768B150C5376A7E8A5138ACB483078E48F6A54B43DA3C23D3B3F9564A0C78386)
3. 在"名称"列输入自定义的客户端名称，"项目"保持默认值"N/A"，选择对应的"角色"（管理员/APP管理员/开发），点击"确认"。 说明
   >
   > "项目"请务必保持为"N/A"，表示创建的客户端为团队级的API客户端。如果不为N/A，将会导致调用API时返回403错误。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/eJUMt1FvSkCWyf98WrldKg/zh-cn_image_0000002373715462.png?HW-CC-KV=V1&HW-CC-Date=20261210T113233Z&HW-CC-Expire=31536000000&HW-CC-Sign=C2FAA015D09ABC3748069A9156A3E6BB3E92567CB1037112D340CDCCC87EA199)


4. 客户端凭证创建成功后，记录下客户端信息列表中"客户端ID"和"密钥"的值。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/NbdYdMQfQAOQ__09klKQBA/zh-cn_image_0000002407115177.png?HW-CC-KV=V1&HW-CC-Date=20261210T113233Z&HW-CC-Expire=31536000000&HW-CC-Sign=EA74276528083B89A1B6BE0FE212373674A959C50A8F2A80063FFA282D4B8534)

创建API客户端凭证后，您下一步需要根据客户端ID和密钥信息获取访问API的Token，后续使用请参见[获取Token（团队级）](https://developer.huawei.com/consumer/cn/doc/games-references/gamemme-obtaintoken-restapi-0000002358963836)。


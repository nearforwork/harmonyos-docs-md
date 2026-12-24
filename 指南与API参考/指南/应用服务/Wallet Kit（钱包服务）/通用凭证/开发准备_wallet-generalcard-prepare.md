# 开发准备

## 创建Wallet Kit服务

请先参考"[应用开发准备](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/application-dev-overview)"完成基本准备工作和指纹配置，再继续以下开发活动。

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)，点击"开发与服务"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/lWnjrwIxRpepaqI7H1-dLw/zh-cn_image_0000002812746346.png?HW-CC-KV=V1&HW-CC-Date=20261221T083055Z&HW-CC-Expire=31536000000&HW-CC-Sign=9D91F2169AEBA34D5DECC573E663F1D9DBEA355C7B239EF9D89B78FB18C30764)
2. 选择对应项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/jXjnU2OtSAWmTKnOV7jeAg/zh-cn_image_0000002840746189.png?HW-CC-KV=V1&HW-CC-Date=20261221T083055Z&HW-CC-Expire=31536000000&HW-CC-Sign=64B3FC52F1CAC45B9DC00011F6BD55B8019A66839292A548C48D4A6186455563)
3. 选择"钱包服务"，点击"申请服务"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/SQBHSIpQRgOfdVXDfFeRsQ/zh-cn_image_0000002840746191.png?HW-CC-KV=V1&HW-CC-Date=20261221T083055Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C2E02A9C87E4A51724A1A5AB5C1F772B785E685655677C99DA1B60C2713C74A)
4. 点击"点击申请"，并选择新版本。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/BO6f-FkZRpuSSswDXIg5vA/zh-cn_image_0000002840626201.png?HW-CC-KV=V1&HW-CC-Date=20261221T083055Z&HW-CC-Expire=31536000000&HW-CC-Sign=7DDF3A20CEBC3940C8CCF66A0D2684095FE8F9C3B5E648E0889930E8544371B6)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/apwCZ9zCSRiq8CIGs2tPaA/zh-cn_image_0000002840746201.png?HW-CC-KV=V1&HW-CC-Date=20261221T083055Z&HW-CC-Expire=31536000000&HW-CC-Sign=E470BEC5787B9799971CCDA3224E99214C2335EFBA8C52F69F8E49E86D023325)
5. 配置Wallet Kit服务参数：服务类型选择票，服务子类型选择通用凭证，服务项目按需选择，并指定服务号、开发者服务公钥及开发者云侧服务地址前缀后，点击"下一步"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/zmIhnwmJQNCsEqBatb5gmw/zh-cn_image_0000002840626211.png?HW-CC-KV=V1&HW-CC-Date=20261221T083055Z&HW-CC-Expire=31536000000&HW-CC-Sign=75C5487E9FB70156D14FA2C580C1FDBC55F786DB9D3262334D2848100D01AF49)

   |**参数**|**说明**|
   |:------|:-----------------------------------------------------------------------------------------------|
   |服务名称|Wallet Kit首页列表展示该开发者所有创建的服务时，服务名称用于区分不同的服务。建议命名为公司简称+Wallet Kit+应用场景，长度不超过64个字符。|
   |服务类型|固定选择"票"。|
   |服务子类型|固定选择"通用凭证"。|
   |服务项目|选择接入的服务项目。|
   |默认卡名称|在钱包内显示的默认卡名称，长度不超过64个字符。|
   |服务号|开发者服务号，用于区分不同的项目和服务。建议格式为【hwpass.公司简称.项目名称.pass.服务项目】，须以hwpass开头 (自动填充，无需输入)，可为数字、字母，长度不超过32个字符。|
   |服务公钥|Wallet Kit服务器认证开发者身份的凭证。依据页面上的"公钥操作步骤指导说明"生成公钥并回填。|
   |服务器地址前缀|开发者服务器地址，用于Wallet Kit服务器在开卡或删卡成功后回调开发者。如果不需要回调结果，可以不填该字段。|

6. 配置NFC&二维码参数：按需选择卡片激活设备限制，可展码通行，但不涉及NFC，默认在用户华为账号登录的所有设备可见，不支持动态二维码，推荐配置如下。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/B_wIoZiOQzOoYU8VxFN8MA/zh-cn_image_0000002840626241.png?HW-CC-KV=V1&HW-CC-Date=20261221T083055Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D4F7C62B994A5AB76640753B982BD01B52B5B4A6C18AC2C157C997F9766B878)
7. 配置添加预览信息：按要求上传卡面底图。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/89E6r0JMS3mkmCuiWBOSoQ/zh-cn_image_0000002812586386.png?HW-CC-KV=V1&HW-CC-Date=20261221T083055Z&HW-CC-Expire=31536000000&HW-CC-Sign=ABAE1A9604E11389C510A3A26F7F49782201A6685241D18D3B6066D55D07B79C)
8. 配置卡详情页信息：按需配置卡面个性化信息，功能区，运营区以及官方App/元服务跳转。

   基本信息配置：可指定背景色、字体颜色、LOGO等，并输入样例信息查看实际通用凭证的效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/lX2L3sqARAapZKAlwblS7w/zh-cn_image_0000002812746392.png?HW-CC-KV=V1&HW-CC-Date=20261221T083055Z&HW-CC-Expire=31536000000&HW-CC-Sign=15BC9669E86E00BBA63E6E42F677204D1554B9A2E3D9836E1BBF887AC90F3BF3)

   主要信息配置：支持自定义标签及内容，最多支持4个栏位。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/UhpsRD7RSMOnRc3wYkC3eA/zh-cn_image_0000002840746225.png?HW-CC-KV=V1&HW-CC-Date=20261221T083055Z&HW-CC-Expire=31536000000&HW-CC-Sign=C0E5A46923F5BC3B514C06D27280955447FEBC832BF7628AF98E1F1824087C6D)

   次要信息配置：支持自定义标签及内容，最多支持4个栏位。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/hfRVLQ7vTyCL4QB3eVJ00A/zh-cn_image_0000002840626235.png?HW-CC-KV=V1&HW-CC-Date=20261221T083055Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF77FEA6180E80069FA1C61D93FCD5037935512A624A2AB919CC063DE4296713)

   功能区配置：支持卡片信息和删除功能。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/kPgMxm5SSpeMhqRqjgsLcw/zh-cn_image_0000002812746386.png?HW-CC-KV=V1&HW-CC-Date=20261221T083055Z&HW-CC-Expire=31536000000&HW-CC-Sign=FE345061E098494972710264DA4AF43E8B3E2AA81D6E0FFAA1D9414CED2B1154)

   |**参数**|**说明**|
   |:-----|:-----------------------------------------------------------------------------|
   |卡片信息|用于展示卡面提供服务方（按需配置多语言）信息，按需勾选卡号和联系客服（客服电话方便用户联系）。在详情页点击卡面信息会跳转卡面信息展示。右边可以看到预览效果。|
   |删除|用于控制钱包内删卡。|

   运营区配置：可以按需配置服务菜单（最多支持5个），按需配置是否提供使用记录查看链接以及华为服务号入口，右边可以查看配置的预览效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/DU9FREA5QpKG9C9Fl515SQ/zh-cn_image_0000002840746227.png?HW-CC-KV=V1&HW-CC-Date=20261221T083055Z&HW-CC-Expire=31536000000&HW-CC-Sign=1F429CAFA5FB29F67C39672107DF50A06D839F0AE3BF0A2752CCE592A292BC8B)

   |**参数**|**说明**|
   |:-----------|:----------------------------------------------|
   |服务菜单|用于控制详情页的运营区。如果需要配置，点添加按钮后需要配置菜单名称（多语言可选）以及跳转地址。|
   |是否提供使用记录查看链接|用于控制详情页的运营区是否展示使用记录。|
   |是否提供华为服务号入口|控制详情页的运营区的服务号是否展示，如果需要配置，则填写开通服务号的ID和名称。|

   官方App/元服务跳转配置：按需配置官方App/元服务跳转，如果选择是，需要按需配置跳转链接，右边可以查看配置的预览效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/8aQpaXUkSPOrSqgXsnZOSA/zh-cn_image_0000002840626237.png?HW-CC-KV=V1&HW-CC-Date=20261221T083055Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA0FB2322BEF8CE8DB8BC6D17B1CB0186BC0F31F16852DB589CC77A402B0267B)
9. 提交前进行信息核对及预览，确认无误后，点击"提交"完成通用凭证Wallet Kit服务接入配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/R0Wq0sy6QWGXsQps2g9oYQ/zh-cn_image_0000002840746205.png?HW-CC-KV=V1&HW-CC-Date=20261221T083055Z&HW-CC-Expire=31536000000&HW-CC-Sign=E8807A482FFF32162AA43AD192990A9992D4D9C16D3BBB9682D6035556D30E82)


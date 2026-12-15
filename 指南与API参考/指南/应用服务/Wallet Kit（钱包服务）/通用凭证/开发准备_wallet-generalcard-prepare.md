# 开发准备

## 创建Wallet Kit服务

请先参考"[应用开发准备](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/application-dev-overview)"完成基本准备工作和指纹配置，再继续以下开发活动。

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)，点击"开发与服务"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/mADKeXEoSzKIyzMhbGN-2g/zh-cn_image_0000002834466411.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=710C1134594B25A651398841890862A97BBC105F95A613D97798BD4B3A14632F)
2. 选择对应项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/h0Z5XhCKTEufBNOZeR0B1Q/zh-cn_image_0000002806146658.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=FA6613630BFEB5B9E1614765DE98DAC1ED4CD362E05BD302E1A9E4C83AE0BE57)
3. 选择"钱包服务"，点击"申请服务"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/hlptZZY1ToygOmvMdAV5OQ/zh-cn_image_0000002806146660.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B6E78C184DC3B2F8F4F5229F6E9C1A324779166E95456AF6DD7B498FD53C990)
4. 点击"点击申请"，并选择新版本。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/N-0hnnODTX2g7HHw2WwmJA/zh-cn_image_0000002834386421.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=439882B67A873911E1579601E727A2EFBA6970EB0C96C6CB804D6868BB5D28D9)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/IFrsPyeQQeOrIlZ0S0H6Bg/zh-cn_image_0000002806146670.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=972E49591BDA5AB467A6C3B5C3A94F90724780B2BA25D6F6BF9F0483214DE9A7)
5. 配置Wallet Kit服务参数：服务类型选择票，服务子类型选择通用凭证，服务项目按需选择，并指定服务号、开发者服务公钥及开发者云侧服务地址前缀后，点击"下一步"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/Hghhs8aCSGW-yw_kJ4kc_A/zh-cn_image_0000002834386431.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=7199174DE49CF38DF08BFC03E237B86FD56302DFA5087C0D27F920554938974E)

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/27YrWbf6Svi89Tk4m4hp_A/zh-cn_image_0000002834386463.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=D91B005F398376EB0B1B9D619C88B318B7D3A7C688C92AEBC31F326AACE5FE35)
7. 配置添加预览信息：按要求上传卡面底图。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/3Ta5l_tDRASXkdRMo6W3zQ/zh-cn_image_0000002805986772.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E4DD1707482AB5D3AE4D950BFB2BE704D5D6FA869FE306F64582A55C8050411)
8. 配置卡详情页信息：按需配置卡面个性化信息，功能区，运营区以及官方App/元服务跳转。

   基本信息配置：可指定背景色、字体颜色、LOGO等，并输入样例信息查看实际通用凭证的效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/oSl-QVIrSJK4a3o3iCER2g/zh-cn_image_0000002834466455.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=0EA5CD7D183D7A1EB83F076CC23F3709E7AE48FDBE331822A9647E59C31E66F3)

   主要信息配置：支持自定义标签及内容，最多支持4个栏位。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/EK26HrOJQvyX73NWOVaR8g/zh-cn_image_0000002806146694.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C1E0E4E98FE8A8965836FDF79C802E24FDB95F717951B08007CF02D4AFC80C5)

   次要信息配置：支持自定义标签及内容，最多支持4个栏位。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/W6fvy5vmS0OPE4B62QZoOw/zh-cn_image_0000002834386455.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=883E1BA306816897037285592F569169B8F791B220D0E7CE6DA341E0B8ED1A2C)

   功能区配置：支持卡片信息和删除功能。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/l2jtUVBMTN6UOAKRx4buyw/zh-cn_image_0000002834466449.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=197904AEE11C3D0BF3DE8ADC1524306B4E1C830D903DD4846FF91EAAF1177A7C)

   |**参数**|**说明**|
   |:-----|:-----------------------------------------------------------------------------|
   |卡片信息|用于展示卡面提供服务方（按需配置多语言）信息，按需勾选卡号和联系客服（客服电话方便用户联系）。在详情页点击卡面信息会跳转卡面信息展示。右边可以看到预览效果。|
   |删除|用于控制钱包内删卡。|

   运营区配置：可以按需配置服务菜单（最多支持5个），按需配置是否提供使用记录查看链接以及华为服务号入口，右边可以查看配置的预览效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/SNW42uN8SJKw9rD1LsanYg/zh-cn_image_0000002806146696.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=2735C82B9174B05AC715E414C61E32EB5A86735B868167514DE8EAE3AE688AB0)

   |**参数**|**说明**|
   |:-----------|:----------------------------------------------|
   |服务菜单|用于控制详情页的运营区。如果需要配置，点添加按钮后需要配置菜单名称（多语言可选）以及跳转地址。|
   |是否提供使用记录查看链接|用于控制详情页的运营区是否展示使用记录。|
   |是否提供华为服务号入口|控制详情页的运营区的服务号是否展示，如果需要配置，则填写开通服务号的ID和名称。|

   官方App/元服务跳转配置：按需配置官方App/元服务跳转，如果选择是，需要按需配置跳转链接，右边可以查看配置的预览效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/g50numXjRIWNR39cdlBzEQ/zh-cn_image_0000002834386459.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=9BA1A8961443593F7606960D2F7043DC3774D1C191EFAB3AC4386F0B48FBF4C3)
9. 提交前进行信息核对及预览，确认无误后，点击"提交"完成通用凭证Wallet Kit服务接入配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/YVf8e1BHS8CKDEWzGSG8uA/zh-cn_image_0000002806146674.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=AA9406CD6F6A995B2573B7A487998E87DC273599083FB295B04B629342DC81A5)


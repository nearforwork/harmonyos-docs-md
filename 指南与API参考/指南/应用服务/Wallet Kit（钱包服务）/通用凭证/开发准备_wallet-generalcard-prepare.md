# 开发准备

## 创建Wallet Kit服务

请先参考"[应用开发准备](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/application-dev-overview)"完成基本准备工作和指纹配置，再继续以下开发活动。

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)，点击"开发与服务"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/AXcBcegfQu-8L_kTqXkm4Q/zh-cn_image_0000002810525192.png?HW-CC-KV=V1&HW-CC-Date=20261217T121132Z&HW-CC-Expire=31536000000&HW-CC-Sign=B1B2E6105BB3498D14A767378EF219D3071A1CF39AFCAA1F41526EDCAAFD8A8B)
2. 选择对应项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/D5LnUUihR0es0zxBdixZRQ/zh-cn_image_0000002838485125.png?HW-CC-KV=V1&HW-CC-Date=20261217T121132Z&HW-CC-Expire=31536000000&HW-CC-Sign=28594233BFF8EF8C5A06EE3D2DD1AC66C4F42EC8AAE10FA1959BE0A10BB60F5E)
3. 选择"钱包服务"，点击"申请服务"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/wZBEPHkkQDSKK1za5plmgQ/zh-cn_image_0000002838485127.png?HW-CC-KV=V1&HW-CC-Date=20261217T121132Z&HW-CC-Expire=31536000000&HW-CC-Sign=51E3D95D90D10CB4B23341694ED2A6508377182EAF889F34753044DCDAF38492)
4. 点击"点击申请"，并选择新版本。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/I7LO12ZpQZaWpyxDjVCv8w/zh-cn_image_0000002810365200.png?HW-CC-KV=V1&HW-CC-Date=20261217T121132Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F34B10C06E23E8704F1AB54E3700F04824E0A16DA095111DACE43EFC8BA50D5)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/NDbLuahzSfSpm433hoqZBQ/zh-cn_image_0000002838485137.png?HW-CC-KV=V1&HW-CC-Date=20261217T121132Z&HW-CC-Expire=31536000000&HW-CC-Sign=19FEA7E1781C27652EC3775C85141655B532C2FC6AFD5421E9FC4BD62F640BA3)
5. 配置Wallet Kit服务参数：服务类型选择票，服务子类型选择通用凭证，服务项目按需选择，并指定服务号、开发者服务公钥及开发者云侧服务地址前缀后，点击"下一步"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/W7h39tSVQM2KoXUahdE7KA/zh-cn_image_0000002810365210.png?HW-CC-KV=V1&HW-CC-Date=20261217T121132Z&HW-CC-Expire=31536000000&HW-CC-Sign=376F06CC1958B8A260773CFD98376E9222C5911061E77A9E33AB26060BFD620C)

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/mlxSm2U3Ry2R1S4ne-aI7A/zh-cn_image_0000002810365240.png?HW-CC-KV=V1&HW-CC-Date=20261217T121132Z&HW-CC-Expire=31536000000&HW-CC-Sign=4BD08C1A6618B9AE7E531E2B68D0B82FB83E1FD4D6D6067678EFD1B9843926E0)
7. 配置添加预览信息：按要求上传卡面底图。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/Z65mHbiWQseQyR6FTQY_xQ/zh-cn_image_0000002838525139.png?HW-CC-KV=V1&HW-CC-Date=20261217T121132Z&HW-CC-Expire=31536000000&HW-CC-Sign=C90E2320B33665FF44142A0D0BEC0B15DF44ABD5FBC97B6422DA1346F4BFEE32)
8. 配置卡详情页信息：按需配置卡面个性化信息，功能区，运营区以及官方App/元服务跳转。

   基本信息配置：可指定背景色、字体颜色、LOGO等，并输入样例信息查看实际通用凭证的效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/f-ROXkrdQ42B48q-W9rtHw/zh-cn_image_0000002810525236.png?HW-CC-KV=V1&HW-CC-Date=20261217T121132Z&HW-CC-Expire=31536000000&HW-CC-Sign=1E7DECFA1300CECDEFD0BC11527686D93DDA41B6D1997BDDC7CBE885B24DDF86)

   主要信息配置：支持自定义标签及内容，最多支持4个栏位。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0f/v3/jFrtHejPTu6U5biwvHT-Ow/zh-cn_image_0000002838485161.png?HW-CC-KV=V1&HW-CC-Date=20261217T121132Z&HW-CC-Expire=31536000000&HW-CC-Sign=F1E02E888C36A9418EAEF931AF37CA6DC63101B0AB7E41109C8D2E41909AFD77)

   次要信息配置：支持自定义标签及内容，最多支持4个栏位。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/lzRyfTSWTzybTX0_Bd0UzA/zh-cn_image_0000002810365234.png?HW-CC-KV=V1&HW-CC-Date=20261217T121132Z&HW-CC-Expire=31536000000&HW-CC-Sign=B4D5F8D5DF796AF26D9DD5E35127FCB884A3B855A37905F6E9B6AA1CE294D8E3)

   功能区配置：支持卡片信息和删除功能。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/hpmPC3zFSBO0QuUj1bqFXQ/zh-cn_image_0000002810525230.png?HW-CC-KV=V1&HW-CC-Date=20261217T121132Z&HW-CC-Expire=31536000000&HW-CC-Sign=408F6DF012E88FEFC009356C419C4365554BBD0059FB3F46454DBC0CF9708B5C)

   |**参数**|**说明**|
   |:-----|:-----------------------------------------------------------------------------|
   |卡片信息|用于展示卡面提供服务方（按需配置多语言）信息，按需勾选卡号和联系客服（客服电话方便用户联系）。在详情页点击卡面信息会跳转卡面信息展示。右边可以看到预览效果。|
   |删除|用于控制钱包内删卡。|

   运营区配置：可以按需配置服务菜单（最多支持5个），按需配置是否提供使用记录查看链接以及华为服务号入口，右边可以查看配置的预览效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/5oqFTuN2Tw-r3vhd1BtcAA/zh-cn_image_0000002838485163.png?HW-CC-KV=V1&HW-CC-Date=20261217T121132Z&HW-CC-Expire=31536000000&HW-CC-Sign=B6F8CF6F9C89E42F292681B40889CD783C7EC598D33EF535F3A0AC9F216C38E4)

   |**参数**|**说明**|
   |:-----------|:----------------------------------------------|
   |服务菜单|用于控制详情页的运营区。如果需要配置，点添加按钮后需要配置菜单名称（多语言可选）以及跳转地址。|
   |是否提供使用记录查看链接|用于控制详情页的运营区是否展示使用记录。|
   |是否提供华为服务号入口|控制详情页的运营区的服务号是否展示，如果需要配置，则填写开通服务号的ID和名称。|

   官方App/元服务跳转配置：按需配置官方App/元服务跳转，如果选择是，需要按需配置跳转链接，右边可以查看配置的预览效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/BGiSB_FESAyACQPIpcKkmA/zh-cn_image_0000002810365236.png?HW-CC-KV=V1&HW-CC-Date=20261217T121132Z&HW-CC-Expire=31536000000&HW-CC-Sign=DBBC028F225B71453D43A6AF2173E72E1993F9D966145EC988D8276A4219253B)
9. 提交前进行信息核对及预览，确认无误后，点击"提交"完成通用凭证Wallet Kit服务接入配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/zusvLGbLQIWxsuHUF5xbxQ/zh-cn_image_0000002838485141.png?HW-CC-KV=V1&HW-CC-Date=20261217T121132Z&HW-CC-Expire=31536000000&HW-CC-Sign=454F5405CD17347438777FA4F5BEB8FD7995897E3092450E8155DC56AD6590BC)


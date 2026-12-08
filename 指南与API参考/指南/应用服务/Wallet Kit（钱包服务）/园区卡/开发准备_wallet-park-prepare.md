# 开发准备

## 创建Wallet Kit服务

请先参考"[应用开发准备](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/application-dev-overview)"完成基本准备工作和指纹配置，再继续以下开发活动。

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)，点击"开发与服务"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/6cm3iPGnTiiCpXcitgtggQ/zh-cn_image_0000002801308398.png?HW-CC-KV=V1&HW-CC-Date=20261208T060754Z&HW-CC-Expire=31536000000&HW-CC-Sign=F457A268F193E235A5B3C47AE1F3D5F6B82BC6A680669EE586B4560BC04FEC73)
2. 选择对应项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/F_utDxbKR6CDwV5A9wmtSw/zh-cn_image_0000002801148458.png?HW-CC-KV=V1&HW-CC-Date=20261208T060754Z&HW-CC-Expire=31536000000&HW-CC-Sign=D0B270A1FB1408EB38A8CA6D323656C7C9343CCEA8C28FEFAD1D7647D2845D15)
3. 选择"钱包服务"，点击"申请服务"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/QIhzsjaiSXeuDDap-5H18g/zh-cn_image_0000002801148460.png?HW-CC-KV=V1&HW-CC-Date=20261208T060754Z&HW-CC-Expire=31536000000&HW-CC-Sign=A0E5E117ECA8071CB135BA10036139F6AC50FA7B3002F1E646A7871388F97B44)
4. 点击"点击申请"，并选择新版本。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/BOnQWWnbRiOOEhe9pGJrmg/zh-cn_image_0000002829708315.png?HW-CC-KV=V1&HW-CC-Date=20261208T060754Z&HW-CC-Expire=31536000000&HW-CC-Sign=C66C26A4A6018E2C1E0484922AFA591A47BD6C5234EC482B7A5921715213AF51)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d/v3/aAptu0kCQj-0FMCXJbCiGg/zh-cn_image_0000002801148470.png?HW-CC-KV=V1&HW-CC-Date=20261208T060754Z&HW-CC-Expire=31536000000&HW-CC-Sign=632BFEF4D44E8BF4EDEE8DF9DF15380B2917FD2FE732CB76E24FC28F6F81CED6)
5. 配置Wallet Kit服务参数：服务类型选择钥匙，服务子类型选择园区卡，服务项目按需选择，并指定服务号、开发者服务公钥及开发者云侧服务地址前缀后，点击"下一步"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/K4D9-qCYT2267Nx5SrUdaQ/zh-cn_image_0000002829708325.png?HW-CC-KV=V1&HW-CC-Date=20261208T060754Z&HW-CC-Expire=31536000000&HW-CC-Sign=D26F8026B60AE6E45428728AE04671F56C9446E5A833AFD3344D1A0311CBF83E)

   |**参数**|**说明**|
   |:------|:-----------------------------------------------------------------------------------------------|
   |服务名称|Wallet Kit首页列表展示该开发者所有创建的服务时，服务名称用于区分不同的服务。建议命名为公司简称+Wallet Kit+应用场景，长度不超过64个字符。|
   |服务类型|固定选择"钥匙"。|
   |服务子类型|固定选择"园区卡"。|
   |服务项目|选择接入的服务项目。|
   |默认卡名称|在钱包内显示的默认卡名称 ，长度不超过64个字符。|
   |服务号|开发者服务号，用于区分不同的项目和服务。建议格式为【hwpass.公司简称.项目名称.pass.服务项目】，须以hwpass开头 (自动填充，无需输入)，可为数字、字母，长度不超过32个字符。|
   |服务公钥|Wallet Kit服务器认证开发者身份的凭证。依据页面上的"公钥操作步骤指导说明"生成公钥并回填。|
   |服务器地址前缀|开发者服务器地址，用于Wallet Kit服务器在开卡或删卡成功后回调开发者。如果不需要回调结果，可以不填该字段。|

6. 配置NFC&二维码参数：按需选择卡片激活设备限制，默认选择开通NFC能力，开通NFC能力，同时需要配置应用ID和文件参数，按需选择二维码配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/nC8RcR7gQSC4BuEP9QsaZg/zh-cn_image_0000002829748267.png?HW-CC-KV=V1&HW-CC-Date=20261208T060754Z&HW-CC-Expire=31536000000&HW-CC-Sign=95644FE06EC6C64FE7B9AEBB568AD9041234B9AFA03AD1C58F04CC40BDC60D38)

   |**参数**|**说明**|
   |:--------|:---------------------------------------------------------------------------------------------------------------------------------------|
   |卡片激活设备限制|用于控制设备激活限制。 单设备专属：激活后仅限当前设备使用，更换需解绑。 多设备共享：统一账号下支持多台设备同时激活。|
   |是否开通NFC能力|园区卡默认选择开通NFC能力。开通NFC能力，同时需要配置应用ID和文件参数。|
   |应用ID|通过"获取AID"按钮创建新应用ID，内容格式为16进制数（字符为 0-F），最大长度为32（推荐32位）。|
   |外部认证密钥|用于离线读写卡时外部认证校验。内容格式为16进制数（字符为 0-F），最大长度为32（推荐32位）。|
   |文件参数定义|密钥信息，用于对指定文件区域读写权限的控制。内容格式为16进制数（字符为 0-F），最大长度为32（推荐32位）。|
   |是否需展示二维码|用于控制是否展示二维码。如果配置展示二维码需要配置二维码配置。|
   |二维码类型|用于控制二维码类型，如果是动态码需要提供相应API接口以便钱包实时请码，参考[生成展示二维码](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/wallet-park-scene-qr)章节实现。|
   |是否可反馈交易结果|用于控制扫码后是否支持跳转到成功页面，只有动态二维码才支持，静态二维码默认配置否。如果配置是，需要提供相应API接口以便钱包实时请求扫码结果。|
   |刷卡页是否默认展码|用于控制刷卡页是否默认展码。|

7. 添加预览信息配置：按要求上传卡面底图。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/VUyv79alQSiQ2W0qwRPzKw/zh-cn_image_0000002801308412.png?HW-CC-KV=V1&HW-CC-Date=20261208T060754Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D786EF29B7E0DEB49699A0CBDB214F13B9F239FD249A4435935008851166A09)
8. 详情页信息配置：按需配置卡面个性化信息，功能区，运营区以及官方App/元服务跳转。

   个性化信息配置：按需配置是否展示前缀，文字颜色，文字位置以及字段位置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/3mBQEmSBSx-GHkrZ5oDxcQ/zh-cn_image_0000002801148472.png?HW-CC-KV=V1&HW-CC-Date=20261208T060754Z&HW-CC-Expire=31536000000&HW-CC-Sign=BBC493B0249CDC44B3C37246330A09E6357D7E10812745ABABE4B4576D532FCA)

   |**参数**|**说明**|
   |:-----|:----------------------------------------------------------|
   |是否展示前缀|是否需要展示个性化字段的前缀（如："号码：8888"），如需展示，可以自定义前缀名称，勾选字段后可预览效果。|
   |文字颜色|个性化字体颜色，可以用左边的选色版选色也可以自己编辑要求6位十六进制色值，以#开头，建议用默认值#ffffff。|
   |文字位置|用于控制个性化信息在卡面展示的位置，有靠近底部和居中两种位置选择。|
   |字段位置|按需勾选需要的字段，按需配置前缀值（如果勾选展示前缀），文字大小（建议默认值14），填写示例值，右边可以看到预览效果。|

   功能区配置：按需配置充值和卡片信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4/v3/ufhdYu4hR4GYejN6TvyrfQ/zh-cn_image_0000002829708327.png?HW-CC-KV=V1&HW-CC-Date=20261208T060754Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C037E26CA991B7EBBA52C863C4C17571915DCEF47DFC4DB6A2BAF2CBBC895E6)

   |**参数**|**说明**|
   |:-----|:-----------------------------------------------------------------------------|
   |充值|用于控制详情页功能区的充值功能，如果需要充值功能，需要按需配置充值跳转链接，在卡详情功能区点击充值可以跳转配置的充值页面。|
   |卡片信息|用于展示卡面提供服务方（按需配置多语言）信息，按需勾选卡号和联系客服（客服电话方便用户联系）。在详情页点击卡面信息会跳转卡面信息展示。右边可以看到预览效果。|

   运营区配置：可以按需配置服务菜单（最多支持5个），按需配置是否提供使用记录查看链接以及华为服务号入口，右边可以查看配置的预览效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/SGCfI5L8Rj6VW1ORLTD-xw/zh-cn_image_0000002829748269.png?HW-CC-KV=V1&HW-CC-Date=20261208T060754Z&HW-CC-Expire=31536000000&HW-CC-Sign=3976625A28E5BA9718F45297A9C555EF5019C1F4316E6DEDCE7557EC946D8061)

   |**参数**|**说明**|
   |:-----------|:----------------------------------------------|
   |服务菜单|用于控制详情页的运营区。如果需要配置，点添加按钮后需要配置菜单名称（多语言可选）以及跳转地址。|
   |是否提供使用记录查看链接|用于控制详情页的运营区是否展示使用记录。|
   |是否提供华为服务号入口|控制详情页的运营区的服务号是否展示，如果需要配置，则填写开通服务号的ID和名称。|

   官方App/元服务跳转配置：按需配置官方App/元服务跳转，如果选择是，需要按需配置跳转链接，右边可以查看配置的预览效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/gB1493IySh66xle7Buyz2A/zh-cn_image_0000002801308414.png?HW-CC-KV=V1&HW-CC-Date=20261208T060754Z&HW-CC-Expire=31536000000&HW-CC-Sign=13D7A170F40BB9A771BCDADA50FA403AB378A449094D6E9F962D72B25B9D0463)
9. 提交前进行信息核对及预览，确认无误后，点击"提交"完成园区卡Wallet Kit服务接入配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/gZyIgUBqS8alVoVckrckHg/zh-cn_image_0000002801148474.png?HW-CC-KV=V1&HW-CC-Date=20261208T060754Z&HW-CC-Expire=31536000000&HW-CC-Sign=38A2E27ABC376E27A2A7DB9C5B764F99225BDE4FF17C20B569624B7BCD4C5CC9)


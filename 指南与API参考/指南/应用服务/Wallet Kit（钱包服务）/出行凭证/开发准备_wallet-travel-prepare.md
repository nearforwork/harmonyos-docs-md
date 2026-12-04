# 开发准备

## 创建Wallet Kit服务

请先参考"[应用开发准备](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/application-dev-overview)"完成基本准备工作和指纹配置，再继续以下开发活动。

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)，点击"开发与服务"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/6BHO6jxXSJmS4zImznDAqA/zh-cn_image_0000002798152968.png?HW-CC-KV=V1&HW-CC-Date=20261130T072731Z&HW-CC-Expire=31536000000&HW-CC-Sign=4756D4D5EA0A4B6C92DB3447DC3A13C7394DC26E21D0932F6F8CE0246B0D71A1)
2. 选择对应项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/QY8Ia0EGTlGny2aMJPkzvQ/zh-cn_image_0000002797993040.png?HW-CC-KV=V1&HW-CC-Date=20261130T072731Z&HW-CC-Expire=31536000000&HW-CC-Sign=D921A33EC47FF9C5F713B2160410C12C77EE1011E3DFFF9C98BCB94FFDDBF963)
3. 选择"钱包服务"，点击"申请服务"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/QQSet2fIQ8OsRoZhzhFPVA/zh-cn_image_0000002797993042.png?HW-CC-KV=V1&HW-CC-Date=20261130T072731Z&HW-CC-Expire=31536000000&HW-CC-Sign=A57D854DCA3348D88CD9058604D5FE779E353A87B2475C4C874564FADE37673B)
4. 点击"点击申请"，并选择新版本。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/vId-9K_aRGy23ernWaznAw/zh-cn_image_0000002826632909.png?HW-CC-KV=V1&HW-CC-Date=20261130T072731Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C4B07667C76EE6ED719D7621A4C62E9B5C1C70473A11A820E7B02CB0FDE4726)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/AdFyE_OdTZmaACys6J26CQ/zh-cn_image_0000002797993052.png?HW-CC-KV=V1&HW-CC-Date=20261130T072731Z&HW-CC-Expire=31536000000&HW-CC-Sign=86684742A182B4972EC5596E4BC0CC256B2369BD4C121B550BB2F9A9FFAFAD40)
5. 配置Wallet Kit服务参数：服务类型选择票，服务子类型选择出行凭证，服务项目按需选择，并指定服务号、开发者服务公钥及开发者云侧服务地址前缀后，点击"下一步"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/MI3n52gQTa6q3KXSag6NKA/zh-cn_image_0000002826632919.png?HW-CC-KV=V1&HW-CC-Date=20261130T072731Z&HW-CC-Expire=31536000000&HW-CC-Sign=43040B9D98928DEB2BF0C6B37BC8227468456D3C38069671E900D2D4CC5F0CB0)

   |**参数**|**说明**|
   |:------|:-----------------------------------------------------------------------------------------------|
   |服务名称|Wallet Kit首页列表展示该开发者所有创建的服务时，服务名称用于区分不同的服务。建议命名为公司简称+Wallet Kit+应用场景，长度不超过64个字符。|
   |服务类型|固定选择"票"。|
   |服务子类型|固定选择"出行凭证"。|
   |服务项目|选择接入的服务项目。|
   |默认卡名称|在钱包内显示的默认卡名称 ，长度不超过64个字符。|
   |服务号|开发者服务号，用于区分不同的项目和服务。建议格式为【hwpass.公司简称.项目名称.pass.服务项目】，须以hwpass开头 (自动填充，无需输入)，可为数字、字母，长度不超过32个字符。|
   |服务公钥|Wallet Kit服务器认证开发者身份的凭证。依据页面上的"公钥操作步骤指导说明"生成公钥并回填。|
   |服务器地址前缀|开发者服务器地址，用于Wallet Kit服务器在开卡或删卡成功后回调开发者。如果不需要回调结果，可以不填该字段。|

6. 配置NFC&二维码参数：可展码通行，但不涉及NFC，默认在用户华为账号登陆的所有设备可见，不支持动态二维码，推荐配置如下。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/efRXJRdtQiWye1sscKnRCg/zh-cn_image_0000002826632941.png?HW-CC-KV=V1&HW-CC-Date=20261130T072731Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B4240AD9CC4DBB2E54E0332E2D8BFE9E8298765C807A0666EFDB80060D96567)
7. 配置添加预览信息：按要求上传卡面底图。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/HbLE5CyHRDiKlory2ABEGw/zh-cn_image_0000002826513001.png?HW-CC-KV=V1&HW-CC-Date=20261130T072731Z&HW-CC-Expire=31536000000&HW-CC-Sign=5BD9E78A3A04C5341F53F00FD146423F125D43BD6B864BB98E14BEA33F43D25B)
8. 配置卡详情页信息：按需配置卡面个性化信息，功能区，运营区以及官方App/元服务跳转。

   基本信息配置：可指定背景色、字体颜色、LOGO等，并输入样例信息查看实际出行凭证的效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/XnLrccfZQp-lvgWavABrwQ/zh-cn_image_0000002798153004.png?HW-CC-KV=V1&HW-CC-Date=20261130T072731Z&HW-CC-Expire=31536000000&HW-CC-Sign=28A8B9E90D1256CAB7BE9E08007B61D949435DD2B44D9C890CF609B13E451683)

   主要信息配置：支持自定义标签及内容，最多支持4个栏位。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/uuL2iewERc2506PT9VvS1g/zh-cn_image_0000002797993076.png?HW-CC-KV=V1&HW-CC-Date=20261130T072731Z&HW-CC-Expire=31536000000&HW-CC-Sign=B65358C5189692BF3D3B67193CABF1D04AE92AE05401C300BA2AAF655BA7DB54)

   次要信息配置：支持自定义标签及内容，最多支持4个栏位。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/NAlDILYSQuenACrzFElMiw/zh-cn_image_0000002826632943.png?HW-CC-KV=V1&HW-CC-Date=20261130T072731Z&HW-CC-Expire=31536000000&HW-CC-Sign=162087C0D385CBEC928058CE52765611E7140140E3F2653A6AE159B867A91871)

   补充信息区配置：该区域不展示标签，仅展示内容。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/lWotXKctQpK3rBk9RSVWEQ/zh-cn_image_0000002826513003.png?HW-CC-KV=V1&HW-CC-Date=20261130T072731Z&HW-CC-Expire=31536000000&HW-CC-Sign=CBA0BB31C7908F9975E4F5525D2CA3272F3366504671FE878361319F0494602F)

   功能区配置：支持卡片信息和删除功能。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/zazg2IWyR5uG8inInD15UA/zh-cn_image_0000002798153006.png?HW-CC-KV=V1&HW-CC-Date=20261130T072731Z&HW-CC-Expire=31536000000&HW-CC-Sign=BF19FA1E7C1D4C881B3B30C9BE23D26FAC90522B959C9626E40AFF99FDF95253)

   |**参数**|**说明**|
   |:-----|:-----------------------------------------------------------------------------|
   |卡片信息|用于展示卡面提供服务方（按需配置多语言）信息，按需勾选卡号和联系客服（客服电话方便用户联系）。在详情页点击卡面信息会跳转卡面信息展示。右边可以看到预览效果。|
   |删除|用于控制钱包内删卡。|

   运营区配置：可以按需配置服务菜单（最多支持5个），按需配置是否提供使用记录查看链接以及华为服务号入口，右边可以查看配置的预览效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/gxTR72rvSXaKW0TJYG-tPA/zh-cn_image_0000002797993078.png?HW-CC-KV=V1&HW-CC-Date=20261130T072731Z&HW-CC-Expire=31536000000&HW-CC-Sign=3577C92BEB210A29EE89525DC4320ADE2EC72EC88252D6978FEED100B5BE0A04)

   |**参数**|**说明**|
   |:-----------|:----------------------------------------------|
   |服务菜单|用于控制详情页的运营区。如果需要配置，点添加按钮后需要配置菜单名称（多语言可选）以及跳转地址。|
   |是否提供使用记录查看链接|用于控制详情页的运营区是否展示使用记录。|
   |是否提供华为服务号入口|控制详情页的运营区的服务号是否展示，如果需要配置，则填写开通服务号的ID和名称。|

   官方App/元服务跳转配置：按需配置官方App/元服务跳转，如果选择是，需要按需配置跳转链接，右边可以查看配置的预览效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/kXUgVirlRBq1DV-1toIA3w/zh-cn_image_0000002826632945.png?HW-CC-KV=V1&HW-CC-Date=20261130T072731Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A967DF07FB930807BEBCF004392D80A45789FFE1321DE966D14191218D4BA10)
9. 提交前进行信息核对及预览，确认无误后，点击"提交"完成出行凭证Wallet Kit服务接入配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/uEIFI2jpQgyxynS5aWG8eQ/zh-cn_image_0000002797993056.png?HW-CC-KV=V1&HW-CC-Date=20261130T072731Z&HW-CC-Expire=31536000000&HW-CC-Sign=2A2339FBBF8826558DD02DAADD23DF364BEB19413D08D42EFDD44B0DD8B0B8B3)


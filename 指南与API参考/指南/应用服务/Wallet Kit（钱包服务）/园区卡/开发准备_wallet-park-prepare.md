# 开发准备

## 创建Wallet Kit服务

请先参考"[应用开发准备](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/application-dev-overview)"完成基本准备工作和指纹配置，再继续以下开发活动。

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)，点击"开发与服务"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/kp4w3LyERJKiJqbuAC2SdA/zh-cn_image_0000002843859067.png?HW-CC-KV=V1&HW-CC-Date=20261225T101707Z&HW-CC-Expire=31536000000&HW-CC-Sign=30EC060080491EE521BC87EC9482A32D60335C715EA54276E057FA4676706811)
2. 选择对应项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/q9mvYORlSuGnfV3QEBAanw/zh-cn_image_0000002843779087.png?HW-CC-KV=V1&HW-CC-Date=20261225T101707Z&HW-CC-Expire=31536000000&HW-CC-Sign=7799283E6A269F136C9BBA5407D3DA9DF024BBF305BC9CF8DD501B6B12CE3520)
3. 选择"钱包服务"，点击"申请服务"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/04/v3/z4z63R4rTWGoXmfKhbtt5g/zh-cn_image_0000002843779089.png?HW-CC-KV=V1&HW-CC-Date=20261225T101707Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D0477E35255252B50B0B6574D9143BE30182CA2D739C1844D68AA730E2F29E6)
4. 点击"点击申请"，并选择新版本。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/LahZJ3JfSuilV24j47gcyw/zh-cn_image_0000002815739298.png?HW-CC-KV=V1&HW-CC-Date=20261225T101707Z&HW-CC-Expire=31536000000&HW-CC-Sign=9408FE73B365BC3CF39995450A2FD5F172BD3677BB60DC5CAC11D87FC04F7068)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/kywB-lr-TKC0UyxOStvnmQ/zh-cn_image_0000002843779099.png?HW-CC-KV=V1&HW-CC-Date=20261225T101707Z&HW-CC-Expire=31536000000&HW-CC-Sign=E960C622443A481804699BA92E3F5AAF7C1D8DF09B33471C8518F4CAF3BAAF6E)
5. 配置Wallet Kit服务参数：服务类型选择钥匙，服务子类型选择园区卡，服务项目按需选择，并指定服务号、开发者服务公钥及开发者云侧服务地址前缀后，点击"下一步"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/vrh2VukVS3OffOC3ibOlJQ/zh-cn_image_0000002815739308.png?HW-CC-KV=V1&HW-CC-Date=20261225T101707Z&HW-CC-Expire=31536000000&HW-CC-Sign=860C19EA19B2FC93A479FA963333B5923CA8AD9C61742B3B2784C0BA9F8FA616)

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/Xsj7eTrbSxqsWIBbFJlq-g/zh-cn_image_0000002815579338.png?HW-CC-KV=V1&HW-CC-Date=20261225T101707Z&HW-CC-Expire=31536000000&HW-CC-Sign=0FA68B452470924F1027E64DF6297852C5AABC3638FC3C053BD1F341B2143893)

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/L0oYBfVxRmm-9Uuf_htEzA/zh-cn_image_0000002843859081.png?HW-CC-KV=V1&HW-CC-Date=20261225T101707Z&HW-CC-Expire=31536000000&HW-CC-Sign=DBF732ED4512804B38720D77234C4EC266CF0C9E6228DF9BAEFA1DFC792950D7)
8. 详情页信息配置：按需配置卡面个性化信息，功能区，运营区以及官方App/元服务跳转。

   个性化信息配置：按需配置是否展示前缀，文字颜色，文字位置以及字段位置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/OEltIyUWSRar64tXhPIYcQ/zh-cn_image_0000002843779101.png?HW-CC-KV=V1&HW-CC-Date=20261225T101707Z&HW-CC-Expire=31536000000&HW-CC-Sign=C0C881C2E049438814B09E6F289AC40FF528AC67912B5AF6A8A4A55CC7DEEAF9)

   |**参数**|**说明**|
   |:-----|:----------------------------------------------------------|
   |是否展示前缀|是否需要展示个性化字段的前缀（如："号码：8888"），如需展示，可以自定义前缀名称，勾选字段后可预览效果。|
   |文字颜色|个性化字体颜色，可以用左边的选色版选色也可以自己编辑要求6位十六进制色值，以#开头，建议用默认值#ffffff。|
   |文字位置|用于控制个性化信息在卡面展示的位置，有靠近底部和居中两种位置选择。|
   |字段位置|按需勾选需要的字段，按需配置前缀值（如果勾选展示前缀），文字大小（建议默认值14），填写示例值，右边可以看到预览效果。|

   功能区配置：按需配置充值和卡片信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/V17398cZQDyqfoElyAcM5Q/zh-cn_image_0000002815739310.png?HW-CC-KV=V1&HW-CC-Date=20261225T101707Z&HW-CC-Expire=31536000000&HW-CC-Sign=D82F5441219F247AC5D1ED213B34A7850DCAFCBBE587F976AFD22777E1A5EFFB)

   |**参数**|**说明**|
   |:-----|:-----------------------------------------------------------------------------|
   |充值|用于控制详情页功能区的充值功能，如果需要充值功能，需要按需配置充值跳转链接，在卡详情功能区点击充值可以跳转配置的充值页面。|
   |卡片信息|用于展示卡面提供服务方（按需配置多语言）信息，按需勾选卡号和联系客服（客服电话方便用户联系）。在详情页点击卡面信息会跳转卡面信息展示。右边可以看到预览效果。|

   运营区配置：可以按需配置服务菜单（最多支持5个），按需配置是否提供使用记录查看链接以及华为服务号入口，右边可以查看配置的预览效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/xrb9V4cVTEaLCVN66jxYYg/zh-cn_image_0000002815579340.png?HW-CC-KV=V1&HW-CC-Date=20261225T101707Z&HW-CC-Expire=31536000000&HW-CC-Sign=62B4E9155C82DE84A824ECF8BAAAAC8B7AFEE65F9DBB9EE352A1C7506D36DD6F)

   |**参数**|**说明**|
   |:-----------|:----------------------------------------------|
   |服务菜单|用于控制详情页的运营区。如果需要配置，点添加按钮后需要配置菜单名称（多语言可选）以及跳转地址。|
   |是否提供使用记录查看链接|用于控制详情页的运营区是否展示使用记录。|
   |是否提供华为服务号入口|控制详情页的运营区的服务号是否展示，如果需要配置，则填写开通服务号的ID和名称。|

   官方App/元服务跳转配置：按需配置官方App/元服务跳转，如果选择是，需要按需配置跳转链接，右边可以查看配置的预览效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/LEkIaFyrSWqu3nlRwOPIzA/zh-cn_image_0000002843859083.png?HW-CC-KV=V1&HW-CC-Date=20261225T101707Z&HW-CC-Expire=31536000000&HW-CC-Sign=D36592E939B1CC41E6FBF38B5D15CF38F0F2554C562CC5389C859D318D5F24BC)
9. 提交前进行信息核对及预览，确认无误后，点击"提交"完成园区卡Wallet Kit服务接入配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/IbgNXu7wTNS_6PW5YTxWzw/zh-cn_image_0000002843779103.png?HW-CC-KV=V1&HW-CC-Date=20261225T101707Z&HW-CC-Expire=31536000000&HW-CC-Sign=4FE10CC99F0058E844248AF5CDB696B3D870EA1CD088854637A878038C275664)


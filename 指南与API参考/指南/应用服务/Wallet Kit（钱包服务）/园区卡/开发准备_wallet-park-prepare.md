# 开发准备

## 创建Wallet Kit服务

请先参考"[应用开发准备](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/application-dev-overview)"完成基本准备工作和指纹配置，再继续以下开发活动。

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)，点击"开发与服务"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/hmuvNqBXTwSpC4cyJbFjqw/zh-cn_image_0000002834466411.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C9F0F06D721D6CC376E4D07A81800D99891ECF3940B156DF1CD5F540E597E01)
2. 选择对应项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/_yhHrkj2RRaEYnigQs11wA/zh-cn_image_0000002806146658.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=EDDA47B2C12A69E09BD0F230A40246EA2CBAFED646320064401C6F6B84BF8064)
3. 选择"钱包服务"，点击"申请服务"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/FAZCUJsOTtenPKNNAPi8Ew/zh-cn_image_0000002806146660.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=2BB7152B6A3A80CDC3A0040FCBBCC8293A5D05C7C80614DA90E52AD99EF370E6)
4. 点击"点击申请"，并选择新版本。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/WNYqPX0wQs6oKHQ5sj2_fQ/zh-cn_image_0000002834386421.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=5F55D8046ED579B3D9E45CF3C7A19D9BB74013B93C48E8903136D9021C670724)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/Sv9fXrcwT2mkhw7CvemHAw/zh-cn_image_0000002806146670.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=9ECC2494A054097C1D1214C93A50B8FE6A675790E163E51302E09737CC7D5353)
5. 配置Wallet Kit服务参数：服务类型选择钥匙，服务子类型选择园区卡，服务项目按需选择，并指定服务号、开发者服务公钥及开发者云侧服务地址前缀后，点击"下一步"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/xed0my4TSJigB3IFpya7Dw/zh-cn_image_0000002834386431.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=4A06F81AA19309B491BCE3A89FD2581288CC11A77B005F96A1F6593FEFB6444E)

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/QXpKKMa0Q4qMpLcM6Qr-Hw/zh-cn_image_0000002805986742.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=FAB9F7154F0ABFE8E60465C188C61BED9B8796D252325F5984C72DE945604089)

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/hWWIvhvYS0ClQ3ROlyv42A/zh-cn_image_0000002834466425.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=7DC07DB27FE1872EC1C307D711482145442E1C73D61BA4D760F4C3F74300A94F)
8. 详情页信息配置：按需配置卡面个性化信息，功能区，运营区以及官方App/元服务跳转。

   个性化信息配置：按需配置是否展示前缀，文字颜色，文字位置以及字段位置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8/v3/rgTHtKJGT1W8HNJjePJp1g/zh-cn_image_0000002806146672.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=53C4DB2D9AFDB0FEA173734A9B49AF4C2773FA4279C49757C6E32807701396D0)

   |**参数**|**说明**|
   |:-----|:----------------------------------------------------------|
   |是否展示前缀|是否需要展示个性化字段的前缀（如："号码：8888"），如需展示，可以自定义前缀名称，勾选字段后可预览效果。|
   |文字颜色|个性化字体颜色，可以用左边的选色版选色也可以自己编辑要求6位十六进制色值，以#开头，建议用默认值#ffffff。|
   |文字位置|用于控制个性化信息在卡面展示的位置，有靠近底部和居中两种位置选择。|
   |字段位置|按需勾选需要的字段，按需配置前缀值（如果勾选展示前缀），文字大小（建议默认值14），填写示例值，右边可以看到预览效果。|

   功能区配置：按需配置充值和卡片信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/8nWZX3mhSdG-cIGuYYO43A/zh-cn_image_0000002834386433.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=D05DD378B763326CF7F18691205C41123F4B7A187117C9E0C7AD8A97E25BDE38)

   |**参数**|**说明**|
   |:-----|:-----------------------------------------------------------------------------|
   |充值|用于控制详情页功能区的充值功能，如果需要充值功能，需要按需配置充值跳转链接，在卡详情功能区点击充值可以跳转配置的充值页面。|
   |卡片信息|用于展示卡面提供服务方（按需配置多语言）信息，按需勾选卡号和联系客服（客服电话方便用户联系）。在详情页点击卡面信息会跳转卡面信息展示。右边可以看到预览效果。|

   运营区配置：可以按需配置服务菜单（最多支持5个），按需配置是否提供使用记录查看链接以及华为服务号入口，右边可以查看配置的预览效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/jivtFTd8QUeH0S80YB1KjA/zh-cn_image_0000002805986744.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=4FA4F46C642EA62CE21D40A5DD6BC3C1AB98919FF6B664C5BEA9DE29CA29A18B)

   |**参数**|**说明**|
   |:-----------|:----------------------------------------------|
   |服务菜单|用于控制详情页的运营区。如果需要配置，点添加按钮后需要配置菜单名称（多语言可选）以及跳转地址。|
   |是否提供使用记录查看链接|用于控制详情页的运营区是否展示使用记录。|
   |是否提供华为服务号入口|控制详情页的运营区的服务号是否展示，如果需要配置，则填写开通服务号的ID和名称。|

   官方App/元服务跳转配置：按需配置官方App/元服务跳转，如果选择是，需要按需配置跳转链接，右边可以查看配置的预览效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0f/v3/4v6K8EZWRDqEfOpqiEdfQQ/zh-cn_image_0000002834466427.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=1EBF141DB3375ABA26FA54DAC0D049528D3944BAE5C5825CC67BA8A4E6A42A35)
9. 提交前进行信息核对及预览，确认无误后，点击"提交"完成园区卡Wallet Kit服务接入配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/5AgIKDF8T6WithgcYGNz1g/zh-cn_image_0000002806146674.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=D1A594D634F09B616BA9E58B24332E40871A52567BA28FD117D8485FE41E08E1)


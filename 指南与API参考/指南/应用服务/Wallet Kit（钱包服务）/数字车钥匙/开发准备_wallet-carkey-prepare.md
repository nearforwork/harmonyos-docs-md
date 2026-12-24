# 开发准备

## 准备图片素材

|项目|尺寸规范|示例|
|:----------|:----------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|卡面logo|128×128px，背景要求透明，底图要求128px直径白色圆形，logo居于中心位置。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/miBQfPpLTFeejFPlPhntWQ/zh-cn_image_0000002840746187.png?HW-CC-KV=V1&HW-CC-Date=20261221T083055Z&HW-CC-Expire=31536000000&HW-CC-Sign=FAB695F7E5FB5ECC52DFCF268A7F23F5E549CCE754EBF55D2CF3D9263FAA33FF)|
|卡面背景|1312×820px，方形直角，请勿切圆角，图片的边框不要有白边。|见卡面logo的示例|
|卡面（logo+背景）|将卡面logo和卡面背景按照示例进行组合。1312×820px，方形直角，请勿切圆角，图片的边框不要有白边；logo居于背景左上角，与背景左边和上边间距均为96px。|见卡面logo的示例|
|添加入口|尺寸要求256×256px，背景要求白色，方形直角，请勿切圆角，logo居于中心位置。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/-LWAvB6mTG2smH-Z6RHOsQ/zh-cn_image_0000002840626197.png?HW-CC-KV=V1&HW-CC-Date=20261221T083055Z&HW-CC-Expire=31536000000&HW-CC-Sign=6FB0E2444E612177FFB0887C479BFBA6A51FA981EC1560545045869930F19379)|
|车主App logo|特殊情况下（比如春节等节日、重大宣传目的等）车主App logo会附加宣传元素，请提供不附带宣传元素的原始的logo图片。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/4CYsjSnuTuahtvKztt6C6g/zh-cn_image_0000002812586342.png?HW-CC-KV=V1&HW-CC-Date=20261221T083055Z&HW-CC-Expire=31536000000&HW-CC-Sign=C463914A2FDB40DC4F74E05519F8EF003D8B71766D8136BBA7867E770C9F9F62)|

## 准备配置和联调信息

下载并填写[准备配置和联调信息checklist](https://gitcode.com/HarmonyOS_Samples/wallet-kit-for-harmony-os_demo)。

## 创建Wallet Kit服务

在创建Wallet Kit服务前，需要先创建企业项目与应用，参考[应用开发准备](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/application-dev-overview)完成基本准备工作和指纹配置。

如果已经在HarmonyOS 5.0之前版本接入过ICCE车钥匙，可以跳过当前部分，直接复用已有的Wallet Kit服务。

1. 登录[AGC](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html#/)，点击"开发与服务"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/QtbbRPOMQjOhJhcBZjW-dQ/zh-cn_image_0000002812746346.png?HW-CC-KV=V1&HW-CC-Date=20261221T083055Z&HW-CC-Expire=31536000000&HW-CC-Sign=7953967EB13D69E483ACEACCA395CF9EB02B99EF9695D0D4F019FF26F03694B5)
2. 选择车主App所在的项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/AOIX-N_8RUuMi7XjL6hssw/zh-cn_image_0000002840746189.png?HW-CC-KV=V1&HW-CC-Date=20261221T083055Z&HW-CC-Expire=31536000000&HW-CC-Sign=4B8A2AF478CFC31FA82592221D39CC3445AF94CD01762AA107B14C5EE9708523)
3. 选择车主App对应的HarmonyOS应用，将会展示如下应用信息，其中Client ID和Client Secret会用于DK服务器向华为钱包服务器发起https请求时[获取AccessToken](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/wallet-rest-api-public#获取accesstoken)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/m-ACPIHYRKyz4FVLAbhQKA/zh-cn_image_0000002840626199.png?HW-CC-KV=V1&HW-CC-Date=20261221T083055Z&HW-CC-Expire=31536000000&HW-CC-Sign=AFD43E2E7CF314DECCDACD049474D0F0C4A31ED7E450D0328D542BC4EB931B73)
4. 选择"开放能力管理"，找到"华为钱包"，勾选并保存。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/Qt4aQewgQxK6zwBSxQi9nw/zh-cn_image_0000002812586344.png?HW-CC-KV=V1&HW-CC-Date=20261221T083055Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E152492591A10239F144B85BE25BA7585EFAC4D4A91DB28CDADAB9BCAB8AEE1)
5. 在车主App应用界面左侧的功能菜单中选择"钱包服务"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/oHT1j_8_S3GpqbWL-BRZLg/zh-cn_image_0000002812746348.png?HW-CC-KV=V1&HW-CC-Date=20261221T083055Z&HW-CC-Expire=31536000000&HW-CC-Sign=B3E88AE0401E76BF08F582CC7DAD16A8D2970FA0B8AC7262745B95585B543158)
6. 点击"申请服务"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/F0Qpxtt0R06Hn1cqiBrWoQ/zh-cn_image_0000002840746191.png?HW-CC-KV=V1&HW-CC-Date=20261221T083055Z&HW-CC-Expire=31536000000&HW-CC-Sign=C0C6CE442212F164FA3520DD8549FE79018EE529D4F7D626C64DE1E314D178DD)
7. 选择"产品接入华为钱包服务"，然后点击"点击申请"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/zRzcAsPHTyGan2Y5HQVyKw/zh-cn_image_0000002840626201.png?HW-CC-KV=V1&HW-CC-Date=20261221T083055Z&HW-CC-Expire=31536000000&HW-CC-Sign=7FDA45B34E3B8B2149E0DD8B8E45F65DFBDD4DFEF6BCC70E55E266B50F6CF8AA)
8. 选择接入版本，点击"老版本"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0f/v3/vBKfQpSJSp6XI7bUfrPWxw/zh-cn_image_0000002812586346.png?HW-CC-KV=V1&HW-CC-Date=20261221T083055Z&HW-CC-Expire=31536000000&HW-CC-Sign=3BDFB60F97FB915D9059768B37E6965F0D87F63E37D9F6B1DA43CD0FA880CCE4)
9. 配置Wallet Kit服务参数。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/3YDj-gHfSFahU8NzHk23fw/zh-cn_image_0000002812746350.png?HW-CC-KV=V1&HW-CC-Date=20261221T083055Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE49E5F74FBF90F1185979F75A0D30B6E3639689C39EC47490CE7AAFA0F4F43D)

   |**参数**|**说明**|
   |:-----|:-------------------------------------------------------------------------|
   |服务类型|固定选择"钥匙"。|
   |服务项目|固定选择"ICCE车钥匙"。|
   |服务名称|建议使用品牌+车钥匙+环境名称，例如： XX车钥匙-生产环境 XX车钥匙-测试环境 该字段仅用于方便开发者区分自己配置的多个服务。|
   |服务号|该字段为ICCE车钥匙卡片的发卡机构标识，用于唯一标识发卡机构，钱包可根据此值进行发卡机构的管控。|
   |接入方式|固定选择"云端接入"。|
   |回调地址|参见[准备配置和联调信息](#准备配置和联调信息)中的"spNfcOperCallBackUrl"。|
   |用户公钥|按照"公钥操作步骤指导说明"提供的第一种方式："网页、短信、Email、App应用内方式生成安全密钥"，使用该方式生成的公钥，并妥善保存公钥和私钥。|

10. 配置NFC参数后，点击"下一步"，最终完成创建。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/i8nM0QouQLiUDQ5Pa3jQwQ/zh-cn_image_0000002840746193.png?HW-CC-KV=V1&HW-CC-Date=20261221T083055Z&HW-CC-Expire=31536000000&HW-CC-Sign=FE611717472755F8D739B9A4E8E7C50272B0FAEEF57A4CF9A2E61B2B0A91A038)

|**参数**|**说明**|
|:----------|:-------|
|是否支持跨设备移动同步|固定选择"是"。|
|是否开通NFC能力|固定选择"是"。|


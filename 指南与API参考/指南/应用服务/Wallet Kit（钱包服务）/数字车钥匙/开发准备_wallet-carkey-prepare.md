# 开发准备

## 准备图片素材

|项目|尺寸规范|示例|
|:----------|:----------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|卡面logo|128×128px，背景要求透明，底图要求128px直径白色圆形，logo居于中心位置。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/unb4ROdAQ9uWOCcyi9A3JQ/zh-cn_image_0000002843779085.png?HW-CC-KV=V1&HW-CC-Date=20261225T101706Z&HW-CC-Expire=31536000000&HW-CC-Sign=8290E3499D780EE561334EE266DC3E51B44CEDC5861303488194D7AF0D0C9A58)|
|卡面背景|1312×820px，方形直角，请勿切圆角，图片的边框不要有白边。|见卡面logo的示例|
|卡面（logo+背景）|将卡面logo和卡面背景按照示例进行组合。1312×820px，方形直角，请勿切圆角，图片的边框不要有白边；logo居于背景左上角，与背景左边和上边间距均为96px。|见卡面logo的示例|
|添加入口|尺寸要求256×256px，背景要求白色，方形直角，请勿切圆角，logo居于中心位置。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/p-_pNAhuSkaOT9RYN1bIWg/zh-cn_image_0000002815739294.png?HW-CC-KV=V1&HW-CC-Date=20261225T101706Z&HW-CC-Expire=31536000000&HW-CC-Sign=A054F991FF205D433FF1ABCAC60F794995081137DABEF7DCE251FB2663D20B87)|
|车主App logo|特殊情况下（比如春节等节日、重大宣传目的等）车主App logo会附加宣传元素，请提供不附带宣传元素的原始的logo图片。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/WoB6DLJITfa6H_q5hRJAhg/zh-cn_image_0000002815579324.png?HW-CC-KV=V1&HW-CC-Date=20261225T101706Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F0612027A7E94842D2030514CA0B86D9718CE3FD7D0E127F4DA765C9C28DAB0)|

## 准备配置和联调信息

下载并填写[准备配置和联调信息checklist](https://gitcode.com/HarmonyOS_Samples/wallet-kit-for-harmony-os_demo)。

## 创建Wallet Kit服务

在创建Wallet Kit服务前，需要先创建企业项目与应用，参考[应用开发准备](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/application-dev-overview)完成基本准备工作和指纹配置。

如果已经在HarmonyOS 5.0之前版本接入过ICCE车钥匙，可以跳过当前部分，直接复用已有的Wallet Kit服务。

1. 登录[AGC](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html#/)，点击"开发与服务"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/IcTY6JCGRiu0MVtcSqIZ3w/zh-cn_image_0000002843859067.png?HW-CC-KV=V1&HW-CC-Date=20261225T101706Z&HW-CC-Expire=31536000000&HW-CC-Sign=856F623B15EE724EF6CCF2E7D2D4128B93593F06E5560F7EE467D545DAD7B30D)
2. 选择车主App所在的项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/vHKnNctJQB2EkoDz7MOwwg/zh-cn_image_0000002843779087.png?HW-CC-KV=V1&HW-CC-Date=20261225T101706Z&HW-CC-Expire=31536000000&HW-CC-Sign=7FD6BE90D2BEBDD7984326446E571C84CBCB64555059E6D1C4F98F646CE5E953)
3. 选择车主App对应的HarmonyOS应用，将会展示如下应用信息，其中Client ID和Client Secret会用于DK服务器向华为钱包服务器发起https请求时[获取AccessToken](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/wallet-rest-api-public#获取accesstoken)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/LdxJTaeKTp-JGybrhpb-ew/zh-cn_image_0000002815739296.png?HW-CC-KV=V1&HW-CC-Date=20261225T101706Z&HW-CC-Expire=31536000000&HW-CC-Sign=06088161C0D84FE8EFB9532CFD270EA5450948FCF39DFEA923D8B87B21EDA781)
4. 选择"开放能力管理"，找到"华为钱包"，勾选并保存。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/69RClsQ6RiS4Rph1V6brIg/zh-cn_image_0000002815579326.png?HW-CC-KV=V1&HW-CC-Date=20261225T101706Z&HW-CC-Expire=31536000000&HW-CC-Sign=9CA427352311974F5AAC878661B609B2246D4DCAEF1AF479A99286380CAED611)
5. 在车主App应用界面左侧的功能菜单中选择"钱包服务"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/tRK8TS3-T36HcR-BvavirA/zh-cn_image_0000002843859069.png?HW-CC-KV=V1&HW-CC-Date=20261225T101706Z&HW-CC-Expire=31536000000&HW-CC-Sign=1FCCC381494FE3C75F170CD98D87215EACD1AF0A7F2EE297202D1597501F2E28)
6. 点击"申请服务"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/01/v3/FAdDiB5cR06yo7FVnyn19Q/zh-cn_image_0000002843779089.png?HW-CC-KV=V1&HW-CC-Date=20261225T101706Z&HW-CC-Expire=31536000000&HW-CC-Sign=7232DD8FA70E9CD29DD126B50F7C8C5E0DEB7B4A85748D5BD9031A1098DAAC64)
7. 选择"产品接入华为钱包服务"，然后点击"点击申请"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/f3iV_1hJQU6Npdtc_2LaAA/zh-cn_image_0000002815739298.png?HW-CC-KV=V1&HW-CC-Date=20261225T101706Z&HW-CC-Expire=31536000000&HW-CC-Sign=9111200C79F329EA197B26150A280AC3F9C88EB7AC3D5F33FF87F04353111F95)
8. 选择接入版本，点击"老版本"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/WkTB2RWWTuyJQZz27rgnOw/zh-cn_image_0000002815579328.png?HW-CC-KV=V1&HW-CC-Date=20261225T101706Z&HW-CC-Expire=31536000000&HW-CC-Sign=21B7AD3BD4429CC7CD81C940ADB86B0518BA7B8C6A45B6C443EF07641E119686)
9. 配置Wallet Kit服务参数。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/F7PiHBF5SLajZ4UR7ymFtQ/zh-cn_image_0000002843859071.png?HW-CC-KV=V1&HW-CC-Date=20261225T101706Z&HW-CC-Expire=31536000000&HW-CC-Sign=F2301409A363A9748932F60A5260F523DEA3CE2A6EE2D9ED1D5D7FCE28CD8176)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/LNLNepCoSRS00rOKSIVMMg/zh-cn_image_0000002843779091.png?HW-CC-KV=V1&HW-CC-Date=20261225T101706Z&HW-CC-Expire=31536000000&HW-CC-Sign=9354A1A4FD00ABA00CD1F6D3499706F8D37C5B00D2B30D4964004E9BFA343DC7)

|**参数**|**说明**|
|:----------|:-------|
|是否支持跨设备移动同步|固定选择"是"。|
|是否开通NFC能力|固定选择"是"。|


# 开发准备

## 准备图片素材

|项目|尺寸规范|示例|
|:----------|:----------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|卡面logo|128×128px，背景要求透明，底图要求128px直径白色圆形，logo居于中心位置。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/qg9Cia6nTFyHS1P44OggUg/zh-cn_image_0000002801148456.png?HW-CC-KV=V1&HW-CC-Date=20261208T060754Z&HW-CC-Expire=31536000000&HW-CC-Sign=36C2A62E0878D0E2579C1A5E5BA6E31AC52ED5B0C612396C10E753555703670F)|
|卡面背景|1312×820px，方形直角，请勿切圆角，图片的边框不要有白边。|见卡面logo的示例|
|卡面（logo+背景）|将卡面logo和卡面背景按照示例进行组合。1312×820px，方形直角，请勿切圆角，图片的边框不要有白边；logo居于背景左上角，与背景左边和上边间距均为96px。|见卡面logo的示例|
|添加入口|尺寸要求256×256px，背景要求白色，方形直角，请勿切圆角，logo居于中心位置。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/cvRvSWViTVqSsRz2Wovczg/zh-cn_image_0000002829708311.png?HW-CC-KV=V1&HW-CC-Date=20261208T060754Z&HW-CC-Expire=31536000000&HW-CC-Sign=0DE1CB47466182BAFD79FED1B3C2A641850BC0047AEF40A95A2832477E2EF0ED)|
|车主App logo|特殊情况下（比如春节等节日、重大宣传目的等）车主App logo会附加宣传元素，请提供不附带宣传元素的原始的logo图片。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/UkLbTFxrQXq_kwR4CZd7qg/zh-cn_image_0000002829748253.png?HW-CC-KV=V1&HW-CC-Date=20261208T060754Z&HW-CC-Expire=31536000000&HW-CC-Sign=34F55FE192D2462DD0A8621FFA486CBECAFE20632D7CA1F268ACEC70C922D7B9)|

## 准备配置和联调信息

下载并填写[准备配置和联调信息checklist](https://gitcode.com/HarmonyOS_Samples/wallet-kit-for-harmony-os_demo)。

## 创建Wallet Kit服务

在创建Wallet Kit服务前，需要先创建企业项目与应用，参考[应用开发准备](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/application-dev-overview)完成基本准备工作和指纹配置。

如果已经在HarmonyOS 5.0之前版本接入过ICCE车钥匙，可以跳过当前部分，直接复用已有的Wallet Kit服务。

1. 登录[AGC](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html#/)，点击"开发与服务"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/81RQUxsiRySBp5tGb9jNHQ/zh-cn_image_0000002801308398.png?HW-CC-KV=V1&HW-CC-Date=20261208T060754Z&HW-CC-Expire=31536000000&HW-CC-Sign=3DD5CDF562C47DDF3FAC1A946A1F30E97F766B525BE47D04636B5B4505CCA0D4)
2. 选择车主App所在的项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/-wZxMkB3Q_Sj2qLM_grysw/zh-cn_image_0000002801148458.png?HW-CC-KV=V1&HW-CC-Date=20261208T060754Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED2CB561C057A0C522097628942E80253E9AD8CABE9A070FFD49C9F46EC4B5A0)
3. 选择车主App对应的HarmonyOS应用，将会展示如下应用信息，其中Client ID和Client Secret会用于DK服务器向华为钱包服务器发起https请求时[获取AccessToken](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/wallet-rest-api-public#获取accesstoken)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/I_qwg9XSQa2pRfkdtZQurg/zh-cn_image_0000002829708313.png?HW-CC-KV=V1&HW-CC-Date=20261208T060754Z&HW-CC-Expire=31536000000&HW-CC-Sign=7EF17128FFCA3DD64178C0BD60FD641AAD77914F828875B54FBF2E3BAB8F9BA2)
4. 选择"开放能力管理"，找到"华为钱包"，勾选并保存。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/HRDWmGbuSW2Pg2598mTymQ/zh-cn_image_0000002829748255.png?HW-CC-KV=V1&HW-CC-Date=20261208T060754Z&HW-CC-Expire=31536000000&HW-CC-Sign=AF1B0261EAC3E27A1F1DCC01AE8F2038307057459319BEE66FB1E2C20D019891)
5. 在车主App应用界面左侧的功能菜单中选择"钱包服务"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/kP9ZEmVTQTWHmIRjVH_dYw/zh-cn_image_0000002801308400.png?HW-CC-KV=V1&HW-CC-Date=20261208T060754Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE671615A1246A12736546F0AD9EC429D6FD2F18986CBDE90C5EDC5C625C3321)
6. 点击"申请服务"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/7k_xYTR0R-ucKC8j0-snLw/zh-cn_image_0000002801148460.png?HW-CC-KV=V1&HW-CC-Date=20261208T060754Z&HW-CC-Expire=31536000000&HW-CC-Sign=F5FF842D00E83047604A1B91730D2A0E25064C6F11B45C1C884204C657A124B8)
7. 选择"产品接入华为钱包服务"，然后点击"点击申请"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/mLt5eXQWQaiwS8NVdhMgNg/zh-cn_image_0000002829708315.png?HW-CC-KV=V1&HW-CC-Date=20261208T060754Z&HW-CC-Expire=31536000000&HW-CC-Sign=F1D6A15DA2CF874934EAC8F2757FB5DD07F793E06AEA24A7BE26262CCB3AB327)
8. 选择接入版本，点击"老版本"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/3lMtwoTaRF-I79HEBLZ11Q/zh-cn_image_0000002829748257.png?HW-CC-KV=V1&HW-CC-Date=20261208T060754Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B1D190E903EF5BB7DF9C4252476E9CE82D0133324D0D2655E01D2ABC3B75566)
9. 配置Wallet Kit服务参数。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/po8XHw8jQSmpVFAsMVskJg/zh-cn_image_0000002801308402.png?HW-CC-KV=V1&HW-CC-Date=20261208T060754Z&HW-CC-Expire=31536000000&HW-CC-Sign=ABE052D0C2FABF44FF6443E21690ED06C4B9360ADB90EF4912CC9300A2D6D014)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/RN7XxIo3QBqycNbnRNgnXw/zh-cn_image_0000002801148462.png?HW-CC-KV=V1&HW-CC-Date=20261208T060754Z&HW-CC-Expire=31536000000&HW-CC-Sign=5FFE51DB6EA27B9E7337A631BC7762E1A00C53BBB323A5AC581CF3658128E8A5)

|**参数**|**说明**|
|:----------|:-------|
|是否支持跨设备移动同步|固定选择"是"。|
|是否开通NFC能力|固定选择"是"。|


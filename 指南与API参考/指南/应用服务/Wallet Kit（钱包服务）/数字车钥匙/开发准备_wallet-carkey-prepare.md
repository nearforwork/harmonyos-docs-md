# 开发准备

## 准备图片素材

|项目|尺寸规范|示例|
|:----------|:----------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|卡面logo|128×128px，背景要求透明，底图要求128px直径白色圆形，logo居于中心位置。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/4ujUG3R6Q4uEq3vQJaY_LA/zh-cn_image_0000002797993038.png?HW-CC-KV=V1&HW-CC-Date=20261130T072731Z&HW-CC-Expire=31536000000&HW-CC-Sign=A14C9A74753B2753F1EFCAA469E293CDD12E1AF0B54D62FE4AA8A213D1AFF28B)|
|卡面背景|1312×820px，方形直角，请勿切圆角，图片的边框不要有白边。|见卡面logo的示例|
|卡面（logo+背景）|将卡面logo和卡面背景按照示例进行组合。1312×820px，方形直角，请勿切圆角，图片的边框不要有白边；logo居于背景左上角，与背景左边和上边间距均为96px。|见卡面logo的示例|
|添加入口|尺寸要求256×256px，背景要求白色，方形直角，请勿切圆角，logo居于中心位置。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/zOUTq4E2S22J_gjK3x1YNA/zh-cn_image_0000002826632905.png?HW-CC-KV=V1&HW-CC-Date=20261130T072731Z&HW-CC-Expire=31536000000&HW-CC-Sign=778363682EF1BAA0C4AF34881AB37EEF16D0535FC8F44B3B2F66ABCAFE7E2F00)|
|车主App logo|特殊情况下（比如春节等节日、重大宣传目的等）车主App logo会附加宣传元素，请提供不附带宣传元素的原始的logo图片。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/HiFP2is1SwqX3YVME5VQCQ/zh-cn_image_0000002826512963.png?HW-CC-KV=V1&HW-CC-Date=20261130T072731Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A6250451AD6BAB2DC6DA1537CA5CFEDC647468EDED130B7AE651088CCF2D07A)|

## 准备配置和联调信息

下载并填写[准备配置和联调信息checklist](https://gitcode.com/HarmonyOS_Samples/wallet-kit-for-harmony-os_demo)。

## 创建Wallet Kit服务

在创建Wallet Kit服务前，需要先创建企业项目与应用，参考[应用开发准备](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/application-dev-overview)完成基本准备工作和指纹配置。

如果已经在HarmonyOS 5.0之前版本接入过ICCE车钥匙，可以跳过当前部分，直接复用已有的Wallet Kit服务。

1. 登录[AGC](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html#/)，点击"开发与服务"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/N8p8KtcrSbi9iF47ihlvjQ/zh-cn_image_0000002798152968.png?HW-CC-KV=V1&HW-CC-Date=20261130T072731Z&HW-CC-Expire=31536000000&HW-CC-Sign=B825DF84F01DC4324D0B6CFCBB8E8613ED9EAD7D0538E22C2B13CE09FBBCE2AC)
2. 选择车主App所在的项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/Fjq4QvU2Q76cnqfY8qmpNA/zh-cn_image_0000002797993040.png?HW-CC-KV=V1&HW-CC-Date=20261130T072731Z&HW-CC-Expire=31536000000&HW-CC-Sign=E20BF59406CBF7759B64164463F9438D1DC230A39A97E0528483A62386332AAC)
3. 选择车主App对应的HarmonyOS应用，将会展示如下应用信息，其中Client ID和Client Secret会用于DK服务器向华为钱包服务器发起https请求时[获取AccessToken](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/wallet-rest-api-public#获取accesstoken)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/Ve7ClzsdRe6v17ZtNJ5VIQ/zh-cn_image_0000002826632907.png?HW-CC-KV=V1&HW-CC-Date=20261130T072731Z&HW-CC-Expire=31536000000&HW-CC-Sign=ACBD040C4316EF3DD98FF91E95EFC71C2FF8A0C4C844F1470C8AC57D02EE6E6A)
4. 选择"开放能力管理"，找到"华为钱包"，勾选并保存。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/Bx4aDaNrQ_G-nGKF3ABngQ/zh-cn_image_0000002826512965.png?HW-CC-KV=V1&HW-CC-Date=20261130T072731Z&HW-CC-Expire=31536000000&HW-CC-Sign=EA14D33DD4DB18A98E9E8705BC773BCF0D2A386CAA2B80BDEC1DC8AFA9276194)
5. 在车主App应用界面左侧的功能菜单中选择"钱包服务"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/lgr4kdZvTtKQK9NDIbEYTg/zh-cn_image_0000002798152970.png?HW-CC-KV=V1&HW-CC-Date=20261130T072731Z&HW-CC-Expire=31536000000&HW-CC-Sign=AAE6865246E56DF9FAF4D5EC3A96E66C35EC17D9E5D32C43264137FE756D8EF7)
6. 点击"申请服务"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/YRrIwlzBS5-50QbFaTjMoQ/zh-cn_image_0000002797993042.png?HW-CC-KV=V1&HW-CC-Date=20261130T072731Z&HW-CC-Expire=31536000000&HW-CC-Sign=D248390382F038E9FD0E6039935DAEF935F7DCABC2FBD3570F73B0A1EB9B1929)
7. 选择"产品接入华为钱包服务"，然后点击"点击申请"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/07/v3/k2bIreNPS_iFoT1DWfXBWA/zh-cn_image_0000002826632909.png?HW-CC-KV=V1&HW-CC-Date=20261130T072731Z&HW-CC-Expire=31536000000&HW-CC-Sign=AEC28A6E8FF1B8FDC9EA893DFF317E9E27F7A55B7951A3C153CFF49C00B404EB)
8. 选择接入版本，点击"老版本"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/3lFbCHybSGi5gHgbWiVqEw/zh-cn_image_0000002826512969.png?HW-CC-KV=V1&HW-CC-Date=20261130T072731Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A359C3C8D639D5A047A1B5F35A409EF840E28937DE979FD8E74134888B7F94D)
9. 配置Wallet Kit服务参数。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/BhBIdR_1Rki5JWCP18ecbw/zh-cn_image_0000002798152972.png?HW-CC-KV=V1&HW-CC-Date=20261130T072731Z&HW-CC-Expire=31536000000&HW-CC-Sign=87D9D970EB8287AD5615A43FEB0E992E3BB8C5939B90BCF600430D23C8636A73)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/tnqOaMlQQQKcIlh7qEmjlA/zh-cn_image_0000002797993044.png?HW-CC-KV=V1&HW-CC-Date=20261130T072731Z&HW-CC-Expire=31536000000&HW-CC-Sign=943251917A325F7418CCA3D47331A60348A383474AE4EE9EB8542527059C9503)

|**参数**|**说明**|
|:----------|:-------|
|是否支持跨设备移动同步|固定选择"是"。|
|是否开通NFC能力|固定选择"是"。|


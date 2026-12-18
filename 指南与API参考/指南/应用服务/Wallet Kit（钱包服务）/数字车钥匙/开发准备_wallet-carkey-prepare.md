# 开发准备

## 准备图片素材

|项目|尺寸规范|示例|
|:----------|:----------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|卡面logo|128×128px，背景要求透明，底图要求128px直径白色圆形，logo居于中心位置。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/i0ZHlTpSRsCFiQRj1YlBLA/zh-cn_image_0000002838485123.png?HW-CC-KV=V1&HW-CC-Date=20261217T121132Z&HW-CC-Expire=31536000000&HW-CC-Sign=560F3D63A28B379D7759826BCE41BF39F35D15A1EB0F9F52770CC63945CF1D73)|
|卡面背景|1312×820px，方形直角，请勿切圆角，图片的边框不要有白边。|见卡面logo的示例|
|卡面（logo+背景）|将卡面logo和卡面背景按照示例进行组合。1312×820px，方形直角，请勿切圆角，图片的边框不要有白边；logo居于背景左上角，与背景左边和上边间距均为96px。|见卡面logo的示例|
|添加入口|尺寸要求256×256px，背景要求白色，方形直角，请勿切圆角，logo居于中心位置。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/dGsGUH0tTuCYuFKNfPwzgg/zh-cn_image_0000002810365196.png?HW-CC-KV=V1&HW-CC-Date=20261217T121132Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B3E17D94AB920EE9F06CC927A42A15744F375B17F606FBB112E9682608F6248)|
|车主App logo|特殊情况下（比如春节等节日、重大宣传目的等）车主App logo会附加宣传元素，请提供不附带宣传元素的原始的logo图片。|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/QErytm1ORKm3pgpYTNbNKw/zh-cn_image_0000002838525095.png?HW-CC-KV=V1&HW-CC-Date=20261217T121132Z&HW-CC-Expire=31536000000&HW-CC-Sign=8D4F159E22650C74A985953DAC9BD32F3A1781AA9936B2EDD6CA0F30B95B3111)|

## 准备配置和联调信息

下载并填写[准备配置和联调信息checklist](https://gitcode.com/HarmonyOS_Samples/wallet-kit-for-harmony-os_demo)。

## 创建Wallet Kit服务

在创建Wallet Kit服务前，需要先创建企业项目与应用，参考[应用开发准备](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/application-dev-overview)完成基本准备工作和指纹配置。

如果已经在HarmonyOS 5.0之前版本接入过ICCE车钥匙，可以跳过当前部分，直接复用已有的Wallet Kit服务。

1. 登录[AGC](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html#/)，点击"开发与服务"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/w-mq_Ra4R2-mfF1y7CASWw/zh-cn_image_0000002810525192.png?HW-CC-KV=V1&HW-CC-Date=20261217T121132Z&HW-CC-Expire=31536000000&HW-CC-Sign=03F5EC89A1B3A997C4D703172AA63612E7E8D843A17560328EF56C5E83DB875B)
2. 选择车主App所在的项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/rBFesl0hTQqN-gSFgNxycQ/zh-cn_image_0000002838485125.png?HW-CC-KV=V1&HW-CC-Date=20261217T121132Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF839FAB4999976DE366D2925CCC7B795B4A254DE1CDA5A8E9950BD0F7905F64)
3. 选择车主App对应的HarmonyOS应用，将会展示如下应用信息，其中Client ID和Client Secret会用于DK服务器向华为钱包服务器发起https请求时[获取AccessToken](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/wallet-rest-api-public#获取accesstoken)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/zPrcExfDS22f6tzGK58muw/zh-cn_image_0000002810365198.png?HW-CC-KV=V1&HW-CC-Date=20261217T121132Z&HW-CC-Expire=31536000000&HW-CC-Sign=63A80B706AEA648387438E72094BC63172DD242E52E966DDFFA6E0557528012A)
4. 选择"开放能力管理"，找到"华为钱包"，勾选并保存。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/WioaFKEYQjWqLLc40gS2xQ/zh-cn_image_0000002838525097.png?HW-CC-KV=V1&HW-CC-Date=20261217T121132Z&HW-CC-Expire=31536000000&HW-CC-Sign=C15B6206097F8DC98FBD28A0FF05CB369D61B6719D33F4D751C065BE9D24C6D3)
5. 在车主App应用界面左侧的功能菜单中选择"钱包服务"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/E_JbyxhuSPmMMo0uqs0vtA/zh-cn_image_0000002810525194.png?HW-CC-KV=V1&HW-CC-Date=20261217T121132Z&HW-CC-Expire=31536000000&HW-CC-Sign=48D4A3B9EF5DEFF15C9C5A026C9262A2D7C42DA6BC865F7725901DEBE1CA100E)
6. 点击"申请服务"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/CqjcoMvoSGaZ68x-P6gfWw/zh-cn_image_0000002838485127.png?HW-CC-KV=V1&HW-CC-Date=20261217T121132Z&HW-CC-Expire=31536000000&HW-CC-Sign=6D5BE6BCD14FDD31AE55CC1A4E5F1BB548FF026C4FDDE34A640EA32BCC051183)
7. 选择"产品接入华为钱包服务"，然后点击"点击申请"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/IS_nSmOFQXiHdRgCBtNeuQ/zh-cn_image_0000002810365200.png?HW-CC-KV=V1&HW-CC-Date=20261217T121132Z&HW-CC-Expire=31536000000&HW-CC-Sign=78A07DC37D3108A83E87C1A93648E08F8F3DEB6B1079821DE40F8F6A8DF91FEB)
8. 选择接入版本，点击"老版本"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/ArafvFD5RFKb97BHjHB4AA/zh-cn_image_0000002838525099.png?HW-CC-KV=V1&HW-CC-Date=20261217T121132Z&HW-CC-Expire=31536000000&HW-CC-Sign=97C05D51E438D1BC1F82014AC6F0F88CE002058787941842D37BD579B1E92824)
9. 配置Wallet Kit服务参数。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/iA7T5992QOO63qMGiiMGcw/zh-cn_image_0000002810525196.png?HW-CC-KV=V1&HW-CC-Date=20261217T121132Z&HW-CC-Expire=31536000000&HW-CC-Sign=0BFD95559A7B15423D5DAB1ABD26EAB832042B1D885336B3B833F5C0FC1A849D)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/sCVaCmhyTf6QF8qE8dTRFg/zh-cn_image_0000002838485129.png?HW-CC-KV=V1&HW-CC-Date=20261217T121132Z&HW-CC-Expire=31536000000&HW-CC-Sign=267E791DB2853BDF424276340118CEB3266B460C6E55DE820707C21B4B913169)

|**参数**|**说明**|
|:----------|:-------|
|是否支持跨设备移动同步|固定选择"是"。|
|是否开通NFC能力|固定选择"是"。|


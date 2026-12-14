# 创建并发布测试版本

## 版本号格式要求

* VersionName：A.B.C格式，允许数字和小数点
* VersionCode：正整数
* buildVersion：可以是A/A.B/A.B.C格式，必须纯数字

## 版本号规范

* 测试版本的VersionCode必须高于发布过的全网版本的VersionCode。
* 测试版本的VersionCode不能低于发布过的测试版本的VersionCode。
* 不允许两个在架测试版本的VersionName、VersionCode和构建版本完全一致。 注意
  > * 若您配置了buildVersion，首个构建版本需要经过邀请测试标准审核，后续的构建版本只修改buildVersion，则通常只需经过分钟级的快速审核，您需要按序排列您每个构建版本的buildVersion。构建版本通过审核后即可开始测试。
  >
  >   以版本号1.0.0（2026_1）为例，VersionName=1.0.0，VersionCode=2026，buildVersion=1
  >
  >   首个构建版本1.0.0（2026_1）已经过邀请测试标准审核，此时再提交1.0.0（2026_2）、1.0.0（2026_3）...后续的构建版本则只需要经过分钟级的快速审核。
  >
  >   如何配置buildversion请参见：[app.json5配置文件](https://developer.huawei.com/consumer/cn/doc/doccenter-getting-started/app-configuration-file)
  > * 若用户已安装测试版本，支持直接安装更低VersionCode的测试版本与正式版本，无需卸载高版本后重新安装，应用数据亦不会被清除。因此，请您确保用户在降级安装时，不同版本数据相互兼容。

## 发布测试版本

您可创建并发布测试版本，并选择您要分发的测试群组。邀请测试最多允许100个版本同时在架，邀请测试和公开测试的总计版本数量不超过100个。

1. 在左侧导航栏选择"应用测试/元服务测试 > 测试版本列表"，进入"测试版本列表"页面，点击右上角"创建测试版本"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/rJudZZaSTB6iaPVAlYucnQ/zh-cn_image_0000002763976012.png?HW-CC-KV=V1&HW-CC-Date=20261214T060030Z&HW-CC-Expire=31536000000&HW-CC-Sign=42B898191C3527FF44F3BE53F8460B8DCF1171FA1B674D0B791A41749F7319F6)

2. 在弹出的"创建测试版本"窗口，选择"邀请测试"，填写"版本描述"，点击"确定"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/lda_qox3RSansHJFquHuwA/zh-cn_image_0000002793454765.png?HW-CC-KV=V1&HW-CC-Date=20261214T060030Z&HW-CC-Expire=31536000000&HW-CC-Sign=928AEE837A3801208A377E7F380A7E4AA48591C8993C4C5A26CA6BEC657026D5 "点击放大")

   |参数|说明|
   |:---|:-----------------------------------------------|
   |版本描述|自定义测试版本描述，以便于您区分不同的测试版本，不会向AppTest用户展示。不超过30个字符。|

3. 系统自动进入"版本信息配置"页面，您可以开始配置版本基础信息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/JkZvrk1OSfGeU6IHTzWbbA/zh-cn_image_0000002793454731.png?HW-CC-KV=V1&HW-CC-Date=20261214T060030Z&HW-CC-Expire=31536000000&HW-CC-Sign=6919D12B477402FF95CB790E5E48C28675B2AFA693F48926D5B48154E251EF19)

   |参数|说明|
   |:---|:--------------------------------------------------------------------------------------------------------------------------------------------------------------|
   |测试阶段|创建版本时选择，不可修改。|
   |测试时间|邀请测试版本的开始时间和结束时间，只有当前时间到达开始时间时，测试用户才能通过兑换邀请码或公开链接下载邀请测试版本。测试时间到期后，未下载的测试用户将无法参与该版本的邀请测试。 邀请测试的测试时间当前最大有效期为90天。 测试时间到期后，已参与测试的用户仍可以继续测试，直至安装时间超过90天，90天后应用将无法启动。|
   |支持设备|默认勾选创建应用时选择的设备类型，支持在此处增加设备类型。 选择"手机"时，即便包里未声明平板或PC设备，测试版本也会默认兼容分发到平板或PC设备。 选择"平板"时，即便包里未声明PC设备，测试版本也会默认兼容分发到PC设备。|

4. 配置软件版本。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/IrDHVulGSqW43RPpIIfXvw/zh-cn_image_0000002793374563.png?HW-CC-KV=V1&HW-CC-Date=20261214T060030Z&HW-CC-Expire=31536000000&HW-CC-Sign=3F84C8F41A9282F2A621F4536C49512FD02A0FAB0154562FAEAB7A34364C3F10)

   |参数|说明|
   |:---|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
   |发布版本|点击"版本选取"，选择您之前在"软件包管理"菜单上传的软件包，点击"选取"。一个测试版本只允许选取一个软件包。具体操作可参考[选择待发布软件包](https://developer.huawei.com/consumer/cn/doc/app/agc-help-release-app-choose-pkg-0000002278981434)。|
   |版本描述|创建测试版本时自定义的版本描述，支持修改。不超过30个字符。|

5. 配置测试信息。 测试信息默认继承全网版本信息或最近一个测试版本填写的信息。如需调整，请在当前测试版本提交前重新审视并修改，测试信息配置不影响全网版本的应用信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/ZONfc0ZqS9Kk99lSzw7tMw/zh-cn_image_0000002793454763.png?HW-CC-KV=V1&HW-CC-Date=20261214T060030Z&HW-CC-Expire=31536000000&HW-CC-Sign=51AE9F611E079039245950089EE742A12C68DF0CE079D36ACF9AA25F2CFC00E5)

   |参数|说明|
   |:---|:----------------------------------------------------------------------------------------------------------------------------|
   |语言|配置语言信息，支持5种语言。|
   |应用图标|上传应用图标，各设备类型的图标规范请参见[素材规范](https://developer.huawei.com/consumer/cn/doc/app/agc-help-app-visual-asset-spec-0000002277607976)。|
   |应用名称|创建应用时填写的名称，支持更改。|
   |应用介绍|简单描述该应用的功能、产品定位等，不超过8000字符。|
   |测试说明|介绍此测试版本的功能和特性，不超过1000字符。|

6. 配置隐私声明。

   HarmonyOS应用支持选择自定义隐私政策或者使用隐私声明托管服务生成隐私声明，元服务仅支持使用隐私声明托管服务生成隐私声明。
   * 自定义隐私政策 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/HAN3hFZpRce1qrjF8KDrPw/zh-cn_image_0000002793454735.png?HW-CC-KV=V1&HW-CC-Date=20261214T060030Z&HW-CC-Expire=31536000000&HW-CC-Sign=AEEB3772DC86BC02BBFF8253D41A541A0E6E122B9963D914770404FACF667DD4)

     * 隐私政策网址：该网站将供用户访问，从而了解服务是如何处理敏感的用户数据和设备数据。


     * 隐私权利：提供用户实施其权利的相关网站，例如：删除、修改、导出个人数据的入口。


   * 使用隐私声明托管服务生成隐私声明 使用隐私声明托管服务，可基于HarmonyOS 开发者中心提供的标准化模板生成隐私政策和用户协议。请先点击"协议服务"前往对应菜单生成隐私政策或者用户协议，具体操作可参见[管理隐私声明](https://developer.huawei.com/consumer/cn/doc/app/agc-help-privacy-policy-overview-0000002316881805)。隐私政策或者用户协议生成后，您才可在"隐私政策"或者"用户协议"下拉框中选择到。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/lXdWbmQzSd-eXJ1G7sK85g/zh-cn_image_0000002793454749.png?HW-CC-KV=V1&HW-CC-Date=20261214T060030Z&HW-CC-Expire=31536000000&HW-CC-Sign=7BAA77015EF1FC01589446F92C65609D23972BAE55D50D8DAA570EBF329844CA)

7. 配置是否向测试用户展示当前最新在架版本的应用截图。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/hM61YaJZRoq9lDwlEvyeYQ/zh-cn_image_0000002764135904.png?HW-CC-KV=V1&HW-CC-Date=20261214T060030Z&HW-CC-Expire=31536000000&HW-CC-Sign=51D210B9AC04E6276A30AC1EE7D05DCC7F66732FA5A754BE6F24C7F9EC347524 "点击放大")

8. 填写联系方式。 账号归属地为中国大陆地区的开发者，还需预留应用负责人的姓名和联系方式，以便于华为审核人员与您联系沟通。我们将通过电话、邮箱、企业微信等渠道，为您解答应用审核问题、告知上架审核结果、通知应用整改或下架事宜。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/DJ1XkQuXSxu8PTquzdybYg/zh-cn_image_0000002763975990.png?HW-CC-KV=V1&HW-CC-Date=20261214T060030Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D9085298F3BAFD8FA929F9FC25576B496C41788577CE233040D227A5EC0B074)
9. 补充应用审核信息。 如果您的应用需要对用户进行身份验证，请提供测试账号信息，以便华为审核人员可以使用该账号完成相关功能的审核。

   如果您的应用需要对用户进行身份验证，请提交有效的账号信息，若应用内的功能需要连接设备或需要特殊的运行环境等场景才能使用，请提供演示视频或文件，以便华为审核人员完成相关功能的审核。
   * 需要登录进行审核：如果存在需要登录后才可使用的功能，需要勾选，并提供测试账号和密码。
   * 备注：提供有助于审核人员更准确、高效测试您应用的额外信息，比如在审核时需要的特别设置等。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/LvxbNJZFTK28sBQaRrnM8g/zh-cn_image_0000002764135898.png?HW-CC-KV=V1&HW-CC-Date=20261214T060030Z&HW-CC-Expire=31536000000&HW-CC-Sign=350E39840325BE9527F1AC516C2963E6BEB8FEA765D769D8353F9668E6DD10E9)
10. 配置是否上架自检信息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/Q1lM26VdQ-6fXTQ4u0D-ww/zh-cn_image_0000002793374557.png?HW-CC-KV=V1&HW-CC-Date=20261214T060030Z&HW-CC-Expire=31536000000&HW-CC-Sign=900ECB84ADE1620C54AD6E6500DD25AAF3E858D595EFBAE39EA99B01CD0C7B6A)

    若您具有自检报告通知功能，可勾选发送自检报告通知，若自检不通过将通过邮件和互动中心向您发送自检报告。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4/v3/R28NI1Z5Sdm9vRQQXro9yg/zh-cn_image_0000002764135914.png?HW-CC-KV=V1&HW-CC-Date=20261214T060030Z&HW-CC-Expire=31536000000&HW-CC-Sign=52B59CDD98154B6CCC7BE76BCEDC119E07848240CB80A3ED9E767B4F15D77207)

    |参数|说明|
    |:-----|:-------------------------------------------------------------------------------------------------------------------------------------------------|
    |上架自检|* 选择"是"，将提交邀请测试并按照正式上架的审核要求自检，上架自检预计1天完成。 * 选择"否"，将仅提交邀请测试审核，不进行上架自检。 * 上架自检不影响您邀请测试的上架结果。 * 一个应用仅支持同时存在一个上架自检中的任务，已存在上架自检任务时，再次创建邀请测试将不会展示上架自检选项。|
    |自检报告通知|仅自检不通过时有报告。|

11. "配置测试版本信息"完成，点击右上角"下一步"进入"选择测试用户"步骤。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/IhDafbNSST6kPGsL-rIY-w/zh-cn_image_0000002776914044.jpg?HW-CC-KV=V1&HW-CC-Date=20261214T060030Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD4CCCFB103C9B12889337037381F291209654010B59584E97A9AE2E79C16AB9 "点击放大")

    |参数|说明|
    |:-----|:---------------------------------------------------------------------------------------------------|
    |测试用户|选择需要参加邀请测试的测试群组。内部测试群组不超过100个，外部测试群组不超过300个，参与的测试用户不超过10000个。 点击"管理测试用户"，还可快捷前往"测试用户"菜单新增、修改或删除测试群组。|
    |发送测试通知|若您选择"是"，系统会向您选中的测试用户群组发送通知（华为账号通知或邮箱）。选择"否"则不发送。您也可以在测试版本发布后，前往"测试用户>管理>重新邀请"指定用户通知。|

12. 选择外部群组，点击"提交审核"进入"发布测试版本"页面。若您为企业开发者，首个构建版本需要经过全面审核，后续的构建版本通常只需经过基本审核。构建版本通过审核后即可开始测试。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/8WXbkWWLTvqBzZ0zksjbzg/zh-cn_image_0000002793374533.png?HW-CC-KV=V1&HW-CC-Date=20261214T060030Z&HW-CC-Expire=31536000000&HW-CC-Sign=B35E83AB1531CBA370F4DE5A80D468C910C5F9C8C1F124259E291536599E5C8B)

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/gh_cYMFDTL69dsGiRJXx2g/zh-cn_image_0000002764135928.png?HW-CC-KV=V1&HW-CC-Date=20261214T060030Z&HW-CC-Expire=31536000000&HW-CC-Sign=FC3320494FDBC0B5D6A4BA829C120E4345FED7CA94967375FBE9DB3CD7523364 "点击放大")

    若仅选择了内部群组，点击"保存"进入"发布测试版本"页面。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/tpFl9MrdSDKCYO0dDMKIsw/zh-cn_image_0000002793454771.png?HW-CC-KV=V1&HW-CC-Date=20261214T060030Z&HW-CC-Expire=31536000000&HW-CC-Sign=764A2BD3F086AAE5F46269ECDF89E3CD1888FF878FE92DB5371940BF9A3E9C8F)

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/FFgZVLkLRGi75oXZbTi2WQ/zh-cn_image_0000002764135894.png?HW-CC-KV=V1&HW-CC-Date=20261214T060030Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD528065D079F2BFECBBC98A7148A557DC8357B54B8CC471070B3B3FFCD3CBF6 "点击放大")

    |参数|说明|
    |:---|:--------|
    |版本状态|显示当前版本状态。|

13. 提交成功后，可在"测试版本列表"页面查看版本审核状态和上架自检结果。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/wler4uqDSkiVl0HDO-pttA/zh-cn_image_0000002763976010.png?HW-CC-KV=V1&HW-CC-Date=20261214T060030Z&HW-CC-Expire=31536000000&HW-CC-Sign=5E5BE77A4DDDDD2D39AB2AC6AC9A8F6CCF811470DC7DFF2E0D1985DC58C73F2A)

    版本状态共包含以下几种：
    * 正在审核：测试版本提交成功之后的状态。您可以撤销审核，撤销审核后，版本状态变为"准备提交"。
    * 等待生效：审核通过后，还没到测试时间，状态为"等待生效"，下方展示测试时间。您可以手动停止测试，停止测试后，状态变为"已失效"。
    * 正在测试：审核通过后，到达测试时间，状态为"正在测试"，下方展示测试时间。您可以主动停止测试，停止测试后，状态变为"已失效"。
    * 审核不通过：测试版本审核驳回后，状态为"审核不通过"，状态旁会显示审核不通过的原因。
    * 已失效：开发者手动停止测试、复测不通过、或者到达测试截止时间时，状态会变为"已失效"，状态旁会显示已失效的原因。

    上架自检结果共包含以下几种：
    * 自检中
    * 测试完成：自检存在中等问题，可能影响正式上架，建议修改
    * 上架自检不通过：自检存在严重问题，影响正式上架，必须修改
    * 上架自检通过

    当上架自检结果为"测试完成"或"上架自检不通过"时，您可点击"上架报告"按钮，查看详细自检报告。（只提交预审检测的报告按钮为"查看报告"）

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/W3HKHIc1QuqrLjieI98jxg/zh-cn_image_0000002764135942.png?HW-CC-KV=V1&HW-CC-Date=20261214T060030Z&HW-CC-Expire=31536000000&HW-CC-Sign=2FF337FEB457BEE2F7F9CC536D1F23EF6E681A50F19E6CA615C4CCA9E2591927 "点击放大")

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/a_YJi9zjRymjM442ICB4Pw/zh-cn_image_0000002793454739.png?HW-CC-KV=V1&HW-CC-Date=20261214T060030Z&HW-CC-Expire=31536000000&HW-CC-Sign=396F5848163AE408DC43FEA3257E7943A9B7B901040A338FAAE5CF32E94365A4 "点击放大")

    当创建了多个测试版本时，"测试版本列表"页面会将各测试版本按VersionName归类展示。
    * 未上传软件包的测试版本全部归类在"VersionName 未知"栏。
    * 上传软件包之后，HarmonyOS 开发者中心根据包VersionName将测试版本归类到对应的"VersionName"栏。例如，包VersionName为3.0.0的测试版本展示在"VersionName 3.0.0"栏。
    * 每个"VersionName"栏下展示各个测试版本的VersionCode和构建版本。**不允许两个在架测试版本的VersionName、VersionCode和构建版本完全一致。**

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/KOrpilCwQ-KjMq6hGME75Q/zh-cn_image_0000002793374523.png?HW-CC-KV=V1&HW-CC-Date=20261214T060030Z&HW-CC-Expire=31536000000&HW-CC-Sign=F89870FE12F3508AE72DBC90BB00312280D9414EAACB3B09AF2D048122EB1B38 "点击放大")

    已失效状态的测试版本可批量删除，勾选需要删除的邀请测试版本后点击"批量删除"。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/wGfy3iXBTEKvGYa4M-TNig/zh-cn_image_0000002763976008.png?HW-CC-KV=V1&HW-CC-Date=20261214T060030Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B33DDE31F67E2E1986ED63EF2C85FDB122B1DFBC5E12150E68A205AB1AA37EE)

## （可选）修改测试时间

当您的测试版本的状态为"等待生效"或"正在测试"时，您还可修改测试时间，如提前启动测试，延长测试时间等。

1. 在左侧导航栏选择"应用测试/元服务测试 > 测试版本列表"，进入"版本列表"页面，点击需要修改测试时间的测试版本。
2. 在"基础信息"栏，点击"测试时间"后的"修改"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/Z2xbODpWSFyctWq3-yM4PQ/zh-cn_image_0000002763976000.png?HW-CC-KV=V1&HW-CC-Date=20261214T060030Z&HW-CC-Expire=31536000000&HW-CC-Sign=1EAB40F23364BBBE0EFB086B55FB40CCA37AECE3A0327EDD59BF717A0B5ED2C2)

3. 在弹出的"修改测试时间"窗口，选择新的测试开始时间和测试结束时间，点击"保存"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/W636A0NxS0e6TyKxU2oq1g/zh-cn_image_0000002793454759.png?HW-CC-KV=V1&HW-CC-Date=20261214T060030Z&HW-CC-Expire=31536000000&HW-CC-Sign=CC31725FA77F4555D7BE507845CF3710F97C06449A00F980215FFCD86FE74A7A)

   > 注意
   > * "正在测试"状态的测试版本不支持修改测试开始时间。
   > * 若将"等待生效"状态的测试版本的测试开始时间修改为当前时间之前，点击"保存"后，测试版本的状态会立即变为"正在测试"。
   > * 邀请测试最大有效期为90天，若测试时间已达90天，则无法再延长。

## （可选）增加测试群组

在左侧导航栏选择"应用测试/元服务测试 > 测试版本列表"，进入"测试版本列表"页面，进入对应测试版本"选择测试用户"页，点击添加按钮选择新增群组。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/T9DIxMIfQfWrTJerPnqeOg/zh-cn_image_0000002764135910.png?HW-CC-KV=V1&HW-CC-Date=20261214T060030Z&HW-CC-Expire=31536000000&HW-CC-Sign=0F81C3A4F05ED58B6848434FC1D48166B2F0CED4C7900CE39BADBA329C64B949)
> 注意
>
> * "审核不通过"和"已失效"状态的测试版本不允许添加测试群组。
> * 群组只支持新增，不支持去除。


# 开通Device Security服务

在开通Device Security服务前，请先参考"[应用开发准备](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/application-dev-overview)"完成基本准备工作，再继续进行以下开发活动。

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)网站，选择开发与服务。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/MwZbQteZRpWYfkEBlohiLg/zh-cn_image_0000002838487027.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B1CD2CBDE31236F3E29C5BF6DCAEC6BECDA6646EA582144EEA6A750163018A4)
2. 在项目列表中找到需要开通Device Security服务的项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/5zg9sDZhSGyUhdfnpOMU2Q/zh-cn_image_0000002810367100.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=00695F26A8E4D482CCAE169330CD15D7164E5E803A3C9460AB2EFDBE1870E4CF)
3. 选择"开放能力管理"Tab页，找到需要使用的功能，点击左侧的按钮，开通相应的功能。

   * **应用设备状态检测**：勾选"应用设备状态检测"并点击"保存"，接入"应用设备状态检测"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/n9DSclrVQg2Y2pzZqAslYw/zh-cn_image_0000002838526999.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=702632BF3A7C11D4F3EE2F8FD8010B607281FEF3A08DF4FAB9038E1CC8EFCE1B)
   * **安全检测**：勾选"安全检测服务"并点击"保存"，接入"安全检测服务"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/MwdRkBaFTrCZzYsUmRQ8Yg/zh-cn_image_0000002810527096.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=03E9A24D68E6DE9BFDA268BD0A5FB545D693C512AAE6384CC1F5D7880DF80D55)
   * **可信应用服务**：勾选"可信应用服务"并点击"保存"，接入"可信应用服务"。

     > 说明
     >
     > 开通"可信应用服务"需要先申请进入允许清单，请将Developer ID、公司名称、应用名称、申请使用的服务和使用该服务的场景，发送到agconnect@huawei.com。AGC运营将审核相关材料，通过后将为您配置受限开放服务使用的名单，审核周期为1-3个工作日，请耐心等待。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/FCdIFkSoTR6-7m8DgAyPwA/zh-cn_image_0000002838487029.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=3478CBA9EC304442E7BD26A8B0661BBD260C2EAD8D41AFA12B72D257807DD5B8)
   * **数字盾服务** ：申请本服务前，需于[华为开发者联盟](https://developer.huawei.com/consumer/cn/)完成[企业开发者实名认证](https://developer.huawei.com/consumer/cn/doc/doccenter-getting-started/hdc-edrna-0000002752527889)。认证通过后，您将在"开放能力管理"界面中查找到相应服务入口。

     ① 点击"数字盾服务"右侧申请按钮，接入"数字盾服务"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/U-GG0QtaQVGoPiv5xYvKgg/zh-cn_image_0000002810367102.png?HW-CC-KV=V1&HW-CC-Date=20261221T030331Z&HW-CC-Expire=31536000000&HW-CC-Sign=64E7EDD9C7756FA420BCA7B6C1684DDBEF0D3917F730C7CD44F3FDD610AC8E08)
     > 说明
     >
     > 请您在申请框填写"数字盾服务"申请原因和应用场景。AGC运营将审核相关材料，通过后则可保存对应的服务配置，审核周期为1-3个工作日，请耐心等待。

     ② 审核通过后勾选对应服务并点击"保存"该服务配置。
4. 申请Profile（.p7b）文件，具体操作请参见[申请调试Profile](https://developer.huawei.com/consumer/cn/doc/app/agc-help-add-debugprofile-0000001914423102)。

   > 说明
   >
   > 在开通服务后，需要重新申请Profile（.p7b）文件。


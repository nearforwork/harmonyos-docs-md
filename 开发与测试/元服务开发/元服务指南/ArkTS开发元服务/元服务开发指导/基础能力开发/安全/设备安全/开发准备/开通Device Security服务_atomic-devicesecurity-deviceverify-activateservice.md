# 开通Device Security服务

在开通Device Security服务前，请先参考"[应用开发准备](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/application-dev-overview)"完成基本准备工作，再继续进行以下开发活动。

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)网站，选择开发与服务。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/sDcypU6TSwqPZ_FeHjp2DA/zh-cn_image_0000002806148578.png?HW-CC-KV=V1&HW-CC-Date=20261214T074732Z&HW-CC-Expire=31536000000&HW-CC-Sign=A8F913D6781E6EDD4BCCF635E50D7B55318BBB09DC28486C0C70CA670B969EE7)
2. 在项目列表中找到需要开通Device Security服务的项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/weeu4QDiRsSJiJzMNrHC6A/zh-cn_image_0000002834388337.png?HW-CC-KV=V1&HW-CC-Date=20261214T074732Z&HW-CC-Expire=31536000000&HW-CC-Sign=D16B69FC77EBECAFA44DFEB877A3E802CCDCC2D30A6143158931501075D13418)
3. 选择"开放能力管理"Tab页，找到需要使用的功能，点击左侧的按钮，开通相应的功能。

   * **应用设备状态检测**：勾选"应用设备状态检测"并点击"保存"，接入"应用设备状态检测"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/rxsNJ2m7RhmFdiS-59R-EA/zh-cn_image_0000002805988644.png?HW-CC-KV=V1&HW-CC-Date=20261214T074732Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C7B91A77A84386194480E35C006B2E61C1C81D273839C5A6A67555FE65F8240)
   * **安全检测**：勾选"安全检测服务"并点击"保存"，接入"安全检测服务"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/WbUnWdbjRyageB4vCQepgw/zh-cn_image_0000002834468335.png?HW-CC-KV=V1&HW-CC-Date=20261214T074732Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC46471823913536D0271A3EDD187418E6FF738C75B6297161D6945AA65B5551)
   * **可信应用服务**：勾选"可信应用服务"并点击"保存"，接入"可信应用服务"。

     > 说明
     >
     > 开通"可信应用服务"需要先申请进入允许清单，请将Developer ID、公司名称、应用名称、申请使用的服务和使用该服务的场景，发送到agconnect@huawei.com。AGC运营将审核相关材料，通过后将为您配置受限开放服务使用的名单，审核周期为1-3个工作日，请耐心等待。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/PsS1XGTMQDiS7J3sBgsNHw/zh-cn_image_0000002806148580.png?HW-CC-KV=V1&HW-CC-Date=20261214T074732Z&HW-CC-Expire=31536000000&HW-CC-Sign=D845A0FD25B9DCCB1A6FD326EC75434758080820F1EA019BE9A06C185022118D)
   * **数字盾服务** ：申请本服务前，需于[华为开发者联盟](https://developer.huawei.com/consumer/cn/)完成[企业开发者实名认证](https://developer.huawei.com/consumer/cn/doc/doccenter-getting-started/hdc-edrna-0000002752527889)。认证通过后，您将在"开放能力管理"界面中查找到相应服务入口。

     ① 点击"数字盾服务"右侧申请按钮，接入"数字盾服务"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/R_7sblXSSfGqMGrGmMY6VA/zh-cn_image_0000002834388339.png?HW-CC-KV=V1&HW-CC-Date=20261214T074732Z&HW-CC-Expire=31536000000&HW-CC-Sign=C30A8993474F43C411B51E1A7719C2AA6C3DB5FA6D0CF0BA37B420F0F0BA1753)
     > 说明
     >
     > 请您在申请框填写"数字盾服务"申请原因和应用场景。AGC运营将审核相关材料，通过后则可保存对应的服务配置，审核周期为1-3个工作日，请耐心等待。

     ② 审核通过后勾选对应服务并点击"保存"该服务配置。
4. 申请Profile（.p7b）文件，具体操作请参见[申请调试Profile](https://developer.huawei.com/consumer/cn/doc/app/agc-help-add-debugprofile-0000001914423102)。

   > 说明
   >
   > 在开通服务后，需要重新申请Profile（.p7b）文件。


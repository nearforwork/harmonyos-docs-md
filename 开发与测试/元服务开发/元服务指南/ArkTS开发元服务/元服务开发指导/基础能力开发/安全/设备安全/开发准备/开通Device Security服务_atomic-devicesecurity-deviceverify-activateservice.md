# 开通Device Security服务

在开通Device Security服务前，请先参考"[应用开发准备](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/application-dev-overview)"完成基本准备工作，再继续进行以下开发活动。

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)网站，选择开发与服务。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/Vd8BSv87QViW2IOKV9IMkw/zh-cn_image_0000002796898394.png?HW-CC-KV=V1&HW-CC-Date=20261127T071532Z&HW-CC-Expire=31536000000&HW-CC-Sign=447DEAA13367092A5C52EB3E1FAF5F19681599882A1415340D9052435460D812)
2. 在项目列表中找到需要开通Device Security服务的项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/vVsjq-HWS8S3hKteioFpog/zh-cn_image_0000002825418353.png?HW-CC-KV=V1&HW-CC-Date=20261127T071532Z&HW-CC-Expire=31536000000&HW-CC-Sign=59A647B506E539293B695C2EA000BF74F616C78146724A9F01B73E70C7E0E1A5)
3. 选择"开放能力管理"Tab页，找到需要使用的功能，点击左侧的按钮，开通相应的功能。

   * **应用设备状态检测**：勾选"应用设备状态检测"并点击"保存"，接入"应用设备状态检测"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/YPEujNDwRUu4fxQxcwZFCQ/zh-cn_image_0000002825338331.png?HW-CC-KV=V1&HW-CC-Date=20261127T071532Z&HW-CC-Expire=31536000000&HW-CC-Sign=0CEE10365725380A52B8A9E77A5D740644F4ADC62E68955BC588A81135CA3ADE)
   * **安全检测**：勾选"安全检测服务"并点击"保存"，接入"安全检测服务"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/_kd4SdtJR6mDJPRI1WKabw/zh-cn_image_0000002797058334.png?HW-CC-KV=V1&HW-CC-Date=20261127T071532Z&HW-CC-Expire=31536000000&HW-CC-Sign=5FA8EAE5A7D6DF3D781B4F55716ADE138A2B87087A4079D470451D5995DF92B3)
   * **可信应用服务**：勾选"可信应用服务"并点击"保存"，接入"可信应用服务"。

     > 说明
     >
     > 开通"可信应用服务"需要先申请进入允许清单，请将Developer ID、公司名称、应用名称、申请使用的服务和使用该服务的场景，发送到agconnect@huawei.com。AGC运营将审核相关材料，通过后将为您配置受限开放服务使用的名单，审核周期为1-3个工作日，请耐心等待。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/wpa0d_ORSdqDOsL2wRrBAA/zh-cn_image_0000002796898396.png?HW-CC-KV=V1&HW-CC-Date=20261127T071532Z&HW-CC-Expire=31536000000&HW-CC-Sign=2E788849DB1A5CBF6D1C7CB8AEEC02CE989B4BBE9978AEC8AA198B2218546BCA)
   * **数字盾服务** ：申请本服务前，需于[华为开发者联盟](https://developer.huawei.com/consumer/cn/)完成[企业开发者实名认证](https://developer.huawei.com/consumer/cn/doc/doccenter-getting-started/hdc-edrna-0000002752527889)。认证通过后，您将在"开放能力管理"界面中查找到相应服务入口。

     ① 点击"数字盾服务"右侧申请按钮，接入"数字盾服务"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/02/v3/pVeZ7e3uQ_iTBXsy1mLp5w/zh-cn_image_0000002825418355.png?HW-CC-KV=V1&HW-CC-Date=20261127T071532Z&HW-CC-Expire=31536000000&HW-CC-Sign=F8486A1730FF64A89C98A83A1D49DF58A2BBF8CA3392B672D056C2B58687C3AE)
     > 说明
     >
     > 请您在申请框填写"数字盾服务"申请原因和应用场景。AGC运营将审核相关材料，通过后则可保存对应的服务配置，审核周期为1-3个工作日，请耐心等待。

     ② 审核通过后勾选对应服务并点击"保存"该服务配置。
4. 申请Profile（.p7b）文件，具体操作请参见[申请调试Profile](https://developer.huawei.com/consumer/cn/doc/app/agc-help-add-debugprofile-0000001914423102)。

   > 说明
   >
   > 在开通服务后，需要重新申请Profile（.p7b）文件。


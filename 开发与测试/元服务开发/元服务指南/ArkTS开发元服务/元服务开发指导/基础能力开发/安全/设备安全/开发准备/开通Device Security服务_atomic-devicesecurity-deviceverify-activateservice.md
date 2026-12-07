# 开通Device Security服务

在开通Device Security服务前，请先参考"[应用开发准备](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/application-dev-overview)"完成基本准备工作，再继续进行以下开发活动。

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)网站，选择开发与服务。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/16pZuKHIRWKj1PWFvnmizQ/zh-cn_image_0000002801150426.png?HW-CC-KV=V1&HW-CC-Date=20261204T123202Z&HW-CC-Expire=31536000000&HW-CC-Sign=C7C415B422B49E0765CDD8CFE55C654A6451E18277393108FD21A05A7A6B715A)
2. 在项目列表中找到需要开通Device Security服务的项目。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/_fKEvImyTEKnvZmcPLncXQ/zh-cn_image_0000002829710285.png?HW-CC-KV=V1&HW-CC-Date=20261204T123202Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B504055D4A6D38CABC5D616428A6E2ACD5209223ECC3E84E23AE0D2951E745F)
3. 选择"开放能力管理"Tab页，找到需要使用的功能，点击左侧的按钮，开通相应的功能。

   * **应用设备状态检测**：勾选"应用设备状态检测"并点击"保存"，接入"应用设备状态检测"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/RnXIslnRQJiSzeemPSbaIw/zh-cn_image_0000002829750225.png?HW-CC-KV=V1&HW-CC-Date=20261204T123202Z&HW-CC-Expire=31536000000&HW-CC-Sign=4390E58B6A308602D5D8C701D64CBE3E477D37069554DE54977E9FE889B666C0)
   * **安全检测**：勾选"安全检测服务"并点击"保存"，接入"安全检测服务"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/37yc_VT5Rg2hIRtiIjUHnA/zh-cn_image_0000002801310376.png?HW-CC-KV=V1&HW-CC-Date=20261204T123202Z&HW-CC-Expire=31536000000&HW-CC-Sign=3250B2F9B572A3B1C528C7D2CB3670502F6E805E1FDABD6526D9E4748632167D)
   * **可信应用服务**：勾选"可信应用服务"并点击"保存"，接入"可信应用服务"。

     > 说明
     >
     > 开通"可信应用服务"需要先申请进入允许清单，请将Developer ID、公司名称、应用名称、申请使用的服务和使用该服务的场景，发送到agconnect@huawei.com。AGC运营将审核相关材料，通过后将为您配置受限开放服务使用的名单，审核周期为1-3个工作日，请耐心等待。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/aKdKDxFtQqarhLaBU8sw-g/zh-cn_image_0000002801150428.png?HW-CC-KV=V1&HW-CC-Date=20261204T123202Z&HW-CC-Expire=31536000000&HW-CC-Sign=90E28D3822EDB19B90BC479B71F96D28FC74236A636DCDBC22934B338FEBBD31)
   * **数字盾服务** ：申请本服务前，需于[华为开发者联盟](https://developer.huawei.com/consumer/cn/)完成[企业开发者实名认证](https://developer.huawei.com/consumer/cn/doc/doccenter-getting-started/hdc-edrna-0000002752527889)。认证通过后，您将在"开放能力管理"界面中查找到相应服务入口。

     ① 点击"数字盾服务"右侧申请按钮，接入"数字盾服务"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/u5y51Dy5QQa4bz7hXgOBOA/zh-cn_image_0000002829710287.png?HW-CC-KV=V1&HW-CC-Date=20261204T123202Z&HW-CC-Expire=31536000000&HW-CC-Sign=6D52D4AD74C62E79FB604DC36B2F3A6EB3ED8A83361D1EFFC00B6ED9ABC56C88)
     > 说明
     >
     > 请您在申请框填写"数字盾服务"申请原因和应用场景。AGC运营将审核相关材料，通过后则可保存对应的服务配置，审核周期为1-3个工作日，请耐心等待。

     ② 审核通过后勾选对应服务并点击"保存"该服务配置。
4. 申请Profile（.p7b）文件，具体操作请参见[申请调试Profile](https://developer.huawei.com/consumer/cn/doc/app/agc-help-add-debugprofile-0000001914423102)。

   > 说明
   >
   > 在开通服务后，需要重新申请Profile（.p7b）文件。


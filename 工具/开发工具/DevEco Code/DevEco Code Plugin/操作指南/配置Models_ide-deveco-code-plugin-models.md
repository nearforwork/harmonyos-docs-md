# 配置Models

DevEco Code支持通过服务提供商添加和手动添加第三方模型，为自定义Agent提供多样化的模型选择。

## 操作步骤

1. 可通过如下三种方式进入配置页面：

   * 点击菜单栏**File > Settings > AI > Models** （鸿蒙电脑版DevEco Code为**File > Settings > Extensions > AI > Deveco Code Setting** **> Models**）。
   * 点击DevEco Code界面的Menu中的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/pWXiAIMrSsi9V7agNzgYnw/zh-cn_image_0000002793023270.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=291B8D787620BC6C4D70B3B5FC132CCD062B5BAF590FC5E31368C57E54E00E3E)Models卡片。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/q5wp3CReQPuPXzVzR4HjgQ/zh-cn_image_0000002821823215.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=705759D6FF917BFB3E16ADCF2E3B543154638231797D49D684CBF15F83FBB741)
   * 在输入框的模型下拉框中点击**Add model** 。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/xmx2pK45Q-GXzw4qEWtZTw/zh-cn_image_0000002792863308.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=A7E5E9FE3B484BEA59AC712A5E13AB1A290B7DABC39015D859FFC770C740ADB8 "单击放大")

2. 进入配置页面后，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/4ir0u9WiToKxOMeug79X4A/zh-cn_image_0000002821823217.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=B3E470F857BA6EC819B1E8B660B5EF661A5B5F6FC5CBDB03C0C63F4EB71308DB "单击放大")/**Add Model**添加模型，支持通过服务提供商添加和手动添加。

   * 通过服务提供商添加。DevEco Code已预置主流模型服务提供商的配置信息，选择服务提供商，填写对应API Key，选择要对接的模型，点击**Confirm** 即可快速接入。
     * **Provider**：必填，服务提供商名称。
     * **API Key**：必填，模型的访问密钥，在服务提供商网站申请。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/mCg5DA4OSzWnjUB5yYLWQg/zh-cn_image_0000002821823213.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=77CA0F963AE6CDFE21E713CEA16A6E0B258A4433567CCCD88E2E1369E95C34DA "单击放大")


   * 手动添加。填写Provider Name、URL、Protocol、API Key、model-id、model-name后，点击**Confirm** ，模型将被添加到列表中。同时，点击**Add Model** 可添加多个model-id和model-name。
     * **Provider Name**：必填，服务提供商名称。
     * **URL**：必填，模型的访问地址。
     * **Protocol：**必填，模型的协议，协议类型包括：OpenAI Compatible、OpenAI、Anthropic。
     * **API Key**：选填，模型的访问密钥，在提供商网站申请。
     * **model-id**：必填，模型ID。
     * **model-name**：选填，模型名称。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/bVRNcyU6Sl2fYbTwTIZ_xg/zh-cn_image_0000002793023266.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=431EB3CF71AA928082334A4A8599E26E3BB665A608BE971C9F463C033C2DCD73)

3. 在模型设置页展示添加成功的所有服务提供商和模型，服务提供商名称为DevEco Code的模型列表是内置模型，当前内置模型为GLM-5.1和GLM-5.3。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/__iK8OsoTESFuPEJG5UYaw/zh-cn_image_0000002793023268.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=D4AC5C7B49FFF7403CF8DB285908CAC2A2C0177A32FCAAB82F109607E99172FA "单击放大")

4. 对添加的模型进行编辑或删除。

   * 对于通过服务商添加的模型，将鼠标悬浮或者点击服务提供商时，会显示删除按钮。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/YtT2n2s0Q8CaEey9qlLFtQ/zh-cn_image_0000002792863296.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E7F4F12E1494882B5088155A261F2CC712DC21D134C783B07755C53223E7C60 "单击放大")

     同时，点击**Add model** 进入配置界面后，支持通过**Reset**重置API Key，方便开发者管理。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/iUvOUZQyT16T4EyIv6HYVQ/zh-cn_image_0000002793023264.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=25C08A26D2F84CEFD815537D9945CF3BEF2D0C049E9D03FBC650A2027B09DAD7 "单击放大")
   * 对于手动添加的模型，将鼠标悬浮或者点击服务提供商和模型时，会显示编辑、删除操作按钮，支持编辑或删除服务提供商和模型，方便开发者管理。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/EG9_IO9iSci_AKmcesiHOw/zh-cn_image_0000002792863298.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C17A9E7B401AECF439AFF07223CE4ADA328F51EB449AAE9829B2E4ECFFC8EE2 "单击放大")

5. 添加完成后返回DevEco Code，在输入框的模型下拉框中选择已配置的模型，进行问答。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/fq0svJ2sQha1DAr0sylzNA/zh-cn_image_0000002821823211.png?HW-CC-KV=V1&HW-CC-Date=20261215T023606Z&HW-CC-Expire=31536000000&HW-CC-Sign=D44536422B548E6C1FA53315891B8BBC43B1C180D1952691F7764A7EFD16CA48 "单击放大")


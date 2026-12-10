# 配置Models

DevEco Code支持通过服务提供商添加和手动添加第三方模型，为自定义Agent提供多样化的模型选择。

## 操作步骤

1. 可通过如下三种方式进入配置页面：

   * 点击菜单栏**File > Settings > AI > Models** （鸿蒙电脑版DevEco Code为**File > Settings > Extensions > AI > Deveco Code Setting** **> Models**）。
   * 点击DevEco Code界面的Menu中的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/NGMRZ9MGSPKMaWbel8tZUQ/zh-cn_image_0000002793023270.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=B2D22496DF0DC515BBB70A8A5E142B66E8DB5AEFC8FDB0B5B0C8BB5FBC2FDAE6)Models卡片。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/n5Cs6zdKRb6HS398mbMc4g/zh-cn_image_0000002821823215.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=27A6E787A55E6C525E61A051EEA338D6F9540F451E43F8CE8B9F40CE2398573A)
   * 在输入框的模型下拉框中点击**Add model** 。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/A3wQqjYNT3q0biATzCo_Tw/zh-cn_image_0000002792863308.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=0BAA7A4A7C31AAF24C06E2FCBF6431DFAD338F210C3029FD415E8B99FE4D60E4 "单击放大")

2. 进入配置页面后，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/wl0lOgQ3R82Myqn-1bNJ_Q/zh-cn_image_0000002821823217.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=5CD5A0D051CC551758BB6152B9852E218D0A8CE57C214AC1835BA5C969400AE0 "单击放大")/**Add Model**添加模型，支持通过服务提供商添加和手动添加。

   * 通过服务提供商添加。DevEco Code已预置主流模型服务提供商的配置信息，选择服务提供商，填写对应API Key，选择要对接的模型，点击**Confirm** 即可快速接入。
     * **Provider**：必填，服务提供商名称。
     * **API Key**：必填，模型的访问密钥，在服务提供商网站申请。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/WdxmeZesQuWZadSUpPvlhA/zh-cn_image_0000002821823213.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=2E9678DBAFCCEEBBCBD981CD39A8567D4E095D82318732EAC8F5A48E73697BDD "单击放大")


   * 手动添加。填写Provider Name、URL、Protocol、API Key、model-id、model-name后，点击**Confirm** ，模型将被添加到列表中。同时，点击**Add Model** 可添加多个model-id和model-name。
     * **Provider Name**：必填，服务提供商名称。
     * **URL**：必填，模型的访问地址。
     * **Protocol：**必填，模型的协议，协议类型包括：OpenAI Compatible、OpenAI、Anthropic。
     * **API Key**：选填，模型的访问密钥，在提供商网站申请。
     * **model-id**：必填，模型ID。
     * **model-name**：选填，模型名称。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7/v3/qeZppLchT0SolDo9vRzx_g/zh-cn_image_0000002793023266.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F3646920C9099A9AEF563D3F1A010A802169DF6EEB9311D7BCDC1149C58F221)

3. 在模型设置页展示添加成功的所有服务提供商和模型，服务提供商名称为DevEco Code的模型列表是内置模型，当前内置模型为GLM-5.1和GLM-5.3。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/0MTfsvrcRuuPY92l3HDfwQ/zh-cn_image_0000002793023268.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=6691CB7056AE422EAC827982849A9F0700944544D65A99496A195CE938C83802 "单击放大")

4. 对添加的模型进行编辑或删除。

   * 对于通过服务商添加的模型，将鼠标悬浮或者点击服务提供商时，会显示删除按钮。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/-X_hItV0RFmTMUf972I8kg/zh-cn_image_0000002792863296.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA0DAD37CB261F8BFE15C6CB2339A053C14E2DA65B3DFF1149DB207D63785124 "单击放大")

     同时，点击**Add model** 进入配置界面后，支持通过**Reset**重置API Key，方便开发者管理。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/an9zhicJT6OocQoPZFKU0A/zh-cn_image_0000002793023264.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=1BBF027F37D311A09C0FA97AB376737E85254B8BC1C522F90F19D62CB247CB42 "单击放大")
   * 对于手动添加的模型，将鼠标悬浮或者点击服务提供商和模型时，会显示编辑、删除操作按钮，支持编辑或删除服务提供商和模型，方便开发者管理。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/MFzdUvgjQwaZuuhQxcc-Qg/zh-cn_image_0000002792863298.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=B2A74502F74CE01A772305D4AB39658E7D0E9C665915CB4DC6B204FA75E8C133 "单击放大")

5. 添加完成后返回DevEco Code，在输入框的模型下拉框中选择已配置的模型，进行问答。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/-KnLz_EhRUeQ4s7o4CNEaA/zh-cn_image_0000002821823211.png?HW-CC-KV=V1&HW-CC-Date=20261209T070906Z&HW-CC-Expire=31536000000&HW-CC-Sign=0947085EDC7D7BC197ACFD24CBCD3FB9056EB9BD989B228DEBBBA674D1C716B8 "单击放大")


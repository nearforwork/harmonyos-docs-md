# 配置Models

DevEco Code支持通过服务提供商添加和手动添加第三方模型，为自定义Agent提供多样化的模型选择。

## 操作步骤

1. 可通过如下三种方式进入配置页面：

   * 点击菜单栏**File > Settings > AI > Models** （鸿蒙电脑版DevEco Code为**File > Settings > Extensions > AI > Deveco Code Setting** **> Models**）。
   * 点击DevEco Code界面的Menu中的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/PESF2J8oTH234YNPg8Vu-A/zh-cn_image_0000002793023270.png?HW-CC-KV=V1&HW-CC-Date=20261128T013712Z&HW-CC-Expire=31536000000&HW-CC-Sign=F5E46B3FB05530BA07B0D7D328354C7C7C916BA65139E55D47800274164325BE)Models卡片。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/rlgGfJ8CS5qfKNGc8LazKw/zh-cn_image_0000002821823215.png?HW-CC-KV=V1&HW-CC-Date=20261128T013712Z&HW-CC-Expire=31536000000&HW-CC-Sign=34AE0018ECFF3086702FFE59C538DA8E1018C2B8653A0D4DB57D73A502096DF3)
   * 在输入框的模型下拉框中点击**Add model** 。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/CiSduh3HSeSA5oAZ4flplQ/zh-cn_image_0000002792863308.png?HW-CC-KV=V1&HW-CC-Date=20261128T013712Z&HW-CC-Expire=31536000000&HW-CC-Sign=5CF17E6EB336F168DF72C69F80B0D2BD3D536A44FEF8613FD9806FF24443860D "点击放大")

2. 进入配置页面后，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/7-T9OveQRGqhR1aOd_NVFw/zh-cn_image_0000002821823217.png?HW-CC-KV=V1&HW-CC-Date=20261128T013712Z&HW-CC-Expire=31536000000&HW-CC-Sign=C5710C36F997773C49DB9065653962AC133A53C69B1E62E30629B468524E91D8 "点击放大")/**Add Model**添加模型，支持通过服务提供商添加和手动添加。

   * 通过服务提供商添加。DevEco Code已预置主流模型服务提供商的配置信息，选择服务提供商，填写对应API Key，选择要对接的模型，点击**Confirm** 即可快速接入。
     * **Provider**：必填，服务提供商名称。
     * **API Key**：必填，模型的访问密钥，在服务提供商网站申请。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/8pkDMkFkQ0-0ZlxByTY5iw/zh-cn_image_0000002821823213.png?HW-CC-KV=V1&HW-CC-Date=20261128T013712Z&HW-CC-Expire=31536000000&HW-CC-Sign=94FB4848E519E9002F09CD654A8732E46FEB86519678202AF68CDE4CFAC8A4C6 "点击放大")


   * 手动添加。填写Provider Name、URL、Protocol、API Key、model-id、model-name后，点击**Confirm** ，模型将被添加到列表中。同时，点击**Add Model** 可添加多个model-id和model-name。
     * **Provider Name**：必填，服务提供商名称。
     * **URL**：必填，模型的访问地址。
     * **Protocol：**必填，模型的协议，协议类型包括：OpenAI Compatible、OpenAI、Anthropic。
     * **API Key**：选填，模型的访问密钥，在提供商网站申请。
     * **model-id**：必填，模型ID。
     * **model-name**：选填，模型名称。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/NRRcw9W5S7qeJ2Ib-TDspQ/zh-cn_image_0000002793023266.png?HW-CC-KV=V1&HW-CC-Date=20261128T013712Z&HW-CC-Expire=31536000000&HW-CC-Sign=5567B19C69A8C896236A2441AFDC185C68168AEEF0A715E7B02D455A00BB8BE5)

3. 在模型设置页展示添加成功的所有服务提供商和模型，服务提供商名称为DevEco Code的模型列表是内置模型，当前内置模型为GLM-5.1和GLM-5.3。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/e6JQxbv6Sc-QUi7lgQPhag/zh-cn_image_0000002793023268.png?HW-CC-KV=V1&HW-CC-Date=20261128T013712Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF2F57FA0E00B3751BD29B764BD28971F3A72929A4140E31F042B3BC4649967D "点击放大")

4. 对添加的模型进行编辑或删除。

   * 对于通过服务商添加的模型，将鼠标悬浮或者点击服务提供商时，会显示删除按钮。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/CS9ndNXwTtOLrq2ie3oiJg/zh-cn_image_0000002792863296.png?HW-CC-KV=V1&HW-CC-Date=20261128T013712Z&HW-CC-Expire=31536000000&HW-CC-Sign=97829A602FE03F028E19A3C565696965E00835A6AA9E3ED62082966B7EECD61B "点击放大")

     同时，点击**Add model** 进入配置界面后，支持通过**Reset**重置API Key，方便开发者管理。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/ESrY0VwwT1edWiYGLbXA8w/zh-cn_image_0000002793023264.png?HW-CC-KV=V1&HW-CC-Date=20261128T013712Z&HW-CC-Expire=31536000000&HW-CC-Sign=EABF1B9C9F268DA2BEBA667CD3A2615D5F966DDB9FDB5CC0C4DCB326AA67F796 "点击放大")
   * 对于手动添加的模型，将鼠标悬浮或者点击服务提供商和模型时，会显示编辑、删除操作按钮，支持编辑或删除服务提供商和模型，方便开发者管理。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/xKPpj-TIS5Ot1NsAWyJrVw/zh-cn_image_0000002792863298.png?HW-CC-KV=V1&HW-CC-Date=20261128T013712Z&HW-CC-Expire=31536000000&HW-CC-Sign=6ACB7934670487E58EEEA673ECDDD6AA418BAC20837ED15D28838B1FEA2DBF2A "点击放大")

5. 添加完成后返回DevEco Code，在输入框的模型下拉框中选择已配置的模型，进行问答。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/Y0kGOE-aRZqZtJiQjWhCeQ/zh-cn_image_0000002821823211.png?HW-CC-KV=V1&HW-CC-Date=20261128T013712Z&HW-CC-Expire=31536000000&HW-CC-Sign=43CE2DF9620E0EF27F20BF29012549C491057B6F5F32AD5CCAC6C44AEFD76F91 "点击放大")


# 配置Models

DevEco Code支持通过服务提供商添加和手动添加第三方模型，为自定义Agent提供多样化的模型选择。

## 操作步骤

1. 可通过如下三种方式进入配置页面：

   * 点击菜单栏**File > Settings > AI > Models** （鸿蒙电脑版DevEco Code为**File > Settings > Extensions > AI > Deveco Code Setting** **> Models**）。
   * 点击DevEco Code界面的Menu中的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/T1NPyRMgS-mwZIJEAqiktg/zh-cn_image_0000002810431176.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=8AA41523D19CE994E1233F4049CEA2A8BA31C57E33436DD76F9EFB3135EBB6FF)Models卡片。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/V1pcUsESSgWywpVBH9DEJA/zh-cn_image_0000002838711095.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=57CFF67197390A77EE0936299E936BA2755821DBB383F438200BD10A0DE48F8B)
   * 在输入框的模型下拉框中点击**Add model** 。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/swKo2qjbRFuLfOI7zLijYQ/zh-cn_image_0000002838591083.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C9DF3B317CA580DB743AD6619BA3480B65C79987C400490AA9EFAA4B4B66917 "单击放大")

2. 进入配置页面后，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/3To_UIIqSDWIy9AwrNujrQ/zh-cn_image_0000002838711099.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=840E4A011CE8295025FBD27414A9A865B5162385300D7DC19B4FBBC7E8AC19CA "单击放大")/**Add Model**添加模型，支持通过服务提供商添加和手动添加。

   * 通过服务提供商添加。DevEco Code已预置主流模型服务提供商的配置信息，选择服务提供商，填写对应API Key，选择要对接的模型，点击**Confirm** 即可快速接入。
     * **Provider**：必填，服务提供商名称。
     * **API Key**：必填，模型的访问密钥，在服务提供商网站申请。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/mb0WCewdQ8Kec73sdhQ5NQ/zh-cn_image_0000002810431172.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=E890A492EEBEA9ABFA24EA56FAC56BADC6ED71E67D8340315B0F7815FD74F9C2 "单击放大")


   * 手动添加。填写Provider Name、URL、Protocol、API Key、model-id、model-name后，点击**Confirm** ，模型将被添加到列表中。同时，点击**Add Model** 可添加多个model-id和model-name。
     * **Provider Name**：必填，服务提供商名称。
     * **URL**：必填，模型的访问地址。
     * **Protocol：**必填，模型的协议，协议类型包括：OpenAI Compatible、OpenAI、Anthropic。
     * **API Key**：选填，模型的访问密钥，在提供商网站申请。
     * **model-id**：必填，模型ID。
     * **model-name**：选填，模型名称。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/UENfdVLXTE-a7P2xlET4UA/zh-cn_image_0000002838591077.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=65BBD0C9DABD2D2FF0761336B82A0C3C9EBCCC2FE4E1A81644FA5125C616203E)

3. 在模型设置页展示添加成功的所有服务提供商和模型，服务提供商名称为DevEco Code的模型列表是内置模型。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/bZnzvB-xS1SaikapGw9fEA/zh-cn_image_0000002810591166.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=33874C5584D0DB70382B486914D6F77A0E26CE47A9CBA04B919EF61AF5CEDADC "单击放大")

4. 对添加的模型进行编辑或删除。

   * 对于通过服务商添加的模型，将鼠标悬浮或者点击服务提供商时，会显示删除按钮。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/jg_JaSJaQauOYjlSMkIarA/zh-cn_image_0000002838591079.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=D748C7FE0F4968DB1410F30DD85EB5E735BE4E43A9D58A15D75AA6C2B8FCA000 "单击放大")

     同时，点击**Add model** 进入配置界面后，支持通过**Reset**重置API Key，方便开发者管理。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/wPA1TMvRQ06jibpFcqtSfw/zh-cn_image_0000002810591168.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=F8770CF0125E5782A1BDE7553B9F5D9E8B470361BDDEE233D01550FAD0584A6E "单击放大")
   * 对于手动添加的模型，将鼠标悬浮或者点击服务提供商和模型时，会显示编辑、删除操作按钮，支持编辑或删除服务提供商和模型，方便开发者管理。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/TYyl8f7iRNWn1whEkjCgtA/zh-cn_image_0000002810431168.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=CB50A013FF00019C517FBC9B43158F7CFC664C9CDC7AE5973095041AF22E7B5D "单击放大")

5. 添加完成后返回DevEco Code，在输入框的模型下拉框中选择已配置的模型，进行问答。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/MS9SQiJbTV28BFm5c9OxRQ/zh-cn_image_0000002838711093.png?HW-CC-KV=V1&HW-CC-Date=20261219T031107Z&HW-CC-Expire=31536000000&HW-CC-Sign=8CA4494C0410E4AA2B229B53BE9D8589D550B35FDC18DED93DD5E8C6F3B66A6E "单击放大")


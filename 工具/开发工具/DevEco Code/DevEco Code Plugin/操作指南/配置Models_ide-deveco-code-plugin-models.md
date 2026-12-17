# 配置Models

DevEco Code支持通过服务提供商添加和手动添加第三方模型，为自定义Agent提供多样化的模型选择。

## 操作步骤

1. 可通过如下三种方式进入配置页面：

   * 点击菜单栏**File > Settings > AI > Models** （鸿蒙电脑版DevEco Code为**File > Settings > Extensions > AI > Deveco Code Setting** **> Models**）。
   * 点击DevEco Code界面的Menu中的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/0LEMa-8GQWaMxziSEXF3Ew/zh-cn_image_0000002793023270.png?HW-CC-KV=V1&HW-CC-Date=20261217T034408Z&HW-CC-Expire=31536000000&HW-CC-Sign=985F94BFA99EB12CA64A2188133F81BAEC6C0006BF25336BB4EDBD4031EC7ECF)Models卡片。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/j8UbVyMjRU25dzbTKkSCyg/zh-cn_image_0000002821823215.png?HW-CC-KV=V1&HW-CC-Date=20261217T034408Z&HW-CC-Expire=31536000000&HW-CC-Sign=F1D2ED5B42595EF6B11AFCB0720BE627206D355456A54F93DAED86DC65462CEB)
   * 在输入框的模型下拉框中点击**Add model** 。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/4XFz8OghQ_yqZRiUZzJSew/zh-cn_image_0000002792863308.png?HW-CC-KV=V1&HW-CC-Date=20261217T034408Z&HW-CC-Expire=31536000000&HW-CC-Sign=E20FE4025D8F548A8D3C23044FD27C480DC6B6DDAC6E54FAF000FB914A86396F "单击放大")

2. 进入配置页面后，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/CMBIGkrHQVa267PVdG_uEg/zh-cn_image_0000002821823217.png?HW-CC-KV=V1&HW-CC-Date=20261217T034408Z&HW-CC-Expire=31536000000&HW-CC-Sign=5228ED5DC7BC18FF7F9688D4D4A429450B989EC473F5BCDFFD379505ACFC90BA "单击放大")/**Add Model**添加模型，支持通过服务提供商添加和手动添加。

   * 通过服务提供商添加。DevEco Code已预置主流模型服务提供商的配置信息，选择服务提供商，填写对应API Key，选择要对接的模型，点击**Confirm** 即可快速接入。
     * **Provider**：必填，服务提供商名称。
     * **API Key**：必填，模型的访问密钥，在服务提供商网站申请。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/MXhW_JG4QDmKSP8pI3nAeA/zh-cn_image_0000002821823213.png?HW-CC-KV=V1&HW-CC-Date=20261217T034408Z&HW-CC-Expire=31536000000&HW-CC-Sign=83A3D55B9CBFD18629BB450BF10C9355958C837E528727E8B92D67589ED253AB "单击放大")


   * 手动添加。填写Provider Name、URL、Protocol、API Key、model-id、model-name后，点击**Confirm** ，模型将被添加到列表中。同时，点击**Add Model** 可添加多个model-id和model-name。
     * **Provider Name**：必填，服务提供商名称。
     * **URL**：必填，模型的访问地址。
     * **Protocol：**必填，模型的协议，协议类型包括：OpenAI Compatible、OpenAI、Anthropic。
     * **API Key**：选填，模型的访问密钥，在提供商网站申请。
     * **model-id**：必填，模型ID。
     * **model-name**：选填，模型名称。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/A-_6ncLRSaSPT6EIMBmILA/zh-cn_image_0000002793023266.png?HW-CC-KV=V1&HW-CC-Date=20261217T034408Z&HW-CC-Expire=31536000000&HW-CC-Sign=814C7DBA6615B372AC72B3D13EBC308C86A08B037CD8EABD203DC3CD3DE21EF0)

3. 在模型设置页展示添加成功的所有服务提供商和模型，服务提供商名称为DevEco Code的模型列表是内置模型，当前内置模型为GLM-5.1和GLM-5.3。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/ZPanzaYIR0erJA6zwv2wbA/zh-cn_image_0000002793023268.png?HW-CC-KV=V1&HW-CC-Date=20261217T034408Z&HW-CC-Expire=31536000000&HW-CC-Sign=A532738F073982182688D87192C1A0D4296CB4878E7D0E17D069B4EB66E80389 "单击放大")

4. 对添加的模型进行编辑或删除。

   * 对于通过服务商添加的模型，将鼠标悬浮或者点击服务提供商时，会显示删除按钮。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/6So-YfWATuSN1R0b1Jra2A/zh-cn_image_0000002792863296.png?HW-CC-KV=V1&HW-CC-Date=20261217T034408Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F1CB744F7454B3A0DCA693A0A91A9DFA1396C4ACF83699AE2CDA025A145963E "单击放大")

     同时，点击**Add model** 进入配置界面后，支持通过**Reset**重置API Key，方便开发者管理。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/tIEWNNVzTZ2vsR07XIXnow/zh-cn_image_0000002793023264.png?HW-CC-KV=V1&HW-CC-Date=20261217T034408Z&HW-CC-Expire=31536000000&HW-CC-Sign=DBB9881BE67359AC8B95F484D7B663ADC7D2A5E1BB647C3EC8A1FD261640FF8B "单击放大")
   * 对于手动添加的模型，将鼠标悬浮或者点击服务提供商和模型时，会显示编辑、删除操作按钮，支持编辑或删除服务提供商和模型，方便开发者管理。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/yaPVEL0aRTeNPFyB292WBg/zh-cn_image_0000002792863298.png?HW-CC-KV=V1&HW-CC-Date=20261217T034408Z&HW-CC-Expire=31536000000&HW-CC-Sign=01AA4D1ABBBFBFA03D72864695547793BC2EEF12A0275711152E72BACDAB38FC "单击放大")

5. 添加完成后返回DevEco Code，在输入框的模型下拉框中选择已配置的模型，进行问答。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/NKiZJDV6RPOTaIGZqAHfvA/zh-cn_image_0000002821823211.png?HW-CC-KV=V1&HW-CC-Date=20261217T034408Z&HW-CC-Expire=31536000000&HW-CC-Sign=D62D0FD98EBAF774D97012290E53D1C583B4103B1DC5E0D8BA83B18B64329028 "单击放大")


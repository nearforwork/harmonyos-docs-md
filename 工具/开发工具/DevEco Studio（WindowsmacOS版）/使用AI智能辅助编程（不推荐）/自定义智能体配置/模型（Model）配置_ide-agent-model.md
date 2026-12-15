# 模型（Model）配置

CodeGenie支持通过Gemini-API和OpenAI-API协议接入第三方模型，为自定义Agent提供多样化的模型选择。

从DevEco Studio 6.0.1 Beta1开始，CodeGenie支持通过OpenAI-API协议接入第三方模型。

从DevEco Studio 6.0.2 Beta1开始，CodeGenie支持通过Gemini-API协议接入第三方模型，以及新增Built-in Models内置模型。

从DevEco Studio 6.0.2 Release（6.0.2.646）开始， 支持通过服务提供商接入三方模型，URL接入时支持使用Ollama协议的三方模型。

## 操作步骤

1. 点击界面右上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/qt6t_fhbSYWmoIGYah7ceg/zh-cn_image_0000002792863202.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=7CB799815FEC869AB07BF0853B4D3ACB6B9D2CA2EF52B4740393F06CDFECBC0D "单击放大")按钮，或者点击界面右上方**Settings** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/oMaYPDJpRN-ApnnF3yywpQ/zh-cn_image_0000002792863214.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=77566FA1D0953C303CA5ADA00278BC8BAC871EB6B0B8F442CD36DF32EF19765D)按钮，选择**Model**，进入配置页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/TNzK8RAjS9OpAvUQAAE5ig/zh-cn_image_0000002792863208.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=C88F24E73F00AE722597F6DBD72A567FC9DB68D0BA55184C6F82DC067D1D4951 "单击放大")

2. 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/bIIiwAW6T8qaFB6gntNhzQ/zh-cn_image_0000002821743123.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=1905FB3910473B6A2D446DF217CE4BBEAE4FB9C6CA0DDCDF17B6690BFBC1B97E "单击放大")按钮添加模型，当前支持通过Service Provider（服务提供商）和URL两种方式添加，推荐使用Service Provider方式。

   * 通过服务提供商添加。CodeGenie已预置主流模型服务商的配置信息，填写API Key即可快速接入。

     填写**Name** 、**Provider** 、**API Key** 、**Model** 字段后，点击**Add** ，校验成功后模型将被添加到列表中。
     * **Name**：模型名称。
     * **Provider**：模型的提供商，可选项包括OpenAI、Gemini、DeepSeek、Alibaba Cloud、Z.ai。
     * **API Key**：模型的访问密钥，在提供商网站申请。
     * **Model**：模型的标识。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/U31ceOayQoqVECzIbL8OJA/zh-cn_image_0000002821743115.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=76C60341ED087060EF5B8693968A3770E9EE57061945159E8513BDA3EC00CE60 "单击放大")

     不同Service Provider的API Key和支持的模型如下：

     |Provider|API Key获取地址|Model示例|
     |:------------|:-----------------------------------|:---------------------------------------------------------------------|
     |OpenAI|https://platform.openai.com/api-keys|gpt-5.3-codex、gpt-5.4、gpt-5.5、gpt-5.6|
     |Gemini|https://aistudio.google.com/apikey|gemini-3-pro-preview、gemini-3-flash-preview、gemini-3-pro-image-preview|
     |DeepSeek|https://platform.deepseek.com|deepseek-v4-pro|
     |Alibaba Cloud|https://dashscope.console.aliyun.com|qwen3-coder-plus|
     |Z.ai|https://open.bigmodel.cn|glm-5|


   * 通过URL添加。

     填写**Name** 、**Protocol** 、**Url** 、**API Key** 、**Model** 字段后，点击**Add** ，校验成功后模型将被添加到列表中。
     * **Name**：模型名称。
     * **Url**：模型的访问地址。
     * **Protocol**：模型的协议，可选项包括OpenAI、Gemini、Ollama。
     * **API Key**：模型的访问密钥，在提供商网站申请。
     * **Model**：模型的标识。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/C_IXwlYiRvCGW9eFeMAunA/zh-cn_image_0000002792863206.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D8C585990F5E5710487E6292C0AFA179E261836944BC49AADE8B8B99CCE734F "单击放大")
     > 说明
     >
     > 配置说明、URL配置示例等内容请参考[通过URL添加模型](#section1684210554158)。

3. 在**All Models**下展示所有添加成功的模型，Built-in Models为内置模型，Custom Models为三方模型（自定义模型）。将鼠标悬浮在三方模型上会显示两个操作按钮：编辑、删除，方便开发者管理三方模型。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/rtNoCE2MS0uhsvduJDnqQA/zh-cn_image_0000002821743117.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D59A7110DE9D33625AC1741418BB4E7BB046B89FA70DDE54F0C709B0D4DEE83)

## 附录

### 通过URL添加模型

**约束与限制**

* 暂不支持开启深度思考（Deep Thinking）功能和多模态图片处理功能。

**配置说明**

* 代理配置：为了避免代理问题造成的请求超时，将内网模型服务域名添加到[HTTP代理的No proxy for](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-environment-config#section10369436568)中。
* URL：填写URL时，若URL中包含"/chat/completions"后缀，请删除该部分，CodeGenie在请求时会自动拼接。示例如下：
  * 原URL： https://api.deepseek.com/chat/completions
  * 填写为： https://api.deepseek.com
* API Key：填写模型的访问密钥时不需要添加"Bearer"前缀。示例如下：
  * 原API Key：Bearer sk-f9e98c******8
  * 填写为：sk-f9e98c******8

**配置示例**

* 添加本地Ollama部署的模型 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/P7pmgT5yR223_xGLNH74YQ/zh-cn_image_0000002792863210.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=4007B0AEA479F0D8106C8147C376D30BE97CCFE2C3700B3CB725586232504174)


* 添加DeepSeek模型（OpenAI协议） ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/sLrpT6k7S9SlIaR6dkNslw/zh-cn_image_0000002821743121.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=737AE5223575BB0E85F3847E87E8406239280BCD08A22DBB3EC409C474C9F372)


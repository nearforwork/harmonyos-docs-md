# 模型（Model）配置

CodeGenie支持通过Gemini-API和OpenAI-API协议接入第三方模型，为自定义Agent提供多样化的模型选择。

从DevEco Studio 6.0.1 Beta1开始，CodeGenie支持通过OpenAI-API协议接入第三方模型。

从DevEco Studio 6.0.2 Beta1开始，CodeGenie支持通过Gemini-API协议接入第三方模型，以及新增Built-in Models内置模型。

从DevEco Studio 6.0.2 Release（6.0.2.646）开始， 支持通过服务提供商接入三方模型，URL接入时支持使用Ollama协议的三方模型。

## 操作步骤

1. 点击界面右上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/rhPyBfSiS-qKJK5bU8xKJA/zh-cn_image_0000002792863202.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=D98F41DFC930976E0B2CAD067C791513C4D099A3F9E642132E7FB4821D331491 "单击放大")按钮，或者点击界面右上方**Settings** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/B9wghg9XQHSdqpCnvaWsxg/zh-cn_image_0000002792863214.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=4EA0881204DD1E0C67D0D510D3F191007808CCFF79CDFA9631D998527AD7BF21)按钮，选择**Model**，进入配置页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/aqF3u47KSJqO-hX54KlDQw/zh-cn_image_0000002792863208.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=5AA1CE7EC29831D4E9AC2599DA38D2CA35BF22BCCA90D28454AD32CD48E615BA "单击放大")

2. 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/sKT12c0sT4-buZn3Qd2xeA/zh-cn_image_0000002821743123.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=FBE439AED196C532975F17ED10907E54ED488B7A1BEAFB6CBE76DEDE144D0ED1 "单击放大")按钮添加模型，当前支持通过Service Provider（服务提供商）和URL两种方式添加，推荐使用Service Provider方式。

   * 通过服务提供商添加。CodeGenie已预置主流模型服务商的配置信息，填写API Key即可快速接入。

     填写**Name** 、**Provider** 、**API Key** 、**Model** 字段后，点击**Add** ，校验成功后模型将被添加到列表中。
     * **Name**：模型名称。
     * **Provider**：模型的提供商，可选项包括OpenAI、Gemini、DeepSeek、Alibaba Cloud、Z.ai。
     * **API Key**：模型的访问密钥，在提供商网站申请。
     * **Model**：模型的标识。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/eMLMpsBZQYOQOJF7q2mCRQ/zh-cn_image_0000002821743115.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=612FF440A71C97193E2F872F5720ADB3E5CCBDC231AFF17062212B20F8BAAF51 "单击放大")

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

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/MB-WJNbtTdq3T4yGNuF3Jg/zh-cn_image_0000002792863206.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=659BAD0C4A93207D5B110114AE4B3B23BFE06BE9B792D9CADF70F37FE2E5F25B "单击放大")
     > 说明
     >
     > 配置说明、URL配置示例等内容请参考[通过URL添加模型](#section1684210554158)。

3. 在**All Models**下展示所有添加成功的模型，Built-in Models为内置模型，Custom Models为三方模型（自定义模型）。将鼠标悬浮在三方模型上会显示两个操作按钮：编辑、删除，方便开发者管理三方模型。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/_zx89vj9SfuqfxVz8tUmsQ/zh-cn_image_0000002821743117.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=1FC24B464ED457A7A8E1C05C42295C0D6C4F699692593EAA96F2A3F80A823075)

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

* 添加本地Ollama部署的模型 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/9v7DgALlQgSq5p528t-3yQ/zh-cn_image_0000002792863210.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=DE7E48806E81D7FC3A15F1669246A69D0E18959C1123BE6D295622967D000228)


* 添加DeepSeek模型（OpenAI协议） ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/-X2igxmbSMaG_itpjl4Bsw/zh-cn_image_0000002821743121.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=994D84DFDB26A8D20299CD702F7BBACB14E95E7BD620E88B0162CD2797BEDD2A)


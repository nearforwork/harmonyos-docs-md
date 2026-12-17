# 模型（Model）配置

CodeGenie支持通过Gemini-API和OpenAI-API协议接入第三方模型，为自定义Agent提供多样化的模型选择。

从DevEco Studio 6.0.1 Beta1开始，CodeGenie支持通过OpenAI-API协议接入第三方模型。

从DevEco Studio 6.0.2 Beta1开始，CodeGenie支持通过Gemini-API协议接入第三方模型，以及新增Built-in Models内置模型。

从DevEco Studio 6.0.2 Release（6.0.2.646）开始， 支持通过服务提供商接入三方模型，URL接入时支持使用Ollama协议的三方模型。

## 操作步骤

1. 点击界面右上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/fsHlmz2_QKiztCN2WxkFeg/zh-cn_image_0000002792863202.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E001A0A0F9B5E3BDFF7DE03197009DD7DB79D212F048AF6683A6CB33D658811 "单击放大")按钮，或者点击界面右上方**Settings** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/z39FKxYsSG-_gi7TRWyrjQ/zh-cn_image_0000002792863214.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=7079B93D88629962C58B591BA2F9D12ED2F7B5C7D47F31A34BDFF395D797E268)按钮，选择**Model**，进入配置页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/Pu4nuLgBTdWo07z1fUgqng/zh-cn_image_0000002792863208.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=BABB56AA488063661DD29C80A81E509B2C749BC54541EE3C08B5D0B50FDB4E28 "单击放大")

2. 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/C6iPY89XQXO_xkDWKix_XA/zh-cn_image_0000002821743123.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=F810E60F1864D15A756FABC172243C5F2B74DF49B2362C4A05374A7FD5044877 "单击放大")按钮添加模型，当前支持通过Service Provider（服务提供商）和URL两种方式添加，推荐使用Service Provider方式。

   * 通过服务提供商添加。CodeGenie已预置主流模型服务商的配置信息，填写API Key即可快速接入。

     填写**Name** 、**Provider** 、**API Key** 、**Model** 字段后，点击**Add** ，校验成功后模型将被添加到列表中。
     * **Name**：模型名称。
     * **Provider**：模型的提供商，可选项包括OpenAI、Gemini、DeepSeek、Alibaba Cloud、Z.ai。
     * **API Key**：模型的访问密钥，在提供商网站申请。
     * **Model**：模型的标识。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/Ya7XRsDhSjOvkcaM4svQmA/zh-cn_image_0000002821743115.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=348B33B0F1C95C17EDDBE7DEEA6241B9B20ACDAAE864F95503F0A4CF09A46AC6 "单击放大")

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

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/uRdOCz7aQ1G-V3NmIagiLw/zh-cn_image_0000002792863206.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=68C361798B6EF33085F6CA5285A40986874B3A99BA1517049EEE7E8A17C7973A "单击放大")
     > 说明
     >
     > 配置说明、URL配置示例等内容请参考[通过URL添加模型](#section1684210554158)。

3. 在**All Models**下展示所有添加成功的模型，Built-in Models为内置模型，Custom Models为三方模型（自定义模型）。将鼠标悬浮在三方模型上会显示两个操作按钮：编辑、删除，方便开发者管理三方模型。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/Vy8DrWJxT2ufoGNkFQW7pw/zh-cn_image_0000002821743117.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=E2ED732B9902991A25CA5C8FC2317C071D2CDE2D0BA5746CD3F99BBE5D880E33)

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

* 添加本地Ollama部署的模型 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/cOvf9TPbQk6zXeQ2WTwJvQ/zh-cn_image_0000002792863210.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=111A712C2EC7CF5B3DEC3E3EFC6486C938845E03303F96DBC10C7981BF51DFCA)


* 添加DeepSeek模型（OpenAI协议） ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/UuP8WyIHQ7mP267wP5WBLQ/zh-cn_image_0000002821743121.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=48BB6E32DE351ABA88B58B939F8E806033B66DB25D6016CB4CF1637E78D009BF)


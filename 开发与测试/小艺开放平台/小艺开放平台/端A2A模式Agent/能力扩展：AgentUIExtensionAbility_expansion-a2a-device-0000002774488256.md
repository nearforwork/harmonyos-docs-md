# 能力扩展：AgentUIExtensionAbility

通过上述文档我们已经完成端侧Agnet开发和端侧A2A真机测试的"AI 冰箱管家"实践案例，现在重点介绍AgentUIExtensionAbility的作用、开发流程、端A2A关联方式及真机调测方法。

**AgentUIExtensionAbility能力介绍**

AgentUIExtensionAbility是HarmonyOS提供的带界面Agent扩展能力，可用于承载Agent的原生ArkUI交互界面。

开发者可以在现有端侧Agent基础上，通过AgentUIExtensionAbility为Agent增加可视化交互能力，使用户在与小艺交互过程中，能够查看应用业务数据，并通过图形界面完成操作。相比仅通过文字返回执行结果，带界面的Agent能够提供更丰富的信息展示与交互体验。

**主要能力包括：**

* 原生界面展示：通过ArkUI实现与应用业务相关的可视化界面。
* 业务数据展示：展示Agent查询到的应用数据，例如食材库存、临期食材及推荐食谱。
* 界面交互操作：支持通过按钮、列表等组件触发应用业务操作。
* 端Agent协同：结合已有AgentExtensionAbility，实现任务执行结果与UI展示的协同。

以"AI 冰箱管家"为例，用户向小艺发出"查看我的冰箱"指令后，可在支持的交互容器中展示冰箱库存界面，包括食材名称、数量、储存位置、购买日期、到期日期等信息。

**实现原理：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/HMk4hvXqSyKXrM5EsEJ32Q/zh-cn_image_0000002803808379.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=721D38D7C2018D95FDA79F78BF107B4A8509A7B8E4BAB37675B6D5CD85BDBA06 "点击放大")

|**模块**|**主要职责**|
|:----------------------|:----------------------------------|
|AgentExtensionAbility|接收小艺端 A2A 请求、识别意图、调用业务工具、返回任务结果|
|AgentUIExtensionAbility|提供智能体 UI 扩展入口，管理智能体 UI 扩展的生命周期及界面会话|
|ArkUI 页面|开发者自定义的 ArkUI 页面，负责数据展示和界面交互|
|业务服务层|执行食材查询、更新、删除、食谱推荐等操作|
|本地数据库|持久化存储应用业务数据|

> 注意
>
> ArkUI页面文件由开发者自行实现，例如本案例中的FridgeAgentUI.ets，属于自定义页面文件名，并非我们官方提供的固定组件。

## **开发准备**

在开始开发前，应具备以下环境和条件：

|**准备项**|**要求**|
|:------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------|
|开发工具|DevEco Studio|
|开发语言|ArkTS|
|UI 框架|ArkUI|
|HarmonyOS SDK|使用包含 [A2A (A2A协议)](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/hmaf-a2a-protocol)、AgentUIExtensionAbility 的适配版本（API version 26及以上）|
|现有应用|已实现基本业务功能的HarmonyOS应用|
|端 Agent|已通过AgentExtensionAbility实现端A2A接入|
|测试设备|支持对应Agent UI能力的HarmonyOS真机|

### **SDK支持情况**

在DevEco Studio中检查项目使用的SDK版本，支持A2A (A2A协议)、AgentUIExtensionAbility（API version 26及以上）。

### **检查现有端侧Agent**

**确认现有工程已经具备：**

1. AgentExtensionAbility扩展入口。

2. 正常运行的端A2A请求处理逻辑。

3. 已注册的扩展组件配置。

4. 可被Agent调用的业务服务。

5. 已完成的小艺开放平台基础关联。

## **创建AgentUIExtensionAbility扩展组件**

### **AgentUIExtensionAbility生命周期与页面加载**

为了理解Agent UI的运行机制，需要先了解HarmonyOS UI扩展组件的生命周期。

华为官方[AgentUIExtensionAbility](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/js-apis-agent-agentuiextensionability)、[UIExtensionAbility](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/js-apis-app-ability-uiextensionability)、[UIExtensionContentSession](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/js-apis-app-ability-uiextensioncontentsession)文档提供了UI扩展组件加载ArkUI页面的方法。

其中，onSessionCreate() 用于接收UI会话对象，loadContent() 用于将指定ArkUI页面加载到UI扩展窗口。

### **接入AgentUIExtensionAbility组件**

在现有HarmonyOS工程中新增Agent UI扩展入口文件。也可在DevEco Studio中通过【New】→【Extension Ability】→【AgentUI】创建。（这里的文件名和目录结构由开发者自行设置）

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/mtve-b8dTOOfEIhuIb7-dQ/zh-cn_image_0000002803649033.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=69ED6A8D178EC435FB546CD39B15AC5421E4656A8C4C0D6FB8D86B04F6776E65 "点击放大")

AgentUIExtAbility.ets 需要继承SDK提供的AgentUIExtensionAbility，并按照对应API实现UI扩展生命周期且通用UI扩展会话提供了loadContent()页面加载方法。

**重点关注：**

* UI扩展创建与销毁
* UI会话建立
* ArkUI页面加载
* 任务相关参数接收
* 异常处理及资源释放

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/ilYMv3HJTBiK5F9ng6LRjQ/zh-cn_image_0000002803810437.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=324EDE285A0BDF77C7E0572D3881E9D4B87776CE91A9218C46D4ECC6E1DAD2F2 "点击放大")

代码解读：

* 导入SDK能力

|**导入对象**|**作用**|
|:------------------------|:----------------------|
|AbilityConstant|提供Ability生命周期启动参数类型|
|AgentUIExtensionAbility|带界面智能体扩展的基础类|
|UIExtensionContentSession|UI扩展会话对象，负责加载页面等操作|
|Want|HarmonyOS组件之间传递目标及参数的对象|
|BusinessError|用于读取错误码及错误消息|
|hilog|HarmonyOS系统日志接口|

* session.loadContent()：加载ArkUI页面。该方法是将FridgeAgentUI.ets加载至当前UI扩展会话。

## **注册AgentUIExtensionAbility组件**

打开entry/src/main/module.json5，找到extensionAbilities配置数组，在保留现有端Agent注册的基础上，新增Agent UI的注册。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/wNMusMkySB6UVtzYvSs8dg/zh-cn_image_0000002803810607.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=0727376F2CAA14DF50F4A08CB5240C4AF25CC507223AECAFC90C5C5DCFB40A71 "点击放大")

配置时需要核对：

* 扩展组件名称与实际文件路径。
* SDK对ExtensionAbility类型的要求。
* 对应页面与资源配置。
* 与现有端Agent的关联方式。

> 注意
>
> 两者关系：module.json5注册该Ability并对外暴露，小艺请求UI卡片时拉起该Ability，由AgentUIExtAbility的onSessionCreate加载对应页面并渲染卡片内容。

## **开发ArkUI界面**

完成Agent UI扩展组件创建后，需要使用ArkUI开发实际展示的业务页面。本案例创建自定义页面：entry/src/main/ets/pages/FridgeAgentUI.ets

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/2_oU1p4LTHy86605rIUKwg/zh-cn_image_0000002803650941.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=197588765F882E8880047C2C0288AAEE55BBEBE6E3B5D0644498E36151957172 "点击放大")

本案例设计三个业务视图：

|**展示类型**|**展示内容**|**交互能力**|
|:-------|:------------------------|:--------|
|食材库存|食材名称、分类、数量、储存位置、购买日期、到期日期|查看详情、刷新库存|
|临期食材|临期食材、剩余保质期、当前库存|查看食材|
|食谱推荐|推荐菜品、所需食材、库存匹配情况、制作步骤|查看食谱详情|

页面创建完成后，需要通过session.loadContent()方法加载至UI扩展会话。

## **端Agent与Agent UI关联，通过Ark UI展示对应界面**

整体链路：端Agent通过A2A任务产出物描述需要展示的UI，小艺宿主负责加载UI扩展，UI扩展再将业务参数交给ArkUI页面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/umdzWmYOSpKRt_fK8ZAFXw/zh-cn_image_0000002803810891.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=D35AB1C3063E832B63B91B9BC396F0EE40341200AC4B435EE82D9B1A7BBE28E4 "点击放大")

案例工程文件信息（详见附录）：

|**文件**|**核心职责**|
|:------------------------------|:---------------------------|
|FridgeAgentExtensionAbility.ets|接收小艺A2A请求、执行任务、生成并返回UI卡片|
|FridgeAgentUIExtAbility.ets|接收小艺传入的卡片参数、创建UI会话、加载ArkUI页面|
|FridgeAgentUI.ets|获取业务参数、查询真实食材数据、绘制卡片并处理用户交互|

* FridgeAgentExtensionAbility.ets
* 在端Agent中定义UI卡片目标
* 首先，在端Agent文件中定义需要启动的UI扩展组件信息，作用于建立UI卡片与目标ExtensionAbility的定位关系。
* 当前工程的代码是：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/v6eUSme_QHupCRgn1KPlgA/zh-cn_image_0000002774491222.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=FA46C44C1DB07DFA5D61ADC59C48A0D1394B1654F5FB420364870E7EAA6FE1FC)

|**常量**|**对应位置**|**要求**|
|:--------------------|:-------------------------------|:------------|
|APP_BUNDLE_NAME|AppScope/app.json5 中的 bundleName|与实际安装应用一致|
|APP_MODULE_NAME|module.json5 中的模块名称|与目标UI扩展所在模块一致|
|AGENT_UI_ABILITY_NAME|module.json5 中的 UI 扩展 name|必须准确匹配|

> 注意
>
> AGENT_UI_ABILITY_NAME必须与module.json5中实际注册的UI扩展名称一致。如果后续修改应用包名，也需要同步检查APP_BUNDLE_NAME。

* 执行任务并确定需要展示的 UI 视图
* 沿用之前的端A2A Server接收用户任务，收到任务后，端Agent读取用户指令：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/WUTFT98kRGu-NJBFoRSldQ/zh-cn_image_0000002774491242.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=863D490EDC2BD44A05830EB52FE3E328BDFDC67EC766DA2E14EA9124D9807FEB "点击放大")

* 随后调用：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/YBt2KNGETHmbRuZR5fV2ZQ/zh-cn_image_0000002774820922.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=CC6B4E1635759B77197D4724CA90688AF1981EDC33A7EAF8791764BA95229873 "点击放大")

* 业务执行完成后，通过resolveCardVide()确定展示哪个卡片。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5/v3/RlW2lUFXSMW971U0Tf_P0Q/zh-cn_image_0000002803980887.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=D50CA12BD5BDE3EC40D3D4BBF49FE999C1C4B15265ACFAD4A15FA0D63FAE5162 "点击放大")

* 本案例目前定义了三种UI视图：

|**Agent 调用的工具**|**UI 视图**|**页面内容**|
|:----------------------------|:--------|:-------|
|getFoods|all|全部食材|
|addFood、updateFood、removeFood|all|更新后的库存|
|getExpiringFoods|expiring|临期食材|
|recommendRecipes|recipes|食谱推荐|

* 例如：如果Agent的执行日志中包含all工具，则返回全部食材视图。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/3gI7GPdqQbuioeEBqrgw3w/zh-cn_image_0000002774981552.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=2ED07CFF224576D167BBDD73E90049B29E6883C7DBD0FB53B30C4DF27A69B412 "点击放大")

* 构造传递给Agent UI的业务参数。
* 确定视图后，通过项目自定义completeWithCard()用于封装并提交卡片产出物。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/2nKfmxeoR42EZgD5P_4qPQ/zh-cn_image_0000002803981393.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=35E0F36BE514DBF01DCE61A7BEE17E28479AA59FE8A879DDD40263C6D23F3951 "点击放大")

* 例如用户输入："根据冰箱食材推荐两道菜。"


* 此时业务参数可以是：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/3a1eekJATmC4xthAHIeGQA/zh-cn_image_0000002774821800.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=868949E32F96E27DEC99C022F8FBD5F067053D6A26C1BBBB00040A3731A0939D "点击放大")

* 上述三个字段的作用：

- view：指定要显示的业务界面。

- query：保留用户原始请求，供页面执行相关查询。

- requestedAt：记录任务请求时间。

* 构造UIExtensionCard，指定UI扩展组件

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/1_Uj-EVpTfOHwRrFEOlYLA/zh-cn_image_0000002804147395.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=FC87E1B368C3B1109C232DD4BC16472573B114E7961D20235A0D239EF5150564 "点击放大")
> 注意
>
> 这是关联端Agent与Agent UI的核心步骤，定位UI扩展 + 携带业务上下文。

|字段|当前项目中的具体作用|
|:----------|:----------------------------|
|cardId|为每张卡片生成唯一标识|
|bundleName|指定目标应用包名|
|moduleName|指定目标应用模块|
|abilityName|指定AgentUIExtensionAbility扩展组件|
|payload|传递的业务参数|
|dimension|声明卡片尺寸，当前为2x4|
|encrypted|加密状态声明，当前设置为false|
|summary|根据业务场景设置卡片摘要|

* 这里尤其需要关注：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/OPhY-iW-Rs60uoy86aoINg/zh-cn_image_0000002774827924.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=41D378DDEAD8B24293F3D7CE7EE6FABD9F30B5F7B99F7D3BDB4B9EDE828E242E "点击放大")

* 第一行告诉小艺卡片关联哪个UI扩展组件。
* 第二行携带这次应该展示哪种业务视图和用户查询内容。
* 例如：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/DpvERAZPQ2WXWwnUB-8BkQ/zh-cn_image_0000002804147663.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=319DE9311ECCC1AC4CF71784FA911945C18D19D27F451BBCEF430728E18A931B "点击放大")

* 通过TaskArtifactParam返回卡片信息
* 构造完UIExtensionCard后，将其封装为端A2A的任务产出物。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/9tkGDOv2S-euQ0g5lR0xWw/zh-cn_image_0000002774988414.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=71735E59C0AFEBFCF2F7ADE9A5AE255610001BC3810954CB8B4BC2D0DAAAE12E "点击放大")

* [TaskArtifactParam](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/hmaf-a2a-protocol) 来自：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/kGYHdFZ4QvC1r-PYpEB9Ag/zh-cn_image_0000002774988722.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=0A0596B3F5F0EC2BECB418D1C0A390BF65FCE372A351BF2CFFBF1924EBD21AE7 "点击放大")

* 在这个Artifact中包含两个Part。
* Part 1：文字信息

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/K9U-HKzDRTWwykkQgmFeRg/zh-cn_image_0000002803988587.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=607AD3713F671D7AA6FE1AB6FAD50A8CBF96D80D8470E087FBC699CFD556E389 "点击放大")

* 用于向用户说明任务结果，例如"已根据真实库存推荐2道菜，请查看卡片"。
* Part 2：UI卡片信息

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/w9GVzUDGQAuJjywtbtsRXA/zh-cn_image_0000002804148493.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=47B12DCD4C2DD379AE6CDE1170C266589951DF7B085DCD8AC4C4FD8A011C9420)

* 用于携带AgentUIExtension卡片描述，使小艺能够根据卡片信息定位目标UI扩展。
* 随后调用：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/5Sx-FvYhT7Svl9IxvsczcA/zh-cn_image_0000002774988786.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=EDD014346EACC945ECAC82C6A987275E2BEDCB2CB98F6BB84B8F47C9CDB40615 "点击放大")
> 注意
>
> addArtifact() 添加的是任务产出物，它本身并不负责执行ArkUI的build()，也不直接加载页面。

* 更新A2A Task状态
* 添加Artifact后，必须在卡片被接收并拉起前保持Task为WORKING，否则终态会取消尚在队列中的CardPart。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/UxG0N38WSS6poRKVcLzLGQ/zh-cn_image_0000002804155229.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=864F69FC67EC937DDFA26E985056FE279F9420B53AABA0BEEEA9157093547C59 "点击放大")

## **AgentUIExtensionAbility 接收小艺传入的参数**

* 当对应的UI扩展会话建立时，执行：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/TP2LrBfxSYaix8n8Qk3Z7g/zh-cn_image_0000002804155445.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=AA986AA04FD753FCDB11C95C23F83FC0059F3DFCD58DDCECCFCC95448926AFD5 "点击放大")

* 工程内部方法定义：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/YVk501p3R9isuiM2P0gbSg/zh-cn_image_0000002774835766.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9FFCD107334106F6CE25135A07A24CA5016486BB375DBFAB67052135BFD7BC8 "点击放大")

* 随后执行：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0b/v3/KyleSHlSQYW5EaJyxsb7Pw/zh-cn_image_0000002804155447.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=ACD4A965EAEA7707ADC288A85D6B25D5BA4427589BB391387AC8D252EA437484 "点击放大")

* 本案例在onSessionCreate()中通过Want.parameters获取小艺宿主传递的卡片payload。发送端写入uiExtensionCard.payload，接收端则尝试从Want.parameters['ability.want.params.payload']读取。
* 解析payload并传递给ArkUI页面
* 接收到payload后，首先提取视图类型和用户查询内容。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/l_HDtv3qRh689CnduM1Q0Q/zh-cn_image_0000002774835768.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=AECD917848E1B4F9C2BF5122A12B562F1C5571F01B3B49F9BCD5C8877736637F "点击放大")

* 例如，传入：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/3cMoak-_S4-v9xMOO7Z0Lg/zh-cn_image_0000002803995541.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=95E33D04CB4242248D8CE8F6DE76CD3C9060B892CEDF2FF299D9E8F2DBB69511 "点击放大")

* 解析后得到：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b/v3/SD-l3fHOTJymRLiMIKEwLQ/zh-cn_image_0000002803995543.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=86F4AFA62D0C24CDD66612402DD1EEBDA8DB9EB8987A13C8D9F3F1FF1F68EA03 "点击放大")

* 随后创建LocalStorage：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/CEb8Ah6-RT2iBTmisb70ow/zh-cn_image_0000002803995545.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=701BB25920707A9F2ECFE3BD6FA14EC7028176D0B4B73030F549E74F1138C7E8 "点击放大")

* 两个状态键分别表示：

|LocalStorage Key|用途|
|:---------------|:-------|
|agentView|界面展示类型|
|agentQuery|用户原始查询内容|

* 通过loadContent加载FridgeAgentUI完成参数准备后，执行：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0d/v3/QEDKXxmwSY-_aPStQXKWZg/zh-cn_image_0000002804159133.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=BF9539836C632CBA9E77740A3223703D3C2F21FED21CCBB4931A657DD4718CD5 "点击放大")

* pages/FridgeAgentUI指定ArkUI页面。
* storage将视图参数交给页面。
* FridgeAgentUI.ets
* ArkUI页面读取业务参数。

页面入口：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0c/v3/GUNZratsSUSRr1AbLVQRyQ/zh-cn_image_0000002804159255.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=191A80526C585FDB0B5A95852D6B927EA087476207B244D5892CB5E480D75390 "点击放大")

* 初始化数据库并加载对应业务视图

页面启动时执行：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/xNtneuA6TGmMUXeCJTBwWg/zh-cn_image_0000002804159339.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=2AE631957AF1851DDB266A54683A47D7C0259BDBFE17F9CA02485F243F34A4BC "点击放大")

首先通过validView()校验业务视图：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/NHUaSlhsQ-qqDG7iIqZamg/zh-cn_image_0000002774999666.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=BF747433C57B8AB9CE27A4E1C51238A9E1491721ECFADBE85C5ED53A173283F6 "点击放大")

随后执行initialize()：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0d/v3/Nz3q1H9AT4KduVnGJiFuTw/zh-cn_image_0000002774839718.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=F1D038F234CD6966E566E7801A6358B44BD25676694166EC3644560077841023 "点击放大")

* 初始化数据库并加载对应业务视图

最后，页面通过build()根据view决定显示的业务组件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/aqCG8_DLTymjYxNlDRSrYA/zh-cn_image_0000002803999561.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=3453D7BD6579F7119D87410DA305B002BE386635FF05716D0F260518A191EDDA "点击放大")

## **真机测试**

开发完成后，需要通过HarmonyOS真机和小艺开放平台验证带界面Agent的运行效果。进入小艺开放平台更新应用信息和AgentCard。

最终效果如下图：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/kz99JCL5QlqmxgdkfOQktg/zh-cn_image_0000002804005067.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=17FE65336E275D77C1D141C02E066205A998A3F20FAC12EB574C2E86E4532DEB "点击放大")

## **接入完成检查**

* APP已有Agent能独立处理文本并返回结果；
* AgentExtensionAbility已创建并在module.json5注册；
* AgentCard的Bundle、Module、Ability映射与工程一致；
* 最新HAP已安装到测试真机；
* 小艺开放平台已关联正确APP，并填写真实应用服务名称；
* 创建Agent时已导入AgentCard并保存配置信息；
* 真机测试版本已发布，当前账号在有效测试用户组内；
* HiLog能够看到onData和sendData success；
* 小艺能显示APP Agent的真实回答。

## **常见问题**

**Q1：** **小艺列表里找不到Agent**

**A：**确认真机测试版本已发布，当前账号在已启用用户组中，并检查15天测试有效期。

**Q2：** **列表有Agent，但对话没有回复**

**A：**先看HiLog。没有onData时检查Bundle/Module/Ability映射与发布关系；有onData时检查协议解析、APP Agent调用和响应格式。

**Q3：** **修改AgentCard后还是旧内容**

**A：**重新导入AgentCard，点击保存，然后重新发布真机测试。

**Q4：** **修改了APP包名**

**A：**同步更新APP配置、签名配置和AgentCard的bundleName，重新构建安装应用并重新发布。

**Q5：** **开启了文件或位置能力仍不能使用**

**A：**同时检查APP权限声明、运行时授权、平台端插件权限以及A2A消息是否真的处理对应输入类型。

**Q6：** **用户发送指令后，小艺持续加载，或者返回文字但没有展示UI。**

**A：**依次检查端A2A请求接收、业务执行、任务状态、UI展示信息、扩展组件启动以及ArkUI页面加载日志。

## 附录

端A2A拓展示例文件主要如下：**FridgeAgentExtensionAbility.ets、** **FridgeAgentUIExtAbility.ets** 、**FridgeAgentUI.ets** 。开发者可根据示例下载查看[AgentUIExtAbility.zip](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20261102170859.46865821245164247537727528332784:50001231000000:2800:B771D27FDC9F4FB4BDF1D409E687E5D0473FC50029BB5E5E271D7EFA86DB40F0.zip?needInitFileName=true)。


# 开通服务通知并选用订阅模板

## 功能介绍

为了向用户提供更好的服务和更优的体验，Push Kit为元服务提供了基于账号的消息订阅能力。

元服务在"服务通知"中领用消息订阅模板后，根据模板向登录华为账号的用户发起订阅请求，当且仅当用户同意订阅后，元服务可向登录华为账号的用户推送订阅模板对应的消息，从而实现服务闭环。

在展示形态上，服务通知支持在锁屏、通知中心、横幅、负一屏等位置展示。

效果图如下，真实样式请以实际效果为准：

|锁屏|通知中心|横幅|负一屏|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e/v3/h8SmJBwwTEKhHylr7zVhEw/zh-cn_image_0000002507491451.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=54B72838B94B5F6E4FA29F72A973DD09B0E3632E8BB3B77702E925902AE9287A "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/oAi37pmOT-ainVc5tP6jnw/zh-cn_image_0000002475291940.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=D73F3BDB56B460861BC1EC9A39FFE1138314DF18AD43C00B030A79A9C33D69BD "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/4G85DQycQPiBifl9X2BINA/zh-cn_image_0000002538192906.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD72E90636A08BA655CAD0A4F3F9A277E42C987BD114B3F0B9F80EA9961AB88F "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/c4XXXe8fQKuqHEqfHqXfRA/zh-cn_image_0000002562219875.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D99FA644A9355C541754E5A1BA9842D10D7C1D679A2A13BE75B733DB34F4420 "单击放大")|

## 服务通知订阅消息分类

### 一次性订阅消息

一次性订阅消息用于解决用户使用元服务，后续服务环节的通知问题。

开发者在元服务中调用[serviceNotification.requestSubscribeNotification](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/push-servicenotification#servicenotificationrequestsubscribenotification)()接口后，将向用户展示订阅授权弹窗，用户可打开自己想要接收的消息开关。用户订阅后，开发者可不限时间地下发一条对应的服务通知消息；每条消息可单独订阅或退订。

从HarmonyOS 6.0开始，一次性订阅面板支持"总是保持以上选择"设置项。当用户勾选 "总是保持以上选择" 之后，订阅消息会被添加到用户的元服务设置页，下次订阅调用[serviceNotification.requestSubscribeNotification](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/push-servicenotification#servicenotificationrequestsubscribenotification)()不会再向用户弹窗，保持之前的选择，修改选择需要打开元服务通知管理设置页进行修改 。

用户订阅界面示例如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/9dKh5EqlQdKYiROq1CrkhA/zh-cn_image_0000002507372629.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=857B7011DBB1CCBAF9E735604DA46A85A1EF545259EE6BC777103D0936899DF0 "单击放大")

### 长期订阅消息

从HarmonyOS 6.0开始正式支持。

一次性订阅消息可满足元服务的大部分服务场景需求，但公共服务领域存在一次性订阅无法满足的场景，如电费缴费提醒、话费充值提醒、信用卡账单提醒等，需多次发送消息提醒。为便于服务，我们提供了长期订阅消息，用户订阅一次后，开发者可长期下发多条消息。

开发者在元服务中调用[serviceNotification.requestSubscribeNotification](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/push-servicenotification#servicenotificationrequestsubscribenotification)()接口后，将向用户展示订阅授权弹窗，用户可打开自己想要接收的消息开关。在用户订阅长期订阅消息后，订阅消息会被添加到用户的元服务设置页，修改选择需要打开元服务通知管理设置页进行修改。

目前长期订阅消息仅向政务民生、银行、医疗等公共服务开放，后期将逐步支持到其他公共服务业务。

用户订阅界面示例如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/KXueBo9mSA-SAOLXS3kWyg/zh-cn_image_0000002507492703.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=66F08B095ABDAF31EDC8F3BB7D60BFA2CEA49E51834B15B7F9A96FD73E8E10D6 "单击放大")

## 开通服务通知

> 说明
>
> * 开通服务通知前，请确保元服务已经开通推送服务，详情见[开发准备](https://developer.huawei.com/consumer/cn/doc/atomic-guides/push-as-prepare)章节。
> * 请确保元服务已通过[元服务分类标签和资质认证](https://developer.huawei.com/consumer/cn/doc/app/agc-help-release-atomic-class-tag-0000002293651518)，平台将依据您已认证的分类标签进行模板和权限管理。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console#/home/)网站，选择"应用管理"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/X9XttVZFTfmZsIFw8NLR0w/zh-cn_image_0000002772638595.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=067B71DFE6BD52EA18EC169EC293BDDD4FAE3114A3EAACB19F930229AF71E203 "单击放大")

2. 选择需要推送订阅消息的元服务。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/Dj4HCXRFRJ2upqjohzNU0g/zh-cn_image_0000002742959416.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=01F7D6D77C3E433F2981F7604D0D2D5D018503A3C3155AA408F4044BA3015C9C "单击放大")

3. 点击元服务后，选择左侧导航栏的"服务分发增长 -> 服务通知"，进入服务通知页面点击开通，即可开通服务通知。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/YWhOFmL_Ttmil45MGwJkaw/zh-cn_image_0000002772798583.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=DE1E5B010960A80FD0038618AD16880861E3C806396C4F2D9C4273EAAA94EFA2 "单击放大")

## 选用订阅模板

1. 开通服务通知后，在"我的模板"页签下点击"选用"按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/B2RLhf6OTd-3dg95k0Ih6w/zh-cn_image_0000002508135644.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=EACBFE7045614F4605AEBDE1D4B4940C06C450D2104077FDCE0928DEC2BB07F6 "单击放大")

2. 跳转至公共模板库后，模板库基于已通过的分类标签展示当前元服务可选用的模板，按实际需要选用消息模板，支持一次性订阅消息模板、长期订阅消息模板，点击模板右侧的"选用"后进入模板详情页。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/L7cAeHlAR02JBkfDaqIAFA/zh-cn_image_0000002508136010.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=248E712E237A79DB6B24B37690DFB65427F5C2999A909E97D651AE0F4C36FD4C "单击放大")
   > 说明
   >
   > 若模板库中无匹配的业务场景模板，开发者可登录AGC平台，进入"模板库"页签，翻动至模板列表尾页底部，点击"没找到合适模板？"提交新模板申请。

3. 模板详情包括模板的基本信息与消息详情，其中消息详情项可按实际需要配置参数，配置后的消息卡片样式将实时展示在页面右侧，配置完成后点击"提交"。![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/wewU-Ey6SrmY08Pev11xWQ/zh-cn_image_0000002816045403.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=2692DBF408BB0D8625D5AEA39A6B766824D0336B84FE196CE660C1024862A4FE "单击放大")

   * 基本信息：包括模板标题、模板描述等基本信息。
     * 模板ID：订阅消息对应的模板ID。
     * 模板标题：模板标题会展示在订阅弹窗与下发消息中。
     * 支持系统通知：当模板支持系统通知时，元服务订阅消息当前支持在锁屏和通知中心展示**。**
     * 通知类型：一次性订阅代表用户选择的订阅结果仅作用于本次消息下发；长期订阅代表用户选择的订阅结果可作用于后续多次消息下发，而无需用户再次进行订阅操作。
     * 入口：默认消息入口。
     * 模板描述：描述本模板的用途，模板描述的内容不会出现在订阅弹窗与下发消息中。
     * 发送设备：表示模板支持的设备类型。
   * 消息详情：包括模板参数、模板副标题和场景说明。
     * 模板参数：每个可领用模板有固定的模板参数，请根据实际需要勾选。
     * 模板副标题：分为固定词与占位符两种。固定词为不可替换部分，占位符可选择"模板参数"中已勾选的参数，最终由固定词和占位符组成完整的副标题，模板副标题总长度不超过1024个字节。模板副标题的内容将会体现在消息卡片中。
     * 场景说明：说明服务通知的服务场景，用于平台审核模板，内容不会体现在下发消息中。

   > 说明
   > 1. 通知栏消息仅展示模板副标题中的内容。消息下发后实际最多显示 3 行，超长则"..."截断，详情请见[通知详情](https://developer.huawei.com/consumer/cn/doc/design-guides/system-features-notification-0000001793074217#section848693515289)。
   > 2. 模板副标题中的内容须准确完整，不含营销信息，并且符合模板的使用场景。

4. 提交申请后回到服务通知页面，点击"我的申请"可查看审批进度。通常领用模板的审核时间为3-7个工作日，待当前状态为"已审批"时，此模板即为可用状态。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/1YXTZAvuTO6ewMCLeULe1w/zh-cn_image_0000002508137020.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=A071FB3FF8DA52A36FFC6A93BD58FD8B96EC81A937AD89447B4637B7D2683424 "单击放大")

5. 审批完成后，在"我的模板"页签中查看模板ID及模板详情。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8/v3/qPivJavHSberQ-F-4D6BIA/zh-cn_image_0000002508137444.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=C8146473594C55F5B438CD3EEE425BF196DA5CCAF984C20913D28F58068C5B5C "单击放大")

   "消息详情"下的"模板参数"与"模板副标题"中的花括号{{}}中（例如{{time_1}}）的值即为模板消息下发时动态设置的参数，发送元服务订阅消息时请携带对应参数，详情见[推送基于账号的订阅消息](https://developer.huawei.com/consumer/cn/doc/atomic-guides/push-as-send-sub-noti)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/VmgMgu79Sku8sTCC-xwZCg/zh-cn_image_0000002815739213.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=9EC8D12533B796267EB1E6994BE93CFC7000E3FBD320784C9A4BC9865B746F4A "单击放大")

## 删除模板与恢复模板

1. 每个元服务可领用的一次性订阅模板不超过50个，长期订阅模板不超过25个，若领用模板有误或确定不使用，可在服务通知页面删除模板避免占用可领用数额。

   进入服务通知页面，在"我的模板"页签下点击删除按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/cfAfDRyVSGCDIQNv0xqTyg/zh-cn_image_0000002508137852.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=437358EBB11E7FB8A30CE8FD38928F2717D6749211C9CEB18922DD16FF7F14CD "单击放大")

   确认删除影响后点击确定按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/E247BgoiSpanUUSk2bRtxg/zh-cn_image_0000002402866181.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=0A56945A987AB9D785B4C430FCA7AF8176673AC3D55BE5CFA935A935B56E8AAA)

2. 在"我的模板"页签点击已删除，可查看已删除模板。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/IlMdwEOuT1m2FyWrAwZOmg/zh-cn_image_0000002507978154.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=5BCC9538CEE824320A461ED517C791A60A8247BFF191D12CAB064AFBC1315B9E "单击放大")

3. 若误删除，或想恢复已删除模板，请在已删除页面点击恢复按钮，重新领用模板。确认恢复后可继续使用此模板。恢复后将直接还原领用模板时选择的参数配置，无需重新进行配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/o-cg1qZXS-GJqnaKpb0Obg/zh-cn_image_0000002539938143.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=87E9A5C19B8579ECECC63E8D85302AEB64A97C91FB199E521F8709779A0E0688 "单击放大")

## 常见问题

如有疑问，请参阅[服务通知接入FAQ](https://developer.huawei.com/consumer/cn/doc/atomic-faqs/faqs-inform-access)以获取更多帮助。


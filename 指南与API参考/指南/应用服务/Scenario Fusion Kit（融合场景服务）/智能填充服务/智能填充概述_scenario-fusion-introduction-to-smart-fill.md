# 智能填充概述

智能填充服务提供场景化的输入建议，完善应用/元服务的系统开发能力，实现用户对复杂表单的一键填充，助力打造HarmonyOS极致输入效率。开发ArkUI输入组件后（[TextInput](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-textinput)、[TextArea](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-textarea)以下统称输入组件），一行代码配置快速启用功能。

## 约束与限制

智能填充支持Phone、Tablet设备，并且从5.1.0(18)版本开始，新增支持PC/2in1设备。

## 申请接入智能填充服务

### 接入须知

* 智能填充服务仅提供给[已完成认证的企业开发者](https://developer.huawei.com/consumer/cn/doc/doccenter-getting-started/hdc-edrna-0000002752527889)使用。

* 智能填充支持的填充字段满足应用使用智能填充的业务场景需求。字段请参考[ContentType使用场景说明](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/scenario-fusion-intelligentfilling-appendix)。

* 从HarmonyOS 7.0.0.109开始，智能填充新增智能识别模式，兼容开发者适配ContentType与智能识别两种模式。其中，智能识别模式仅支持已接入智能填充的应用使用；该模式通过智能识别页面填表字段类型，使开发者无需适配ContentType即可完成接入，从而获得智能填充体验。

### 接入操作

智能填充服务开放能力接入需要申请与审批，申请接入流程如下：

1. 请参考[创建HarmonyOS应用/元服务](https://developer.huawei.com/consumer/cn/doc/app/agc-help-createharmonyapp-0000001945392297)完成为HarmonyOS应用/元服务创建APP ID工作。

2. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)，选择"**开发与服务**"。

3. 选择应用后，在"开放能力管理"栏，找到智能填充服务的开放能力，点击右侧"申请"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/z7srjMRYQBi__A4fTRf3jg/zh-cn_image_0000002834386365.png?HW-CC-KV=V1&HW-CC-Date=20261215T061720Z&HW-CC-Expire=31536000000&HW-CC-Sign=79596B7D1E710C6A660455289931CEB13E70A8232C99E3DEEF3C0F7D7FAC5D1D)
4. 在"新建业务申请"窗口填写申请原因，选择上传附件，然后点击"提交"。

   * 申请原因：请详细描述使用**智能填充的具体场景** 。（例如：***应用是***（应用简介），希望在***场景中使用智能填充***字段信息，以提升用户表单填写效率。）字段信息请参考[ContentType使用场景说明](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/scenario-fusion-intelligentfilling-appendix)。
   * 上传附件：提供接入智能填充场景的页面图片或视频。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/bNsNjVykSkG0Ccq_GPtMag/zh-cn_image_0000002805986676.png?HW-CC-KV=V1&HW-CC-Date=20261215T061720Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D4EF54B8448B858611CEF5E2F773511A47906A08765DFD6CE7776D30D3CE468)
   > 说明
   >
   > 请根据场景所需，申请必要的字段信息，并谨慎使用。若存在不合理使用的情况，我们将收回该服务授权。
5. 进入互动中心页面，可看到申请已提交的消息。

6. 返回"开放能力管理"页面，能力开关置灰，"申请"显示为"申请中"状态。

7. 申请审批通过后，互动中心将收到通知。至此，已成功接入智能填充服务。

   > 说明
   >
   > 审批通过后，预计30分钟生效。

## 前提条件

* 设备智能填充开关必须处于打开状态，请前往"设置 > 隐私和安全 > 智能填充"页面开启开关，页面中可查看"关于智能填充与隐私的声明"和"权限使用说明"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/H7zJlULpQ1iNpe9pBeB93g/zh-cn_image_0000002834466359.png?HW-CC-KV=V1&HW-CC-Date=20261215T061720Z&HW-CC-Expire=31536000000&HW-CC-Sign=6F5221D9A67AB539728A92796BABA34A2314773CF1CF0ACAD1BD496A1DA55234)

* 应用/元服务的输入组件的[ContentType](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/scenario-fusion-intelligentfilling-appendix)属性配置对应场景，即可触发智能填充功能。

* 设备已连接互联网。

## 表单智能填充

### 表单填充推荐场景

点击表单中任一配置了ContentType属性的输入组件，将在其下方弹窗展示推荐的填充数据，填充数据来源请参考[推荐数据源及推荐逻辑说明](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/scenario-fusion-intelligentfilling-explain)。

* 点击表单中ContentType为"PERSON_FULL_NAME"（姓名）或"PERSON_LAST_NAME"（姓氏）、"PERSON_FIRST_NAME"（名字）的输入组件时，将同时推荐表单中其他ContentType类型的数据（以下统称多输入框场景）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/1C8W_BU_S32v5PmehshgMg/zh-cn_image_0000002806146606.png?HW-CC-KV=V1&HW-CC-Date=20261215T061720Z&HW-CC-Expire=31536000000&HW-CC-Sign=494DE6B0523E8010F7C28DA202417A795DA42831E004914D1CCB7D6EBA049DF3)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/IjIYkvclRGepAjVxfGmo2w/zh-cn_image_0000002834386367.png?HW-CC-KV=V1&HW-CC-Date=20261215T061720Z&HW-CC-Expire=31536000000&HW-CC-Sign=DDEF686A0BF7B912CBD217701C142F7142205B53D7DC65BB29F00B25ADF0B8B5)

* 点击其他ContentType的输入组件时，只会推荐对应场景数据。例如点击ContentType为"NICKNAME"（昵称）的输入组件时，仅会在弹窗中推荐昵称数据（以下统称单输入框场景）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/nD5nDJJIQWCnzTrUyUfRnw/zh-cn_image_0000002805986678.png?HW-CC-KV=V1&HW-CC-Date=20261215T061720Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D13385A8EA72D8F131C6301664ABAB4BC912747327EEEEA08A408B64771CC32)

* 表单中存在ContentType为"PERSON_FULL_NAME"（姓名）或"PERSON_LAST_NAME"（姓氏）、"PERSON_FIRST_NAME"（名字）的输入组件且其中已填入信息，在点击其他已配置ContentType的输入组件时，将根据已填入的姓名信息进行信息匹配推荐。例如姓名填写"张三"，点击"手机号码"输入组件仅推荐数据源中"张三"相关的信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/EuDet7WEQ-OBYbR6E2UWtA/zh-cn_image_0000002834466361.png?HW-CC-KV=V1&HW-CC-Date=20261215T061720Z&HW-CC-Expire=31536000000&HW-CC-Sign=31A4C57A240714E78EB21235F68D3877F0A1C7A82A0B2D3E8569974D0DD0100E)

* 表单中存在ContentType为"PERSON_FULL_NAME"（姓名）或"PERSON_LAST_NAME"（姓氏）、"PERSON_FIRST_NAME"（名字）的输入组件且存在地址输入组件，在点击用户姓名类和地址信息类的ContentType输入组件时，若推荐的数据包含华为账号数据源的数据，且华为账号数据源的推荐数目少于华为账号收货地址总数时，可点击"更多地址"按钮拉起选择其他收货地址页面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/RkGNrNt5RISTx6o8WMEUpA/zh-cn_image_0000002806146608.png?HW-CC-KV=V1&HW-CC-Date=20261215T061720Z&HW-CC-Expire=31536000000&HW-CC-Sign=B9646F9B8E3551BF7BA0D498E7D4E8F9829EDFF3F53160620B34092B42439187)

### 昵称填写推荐场景

当表单中需要昵称填写时，可从华为账号信息来源获取。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/3BoYXaTURoORoDZ4iDVdVA/zh-cn_image_0000002805986678.png?HW-CC-KV=V1&HW-CC-Date=20261215T061720Z&HW-CC-Expire=31536000000&HW-CC-Sign=AC8F67345F15D1A6E8C2DD24E4AAE309E4A7C4BD1E1D0D0C224686089E90B131)

### 日程信息推荐场景

当表单中的输入组件仅配置了ContentType为"FORMAT_ADDRESS"（全量地址）时，会从日程信息中获取2小时内的数据进行填充推荐。
> 说明
>
> 日程数据源推荐场景目前仅支持中文地址。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/n05LZi7oQquaKQO6w2jV9Q/zh-cn_image_0000002834386369.png?HW-CC-KV=V1&HW-CC-Date=20261215T061720Z&HW-CC-Expire=31536000000&HW-CC-Sign=7CB9232655278B58805FDD5E4C8EDC94ECC4CD71BDAFA907130AC9EAC52A4815)

### 联系人信息推荐场景

点击配置了ContentType为"PHONE_NUMBER"（手机号）的输入组件时，若表单中存在ContentType为"PERSON_FULL_NAME"（姓名）或"PERSON_LAST_NAME"（姓氏）、"PERSON_FIRST_NAME"（名字）的输入组件且已填入信息，将根据其填入的信息来推荐联系人数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/HMXqruT6Q2W1DjvVw-NAqg/zh-cn_image_0000002805986680.png?HW-CC-KV=V1&HW-CC-Date=20261215T061720Z&HW-CC-Expire=31536000000&HW-CC-Sign=F52286DC7C224A252615F097BE88AA119375E0A16C6B0F33D737BD85FA503869)

### 车牌信息推荐场景

从5.1.0(18)开始，支持智能填充的推荐车牌号场景。

当表单中需要车牌号填写时，可从历史表单输入和华为账号数据源中获取车牌信息。
> 说明
>
> 从API版本26.0.0开始，支持华为账号数据源。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/oFbsvZ2wR6qlD4InS79F2Q/zh-cn_image_0000002834466363.png?HW-CC-KV=V1&HW-CC-Date=20261215T061720Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE9653705959F2667C2D5532C63DC4B6C0FC08D347DF7584B1521E54CBF86612)

### 护照信息推荐场景

从5.1.0(18)开始，支持智能填充的护照信息推荐场景。

表单中存在ContentType为"COUNTRY_ADDRESS"（国籍）、"PASSPORT_NUMBER"（护照号）、"VALIDITY"（有效期至）、"ISSUE_AT"（签发地）的输入组件，在点击姓名类输入组件时，可从历史表单输入数据源中推荐护照信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/C4wjBi0oQmq3rF0flXEivA/zh-cn_image_0000002806146610.png?HW-CC-KV=V1&HW-CC-Date=20261215T061720Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B12F08DFBE5F3AC501A2BBDCC3C34807922EFD405AEEBFBA99633447D81E200)

### 发票抬头推荐场景

从5.1.0(18)开始，支持智能填充的发票抬头推荐场景。

当表单中存在ContentType为"ORGANIZATION"（名称）和"TAX_ID"（税号）时，点击名称框可从华为账号数据源获取数据进行主动推荐，或根据输入内容进行匹配推荐，名称单框不支持推荐；税号框则根据名称框内容进行匹配推荐，名称框为空则进行主动推荐，税号单框不支持匹配推荐。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/eF4MTxDcT5iCghFtMchPjA/zh-cn_image_0000002834386371.png?HW-CC-KV=V1&HW-CC-Date=20261215T061720Z&HW-CC-Expire=31536000000&HW-CC-Sign=3FD94FDAECCE12041EAAC085C25D914ED850DFC7C4146F42036287822BB56A6E)

### 智能识别模式下通过导航条拉起智能填充进行填充推荐场景

从HarmonyOS 7.0.0.109开始，支持智能识别模式下通过导航条拉起智能填充进行填充推荐场景。
> 说明
>
> * 仅支持已接入智能填充的应用使用，接入请参考[接入操作](#接入操作)。
>
> * 使用智能识别模式前需在设备上选择"设置 > 隐私和安全 > 智能填充"，开启"智能识别表单"开关，并在"设置 > 小艺 > 小艺建议 > 导航条主动服务"，打开"页面感知"开关。

当表单输入组件未配置ContentType时，可通过智能识别页面表单字段类型完成填充数据推荐。在进入到表单页面时，若有能够填充的表单数据，导航条会提示智能填充选项，用户点击后拉起推荐数据半模态，选择其中一条数据即可完成表单填充。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/NzERHI-xS_i1bepXTekbwA/zh-cn_image_0000002805986682.png?HW-CC-KV=V1&HW-CC-Date=20261215T061720Z&HW-CC-Expire=31536000000&HW-CC-Sign=6CCC2B150667C3D48464FB98A3DA190B53B38B65BEB5D6F88E839D4688B57A0F)

若进入到表单页面时，表单有"姓名"或"姓+名"的输入组件且已有数据，会进行匹配推荐，若有能够填充的表单数据，导航条会提示智能填充选项，用户点击后拉起推荐数据半模态，选择其中一条数据即可完成表单填充。
> 说明
>
> 若需要使用小艺帮记数据源进行填充，请在设备上选择"设置 > 隐私和安全 > 智能填充 > 小艺帮记"，开启"使用小艺帮记作为填充建议"开关。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/TxhniksGSb-dkZgz4xjz4g/zh-cn_image_0000002834466365.png?HW-CC-KV=V1&HW-CC-Date=20261215T061720Z&HW-CC-Expire=31536000000&HW-CC-Sign=947641CD22156C207C7CA916B575677D27B72DFA286D0284EF8A1E66C28E88A6)

当处在表单页面时，用户可通过长按导航条触发智能填充，若有能够填充的表单数据，导航条会提示智能填充选项，用户点击后拉起推荐数据半模态，选择其中一条数据即可完成表单填充。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/OPw8wjAaS9mz8T0nqAfdzw/zh-cn_image_0000002806146612.png?HW-CC-KV=V1&HW-CC-Date=20261215T061720Z&HW-CC-Expire=31536000000&HW-CC-Sign=638795F8D068AD2C36BD766D67A404208A794D32A2D6E237B9ABE7A7145605D4)

## 历史表单输入

保存在应用/元服务中填写的表单信息，用于后续表单填充推荐。

### 保存历史表单输入场景

填写表单信息时，表单中存在配置了ContentType属性的输入组件触发历史表单输入保存页面，选择"保存"后智能填充弹窗提示开通服务，开启智能填充开关后填写表单进行一键填充。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1/v3/BQ-mjf5AS4qR4H0tsBnpXw/zh-cn_image_0000002834386373.png?HW-CC-KV=V1&HW-CC-Date=20261215T061720Z&HW-CC-Expire=31536000000&HW-CC-Sign=8A9E790ABF6479FE996A494F0279BF0A13B807980AC5291C30D046DC24AC8229)
> 说明
>
> * 当使用智能填充功能的表单页面在切换或退出时，会自动触发[requestAutoSave](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-app-ability-autofillmanager#autofillmanagerrequestautosave)接口进行历史表单输入保存请求，将弹出"保存至历史表单输入"页面。也可主动调用该接口触发历史表单输入保存。
>
> * 当应用通过条件渲染方式控制表单填写场景的显隐时，需主动调用[requestAutoSave](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-app-ability-autofillmanager#autofillmanagerrequestautosave)接口触发历史表单输入保存。
>
> * "保存至历史表单输入"页面在点击"保存信息"按钮之后，若智能填充功能开关未打开，则弹出智能填充服务打开引导弹窗，点击"同意"按钮之后，智能填充开关会打开并将表单输入数据保存到历史表单输入中。
>
> * "保存至历史表单输入"页面在点击"忽略"按钮后，该应用24小时之内不会再次询问。该设备累计忽略5次后，页面中将显示"忽略后不再询问"勾选框，勾选之后点击"忽略"按钮，后续将不再询问。

### 更新已有历史表单输入记录

当表单中存在ContentType为"PERSON_FULL_NAME"（姓名）的输入组件时，且表单还存在其他任一配置了ContentType的输入组件，在触发保存时，若历史表单输入记录中存在该姓名的记录且其他数据存在差异，则拉起页面提示"更新已有记录"或"保存为新记录"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/AAlcH-3tQvevPrk-NfoxvA/zh-cn_image_0000002805986684.png?HW-CC-KV=V1&HW-CC-Date=20261215T061720Z&HW-CC-Expire=31536000000&HW-CC-Sign=566A0A1E67745F4E4AF4604E0A1C5EAC30E07F6D689B325B47D6195ABA4045DD)

### 手动新增/修改历史表单输入场景

在智能填充页面或个人信息页面可以对历史表单输入进行管理。当历史表单输入中无数据，可点击"新增表单信息"进行新增；也可对已保存的信息进行修改或删除（当设备设置锁屏密码，进入历史表单输入时，需要输入锁屏密码）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/5R57IHplT_uIcc_DiGMr5w/zh-cn_image_0000002834466367.png?HW-CC-KV=V1&HW-CC-Date=20261215T061720Z&HW-CC-Expire=31536000000&HW-CC-Sign=EEFA913531510BC13E9EE67F4CA741866DAA573B9DE2E2233917A52E952E2710)

## 云空间同步数据

同一华为账号下通过云空间实现数据上云保存，用于多设备数据同步。

### 云空间多设备同步数据场景

登录华为账号后"云空间服务 "中 智能填充开关默认开启，可以实现多设备同步历史表单输入数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6/v3/F7HR1UFHTSCajBwzO726PQ/zh-cn_image_0000002806146614.png?HW-CC-KV=V1&HW-CC-Date=20261215T061720Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B3E037BE0B74AE94333DD556F46393ED3B25A42E5A47629EB38E6C207FBD602)


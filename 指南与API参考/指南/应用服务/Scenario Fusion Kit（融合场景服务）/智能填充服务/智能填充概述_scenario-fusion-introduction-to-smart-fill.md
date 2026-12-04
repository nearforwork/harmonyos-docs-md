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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/1mYvoKHOQZuTRcdZOFuxpg/zh-cn_image_0000002826632853.png?HW-CC-KV=V1&HW-CC-Date=20261130T072730Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB8AF9378B3856B2C2E8BD3E6E2B32E254205A7CDD2872135627A232B260F997)
4. 在"新建业务申请"窗口填写申请原因，选择上传附件，然后点击"提交"。

   * 申请原因：请详细描述使用**智能填充的具体场景** 。（例如：***应用是***（应用简介），希望在***场景中使用智能填充***字段信息，以提升用户表单填写效率。）字段信息请参考[ContentType使用场景说明](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/scenario-fusion-intelligentfilling-appendix)。
   * 上传附件：提供接入智能填充场景的页面图片或视频。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/gevxcqZkRXmpKleJViJryQ/zh-cn_image_0000002826512911.png?HW-CC-KV=V1&HW-CC-Date=20261130T072730Z&HW-CC-Expire=31536000000&HW-CC-Sign=A1D9A92CC1FA5A5279EDC3FA5E27EF79AF94B6EB7BD2F3CD8A3BB4375B88B9E5)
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/QHp5bS3aRxCdatgfQlWBnQ/zh-cn_image_0000002798152916.png?HW-CC-KV=V1&HW-CC-Date=20261130T072730Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F931C7A15E81CD1BA32F5ECC8EE612E22EA10B45D6429C32E36E1A446C328DE)

* 应用/元服务的输入组件的[ContentType](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/scenario-fusion-intelligentfilling-appendix)属性配置对应场景，即可触发智能填充功能。

* 设备已连接互联网。

## 表单智能填充

### 表单填充推荐场景

点击表单中任一配置了ContentType属性的输入组件，将在其下方弹窗展示推荐的填充数据，填充数据来源请参考[推荐数据源及推荐逻辑说明](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/scenario-fusion-intelligentfilling-explain)。

* 点击表单中ContentType为"PERSON_FULL_NAME"（姓名）或"PERSON_LAST_NAME"（姓氏）、"PERSON_FIRST_NAME"（名字）的输入组件时，将同时推荐表单中其他ContentType类型的数据（以下统称多输入框场景）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/Y5CNf8KeTXqDdVplAPSnUQ/zh-cn_image_0000002797992988.png?HW-CC-KV=V1&HW-CC-Date=20261130T072730Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE9A70023E6CB918A3B30981D56EE10B316D3C3E48CC7A28A000991904FA2D49)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/o4d4TksQSnmIYiHkmNg9KA/zh-cn_image_0000002826632855.png?HW-CC-KV=V1&HW-CC-Date=20261130T072730Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD2116B0EE6DF90DFDD1E059C948626DC04FC65B409218C690FBE5A05AC2B40E)

* 点击其他ContentType的输入组件时，只会推荐对应场景数据。例如点击ContentType为"NICKNAME"（昵称）的输入组件时，仅会在弹窗中推荐昵称数据（以下统称单输入框场景）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/9k3ekWvFR3ioFAuuCJH84g/zh-cn_image_0000002826512913.png?HW-CC-KV=V1&HW-CC-Date=20261130T072730Z&HW-CC-Expire=31536000000&HW-CC-Sign=38FF3A27966E1015FACC6FB54C4AED3547243C7927A95F9416F1C84BC23563C9)

* 表单中存在ContentType为"PERSON_FULL_NAME"（姓名）或"PERSON_LAST_NAME"（姓氏）、"PERSON_FIRST_NAME"（名字）的输入组件且其中已填入信息，在点击其他已配置ContentType的输入组件时，将根据已填入的姓名信息进行信息匹配推荐。例如姓名填写"张三"，点击"手机号码"输入组件仅推荐数据源中"张三"相关的信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/esDkqcVCQfanjpQYvEuaJw/zh-cn_image_0000002798152918.png?HW-CC-KV=V1&HW-CC-Date=20261130T072730Z&HW-CC-Expire=31536000000&HW-CC-Sign=B6846CB528E292C45E3024E2F17F56C6BBE97146AE5E74C4C3956E4744A2E32A)

* 表单中存在ContentType为"PERSON_FULL_NAME"（姓名）或"PERSON_LAST_NAME"（姓氏）、"PERSON_FIRST_NAME"（名字）的输入组件且存在地址输入组件，在点击用户姓名类和地址信息类的ContentType输入组件时，若推荐的数据包含华为账号数据源的数据，且华为账号数据源的推荐数目少于华为账号收货地址总数时，可点击"更多地址"按钮拉起选择其他收货地址页面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/UmT5QvlsTI2WFFf2CkHeEg/zh-cn_image_0000002797992990.png?HW-CC-KV=V1&HW-CC-Date=20261130T072730Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F99558F8ECDBF7207A0F731B681ACCB4DD10CC0C1503534EE506A19BA536C3A)

### 昵称填写推荐场景

当表单中需要昵称填写时，可从华为账号信息来源获取。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/dP6EbtriSWmOJ-RrSlxy8w/zh-cn_image_0000002826512913.png?HW-CC-KV=V1&HW-CC-Date=20261130T072730Z&HW-CC-Expire=31536000000&HW-CC-Sign=DCCB0DCC4DD2329A7F9426A686EC5E4B36BA994CCADFB614F0E03FB8AD1CDAC8)

### 日程信息推荐场景

当表单中的输入组件仅配置了ContentType为"FORMAT_ADDRESS"（全量地址）时，会从日程信息中获取2小时内的数据进行填充推荐。
> 说明
>
> 日程数据源推荐场景目前仅支持中文地址。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/R6OfZxbxTuSa3gcDjBf0Sw/zh-cn_image_0000002826632857.png?HW-CC-KV=V1&HW-CC-Date=20261130T072730Z&HW-CC-Expire=31536000000&HW-CC-Sign=3AB6C8537219564FA9D795D2EECE948090F7F7389F89787AC76FA17B7552E5E8)

### 联系人信息推荐场景

点击配置了ContentType为"PHONE_NUMBER"（手机号）的输入组件时，若表单中存在ContentType为"PERSON_FULL_NAME"（姓名）或"PERSON_LAST_NAME"（姓氏）、"PERSON_FIRST_NAME"（名字）的输入组件且已填入信息，将根据其填入的信息来推荐联系人数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/fsTPJE-tRfmym3u4yXDS_A/zh-cn_image_0000002826512915.png?HW-CC-KV=V1&HW-CC-Date=20261130T072730Z&HW-CC-Expire=31536000000&HW-CC-Sign=05E8B8A5B9EA2B566CFC291D7F21A1802FF94890AF705007D1FE8016A639CE90)

### 车牌信息推荐场景

从5.1.0(18)开始，支持智能填充的推荐车牌号场景。

当表单中需要车牌号填写时，可从历史表单输入和华为账号数据源中获取车牌信息。
> 说明
>
> 从API版本26.0.0开始，支持华为账号数据源。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/73MJoyRpRJqmQk-mmsilYA/zh-cn_image_0000002798152920.png?HW-CC-KV=V1&HW-CC-Date=20261130T072730Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F0B7EF7FAF1795B9D4464A325F2A6B36AE3AC44D3ED01909530B67113FE8EF8)

### 护照信息推荐场景

从5.1.0(18)开始，支持智能填充的护照信息推荐场景。

表单中存在ContentType为"COUNTRY_ADDRESS"（国籍）、"PASSPORT_NUMBER"（护照号）、"VALIDITY"（有效期至）、"ISSUE_AT"（签发地）的输入组件，在点击姓名类输入组件时，可从历史表单输入数据源中推荐护照信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/beE_I2ZHTZKJaGgrpbxpkQ/zh-cn_image_0000002797992992.png?HW-CC-KV=V1&HW-CC-Date=20261130T072730Z&HW-CC-Expire=31536000000&HW-CC-Sign=1E5AA0110487DC8F0BC5920A04CD4E6FD7EC73F26FDA131DCF16B0539DED37C4)

### 发票抬头推荐场景

从5.1.0(18)开始，支持智能填充的发票抬头推荐场景。

当表单中存在ContentType为"ORGANIZATION"（名称）和"TAX_ID"（税号）时，点击名称框可从华为账号数据源获取数据进行主动推荐，或根据输入内容进行匹配推荐，名称单框不支持推荐；税号框则根据名称框内容进行匹配推荐，名称框为空则进行主动推荐，税号单框不支持匹配推荐。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/bI1afh6GSxuZUG989Ltwcg/zh-cn_image_0000002826632859.png?HW-CC-KV=V1&HW-CC-Date=20261130T072730Z&HW-CC-Expire=31536000000&HW-CC-Sign=A77029260978649992400368D07788706C810E1AE6B6728D160580C5A114985A)

### 智能识别模式下通过导航条拉起智能填充进行填充推荐场景

从HarmonyOS 7.0.0.109开始，支持智能识别模式下通过导航条拉起智能填充进行填充推荐场景。
> 说明
>
> * 仅支持已接入智能填充的应用使用，接入请参考[接入操作](#接入操作)。
>
> * 使用智能识别模式前需在设备上选择"设置 > 隐私和安全 > 智能填充"，开启"智能识别表单"开关，并在"设置 > 小艺 > 小艺建议 > 导航条主动服务"，打开"页面感知"开关。

当表单输入组件未配置ContentType时，可通过智能识别页面表单字段类型完成填充数据推荐。在进入到表单页面时，若有能够填充的表单数据，导航条会提示智能填充选项，用户点击后拉起推荐数据半模态，选择其中一条数据即可完成表单填充。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/acb8QNiKQbmokDuDSebtrw/zh-cn_image_0000002826512917.png?HW-CC-KV=V1&HW-CC-Date=20261130T072730Z&HW-CC-Expire=31536000000&HW-CC-Sign=B3F536C2ACA9ECBC5E152A75AEE771D4F8C4E7B5A81F4FD6C86C732E10FE8BC7)

若进入到表单页面时，表单有"姓名"或"姓+名"的输入组件且已有数据，会进行匹配推荐，若有能够填充的表单数据，导航条会提示智能填充选项，用户点击后拉起推荐数据半模态，选择其中一条数据即可完成表单填充。
> 说明
>
> 若需要使用小艺帮记数据源进行填充，请在设备上选择"设置 > 隐私和安全 > 智能填充 > 小艺帮记"，开启"使用小艺帮记作为填充建议"开关。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/sVlJo3STS5KWiO2QChqQeA/zh-cn_image_0000002798152922.png?HW-CC-KV=V1&HW-CC-Date=20261130T072730Z&HW-CC-Expire=31536000000&HW-CC-Sign=F9ECB0395A329247BB8F150A55B74D47BE595493546B9042D3CA71D698000B12)

当处在表单页面时，用户可通过长按导航条触发智能填充，若有能够填充的表单数据，导航条会提示智能填充选项，用户点击后拉起推荐数据半模态，选择其中一条数据即可完成表单填充。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/h5yRDnBGRfabtihgkcOJ2A/zh-cn_image_0000002797992994.png?HW-CC-KV=V1&HW-CC-Date=20261130T072730Z&HW-CC-Expire=31536000000&HW-CC-Sign=C0F094AD7D8252C0B5B44DF77918A89E7E2944352F55F8B19A2B5BF031378616)

## 历史表单输入

保存在应用/元服务中填写的表单信息，用于后续表单填充推荐。

### 保存历史表单输入场景

填写表单信息时，表单中存在配置了ContentType属性的输入组件触发历史表单输入保存页面，选择"保存"后智能填充弹窗提示开通服务，开启智能填充开关后填写表单进行一键填充。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/_048JJBtSqC321WKM1_3kQ/zh-cn_image_0000002826632861.png?HW-CC-KV=V1&HW-CC-Date=20261130T072730Z&HW-CC-Expire=31536000000&HW-CC-Sign=0049B2F2A5ECE0B34647038B2372BFEE81CA680DED0CF8B38D49388BEF485AAC)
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/pd_tLIaXRJ-rY1HPTzwCoA/zh-cn_image_0000002826512919.png?HW-CC-KV=V1&HW-CC-Date=20261130T072730Z&HW-CC-Expire=31536000000&HW-CC-Sign=CD329635A0490118926BA3DF52DFA385F8422D8AD227DE7F6DE7A8CB5110CB22)

### 手动新增/修改历史表单输入场景

在智能填充页面或个人信息页面可以对历史表单输入进行管理。当历史表单输入中无数据，可点击"新增表单信息"进行新增；也可对已保存的信息进行修改或删除（当设备设置锁屏密码，进入历史表单输入时，需要输入锁屏密码）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/n0sm5FR1Sq2mJPrzbJ0fGA/zh-cn_image_0000002798152924.png?HW-CC-KV=V1&HW-CC-Date=20261130T072730Z&HW-CC-Expire=31536000000&HW-CC-Sign=C7A3EF35A53C6068C29658A2D9416DE391A381E0C34B304EB46636C05AB01329)

## 云空间同步数据

同一华为账号下通过云空间实现数据上云保存，用于多设备数据同步。

### 云空间多设备同步数据场景

登录华为账号后"云空间服务 "中 智能填充开关默认开启，可以实现多设备同步历史表单输入数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/kiM7lAIWQD-OHoa21MyfqA/zh-cn_image_0000002797992996.png?HW-CC-KV=V1&HW-CC-Date=20261130T072730Z&HW-CC-Expire=31536000000&HW-CC-Sign=AA70E34B8A8A9E54FD0A87211FA158DECBFA7E53FFDD0A30F5006A0CCAB7CD3B)


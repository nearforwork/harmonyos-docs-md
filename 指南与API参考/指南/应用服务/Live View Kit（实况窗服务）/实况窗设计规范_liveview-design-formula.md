# 实况窗设计规范

应用发送的实况窗需遵循实况窗设计规范，不符合设计规范的方案将不被予以开通正式权限。同时若应用实况窗上线后出现违反实况窗设计规范的行为，将被视为[违规](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/liveview-introduction#违规处罚)。
> 注意
>
> * 单个实况窗的生命周期最长不超过8小时，超过8小时后，系统会认为实况窗结束。
>
> * 为了确保用户看到内容的时效性，请开发者及时更新实况窗内容。系统会在以下情况自动调整实况窗的展示：
>
>   * 超过2小时未更新：状态栏胶囊和锁屏胶囊将被隐藏，仅保留在通知中心展示；
>   * 超过4小时未更新：系统将判定实况窗已结束，并从所有展示入口清除该实况窗。
> * 实况窗卡片和胶囊的内容设计上：
>
>   * 禁止展示涉及用户隐私的信息。
>   * 禁止将实况窗用于营销、广告等场景。
> * 为保障设备重启后实况窗能恢复展示，系统会对实况窗数据进行持久化，在实况窗结束时会自动删除数据。

## 设计原则

实况窗旨在为用户提供最精简、最便捷、最清晰的通知内容、交互以及视觉效果，其设计需遵循[实况窗设计原则](https://developer.huawei.com/consumer/cn/doc/design-guides/system-features-live-view-0000001955186861#section1181711415233)。

## 模板规范

实况窗支持卡片态和胶囊态通知形式，显示更可视化、更精简的内容，方便用户聚焦重要信息。应用在设计实况窗卡片态和胶囊态时，需满足以下规范（推荐使用规范中场景指定的模板，若推荐方式不满足开发者的业务需要，可结合具体业务，采用更加合适的模板）。

* [卡片模板](https://developer.huawei.com/consumer/cn/doc/design-guides/system-features-live-view-0000001955186861#section1598402815257)

* [胶囊模板](https://developer.huawei.com/consumer/cn/doc/design-guides/system-features-live-view-0000001955186861#section198971755122812)

* [锁屏模板](https://developer.huawei.com/consumer/cn/doc/design-guides/system-features-live-view-0000001955186861#section168294023217)

* [文本超长显示规则](https://developer.huawei.com/consumer/cn/doc/design-guides/system-features-live-view-0000001955186861#section938445193413)

## 场景节点设计要求

应用在设计实况窗场景节点时，需满足以下要求，如有其他未列举的节点，应用可根据自身实际情况增加，优先参照场景节点设计模板示例进行设计。
> 注意
>
> * 重要更新节点建议采用强提醒，即在更新实况窗时设置提醒方式为铃声、振动（云更新mute参数字段和端更新isMute参数字段），同时可在状态栏的胶囊动态效果上增加提醒（胶囊的remind参数字段，仅云更新实况支持）。

### 即时配送场景

即时配送场景，建议接入8小时内的用户订单；预约订单从骑手取货或之后节点开始创建。场景及节点请按如下要求设计：

|**场景节点**|**节点设计模板**|**节点约束**|**主要特殊场景考虑**|
|:-------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:--------------------------------------------------------------|:-------------------------|
|待支付|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/bdAbrCdVQOu3MLxviLpaXA/zh-cn_image_0000002815579056.png?HW-CC-KV=V1&HW-CC-Date=20261225T101705Z&HW-CC-Expire=31536000000&HW-CC-Sign=77D45941E7435628EC6ACF908212ECD99B087B855726AA4C2099825633A01233)|待支付状态展示不超过5分钟|用户成功取消订单，需立即结束实况窗。|
|商家待接单|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/vKeXW_wkR9y1RHfbs14U1Q/zh-cn_image_0000002843858799.png?HW-CC-KV=V1&HW-CC-Date=20261225T101705Z&HW-CC-Expire=31536000000&HW-CC-Sign=64E32208B7D4A3B3992526E790BB33418C1CF4F714107B4DA1CB99141E02B0B2)|N/A|商家取消订单场景下，需让用户及时注意到订单信息变化。|
|商家已接单|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/DwL8wl0JTJK2Z2oWJlh60g/zh-cn_image_0000002843778819.png?HW-CC-KV=V1&HW-CC-Date=20261225T101705Z&HW-CC-Expire=31536000000&HW-CC-Sign=F7901550A3AFBE2E5690BCB9F3FD20E7868C3F725D2DFC7618E5D1E7A642D42A)|提醒方式：设置铃声/振动、抢占胶囊位置动态|N/A|
|骑手取货中|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/R88BC_kHSm-9FBUb7NzvKw/zh-cn_image_0000002815739028.png?HW-CC-KV=V1&HW-CC-Date=20261225T101705Z&HW-CC-Expire=31536000000&HW-CC-Sign=D0AC83204EDFA160FAF6DA0C89B7957A3360D1B2DE6CB6CEEB5AD1E6056A0575)|N/A|N/A|
|骑手已到店|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/rroKSgRsSv6WOjc71Bs7CQ/zh-cn_image_0000002815579058.png?HW-CC-KV=V1&HW-CC-Date=20261225T101705Z&HW-CC-Expire=31536000000&HW-CC-Sign=199E2F46F1853B3272C338C6203E51110F6C63C9DD033688FB4D91DE7515819E)|N/A|N/A|
|骑手送货中|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4/v3/peobNwHmQzaZEcLB1au_3Q/zh-cn_image_0000002843858801.png?HW-CC-KV=V1&HW-CC-Date=20261225T101705Z&HW-CC-Expire=31536000000&HW-CC-Sign=5626EFC91477B0D93B469D7A843A44CB41673F2647AA4F3FAAC19AC0D9D9948F)|N/A|N/A|
|已送达/待取餐|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/x4otqZSlRUS6Xxad11OXwg/zh-cn_image_0000002843778821.png?HW-CC-KV=V1&HW-CC-Date=20261225T101705Z&HW-CC-Expire=31536000000&HW-CC-Sign=7663B046CFC993773ACB49B3244CDDE5B9D76E97239C80FF6A9D509977FAD8DA)|● 提醒方式：设置铃声/振动、胶囊自动展开为悬浮卡片动态 ● 消失机制：已送达、待取餐状态展示5分钟；商品若当面送达，立即消失|N/A|

### 打车出行场景

打车出行按照用户是否立即出发，分为即时出行场景和预约出行场景。

出行打车场景中，单个实况窗消息，每个设备每5分钟最多更新30次，每小时最多更新180次。场景及节点请按如下要求设计：

|**场景节点**|**节点设计模板**|**节点约束**|**主要特殊场景考虑**|
|:--------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:---------------------------------------------------|:----------------------------------------------------|
|叫车|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/dNwC2QaVRHWoP-jvrmOocg/zh-cn_image_0000002815739030.png?HW-CC-KV=V1&HW-CC-Date=20261225T101705Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF199A2E0250E1E746085132565C1A6678743928440702D6D8DAAB9D1A033AB5)|N/A|● 用户成功取消订单，需立即结束实况窗。 ● 预约出行场景，需计划出发前20分钟通过云创建实况窗提醒用户。|
|排队|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/HRijz9RBS3yCClEYY1j4Eg/zh-cn_image_0000002815579060.png?HW-CC-KV=V1&HW-CC-Date=20261225T101705Z&HW-CC-Expire=31536000000&HW-CC-Sign=B2E95850FD9C4CAABD7704DA6E05F8A5796D4B4AF11C3D74C3F4440DF398EF16)|N/A|N/A|
|司机正在完成上一单|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/7QV9JO4cSyadctuaVWI75A/zh-cn_image_0000002843858803.png?HW-CC-KV=V1&HW-CC-Date=20261225T101705Z&HW-CC-Expire=31536000000&HW-CC-Sign=D7743082828317051F73CA18A364ED9F9E3F1E9D472B73463970D6A181ADC2FE)|N/A|N/A|
|司机本单接驾中|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/vws-yyAQQ02Ti25_fVqKPg/zh-cn_image_0000002843778823.png?HW-CC-KV=V1&HW-CC-Date=20261225T101705Z&HW-CC-Expire=31536000000&HW-CC-Sign=BFB250B76CAE6E949B27600B1C46D1ACD15AC50D6055BC50A486B862E8AB9946)|提醒方式：设置铃声/振动、抢占胶囊位置动态|司机取消或车辆改派，需更新实况窗，并设置铃声/振动、胶囊自动展开为悬浮卡片动态，确保用户及时关注。|
|即将到达上车点|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/1t66P30kR8ONSbHxNEIl5g/zh-cn_image_0000002815739032.png?HW-CC-KV=V1&HW-CC-Date=20261225T101705Z&HW-CC-Expire=31536000000&HW-CC-Sign=06D1F4AA461A2C456F575031C50ACBAFBAB019BB6C163CC94AB6AB96F0FD6C21)|N/A|N/A|
|司机已到达|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/5Un03I1yTlaW4bxOQW_ilA/zh-cn_image_0000002815579062.png?HW-CC-KV=V1&HW-CC-Date=20261225T101705Z&HW-CC-Expire=31536000000&HW-CC-Sign=381D6699BC0CF9BBAADBE0B6114FA48F259ADF6D2BD60965680727D217B5009D)|提醒方式：设置铃声/振动、胶囊自动展开为悬浮卡片动态|N/A|
|开始前往目的地|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/fAmZXhEeSQi-7t9P41apJg/zh-cn_image_0000002843858805.png?HW-CC-KV=V1&HW-CC-Date=20261225T101705Z&HW-CC-Expire=31536000000&HW-CC-Sign=B62D7464B9CC0BF06769289E0F15E359616D44B58893C5BE3615A5ED045AA7F3)|N/A|N/A|
|行程结束|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/fJQl0oK2Q-idJcHzlmGeZg/zh-cn_image_0000002843778825.png?HW-CC-KV=V1&HW-CC-Date=20261225T101705Z&HW-CC-Expire=31536000000&HW-CC-Sign=86D38D1A3DD810C9E4F7E762A8F60FA6B92A72327969D3079CFCCC8FFD0C03BC)|● 提醒方式：设置铃声/振动、抢占胶囊位置动态 ● 消失机制：待支付状态展示5分钟；支付成功后，立即消失|N/A|

### 取餐场景

到店取餐场景及节点请按如下要求设计：

|**场景节点**|**节点设计模板**|**节点约束**|**主要特殊场景考虑**|
|:-------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------|:-----------------|
|下单成功|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/SIWGdCayQxG-kskeJVSsQA/zh-cn_image_0000002815739034.png?HW-CC-KV=V1&HW-CC-Date=20261225T101705Z&HW-CC-Expire=31536000000&HW-CC-Sign=9B5811BD960BB4BFA7FF85F294744FB457A1DD19102DFF6854CC05EAB9162C07)|N/A|用户成功取消订单，需立即结束实况窗。|
|餐品制作中|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/Vyg5XGi_TFainReChVYlNQ/zh-cn_image_0000002815579064.png?HW-CC-KV=V1&HW-CC-Date=20261225T101705Z&HW-CC-Expire=31536000000&HW-CC-Sign=857BC9E2B2B1FE23F00D562972AFB8D065BEF14E5D4ECEDA720CC5C7F2729FC4)|N/A|N/A|
|餐品制作完成|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/1Aydy3n7Q3eJGnl96ct9NQ/zh-cn_image_0000002843858807.png?HW-CC-KV=V1&HW-CC-Date=20261225T101705Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF873996F33CECC7492F211B62F84142ACF3479FFA1596AC120A54A27D65107A)|● 提醒方式：设置铃声/振动、胶囊自动展开为悬浮卡片动态 ● 消失机制：待取餐状态展示15分钟；用户取餐完成，立即消失|N/A|

### 排队场景

**就餐排队：**

就餐排队场景及节点请按如下要求设计：

|**场景节点**|**节点设计模板**|**节点约束**|**主要特殊场景考虑**|
|:-------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------------------|:-----------------|
|排队中|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/pm1jMMF0TrKV4TQURYCxdw/zh-cn_image_0000002843778827.png?HW-CC-KV=V1&HW-CC-Date=20261225T101705Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA7837516F9CAA537F61042FA968E42DE569C67D57D96F7AB478B9F0D8692076)|N/A|用户成功取消排队，需立即结束实况窗。|
|即将到号|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/NuZcsJRxTgSL2sEYmo97hw/zh-cn_image_0000002815739036.png?HW-CC-KV=V1&HW-CC-Date=20261225T101705Z&HW-CC-Expire=31536000000&HW-CC-Sign=5BBFFD6BE6112AB02E12F6A1554CEF104E752818787D152C6763487C20AB74B9)|提醒方式：设置铃声/振动、胶囊自动展开为悬浮卡片动态|N/A|
|已到号|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/nQPIV0KQQ26wARhnEP5C-w/zh-cn_image_0000002815579066.png?HW-CC-KV=V1&HW-CC-Date=20261225T101705Z&HW-CC-Expire=31536000000&HW-CC-Sign=D34D2F2D48817DC3450C86C3D28923B7B823222C265F6CD827F28D9D1E106F95)|提醒方式：设置铃声/振动、抢占胶囊位置动态|N/A|
|已过号|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/2BF7bYQtQyW2U-mCZXf5lw/zh-cn_image_0000002843858809.png?HW-CC-KV=V1&HW-CC-Date=20261225T101705Z&HW-CC-Expire=31536000000&HW-CC-Sign=138C8C06CA9492E35E119D9A9F158F64C4897A285D70AFA34D63631030B5F965)|消失机制：已过号状态展示5分钟|N/A|

**银行排队：**

银行排队场景及节点请按如下要求设计：

|**场景节点**|**节点设计模板**|**节点约束**|**主要特殊场景考虑**|
|:-------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------------------|:-------------------------------------------------|
|排队中|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/-TDiQKV3QNaeJxPYeWX_Ig/zh-cn_image_0000002843778829.png?HW-CC-KV=V1&HW-CC-Date=20261225T101705Z&HW-CC-Expire=31536000000&HW-CC-Sign=A0CF13C96B0A00025D1B0863C2A95CE642AFC55E71CD44DAA2331BE507438C50)|N/A|● 用户成功取消排队，需立即结束实况窗。 ● 预约排队的场景，办理前30分钟开始展示实况窗提醒用户。|
|已到号|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/qhwt4Te4TlasZkB77X772A/zh-cn_image_0000002815739038.png?HW-CC-KV=V1&HW-CC-Date=20261225T101705Z&HW-CC-Expire=31536000000&HW-CC-Sign=AA899197EABB529D9D56CAA46D1FC954EDA83955B8AED7418B360B2E432D5A89)|提醒方式：设置铃声/振动、胶囊自动展开为悬浮卡片动态|N/A|
|已过号|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/oQkRAAj2RBOIIpR0tGWuOg/zh-cn_image_0000002815579068.png?HW-CC-KV=V1&HW-CC-Date=20261225T101705Z&HW-CC-Expire=31536000000&HW-CC-Sign=49C1A097E448E147F7E202433D29E0F5DBFD1746C40FD643E0348C77FEEBAECE)|消失机制：已过号状态展示5分钟|N/A|

### 计时场景

计时场景，建议接入8小时内的计时场景（仅支持通过端侧创建与更新）。场景及节点请按如下要求设计：

|**场景节点**|**节点设计模板**|**主要特殊场景考虑**|
|:-------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:------------------------------------------------------------------|
|计时中|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/ClMGcxHoRa63dwola0efXg/zh-cn_image_0000002843858811.png?HW-CC-KV=V1&HW-CC-Date=20261225T101705Z&HW-CC-Expire=31536000000&HW-CC-Sign=FB610CDE890FD8179A016EAA59B760543AD46D8190C3AB93D132BE1F42EFDE1A)|● 卡片辅助区需明确展示当前处于计时中状态，不得使用可能导致用户混淆当前状态的内容。 ● 用户主动或者被动终止计时，需立即结束实况窗。|
|暂停|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/9E3Fa9i0TzCC1PsoEpFqFA/zh-cn_image_0000002843778831.png?HW-CC-KV=V1&HW-CC-Date=20261225T101705Z&HW-CC-Expire=31536000000&HW-CC-Sign=B00426595A3879D957EFD913D89EA5CFC61D1B287BBE0EF1F15DBBC83B6380B7)|卡片辅助区需明确展示当前处于暂停状态，不得使用可能导致用户混淆当前状态的内容。|

### 航班场景

航班场景在计划起飞前3个小时，开始展示实况窗。场景及节点请按如下要求设计：

|**场景节点**|**节点设计模板**|**节点约束**|**主要特殊场景考虑**|
|:-------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:--------------------------------------------|:--------------------------------------------------------------------------------------------------------------------------|
|未值机|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/d-XXsX42Rie34TtaRTU9sQ/zh-cn_image_0000002815739040.png?HW-CC-KV=V1&HW-CC-Date=20261225T101705Z&HW-CC-Expire=31536000000&HW-CC-Sign=27708EF15A1CE25971DA5BCE288BC99318A34F8ACAC6A26512635888A6A2AC2E)|如不支持在线值机选座，需提示用户现场值机|● 用户退改签场景，需结束当前实况窗，按照用户后续新的航班行程重新创建实况窗。 ● 非实际出行用户，通过应用关注某个航班的场景，可以在应用界面上关注航班信息后展示实况窗，向用户展示航班的关键变动，如开始登机、已起飞、已抵达、航班延误、航班取消等。|
|已值机|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/YQIIGb5KQu2XnTpM-GEvtA/zh-cn_image_0000002815579070.png?HW-CC-KV=V1&HW-CC-Date=20261225T101705Z&HW-CC-Expire=31536000000&HW-CC-Sign=F2BC305F3D0079284944760D94C74C97B1D84ED656CBE48A472FFABA04B4C2D0)|N/A|座位号变更，需及时更新实况窗，展示变更后的座位号信息。|
|开始登机|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/q0DF9mTYS-eJTZm2YAmXog/zh-cn_image_0000002843858813.png?HW-CC-KV=V1&HW-CC-Date=20261225T101705Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D568B827736CF9BBBE3624260F124FE8E8E901E85C11398C03AAB5CEBA2EF45)|提醒方式：设置铃声/振动、胶囊自动展开为悬浮卡片动态|N/A|
|催促登机|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/JK6OqrWgSLKFedff24S0YQ/zh-cn_image_0000002843778833.png?HW-CC-KV=V1&HW-CC-Date=20261225T101705Z&HW-CC-Expire=31536000000&HW-CC-Sign=09130A4325C31D0909FB9A16BB2A45CBACF059FCF67FDBC98D262D00DC29C5F6)|如用户已登机，则无需出现该节点|N/A|
|已登机|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/CawPYx1URmqxd_KsCXYVUA/zh-cn_image_0000002815739042.png?HW-CC-KV=V1&HW-CC-Date=20261225T101705Z&HW-CC-Expire=31536000000&HW-CC-Sign=333419307C93C061857C98F2ACEDF2B90ADD1E5922945239FD527928ADAD5028)|N/A|N/A|
|已起飞|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/08/v3/JWOKJm61S4Cpt58Owj-1sw/zh-cn_image_0000002815579072.png?HW-CC-KV=V1&HW-CC-Date=20261225T101705Z&HW-CC-Expire=31536000000&HW-CC-Sign=0A6AE3F402B5A10A1C861EFA3BF37D469F99A4082F24E9544D5643D2C40CF72E)|N/A|N/A|
|已抵达|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/H4yCLvdtSnOjFJ_wMMKIxg/zh-cn_image_0000002843858815.png?HW-CC-KV=V1&HW-CC-Date=20261225T101705Z&HW-CC-Expire=31536000000&HW-CC-Sign=9111B4D793FB991ED137588A57B03187AB74444371655702DD002DBE32C0B2F3)|消失机制：无行李场景，立即消失；有行李场景，展示30-60分钟|N/A|
|延误|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/mFnk488RQEaCLeue-xdPFQ/zh-cn_image_0000002843778835.png?HW-CC-KV=V1&HW-CC-Date=20261225T101705Z&HW-CC-Expire=31536000000&HW-CC-Sign=52CC639F86F0A8931747B1DA7D7F9032FAB284AC216C54BC16DBDACA9810DB9A)|提醒方式：设置铃声/振动、胶囊自动展开为悬浮卡片动态|延误场景，需更新扩展区标签，展示延误提示及预估晚点时间。|
|取消|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/-rranb8ER1OsUZaBAHe0bg/zh-cn_image_0000002815739044.png?HW-CC-KV=V1&HW-CC-Date=20261225T101705Z&HW-CC-Expire=31536000000&HW-CC-Sign=6DE7C1CB76D63EEA96D238D8702C3CC30559FFD724EEB982D81B64838298394C)|● 提醒方式：设置铃声/振动、胶囊自动展开为悬浮卡片动态 ● 消失机制：展示不超过30分钟|航班取消、航班中转、航班返航、航班备降、航班失联、航班失事等场景，建议应用在规划实况窗时，同步考虑并提交上述特殊场景方案。|
|登机口变更|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/C6FsCD8SQeeaJC9R1o7qEA/zh-cn_image_0000002815579074.png?HW-CC-KV=V1&HW-CC-Date=20261225T101705Z&HW-CC-Expire=31536000000&HW-CC-Sign=CF8B8593C5CA40541640BBFE5B9EA74ED343F4C713F5A3A53A2E59B13D25FD36)|提醒方式：设置铃声、振动，胶囊自动展开为悬浮卡片动态|登机口变更，需及时更新实况窗，并设置消息提醒，展示变更后的登机口信息。|

### 高铁场景

在计划出发前1个小时，开始展示实况窗通知。

|**场景节点**|**节点设计模板**|**节点约束**|**主要特殊场景考虑**|
|:-------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|计划出发|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/vWsYlyMxSAC8HRtZ57taiA/zh-cn_image_0000002843858817.png?HW-CC-KV=V1&HW-CC-Date=20261225T101705Z&HW-CC-Expire=31536000000&HW-CC-Sign=4CEFEBEBD8668846ED674FD1BBBE54373A6062BF82F154A5D4C8340B71536FE7)|N/A|● 高铁晚点，需更新消息，展示延误提示，展示预估出发时间。 ● 临时停车，需更新消息，展示停车提示，及时告知用户关键信息（如停车原因、预估出发时间）。 ● 高铁取消，需更新消息，展示取消提示，及时告知用户高铁关键信息。 ● 用户改签：用户改签后，以最新的行程展示在实况窗中，并取消已经过期的行程。 ● 用户退票：用户取消行程后，结束正在展示中的实况窗。|

### 共享租赁场景

共享租赁，建议接入8小时内的租赁场景。

|**场景节点**|**节点设计模板**|**节点约束**|**主要特殊场景考虑**|
|:-------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------------------|:------------------------------|
|待支付|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/54pwV79PRtivTRIgGqor-w/zh-cn_image_0000002843778837.png?HW-CC-KV=V1&HW-CC-Date=20261225T101705Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD1B86C410BF5CD0A227681DD93476AFF424E7CFC2B4AF348E98FCE756C9717A)|N/A|用户临时暂停租赁场景，需让用户及时感知租赁状态变化。|
|租赁中|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a/v3/nyX26CNAR2eCO34eMJrTTg/zh-cn_image_0000002815739046.png?HW-CC-KV=V1&HW-CC-Date=20261225T101705Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F628B1554A13E7704FD37E72BFBA579FD424275EFEBECE237B7D3AC07A96277)|N/A|N/A|
|租赁异常|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/rPplmY-FR5yw3mCFBXxjow/zh-cn_image_0000002815579076.png?HW-CC-KV=V1&HW-CC-Date=20261225T101705Z&HW-CC-Expire=31536000000&HW-CC-Sign=FC204CE2E565A46DB13979DA6F0DE271F2A32EB0D47F4FDC826C5FEE39C97AAC)|提醒方式：设置铃声/振动、胶囊自动展开为悬浮卡片动态|用户租赁物品故障或因其他原因导致无法正常租赁，需及时告知用户。|

### 运动锻炼场景

|**场景节点**|**节点设计模板**|**主要特殊场景考虑**|
|:-------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------|
|运动中|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/tgRLrXnBT2mqZSPr5WRzww/zh-cn_image_0000002843858819.png?HW-CC-KV=V1&HW-CC-Date=20261225T101705Z&HW-CC-Expire=31536000000&HW-CC-Sign=D8D82B65EC13915DA2225C0EE9E35915EFDA17BCA50B704247A445783CCC23FB)|运动中断或暂停时，需及时告知用户。|
|运动暂停|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/LaG8RYd9Sn6REXCcCjmwzw/zh-cn_image_0000002843778839.png?HW-CC-KV=V1&HW-CC-Date=20261225T101705Z&HW-CC-Expire=31536000000&HW-CC-Sign=995D069C3992EA43B0CE2B9F3041714868BA2AA9AD78A9ED064424FD7C0B7D07)|运动出现异常状态时，需及时告知用户。|

### 导航场景

|**场景节点**|**节点设计模板**|**主要特殊场景考虑**|
|:-------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:--------------------|
|导航中|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/X5K0BotEQ3an__qISHe-aA/zh-cn_image_0000002815739048.png?HW-CC-KV=V1&HW-CC-Date=20261225T101705Z&HW-CC-Expire=31536000000&HW-CC-Sign=325E0E94B56B1D53D2DDD197A00F8FBAF9D50BD773DF56C375A34FF89DBE358B)|变更路线后，需及时告知用户最新的导航路线。|

### 打卡场景

|**建议展示的关键信息**|**主要特殊场景考虑**|**建议设置提醒的关键节点**|
|:----------------|:---------------------------------------------------------------------|:--------------|
|● 打卡地点信息 ● 打卡截止时间|● 上班到达打卡范围，需及时推送实况窗提醒用户打卡 ● 下班离开办公区域，需及时推送实况窗提醒用户打卡 ● 用户完成打卡后，需及时结束实况窗|● 提醒打卡 ● 打卡成功|

### 快递场景

|**建议展示的关键信息**|**主要特殊场景考虑**|**建议设置提醒的关键节点**|
|:-------------|:------------------------------------------------------|:--------------|
|● 取件位置 ● 待取件个数|● 用户有快递待取件，且到达快递寄存点附近，需及时推送实况窗提醒用户取件 ● 用户完成取件后，需及时结束实况窗|● 提醒取件 ● 取件完成|

### 进度类型场景

|**建议展示的关键信息**|**主要特殊场景考虑**|**建议设置提醒的关键节点**|
|:---------------------------------|:---------------------------------------------------------|:--------------|
|● 用户操作场景(如上传中/下载中、导入中/导出中) ● 进度百分比|● 用户主动或因其他异常原因导致上传/下载中断，需要及时告知用户 ● 整个过程中关键节点的进度完成，需要及时告知用户|● 进度中断 ● 进度完成|

### 赛事比分场景

|**建议展示的关键信息**|**主要特殊场景考虑**|**建议设置提醒的关键节点**|
|:-----------------------------------|:-------------------------|:--------------------------|
|● 赛事名称及场次 ● 赛事双方队伍名称 ● 赛事比分 ● 赛事进程时间|● 赛事中断或暂停以及继续开始比赛时，需及时告知用户|● 比赛开始 ● 比赛暂停 ● 比赛继续 ● 比赛结束|

### 金融交易场景

|**建议展示的关键信息**|**主要特殊场景考虑**|**建议设置提醒的关键节点**|
|:-----------------------------------------------------------------|:---------------------------------------------------------------------|:-----------------|
|● 股票编号，股票名称，买入/卖出股数 ● 实时价格曲线 ● 用户操作场景（如报单买入/卖出） ● 委托价、现价、成交价、废单等信息|● 用户报单买入/卖出后，需要及时告知用户 ● 部分成交后，需要及时告知用户 ● 全部成交后，需要及时告知用户 ● 废单后，需及时结束实况窗|● 全部成交/部分成交时 ● 废单时|

### 课程提醒场景

|**场景节点**|**节点设计模板**|**节点约束**|**主要特殊场景考虑**|
|:-------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:--------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------|
|课程即将开始|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/A1OZsH-pQPC5He3C8Z5VnQ/zh-cn_image_0000002815579078.png?HW-CC-KV=V1&HW-CC-Date=20261225T101705Z&HW-CC-Expire=31536000000&HW-CC-Sign=8A3AE2B543FCC4EAACB02A50C210B0631D4D6B16D2B6AAA258A55DB1C2B3B121)|课程开始最多提前30分钟创建卡片；需要用户主动在应用内点击订阅开关|● 上课地点发生变化时，需要及时告知用户 ● 课程开始后，需要及时结束实况窗 ● 建议[通过Push Kit创建实况窗](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/push-update-liveview)|
|课程进行中|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/0BWWgW1zTYuSsJevGoPNoQ/zh-cn_image_0000002843858821.png?HW-CC-KV=V1&HW-CC-Date=20261225T101705Z&HW-CC-Expire=31536000000&HW-CC-Sign=CB891AE1985B0A90AC88957A49F9B79D9405F08221EFC839A6B7173A4883C6D6)|课程开始后五分钟内，卡片自动关闭|N/A|


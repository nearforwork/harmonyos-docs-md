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
|待支付|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/yxAaqqmvSaqEGSKEytvmeA/zh-cn_image_0000002797992772.png?HW-CC-KV=V1&HW-CC-Date=20261130T072729Z&HW-CC-Expire=31536000000&HW-CC-Sign=542D1FF7F770E20507FDFD68FA1879ED9B727D5F90D777BB93FD0AA9DB102E8C)|待支付状态展示不超过5分钟|用户成功取消订单，需立即结束实况窗。|
|商家待接单|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/Y10Z-gIERm-6VQ2vjzh7Bw/zh-cn_image_0000002826632639.png?HW-CC-KV=V1&HW-CC-Date=20261130T072729Z&HW-CC-Expire=31536000000&HW-CC-Sign=D1D70D36A0A541188C9AE5ADC5CC77421D30A2D874BBA80DF0F0564D2D682D65)|N/A|商家取消订单场景下，需让用户及时注意到订单信息变化。|
|商家已接单|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/fDsITRV0QC-Tw_vV6HB3-Q/zh-cn_image_0000002826512697.png?HW-CC-KV=V1&HW-CC-Date=20261130T072729Z&HW-CC-Expire=31536000000&HW-CC-Sign=54C45616ABCBD7C5AC2F90DD9D7DBDC8A44138AA517339E6F28342B32EA54045)|提醒方式：设置铃声/振动、抢占胶囊位置动态|N/A|
|骑手取货中|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/MurbnfDrQ4W11HXabGHzaQ/zh-cn_image_0000002798152702.png?HW-CC-KV=V1&HW-CC-Date=20261130T072729Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E96B2546DA1C172AA35A59831F1C30411BDB1A2F5D624825CD7185E82147A17)|N/A|N/A|
|骑手已到店|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/-B1pFubUSLK23g14iC0viA/zh-cn_image_0000002797992774.png?HW-CC-KV=V1&HW-CC-Date=20261130T072729Z&HW-CC-Expire=31536000000&HW-CC-Sign=199E5EB470128DCC418F047D2D34D0BEC03F3663B5B9836BF1D2D2A2D636B7ED)|N/A|N/A|
|骑手送货中|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/CSb3ZMAaQ9mA3gcNeU_GtQ/zh-cn_image_0000002826632641.png?HW-CC-KV=V1&HW-CC-Date=20261130T072729Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D01581825172A9E18ABA10EB0B768202DB0C6546AF3A6E0FA94379B5BB03E55)|N/A|N/A|
|已送达/待取餐|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/QCLx9o8XQyu3AFkjukXRQQ/zh-cn_image_0000002826512699.png?HW-CC-KV=V1&HW-CC-Date=20261130T072729Z&HW-CC-Expire=31536000000&HW-CC-Sign=735B6EEC3C5541D745F0C0B58D6A27B56586FE0C5A0472F33F319C17356FB2D8)|● 提醒方式：设置铃声/振动、胶囊自动展开为悬浮卡片动态 ● 消失机制：已送达、待取餐状态展示5分钟；商品若当面送达，立即消失|N/A|

### 打车出行场景

打车出行按照用户是否立即出发，分为即时出行场景和预约出行场景。

出行打车场景中，单个实况窗消息，每个设备每5分钟最多更新30次，每小时最多更新180次。场景及节点请按如下要求设计：

|**场景节点**|**节点设计模板**|**节点约束**|**主要特殊场景考虑**|
|:--------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:---------------------------------------------------|:----------------------------------------------------|
|叫车|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/qLN_cBXqQoi5aWnfoC8-lw/zh-cn_image_0000002798152704.png?HW-CC-KV=V1&HW-CC-Date=20261130T072729Z&HW-CC-Expire=31536000000&HW-CC-Sign=74825582FEC58E2C4FBFC155DECBDA08455C7670AD7F4B81B36773C91CA739BC)|N/A|● 用户成功取消订单，需立即结束实况窗。 ● 预约出行场景，需计划出发前20分钟通过云创建实况窗提醒用户。|
|排队|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/HWyxedIvTwy2nW5M-s7Mrg/zh-cn_image_0000002797992776.png?HW-CC-KV=V1&HW-CC-Date=20261130T072729Z&HW-CC-Expire=31536000000&HW-CC-Sign=F3DCA2B1E9A6BB2B748AA086B89645A571CC3FB0CDE5D4272204E51D187F6771)|N/A|N/A|
|司机正在完成上一单|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/uYw0A94PRlCeBEZLW5JjPg/zh-cn_image_0000002826632643.png?HW-CC-KV=V1&HW-CC-Date=20261130T072729Z&HW-CC-Expire=31536000000&HW-CC-Sign=0257E19FB4840135E7B0578D40334050597B49CBD85C5771C929C5BE0F34CD35)|N/A|N/A|
|司机本单接驾中|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/Tbs4Ev_gQ6K-Et6GqPtAEw/zh-cn_image_0000002826512701.png?HW-CC-KV=V1&HW-CC-Date=20261130T072729Z&HW-CC-Expire=31536000000&HW-CC-Sign=6584235CF67D93426D9F21C3D9141BA8D94FB1912927DFA6E8E2D1C1DB7288AD)|提醒方式：设置铃声/振动、抢占胶囊位置动态|司机取消或车辆改派，需更新实况窗，并设置铃声/振动、胶囊自动展开为悬浮卡片动态，确保用户及时关注。|
|即将到达上车点|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/i5CDoosjQr-pp7mj3rzX2A/zh-cn_image_0000002798152706.png?HW-CC-KV=V1&HW-CC-Date=20261130T072729Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C4FB2D2A251103B0D2A07C922579AC8342595A155AD88D678A18025B175323D)|N/A|N/A|
|司机已到达|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/l2AC3UdaQ7GdX73wMpongA/zh-cn_image_0000002797992778.png?HW-CC-KV=V1&HW-CC-Date=20261130T072729Z&HW-CC-Expire=31536000000&HW-CC-Sign=09CE93DA6D548740371C340C171AC1B4F78A48EC9F53215DC5AD70C8E62B0908)|提醒方式：设置铃声/振动、胶囊自动展开为悬浮卡片动态|N/A|
|开始前往目的地|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/5LQDoQmtQy68E7BpdSSdkA/zh-cn_image_0000002826632645.png?HW-CC-KV=V1&HW-CC-Date=20261130T072729Z&HW-CC-Expire=31536000000&HW-CC-Sign=28D85E5ADF1044C8EACC2C29890A8F16698304CE14EBB99F3C5D9B7636DBC3DD)|N/A|N/A|
|行程结束|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/ZcZCGN3zSrO4s81boXzDrw/zh-cn_image_0000002826512703.png?HW-CC-KV=V1&HW-CC-Date=20261130T072729Z&HW-CC-Expire=31536000000&HW-CC-Sign=47CEE6CC1FF26C2920D1482B34EB671C8EC0C02ADC9096F77276187B50EEDE4D)|● 提醒方式：设置铃声/振动、抢占胶囊位置动态 ● 消失机制：待支付状态展示5分钟；支付成功后，立即消失|N/A|

### 取餐场景

到店取餐场景及节点请按如下要求设计：

|**场景节点**|**节点设计模板**|**节点约束**|**主要特殊场景考虑**|
|:-------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------|:-----------------|
|下单成功|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/7TOsc9j4Sg-qFoiVeCrPlw/zh-cn_image_0000002798152708.png?HW-CC-KV=V1&HW-CC-Date=20261130T072729Z&HW-CC-Expire=31536000000&HW-CC-Sign=58A604D5CEBB53B0339199537874608A6A214D0C36C2C8B76C7FFD27A05FB155)|N/A|用户成功取消订单，需立即结束实况窗。|
|餐品制作中|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/LP0HHxaETkK-f8zYA51OiA/zh-cn_image_0000002797992780.png?HW-CC-KV=V1&HW-CC-Date=20261130T072729Z&HW-CC-Expire=31536000000&HW-CC-Sign=C0469BDD771E2F37FC26EF8EED18749F96A75A54C7F9D7E3B384DC1D10DCA89A)|N/A|N/A|
|餐品制作完成|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/jJU9M6U5QkWp-1PRNO1Mng/zh-cn_image_0000002826632647.png?HW-CC-KV=V1&HW-CC-Date=20261130T072729Z&HW-CC-Expire=31536000000&HW-CC-Sign=0F946FE508799FBE057621680B3236DFD526118F296AB14B69691F350067F910)|● 提醒方式：设置铃声/振动、胶囊自动展开为悬浮卡片动态 ● 消失机制：待取餐状态展示15分钟；用户取餐完成，立即消失|N/A|

### 排队场景

**就餐排队：**

就餐排队场景及节点请按如下要求设计：

|**场景节点**|**节点设计模板**|**节点约束**|**主要特殊场景考虑**|
|:-------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------------------|:-----------------|
|排队中|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/4MvB-OVWR9iB8Askjj8RdA/zh-cn_image_0000002826512705.png?HW-CC-KV=V1&HW-CC-Date=20261130T072729Z&HW-CC-Expire=31536000000&HW-CC-Sign=17F49DA06FC64D8271F9706E4E3DECC1ECA320FA6145E6DA006BB690C818F2DC)|N/A|用户成功取消排队，需立即结束实况窗。|
|即将到号|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/yv-x3rFHTZyLVe_APvDWSw/zh-cn_image_0000002798152710.png?HW-CC-KV=V1&HW-CC-Date=20261130T072729Z&HW-CC-Expire=31536000000&HW-CC-Sign=F189C0BF879EF6C30EAE9F2B0E60CD51A4B53F95D15529CA9B3499DBA8EB041B)|提醒方式：设置铃声/振动、胶囊自动展开为悬浮卡片动态|N/A|
|已到号|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/e7WFP7QBQdq82L4tReZjlA/zh-cn_image_0000002797992782.png?HW-CC-KV=V1&HW-CC-Date=20261130T072729Z&HW-CC-Expire=31536000000&HW-CC-Sign=0F7EBD66324AD7F9025C12E4058E412E9AAA12411F9245CE0BC0AD41E26DFDC5)|提醒方式：设置铃声/振动、抢占胶囊位置动态|N/A|
|已过号|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/sBxoz7oTTLKyAxKYicADSA/zh-cn_image_0000002826632649.png?HW-CC-KV=V1&HW-CC-Date=20261130T072729Z&HW-CC-Expire=31536000000&HW-CC-Sign=DB49276D9A571F46414FE39DC1F85F32118744789737E342E22521BFFADD4D3D)|消失机制：已过号状态展示5分钟|N/A|

**银行排队：**

银行排队场景及节点请按如下要求设计：

|**场景节点**|**节点设计模板**|**节点约束**|**主要特殊场景考虑**|
|:-------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------------------|:-------------------------------------------------|
|排队中|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/yJpNIKWGT-uzL36hYD6iAw/zh-cn_image_0000002826512707.png?HW-CC-KV=V1&HW-CC-Date=20261130T072729Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC0E5C920A76E8C7ACA7CE84774466CE49AE55928F0896AEA46418B1B619838D)|N/A|● 用户成功取消排队，需立即结束实况窗。 ● 预约排队的场景，办理前30分钟开始展示实况窗提醒用户。|
|已到号|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/YO_qcNTxRt-TenjE8hybzg/zh-cn_image_0000002798152712.png?HW-CC-KV=V1&HW-CC-Date=20261130T072729Z&HW-CC-Expire=31536000000&HW-CC-Sign=79FD95AD384D4995E9605C51F568A699C4781BB8B607DB28AF388CC83A268AC8)|提醒方式：设置铃声/振动、胶囊自动展开为悬浮卡片动态|N/A|
|已过号|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/yVwZdX4wTdqETnL9GjlGFw/zh-cn_image_0000002797992784.png?HW-CC-KV=V1&HW-CC-Date=20261130T072729Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C59FB74755CB2867DA5A2958BD282F1FB8DE042346F6052A0CD3AD15AC6AFA8)|消失机制：已过号状态展示5分钟|N/A|

### 计时场景

计时场景，建议接入8小时内的计时场景（仅支持通过端侧创建与更新）。场景及节点请按如下要求设计：

|**场景节点**|**节点设计模板**|**主要特殊场景考虑**|
|:-------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:------------------------------------------------------------------|
|计时中|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/jN6ELom3RzSXEqvErqJZAQ/zh-cn_image_0000002826632651.png?HW-CC-KV=V1&HW-CC-Date=20261130T072729Z&HW-CC-Expire=31536000000&HW-CC-Sign=797BB4CC84401DD8C6C154712F72C903525F55F5C22E681A43B6595FCCF5F5E6)|● 卡片辅助区需明确展示当前处于计时中状态，不得使用可能导致用户混淆当前状态的内容。 ● 用户主动或者被动终止计时，需立即结束实况窗。|
|暂停|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/Gz25oraMTUyJpnaQXQYNbA/zh-cn_image_0000002826512709.png?HW-CC-KV=V1&HW-CC-Date=20261130T072729Z&HW-CC-Expire=31536000000&HW-CC-Sign=41812594882D6993A2AA5F229AB9519AD1C243C79A4ED6989D347D45EFA73F09)|卡片辅助区需明确展示当前处于暂停状态，不得使用可能导致用户混淆当前状态的内容。|

### 航班场景

航班场景在计划起飞前3个小时，开始展示实况窗。场景及节点请按如下要求设计：

|**场景节点**|**节点设计模板**|**节点约束**|**主要特殊场景考虑**|
|:-------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:--------------------------------------------|:--------------------------------------------------------------------------------------------------------------------------|
|未值机|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/lMSlDn8hQVS8Zg3UXdeXog/zh-cn_image_0000002798152714.png?HW-CC-KV=V1&HW-CC-Date=20261130T072729Z&HW-CC-Expire=31536000000&HW-CC-Sign=84EF890A05F4FABBCFC8F90BE000069CA2B34C5661102292ADF0E7A96362659C)|如不支持在线值机选座，需提示用户现场值机|● 用户退改签场景，需结束当前实况窗，按照用户后续新的航班行程重新创建实况窗。 ● 非实际出行用户，通过应用关注某个航班的场景，可以在应用界面上关注航班信息后展示实况窗，向用户展示航班的关键变动，如开始登机、已起飞、已抵达、航班延误、航班取消等。|
|已值机|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/LtCCGD2CSEOYPlD6BFMr9g/zh-cn_image_0000002797992786.png?HW-CC-KV=V1&HW-CC-Date=20261130T072729Z&HW-CC-Expire=31536000000&HW-CC-Sign=1192BB4364EF8688FF4F2427A6F14CDC543BA953F6104FF524467F8A495B9278)|N/A|座位号变更，需及时更新实况窗，展示变更后的座位号信息。|
|开始登机|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/4C4wt1ETSnqsiHcscoG8Bw/zh-cn_image_0000002826632653.png?HW-CC-KV=V1&HW-CC-Date=20261130T072729Z&HW-CC-Expire=31536000000&HW-CC-Sign=DFFC8A086D733799E022846B41C0DE83695369F5848C98400F2CE2E888123968)|提醒方式：设置铃声/振动、胶囊自动展开为悬浮卡片动态|N/A|
|催促登机|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/nVuzEsFySKSdCpOgvtAQPA/zh-cn_image_0000002826512711.png?HW-CC-KV=V1&HW-CC-Date=20261130T072729Z&HW-CC-Expire=31536000000&HW-CC-Sign=382C4533AA84B1A4D3CBC029BEB9B6A66953F3F71438FC40A4DF3979BB4BA963)|如用户已登机，则无需出现该节点|N/A|
|已登机|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/eRgXvP6-Qt6YUpxWJV9QPw/zh-cn_image_0000002798152716.png?HW-CC-KV=V1&HW-CC-Date=20261130T072729Z&HW-CC-Expire=31536000000&HW-CC-Sign=C1E6583F0FD8B1E8BB1A2AE5340644593D71995FD7D6399AAF8A6695C7D45022)|N/A|N/A|
|已起飞|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/zZYB7xA9QHa2K199tifAIw/zh-cn_image_0000002797992788.png?HW-CC-KV=V1&HW-CC-Date=20261130T072729Z&HW-CC-Expire=31536000000&HW-CC-Sign=1A1662411E6C0FA0C75D4FA8F11B33AE3445BF67D3F47C492421860C8B405AA8)|N/A|N/A|
|已抵达|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0c/v3/tbnOXlvZTZmvrn6VWHOCbw/zh-cn_image_0000002826632655.png?HW-CC-KV=V1&HW-CC-Date=20261130T072729Z&HW-CC-Expire=31536000000&HW-CC-Sign=D534850D280CE908E48A5303EF155F765A950E78980257074B728D6ABB3C63C2)|消失机制：无行李场景，立即消失；有行李场景，展示30-60分钟|N/A|
|延误|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/i5bgxY46SfSSxizKzodUiQ/zh-cn_image_0000002826512713.png?HW-CC-KV=V1&HW-CC-Date=20261130T072729Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B6D5A807E276F7997629CC05F45C57A5CC9F06153EB6DEA950A549E36F0F6F1)|提醒方式：设置铃声/振动、胶囊自动展开为悬浮卡片动态|延误场景，需更新扩展区标签，展示延误提示及预估晚点时间。|
|取消|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/urh7lXoHSLqOuFZK0gLMOw/zh-cn_image_0000002798152718.png?HW-CC-KV=V1&HW-CC-Date=20261130T072729Z&HW-CC-Expire=31536000000&HW-CC-Sign=2D59872640CA32C8AC5BCDBD777AE474B77761ADA55747F59645B4BE8D7E9FBA)|● 提醒方式：设置铃声/振动、胶囊自动展开为悬浮卡片动态 ● 消失机制：展示不超过30分钟|航班取消、航班中转、航班返航、航班备降、航班失联、航班失事等场景，建议应用在规划实况窗时，同步考虑并提交上述特殊场景方案。|
|登机口变更|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/5NggFqE9SDSre0_61cVSMQ/zh-cn_image_0000002797992790.png?HW-CC-KV=V1&HW-CC-Date=20261130T072729Z&HW-CC-Expire=31536000000&HW-CC-Sign=781B7EB3C3F9C7E3A9CF547085889F835D05B8394F58836C3E3D22C48327C147)|提醒方式：设置铃声、振动，胶囊自动展开为悬浮卡片动态|登机口变更，需及时更新实况窗，并设置消息提醒，展示变更后的登机口信息。|

### 高铁场景

在计划出发前1个小时，开始展示实况窗通知。

|**场景节点**|**节点设计模板**|**节点约束**|**主要特殊场景考虑**|
|:-------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|计划出发|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/qWxMfrGQS6uaXoO10kd_OA/zh-cn_image_0000002826632657.png?HW-CC-KV=V1&HW-CC-Date=20261130T072729Z&HW-CC-Expire=31536000000&HW-CC-Sign=7090ECCEEE98BEA9164767ADA3B60025CB613885BE6011064D917550D9B1C283)|N/A|● 高铁晚点，需更新消息，展示延误提示，展示预估出发时间。 ● 临时停车，需更新消息，展示停车提示，及时告知用户关键信息（如停车原因、预估出发时间）。 ● 高铁取消，需更新消息，展示取消提示，及时告知用户高铁关键信息。 ● 用户改签：用户改签后，以最新的行程展示在实况窗中，并取消已经过期的行程。 ● 用户退票：用户取消行程后，结束正在展示中的实况窗。|

### 共享租赁场景

共享租赁，建议接入8小时内的租赁场景。

|**场景节点**|**节点设计模板**|**节点约束**|**主要特殊场景考虑**|
|:-------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------------------|:------------------------------|
|待支付|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/1lAW9rVlR0OuB0qc5ikwng/zh-cn_image_0000002826512715.png?HW-CC-KV=V1&HW-CC-Date=20261130T072729Z&HW-CC-Expire=31536000000&HW-CC-Sign=69E50C54A32FC833A38C2F6B426ACA51BE88DA2E29EB2D9EFB6A320B5171151C)|N/A|用户临时暂停租赁场景，需让用户及时感知租赁状态变化。|
|租赁中|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/aM995vBzQauE_Y_7XZ8xcQ/zh-cn_image_0000002798152720.png?HW-CC-KV=V1&HW-CC-Date=20261130T072729Z&HW-CC-Expire=31536000000&HW-CC-Sign=DBDF8A35BCA6B628EFF2B6092F35E1AE9663456970A33980500A8A9950D3FC6C)|N/A|N/A|
|租赁异常|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/HyrlaS5nT2Gn_4wV7pSM_g/zh-cn_image_0000002797992792.png?HW-CC-KV=V1&HW-CC-Date=20261130T072729Z&HW-CC-Expire=31536000000&HW-CC-Sign=744E9E3715E39C5EC1CD769BA03FDEE795F7272E9A616C5437B9ACA724619D39)|提醒方式：设置铃声/振动、胶囊自动展开为悬浮卡片动态|用户租赁物品故障或因其他原因导致无法正常租赁，需及时告知用户。|

### 运动锻炼场景

|**场景节点**|**节点设计模板**|**主要特殊场景考虑**|
|:-------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------|
|运动中|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/5HsDWmvtR6aQwvRpUTjZ9Q/zh-cn_image_0000002826632659.png?HW-CC-KV=V1&HW-CC-Date=20261130T072729Z&HW-CC-Expire=31536000000&HW-CC-Sign=8BF81A7147BFFC0E26E97DDC8E92E58AF4055603416B50BB257AB99AC86E581B)|运动中断或暂停时，需及时告知用户。|
|运动暂停|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/An-OseNsRf-wbJAt7ApqaQ/zh-cn_image_0000002826512717.png?HW-CC-KV=V1&HW-CC-Date=20261130T072729Z&HW-CC-Expire=31536000000&HW-CC-Sign=699FEE0926C29749753D27A1B0C83EB192BE779ACE75FE0DC11FB0F4AC7AC971)|运动出现异常状态时，需及时告知用户。|

### 导航场景

|**场景节点**|**节点设计模板**|**主要特殊场景考虑**|
|:-------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:--------------------|
|导航中|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/twvsiyEGSq-AaQkY14_u6Q/zh-cn_image_0000002798152722.png?HW-CC-KV=V1&HW-CC-Date=20261130T072729Z&HW-CC-Expire=31536000000&HW-CC-Sign=95BEAEC855CB3A6A25E4E74C8B816A55253C24F3AC971336AC018625EC5BF8C8)|变更路线后，需及时告知用户最新的导航路线。|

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


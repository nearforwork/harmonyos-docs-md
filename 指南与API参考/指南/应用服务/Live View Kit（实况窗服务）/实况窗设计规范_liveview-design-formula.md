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
|待支付|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/DRa8q1x8RfaibGosG0bdPw/zh-cn_image_0000002840745921.png?HW-CC-KV=V1&HW-CC-Date=20261221T083100Z&HW-CC-Expire=31536000000&HW-CC-Sign=6759C1EC3BA50A74E8BC632F959218509060436A7CD1326215208FE6828F389B)|待支付状态展示不超过5分钟|用户成功取消订单，需立即结束实况窗。|
|商家待接单|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/dsESwZUkRKiJu6-SRrmrBQ/zh-cn_image_0000002840625931.png?HW-CC-KV=V1&HW-CC-Date=20261221T083100Z&HW-CC-Expire=31536000000&HW-CC-Sign=61702B27EEE2D7EDB1AE90943A1B65041470D1278BED84D3B861A89AFB74392D)|N/A|商家取消订单场景下，需让用户及时注意到订单信息变化。|
|商家已接单|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/GOZN5ifJSsqo8EyWI7YSJw/zh-cn_image_0000002812586076.png?HW-CC-KV=V1&HW-CC-Date=20261221T083100Z&HW-CC-Expire=31536000000&HW-CC-Sign=97509312AF208E2460286CA660B5F9BB67892AA570DC76F6DC0718617747C349)|提醒方式：设置铃声/振动、抢占胶囊位置动态|N/A|
|骑手取货中|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/SNszNlcnSUK34Butb9LGew/zh-cn_image_0000002812746080.png?HW-CC-KV=V1&HW-CC-Date=20261221T083100Z&HW-CC-Expire=31536000000&HW-CC-Sign=45E3E65017FFE1EB5B21F4C0501B6EBF6484636D7DE927A0C0C409B3A8900076)|N/A|N/A|
|骑手已到店|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1/v3/hUrvmr9vRZCWAshCdtGdIA/zh-cn_image_0000002840745923.png?HW-CC-KV=V1&HW-CC-Date=20261221T083100Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C632329CE9D6262950444B9ECD987272C86F2343B28CCA9D77225D5E952FB39)|N/A|N/A|
|骑手送货中|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/VmbLpJ4FQsKAvyWMxUlSXQ/zh-cn_image_0000002840625933.png?HW-CC-KV=V1&HW-CC-Date=20261221T083100Z&HW-CC-Expire=31536000000&HW-CC-Sign=70D7E36FD75E8A48E0ED876B202A6FC56E62898A9F4DDFAB4CDF68C9E09CED0A)|N/A|N/A|
|已送达/待取餐|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/uvSxmvgjTsOJBcE41z8bkA/zh-cn_image_0000002812586078.png?HW-CC-KV=V1&HW-CC-Date=20261221T083100Z&HW-CC-Expire=31536000000&HW-CC-Sign=A783CF8D2E3A9C30B763F23596382455EBDAF79B44EE9FDC39FB620A3E437F05)|● 提醒方式：设置铃声/振动、胶囊自动展开为悬浮卡片动态 ● 消失机制：已送达、待取餐状态展示5分钟；商品若当面送达，立即消失|N/A|

### 打车出行场景

打车出行按照用户是否立即出发，分为即时出行场景和预约出行场景。

出行打车场景中，单个实况窗消息，每个设备每5分钟最多更新30次，每小时最多更新180次。场景及节点请按如下要求设计：

|**场景节点**|**节点设计模板**|**节点约束**|**主要特殊场景考虑**|
|:--------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:---------------------------------------------------|:----------------------------------------------------|
|叫车|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/PQhf6WG1SP-Uw5AnKl7lyQ/zh-cn_image_0000002812746082.png?HW-CC-KV=V1&HW-CC-Date=20261221T083100Z&HW-CC-Expire=31536000000&HW-CC-Sign=17114AAC4DE76E6B8383CAF45164A09A8210116CE5BE0326FCFD3F47CB04C9D2)|N/A|● 用户成功取消订单，需立即结束实况窗。 ● 预约出行场景，需计划出发前20分钟通过云创建实况窗提醒用户。|
|排队|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/X8xrWNEMQFeMVdwsWZ85oQ/zh-cn_image_0000002840745925.png?HW-CC-KV=V1&HW-CC-Date=20261221T083100Z&HW-CC-Expire=31536000000&HW-CC-Sign=35B7EF54EE0B67D1C826EAD12F7541F03759B47775D3BF74D5BDF56ECE50AE91)|N/A|N/A|
|司机正在完成上一单|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/n3Z9_glCTA28zucBi-NyVQ/zh-cn_image_0000002840625935.png?HW-CC-KV=V1&HW-CC-Date=20261221T083100Z&HW-CC-Expire=31536000000&HW-CC-Sign=AC454C37E3A6BA3011B1094454757709316D00BF06B69AFFD0AC9268355DE7FA)|N/A|N/A|
|司机本单接驾中|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/7aLDoQ64S_uzzSswzVtF9A/zh-cn_image_0000002812586080.png?HW-CC-KV=V1&HW-CC-Date=20261221T083100Z&HW-CC-Expire=31536000000&HW-CC-Sign=D0992A633CC171F76C6C895B5B037789C05E263E8FE04FBDD8E38B1F07CF9CE7)|提醒方式：设置铃声/振动、抢占胶囊位置动态|司机取消或车辆改派，需更新实况窗，并设置铃声/振动、胶囊自动展开为悬浮卡片动态，确保用户及时关注。|
|即将到达上车点|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/XXBOXJcHRf6vdPx2ztw48A/zh-cn_image_0000002812746084.png?HW-CC-KV=V1&HW-CC-Date=20261221T083100Z&HW-CC-Expire=31536000000&HW-CC-Sign=066E1E993C2C27F755AFAD754742DAA5D8F4B343B0882E3751D8D25F7A4DC409)|N/A|N/A|
|司机已到达|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/I_ayXd02R_CeuxorldU7Zw/zh-cn_image_0000002840745927.png?HW-CC-KV=V1&HW-CC-Date=20261221T083100Z&HW-CC-Expire=31536000000&HW-CC-Sign=8B8A65A633F8320E27972514DBD1A1B524D54D1DC9B3236A046879369868E0A7)|提醒方式：设置铃声/振动、胶囊自动展开为悬浮卡片动态|N/A|
|开始前往目的地|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/hc7x0YoBSPKT9yxiJ4Gd_Q/zh-cn_image_0000002840625937.png?HW-CC-KV=V1&HW-CC-Date=20261221T083100Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC1EFC9E69949459578F6306D749E5D8A7ADA1412855F68EF01D63F34CED60C5)|N/A|N/A|
|行程结束|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/04/v3/p5rVbQ1yR-SPKTrmQzYsRw/zh-cn_image_0000002812586082.png?HW-CC-KV=V1&HW-CC-Date=20261221T083100Z&HW-CC-Expire=31536000000&HW-CC-Sign=F16A8872D7E377D850A550E1D4A7CBA117F99EEE98F0DE85F4E6D4FDDDB67EF4)|● 提醒方式：设置铃声/振动、抢占胶囊位置动态 ● 消失机制：待支付状态展示5分钟；支付成功后，立即消失|N/A|

### 取餐场景

到店取餐场景及节点请按如下要求设计：

|**场景节点**|**节点设计模板**|**节点约束**|**主要特殊场景考虑**|
|:-------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------|:-----------------|
|下单成功|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/Tn59dBPxSKCnB25l0LSHIw/zh-cn_image_0000002812746086.png?HW-CC-KV=V1&HW-CC-Date=20261221T083100Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E715DB7414D49CB22152E2F23C74A903151A32EBFD949BA80F981132C370BA3)|N/A|用户成功取消订单，需立即结束实况窗。|
|餐品制作中|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/AuUDLSBnQ6217bSBUL7W4w/zh-cn_image_0000002840745929.png?HW-CC-KV=V1&HW-CC-Date=20261221T083100Z&HW-CC-Expire=31536000000&HW-CC-Sign=37854E1EE076BB9AC0AE3E6333D1772AAC3889A50DBEA7B1CBD1EE11DDEC4FED)|N/A|N/A|
|餐品制作完成|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/fcs7jh0pSJywliGkgp-aBA/zh-cn_image_0000002840625939.png?HW-CC-KV=V1&HW-CC-Date=20261221T083100Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C6C5F085B554747497B98D6F933E0C1D81FCB41782DDDC737647761E5AE98C7)|● 提醒方式：设置铃声/振动、胶囊自动展开为悬浮卡片动态 ● 消失机制：待取餐状态展示15分钟；用户取餐完成，立即消失|N/A|

### 排队场景

**就餐排队：**

就餐排队场景及节点请按如下要求设计：

|**场景节点**|**节点设计模板**|**节点约束**|**主要特殊场景考虑**|
|:-------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------------------|:-----------------|
|排队中|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a/v3/mILjZogZTXOY9mI6YZptsg/zh-cn_image_0000002812586084.png?HW-CC-KV=V1&HW-CC-Date=20261221T083100Z&HW-CC-Expire=31536000000&HW-CC-Sign=A382EF38CED5BF02ADFE65704021804B37479A2A09CE78D5CD4B01C98585C751)|N/A|用户成功取消排队，需立即结束实况窗。|
|即将到号|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/_sH53rowQN2j9NkW31zdhg/zh-cn_image_0000002812746088.png?HW-CC-KV=V1&HW-CC-Date=20261221T083100Z&HW-CC-Expire=31536000000&HW-CC-Sign=FBC14F038CF6A1CC8B6EA406E6D082B96D3965142DC71C20AFF5A82DEFC293D3)|提醒方式：设置铃声/振动、胶囊自动展开为悬浮卡片动态|N/A|
|已到号|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/TdIMou_qT76CGam2VtRK7A/zh-cn_image_0000002840745931.png?HW-CC-KV=V1&HW-CC-Date=20261221T083100Z&HW-CC-Expire=31536000000&HW-CC-Sign=E578F6BD2B83FBDC0DF8FB668D3230A10C4976442D395A576026F2214D62DC35)|提醒方式：设置铃声/振动、抢占胶囊位置动态|N/A|
|已过号|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/p9nMq8LMRtG-H9rlOR8Gdg/zh-cn_image_0000002840625941.png?HW-CC-KV=V1&HW-CC-Date=20261221T083100Z&HW-CC-Expire=31536000000&HW-CC-Sign=30034FCC9BBA3778651F29A6B8483B296DF60B4831B805EEF2FD9F59D2485577)|消失机制：已过号状态展示5分钟|N/A|

**银行排队：**

银行排队场景及节点请按如下要求设计：

|**场景节点**|**节点设计模板**|**节点约束**|**主要特殊场景考虑**|
|:-------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------------------|:-------------------------------------------------|
|排队中|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/Ui-hkld1RMqrO8OsrkE3eA/zh-cn_image_0000002812586086.png?HW-CC-KV=V1&HW-CC-Date=20261221T083100Z&HW-CC-Expire=31536000000&HW-CC-Sign=20EB1F9E6CE48305F813E518A76999AE1768DCDAF9F24712A290C82DF9E52A94)|N/A|● 用户成功取消排队，需立即结束实况窗。 ● 预约排队的场景，办理前30分钟开始展示实况窗提醒用户。|
|已到号|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/kR9LMKRVSTeWdA1c9DtlVw/zh-cn_image_0000002812746090.png?HW-CC-KV=V1&HW-CC-Date=20261221T083100Z&HW-CC-Expire=31536000000&HW-CC-Sign=EDBDCA361316C262F7F6463906CD66D79C080CDD7FBA3D44C06391E47270185D)|提醒方式：设置铃声/振动、胶囊自动展开为悬浮卡片动态|N/A|
|已过号|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/9QBp_497S7eGPP3ywguoJQ/zh-cn_image_0000002840745933.png?HW-CC-KV=V1&HW-CC-Date=20261221T083100Z&HW-CC-Expire=31536000000&HW-CC-Sign=1EB741928E20AC1B350CA2206FFE50428DAF2DC4AB24B215A3789C50202F881C)|消失机制：已过号状态展示5分钟|N/A|

### 计时场景

计时场景，建议接入8小时内的计时场景（仅支持通过端侧创建与更新）。场景及节点请按如下要求设计：

|**场景节点**|**节点设计模板**|**主要特殊场景考虑**|
|:-------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:------------------------------------------------------------------|
|计时中|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/kUVcAo8UTo2rKbC4TPb9xw/zh-cn_image_0000002840625943.png?HW-CC-KV=V1&HW-CC-Date=20261221T083100Z&HW-CC-Expire=31536000000&HW-CC-Sign=CEDF7E078C2CA8811B4AC2A21477E8DB218C4F3447E120AB086A35334F97DB0B)|● 卡片辅助区需明确展示当前处于计时中状态，不得使用可能导致用户混淆当前状态的内容。 ● 用户主动或者被动终止计时，需立即结束实况窗。|
|暂停|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/ZBJbQZCfQaie1pSFDtS6xQ/zh-cn_image_0000002812586088.png?HW-CC-KV=V1&HW-CC-Date=20261221T083100Z&HW-CC-Expire=31536000000&HW-CC-Sign=477044004ED396DBCF4E190EAF1221091255343BD5F9FE67040DA854BB02934D)|卡片辅助区需明确展示当前处于暂停状态，不得使用可能导致用户混淆当前状态的内容。|

### 航班场景

航班场景在计划起飞前3个小时，开始展示实况窗。场景及节点请按如下要求设计：

|**场景节点**|**节点设计模板**|**节点约束**|**主要特殊场景考虑**|
|:-------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:--------------------------------------------|:--------------------------------------------------------------------------------------------------------------------------|
|未值机|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/04/v3/vSGOEQKvQfiq0hZghUrCIQ/zh-cn_image_0000002812746092.png?HW-CC-KV=V1&HW-CC-Date=20261221T083100Z&HW-CC-Expire=31536000000&HW-CC-Sign=13142A154426655F49FD5117C0A4CF50B918EDD8CC6AAE1AE1A4F5CD46FD29F5)|如不支持在线值机选座，需提示用户现场值机|● 用户退改签场景，需结束当前实况窗，按照用户后续新的航班行程重新创建实况窗。 ● 非实际出行用户，通过应用关注某个航班的场景，可以在应用界面上关注航班信息后展示实况窗，向用户展示航班的关键变动，如开始登机、已起飞、已抵达、航班延误、航班取消等。|
|已值机|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/sNInW-5bRvSfDMtInXo_bQ/zh-cn_image_0000002840745935.png?HW-CC-KV=V1&HW-CC-Date=20261221T083100Z&HW-CC-Expire=31536000000&HW-CC-Sign=CB531C7326764D690FAC7AC067215378AA258D08AACC0D69D916DAD39B712063)|N/A|座位号变更，需及时更新实况窗，展示变更后的座位号信息。|
|开始登机|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/gXR5wMSCQROUEZFSAe5qAQ/zh-cn_image_0000002840625945.png?HW-CC-KV=V1&HW-CC-Date=20261221T083100Z&HW-CC-Expire=31536000000&HW-CC-Sign=302A8EF3282B2AC0D5C87292057CA722C2022739E004026CD6F28032298E85AA)|提醒方式：设置铃声/振动、胶囊自动展开为悬浮卡片动态|N/A|
|催促登机|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/w4BNsCwnQQmoCOi6OqhJbQ/zh-cn_image_0000002812586090.png?HW-CC-KV=V1&HW-CC-Date=20261221T083100Z&HW-CC-Expire=31536000000&HW-CC-Sign=D3A47241313243B0977EB3CE77F758B1BB858928F785EE96129A123BBCFEBB4A)|如用户已登机，则无需出现该节点|N/A|
|已登机|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7/v3/tv727wMpTH-HzVhv8KaNIw/zh-cn_image_0000002812746094.png?HW-CC-KV=V1&HW-CC-Date=20261221T083100Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE0B2F94ABEE2C3130284B1E12DA83196DE7C9A79A81AA23F3C1394F408EBE70)|N/A|N/A|
|已起飞|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/oWYJP4cnQqO9zuo8T243Ig/zh-cn_image_0000002840745937.png?HW-CC-KV=V1&HW-CC-Date=20261221T083100Z&HW-CC-Expire=31536000000&HW-CC-Sign=16ED9196E3E270EB2E546EC467DAD12C6E064E0C2734DCAE1EEC1BAF0AF924F6)|N/A|N/A|
|已抵达|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/fuEwoZlNSOeg45rYBFf1kw/zh-cn_image_0000002840625947.png?HW-CC-KV=V1&HW-CC-Date=20261221T083100Z&HW-CC-Expire=31536000000&HW-CC-Sign=7ECBDCA3895067029142D341B889839DA724E68936B8C614CFE21F8D17BC657E)|消失机制：无行李场景，立即消失；有行李场景，展示30-60分钟|N/A|
|延误|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/Me0M6lleSr67EA40L1b-GA/zh-cn_image_0000002812586092.png?HW-CC-KV=V1&HW-CC-Date=20261221T083100Z&HW-CC-Expire=31536000000&HW-CC-Sign=3BE1D70337495E54F9AE9909065F360F2C2F6BB5C792CE274198109629335AF0)|提醒方式：设置铃声/振动、胶囊自动展开为悬浮卡片动态|延误场景，需更新扩展区标签，展示延误提示及预估晚点时间。|
|取消|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/6Y07_RD-RXWtsXT8yq0pAQ/zh-cn_image_0000002812746096.png?HW-CC-KV=V1&HW-CC-Date=20261221T083100Z&HW-CC-Expire=31536000000&HW-CC-Sign=489FAB6DA923008FBC85D50955C4DAB460C9314667240A1079F4C5D2028E1EAF)|● 提醒方式：设置铃声/振动、胶囊自动展开为悬浮卡片动态 ● 消失机制：展示不超过30分钟|航班取消、航班中转、航班返航、航班备降、航班失联、航班失事等场景，建议应用在规划实况窗时，同步考虑并提交上述特殊场景方案。|
|登机口变更|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/wRUAdhr1R-6N7wnNsTT1VA/zh-cn_image_0000002840745939.png?HW-CC-KV=V1&HW-CC-Date=20261221T083100Z&HW-CC-Expire=31536000000&HW-CC-Sign=6BE69F9CB08835162762924BC4141B0431C182B8401721B8D9719F08AC659480)|提醒方式：设置铃声、振动，胶囊自动展开为悬浮卡片动态|登机口变更，需及时更新实况窗，并设置消息提醒，展示变更后的登机口信息。|

### 高铁场景

在计划出发前1个小时，开始展示实况窗通知。

|**场景节点**|**节点设计模板**|**节点约束**|**主要特殊场景考虑**|
|:-------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|计划出发|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/PYqyYEC8Tv2XRZoIDJk53w/zh-cn_image_0000002840625949.png?HW-CC-KV=V1&HW-CC-Date=20261221T083100Z&HW-CC-Expire=31536000000&HW-CC-Sign=AED7A91633D06916A518F809D07DFCA6264A3B3E49891F91A3542103DD4AA402)|N/A|● 高铁晚点，需更新消息，展示延误提示，展示预估出发时间。 ● 临时停车，需更新消息，展示停车提示，及时告知用户关键信息（如停车原因、预估出发时间）。 ● 高铁取消，需更新消息，展示取消提示，及时告知用户高铁关键信息。 ● 用户改签：用户改签后，以最新的行程展示在实况窗中，并取消已经过期的行程。 ● 用户退票：用户取消行程后，结束正在展示中的实况窗。|

### 共享租赁场景

共享租赁，建议接入8小时内的租赁场景。

|**场景节点**|**节点设计模板**|**节点约束**|**主要特殊场景考虑**|
|:-------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------------------|:------------------------------|
|待支付|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/01/v3/lHKcv5JdQKCMeShDQYQd6A/zh-cn_image_0000002812586094.png?HW-CC-KV=V1&HW-CC-Date=20261221T083100Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD25216B615B9B943B11D82C06649D5523B8B1FA0A3F6669B5C2EA7DE4B7133D)|N/A|用户临时暂停租赁场景，需让用户及时感知租赁状态变化。|
|租赁中|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/XrC47_GTSa20gHs0kElEfA/zh-cn_image_0000002812746098.png?HW-CC-KV=V1&HW-CC-Date=20261221T083100Z&HW-CC-Expire=31536000000&HW-CC-Sign=65ECCE61CA95C4F9321138AE3924E13384D8A53B55CE909B80515E81C3F72B5E)|N/A|N/A|
|租赁异常|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/aey1Qwe9RZuwsOVXHc25mg/zh-cn_image_0000002840745941.png?HW-CC-KV=V1&HW-CC-Date=20261221T083100Z&HW-CC-Expire=31536000000&HW-CC-Sign=3948C89C01B7696CB1F4EAA81C75BD87062CBBA006DEFB76D5F89E48FB631CDA)|提醒方式：设置铃声/振动、胶囊自动展开为悬浮卡片动态|用户租赁物品故障或因其他原因导致无法正常租赁，需及时告知用户。|

### 运动锻炼场景

|**场景节点**|**节点设计模板**|**主要特殊场景考虑**|
|:-------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------|
|运动中|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/mpPLYCgST6GTsqaEQQarKA/zh-cn_image_0000002840625951.png?HW-CC-KV=V1&HW-CC-Date=20261221T083100Z&HW-CC-Expire=31536000000&HW-CC-Sign=67A036EDB2D3E92C78615FD8F4F54ECA6213660549B671D62D0A78ADD17CE434)|运动中断或暂停时，需及时告知用户。|
|运动暂停|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/VzczgxpyR_GPu5aLS_7bAw/zh-cn_image_0000002812586096.png?HW-CC-KV=V1&HW-CC-Date=20261221T083100Z&HW-CC-Expire=31536000000&HW-CC-Sign=26A33B92FA9F381D5A6962901E34773AD6A3E93F12FC9786BAE7BED2F972AFB6)|运动出现异常状态时，需及时告知用户。|

### 导航场景

|**场景节点**|**节点设计模板**|**主要特殊场景考虑**|
|:-------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:--------------------|
|导航中|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/-Woq4VWMSvO5_RWOlkBClA/zh-cn_image_0000002812746100.png?HW-CC-KV=V1&HW-CC-Date=20261221T083100Z&HW-CC-Expire=31536000000&HW-CC-Sign=05C7F9CA422E7D0A3A7AAEC97C06D2E4893CEE0D43B49135FD7D4FF500E8B471)|变更路线后，需及时告知用户最新的导航路线。|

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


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
|待支付|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/F06sV_zxQWC1aMJC-DR0LQ/zh-cn_image_0000002838484857.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D46AD2DC293605C0DD18E067DB94D3CCEDECDBBCE5D5824A2D4608CE3616D5B)|待支付状态展示不超过5分钟|用户成功取消订单，需立即结束实况窗。|
|商家待接单|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/mBOGgOTGRx-I-HBGpM10Sg/zh-cn_image_0000002810364930.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=BF186E79522A07EA35D0C0AA80004E8045B4496D9B6AC8D217771AE4834E5E29)|N/A|商家取消订单场景下，需让用户及时注意到订单信息变化。|
|商家已接单|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/ro79fbB0REm8BxDyQrngNw/zh-cn_image_0000002838524829.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=F4830C7705331EF766B1F3FE8FB27EF70F15FAE8B204B2569DB3980D336DDC14)|提醒方式：设置铃声/振动、抢占胶囊位置动态|N/A|
|骑手取货中|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/GRuaxccwQ7m5HxJRbyBBpg/zh-cn_image_0000002810524926.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=E305D2988ED19727FC048100B7FB68D4DD829F4A67DFA075803162A61E4BF700)|N/A|N/A|
|骑手已到店|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/vdMIpj_JS7KXkKxsKYaZRw/zh-cn_image_0000002838484859.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=170714563D68C4478DF9F6F45537B19A836EFDE3176B808975F35446E110E5D3)|N/A|N/A|
|骑手送货中|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/l8anhMEoR2-PjBK95u8vgA/zh-cn_image_0000002810364932.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=79DC3DE8097D2A9931B2685A64C0CBA2BC3135516855461064C591B3642C8966)|N/A|N/A|
|已送达/待取餐|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/eQve_l7BRV-XHRqpTXb-ug/zh-cn_image_0000002838524831.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=3DF3850D57C85E56FA0E0DBCD7A18EE8A0277DD18DDD42AA16EA68219E4CA669)|● 提醒方式：设置铃声/振动、胶囊自动展开为悬浮卡片动态 ● 消失机制：已送达、待取餐状态展示5分钟；商品若当面送达，立即消失|N/A|

### 打车出行场景

打车出行按照用户是否立即出发，分为即时出行场景和预约出行场景。

出行打车场景中，单个实况窗消息，每个设备每5分钟最多更新30次，每小时最多更新180次。场景及节点请按如下要求设计：

|**场景节点**|**节点设计模板**|**节点约束**|**主要特殊场景考虑**|
|:--------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:---------------------------------------------------|:----------------------------------------------------|
|叫车|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/8NWnL0y4QAe2M7W8uCKQPg/zh-cn_image_0000002810524928.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C303718266E08F680B6911600BE9F96CEF7206258CA2D8D734B32DA63C4A1C1)|N/A|● 用户成功取消订单，需立即结束实况窗。 ● 预约出行场景，需计划出发前20分钟通过云创建实况窗提醒用户。|
|排队|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/cK38x0tXT1mngWUJojI4bA/zh-cn_image_0000002838484861.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=41E82AA80E02A9EEEE6DB5D552AE5CB502FC62488A9CA3567CE977F670309731)|N/A|N/A|
|司机正在完成上一单|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/oo-yxb4ETFqAkfFes1izIQ/zh-cn_image_0000002810364934.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=7911A4379A19B20C6887FEE937975EE43850E6B06E8DF910598FBBEEF507A4D5)|N/A|N/A|
|司机本单接驾中|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/2cPFyCi6SASouT81AG7BXQ/zh-cn_image_0000002838524833.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=37DBC024AC3BEFB9DCC3CDF58D469DB57ED85EC4725CD11FFBD23BDF04981C51)|提醒方式：设置铃声/振动、抢占胶囊位置动态|司机取消或车辆改派，需更新实况窗，并设置铃声/振动、胶囊自动展开为悬浮卡片动态，确保用户及时关注。|
|即将到达上车点|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/zxd2Xvq5QAW4kE-Z09A9ig/zh-cn_image_0000002810524930.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=9CE4B0E1D07C83690E891173175C345148008065F6B69933A95485F32E243132)|N/A|N/A|
|司机已到达|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/fiFXIDeJSEi5VDDrzK99ow/zh-cn_image_0000002838484863.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=60BDDF85986B2DCDF19FE03C1B529DB32A74A64D191344AD291348D92A3984CD)|提醒方式：设置铃声/振动、胶囊自动展开为悬浮卡片动态|N/A|
|开始前往目的地|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/D-txNBFyRxKbQmgD7QJERQ/zh-cn_image_0000002810364936.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=28485AF0F4ACD9D1EBAB3D8999531BE23100014287AFC393585CD5410D829280)|N/A|N/A|
|行程结束|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/znO4zFQsQsScD3nB99i1GA/zh-cn_image_0000002838524835.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=950B19109DB675F13646C23748096772FCBEE9381EBAA4408E2AD6F11854FBBA)|● 提醒方式：设置铃声/振动、抢占胶囊位置动态 ● 消失机制：待支付状态展示5分钟；支付成功后，立即消失|N/A|

### 取餐场景

到店取餐场景及节点请按如下要求设计：

|**场景节点**|**节点设计模板**|**节点约束**|**主要特殊场景考虑**|
|:-------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------|:-----------------|
|下单成功|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/RYT-PWbvQrud32Nc2OqA4w/zh-cn_image_0000002810524932.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=18AC5EB6D9D784C7B07F927A1F87151BDF8BCEAEF9867919DEA0F460F9D0D92E)|N/A|用户成功取消订单，需立即结束实况窗。|
|餐品制作中|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/4nubIdXAT7yEp7DG3RaC5g/zh-cn_image_0000002838484865.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=38EA9D8F9C447FEF63D9C97D14C618DBFBA1D464BD41B7363FEE1EE4E422FD0D)|N/A|N/A|
|餐品制作完成|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/CwEiiTryToaLZBb0gC0VAg/zh-cn_image_0000002810364938.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=F0925A2823523E2843FE6F99D071294246F527A8D70E070FBCCEEB289DBBE9C5)|● 提醒方式：设置铃声/振动、胶囊自动展开为悬浮卡片动态 ● 消失机制：待取餐状态展示15分钟；用户取餐完成，立即消失|N/A|

### 排队场景

**就餐排队：**

就餐排队场景及节点请按如下要求设计：

|**场景节点**|**节点设计模板**|**节点约束**|**主要特殊场景考虑**|
|:-------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------------------|:-----------------|
|排队中|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/7Ip3AanPTiatM_Y8ztGaGw/zh-cn_image_0000002838524837.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=CBA19B26628AFBB0707A142C93ECC79B18CDA40F9476FA2D54A200CDBA2E2CCC)|N/A|用户成功取消排队，需立即结束实况窗。|
|即将到号|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/IyJi4Q-oTguR-m2dlQZPdw/zh-cn_image_0000002810524934.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=F266C1C64AA851BA620CA3622DCAD8871BD12BD059B3E8E45DA396A9D80D9E0F)|提醒方式：设置铃声/振动、胶囊自动展开为悬浮卡片动态|N/A|
|已到号|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/PH0eq1iwQ36Ajsz5jYpG5w/zh-cn_image_0000002838484867.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=0055FDB8BDA18E840F5EF8F8641DDD273DAC31BB9654AF9B744289ED6FF4ED16)|提醒方式：设置铃声/振动、抢占胶囊位置动态|N/A|
|已过号|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/VAFInXylQkWDVBHlkuh6sg/zh-cn_image_0000002810364940.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=841CB1DF7A8E66B4C93BA95FC494BC1283C0CAAC509EACE26EF080CE97DDF000)|消失机制：已过号状态展示5分钟|N/A|

**银行排队：**

银行排队场景及节点请按如下要求设计：

|**场景节点**|**节点设计模板**|**节点约束**|**主要特殊场景考虑**|
|:-------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------------------|:-------------------------------------------------|
|排队中|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/cXbjDa8cSySaEqOWfoTDjQ/zh-cn_image_0000002838524839.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=2648D72D63E8A9728492EF373A8DCE037577F4A6D0A1D8403FD31DEE0FD8BFED)|N/A|● 用户成功取消排队，需立即结束实况窗。 ● 预约排队的场景，办理前30分钟开始展示实况窗提醒用户。|
|已到号|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/94Q2v4ZxTX6HMTTu8KPgug/zh-cn_image_0000002810524936.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=E8C1B7F3D936BBCBDF78A047FBF9B2263DD691D4FC68E4A39F75E6498B5D54B2)|提醒方式：设置铃声/振动、胶囊自动展开为悬浮卡片动态|N/A|
|已过号|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/nz1ZN4TAQHuozCuZH2XIGg/zh-cn_image_0000002838484869.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F8F386AD847E3CBBA50C75BF085C468476684FFE591A52E4F7985D95DC22E27)|消失机制：已过号状态展示5分钟|N/A|

### 计时场景

计时场景，建议接入8小时内的计时场景（仅支持通过端侧创建与更新）。场景及节点请按如下要求设计：

|**场景节点**|**节点设计模板**|**主要特殊场景考虑**|
|:-------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:------------------------------------------------------------------|
|计时中|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/if5TSNs1QrOwpXinFf2jRQ/zh-cn_image_0000002810364942.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=B420C1F73D1874DB3858C533442A0F48EC74A34E8312E6851F96ADDD542A1BA7)|● 卡片辅助区需明确展示当前处于计时中状态，不得使用可能导致用户混淆当前状态的内容。 ● 用户主动或者被动终止计时，需立即结束实况窗。|
|暂停|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/U99lNScyTYaT6d_nqpPfWw/zh-cn_image_0000002838524841.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=B1718A96DA179349C64B97237886E565B3F41B32E50B5B3DE80AD431F21BD1C4)|卡片辅助区需明确展示当前处于暂停状态，不得使用可能导致用户混淆当前状态的内容。|

### 航班场景

航班场景在计划起飞前3个小时，开始展示实况窗。场景及节点请按如下要求设计：

|**场景节点**|**节点设计模板**|**节点约束**|**主要特殊场景考虑**|
|:-------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:--------------------------------------------|:--------------------------------------------------------------------------------------------------------------------------|
|未值机|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/sD-KmI8ZQsCM-mVHJ0-G3A/zh-cn_image_0000002810524938.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B7958F42EEE6CDD7E692BFDCA126E9B0D4067BEFC3C3956818871687F16C108)|如不支持在线值机选座，需提示用户现场值机|● 用户退改签场景，需结束当前实况窗，按照用户后续新的航班行程重新创建实况窗。 ● 非实际出行用户，通过应用关注某个航班的场景，可以在应用界面上关注航班信息后展示实况窗，向用户展示航班的关键变动，如开始登机、已起飞、已抵达、航班延误、航班取消等。|
|已值机|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/6OsQmx3HRbewaMI672DICw/zh-cn_image_0000002838484871.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=52BCEAC1EC151C243D97119185AB3B20616357CF746C12633F85972113DFB4A8)|N/A|座位号变更，需及时更新实况窗，展示变更后的座位号信息。|
|开始登机|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/FjcGGC0hR16Fucy8yMmffQ/zh-cn_image_0000002810364944.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=E4C8FDEC6F661A141EAD71FEA7D337642A78859F2567F87EE5952515B5D93580)|提醒方式：设置铃声/振动、胶囊自动展开为悬浮卡片动态|N/A|
|催促登机|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9/v3/QgL_Of02R7Ce6H3dxbb5aA/zh-cn_image_0000002838524843.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=A64AF6D7193069328BE861C8C6635466B1394849862A96D5188305329B83C33F)|如用户已登机，则无需出现该节点|N/A|
|已登机|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/nzxKamUDTEOvXBJDvZRFCQ/zh-cn_image_0000002810524940.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=21BA66320DE90ECBFCF21EADEEE9CB72E8628C30DC9DE6E5DB69C3A31501589F)|N/A|N/A|
|已起飞|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/rNWyRiWgTqKSXETMSmkRAQ/zh-cn_image_0000002838484873.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=D3FF4AD019D2D3853B0701EC5E5A1E1C964965467C564689E7899808B3D091AD)|N/A|N/A|
|已抵达|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/fb4n6rBrRQKHwqQ867tGgw/zh-cn_image_0000002810364946.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=562FA4CD0D60DAC692FED7A5F3CA3DA0DF02A13003E8D726284C63F75D48CA6A)|消失机制：无行李场景，立即消失；有行李场景，展示30-60分钟|N/A|
|延误|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/_p2ye8ySSgWFH4m-w9hbAA/zh-cn_image_0000002838524845.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=13D62D36AFC62DE4A0E693079CF3E6238B7F9255C5C41C3153CD130F56394EBB)|提醒方式：设置铃声/振动、胶囊自动展开为悬浮卡片动态|延误场景，需更新扩展区标签，展示延误提示及预估晚点时间。|
|取消|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/FghvrrnZR7ar5w0Oki-QNQ/zh-cn_image_0000002810524942.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=BFBE466CBCA8DC7DEBBE8948842E29D7C2521B2C731F6FB3B2D3FC90E682BD57)|● 提醒方式：设置铃声/振动、胶囊自动展开为悬浮卡片动态 ● 消失机制：展示不超过30分钟|航班取消、航班中转、航班返航、航班备降、航班失联、航班失事等场景，建议应用在规划实况窗时，同步考虑并提交上述特殊场景方案。|
|登机口变更|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/ZAVv-MBIQ26bVLelS0epgQ/zh-cn_image_0000002838484875.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=1CFAB2C1FA7C62861281FC8860302BA5A4190E9748BE20D7F92C5151CE5E03D3)|提醒方式：设置铃声、振动，胶囊自动展开为悬浮卡片动态|登机口变更，需及时更新实况窗，并设置消息提醒，展示变更后的登机口信息。|

### 高铁场景

在计划出发前1个小时，开始展示实况窗通知。

|**场景节点**|**节点设计模板**|**节点约束**|**主要特殊场景考虑**|
|:-------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|计划出发|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/Q2TXdQ7FTzyesDW9GvwPcg/zh-cn_image_0000002810364948.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=2A977D08EFB7C14ED6B8C1ACD7D96AEFA0B5A7449BA921328F7CC14949025852)|N/A|● 高铁晚点，需更新消息，展示延误提示，展示预估出发时间。 ● 临时停车，需更新消息，展示停车提示，及时告知用户关键信息（如停车原因、预估出发时间）。 ● 高铁取消，需更新消息，展示取消提示，及时告知用户高铁关键信息。 ● 用户改签：用户改签后，以最新的行程展示在实况窗中，并取消已经过期的行程。 ● 用户退票：用户取消行程后，结束正在展示中的实况窗。|

### 共享租赁场景

共享租赁，建议接入8小时内的租赁场景。

|**场景节点**|**节点设计模板**|**节点约束**|**主要特殊场景考虑**|
|:-------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------------------|:------------------------------|
|待支付|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/iuxQJ5FyQe-ODGzjh7c-pw/zh-cn_image_0000002838524847.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=1DABDE780C7445789517BED40857462E6C83189ECF67699C720C4A5AA0DADD8C)|N/A|用户临时暂停租赁场景，需让用户及时感知租赁状态变化。|
|租赁中|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/U7P9ADqARn-MTBOYEWcf1Q/zh-cn_image_0000002810524944.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=D63F0491DE91157901CFADD1813C7F3D819C506827E78AF15B4A9E9957ED73BB)|N/A|N/A|
|租赁异常|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/jn3t8ztaSYKLKty82KlTGg/zh-cn_image_0000002838484877.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C31B619144C1169647B3676C3F5F2FF93E55C280CD7D3E4D851ED73FC6D07D5)|提醒方式：设置铃声/振动、胶囊自动展开为悬浮卡片动态|用户租赁物品故障或因其他原因导致无法正常租赁，需及时告知用户。|

### 运动锻炼场景

|**场景节点**|**节点设计模板**|**主要特殊场景考虑**|
|:-------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------|
|运动中|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/-6LbnPi6RXmLmgTRlki5Dg/zh-cn_image_0000002810364950.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=58C5E3F0E8BCC22A94EC371F27ED3E07AED9D1F4AEA31FB367A6AA3DCEC733F8)|运动中断或暂停时，需及时告知用户。|
|运动暂停|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8/v3/Eqeyb-QfQue5J4uuoDLy_g/zh-cn_image_0000002838524849.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=7BAB862AC4DCCA0F089EF6523FABFD9FD877148ABAE834905620A43AACD0A0CE)|运动出现异常状态时，需及时告知用户。|

### 导航场景

|**场景节点**|**节点设计模板**|**主要特殊场景考虑**|
|:-------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:--------------------|
|导航中|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/61znmaB1Rt-NHiexTpW4_A/zh-cn_image_0000002810524946.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A96CA68069E98E6D65C8A7492FCAF8B40B13986FEA3F0A16B6E004E0769D9C6)|变更路线后，需及时告知用户最新的导航路线。|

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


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
|待支付|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/1OtAlhs7QkWhKGgpWMVXCQ/zh-cn_image_0000002801148190.png?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=B6D9DAE9593D89EF9D7963CDB95F1FFFBD05DA4C469B9DE365A8A30D5FCEA500)|待支付状态展示不超过5分钟|用户成功取消订单，需立即结束实况窗。|
|商家待接单|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/vhSTNp1jTniUIK-fvipj3g/zh-cn_image_0000002829708043.png?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=D0BD2440721F974AD9744798F7031CB12925BAE8DB627F711D109CB5A368804E)|N/A|商家取消订单场景下，需让用户及时注意到订单信息变化。|
|商家已接单|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/NgTA9A66SKqHp9aCGoRrtg/zh-cn_image_0000002829747987.png?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=4DE0CE6E129CF2EB4B3B494527BFBFDFBFDF27DDD512D2669C974F274011BB5C)|提醒方式：设置铃声/振动、抢占胶囊位置动态|N/A|
|骑手取货中|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/43GTxL3CS6qBaYIOX3ANoA/zh-cn_image_0000002801308132.png?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=F0C898953D4A6818B6AF45EB328EC3BE7D79EA5291D6BA384A96AEF57EBAC081)|N/A|N/A|
|骑手已到店|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/CBC6D6f0QUWWxif4KM3uoA/zh-cn_image_0000002801148192.png?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=326FFD48FEE3161033189C539FA6C844ED6522B227C81495244268D05558B68E)|N/A|N/A|
|骑手送货中|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/BgH58wMpTmery1oC4V_5_A/zh-cn_image_0000002829708045.png?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=C37BDCA875CE47772D73D86AE69049DDBB6202B12762B358178C0BE4F6F66335)|N/A|N/A|
|已送达/待取餐|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/1BEF5I2mR0eg0zseA6klVQ/zh-cn_image_0000002829747989.png?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=891E81085CD4D2C6AE6AF4175C8420D0E77653481130DD8106340F2FE2AC9735)|● 提醒方式：设置铃声/振动、胶囊自动展开为悬浮卡片动态 ● 消失机制：已送达、待取餐状态展示5分钟；商品若当面送达，立即消失|N/A|

### 打车出行场景

打车出行按照用户是否立即出发，分为即时出行场景和预约出行场景。

出行打车场景中，单个实况窗消息，每个设备每5分钟最多更新30次，每小时最多更新180次。场景及节点请按如下要求设计：

|**场景节点**|**节点设计模板**|**节点约束**|**主要特殊场景考虑**|
|:--------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:---------------------------------------------------|:----------------------------------------------------|
|叫车|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/Dn7WvcwUTeaZMuf6NyR7BQ/zh-cn_image_0000002801308134.png?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=5975EBE8B97A76061D29E9432536153FE8E56EB807C45E62327F1FB416E7EA2D)|N/A|● 用户成功取消订单，需立即结束实况窗。 ● 预约出行场景，需计划出发前20分钟通过云创建实况窗提醒用户。|
|排队|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/qAZ_eimJQryIa-4vO1RPWQ/zh-cn_image_0000002801148194.png?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=2316F400C3D4740734678F1ECCD0B4E986D73F7A75A5A9337DF7C3020316ABAF)|N/A|N/A|
|司机正在完成上一单|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/mvG1-0izR2auj2M9deIOQw/zh-cn_image_0000002829708047.png?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=4A2726BC67638D0F80B6CEDCD3040F6B373AE4D5C32E30B412DE71761DA1DE8A)|N/A|N/A|
|司机本单接驾中|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/sbzPXuPPT3ym1z8-pXO8_g/zh-cn_image_0000002829747991.png?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=A2A574CA738B2C0DA7C01F5EB0D50E51AFB359D8B2DE47D119F39432C1FCBE50)|提醒方式：设置铃声/振动、抢占胶囊位置动态|司机取消或车辆改派，需更新实况窗，并设置铃声/振动、胶囊自动展开为悬浮卡片动态，确保用户及时关注。|
|即将到达上车点|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/Q2F5ApmvR2eIlL_tAJj1uQ/zh-cn_image_0000002801308136.png?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=EEE38640BEACF4EEE93D985E80079DB7E783D3DA9761C6868CE7474C46D8AF9D)|N/A|N/A|
|司机已到达|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/LVmRjiE-SHS0X53lt9fLIQ/zh-cn_image_0000002801148196.png?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=277879C1B566AFA3869C38340F5FA3065A7EB6934AA49847DD39A157B7F07D02)|提醒方式：设置铃声/振动、胶囊自动展开为悬浮卡片动态|N/A|
|开始前往目的地|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/3w0CmxInTq6Y3pbEpdg7vw/zh-cn_image_0000002829708049.png?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=32BE46A067BECF15D20F6F517A6E43D06E7BFB6B5711E9B8FB380CB357916E0B)|N/A|N/A|
|行程结束|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/QNTJSkoRRO6HKWPbGpS4Ww/zh-cn_image_0000002829747993.png?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=F00CA1E2677585D7E0F47B8180FB7B6FC5E2C3704BC356754C3FFE207F49FE90)|● 提醒方式：设置铃声/振动、抢占胶囊位置动态 ● 消失机制：待支付状态展示5分钟；支付成功后，立即消失|N/A|

### 取餐场景

到店取餐场景及节点请按如下要求设计：

|**场景节点**|**节点设计模板**|**节点约束**|**主要特殊场景考虑**|
|:-------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------|:-----------------|
|下单成功|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/NCuFMY-fR7-bor3X3aRGBA/zh-cn_image_0000002801308138.png?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=076A67A63FF64D044EB55893E5D2D55D85E0416A04C024FD559A77D6A9B1AF8C)|N/A|用户成功取消订单，需立即结束实况窗。|
|餐品制作中|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/fJVcojOnS_axarX6yu7bqw/zh-cn_image_0000002801148198.png?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9E5F4E1AE75434845CA6F71FB6C7B25535B9BDBA3C14E9102E08A1AA1EB2FFA)|N/A|N/A|
|餐品制作完成|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/5ooLX0HXQjeDFP0JqVA8FQ/zh-cn_image_0000002829708051.png?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=59823AC27EDDB86A1D7D26A01A5E14C85B0D24897CA8923408B5569220FD82CB)|● 提醒方式：设置铃声/振动、胶囊自动展开为悬浮卡片动态 ● 消失机制：待取餐状态展示15分钟；用户取餐完成，立即消失|N/A|

### 排队场景

**就餐排队：**

就餐排队场景及节点请按如下要求设计：

|**场景节点**|**节点设计模板**|**节点约束**|**主要特殊场景考虑**|
|:-------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------------------|:-----------------|
|排队中|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/URxP-bU9SqiymTuTHScwFg/zh-cn_image_0000002829747995.png?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=760160415A35CCFDF5B00A526A172E82777538A72E59AA9C25A755A4378E0980)|N/A|用户成功取消排队，需立即结束实况窗。|
|即将到号|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0f/v3/x67ri-d_Tvq9ToxLnGHEOw/zh-cn_image_0000002801308140.png?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=B149AF459B0687EB5F906BD3324D30AA7D63B2E734F57782C76662A4A21F6887)|提醒方式：设置铃声/振动、胶囊自动展开为悬浮卡片动态|N/A|
|已到号|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/KP1YpG8oRpG1JdprHpvczQ/zh-cn_image_0000002801148200.png?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E83EE5E4D1FBCBB6ED734FC2E15382090FE4BDDA25AFAC8D2C17403885BDFE2)|提醒方式：设置铃声/振动、抢占胶囊位置动态|N/A|
|已过号|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/YWIDjc8MSq6SryeshMpdWg/zh-cn_image_0000002829708053.png?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=234BE48F2F0849362177412CD8E80BAA8409E95263A3C798D3B7A24B934188C0)|消失机制：已过号状态展示5分钟|N/A|

**银行排队：**

银行排队场景及节点请按如下要求设计：

|**场景节点**|**节点设计模板**|**节点约束**|**主要特殊场景考虑**|
|:-------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------------------|:-------------------------------------------------|
|排队中|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/qrnP9af-S4mD684bcGMP5A/zh-cn_image_0000002829747997.png?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=A418A4C7A950055AE9461404AC7E82325CB1A6B486C3917859E83AAB352119F2)|N/A|● 用户成功取消排队，需立即结束实况窗。 ● 预约排队的场景，办理前30分钟开始展示实况窗提醒用户。|
|已到号|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/IV-3YqkHT8OFQL7cCTVY4w/zh-cn_image_0000002801308142.png?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=DEF2595A572535085AE93618CFCE69050056114C661EB0C69F182191F6592002)|提醒方式：设置铃声/振动、胶囊自动展开为悬浮卡片动态|N/A|
|已过号|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/kV4luOBpS5i0EBUmk0fzjA/zh-cn_image_0000002801148202.png?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=46420E9D18BAC223DF1E18AE24038076BC6E155A7F8E165F84B4D957263E670E)|消失机制：已过号状态展示5分钟|N/A|

### 计时场景

计时场景，建议接入8小时内的计时场景（仅支持通过端侧创建与更新）。场景及节点请按如下要求设计：

|**场景节点**|**节点设计模板**|**主要特殊场景考虑**|
|:-------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:------------------------------------------------------------------|
|计时中|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/6NLE9gyCRZOKC0PRtIGkAg/zh-cn_image_0000002829708055.png?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=95EC055EFDF3DED61862E6F02151F027385853CDE923A3EBBD67C8F8212008F7)|● 卡片辅助区需明确展示当前处于计时中状态，不得使用可能导致用户混淆当前状态的内容。 ● 用户主动或者被动终止计时，需立即结束实况窗。|
|暂停|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/-D4PfwZHTEe4l7aPRcjWWA/zh-cn_image_0000002829747999.png?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=7BE4BDD69CB91A512B04A6B83A1254F75B3A09B9024E8232BC8FEA96136105C3)|卡片辅助区需明确展示当前处于暂停状态，不得使用可能导致用户混淆当前状态的内容。|

### 航班场景

航班场景在计划起飞前3个小时，开始展示实况窗。场景及节点请按如下要求设计：

|**场景节点**|**节点设计模板**|**节点约束**|**主要特殊场景考虑**|
|:-------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:--------------------------------------------|:--------------------------------------------------------------------------------------------------------------------------|
|未值机|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/jN9eb-wgSTiEM_rhrViFbg/zh-cn_image_0000002801308144.png?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=2020F8BE5AD87963750BE6FFDBB08DCD79D256346B84883771A2608B723003F3)|如不支持在线值机选座，需提示用户现场值机|● 用户退改签场景，需结束当前实况窗，按照用户后续新的航班行程重新创建实况窗。 ● 非实际出行用户，通过应用关注某个航班的场景，可以在应用界面上关注航班信息后展示实况窗，向用户展示航班的关键变动，如开始登机、已起飞、已抵达、航班延误、航班取消等。|
|已值机|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/VGNI6q5HQ2y8eAYgTgxd_A/zh-cn_image_0000002801148204.png?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=3AA5171A0B71EAA87B2701D2FF167ADAF81274CA3F8B5FD21F196266DDD0FE53)|N/A|座位号变更，需及时更新实况窗，展示变更后的座位号信息。|
|开始登机|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/Z63Vss-iTHyfa3feenEttw/zh-cn_image_0000002829708057.png?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=FE40EAE5895D438BA1A15F5EE6C700A801BAA1E837BD35EDEF11A2C179465E56)|提醒方式：设置铃声/振动、胶囊自动展开为悬浮卡片动态|N/A|
|催促登机|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/nzpYVQKaRzWW2jeeYsWR4g/zh-cn_image_0000002829748001.png?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=E0B88E581CAA5BEE54D9B1812F086BA86F5CC0B92E40FCBF53B43111196C985B)|如用户已登机，则无需出现该节点|N/A|
|已登机|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/VRSFYgMgTUypxYlz-nlNaw/zh-cn_image_0000002801308146.png?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=59217E119918CDE589E3F2DA0E3EFF2DABB57749E996815DDE1CF28170CC216F)|N/A|N/A|
|已起飞|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/CguVuFUAQi-lA3_bYDyiCA/zh-cn_image_0000002801148206.png?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A709F47ACBC12B530DD0E20AA97F6E4F281D930F50ACE19430BBA04B00C15EE)|N/A|N/A|
|已抵达|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/RSalo9YyROS_A--3qOhFRw/zh-cn_image_0000002829708059.png?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=D3D7711B1C363379399883E2E8B9239D862DBA0640A06DE42D7E40BAC2DB2123)|消失机制：无行李场景，立即消失；有行李场景，展示30-60分钟|N/A|
|延误|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/02/v3/Z5xgbl9GQgqhi1gsO6uo3Q/zh-cn_image_0000002829748003.png?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=395F7E6B38BC339C5C2134BCF1AB627354840BA7E341D1572A28626456083844)|提醒方式：设置铃声/振动、胶囊自动展开为悬浮卡片动态|延误场景，需更新扩展区标签，展示延误提示及预估晚点时间。|
|取消|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/sysXerKFSfOs9ojgF7GP6g/zh-cn_image_0000002801308148.png?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=231CBB416B890296F591A8F96F959244EF577D76A79DFCA2D396054866C75B4A)|● 提醒方式：设置铃声/振动、胶囊自动展开为悬浮卡片动态 ● 消失机制：展示不超过30分钟|航班取消、航班中转、航班返航、航班备降、航班失联、航班失事等场景，建议应用在规划实况窗时，同步考虑并提交上述特殊场景方案。|
|登机口变更|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/7zEqnoO-RKWgj8WoEa0p0w/zh-cn_image_0000002801148208.png?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=FCF69EF423E9254D53531175143BB9567BFDE11FE13B8EA5A397FF828C717461)|提醒方式：设置铃声、振动，胶囊自动展开为悬浮卡片动态|登机口变更，需及时更新实况窗，并设置消息提醒，展示变更后的登机口信息。|

### 高铁场景

在计划出发前1个小时，开始展示实况窗通知。

|**场景节点**|**节点设计模板**|**节点约束**|**主要特殊场景考虑**|
|:-------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|计划出发|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/UJwUhyn1SvW6ObHSwUk_Qg/zh-cn_image_0000002829708061.png?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=68223DDC94286DCFB9F49FA06937BD75FDE3B81DE4BF803AD688A238D52E0108)|N/A|● 高铁晚点，需更新消息，展示延误提示，展示预估出发时间。 ● 临时停车，需更新消息，展示停车提示，及时告知用户关键信息（如停车原因、预估出发时间）。 ● 高铁取消，需更新消息，展示取消提示，及时告知用户高铁关键信息。 ● 用户改签：用户改签后，以最新的行程展示在实况窗中，并取消已经过期的行程。 ● 用户退票：用户取消行程后，结束正在展示中的实况窗。|

### 共享租赁场景

共享租赁，建议接入8小时内的租赁场景。

|**场景节点**|**节点设计模板**|**节点约束**|**主要特殊场景考虑**|
|:-------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------------------|:------------------------------|
|待支付|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/9EuQzhqXR2K5-RBkW5D0TQ/zh-cn_image_0000002829748005.png?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=94A16870AD8B77B7CA6936F7723BC2973C023A320F38B46DC5C62529F2A63651)|N/A|用户临时暂停租赁场景，需让用户及时感知租赁状态变化。|
|租赁中|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0a/v3/cfFuN1b6QlWlUShuveZH8A/zh-cn_image_0000002801308150.png?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=257CDEE4124827EA687EB48106F699C19948FBD0C0EBDB49760D00F2B739E041)|N/A|N/A|
|租赁异常|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/d_plmnyTSsC1zytlYi0_5w/zh-cn_image_0000002801148210.png?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=CFD2865D8D0E3A5C2214DB367550BE71374217814D6BC772120B35A78AB34C12)|提醒方式：设置铃声/振动、胶囊自动展开为悬浮卡片动态|用户租赁物品故障或因其他原因导致无法正常租赁，需及时告知用户。|

### 运动锻炼场景

|**场景节点**|**节点设计模板**|**主要特殊场景考虑**|
|:-------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------|
|运动中|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c/v3/EtW_0aVNTlCX6dM5-LtRUA/zh-cn_image_0000002829708063.png?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=D5873401F1840BC73EAEFFFC6F4B109011466F52C5428AA70D8E945AC0082087)|运动中断或暂停时，需及时告知用户。|
|运动暂停|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/9rEUrkQ9RJGb3eYopO5egA/zh-cn_image_0000002829748007.png?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=7868319338B241F068D6EBE6051D7906B6BD501A95EF3C0504730DB926ACB1F1)|运动出现异常状态时，需及时告知用户。|

### 导航场景

|**场景节点**|**节点设计模板**|**主要特殊场景考虑**|
|:-------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:--------------------|
|导航中|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/bJ-2T6juRoO2gpY-hAEcvQ/zh-cn_image_0000002801308152.png?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=ACAB5D40AA287E05B709F9298C061F101F6B61373F6E8D0ACE405569368443CA)|变更路线后，需及时告知用户最新的导航路线。|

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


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
|待支付|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4/v3/c64oGZg5TRCzOXFhYyRN8Q/zh-cn_image_0000002806146390.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=B103EE1FB49632A515730C95EF64A7F3E9C01B49395968F1699CD7B09E3CC794)|待支付状态展示不超过5分钟|用户成功取消订单，需立即结束实况窗。|
|商家待接单|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/67RxGK7zSteYbQv-m-73Sw/zh-cn_image_0000002834386149.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=A1D81A8E95B3432602503BF7051E400D62162DEDE7AB01575BF8EC78CE950685)|N/A|商家取消订单场景下，需让用户及时注意到订单信息变化。|
|商家已接单|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/ukmbPKaSSoeYOJd-HWNZKQ/zh-cn_image_0000002805986462.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=B0D69975E6B753ECCBF6C69AB9B6E1CBAC01137B75060DD6796DDC52E090290F)|提醒方式：设置铃声/振动、抢占胶囊位置动态|N/A|
|骑手取货中|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8/v3/BzE88AXhQamgL9thD2Z0Bw/zh-cn_image_0000002834466145.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=AAEB2723A9C2E2CEEDAB236393357405567E8A82C6C98D3C2664CE098937FB6A)|N/A|N/A|
|骑手已到店|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/o6BcFUemRTOuB9YlAn4Iuw/zh-cn_image_0000002806146392.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=3510F3C47FD89D6B1A2F063E2892DBFDCDD798121DB7CD22772904C30485399C)|N/A|N/A|
|骑手送货中|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/YXlzZyDdQBmzxdbht1f6pg/zh-cn_image_0000002834386151.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=A1481320F961C5C5CC7E3E69D1C8DC7A067C14AE9F2A2D2A4838346389F9EA94)|N/A|N/A|
|已送达/待取餐|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/wfujLlBvTFiR-LQyRdCQAw/zh-cn_image_0000002805986464.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=35720C637E54935655B7B2E9254FF082E81E4A8BAC540CD3BEBFF115B99A382F)|● 提醒方式：设置铃声/振动、胶囊自动展开为悬浮卡片动态 ● 消失机制：已送达、待取餐状态展示5分钟；商品若当面送达，立即消失|N/A|

### 打车出行场景

打车出行按照用户是否立即出发，分为即时出行场景和预约出行场景。

出行打车场景中，单个实况窗消息，每个设备每5分钟最多更新30次，每小时最多更新180次。场景及节点请按如下要求设计：

|**场景节点**|**节点设计模板**|**节点约束**|**主要特殊场景考虑**|
|:--------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:---------------------------------------------------|:----------------------------------------------------|
|叫车|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/90-YyO5VQ4mM7IFvh88kmA/zh-cn_image_0000002834466147.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=A4830BDF2F9CA09D391780D4AB3597B293A1D0E03A0BF1D5EA576BF282CEC955)|N/A|● 用户成功取消订单，需立即结束实况窗。 ● 预约出行场景，需计划出发前20分钟通过云创建实况窗提醒用户。|
|排队|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/Od1cPLnXTh-TCQcj6o9fwQ/zh-cn_image_0000002806146394.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=511EF9B44756F22141D9AF1BC14F2D06F92761E2B02A9E430DC0F57B92056956)|N/A|N/A|
|司机正在完成上一单|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/lm12t1iKTF-FKeInEhMSUg/zh-cn_image_0000002834386153.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=1033FBC2EB12A1615C894E21BC6B8CC19B9DE3D1CD8CE7907182E137C697DCA3)|N/A|N/A|
|司机本单接驾中|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/Sqkmnd8PSz29zykhdkpPyA/zh-cn_image_0000002805986466.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=60789521B40D63164CE08E736C087FA3011C35E3FDEABF4C97B3E3E40FC15082)|提醒方式：设置铃声/振动、抢占胶囊位置动态|司机取消或车辆改派，需更新实况窗，并设置铃声/振动、胶囊自动展开为悬浮卡片动态，确保用户及时关注。|
|即将到达上车点|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/UcfCMWVbSkaGeqEeHSb9-g/zh-cn_image_0000002834466149.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=D69EC5C46CFDD4FF705935A3F073CAADAD2FC89F734589AE3F6D6E897EE9A6FB)|N/A|N/A|
|司机已到达|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/CpcvkbC-Q6uXwM67CGREzg/zh-cn_image_0000002806146396.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=3474F4C4C9C119400BD1081BE430CDEA6F3773ABBAD9F73E24FFEBFC9144F21A)|提醒方式：设置铃声/振动、胶囊自动展开为悬浮卡片动态|N/A|
|开始前往目的地|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/XyIQFQ0zQcGhCrreB6SxZg/zh-cn_image_0000002834386155.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=E34F0814845BBBA786B7123ECC783836B1EAC6B64C5171C4DA64A523D0DC471F)|N/A|N/A|
|行程结束|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/1FeuHk0xT7iYIjkmB8AJEA/zh-cn_image_0000002805986468.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=D63C1B64C6BE94F68F161EE492CDD2692BC57E84ABB107725F3D48E5C5184A84)|● 提醒方式：设置铃声/振动、抢占胶囊位置动态 ● 消失机制：待支付状态展示5分钟；支付成功后，立即消失|N/A|

### 取餐场景

到店取餐场景及节点请按如下要求设计：

|**场景节点**|**节点设计模板**|**节点约束**|**主要特殊场景考虑**|
|:-------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------|:-----------------|
|下单成功|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/UO68omsRS72ToEr9UVXNmw/zh-cn_image_0000002834466151.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=2444F32A787C9B883A5781789FD014564FDA9E857DD84727135304D51699B764)|N/A|用户成功取消订单，需立即结束实况窗。|
|餐品制作中|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/v6dRXw2FTCm9VGEWluDAMA/zh-cn_image_0000002806146398.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=B698466DF4CD49928292279429E2E6EC8EBE2E84EBC8367CB98699D24B987EFE)|N/A|N/A|
|餐品制作完成|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/YCurr_0pRjiJJFWTr9zotg/zh-cn_image_0000002834386157.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=3CB91F2420FCC4E48BB7D172EAF03D9982BB295384CADDE1B6E1270B69F436E0)|● 提醒方式：设置铃声/振动、胶囊自动展开为悬浮卡片动态 ● 消失机制：待取餐状态展示15分钟；用户取餐完成，立即消失|N/A|

### 排队场景

**就餐排队：**

就餐排队场景及节点请按如下要求设计：

|**场景节点**|**节点设计模板**|**节点约束**|**主要特殊场景考虑**|
|:-------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------------------|:-----------------|
|排队中|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/5YRtbOT0RTijIrQJPjpCOw/zh-cn_image_0000002805986470.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=22B5DFECA208EAF905BCF9D83CCBFA077A3A7404F30FEAC2FBA1AF67B5A191A9)|N/A|用户成功取消排队，需立即结束实况窗。|
|即将到号|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/Hk9W7tFwRSWbQt5FCUdpvA/zh-cn_image_0000002834466153.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D5A67DDF2A49BE03BCE27F04B0741828560A66B385A483995941BCD9FCB33C5)|提醒方式：设置铃声/振动、胶囊自动展开为悬浮卡片动态|N/A|
|已到号|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/csdMWDolTuW0q9Do0JJ3gw/zh-cn_image_0000002806146400.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=9D521DB582B58CCC0A7C366ECAB273D28D78DBC5B5F534FCE95575441158D49E)|提醒方式：设置铃声/振动、抢占胶囊位置动态|N/A|
|已过号|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/IiGnBlWWQTurpq810Cv3PQ/zh-cn_image_0000002834386159.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=219B2B07F0CF1D8938AB164BEFA7603124C411606FEB604702D472AC4DC114B1)|消失机制：已过号状态展示5分钟|N/A|

**银行排队：**

银行排队场景及节点请按如下要求设计：

|**场景节点**|**节点设计模板**|**节点约束**|**主要特殊场景考虑**|
|:-------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------------------|:-------------------------------------------------|
|排队中|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/nbqr3V7LT2-dqjT-SHV1xQ/zh-cn_image_0000002805986472.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=2529F8DB6BD8AE5B31D9DFF159E5ACD26F8FB69744A700E42713504C6B56D64F)|N/A|● 用户成功取消排队，需立即结束实况窗。 ● 预约排队的场景，办理前30分钟开始展示实况窗提醒用户。|
|已到号|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/syRjFdXZRRGXl2jZZO_axg/zh-cn_image_0000002834466155.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=FE1AB938D2894326E25349D9F63E055BAD09D813B4F22CEC9AA6FE2F5113A62F)|提醒方式：设置铃声/振动、胶囊自动展开为悬浮卡片动态|N/A|
|已过号|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7/v3/UBM4HjYFQe-ofTHrlmSBAg/zh-cn_image_0000002806146402.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=9D646440237B908889DD2BB8DF403D58B0221574C56F2C9D9190D16A0AA351D2)|消失机制：已过号状态展示5分钟|N/A|

### 计时场景

计时场景，建议接入8小时内的计时场景（仅支持通过端侧创建与更新）。场景及节点请按如下要求设计：

|**场景节点**|**节点设计模板**|**主要特殊场景考虑**|
|:-------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:------------------------------------------------------------------|
|计时中|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/H8s5y2fARhKxUKdSJdNDew/zh-cn_image_0000002834386161.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=754EFC54B5B74367374A348383FF95F30DC98F6408ED0352010A24488FDF409B)|● 卡片辅助区需明确展示当前处于计时中状态，不得使用可能导致用户混淆当前状态的内容。 ● 用户主动或者被动终止计时，需立即结束实况窗。|
|暂停|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/_ZDmyxBzTGuY_SUuYP9RtA/zh-cn_image_0000002805986474.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=501E5AEB2994FFF8D0011D92F1FF12E4B5556CD6D14F6F7D96B6FC3C338C43B1)|卡片辅助区需明确展示当前处于暂停状态，不得使用可能导致用户混淆当前状态的内容。|

### 航班场景

航班场景在计划起飞前3个小时，开始展示实况窗。场景及节点请按如下要求设计：

|**场景节点**|**节点设计模板**|**节点约束**|**主要特殊场景考虑**|
|:-------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:--------------------------------------------|:--------------------------------------------------------------------------------------------------------------------------|
|未值机|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/M787Z9TVSeCW4JbxVZRNOQ/zh-cn_image_0000002834466157.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=98DF1626761E6DD1A5E6B5AEAC91F03E0286872D620D04E41F955451ABA91F92)|如不支持在线值机选座，需提示用户现场值机|● 用户退改签场景，需结束当前实况窗，按照用户后续新的航班行程重新创建实况窗。 ● 非实际出行用户，通过应用关注某个航班的场景，可以在应用界面上关注航班信息后展示实况窗，向用户展示航班的关键变动，如开始登机、已起飞、已抵达、航班延误、航班取消等。|
|已值机|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/LOaqrUR5RWy57KDJebl0Nw/zh-cn_image_0000002806146404.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=93A06B075DB1FAF4F86838753319627A75F241C9369379B1D970C5EF537E5569)|N/A|座位号变更，需及时更新实况窗，展示变更后的座位号信息。|
|开始登机|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/QiBrRDeKSRimHvtfAopTDw/zh-cn_image_0000002834386163.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=FECC002B5F2011BB54ADA1B4B12D12E13ABE8800DDADE3E91078C365F8FEDAFD)|提醒方式：设置铃声/振动、胶囊自动展开为悬浮卡片动态|N/A|
|催促登机|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/6g84OGOTS2Sm1ihIaDIocw/zh-cn_image_0000002805986476.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=442D076E1B3B2B75BFF187E97920CAA054A7E37542E1B12A475B66261DAF3F77)|如用户已登机，则无需出现该节点|N/A|
|已登机|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/LEijWI7STLS-LsusoMJEjQ/zh-cn_image_0000002834466159.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB3C1740076AC8938D911709688A9DFB7BA6D7EAB5342D1B1A034300AB21A882)|N/A|N/A|
|已起飞|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/mWzTV82AS72NibhYfYW89g/zh-cn_image_0000002806146406.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=4ACC70A845C3F19193D2A0FAD5E70E8157FF774865B2ED8F45F5EFA20D14C8C8)|N/A|N/A|
|已抵达|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/nRdWcbAmTTGmCHeYXNWIWQ/zh-cn_image_0000002834386165.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=BCCEA3E815DD66E12614703CB5F5C4D5D000090A03EA2C4765C9CF78FCE8B8E5)|消失机制：无行李场景，立即消失；有行李场景，展示30-60分钟|N/A|
|延误|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/2HdhOibPQi6y5aPpYFTr5Q/zh-cn_image_0000002805986478.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=ECFE241B0DE32DE883797326B77CC1360090FB1B077DD01FFEC9E2356BFEA7D3)|提醒方式：设置铃声/振动、胶囊自动展开为悬浮卡片动态|延误场景，需更新扩展区标签，展示延误提示及预估晚点时间。|
|取消|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/3GhnntNxQNynB4hrEe8m0w/zh-cn_image_0000002834466161.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=420D71AEBE6FF8F449AF59169E9923B3F44E9E23DEF91354A4EF5C2C9C460AD0)|● 提醒方式：设置铃声/振动、胶囊自动展开为悬浮卡片动态 ● 消失机制：展示不超过30分钟|航班取消、航班中转、航班返航、航班备降、航班失联、航班失事等场景，建议应用在规划实况窗时，同步考虑并提交上述特殊场景方案。|
|登机口变更|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/ZcH3HgITSOqhFmPjLdg9aw/zh-cn_image_0000002806146408.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=3BF56E492B9B59FDBAAE6A5CAE796E28608BBEE341A93E0796451C3715BC7741)|提醒方式：设置铃声、振动，胶囊自动展开为悬浮卡片动态|登机口变更，需及时更新实况窗，并设置消息提醒，展示变更后的登机口信息。|

### 高铁场景

在计划出发前1个小时，开始展示实况窗通知。

|**场景节点**|**节点设计模板**|**节点约束**|**主要特殊场景考虑**|
|:-------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|计划出发|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/fy1ef096SE2yRYwTDkZF1w/zh-cn_image_0000002834386167.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=7BBDBEF5CD9CDEE33E9652FD4FC885C2A8F01AF79611F0E31C08468EFDB08352)|N/A|● 高铁晚点，需更新消息，展示延误提示，展示预估出发时间。 ● 临时停车，需更新消息，展示停车提示，及时告知用户关键信息（如停车原因、预估出发时间）。 ● 高铁取消，需更新消息，展示取消提示，及时告知用户高铁关键信息。 ● 用户改签：用户改签后，以最新的行程展示在实况窗中，并取消已经过期的行程。 ● 用户退票：用户取消行程后，结束正在展示中的实况窗。|

### 共享租赁场景

共享租赁，建议接入8小时内的租赁场景。

|**场景节点**|**节点设计模板**|**节点约束**|**主要特殊场景考虑**|
|:-------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------------------|:------------------------------|
|待支付|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/ZH5d-lEXSB-hxBfAZeFCYQ/zh-cn_image_0000002805986480.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=007C3FC27CA23E0D35ABC382EB015A3B08302EE0CECC52D560FF62D7A096C239)|N/A|用户临时暂停租赁场景，需让用户及时感知租赁状态变化。|
|租赁中|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/QRjw-qJmT1OiEFvwg4tK8A/zh-cn_image_0000002834466163.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=8A173A321AC5958C5B3F4F868AA4C24448BDA94043B71588E2A3226AFD4C72CD)|N/A|N/A|
|租赁异常|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/eIDMDk7wT2uAH3pbkL3IsA/zh-cn_image_0000002806146410.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=C116AEFA2777BD267477E7A5845D24D47570851B84E0EBFDF794D75892BA09D7)|提醒方式：设置铃声/振动、胶囊自动展开为悬浮卡片动态|用户租赁物品故障或因其他原因导致无法正常租赁，需及时告知用户。|

### 运动锻炼场景

|**场景节点**|**节点设计模板**|**主要特殊场景考虑**|
|:-------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------|
|运动中|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/8uJwqK7iTWWr4W9axMJTPQ/zh-cn_image_0000002834386169.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E50384FD528DEDAFA596A75AB7BBE2F059C60419124B16111D52BCCC072A789)|运动中断或暂停时，需及时告知用户。|
|运动暂停|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/tqh6ibI0QhK9Scd6aigsag/zh-cn_image_0000002805986482.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=F9420FD37A290D7307D7887B1431876CA88FD2C4326283C4E4E12EFA55B02AE5)|运动出现异常状态时，需及时告知用户。|

### 导航场景

|**场景节点**|**节点设计模板**|**主要特殊场景考虑**|
|:-------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:--------------------|
|导航中|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/QCjjdBysTuqTgbAxMcqxUw/zh-cn_image_0000002834466165.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=9D600F2DA958B059C8BC8D9335852E63BFCA7BBEBB8E8B43BC8FC7B288AB5E56)|变更路线后，需及时告知用户最新的导航路线。|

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


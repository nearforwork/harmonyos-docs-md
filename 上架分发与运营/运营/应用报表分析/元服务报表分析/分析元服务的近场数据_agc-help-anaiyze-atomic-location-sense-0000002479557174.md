# 分析元服务的近场数据

## 近场服务分析

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console#/)，进入"应用管理"页面。
2. 选择目标元服务后，左侧导航栏选择"数据分析 > 近场分析 > 近场服务分析"。 "近场服务分析"报表由[核心指标](#section1943831854512)、[曝光和使用数据概览卡片](#section543922312352)、[曝光和使用数据TOP5柱状图](#section1122010155458)与[曝光和使用数据明细表格](#section1583964384714)构成，有助于您直观了解近场推荐在运营场景中的基础数据状况，评估产品价值与运营成本，实现数据驱动的精细化运营，从而促进用户流量的增长。

   > 说明
   >
   > 目前近场服务处于灰度开放阶段，使用服务之前，请先发送邮件[申请开通近场服务权限](https://developer.huawei.com/consumer/cn/doc/app/agc-help-location-sense-apply-permission-0000002382902149#section1337155051819)。

### 核心指标

该模块展示元服务下所有已经上线的卡片数、POI数、信标数和NFC标签数。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/0_x4hm-7RamP2zPQTZdlcg/zh-cn_image_0000002719089884.png?HW-CC-KV=V1&HW-CC-Date=20261201T032830Z&HW-CC-Expire=31536000000&HW-CC-Sign=1DFA79F72D5ED95EBD9471DF83454A8350FAB1FE7B8421C6BB460BCB4CD556B3)

数据指标说明。

|指标名称|指标说明|
|:------|:-----------------------------------|
|已上线卡片数|统计状态为"已上线"且开放范围为"全网"的卡片。|
|POI数量|统计已经关联了近场服务，且关联的近场服务开放范围为"全网"的POI。|
|信标数量|统计已经关联了近场服务，且关联的近场服务开放范围为"全网"的信标。|
|NFC标签数量|统计已经关联了近场服务，且关联的近场服务开放范围为"全网"的NFC标签。|

### 曝光和使用数据概览卡片

该模块展示所选过滤条件和时间段内的"曝光量"、"点击量"、"曝光率"、"曝光用户数"、"点击用户数"、"用户点击率"指标的总数据、较上周期的环比值及数据变化趋势。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/iRFwAZiYSDar10s3K4VN-g/zh-cn_image_0000002748529791.png?HW-CC-KV=V1&HW-CC-Date=20261201T032830Z&HW-CC-Expire=31536000000&HW-CC-Sign=BAB450019B4E81A5DFB3CE32E75777157B8945B2C662B50ADF3221AF66247396)

* 点击"渠道类型"，选择"小艺建议"或"花瓣地图"渠道，页面会展示对应渠道的详细数据。 说明
  >
  > 目前仅元服务支持"花瓣地图"渠道，HarmonyOS应用不支持。
* 点击右上角选择日期范围，时间跨度不得超过180天。您可以选择预定时间段（支持"昨天"、"过去7天"、"过去14天"、"过去30天"、"本周"、"上周"、"本月"和"上月"）或输入自定义范围，界面默认展示过去7天的时间段。日期时间为"北京时间UTC+8"。

### 曝光和使用数据TOP5柱状图

该模块默认展示所选时间段内的"曝光量"指标按照渠道类型维度降序排列的情况，包含TOP5名称、数据百分比和数量。
> 说明
>
> 除了"曝光量"，还支持下拉筛选"点击量"、"曝光用户数"或"点击用户数"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/gpK7ysRITu-ogEQCe9Lmrw/zh-cn_image_0000002718929966.png?HW-CC-KV=V1&HW-CC-Date=20261201T032830Z&HW-CC-Expire=31536000000&HW-CC-Sign=FB8E3973071587CA880B0E6112F9932F4D80495637E783ECA47FC767659E22CA)

### 曝光和使用数据明细表格

该模块默认展示所选时间段内按"日期"降序排列的曝光和使用数据明细，包括渠道类型及指标数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/UWy60FucRmeeFC38UIQCiQ/zh-cn_image_0000002719089888.png?HW-CC-KV=V1&HW-CC-Date=20261201T032830Z&HW-CC-Expire=31536000000&HW-CC-Sign=A736719721CDFF101E467C174C8A3167BEC2D382B76C0DCA52F9B512BA3AEEA1)

* 点击表格列的正三角/倒三角按钮，可以按该指标进行升序/降序排列。
* 点击表格上方的"下载表格"按钮，可以将数据下载到本地。

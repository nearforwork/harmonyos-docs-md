# 开放数据和权限总览

## 开放数据总览

当前提供如下Health Service Kit数据，开发者可申请对应数据权限进行应用开发。开放等级中，![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/BQDAXMEfQcSDWZC3YY3bPQ/zh-cn_image_0000002815579018.png?HW-CC-KV=V1&HW-CC-Date=20261225T101708Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A9D1B5352458307927353FD964AC0DA939A3CFE7BCDC8DE51CF2133205C3932)表示该数据权限为高阶数据，暂不对个人开发者开放。如需使用，请使用企业账号重新注册并申请权限；![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/84a_JIy5QvOUAuljEi9tHw/zh-cn_image_0000002843858761.png?HW-CC-KV=V1&HW-CC-Date=20261225T101708Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A776F04BD8885DE8F7D4321D29FEE2B1EA28FA28D7964DA83EC339A0527629C)表示该数据权限为基础数据，个人及企业开发者均可申请查询/使用。
> 说明
>
> * 数据及时性体验依赖用户使用方式，若穿戴设备未连接至手机蓝牙、华为运动健康App未设置后台保活等情况下，将无法保证数据及时性体验。开发者需考虑数据及时性体验各类极端情况，综合判断合适的数据使用场景，确保给用户提供的产品/服务的稳定性，保证用户体验。
>
> * 相关数据类型对应权限参考[权限说明](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-permission-description)。

**表1** **采样数据**

|数据子类|数据项|开放等级|数据及时性|支持读|支持写|
|:--------------------------------------------------------------------------------------------|:--------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----|:--|:--|
|[日常活动](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-daily-activities)|步数、热量、距离等日常活动数据|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/ARybcEmdQzKgTm_4qFAxTw/zh-cn_image_0000002843858761.png?HW-CC-KV=V1&HW-CC-Date=20261225T101708Z&HW-CC-Expire=31536000000&HW-CC-Sign=4269E4C79B8CBBB470A44F143E6214664FA23C9543A89C9FF653A0FBA07D2C90)|小时级|Y|Y|
|[心率](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-heart-rate)|动态心率、静息心率、心率变异性|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/noLbfkekSTOkxvILKtRxCA/zh-cn_image_0000002815579018.png?HW-CC-KV=V1&HW-CC-Date=20261225T101708Z&HW-CC-Expire=31536000000&HW-CC-Sign=5EEDC0089B56E1173378D51798CE598478BDE7EFCE603A73A017C7EE9E537191)|小时级|Y|Y|
|[血氧](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-blood-oxygen)|瞬时血氧饱和度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/Pyppl_ZmSFGwRDggFyPaxQ/zh-cn_image_0000002815579018.png?HW-CC-KV=V1&HW-CC-Date=20261225T101708Z&HW-CC-Expire=31536000000&HW-CC-Sign=F5B01A588326951AC21C4AC7B95A176F046D6041CCCA34DE7D73AA355A31A6A1)|小时级|Y|Y|
|[压力](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-stress)|压力得分|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/QMyHuzwoS9CeN4JZnU7EnA/zh-cn_image_0000002815579018.png?HW-CC-KV=V1&HW-CC-Date=20261225T101708Z&HW-CC-Expire=31536000000&HW-CC-Sign=A0F3D0B5340FEADBD50490802AC1D2FC7A30B2770A55FEACAD368ECD71FE754B)|小时级|Y|Y|
|[体温](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-body-temperature)|体温、皮肤体温|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/7V6kIjpOSWu5tMMbcv5r8g/zh-cn_image_0000002815579018.png?HW-CC-KV=V1&HW-CC-Date=20261225T101708Z&HW-CC-Expire=31536000000&HW-CC-Sign=334ED516F0BAD020CAC86650F1404029C4504605F2B981994FDECB4E67CAEB9E)|分钟级|Y|Y|
|[血压](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-blood-pressure)|收缩压、舒张压、脉搏等|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/EZ1A2tXzTYmjR6CIs26u_Q/zh-cn_image_0000002815579018.png?HW-CC-KV=V1&HW-CC-Date=20261225T101708Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC9BA6B208F6C1B013430E5E5AAF30431263A89FF45D034C6D3A70B93B713C02)|分钟级|Y|Y|
|[体重](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-weight)|体重、体脂、BMI等|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/57-UDHpxSHqM2YacEVwyRQ/zh-cn_image_0000002815579018.png?HW-CC-KV=V1&HW-CC-Date=20261225T101708Z&HW-CC-Expire=31536000000&HW-CC-Sign=4CEF60B3BB838C5AB48F8F3287D84E0BD5EAC001DB9D60CD306C100A89468685)|分钟级|Y|Y|
|[身高](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-height)|身高|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/GUeogbSQQF-pNbt-K3bdYA/zh-cn_image_0000002815579018.png?HW-CC-KV=V1&HW-CC-Date=20261225T101708Z&HW-CC-Expire=31536000000&HW-CC-Sign=921230C965E0B0630A9F52E00AB0221EDA05D0932F652ED7F6AF472E08B6F9C7)|分钟级|Y|Y|
|[情绪](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-emotion)|情绪数据|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/ZwEmGhapSlqY9f-_b5TgqA/zh-cn_image_0000002815579018.png?HW-CC-KV=V1&HW-CC-Date=20261225T101708Z&HW-CC-Expire=31536000000&HW-CC-Sign=44026934D0C596B6C595F1232D08626D80AE33C1872481F0940334BF0663B914)|小时级|Y|Y|

**表2** **健康记录和锻炼记录**

|数据子类|数据项|开放等级|数据及时性|支持读|支持写|
|:------------------------------------------------------------------------------------------------------|:--------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----|:--|:--|
|[睡眠](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-sleeprecord)|睡眠分期采样数据、睡眠记录|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/1658E8XpSm6b_K78mgTnOg/zh-cn_image_0000002815579018.png?HW-CC-KV=V1&HW-CC-Date=20261225T101708Z&HW-CC-Expire=31536000000&HW-CC-Sign=CDB37A67B1CDE7DF932D3EC9E3287CE8FCC8863EB48A88C9B3332C6053EE519B)|分钟级|Y|Y|
|[生理周期](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-menstrualcycle)|月经量、痛经程度、身体状况、心情、皮肤状态、排卵检测结果、阴道斑点|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/YS0povj3RkaFbifXWH_EDg/zh-cn_image_0000002815579018.png?HW-CC-KV=V1&HW-CC-Date=20261225T101708Z&HW-CC-Expire=31536000000&HW-CC-Sign=536162937DAE62249EC16403E5CB526E46D85237AD0798673EDAD8F0586D5EE3)|小时级|Y|N|
|[锻炼记录数据](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-exercisesequence-summary)|跑步、骑行、健走、跳绳、跑步机等运动和健身类型|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/ivMnPNdgTayIHrTsOgUtew/zh-cn_image_0000002843858761.png?HW-CC-KV=V1&HW-CC-Date=20261225T101708Z&HW-CC-Expire=31536000000&HW-CC-Sign=E858863CE3C54836C117F8D3FA741DD798E0E1B9F5D15C4C3D30DB7A087E8F30)|分钟级|Y|Y|

## 权限说明

运动健康数据读写以及运动联动接口调用需要相应的权限，权限申请参考[申请运动健康服务](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-apply)，数据类型对应权限如下：

|数据类型|Harmony SDK类型常量|读权限|写权限|
|:----|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------|:----------------------------------|
|日常活动|[samplePointHelper.dailyActivities.DATA_TYPE](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/health-api-samplepointhelper#常量-3)|日常活动数据（读）|日常活动数据（写）|
|动态心率|[samplePointHelper.heartRate.DATA_TYPE](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/health-api-samplepointhelper#常量-5)|心率数据（读）|心率数据（写）|
|静息心率|[samplePointHelper.restingHeartRate.DATA_TYPE](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/health-api-samplepointhelper#常量-8)|心率数据（读）|心率数据（写）|
|血氧|[samplePointHelper.bloodOxygenSaturation.DATA_TYPE](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/health-api-samplepointhelper#常量)|血氧数据（读）|血氧数据（写）|
|压力|[samplePointHelper.stress.DATA_TYPE](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/health-api-samplepointhelper#常量-10)|压力数据（读）|压力数据（写）|
|体温|[samplePointHelper.bodyTemperature.DATA_TYPE](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/health-api-samplepointhelper#常量-2)|体温数据（读）|体温数据（写）|
|皮肤体温|[samplePointHelper.skinTemperature.DATA_TYPE](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/health-api-samplepointhelper#常量-9)|体温数据（读）|体温数据（写）|
|血压|[samplePointHelper.bloodPressure.DATA_TYPE](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/health-api-samplepointhelper#常量-1)|血压数据（读）|血压数据（写）|
|身高|[samplePointHelper.height.DATA_TYPE](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/health-api-samplepointhelper#常量-7)|体脂数据（读）|体脂数据（写）|
|体重|[samplePointHelper.weight.DATA_TYPE](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/health-api-samplepointhelper#常量-11)|体脂数据（读）|体脂数据（写）|
|情绪|[samplePointHelper.emotion.DATA_TYPE](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/health-api-samplepointhelper#常量-4)|情绪数据（读）|情绪数据（写）|
|心率变异性|[samplePointHelper.heartRateVariability.DATA_TYPE](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/health-api-samplepointhelper#常量-6)|心率数据（读）|心率数据（写）|
|睡眠|[healthSequenceHelper.sleepRecord.DATA_TYPE](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/health-api-healthsequencehelper#常量) [healthSequenceHelper.sleepNapRecord.DATA_TYPE](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/health-api-healthsequencehelper#常量-1)|睡眠数据（读）|睡眠数据（写）|
|锻炼记录|[exerciseSequenceHelper.DATA_TYPE](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/health-api-exercisesequencehelper#常量)|锻炼记录概要（读） 锻炼记录详情数据（读） 锻炼记录位置详情数据（读）|锻炼记录概要（写） 锻炼记录详情数据（写） 锻炼记录位置详情数据（写）|

> 说明
>
> * 如需读/写锻炼记录，请申请锻炼记录概要的读/写权限。
>
> * 如需读/写锻炼记录且关联对应的详情数据，则需同时申请锻炼记录概要读/写权限、锻炼记录详情数据的读/写权限。
>
> * 如需读/写锻炼记录且关联的详情数据包含位置详情，则需同时申请锻炼记录概要读/写权限、锻炼记录详情数据读/写、锻炼记录位置详情数据的读/写权限。


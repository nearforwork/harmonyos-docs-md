# 开放数据和权限总览

## 开放数据总览

当前提供如下Health Service Kit数据，开发者可申请对应数据权限进行应用开发。开放等级中，![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/ekEa9ht9TzOr0x1ySKg7rQ/zh-cn_image_0000002797992734.png?HW-CC-KV=V1&HW-CC-Date=20261130T072729Z&HW-CC-Expire=31536000000&HW-CC-Sign=8431D7D17D49DC45F5FB1DD70CC181E3951A11BEBA3EC1F1020947DF7876A134)表示该数据权限为高阶数据，暂不对个人开发者开放。如需使用，请使用企业账号重新注册并申请权限；![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/0LKrgnHdSFmYIx9YMbf9VA/zh-cn_image_0000002826632601.png?HW-CC-KV=V1&HW-CC-Date=20261130T072729Z&HW-CC-Expire=31536000000&HW-CC-Sign=20D9DEB9A38E56B783FDFFD53C0DE46D4BF6440498ED992CE0D3C479DBF45126)表示该数据权限为基础数据，个人及企业开发者均可申请查询/使用。
> 说明
>
> * 数据及时性体验依赖用户使用方式，若穿戴设备未连接至手机蓝牙、华为运动健康App未设置后台保活等情况下，将无法保证数据及时性体验。开发者需考虑数据及时性体验各类极端情况，综合判断合适的数据使用场景，确保给用户提供的产品/服务的稳定性，保证用户体验。
>
> * 相关数据类型对应权限参考[权限说明](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-permission-description)。

**表1** **采样数据**

|数据子类|数据项|开放等级|数据及时性|支持读|支持写|
|:--------------------------------------------------------------------------------------------|:--------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----|:--|:--|
|[日常活动](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-daily-activities)|步数、热量、距离等日常活动数据|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/Oa4wJ4AiTi-X5PzT2O7P8w/zh-cn_image_0000002826632601.png?HW-CC-KV=V1&HW-CC-Date=20261130T072729Z&HW-CC-Expire=31536000000&HW-CC-Sign=0FCC7C895DFD17DADEAC604880B6851D48AAEE06ADFBB2CC9A21B0B5572B0AD4)|小时级|Y|Y|
|[心率](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-heart-rate)|动态心率、静息心率、心率变异性|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/vZbvPm8QSHWrRXbPP--1nQ/zh-cn_image_0000002797992734.png?HW-CC-KV=V1&HW-CC-Date=20261130T072729Z&HW-CC-Expire=31536000000&HW-CC-Sign=C3207D9CB2B6D18704B9BE441E900B923A98730749A643B3577E658AE9165D72)|小时级|Y|Y|
|[血氧](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-blood-oxygen)|瞬时血氧饱和度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/dgEvxyRKSVOsPBtoMDHFIA/zh-cn_image_0000002797992734.png?HW-CC-KV=V1&HW-CC-Date=20261130T072729Z&HW-CC-Expire=31536000000&HW-CC-Sign=0953E18A2B65A8E23AEA4BC035739573056450F454D84A4F89D0C598F839658D)|小时级|Y|Y|
|[压力](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-stress)|压力得分|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/0BclADKHQ2qh6wODnjJ_XQ/zh-cn_image_0000002797992734.png?HW-CC-KV=V1&HW-CC-Date=20261130T072729Z&HW-CC-Expire=31536000000&HW-CC-Sign=8AD751BC2F29B48BBA60DC7AC6AE4C1F2521D5A29AFAF3EC01B105DAF451DD0D)|小时级|Y|Y|
|[体温](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-body-temperature)|体温、皮肤体温|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/v9x_Ok06Tq-ym8oFuZRE1A/zh-cn_image_0000002797992734.png?HW-CC-KV=V1&HW-CC-Date=20261130T072729Z&HW-CC-Expire=31536000000&HW-CC-Sign=C95AE45ED862B3CB3F9E10C4D17D270472BA76B92DB7BF470B10E9CC16DE5AF7)|分钟级|Y|Y|
|[血压](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-blood-pressure)|收缩压、舒张压、脉搏等|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/KiGXfJ7PTEaE0NzY7kaKhw/zh-cn_image_0000002797992734.png?HW-CC-KV=V1&HW-CC-Date=20261130T072729Z&HW-CC-Expire=31536000000&HW-CC-Sign=058C5B8F8A65935226E0851BAF8845A1976A90C7FC826D42C7BCE4C5E64CDB3D)|分钟级|Y|Y|
|[体重](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-weight)|体重、体脂、BMI等|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/JfeIuGjMQRu0f5D-SLx5JA/zh-cn_image_0000002797992734.png?HW-CC-KV=V1&HW-CC-Date=20261130T072729Z&HW-CC-Expire=31536000000&HW-CC-Sign=C2F421F47EC3273511D222A50AD81AA2533E275ECA408FE53239205C247A1D06)|分钟级|Y|Y|
|[身高](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-height)|身高|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/aywbeDSaTAyu7dSyiboTgw/zh-cn_image_0000002797992734.png?HW-CC-KV=V1&HW-CC-Date=20261130T072729Z&HW-CC-Expire=31536000000&HW-CC-Sign=A988A3E71D18DA57EF22FA8904B1AD9979EFBCB5F5CE82B58C8EEEC12775E44E)|分钟级|Y|Y|
|[情绪](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-emotion)|情绪数据|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/aNp4a54iQgac0nIkshZj4Q/zh-cn_image_0000002797992734.png?HW-CC-KV=V1&HW-CC-Date=20261130T072729Z&HW-CC-Expire=31536000000&HW-CC-Sign=02412E289FF0B29DEBD9C4805B6E5BA7FD5385B0B5E6CE2D3F2594AFE8745855)|小时级|Y|Y|

**表2** **健康记录和锻炼记录**

|数据子类|数据项|开放等级|数据及时性|支持读|支持写|
|:------------------------------------------------------------------------------------------------------|:--------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----|:--|:--|
|[睡眠](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-sleeprecord)|睡眠分期采样数据、睡眠记录|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/EjTnsPdsQ-CL0LmYK-Dhvg/zh-cn_image_0000002797992734.png?HW-CC-KV=V1&HW-CC-Date=20261130T072729Z&HW-CC-Expire=31536000000&HW-CC-Sign=73158CA49363FA380E9FBD5EDE803688451AE838045BE624C8D204990B012ADE)|分钟级|Y|Y|
|[生理周期](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-menstrualcycle)|月经量、痛经程度、身体状况、心情、皮肤状态、排卵检测结果、阴道斑点|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/-4ZxbKMoRvyjgAYIG8ypdg/zh-cn_image_0000002797992734.png?HW-CC-KV=V1&HW-CC-Date=20261130T072729Z&HW-CC-Expire=31536000000&HW-CC-Sign=77F6A05DADFDA52148E0507A776F277E7EF71A224D50D29F60891B5A0D66B963)|小时级|Y|N|
|[锻炼记录数据](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-exercisesequence-summary)|跑步、骑行、健走、跳绳、跑步机等运动和健身类型|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/9zbDNmauSOmoikwIqmVcCw/zh-cn_image_0000002826632601.png?HW-CC-KV=V1&HW-CC-Date=20261130T072729Z&HW-CC-Expire=31536000000&HW-CC-Sign=A9D8E1348FD1D726896357285EFD2B61DD7C195557933D04F2F7FF87F4ECC15A)|分钟级|Y|Y|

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


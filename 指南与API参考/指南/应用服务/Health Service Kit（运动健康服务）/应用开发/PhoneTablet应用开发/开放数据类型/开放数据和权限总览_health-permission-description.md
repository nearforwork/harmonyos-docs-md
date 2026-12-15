# 开放数据和权限总览

## 开放数据总览

当前提供如下Health Service Kit数据，开发者可申请对应数据权限进行应用开发。开放等级中，![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/RVWh5xlFSp6f6DPTrkZP4g/zh-cn_image_0000002806146352.png?HW-CC-KV=V1&HW-CC-Date=20261215T061724Z&HW-CC-Expire=31536000000&HW-CC-Sign=F22C8348F3DA4421B254371C010086C12B9F81B9200CC7379588BF2CB0E8F224)表示该数据权限为高阶数据，暂不对个人开发者开放。如需使用，请使用企业账号重新注册并申请权限；![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0d/v3/HFo5z9JoRzCaCO_hUE0B9A/zh-cn_image_0000002834386111.png?HW-CC-KV=V1&HW-CC-Date=20261215T061724Z&HW-CC-Expire=31536000000&HW-CC-Sign=82256E084D71433CA558D2B10E1087F7EC6BED9DC842958BB839982ECD101CC8)表示该数据权限为基础数据，个人及企业开发者均可申请查询/使用。
> 说明
>
> * 数据及时性体验依赖用户使用方式，若穿戴设备未连接至手机蓝牙、华为运动健康App未设置后台保活等情况下，将无法保证数据及时性体验。开发者需考虑数据及时性体验各类极端情况，综合判断合适的数据使用场景，确保给用户提供的产品/服务的稳定性，保证用户体验。
>
> * 相关数据类型对应权限参考[权限说明](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-permission-description)。

**表1** **采样数据**

|数据子类|数据项|开放等级|数据及时性|支持读|支持写|
|:--------------------------------------------------------------------------------------------|:--------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----|:--|:--|
|[日常活动](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-daily-activities)|步数、热量、距离等日常活动数据|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/wEWz_QjJR4astpbyCkGbSg/zh-cn_image_0000002834386111.png?HW-CC-KV=V1&HW-CC-Date=20261215T061724Z&HW-CC-Expire=31536000000&HW-CC-Sign=7EA61A44F832A3AD4701C1BB9CE91D2814001F727FC70E3C8B519C6DA8E9ADEA)|小时级|Y|Y|
|[心率](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-heart-rate)|动态心率、静息心率、心率变异性|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/jswXHZbGSXiGIs40j5rWxA/zh-cn_image_0000002806146352.png?HW-CC-KV=V1&HW-CC-Date=20261215T061724Z&HW-CC-Expire=31536000000&HW-CC-Sign=B0EB319BC64898CAC7BDCED343AEDCF9035DB71E5BDF1315BC01718B7FEE4B06)|小时级|Y|Y|
|[血氧](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-blood-oxygen)|瞬时血氧饱和度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/9v1HfgZITt2imPt5ooD3oQ/zh-cn_image_0000002806146352.png?HW-CC-KV=V1&HW-CC-Date=20261215T061724Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB8F2975F4D5BF6587902F271323C8B296A061AD44495193BB0A56EF25C91534)|小时级|Y|Y|
|[压力](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-stress)|压力得分|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/2BwSumzsT0mlzXd44z98kg/zh-cn_image_0000002806146352.png?HW-CC-KV=V1&HW-CC-Date=20261215T061724Z&HW-CC-Expire=31536000000&HW-CC-Sign=11AA62E916577BE80F0D2BAABABF5AA082F92ADCF9A2545757BD0CE1856FCC4B)|小时级|Y|Y|
|[体温](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-body-temperature)|体温、皮肤体温|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/PrHls35qSTGYvvAorBD0Ng/zh-cn_image_0000002806146352.png?HW-CC-KV=V1&HW-CC-Date=20261215T061724Z&HW-CC-Expire=31536000000&HW-CC-Sign=75ABF2AD66C7F4E17A36CE76652319635A5C3659284D45D7199E2DA1800F9850)|分钟级|Y|Y|
|[血压](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-blood-pressure)|收缩压、舒张压、脉搏等|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/4aj2WdhISBWT5-QfA70Qng/zh-cn_image_0000002806146352.png?HW-CC-KV=V1&HW-CC-Date=20261215T061724Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9837BAA154942574C36C5BA20D77EA8A4589438EF342CDBC5860F9E485E082A)|分钟级|Y|Y|
|[体重](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-weight)|体重、体脂、BMI等|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/uaPLcUXrSj2zoxlqP7EOZg/zh-cn_image_0000002806146352.png?HW-CC-KV=V1&HW-CC-Date=20261215T061724Z&HW-CC-Expire=31536000000&HW-CC-Sign=8211D886A72C3493833559D014A0220FE756BE15605006F90CDC71515F0151CA)|分钟级|Y|Y|
|[身高](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-height)|身高|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/fOYtL2nBS0St8ZYbclKvsw/zh-cn_image_0000002806146352.png?HW-CC-KV=V1&HW-CC-Date=20261215T061724Z&HW-CC-Expire=31536000000&HW-CC-Sign=EAE8201B1760F95D0359B496F49BD1A03335F3E34D554EC795D064F384741B56)|分钟级|Y|Y|
|[情绪](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-emotion)|情绪数据|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/3_PwuF4WRueVmKBmp5Bcuw/zh-cn_image_0000002806146352.png?HW-CC-KV=V1&HW-CC-Date=20261215T061724Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D575D6B977BA0569178A57E0B054117684A4DB412EDA5A87A5CCDD5014922DE)|小时级|Y|Y|

**表2** **健康记录和锻炼记录**

|数据子类|数据项|开放等级|数据及时性|支持读|支持写|
|:------------------------------------------------------------------------------------------------------|:--------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----|:--|:--|
|[睡眠](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-sleeprecord)|睡眠分期采样数据、睡眠记录|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/C9TuK9kyQXuy1s7X2bp5NA/zh-cn_image_0000002806146352.png?HW-CC-KV=V1&HW-CC-Date=20261215T061724Z&HW-CC-Expire=31536000000&HW-CC-Sign=A6770BE0DA947E8D13B26FC2AE670217FAB09D7D35970069F15EA75760E87163)|分钟级|Y|Y|
|[生理周期](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-menstrualcycle)|月经量、痛经程度、身体状况、心情、皮肤状态、排卵检测结果、阴道斑点|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/-RcmB9wnTgOtQgQ06NPfxw/zh-cn_image_0000002806146352.png?HW-CC-KV=V1&HW-CC-Date=20261215T061724Z&HW-CC-Expire=31536000000&HW-CC-Sign=76F724439351CF5A3160D7249FE9D65EC43946186B3D56C456E537D32D546C65)|小时级|Y|N|
|[锻炼记录数据](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-exercisesequence-summary)|跑步、骑行、健走、跳绳、跑步机等运动和健身类型|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/y-ctlf8VQpa_BnoTPfjBeg/zh-cn_image_0000002834386111.png?HW-CC-KV=V1&HW-CC-Date=20261215T061724Z&HW-CC-Expire=31536000000&HW-CC-Sign=6F248DEF703ED505FBECED4885853DCA4C1E07BB2095E644E21EA5A372A74FD8)|分钟级|Y|Y|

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


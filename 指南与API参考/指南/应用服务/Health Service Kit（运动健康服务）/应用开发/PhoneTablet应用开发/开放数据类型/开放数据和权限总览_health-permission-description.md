# 开放数据和权限总览

## 开放数据总览

当前提供如下Health Service Kit数据，开发者可申请对应数据权限进行应用开发。开放等级中，![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/Zb6wWGZnRkq4q2N7ZVpRpA/zh-cn_image_0000002801148150.png?HW-CC-KV=V1&HW-CC-Date=20261208T060757Z&HW-CC-Expire=31536000000&HW-CC-Sign=033A0140B64007B80D457C78341FB8DEC2C81EEAA4BD43B282BB0D0DBD30675C)表示该数据权限为高阶数据，暂不对个人开发者开放。如需使用，请使用企业账号重新注册并申请权限；![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/wq9DmaZ8QoyTT1AsA4OKFA/zh-cn_image_0000002829708005.png?HW-CC-KV=V1&HW-CC-Date=20261208T060757Z&HW-CC-Expire=31536000000&HW-CC-Sign=FEB157368140BDCD27912A93A28464C1E70C3A0D80E4F720506374534B8A9C21)表示该数据权限为基础数据，个人及企业开发者均可申请查询/使用。
> 说明
>
> * 数据及时性体验依赖用户使用方式，若穿戴设备未连接至手机蓝牙、华为运动健康App未设置后台保活等情况下，将无法保证数据及时性体验。开发者需考虑数据及时性体验各类极端情况，综合判断合适的数据使用场景，确保给用户提供的产品/服务的稳定性，保证用户体验。
>
> * 相关数据类型对应权限参考[权限说明](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-permission-description)。

**表1** **采样数据**

|数据子类|数据项|开放等级|数据及时性|支持读|支持写|
|:--------------------------------------------------------------------------------------------|:--------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----|:--|:--|
|[日常活动](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-daily-activities)|步数、热量、距离等日常活动数据|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/27SEd-NGR-S95i3SDm3Y_A/zh-cn_image_0000002829708005.png?HW-CC-KV=V1&HW-CC-Date=20261208T060757Z&HW-CC-Expire=31536000000&HW-CC-Sign=E14A1B8944ADF2B94922E5813C1206AC5978FF43C3B7D89731C923C832359EB4)|小时级|Y|Y|
|[心率](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-heart-rate)|动态心率、静息心率、心率变异性|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/sjUyfB_-SNSoUKR7GzBivQ/zh-cn_image_0000002801148150.png?HW-CC-KV=V1&HW-CC-Date=20261208T060757Z&HW-CC-Expire=31536000000&HW-CC-Sign=835121F8D8C434FC2F662E78791D44CE9DCDBD2C9DCF172C4BB143011878942E)|小时级|Y|Y|
|[血氧](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-blood-oxygen)|瞬时血氧饱和度|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/qlcJgCJ9TO6gjFqYYgYUzQ/zh-cn_image_0000002801148150.png?HW-CC-KV=V1&HW-CC-Date=20261208T060757Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F8813DF51B2D535F38D5FF0DB016E117BEC92A1D829C5DC21B730A4BDEEF960)|小时级|Y|Y|
|[压力](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-stress)|压力得分|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/Q_guknYXT0ip6-onAEpXQg/zh-cn_image_0000002801148150.png?HW-CC-KV=V1&HW-CC-Date=20261208T060757Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA1275F94F1544DCCBAA43B9A051BAD0CCB575E437C05763F2A9375691C1FC4F)|小时级|Y|Y|
|[体温](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-body-temperature)|体温、皮肤体温|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/HRf39uT3SSOosuSaMFVeRA/zh-cn_image_0000002801148150.png?HW-CC-KV=V1&HW-CC-Date=20261208T060757Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A27A7AC9DC51C6CCB413D52F28B8840DB2D2802D8B9B48C5B26240342CEA9F3)|分钟级|Y|Y|
|[血压](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-blood-pressure)|收缩压、舒张压、脉搏等|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/-DKnhgn_TX6aLK2_zl0Few/zh-cn_image_0000002801148150.png?HW-CC-KV=V1&HW-CC-Date=20261208T060757Z&HW-CC-Expire=31536000000&HW-CC-Sign=26DF509E3D6FE94259A65257A614937715627419BD9E0A7D9C6368CF692BF020)|分钟级|Y|Y|
|[体重](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-weight)|体重、体脂、BMI等|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/WAq6vmCQSNWh1EEfYeQFpA/zh-cn_image_0000002801148150.png?HW-CC-KV=V1&HW-CC-Date=20261208T060757Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B4B8655A0842DF59E38418719BBE57F50467CAED9310F87F47D7DED3032117E)|分钟级|Y|Y|
|[身高](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-height)|身高|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/AWyX7yG5TPeQJbquO91HPA/zh-cn_image_0000002801148150.png?HW-CC-KV=V1&HW-CC-Date=20261208T060757Z&HW-CC-Expire=31536000000&HW-CC-Sign=15DF1C04835284AA0BF08B1C29D7151071CB17F6B8F5CC7E7D78D3AD7FED4A35)|分钟级|Y|Y|
|[情绪](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-emotion)|情绪数据|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/_fzAkXaSSyK0sXgCf3Q6ug/zh-cn_image_0000002801148150.png?HW-CC-KV=V1&HW-CC-Date=20261208T060757Z&HW-CC-Expire=31536000000&HW-CC-Sign=C2FE4BD81BC532FB9C820206FC88738885DACDC2CE80C531EBAF732EF76B42C0)|小时级|Y|Y|

**表2** **健康记录和锻炼记录**

|数据子类|数据项|开放等级|数据及时性|支持读|支持写|
|:------------------------------------------------------------------------------------------------------|:--------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----|:--|:--|
|[睡眠](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-sleeprecord)|睡眠分期采样数据、睡眠记录|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/ifiCIiG8Sy-sCnIrXYUibA/zh-cn_image_0000002801148150.png?HW-CC-KV=V1&HW-CC-Date=20261208T060757Z&HW-CC-Expire=31536000000&HW-CC-Sign=A1B0C5588A5A3C96E38BA2991C61D7E3383ADCA542650B9AA5E0707FF3159818)|分钟级|Y|Y|
|[生理周期](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-menstrualcycle)|月经量、痛经程度、身体状况、心情、皮肤状态、排卵检测结果、阴道斑点|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/1AWhfvhtQv2bRuUpXliq5A/zh-cn_image_0000002801148150.png?HW-CC-KV=V1&HW-CC-Date=20261208T060757Z&HW-CC-Expire=31536000000&HW-CC-Sign=202635720D91FAA4D1ABE84B96FC110DFCBA815A883E1B830312FAC7AFB7E072)|小时级|Y|N|
|[锻炼记录数据](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-exercisesequence-summary)|跑步、骑行、健走、跳绳、跑步机等运动和健身类型|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/Aa2h_RC1Qha17TjHdKe1VQ/zh-cn_image_0000002829708005.png?HW-CC-KV=V1&HW-CC-Date=20261208T060757Z&HW-CC-Expire=31536000000&HW-CC-Sign=EFE678CDB1565BE65E23E666A365FE7DB860EB401E098F109A2F24745E18C70D)|分钟级|Y|Y|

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


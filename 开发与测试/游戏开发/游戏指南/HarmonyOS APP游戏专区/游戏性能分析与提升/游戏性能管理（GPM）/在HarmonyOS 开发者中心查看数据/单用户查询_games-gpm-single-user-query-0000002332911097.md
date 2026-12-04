# 单用户查询

您可在此处查看用户维度的性能数据，支持设置时间跨度，具体用户ID，指标范围及机型、版本等条件筛选过滤数据。同时每条数据提供详情页展示详细性能数据。
> 说明
>
> 客户端采集上报数据后3小时左右可在该页面查看性能数据。

## 查询单用户数据

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)， 选择"应用管理"，点击应用名称右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/DGJ32zEJSy-EM8piuT-njQ/zh-cn_image_0000002751445280.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=83BEEFE7AD7DF0944003C2D4F296BE8999750E497141C74FD78F09E32ADDD227)，在筛选列表选择需要查询单用户数据的游戏。
2. 点击"质量和运维 > 游戏性能调优 > 游戏性能管理 > 单用户查询"，按条件查询数据。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/CHFa3foYRjee31mnbb6z2w/zh-cn_image_0000002781004195.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=1CB093C719584CCF3DBD6A0E91E85983F8ED5E48076CFDE7AAED3C1BF4100B5E)

## 查看详情

在单用户查询列表点击"操作"列"查看详情"，可进入详情页查看该条记录更详细性能统计数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/X2e4rqwMTcykNHUKRhOpJQ/zh-cn_image_0000002792080571.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D055EC8DAF5E3FEC5B95BB8A2930D2AB16729F549E490ACD9754AB7ED685D88)

详情页包括对局性能总览，基础信息，FPS数据，CPU数据，内存数据，功耗数据六个模块。各模块页面展示及指标说明见下文。
> 说明
>
> 鼠标悬停折线图上任一点，您可查看该坐标点各指标的具体数值。

### 对局性能总览

当前对局数据速览，详细数据可在下面每个模块中查看。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/THt-oerWTDKdJ8AGy3Ea6w/zh-cn_image_0000002052332661.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=7776649F806F7736C5D06A602D279BB3AE20BC92C29C3BA93627DE8D504C9FF7)

|数据项|说明|
|:--------------------|:-------------------------------------------------------|
|FPS均值（帧/秒）|总帧数除以总时间（秒）。每秒帧数FPS（frame per second）= 1000ms/帧生成时间（毫秒）。|
|帧时间>100ms帧数（帧/小时、百分比）|帧/小时：平均每小时帧时间>100ms的次数；百分比：帧时间>100ms帧数/总帧数×100%。|
|PSS内存峰值(MB)|Android/HarmonyOS PSS内存每用户峰值的平均值。|
|对局耗电量（mAh）|每10分钟耗电量（mAh）=平均电流 *（600/3600）。|

### 基础信息

本次对局数据的基本信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/Fx6uMA0QSRyAnH-CveaPPA/zh-cn_image_0000002095771609.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=AB919F38C6AD0FFCD1E4B398B7EB11FB0A683CF27E88F06A9F495524E77DB98B)

### FPS数据

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3/v3/gyxCl1fZSH6jgpQrncua8Q/zh-cn_image_0000002515796239.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=A18A4B2217BFE4C06B5FFC1333425C736EF4EFB6E5111C5260693BE7402A6DA6)
> 说明
>
> * "屏幕展示状态"为"全屏无小窗无下拉框"时不展示阴影。
> * "通话状态"为"通话"时展示阴影。

|数据项|说明|
|:--------------------|:----------------------------------------------------------------------------------------------------|
|FPS峰值（帧/秒）|采集时间内帧数的峰值。|
|FPS均值（帧/秒）|总帧数除以总时间（秒）。每秒帧数FPS（frame per second）= 1000ms/帧生成时间（毫秒）。|
|FPS抖动（次/小时）|抖动次数总计×3600/总时间（秒）。默认当相邻两点的FPS差值大于等于8，记为一次抖动。|
|FPS卡顿（次/小时）|卡顿次数总计×3600/总时间（秒）。默认当相邻两帧之间的帧时间差大于100毫秒，记为一次卡顿。|
|FPS低帧（次/小时）|低帧数总计×3600/总时间（秒）。默认当FPS低于18帧时，判定为低帧。|
|最低帧率（帧/秒）|采集时间内帧数最低值。|
|Jank卡顿（次/10分钟）|平均每10分钟的Jank卡顿次数。同时满足以下两条件，则认为是一次Jank卡顿： * 帧时间>前三帧平均耗时2倍。 * 帧时间>两帧电影帧耗时 (1000ms/24*2≈83.33毫秒)。|
|BigJank卡顿（次/10分钟）|平均每10分钟的BigJank卡顿次数。同时满足以下两条件，则认为是一次严重卡顿BigJank： * 帧时间 >前三帧平均耗时2倍。 * 帧时间 >三帧电影帧耗时(1000ms/24*3=125毫秒)。|
|帧时间>100ms帧数（帧/小时、百分比）|帧/小时：平均每小时帧时间>100ms的次数；百分比：帧时间>100ms帧数/总帧数×100%。|
|Stutter卡顿率（%）|Jank卡顿时长/总时长。|

### CPU数据

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/YA9UBryMTSGZrOABOoPnFw/zh-cn_image_0000002037461141.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=73C7CE986D823789B4664677875B25A4AD9E291047DF8385D8BE4AAFD3CDF8AB)

### 内存数据

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/GAKN4AVvTyOXuhfMbFR_aw/zh-cn_image_0000002037461829.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=E49A5FAB8C8D1578208F932F61A03A9E963F8B9CC23A32371B2C357E6B229D6B)

|数据项|说明|
|:----------|:-------------------------------|
|PSS内存峰值（MB）|Android/HarmonyOS PSS内存占用数据的峰值。|
|PSS内存均值（MB）|Android/HarmonyOS PSS内存占用数据的平均值。|
|VSS内存峰值（MB）|Android/HarmonyOS VSS内存占用数据的峰值。|
|VSS内存均值（MB）|Android/HarmonyOS VSS内存占用数据的平均值。|
|整体内存峰值（MB）|整体内存占用峰值。|
|整体内存均值（MB）|整体内存占用平均值。|

### 功耗数据

包括功耗、电池状态和温度数据。
> 说明
>
> 充电时电流、功耗不会采集计算。

* 功耗 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/wp6IguzYS_OF52Xy-1fLQQ/zh-cn_image_0000002113955817.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=3051BF47E34B27A6559B7DBB4823F7428CE05CB3CEACD3DF9CB9CC449F95E004)

  |数据项|说明|
  |:---------|:------------------------------|
  |电流峰值（mA）|所有电流上报点的峰值。|
  |电流均值（mA）|所有电流上报点的算术平均值。|
  |功耗峰值（mW）|所有功耗上报点的峰值。|
  |功耗均值（mW）|所有功耗上报点的算术平均值。|
  |对局耗电量（mAh）|每10分钟耗电量（mAh）=平均电流 *（600/3600）。|


* 电池状态 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/6KtyaeURTCWJpwOsc8cxOQ/zh-cn_image_0000002113882097.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D9997FACEAF254C8C27002B455C23B93557EAD8CA77A20D99526034A787286E)

* 温度 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/pJyVoLgtRdefYX-fa7P7LA/zh-cn_image_0000002113957821.png?HW-CC-KV=V1&HW-CC-Date=20261112T012631Z&HW-CC-Expire=31536000000&HW-CC-Sign=B27027A10CD2A9338E08F93FE03EA011C1244F52B4E1FD0C2FA9368BD6D32B26)

  |数据项|说明|
  |:-----------------------------------------------------|:-----------------------------|
  |电池温度峰值（℃）|所有采样点电池温度的峰值。|
  |电池温度均值（℃）|所有采样点电池温度的平均值。|
  |温控 >= Level 4比例（%） > 说明 > 仅限HarmonyOS 5.0及以上平台采集该指标数据。|手机温控档位达到4档及以上的用户数/总的用户数 *100%。|


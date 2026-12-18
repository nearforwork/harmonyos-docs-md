# 设置游戏触控区域（C/C++）

从API版本26.0.1开始，游戏场景感知服务支持触控区域优化设置触控区域能力。通过传入游戏触控区域信息，优化游戏跟手性，提升游戏触控响应速度。

## 业务流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/D7owLBktTliBX9T10RLsFQ/zh-cn_image_0000002838524775.png?HW-CC-KV=V1&HW-CC-Date=20261217T121134Z&HW-CC-Expire=31536000000&HW-CC-Sign=174109FA510FBF15D2F65B7D391B8CB9054CD2F9CD65E439B88CF45D18FB94C0)

1. 游戏启动后调用[HMS_GamePerformance_Init()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/gameservice-game-performance#hms_gameperformance_init)接口对游戏场景感知进行初始化。

2. 初始化成功后，游戏调用[HMS_GamePerformance_UpdateTouchInfo()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/gameservice-game-performance#hms_gameperformance_updatetouchinfo)接口向游戏场景感知上报游戏触控信息。

3. 游戏场景感知服务根据接收到的游戏上报的触控信息设置触控区域。

## 接口说明

具体API说明详见[GamePerformance](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/gameservice-game-performance)。

|接口名|描述|
|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:---------------------|
|[HMS_GamePerformance_Init()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/gameservice-game-performance#hms_gameperformance_init)|游戏初始化接口，对游戏场景感知进行初始化。|
|[HMS_GamePerformance_UpdateTouchInfo()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/gameservice-game-performance#hms_gameperformance_updatetouchinfo)|更新游戏触控信息接口，用于上报游戏触控信息。|

## 接入步骤

### 在 CMake 脚本中链接动态库

```c
target_include_directories(entry PUBLIC ${HMOS_SDK_NATIVE}/sysroot/usr/include)
target_link_directories(entry PUBLIC ${HMOS_SDK_NATIVE}/sysroot/usr/lib/aarch64-linux-ohos)
target_link_libraries(entry PUBLIC libgame_performance.z.so)
```

### 导入模块

导入Game Service Kit。

```c
#include <GameServiceKit/game_performance.h>
#include <cstdlib>
```

### 初始化

导入相关模块后，需先调用[HMS_GamePerformance_Init()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/gameservice-game-performance#hms_gameperformance_init)接口对游戏场景感知进行初始化。
> 说明
>
> HMS_GamePerformance_Init接口是调用其他接口的前提，如果未初始化或初始化失败，将无法调用其他接口。

```C
// 创建初始化参数
GamePerformance_InitParameters *initParameters = NULL;
HMS_GamePerformance_CreateInitParameters(&initParameters);

// 设置参数，所有SetXXX接口的第二个参数均为示例，请替换成实际参数
GamePerformance_ErrorCode appVersionSetCode =
    HMS_GamePerformance_InitParameters_SetAppVersion(initParameters, "1.0");

// 所有SetXXX接口，如果参数设置错误，将会返回错误码401；为确保参数设置无误，建议接收返回值并判断错误码
if (appVersionSetCode != GAME_PERFORMANCE_SUCCESS) {
    // 异常处理
}
HMS_GamePerformance_InitParameters_SetBundleName(initParameters, "com.example.demo");

// 初始化
GamePerformance_ErrorCode ret = HMS_GamePerformance_Init(initParameters);
if (ret != GAME_PERFORMANCE_SUCCESS) {
    // 异常处理
}

// 使用完释放内存
HMS_GamePerformance_DestroyInitParameters(&initParameters);
```

### 上报游戏触控信息

从API版本26.0.1开始，游戏场景感知服务支持上报游戏触控信息。

初始化成功后，可以通过调用[HMS_GamePerformance_UpdateTouchInfo()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/gameservice-game-performance#hms_gameperformance_updatetouchinfo)接口上报游戏触控信息，提升游戏触控响应速度。

    // 创建触控信息
    GamePerformance_TouchInfo *touchInfo = NULL;
    HMS_GamePerformance_CreateTouchInfo(&touchInfo);

    // 创建触控区域1
    GamePerformance_TouchArea *area1 = NULL;
    HMS_GamePerformance_CreateTouchArea(&area1);

    // 设置触控区域1形状
    HMS_GamePerformance_TouchArea_SetAreaShape(area1, static_cast<GamePerformance_TouchAreaShape>(0));
    // 设置触控区域1坐标类型
    HMS_GamePerformance_TouchArea_SetCoordinateType(area1, static_cast<GamePerformance_TouchAreaCoordinateType>(0));
    // 设置触控区域1范围
    HMS_GamePerformance_TouchArea_SetBoundary(area1, 0.0, 1.0, 0.8, 1.0);

    // 把触控区域1添加到触控信息里
    HMS_GamePerformance_TouchInfo_AddTouchArea(touchInfo, area1);

    // 创建触控区域2
    GamePerformance_TouchArea *area2 = NULL;
    HMS_GamePerformance_CreateTouchArea(&area2);

    // 设置触控区域2形状
    HMS_GamePerformance_TouchArea_SetAreaShape(area2, static_cast<GamePerformance_TouchAreaShape>(0));
    // 设置触控区域2坐标类型
    HMS_GamePerformance_TouchArea_SetCoordinateType(area2, static_cast<GamePerformance_TouchAreaCoordinateType>(0));
    // 设置触控区域2范围
    HMS_GamePerformance_TouchArea_SetBoundary(area2, 0.8, 1.0, 0.0, 1.0);

    // 把触控区域2添加到触控信息里
    HMS_GamePerformance_TouchInfo_AddTouchArea(touchInfo, area2);

    // 更新触控区域
    GamePerformance_ErrorCode ret = HMS_GamePerformance_UpdateTouchInfo(touchInfo);
    if (ret != GAME_PERFORMANCE_SUCCESS) {
        // 异常处理
    }

    // 释放内存
    HMS_GamePerformance_DestroyTouchArea(&area1);
    HMS_GamePerformance_DestroyTouchArea(&area2);
    HMS_GamePerformance_DestroyTouchInfo(&touchInfo);

> 说明
>
> 如果发生折叠屏幕切换/屏幕旋转等事件，需要重新设置热区。

## 使用HiSmartPerf验证收益

您可以使用[HiSmartPerf](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-Guides/smartperf-tool-0000001873208929)工具查看游戏设置触控区域前后的性能变化，验证设置触控区域的收益。

1. 安装HiSmartPerf工具并完成准备工作，详情请参见[准备工作](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-Guides/smartperf-tool-preparation-0000001530990002)。

2. 点击"游戏性能分析 > CPU Trace"，进入CPU Trace页面设置trace采集配置。设置完成后点击"开始采集"，分别采集设置触控区域前后，在游戏内点击相同区域时的trace信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/TwPsTwdvQNKFLWP4ayimlA/zh-cn_image_0000002810524872.png?HW-CC-KV=V1&HW-CC-Date=20261217T121134Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF172E13BF4795D8302AF701B5EDC4C5E435E4747F0237E02AF08876D3A1CB09)
3. 采集结束后，点击"查看Trace"查看采集的trace文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/WFDSOZNHSduoXWjsTyZzzQ/zh-cn_image_0000002838484805.png?HW-CC-KV=V1&HW-CC-Date=20261217T121134Z&HW-CC-Expire=31536000000&HW-CC-Sign=F6F6D3639D2049993E39B69BB68DBA7C521B24AA1CB39E1A9F7E24DB63B127F4)
4. 在trace文件内搜索"thp"，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/T8ikvMgXRCKwy1WyYu98xw/zh-cn_image_0000002810364878.png?HW-CC-KV=V1&HW-CC-Date=20261217T121134Z&HW-CC-Expire=31536000000&HW-CC-Sign=19EAD4CE36A0328A27745D55FD13560A0CE11BACE5CF9E8A71E6E3A14E8771E8)打开对应的进程，并点击thp旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/33g7DB03TxOMAK35CEb1ZQ/zh-cn_image_0000002838524777.png?HW-CC-KV=V1&HW-CC-Date=20261217T121134Z&HW-CC-Expire=31536000000&HW-CC-Sign=5ED1D1E447E0EBC8DFF16D72C45450F2BEB30BFF05A6D7B835EDD17730973BC4)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/LmZWdFvLTMKBX_h6rATx8Q/zh-cn_image_0000002810524874.png?HW-CC-KV=V1&HW-CC-Date=20261217T121134Z&HW-CC-Expire=31536000000&HW-CC-Sign=D69C30565CFF6070854E47A43905DB0140D5147927A220D9AA0A8DEB69FBD9ED)
5. 在trace文件内搜索"aptouch_daemon"，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/HfBSS7K9QhK7TGtMmZwJCA/zh-cn_image_0000002810364878.png?HW-CC-KV=V1&HW-CC-Date=20261217T121134Z&HW-CC-Expire=31536000000&HW-CC-Sign=9C99E03F5FC6382602C6B4C5B98788AD36D6726D4C422DF1AF14EDC84066D78F)打开对应的进程，并点击aptouch_daemon旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5/v3/oTEbIhexTDmwkLNEn_Wxjw/zh-cn_image_0000002838524777.png?HW-CC-KV=V1&HW-CC-Date=20261217T121134Z&HW-CC-Expire=31536000000&HW-CC-Sign=587F580C4DAF0B6A56667DA294D63196B4FF29B62F126ABB3408A3843A1A047D)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/lFZbsZBsQxKjuN_kZa5rcg/zh-cn_image_0000002838484807.png?HW-CC-KV=V1&HW-CC-Date=20261217T121134Z&HW-CC-Expire=31536000000&HW-CC-Sign=45326A04E818EA715A46001115E247C07328FE8E9496930AEDDE23545C0E5C32)
6. 在trace文件内搜索"mmi_service"，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/etroFTueQt-hXd5nmWaR2Q/zh-cn_image_0000002810364878.png?HW-CC-KV=V1&HW-CC-Date=20261217T121134Z&HW-CC-Expire=31536000000&HW-CC-Sign=A58E258B4E1FE16915A20F32EF01427C01DB707332A2BC65514EE07622AD7CCE)打开对应的进程，并点击mmi_service旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/okT8okYDQMKOTLavsZhS2w/zh-cn_image_0000002838524777.png?HW-CC-KV=V1&HW-CC-Date=20261217T121134Z&HW-CC-Expire=31536000000&HW-CC-Sign=B4EC0D6E274945BDE7B78F9646329D755ABB854B233A0EAE6C085B5414667EB7)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/OOYMnuGSSqCBZU4BYKUi8A/zh-cn_image_0000002810364880.png?HW-CC-KV=V1&HW-CC-Date=20261217T121134Z&HW-CC-Expire=31536000000&HW-CC-Sign=79A7B7F559336CDB6B9A71FCF9B8C76F63876C4C5801B2204C3ADB38208BD90A)
7. 展开测试游戏的包名，并点击游戏包名和touchEventDispatch旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/27OQ_OioQaKNAQcNX-9kNg/zh-cn_image_0000002838524777.png?HW-CC-KV=V1&HW-CC-Date=20261217T121134Z&HW-CC-Expire=31536000000&HW-CC-Sign=3A3F4128EE04F7D153A19A0420D6CED4EE88ED4BE8A3E36B5B4B6BB6C7A957D8)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/J_NsQCGSS_-2l4eWEtkaPQ/zh-cn_image_0000002838524779.png?HW-CC-KV=V1&HW-CC-Date=20261217T121134Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB2290D7E6279757618FBD18728EF596F8723658ACAACF98EE8E6CE19E151592)
8. 通过对比设置触控区域前后从出现thp信号到mmi响应的时间，即可验证设置触控区域的效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/rScF1o6ESSWnfY_BQizq7w/zh-cn_image_0000002810524876.png?HW-CC-KV=V1&HW-CC-Date=20261217T121134Z&HW-CC-Expire=31536000000&HW-CC-Sign=B329B38929D88EB38C588B8F5CE74A3AF2A4397CB37D7522B64B5EFFB5368F83)


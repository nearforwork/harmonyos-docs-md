# 设置游戏触控区域（C/C++）

从API版本26.0.1开始，游戏场景感知服务支持触控区域优化设置触控区域能力。通过传入游戏触控区域信息，优化游戏跟手性，提升游戏触控响应速度。

## 业务流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/e7vQpTCuQsOcnl3mmFQe1g/zh-cn_image_0000002812586022.png?HW-CC-KV=V1&HW-CC-Date=20261221T083058Z&HW-CC-Expire=31536000000&HW-CC-Sign=96632E4269E8CEE49520F5D8621DFB2417FDEB00B86561FF8F47BD73A9770B3A)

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/JZILP3r4T-OdM-_ny5OMYA/zh-cn_image_0000002812746026.png?HW-CC-KV=V1&HW-CC-Date=20261221T083058Z&HW-CC-Expire=31536000000&HW-CC-Sign=6835D26857964EB58D54D0DB33FB429351D7A5C865D20F70598324C32FCD4668)
3. 采集结束后，点击"查看Trace"查看采集的trace文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/HelttQMNTRCXazQ_Z9D60g/zh-cn_image_0000002840745869.png?HW-CC-KV=V1&HW-CC-Date=20261221T083058Z&HW-CC-Expire=31536000000&HW-CC-Sign=7101DF712F798B431F05717500CA2EDCFF4518D5038DE653D1523AC287FB1314)
4. 在trace文件内搜索"thp"，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/kvN7csg0Ru-aCrkKgNLBkw/zh-cn_image_0000002840625879.png?HW-CC-KV=V1&HW-CC-Date=20261221T083058Z&HW-CC-Expire=31536000000&HW-CC-Sign=03A605145ED2502B4C16D78C90436743FFEFC37AE3FBF14666C0986098053670)打开对应的进程，并点击thp旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/-7f8QTqqQW6MOYs-Khuvlw/zh-cn_image_0000002812586024.png?HW-CC-KV=V1&HW-CC-Date=20261221T083058Z&HW-CC-Expire=31536000000&HW-CC-Sign=13C82C9A6F57B6101B14AD0C14B79A881D2B4645C9CB91E10E9D14AA922316A1)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/s2J8n-BiS1CHWVSbHF-r3A/zh-cn_image_0000002812746028.png?HW-CC-KV=V1&HW-CC-Date=20261221T083058Z&HW-CC-Expire=31536000000&HW-CC-Sign=55D63E39AD37CC9B65C44C129D80E1840BA73A3773005227E56F14163966BE1E)
5. 在trace文件内搜索"aptouch_daemon"，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/mSLmg3MqR-a6H9Dskioz_A/zh-cn_image_0000002840625879.png?HW-CC-KV=V1&HW-CC-Date=20261221T083058Z&HW-CC-Expire=31536000000&HW-CC-Sign=39EC5BD04F1DAC3639711C3926E31826DE8535208C254174D0B0F8621F48BE30)打开对应的进程，并点击aptouch_daemon旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/dl6E5lp8Q4arTFy8asxDYA/zh-cn_image_0000002812586024.png?HW-CC-KV=V1&HW-CC-Date=20261221T083058Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A6655E7DA7FA613F21BED10DC97C120D8B735BE90DF7B61364067D766DAE8A8)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1/v3/1lvfiARtR_eEaHzsk6L3TQ/zh-cn_image_0000002840745871.png?HW-CC-KV=V1&HW-CC-Date=20261221T083058Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED5774BA7B2894D2212AE1A894AA2E6431434685459FCF244708359B11C23A8D)
6. 在trace文件内搜索"mmi_service"，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/LpZqXAjHSaOXgQHZD_kBfQ/zh-cn_image_0000002840625879.png?HW-CC-KV=V1&HW-CC-Date=20261221T083058Z&HW-CC-Expire=31536000000&HW-CC-Sign=6D15ACA48B31332E67303FB06B32C824D12AA75F480A729E09A76988871CF14D)打开对应的进程，并点击mmi_service旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2/v3/IkxgdL-yRTa2jYZ4e3y50g/zh-cn_image_0000002812586024.png?HW-CC-KV=V1&HW-CC-Date=20261221T083058Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E86ABD7AC99115756E14D5044CAEA41FAE645951AB69617EFB199265A66FAC8)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/QzLk2-tjR6WHIJDqsfPC-Q/zh-cn_image_0000002840625881.png?HW-CC-KV=V1&HW-CC-Date=20261221T083058Z&HW-CC-Expire=31536000000&HW-CC-Sign=43E732A90D88DA69B0E47C6473E5B64881FAFD3B35D253BC3084EF0D97EB9026)
7. 展开测试游戏的包名，并点击游戏包名和touchEventDispatch旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/bREoMj-ARYe8v5rk6t9Fdw/zh-cn_image_0000002812586024.png?HW-CC-KV=V1&HW-CC-Date=20261221T083058Z&HW-CC-Expire=31536000000&HW-CC-Sign=14E27CB1413E16AC0AFFDAA98AD4F28DC3DA261F504275DE4B4E5CEF30B51439)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/TwfynHiwS0yPsEOv-V_X-Q/zh-cn_image_0000002812586026.png?HW-CC-KV=V1&HW-CC-Date=20261221T083058Z&HW-CC-Expire=31536000000&HW-CC-Sign=17BA24C71D7C16D86B2E1191541EAA99CC912202CAE9BDE9FCB854AEB38B05B2)
8. 通过对比设置触控区域前后从出现thp信号到mmi响应的时间，即可验证设置触控区域的效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/IUxln8lRR9KxQr1R8lDxYg/zh-cn_image_0000002812746030.png?HW-CC-KV=V1&HW-CC-Date=20261221T083058Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED5CB490C1053411E6F06AB9C50F580D1082763C7B2A22D26E18E2E71033E1AF)


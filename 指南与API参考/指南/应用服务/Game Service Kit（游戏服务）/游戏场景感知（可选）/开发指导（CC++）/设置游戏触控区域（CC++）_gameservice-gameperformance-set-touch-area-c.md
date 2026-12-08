# 设置游戏触控区域（C/C++）

从API版本26.0.1开始，游戏场景感知服务支持触控区域优化设置触控区域能力。通过传入游戏触控区域信息，优化游戏跟手性，提升游戏触控响应速度。

## 业务流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2/v3/5ld-beddQsi-Jy9QDDWgeg/zh-cn_image_0000002829747931.png?HW-CC-KV=V1&HW-CC-Date=20261208T060756Z&HW-CC-Expire=31536000000&HW-CC-Sign=A0B0A7558C48802A8396A4402C83B74AAD4CC52E04F17F08F0DECCADD1E8E063)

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/jojDWiScQ5uOd6HohDgktg/zh-cn_image_0000002801308078.png?HW-CC-KV=V1&HW-CC-Date=20261208T060756Z&HW-CC-Expire=31536000000&HW-CC-Sign=4ACF4B2413A341BB74FF28057C66191B5B06FCA4512DE13342F0905E07F6143C)
3. 采集结束后，点击"查看Trace"查看采集的trace文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/Qz18Uot8SRyax7DczIep7g/zh-cn_image_0000002801148136.png?HW-CC-KV=V1&HW-CC-Date=20261208T060756Z&HW-CC-Expire=31536000000&HW-CC-Sign=0DDB77C4C2B58258BBFF6F07AB67F9C05FBB9116B346229E80FFCBDF6C992EDA)
4. 在trace文件内搜索"thp"，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/9-Jgo8QwQhq5_5i4uAT4nA/zh-cn_image_0000002829707991.png?HW-CC-KV=V1&HW-CC-Date=20261208T060756Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F24D6985A4245C53124DB8F5ABCA942BB4AE1F1FE8E9F52565ACD66271FA2E4)打开对应的进程，并点击thp旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/5_WNOWMPR9GiunfGb6ZgwA/zh-cn_image_0000002829747933.png?HW-CC-KV=V1&HW-CC-Date=20261208T060756Z&HW-CC-Expire=31536000000&HW-CC-Sign=793ED69AAF287982BE11135034D52D6D0143A0A2AD044C97B8E590FFFB912759)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/45PbdCrhRr6rVN_1y9vjcQ/zh-cn_image_0000002801308080.png?HW-CC-KV=V1&HW-CC-Date=20261208T060756Z&HW-CC-Expire=31536000000&HW-CC-Sign=3CEFE69180E829E090E1F80066BCFD7CA53A1CD0ACCBB0B7E43534F298F74154)
5. 在trace文件内搜索"aptouch_daemon"，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/qPJt_SHMSH64waBx451r8A/zh-cn_image_0000002829707991.png?HW-CC-KV=V1&HW-CC-Date=20261208T060756Z&HW-CC-Expire=31536000000&HW-CC-Sign=A72A79DC69F408907755C89958FE165BD59D4B4DE6AA380166CD7D3ABBC4D990)打开对应的进程，并点击aptouch_daemon旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/UBZ8eygVQu2UIEewUxcs_A/zh-cn_image_0000002829747933.png?HW-CC-KV=V1&HW-CC-Date=20261208T060756Z&HW-CC-Expire=31536000000&HW-CC-Sign=5606C55B6DEB483A41BEBFA2D0B4CDA6CECF081151E73B48FFB437E875BD445B)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/ybAI2CVvRE6HDTsT6q7Vtw/zh-cn_image_0000002801148138.png?HW-CC-KV=V1&HW-CC-Date=20261208T060756Z&HW-CC-Expire=31536000000&HW-CC-Sign=770CB8C7459AC933000A03B411DEE9357172A8CC30083311C314A486069E440E)
6. 在trace文件内搜索"mmi_service"，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/1UeE-_3URxyn0-vxhQZOLQ/zh-cn_image_0000002829707991.png?HW-CC-KV=V1&HW-CC-Date=20261208T060756Z&HW-CC-Expire=31536000000&HW-CC-Sign=13BF1A344DAF1A6BE2440DCB852BE75A32B424A475229463105DBB24301E7307)打开对应的进程，并点击mmi_service旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/UCDkK7AfRWqiQfF9kDiYEQ/zh-cn_image_0000002829747933.png?HW-CC-KV=V1&HW-CC-Date=20261208T060756Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD53B77C359561C08F87CD322C06C70FE5C04EE118F7BDA9DB83FE62F504E4D0)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/f84sgsTDS_aPDcn6tsHWKg/zh-cn_image_0000002829707993.png?HW-CC-KV=V1&HW-CC-Date=20261208T060756Z&HW-CC-Expire=31536000000&HW-CC-Sign=74644011FCB964255ADDF0BAD0C5B21B3059AA9308647F6C2A1FD4124327EB07)
7. 展开测试游戏的包名，并点击游戏包名和touchEventDispatch旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/H6Z8TgjDSliaQiml3AhkcA/zh-cn_image_0000002829747933.png?HW-CC-KV=V1&HW-CC-Date=20261208T060756Z&HW-CC-Expire=31536000000&HW-CC-Sign=01CF7793AC3222305121B423E61E3922ADCEAFFC1D7064B1844402135409363B)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/IvAqpj7wRUuFZJu8Tz5Cuw/zh-cn_image_0000002829747935.png?HW-CC-KV=V1&HW-CC-Date=20261208T060756Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA8F42F960C838C12BA73F3E84B706EFCBC2A74891167A6ACF5E9571004F313A)
8. 通过对比设置触控区域前后从出现thp信号到mmi响应的时间，即可验证设置触控区域的效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/NMhqpJ2LRMO7oQPXEbuy9w/zh-cn_image_0000002801308082.png?HW-CC-KV=V1&HW-CC-Date=20261208T060756Z&HW-CC-Expire=31536000000&HW-CC-Sign=CE9EF711AF12A22246991FDA41B42375AE1821E83B3E81C50260E0F413D87640)


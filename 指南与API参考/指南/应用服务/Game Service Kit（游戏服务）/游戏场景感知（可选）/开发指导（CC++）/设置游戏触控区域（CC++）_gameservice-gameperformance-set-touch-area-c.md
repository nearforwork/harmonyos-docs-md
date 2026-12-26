# 设置游戏触控区域（C/C++）

从API版本26.0.1开始，游戏场景感知服务支持触控区域优化设置触控区域能力。通过传入游戏触控区域信息，优化游戏跟手性，提升游戏触控响应速度。

## 业务流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/_UaIbqN3RDi-wDGsnUqUBA/zh-cn_image_0000002843778765.png?HW-CC-KV=V1&HW-CC-Date=20261225T101708Z&HW-CC-Expire=31536000000&HW-CC-Sign=96A4EC69718433BD557EF0D278B48B64A1BF5FFB0FA9870C44A1C36FDFD5B039)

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/lZoXLo3PRGKVI7eGy_NcvA/zh-cn_image_0000002815738974.png?HW-CC-KV=V1&HW-CC-Date=20261225T101708Z&HW-CC-Expire=31536000000&HW-CC-Sign=CFAD09420B89F02D9BDF02D1F2A06E890766579B244E665563129547971FA2A3)
3. 采集结束后，点击"查看Trace"查看采集的trace文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/9O1LuWmbQDGvcvTUrioFJw/zh-cn_image_0000002815579004.png?HW-CC-KV=V1&HW-CC-Date=20261225T101708Z&HW-CC-Expire=31536000000&HW-CC-Sign=506693AF4388DE9F9C01BF622BA8C6279416C1592635054036F3163C179E21B8)
4. 在trace文件内搜索"thp"，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/Zb4vxVZRQbmnQTsf4Q1LcA/zh-cn_image_0000002843858747.png?HW-CC-KV=V1&HW-CC-Date=20261225T101708Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E7946F73F9E7CAEE48B1B2D8618FE306EB25FA3A74635BF9F9DCABD4F63831C)打开对应的进程，并点击thp旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/dgv-2vCOSvC6v_DPoYb66Q/zh-cn_image_0000002843778767.png?HW-CC-KV=V1&HW-CC-Date=20261225T101708Z&HW-CC-Expire=31536000000&HW-CC-Sign=A53CB9F38F71B53C728F858ABA082ABC80B6BBB2BDFCBEEE8029CA97829166D7)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/K-3SWzPcTmSU3VnEFU86gw/zh-cn_image_0000002815738976.png?HW-CC-KV=V1&HW-CC-Date=20261225T101708Z&HW-CC-Expire=31536000000&HW-CC-Sign=661578EAB21CE11B8E5CA117BD23B90248332C5B4386F134264441B3E2E8D5DB)
5. 在trace文件内搜索"aptouch_daemon"，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/dx_QhZg1Swuoen-zwXvx-Q/zh-cn_image_0000002843858747.png?HW-CC-KV=V1&HW-CC-Date=20261225T101708Z&HW-CC-Expire=31536000000&HW-CC-Sign=00B455673B5752831E4659C53F67ED9FF9BB0D2FE16BC98224EC7FF7A32FE120)打开对应的进程，并点击aptouch_daemon旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/NPmw3HkYQdyriWA30ObUSQ/zh-cn_image_0000002843778767.png?HW-CC-KV=V1&HW-CC-Date=20261225T101708Z&HW-CC-Expire=31536000000&HW-CC-Sign=E5AAD1A7E29845355688E487A216B044732E6875FBB3B829BDDDD47009F24E4E)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/st6JqDT-Sj-DGJrF868QTA/zh-cn_image_0000002815579006.png?HW-CC-KV=V1&HW-CC-Date=20261225T101708Z&HW-CC-Expire=31536000000&HW-CC-Sign=D0FCC2C4237C73FD83712D1AC8DC366388870925F125CF23A03C2A33C67E125E)
6. 在trace文件内搜索"mmi_service"，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/5-t-9kvuSOetDfOQ9iLziw/zh-cn_image_0000002843858747.png?HW-CC-KV=V1&HW-CC-Date=20261225T101708Z&HW-CC-Expire=31536000000&HW-CC-Sign=C42D4D64F5BDC5EE7A678E3E15A21832DA8420B2E04587AF0A0586406ADB6920)打开对应的进程，并点击mmi_service旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/tx_oarByR9uw0SA-WrDUGA/zh-cn_image_0000002843778767.png?HW-CC-KV=V1&HW-CC-Date=20261225T101708Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E3D912B065D832011848881949C3DEBF9A349B7A653DB17CF80CC947F4D3F47)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/nmgH_CPLT52dQIRzzY2a3w/zh-cn_image_0000002843858749.png?HW-CC-KV=V1&HW-CC-Date=20261225T101708Z&HW-CC-Expire=31536000000&HW-CC-Sign=CBE2E3E4685FAE89C10B10CAB11D124355CA07B17414B5647686893A8939E388)
7. 展开测试游戏的包名，并点击游戏包名和touchEventDispatch旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/sgP6rHUbQTONikYzrdj5tg/zh-cn_image_0000002843778767.png?HW-CC-KV=V1&HW-CC-Date=20261225T101708Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF4FA87B7F0F469EF2C155820521F42554E6C38736C2D8FEC2B6E95D6F8C0478)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/4b5H2tbmSz-4g7gBmNTW-g/zh-cn_image_0000002843778769.png?HW-CC-KV=V1&HW-CC-Date=20261225T101708Z&HW-CC-Expire=31536000000&HW-CC-Sign=64FDECD4A5B30DECD031ED158417DB1080B6101955BBC5FD5D1338BFCF756101)
8. 通过对比设置触控区域前后从出现thp信号到mmi响应的时间，即可验证设置触控区域的效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/_ddkXlP3QYmwSzLuvQKy0w/zh-cn_image_0000002815738978.png?HW-CC-KV=V1&HW-CC-Date=20261225T101708Z&HW-CC-Expire=31536000000&HW-CC-Sign=881C6D2A6D76CC0AE9EC751E35A0F383A637E489FA2027F7235A3A1C3739DDB7)


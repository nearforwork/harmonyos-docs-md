# 设置游戏触控区域（ArkTS）

从API版本26.0.1开始，游戏场景感知服务支持触控区域优化设置触控区域能力。通过传入游戏触控区域信息，优化游戏跟手性，提升游戏触控响应速度。

## 业务流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/x7ijebo-RoiIYdN_JZGORQ/zh-cn_image_0000002812586022.png?HW-CC-KV=V1&HW-CC-Date=20261221T083058Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE64453A1E818FE20DB9608A601568D1203B051F5DB7FEA4B308DEAFD00CBA4D)

1. 游戏启动后调用[gamePerformance.init()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/gameservice-gameperformance#gameperformanceinit)接口对游戏场景感知进行初始化。

2. 初始化成功后，游戏调用[gamePerformance.updateGameInfo()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/gameservice-gameperformance#gameperformanceupdategameinfo)接口向游戏场景感知上报游戏触控信息。

3. 游戏场景感知服务根据接收到的游戏上报的触控信息设置触控区域。

## 接口说明

具体API说明详见[接口文档](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/gameservice-gameperformance)。

|接口名|描述|
|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------|
|[init](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/gameservice-gameperformance#gameperformanceinit)(gamePackageInfo: GamePackageInfo): Promise<void>|游戏初始化接口，对游戏场景感知进行初始化，通过Promise对象获取返回值。|
|[updateGameInfo](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/gameservice-gameperformance#gameperformanceupdategameinfo)<T extends BaseGameInfo>(gameInfo: T): Promise<void>|更新游戏信息接口，主要用于上报游戏信息（包信息、配置信息、场景信息、网络信息和游戏触控信息等），通过Promise对象获取返回值。|

## 接入步骤

### 导入模块

导入Game Service Kit及公共模块。

```typescript
import { gamePerformance } from '@kit.GameServiceKit';
import { hilog } from '@kit.PerformanceAnalysisKit';
import { BusinessError } from '@kit.BasicServicesKit';
```

### 初始化

导入相关模块后，需先调用[init()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/gameservice-gameperformance#gameperformanceinit)接口对游戏场景感知进行初始化。
> 说明
>
> init接口是调用其他接口的前提，如果未初始化或初始化失败，将无法调用其他接口。

```TypeScript
let gamePackageInfo: gamePerformance.GamePackageInfo = {
  messageType: 0,
  bundleName: 'com.example.demo', // 仅示例，请替换为实际的游戏包名
  appVersion: '1.0'
};
try {
  gamePerformance.init(gamePackageInfo).then(() => {
    // 初始化成功
    hilog.info(0x0001, 'demo', `Succeeded in initializing.`);
  });
} catch (error) {
  // 初始化失败
  let err = error as BusinessError;
  hilog.error(0x0001, 'demo', `Failed to initialize. Code: ${err.code}, message: ${err.message}`);
}
```

### 上报游戏触控信息

初始化成功后，可以通过调用[updateGameInfo()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/gameservice-gameperformance#gameperformanceupdategameinfo)接口上报游戏触控信息，提升游戏触控响应速度。

```TypeScript
let gameTouchArea: gamePerformance.GameTouchArea = {
  areaShape: gamePerformance.GameTouchAreaShape.RECTANGLE,
  coordinateType: gamePerformance.GameTouchAreaCoordinateType.NORMALIZED,
  xMin: 0.0,
  xMax: 1.0,
  yMin: 0.8,
  yMax: 1
};
let gameTouchInfo: gamePerformance.GameTouchInfo = {
  touchAreas: [gameTouchArea],
  messageType: 5
};
try {
  gamePerformance.updateGameInfo(gameTouchInfo).then(() => {
    // 更新游戏触控信息成功
    hilog.info(0x0001, 'demo', `Update game touch info succeeded.`);
  });
} catch (error) {
  // 更新游戏触控信息失败
  let err = error as BusinessError;
  hilog.error(0x0001, 'demo', `Update game touch info failed. errCode is ${err.code}, errMessage is ${err.message}`);
}
```

> 说明
>
> 如果发生折叠屏幕切换/屏幕旋转等事件，需要重新设置热区。

## 使用HiSmartPerf验证收益

您可以使用[HiSmartPerf](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-Guides/smartperf-tool-0000001873208929)工具查看游戏设置触控区域前后的性能变化，验证设置触控区域的收益。

1. 安装HiSmartPerf工具并完成准备工作，详情请参见[准备工作](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-Guides/smartperf-tool-preparation-0000001530990002)。

2. 点击"游戏性能分析 > CPU Trace"，进入CPU Trace页面设置trace采集配置。设置完成后点击"开始采集"，分别采集设置触控区域前后，在游戏内点击相同区域时的trace信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/ohvlwW11QMeYhj3eU6hFtg/zh-cn_image_0000002812746026.png?HW-CC-KV=V1&HW-CC-Date=20261221T083058Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E23ED17DFF230D024354E8CA966C8593B1C8C224519A4C7E2F898AD617CE5AD)
3. 采集结束后，点击"查看Trace"查看采集的trace文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/UsfwX07gTAuC5DTcwfOdhA/zh-cn_image_0000002840745869.png?HW-CC-KV=V1&HW-CC-Date=20261221T083058Z&HW-CC-Expire=31536000000&HW-CC-Sign=A0B6554AF005EA90CDC8501D01F3EE283E5603EB7B79F5B0A9E826D5B41C0FB4)
4. 在trace文件内搜索"thp"，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/ko1EoSg0S_WZkLYwTT8pWw/zh-cn_image_0000002840625879.png?HW-CC-KV=V1&HW-CC-Date=20261221T083058Z&HW-CC-Expire=31536000000&HW-CC-Sign=FE03BC44EA5640DAB3DB09266133F9D5F83EABA7E7F57EF504ECF75746A6423F)打开对应的进程，并点击thp旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/lfVU5MOIT9mFnbTmK5D4Uw/zh-cn_image_0000002812586024.png?HW-CC-KV=V1&HW-CC-Date=20261221T083058Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B1AE74FCE7E67B08F16A86E3333AAF7A5BE93E121CA3538AED592E4960633CF)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/DkOJXS8PRFWDntJrf752RA/zh-cn_image_0000002812746028.png?HW-CC-KV=V1&HW-CC-Date=20261221T083058Z&HW-CC-Expire=31536000000&HW-CC-Sign=951C8E8DBAE889B1F853052D00148D5D07C22020640443D7DF260C248BBCC97E)
5. 在trace文件内搜索"aptouch_daemon"，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/rXT3IWQJQs-8QElgNJubvQ/zh-cn_image_0000002840625879.png?HW-CC-KV=V1&HW-CC-Date=20261221T083058Z&HW-CC-Expire=31536000000&HW-CC-Sign=903A0AF2547EBE06A8BE2851CC4B4AC5B3D2C0C8F733CECB88AB462EA09414D7)打开对应的进程，并点击aptouch_daemon旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/h-rkYJ9yQlmAIPq0bk7qng/zh-cn_image_0000002812586024.png?HW-CC-KV=V1&HW-CC-Date=20261221T083058Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9BFC6486E5CA97F6CBFF774E1AF11EE0D213A8AEE1E808D7ACDD4AC665DFF63)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/kGhzWd4YRlyIMP8_eYT37Q/zh-cn_image_0000002840745871.png?HW-CC-KV=V1&HW-CC-Date=20261221T083058Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C8978A36FC43FC6A07EB0833FB7353E10E2513820E2B7659969F77009D91BEC)
6. 在trace文件内搜索"mmi_service"，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/8uWh8MNAQ3a0PEq7Jgc6sg/zh-cn_image_0000002840625879.png?HW-CC-KV=V1&HW-CC-Date=20261221T083058Z&HW-CC-Expire=31536000000&HW-CC-Sign=111A48F8F464FC65987E09E04E4373CB26F48EC7E593F55BC4A5EC132078250C)打开对应的进程，并点击mmi_service旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/5CO4-DgvST-tELCKcOA27w/zh-cn_image_0000002812586024.png?HW-CC-KV=V1&HW-CC-Date=20261221T083058Z&HW-CC-Expire=31536000000&HW-CC-Sign=03F2E492D89235DAE8C9C65E9BCE46E3A3CEC719FC8FA3A2639F33B53FC11777)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/21qgODc4ShOPmAGUTV-g9Q/zh-cn_image_0000002840625881.png?HW-CC-KV=V1&HW-CC-Date=20261221T083058Z&HW-CC-Expire=31536000000&HW-CC-Sign=8783EE44076C816DC6AF780163FE5C907F504CC61DF5D5093FB3899F745DF96F)
7. 展开测试游戏的包名，并点击游戏包名和touchEventDispatch旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/VeI0zDVKT7Sp-MGQvIbPwA/zh-cn_image_0000002812586024.png?HW-CC-KV=V1&HW-CC-Date=20261221T083058Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B4749B93791E8FC88070DC68136DF0D03B281320DC97D6EDE3BD0D68CD4896E)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/MvcCEEM7QYW52PVeVGZnxA/zh-cn_image_0000002812586026.png?HW-CC-KV=V1&HW-CC-Date=20261221T083058Z&HW-CC-Expire=31536000000&HW-CC-Sign=75C81AEBFB5B696ABCCA95EE4968EC7675C741005315464ECAB2ABDAC0232AF7)
8. 通过对比设置触控区域前后从出现thp信号到mmi响应的时间，即可验证设置触控区域的效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/hbYC0IIiTz-CG_wSSUDfvA/zh-cn_image_0000002812746030.png?HW-CC-KV=V1&HW-CC-Date=20261221T083058Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE4B4CCE760DBD71609B16EE5250206050B3605EEE72426D7802D3EEB639D629)


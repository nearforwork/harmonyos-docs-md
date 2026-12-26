# 设置游戏触控区域（ArkTS）

从API版本26.0.1开始，游戏场景感知服务支持触控区域优化设置触控区域能力。通过传入游戏触控区域信息，优化游戏跟手性，提升游戏触控响应速度。

## 业务流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/gnokSJcUQqy3x9nVkFLe9w/zh-cn_image_0000002843778765.png?HW-CC-KV=V1&HW-CC-Date=20261225T101708Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE0583322FBFD19B0375AB96DF23245BA5C9D4F23DDE9C4D30A9DE443230DD02)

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/vDwBWPvrQjC9wp-W7EA5uA/zh-cn_image_0000002815738974.png?HW-CC-KV=V1&HW-CC-Date=20261225T101708Z&HW-CC-Expire=31536000000&HW-CC-Sign=864186DD510A63386DA9E6BF0B0264BE286FA8887C8102C5D76669EE3D916859)
3. 采集结束后，点击"查看Trace"查看采集的trace文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/DG6ZTTDoRni7zEVpYZmvnA/zh-cn_image_0000002815579004.png?HW-CC-KV=V1&HW-CC-Date=20261225T101708Z&HW-CC-Expire=31536000000&HW-CC-Sign=A7D5751546DE6FBF0F34A01A7960B512E6B68870A1B1E211D6932BB8851654AE)
4. 在trace文件内搜索"thp"，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/8lnN7c6zTgeJC1veoPyzwA/zh-cn_image_0000002843858747.png?HW-CC-KV=V1&HW-CC-Date=20261225T101708Z&HW-CC-Expire=31536000000&HW-CC-Sign=B9D83340472756191D06E8F438629A0EE4262B1D2EB0897B38E4DD3B099D3D9D)打开对应的进程，并点击thp旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/L6aru8_pSIulKLoKPVMZXQ/zh-cn_image_0000002843778767.png?HW-CC-KV=V1&HW-CC-Date=20261225T101708Z&HW-CC-Expire=31536000000&HW-CC-Sign=5E369B802AC2A133B54FAF55202E7A1EAAAE1A1B154EF8665925C52FF2FB5945)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/MPH9RCdXR3-aRGdJi0Ofcw/zh-cn_image_0000002815738976.png?HW-CC-KV=V1&HW-CC-Date=20261225T101708Z&HW-CC-Expire=31536000000&HW-CC-Sign=E5A439925763195E654F02B80642DD673AB5E60DCFFAE6668AD087D1BB093088)
5. 在trace文件内搜索"aptouch_daemon"，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/V4Ixy8FURGCTzqJyvvQ3PA/zh-cn_image_0000002843858747.png?HW-CC-KV=V1&HW-CC-Date=20261225T101708Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B6FB1AE6B7938C67A941DA1FFC84A01CAD5AEC8FB1DBBDE81CF4CE6B18C7B3E)打开对应的进程，并点击aptouch_daemon旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/mXnwQzYOTbKNqRNAbTUoCw/zh-cn_image_0000002843778767.png?HW-CC-KV=V1&HW-CC-Date=20261225T101708Z&HW-CC-Expire=31536000000&HW-CC-Sign=43455866F13329203879582F3794FD38570162355A24F601B084D31EE52E47F9)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/uamy2u0MTIWWA9q6tpazfQ/zh-cn_image_0000002815579006.png?HW-CC-KV=V1&HW-CC-Date=20261225T101708Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B308D877B6999E6D58FEEEBA7A67082DB270F3C0873836392D49ED5461FBFB3)
6. 在trace文件内搜索"mmi_service"，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/WEkcqGhEQRiMbYuobhiMbg/zh-cn_image_0000002843858747.png?HW-CC-KV=V1&HW-CC-Date=20261225T101708Z&HW-CC-Expire=31536000000&HW-CC-Sign=6DCFAF3546979011D7AEE94436AC6E6A798F20C96971C7AA4E694DD7659A46DF)打开对应的进程，并点击mmi_service旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/rWey2L_ARyS2J1ZdSM850Q/zh-cn_image_0000002843778767.png?HW-CC-KV=V1&HW-CC-Date=20261225T101708Z&HW-CC-Expire=31536000000&HW-CC-Sign=AA422316C7FA731AA6C89C80E67500D44D5DA9724D4FBC02A33C00DA9A20F2F9)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/Fh_7VAWoTbOEJtCRMm1h-Q/zh-cn_image_0000002843858749.png?HW-CC-KV=V1&HW-CC-Date=20261225T101708Z&HW-CC-Expire=31536000000&HW-CC-Sign=59DA0267B2DA5CE926766CF300B264DEDBC39E7481A5EED0DB2BA13963560E51)
7. 展开测试游戏的包名，并点击游戏包名和touchEventDispatch旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/HYb8mcbcT_W63YCrifSs1g/zh-cn_image_0000002843778767.png?HW-CC-KV=V1&HW-CC-Date=20261225T101708Z&HW-CC-Expire=31536000000&HW-CC-Sign=042E8CE9AAF622AFCD6709AA05B447CE63441CC751951771FA24241BA51BB2A3)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/sBn2_u8iQW6AcglRzFNbgQ/zh-cn_image_0000002843778769.png?HW-CC-KV=V1&HW-CC-Date=20261225T101708Z&HW-CC-Expire=31536000000&HW-CC-Sign=1E3D033B190C28655B54AE6CC08B486964F54599DED9AFC1AD57FAC8D87030DA)
8. 通过对比设置触控区域前后从出现thp信号到mmi响应的时间，即可验证设置触控区域的效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/JSoI1aBaSV-bRGUzl1RTDg/zh-cn_image_0000002815738978.png?HW-CC-KV=V1&HW-CC-Date=20261225T101708Z&HW-CC-Expire=31536000000&HW-CC-Sign=F62D37655CC21A01CB1006D060B06CBB9BEBA20766CCD14DA626596A0C24C438)


# 设置游戏触控区域（ArkTS）

从API版本26.0.1开始，游戏场景感知服务支持触控区域优化设置触控区域能力。通过传入游戏触控区域信息，优化游戏跟手性，提升游戏触控响应速度。

## 业务流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/rtEpSbY7T9i5ck7EchoeSA/zh-cn_image_0000002826512643.png?HW-CC-KV=V1&HW-CC-Date=20261130T072733Z&HW-CC-Expire=31536000000&HW-CC-Sign=19E4AD78660A7818255FB62153E2450A9C07C6FD3D0447741246C30310417642)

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

```typescript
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
    console.info(`Update game touch info succeeded.`);
    this.logText = 'Update game touch info succeeded.'
  });
} catch (err) {
  let error = err as BusinessError;
  console.error(`Update game touch info failed. errCode is ${error.code}, errMessage is ${error.message}`);
  this.logText = `Update game touch info failed. errCode is ${error.code}, errMessage is ${error.message}`;
}
```

> 说明
>
> 如果发生折叠屏幕切换/屏幕旋转等事件，需要重新设置热区。

## 使用HiSmartPerf验证收益

您可以使用[HiSmartPerf](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-Guides/smartperf-tool-0000001873208929)工具查看游戏设置触控区域前后的性能变化，验证设置触控区域的收益。

1. 安装HiSmartPerf工具并完成准备工作，详情请参见[准备工作](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-Guides/smartperf-tool-preparation-0000001530990002)。

2. 点击"游戏性能分析 > CPU Trace"，进入CPU Trace页面设置trace采集配置。设置完成后点击"开始采集"，分别采集设置触控区域前后，在游戏内点击相同区域时的trace信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/_BgF63UJTne1TCW-4H-CYA/zh-cn_image_0000002798152648.png?HW-CC-KV=V1&HW-CC-Date=20261130T072733Z&HW-CC-Expire=31536000000&HW-CC-Sign=F3C62C5E4C6C61D376CF9F0BC83F9ED229F142F3D6681DA063AD43F227182715)
3. 采集结束后，点击"查看Trace"查看采集的trace文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/hQL2JvEBTUu67faPpBFZbw/zh-cn_image_0000002797992720.png?HW-CC-KV=V1&HW-CC-Date=20261130T072733Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C5588D192CBD10CCAB8E582DD9500C4AF758C6D2093C745A30E212D678095A1)
4. 在trace文件内搜索"thp"，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/AzErm0MaRxa9vUdvUECXpg/zh-cn_image_0000002826632587.png?HW-CC-KV=V1&HW-CC-Date=20261130T072733Z&HW-CC-Expire=31536000000&HW-CC-Sign=BBC74798E01B8BE09439C1B181F970228C56B81D7C28FB33648F305345E9CD53)打开对应的进程，并点击thp旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/tBFxMzgQQeiu5FiWIDQ2kw/zh-cn_image_0000002826512645.png?HW-CC-KV=V1&HW-CC-Date=20261130T072733Z&HW-CC-Expire=31536000000&HW-CC-Sign=43845054AB59857C464D8A0DCA0BB141DF7AF8ECA6A272020B4D39ED4EB96531)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/eb9Mx2HeS_m4NBg2id6EWQ/zh-cn_image_0000002798152650.png?HW-CC-KV=V1&HW-CC-Date=20261130T072733Z&HW-CC-Expire=31536000000&HW-CC-Sign=56CF5469685140C80A483E4A18AD68ECA584723588507F4C3E4612985D01B9BC)
5. 在trace文件内搜索"aptouch_daemon"，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/b36k31Y7RpS6E-K0iYogrw/zh-cn_image_0000002826632587.png?HW-CC-KV=V1&HW-CC-Date=20261130T072733Z&HW-CC-Expire=31536000000&HW-CC-Sign=F6A6CDBFBA537A01D50BA4FA7FD739E9FB839E2A4C26C4E2DCECA524FBE52488)打开对应的进程，并点击aptouch_daemon旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/r_YcOLdRRlGuNqQvnVDEtg/zh-cn_image_0000002826512645.png?HW-CC-KV=V1&HW-CC-Date=20261130T072733Z&HW-CC-Expire=31536000000&HW-CC-Sign=FDDE1A51CF117EF135D4546525C305A64B9337A14F2128F880802599A1988943)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/kGbVaMKUR6KGzS6EuKl_2Q/zh-cn_image_0000002797992722.png?HW-CC-KV=V1&HW-CC-Date=20261130T072733Z&HW-CC-Expire=31536000000&HW-CC-Sign=D1C0A512DCFD14CB7201AA42759C2EFE000C15D4F49CEF217309945026DBA306)
6. 在trace文件内搜索"mmi_service"，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/TDTPkInWTFy4VyLTQ2jTfA/zh-cn_image_0000002826632587.png?HW-CC-KV=V1&HW-CC-Date=20261130T072733Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD39F5CA9B967B14CE36142D066920502403B896458DA59DB0372051702086F5)打开对应的进程，并点击mmi_service旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/w7jYloZlRAmRpH7MkyK83g/zh-cn_image_0000002826512645.png?HW-CC-KV=V1&HW-CC-Date=20261130T072733Z&HW-CC-Expire=31536000000&HW-CC-Sign=9FE40FF90DC73E28554DEEBFA4AD1EF9CAA6365ED77356ED2769C1923A706E7C)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/_8aJmo_vRTqmHTLTE7UF2w/zh-cn_image_0000002826632589.png?HW-CC-KV=V1&HW-CC-Date=20261130T072733Z&HW-CC-Expire=31536000000&HW-CC-Sign=06845AFA466D9D187731AC550A53758752993834828C91F0BC1A0D1E64C773BF)
7. 展开测试游戏的包名，并点击游戏包名和touchEventDispatch旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8/v3/1pJEsXJFRhWDohQQ7oMpaw/zh-cn_image_0000002826512645.png?HW-CC-KV=V1&HW-CC-Date=20261130T072733Z&HW-CC-Expire=31536000000&HW-CC-Sign=7D3B2992E0C34CEED1ED3FD062098B5EF67886E4A6C04B338A67F0B0C4D7496A)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/tZPeTVnhSzarWOee6Ir23g/zh-cn_image_0000002826512647.png?HW-CC-KV=V1&HW-CC-Date=20261130T072733Z&HW-CC-Expire=31536000000&HW-CC-Sign=353C4AAAF91AB0B66AD05EAC5044DCE238B0C8757C84F6D6B4E4E977D311C83C)
8. 通过对比设置触控区域前后从出现thp信号到mmi响应的时间，即可验证设置触控区域的效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/zR1lJfOIT4KwD7UMuCUTnQ/zh-cn_image_0000002798152652.png?HW-CC-KV=V1&HW-CC-Date=20261130T072733Z&HW-CC-Expire=31536000000&HW-CC-Sign=C5E94326FC40C4D4DA9A6BFD5BF324B761A379A784B66DD79CEA380551BBFAC2)


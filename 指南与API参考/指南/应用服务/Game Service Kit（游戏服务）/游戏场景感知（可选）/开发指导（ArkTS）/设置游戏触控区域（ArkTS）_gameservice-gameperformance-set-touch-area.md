# 设置游戏触控区域（ArkTS）

从API版本26.0.1开始，游戏场景感知服务支持触控区域优化设置触控区域能力。通过传入游戏触控区域信息，优化游戏跟手性，提升游戏触控响应速度。

## 业务流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/8dqPUglCSpWmD_GTZvnMhQ/zh-cn_image_0000002805986408.png?HW-CC-KV=V1&HW-CC-Date=20261215T061723Z&HW-CC-Expire=31536000000&HW-CC-Sign=9D3D4FF22679F13C8B791D67AF50ED8D5368BA9D40FC4C828958485E3657E99F)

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/-JOfshJCS5-dFTtOUoEj7w/zh-cn_image_0000002834466089.png?HW-CC-KV=V1&HW-CC-Date=20261215T061723Z&HW-CC-Expire=31536000000&HW-CC-Sign=B1969AB4DD0B04F216A64941A8971FFC0BD1297AD8545B2F1998CFF589E0104E)
3. 采集结束后，点击"查看Trace"查看采集的trace文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/cpAmfwJuQsSBy2iCvc9IgA/zh-cn_image_0000002806146338.png?HW-CC-KV=V1&HW-CC-Date=20261215T061723Z&HW-CC-Expire=31536000000&HW-CC-Sign=F7EBAE6ECED07308B07FC9D567E82DEE0237BAE1888A86358827B85C4CCA70FF)
4. 在trace文件内搜索"thp"，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/bM4AnTniQcWN0bKxAcF0lw/zh-cn_image_0000002834386097.png?HW-CC-KV=V1&HW-CC-Date=20261215T061723Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B10A1E0F82371A9A53D0241FC1595572096F0B3637CBB808FA0BDEAEF17673A)打开对应的进程，并点击thp旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/GDhFRdslSaOUTBUjIA6YJQ/zh-cn_image_0000002805986410.png?HW-CC-KV=V1&HW-CC-Date=20261215T061723Z&HW-CC-Expire=31536000000&HW-CC-Sign=FE98AC84B6BB2CCEEB586EE4EE93B6F58E92289FD0E435B22DB5F873F32EAC97)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/JbGQLsTVQom1pu4SVulSSg/zh-cn_image_0000002834466091.png?HW-CC-KV=V1&HW-CC-Date=20261215T061723Z&HW-CC-Expire=31536000000&HW-CC-Sign=36E5A275362EE402DB03A4DBF5E410572C8B3D5C433510797B6CD0AF2F41D5F6)
5. 在trace文件内搜索"aptouch_daemon"，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/aS1zUh_vTp-PuW1wrS5QSw/zh-cn_image_0000002834386097.png?HW-CC-KV=V1&HW-CC-Date=20261215T061723Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C79511477CC7A1B1D8D217AE2F2E3FDAF69D981DAC9C1DF7DC4F5A4D3427A4C)打开对应的进程，并点击aptouch_daemon旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/HTXkWalQTvmNO_RvDzQkSA/zh-cn_image_0000002805986410.png?HW-CC-KV=V1&HW-CC-Date=20261215T061723Z&HW-CC-Expire=31536000000&HW-CC-Sign=E10CBF69C5F3934CFE0DE09D56692824ADE48F1C4BCB53B0C4D47BA98681CC3D)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/R0De7XH0S1KUWV3edoVR0g/zh-cn_image_0000002806146340.png?HW-CC-KV=V1&HW-CC-Date=20261215T061723Z&HW-CC-Expire=31536000000&HW-CC-Sign=1FCAD5F745641008A9BCC6ACC159BC81585AF8F30C9455E08A6C3B0AD281C147)
6. 在trace文件内搜索"mmi_service"，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/08/v3/Fv1VqsjARl6UA_hnD_hgtw/zh-cn_image_0000002834386097.png?HW-CC-KV=V1&HW-CC-Date=20261215T061723Z&HW-CC-Expire=31536000000&HW-CC-Sign=C3D366B2F82DC4BD5F4821CA56542BDDE331753C8922062DD5040C238AD9C0CE)打开对应的进程，并点击mmi_service旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/68Rsget7Tc-i3XaXuFFbtw/zh-cn_image_0000002805986410.png?HW-CC-KV=V1&HW-CC-Date=20261215T061723Z&HW-CC-Expire=31536000000&HW-CC-Sign=939153B127B78C98E083FC22CC7051B54CF534728DBBA29158198F5CBE2747F2)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/D2erDGKRRY-g-VMoFlRvoQ/zh-cn_image_0000002834386099.png?HW-CC-KV=V1&HW-CC-Date=20261215T061723Z&HW-CC-Expire=31536000000&HW-CC-Sign=D8A1E6EB0E564FC9F23628621727D6C9A92429968A374BB61472BD4BABEB0A6E)
7. 展开测试游戏的包名，并点击游戏包名和touchEventDispatch旁的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5/v3/vyyaj6jeSMiotidzx9fo9w/zh-cn_image_0000002805986410.png?HW-CC-KV=V1&HW-CC-Date=20261215T061723Z&HW-CC-Expire=31536000000&HW-CC-Sign=01E104A25EDD62D7DBFAFB964134AD92D441710CEAD70EFD5B707E1D45A2745E)进行标记。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/iCOa27NpT1KmjNwYFhTeHA/zh-cn_image_0000002805986412.png?HW-CC-KV=V1&HW-CC-Date=20261215T061723Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE96FB672E2495E5C04BD4F4F46A18579E777A1ACEF2585360C3ACB2F3F781C2)
8. 通过对比设置触控区域前后从出现thp信号到mmi响应的时间，即可验证设置触控区域的效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/aAQLSEBVQFygN2K7XxUiwg/zh-cn_image_0000002834466093.png?HW-CC-KV=V1&HW-CC-Date=20261215T061723Z&HW-CC-Expire=31536000000&HW-CC-Sign=A23A5D1A9AA4EE439C11B769938B5E47BF5444845120ECAAFDC5CF7A7515473A)


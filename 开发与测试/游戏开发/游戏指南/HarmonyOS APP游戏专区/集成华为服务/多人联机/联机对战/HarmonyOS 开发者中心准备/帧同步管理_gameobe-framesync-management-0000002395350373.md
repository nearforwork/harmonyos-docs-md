# 帧同步管理

一般来说，高帧率能提供更流畅和更逼真的游戏画面，但同时也会增加对端测的游戏运行性能要求。然而，对于一些画面刷新率不高的游戏，则不需要那么高的帧率。因此，联机对战服务提供了帧同步管理功能，支持您根据游戏使用需要对帧率进行修改设置。同时，还提供了自主选择是否开启录像以保存游戏内数据的功能。

## 前提条件

您已[开通联机对战服务](https://developer.huawei.com/consumer/cn/doc/games-guides/gameobe-enable-0000002395350369)。

## 操作步骤

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)，选择"应用管理"。
2. 点击应用名称右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/6A_ygDllRC68klc038IlBw/zh-cn_image_0000002794666551.png?HW-CC-KV=V1&HW-CC-Date=20261214T084233Z&HW-CC-Expire=31536000000&HW-CC-Sign=EFB3152AB188CA063942464BCEBAEA7360F93116756C258CAD509284F5F8266A)，在列表中选择您的游戏应用。

3. 在左侧导航栏中选择"开放能力配置 > 联机对战服务"或点击顶部搜索按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/yXv0xbRxRkywYAvc0ipAXA/zh-cn_image_0000002765396716.png?HW-CC-KV=V1&HW-CC-Date=20261214T084233Z&HW-CC-Expire=31536000000&HW-CC-Sign=36D7039B24685D4448AD636963FECE4F651608B28F059164AD75B7B4B686CB45)搜索"联机对战服务"，进入联机对战服务页面。

### 自动补帧

选择"帧同步管理"，设置是否开启"自动补帧"功能。 说明
>
> "自动补帧"默认为开启状态。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/S_si0rEURTiGwy2ILTHOXA/zh-cn_image_0000002395350749.png?HW-CC-KV=V1&HW-CC-Date=20261214T084233Z&HW-CC-Expire=31536000000&HW-CC-Sign=3BC825DBBAEB0C27BA2D6953D9498FCF4D1D5D25F80B634B8A3D93B15A16FBF4)

### 保存录像

在"帧同步管理"页面，设置是否开启"保存录像"功能。
> 说明
>
> "保存录像"默认为关闭状态。如开启保存，则默认只保存近7天的对局记录。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/HCw4F-fhRlG4Zoj2SBhQ8A/zh-cn_image_0000002361510944.png?HW-CC-KV=V1&HW-CC-Date=20261214T084233Z&HW-CC-Expire=31536000000&HW-CC-Sign=10CFA0968F2C7BB5D21009A3CECABBE9743A7BD27391E49C115392E9C841F4AA)

### 帧同步频率

在"帧同步管理"页面，点击"帧率设置"中房间对应"操作"列的"编辑"，设置"帧同步频率"，并点击"提交"。 说明
>
> 当前帧同步的帧率设置默认为20帧，您可以根据自己的游戏需要，在15帧~30帧范围内合理设置帧率，一般游戏建议您设置为15帧。帧率修改设置完成后实时生效，但已创建的房间仍使用原帧率。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/9v9-RY9uTc6thPnmjt84nA/zh-cn_image_0000002395190901.png?HW-CC-KV=V1&HW-CC-Date=20261214T084233Z&HW-CC-Expire=31536000000&HW-CC-Sign=18502C26BF5A0229AB875D5DA037924B578A58AB41EF796CCEA97AE065E9A7AA)


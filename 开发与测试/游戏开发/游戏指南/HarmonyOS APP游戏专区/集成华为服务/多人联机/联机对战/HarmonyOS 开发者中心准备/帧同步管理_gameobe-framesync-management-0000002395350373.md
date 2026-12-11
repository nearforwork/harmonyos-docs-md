# 帧同步管理

一般来说，高帧率能提供更流畅和更逼真的游戏画面，但同时也会增加对端测的游戏运行性能要求。然而，对于一些画面刷新率不高的游戏，则不需要那么高的帧率。因此，联机对战服务提供了帧同步管理功能，支持您根据游戏使用需要对帧率进行修改设置。同时，还提供了自主选择是否开启录像以保存游戏内数据的功能。

## 前提条件

您已[开通联机对战服务](https://developer.huawei.com/consumer/cn/doc/games-guides/gameobe-enable-0000002395350369)。

## 操作步骤

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)，选择"应用管理"。
2. 点击应用名称右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/6A_ygDllRC68klc038IlBw/zh-cn_image_0000002794666551.png?HW-CC-KV=V1&HW-CC-Date=20261211T004031Z&HW-CC-Expire=31536000000&HW-CC-Sign=A56FC85C9E63A143C2B3EA6915E2FC33F7EC31CB7B608C10E51C50DE925E49C2)，在列表中选择您的游戏应用。

3. 在左侧导航栏中选择"开放能力配置 > 联机对战服务"或点击顶部搜索按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/yXv0xbRxRkywYAvc0ipAXA/zh-cn_image_0000002765396716.png?HW-CC-KV=V1&HW-CC-Date=20261211T004031Z&HW-CC-Expire=31536000000&HW-CC-Sign=27DACF78C841E7FF48C4F03542CCF013235BFC4867761672EA91558C28FDC4AE)搜索"联机对战服务"，进入联机对战服务页面。

### 自动补帧

选择"帧同步管理"，设置是否开启"自动补帧"功能。 说明
>
> "自动补帧"默认为开启状态。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/S_si0rEURTiGwy2ILTHOXA/zh-cn_image_0000002395350749.png?HW-CC-KV=V1&HW-CC-Date=20261211T004031Z&HW-CC-Expire=31536000000&HW-CC-Sign=9BA317896AA9232FD6185829F14F6AD7A94E043A3922BDE0E31787EFB0AF3EB0)

### 保存录像

在"帧同步管理"页面，设置是否开启"保存录像"功能。
> 说明
>
> "保存录像"默认为关闭状态。如开启保存，则默认只保存近7天的对局记录。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/HCw4F-fhRlG4Zoj2SBhQ8A/zh-cn_image_0000002361510944.png?HW-CC-KV=V1&HW-CC-Date=20261211T004031Z&HW-CC-Expire=31536000000&HW-CC-Sign=21AEA8BF1683288AB5C87F2C83F9A3E45EA3282BD0FDCD7EAB934C02C758580A)

### 帧同步频率

在"帧同步管理"页面，点击"帧率设置"中房间对应"操作"列的"编辑"，设置"帧同步频率"，并点击"提交"。 说明
>
> 当前帧同步的帧率设置默认为20帧，您可以根据自己的游戏需要，在15帧~30帧范围内合理设置帧率，一般游戏建议您设置为15帧。帧率修改设置完成后实时生效，但已创建的房间仍使用原帧率。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/9v9-RY9uTc6thPnmjt84nA/zh-cn_image_0000002395190901.png?HW-CC-KV=V1&HW-CC-Date=20261211T004031Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D133B88A9A01563E516FC5BE0294A80CEB162E9A6D847503214801B3CC1B246)


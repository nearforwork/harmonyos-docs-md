# 服务管理

在服务管理页面，联机对战提供了当前服务状态展示、服务关闭及接入安全加固开启/关闭等功能。

## 前提条件

您已[开通联机对战服务](https://developer.huawei.com/consumer/cn/doc/games-guides/gameobe-enable-0000002395350369)。

## 操作步骤

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)，选择"应用管理"。
2. 点击应用名称右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c/v3/kdr46IHZT2iMArkVWwJ8gg/zh-cn_image_0000002765219124.png?HW-CC-KV=V1&HW-CC-Date=20261210T113232Z&HW-CC-Expire=31536000000&HW-CC-Sign=27CD53E2127F7414A3890C6521BAE2BF5653C37D3CC0ED53C22B8B1F5C8E9578)，在列表中选择您的游戏应用。

3. 在左侧导航栏中选择"开放能力配置 > 联机对战服务"或点击顶部搜索按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/ZQbtAeM6TJGiis-Pc-TZag/zh-cn_image_0000002765219126.png?HW-CC-KV=V1&HW-CC-Date=20261210T113232Z&HW-CC-Expire=31536000000&HW-CC-Sign=205104AAC75A349E54D076227391CBB1E5F1AFAA6EB832B46A2B50638D104C83)搜索"联机对战服务"，进入联机对战服务页面。

### 开启安全加固

开启安全加固功能，有助于增强服务的安全性。

1. 在联机对战服务管理页面，通过开关控件，选择开启安全加固功能。 说明
   >
   > 开启接入安全加固功能后，您还需要生成签名用于初始化SDK完成接入鉴权，具体请参见[使用签名初始化SDK](https://developer.huawei.com/consumer/cn/doc/games-guides/gameobe-signature-js-0000002395350417)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/Mx1X82niRw65iJ2jkwYsGg/zh-cn_image_0000002395190873.png?HW-CC-KV=V1&HW-CC-Date=20261210T113232Z&HW-CC-Expire=31536000000&HW-CC-Sign=C0F9326589189E6E404E7BCBE8A5F758F9AC1C11A1874F90D619D3C0388B6E06)
2. 在弹出的提示框中，点击"确定"。 注意
   >
   > 如需停止使用接入安全加固功能，可通过开关控件，关闭该功能。关闭接入安全加固功能后，您的数据安全会存在潜在风险，请谨慎操作。
3. 计算签名需要使用您的游戏私钥，请先前往"开放能力配置 > 游戏服务"开通游戏服务，并记录下"游戏私钥"信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/JWdmZG-ESwm01NXlBD6mIw/zh-cn_image_0000002794577619.png?HW-CC-KV=V1&HW-CC-Date=20261210T113232Z&HW-CC-Expire=31536000000&HW-CC-Sign=C55FCED402C363529858186E8579DB0403AA1BA4D5D2AD13B61573C3865A5C68)

### 关闭服务

> 注意
>
> 关闭服务后，联机对战服务将立即停止，但游戏中的玩家在结束游戏前仍可继续进行对战。同时，关闭服务将会导致您的配置信息丢失，请您谨慎操作。

1. 在联机对战服务管理页面，通过开关控件，选择关闭服务。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/Ix9eQ_UgQfuDXhT0myzHUw/zh-cn_image_0000002395350737.png?HW-CC-KV=V1&HW-CC-Date=20261210T113232Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E240D9BF44B1978174351FE7B453EAC332551556FFE07EC13DE6D5A570DDBD2)

2. 在弹出的确认框中，点击"确定"。


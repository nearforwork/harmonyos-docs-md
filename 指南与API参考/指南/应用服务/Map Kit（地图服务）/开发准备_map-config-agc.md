# 开发准备

请优先[开通地图服务](#开通地图服务)后，再参考"[应用开发准备](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/application-dev-overview)"完成基本准备工作，然后再继续进行以下开发活动。
> 说明
>
> * 从HarmonyOS 5.0.2(14)版本开始，开发者无需配置公钥指纹和Client ID。
>
> * 从DevEco Studio 6.0.0 Beta5版本开始，支持在DevEco Studio中开通地图服务。

## 开通地图服务

Map Kit提供2种方式开通地图服务：

* 通过DevEco Studio开通地图服务。

* 通过HarmonyOS 开发者中心网站开通地图服务。

方式一：通过DevEco Studio开通地图服务

1. 登录DevEco Studio应用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/0V9M_S_iQq6ADqkErtZaEA/zh-cn_image_0000002801148242.png?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=F294505D46E0941C616747A3C2CCF94E8522A02ED32D4D1E18701D1E26F44A17)
2. 选择文件，点击项目结构。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/08/v3/xv3SmKUeQOe4ydV9rOCMmg/zh-cn_image_0000002829708097.png?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=375F22267C7A8F1C533F4EADA7E2557E0DE92E7D17D5D0B3C0C50735A8422B2D)
3. 进入"Signing Configs"页面，点击"Enable open capabilities"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/ZHHOfebySFCJ5_PpJAYQKg/zh-cn_image_0000002829748039.png?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=73D9B048EACE6B2FC496BB80C72060FB11AF7726C3C26B912BA57CAAA2F841FA)
4. 勾选"Map Kit"选项，点击"OK"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/NOrUxP5kQQ-w1Pbwbtyfog/zh-cn_image_0000002801308184.png?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=903BA723970B69EDD736355D2256469D9DF8ABA10AF28178318AB8B9C3438AD5)
5. 选择"Apply"应用地图服务配置，点击"OK"完成地图服务配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/HsRv05ZxQvi3taTldz_7gA/zh-cn_image_0000002801148244.png?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F9AE7158D38F20AF378FFBE161A342ED34AE4B2BFB020ECE00EEBA92E62C872)

方式二：通过HarmonyOS 开发者中心网站开通地图服务。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)网站，选择"应用管理"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/qnr4D_TgSWiFejKtN_V8IQ/zh-cn_image_0000002829708099.jpg?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=A3F4803B1B88CFDE33C0CAC06046A5B60BF2E81D24A26C705F010EB5A5F1CB68)
2. 选择开放能力管理，找到"地图服务"开关，打开开关。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/WZyM6sbuQBm5xBEpEixv2Q/zh-cn_image_0000002829748041.jpg?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F3B4A44110F44999BA5030719B97467229B9C7DE78320814E4677031A8FA7B6)
3. 确认已经开启"地图服务"开放能力，并完成签名。

   * 调试阶段必须[申请调试证书](https://developer.huawei.com/consumer/cn/doc/app/agc-help-add-debugcert-0000001914263178)、[注册设备](https://developer.huawei.com/consumer/cn/doc/app/agc-help-add-device-0000002283189937)、开启"地图服务"后重新[申请调试Profile文件](https://developer.huawei.com/consumer/cn/doc/app/agc-help-debug-profile-0000002248181278)，并完成[手动签名](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-signing-manual)。
   * 发布前请确保开通地图服务，然后请参考[发布应用](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-publish-app)。 说明
     >
     > 若使用原有的Profile文件，请确保在申请Profile文件之前已开启"地图服务"。


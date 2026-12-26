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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/Kf65yMplS5yZ95Q4yBfIPg/zh-cn_image_0000002843778871.png?HW-CC-KV=V1&HW-CC-Date=20261225T101705Z&HW-CC-Expire=31536000000&HW-CC-Sign=EAFBEB7E790D01C4081EB890D3A04EA5F348CEE733C36A1768136BBCE6DFBE02)
2. 选择文件，点击项目结构。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/wi70ducqQXGn-pUhCHVkoQ/zh-cn_image_0000002815739080.png?HW-CC-KV=V1&HW-CC-Date=20261225T101705Z&HW-CC-Expire=31536000000&HW-CC-Sign=F6B07533E35A182715F5F69FCC925DBC86068F8B10EA3B8C69B718F945D1A93F)
3. 进入"Signing Configs"页面，点击"Enable open capabilities"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/eKzNGooJQWeCkNW3IUlYtQ/zh-cn_image_0000002815579110.png?HW-CC-KV=V1&HW-CC-Date=20261225T101705Z&HW-CC-Expire=31536000000&HW-CC-Sign=7541F0C64C7D255FEB83506CC9A77F628D2AB7DA3A7470C934401EB4CFE3069B)
4. 勾选"Map Kit"选项，点击"OK"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/m7US_gZdSVeMsBQ-cOQDhw/zh-cn_image_0000002843858853.png?HW-CC-KV=V1&HW-CC-Date=20261225T101705Z&HW-CC-Expire=31536000000&HW-CC-Sign=3DE0856CD2892336C3F2C328999D9476C175CB836EF89B3F0CA1072AAF1B5FE3)
5. 选择"Apply"应用地图服务配置，点击"OK"完成地图服务配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/yjlXT-1lTCCO5zVZfHf4ag/zh-cn_image_0000002843778873.png?HW-CC-KV=V1&HW-CC-Date=20261225T101705Z&HW-CC-Expire=31536000000&HW-CC-Sign=44395F1D7DBBE14D007CF82A63707CBC9239A93E730265FC1EA40FEC1C0CC791)

方式二：通过HarmonyOS 开发者中心网站开通地图服务。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)网站，选择"应用管理"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/ZSbryuTXRP6pMCFL6xcrlw/zh-cn_image_0000002815739082.jpg?HW-CC-KV=V1&HW-CC-Date=20261225T101705Z&HW-CC-Expire=31536000000&HW-CC-Sign=A5102492B0F62A20656F6D1CF9D50206CE1099B5C189E53974436345F7BFA4A2)
2. 选择开放能力管理，找到"地图服务"开关，打开开关。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/Xk6bAW9PTUu7OzT58gta_A/zh-cn_image_0000002815579112.jpg?HW-CC-KV=V1&HW-CC-Date=20261225T101705Z&HW-CC-Expire=31536000000&HW-CC-Sign=F917AE9EE4675D52EA9A1B027D5EFD243FC070F787BD6DD4FD06A9A0FF3D1CB2)
3. 确认已经开启"地图服务"开放能力，并完成签名。

   * 调试阶段必须[申请调试证书](https://developer.huawei.com/consumer/cn/doc/app/agc-help-add-debugcert-0000001914263178)、[注册设备](https://developer.huawei.com/consumer/cn/doc/app/agc-help-add-device-0000002283189937)、开启"地图服务"后重新[申请调试Profile文件](https://developer.huawei.com/consumer/cn/doc/app/agc-help-debug-profile-0000002248181278)，并完成[手动签名](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-signing-manual)。
   * 发布前请确保开通地图服务，然后请参考[发布应用](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-publish-app)。 说明
     >
     > 若使用原有的Profile文件，请确保在申请Profile文件之前已开启"地图服务"。


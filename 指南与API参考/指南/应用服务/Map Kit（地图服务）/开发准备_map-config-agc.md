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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/fWTds8TqTNmnSe9rI1QHlg/zh-cn_image_0000002840745973.png?HW-CC-KV=V1&HW-CC-Date=20261221T083100Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C0BBE145828405E8760CED4101776EA85944B4D8C7995755FE21EABB662D600)
2. 选择文件，点击项目结构。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/qXrnsyH6STeAo2UyMl-Ndw/zh-cn_image_0000002840625983.png?HW-CC-KV=V1&HW-CC-Date=20261221T083100Z&HW-CC-Expire=31536000000&HW-CC-Sign=04A172826EC9903CEFBB6B5B01BB28CAF43B0C0D2EB1D616472EB9718C448778)
3. 进入"Signing Configs"页面，点击"Enable open capabilities"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/sRUnlcHpRH206TgCv-6-NQ/zh-cn_image_0000002812586128.png?HW-CC-KV=V1&HW-CC-Date=20261221T083100Z&HW-CC-Expire=31536000000&HW-CC-Sign=3134764C45AD4CD135FB9E73AA38DC6D21B5E4F67FDCA5BA7FB67417C3D9CD3B)
4. 勾选"Map Kit"选项，点击"OK"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/Y9D-gHuARIew8pboCACUag/zh-cn_image_0000002812746132.png?HW-CC-KV=V1&HW-CC-Date=20261221T083100Z&HW-CC-Expire=31536000000&HW-CC-Sign=A907FC69C87D7744E9A8ADA0A0DA834ECD89903F846B5849AAD15895582378E8)
5. 选择"Apply"应用地图服务配置，点击"OK"完成地图服务配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/wzLRbn1KSq2ecPaPq6n9cQ/zh-cn_image_0000002840745975.png?HW-CC-KV=V1&HW-CC-Date=20261221T083100Z&HW-CC-Expire=31536000000&HW-CC-Sign=A5DE0BECDBAD704BF8CA74D2AF3471D320DDCF84D443E79BF88B74725450DC95)

方式二：通过HarmonyOS 开发者中心网站开通地图服务。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)网站，选择"应用管理"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/ShupJZTwRqiKUckGaiJr9w/zh-cn_image_0000002840625985.jpg?HW-CC-KV=V1&HW-CC-Date=20261221T083100Z&HW-CC-Expire=31536000000&HW-CC-Sign=398C475EF98F48E4DB7837078625B85269FEF706C42BAC159B229421C47B3BBC)
2. 选择开放能力管理，找到"地图服务"开关，打开开关。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/NLJkuB3RR4W8_Rso5IwjhA/zh-cn_image_0000002812586130.jpg?HW-CC-KV=V1&HW-CC-Date=20261221T083100Z&HW-CC-Expire=31536000000&HW-CC-Sign=443906FFCF70BE256ED58E16DA271DBEBDD657ADE151EE231600B82FA759F372)
3. 确认已经开启"地图服务"开放能力，并完成签名。

   * 调试阶段必须[申请调试证书](https://developer.huawei.com/consumer/cn/doc/app/agc-help-add-debugcert-0000001914263178)、[注册设备](https://developer.huawei.com/consumer/cn/doc/app/agc-help-add-device-0000002283189937)、开启"地图服务"后重新[申请调试Profile文件](https://developer.huawei.com/consumer/cn/doc/app/agc-help-debug-profile-0000002248181278)，并完成[手动签名](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-signing-manual)。
   * 发布前请确保开通地图服务，然后请参考[发布应用](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-publish-app)。 说明
     >
     > 若使用原有的Profile文件，请确保在申请Profile文件之前已开启"地图服务"。


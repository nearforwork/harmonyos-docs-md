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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/7ze2v0ghSKOKi2gxT6npAQ/zh-cn_image_0000002838484909.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=D4EC2A5B92B83F6D69D3EF775F82C5D03C5522690BF8BADA03375917B016CBC2)
2. 选择文件，点击项目结构。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/6Msq8fJ7QA62cvKUyV7cRQ/zh-cn_image_0000002810364982.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=8B353E675D91B4250F35BDF2BB7178BEB8098C09490F70187735C0BEB5AD5879)
3. 进入"Signing Configs"页面，点击"Enable open capabilities"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/01/v3/OQRWjqz3QXK6QptpFQnFWA/zh-cn_image_0000002838524881.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=660EBFD6A77C15B71104CEA9B63721249591D027750B232D1AC807F9FC8F149C)
4. 勾选"Map Kit"选项，点击"OK"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/VAIoYOtLQT26gJFSqf62xw/zh-cn_image_0000002810524978.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=911A52DEAD427442E02116A4DD18CFDCCEAA653BE661E2574AA7C660ABE9826D)
5. 选择"Apply"应用地图服务配置，点击"OK"完成地图服务配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/f1LQe8ZCRkepi9CrqC-Qvw/zh-cn_image_0000002838484911.png?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=3062ACBA37543702175A1FF8CABE3A7162FEC45D2664248C91E31E2180935A1E)

方式二：通过HarmonyOS 开发者中心网站开通地图服务。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)网站，选择"应用管理"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/Kp2DkCgAQxejxpPbz8O3tA/zh-cn_image_0000002810364984.jpg?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA2CA3F6C5FEC21762C8292832A6939C1AB3F8F7909CE1B14E96F592F53491B5)
2. 选择开放能力管理，找到"地图服务"开关，打开开关。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/XMM4j60SR46dUItd4wa_mA/zh-cn_image_0000002838524883.jpg?HW-CC-KV=V1&HW-CC-Date=20261217T121130Z&HW-CC-Expire=31536000000&HW-CC-Sign=0FE17143AFF382BD6CB5E4194EE244C21BD23C0464C7EFB2B42BBA6990734522)
3. 确认已经开启"地图服务"开放能力，并完成签名。

   * 调试阶段必须[申请调试证书](https://developer.huawei.com/consumer/cn/doc/app/agc-help-add-debugcert-0000001914263178)、[注册设备](https://developer.huawei.com/consumer/cn/doc/app/agc-help-add-device-0000002283189937)、开启"地图服务"后重新[申请调试Profile文件](https://developer.huawei.com/consumer/cn/doc/app/agc-help-debug-profile-0000002248181278)，并完成[手动签名](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-signing-manual)。
   * 发布前请确保开通地图服务，然后请参考[发布应用](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-publish-app)。 说明
     >
     > 若使用原有的Profile文件，请确保在申请Profile文件之前已开启"地图服务"。


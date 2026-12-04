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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/XdVQdytUTvqMeIi4AJevFg/zh-cn_image_0000002797992824.png?HW-CC-KV=V1&HW-CC-Date=20261130T072730Z&HW-CC-Expire=31536000000&HW-CC-Sign=FAA808FD7EB2A533A27F3FFBF6C199C54A295162B1716AA4AA07F5EFC69CA92E)
2. 选择文件，点击项目结构。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/6UTuQXsVTNykORY8ImChfQ/zh-cn_image_0000002826632691.png?HW-CC-KV=V1&HW-CC-Date=20261130T072730Z&HW-CC-Expire=31536000000&HW-CC-Sign=F5B7396F48F0B2879A736DF09E965D670060EF66C26086A6213DF30F5A389DBC)
3. 进入"Signing Configs"页面，点击"Enable open capabilities"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9/v3/9rM74Xn0S3eZj50Yl5BarA/zh-cn_image_0000002826512749.png?HW-CC-KV=V1&HW-CC-Date=20261130T072730Z&HW-CC-Expire=31536000000&HW-CC-Sign=7ACC7C0FBE2B15465F4F02F40CBD2EB793C523699857C2BB2F442BB1BB22EEE9)
4. 勾选"Map Kit"选项，点击"OK"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/emHVOHsXRdyn1e0yuNLBPA/zh-cn_image_0000002798152754.png?HW-CC-KV=V1&HW-CC-Date=20261130T072730Z&HW-CC-Expire=31536000000&HW-CC-Sign=B67C194A30C3D49CFA3CC56954BFFD5844892AD1EC3D595619BAC3ED2691154C)
5. 选择"Apply"应用地图服务配置，点击"OK"完成地图服务配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/wDxmPk38QpCIUh3A1Ihxwg/zh-cn_image_0000002797992826.png?HW-CC-KV=V1&HW-CC-Date=20261130T072730Z&HW-CC-Expire=31536000000&HW-CC-Sign=38EA5A9D0E4E6910A8B41D6CA651854EF5C4C1B3F08E5B94B8B4994E88607C2D)

方式二：通过HarmonyOS 开发者中心网站开通地图服务。

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/)网站，选择"应用管理"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/45bFl9JoS12llH9k20s6pw/zh-cn_image_0000002826632693.jpg?HW-CC-KV=V1&HW-CC-Date=20261130T072730Z&HW-CC-Expire=31536000000&HW-CC-Sign=B6650F7BAA0F69CD6B24A6D4F4E96D6BF0C58CEC2772A527060CEF08C57C9DB2)
2. 选择开放能力管理，找到"地图服务"开关，打开开关。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/z3ZiD5kBR9uxmWXYMDiXuA/zh-cn_image_0000002826512751.jpg?HW-CC-KV=V1&HW-CC-Date=20261130T072730Z&HW-CC-Expire=31536000000&HW-CC-Sign=11BDAA04F48DAD206E4C7BDE2AD89048293C89F7B5677B315EBB2EF810440051)
3. 确认已经开启"地图服务"开放能力，并完成签名。

   * 调试阶段必须[申请调试证书](https://developer.huawei.com/consumer/cn/doc/app/agc-help-add-debugcert-0000001914263178)、[注册设备](https://developer.huawei.com/consumer/cn/doc/app/agc-help-add-device-0000002283189937)、开启"地图服务"后重新[申请调试Profile文件](https://developer.huawei.com/consumer/cn/doc/app/agc-help-debug-profile-0000002248181278)，并完成[手动签名](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-signing-manual)。
   * 发布前请确保开通地图服务，然后请参考[发布应用](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-publish-app)。 说明
     >
     > 若使用原有的Profile文件，请确保在申请Profile文件之前已开启"地图服务"。


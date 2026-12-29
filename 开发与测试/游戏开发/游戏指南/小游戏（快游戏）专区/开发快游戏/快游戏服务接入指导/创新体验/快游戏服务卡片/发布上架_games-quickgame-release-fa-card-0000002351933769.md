# 发布上架

在真机设备上反复验证功能后，您可以正式在HarmonyOS 开发者中心上架元服务，并分发至服务中心，为用户提供对应的游戏服务。

## 配置签名信息

在DevEco Studio中配置工程的数字签名信息可以保证元服务的完整性和安全性。正式上架元服务仅支持手动签名方式，您需要手动申请并填写证书、文件信息，详细配置步骤请参见[手动配置签名信息](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-signing-manual)。

## 选择build Variants

打正式发布包前，请在DevEco Studio界面左下角选择"build Variants"，选择"release"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/ufy7BBEaSb2Ys_Xet_vuSA/zh-cn_image_0000002366335594.png?HW-CC-KV=V1&HW-CC-Date=20261229T054031Z&HW-CC-Expire=31536000000&HW-CC-Sign=5490006C3564E91339E39FB45EA1CC82ABF7A0AC2017EBED307C51B73E8D9929)

## 编译构建

1. 编译构建是将元服务的源代码、资源文件等打包成可以发布的APP上架包。菜单栏选择"Build > Build APP(s)"进行构建APP软件包。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/kK9I06q3QRyZx2gOjP9pwA/zh-cn_image_0000002399695525.png?HW-CC-KV=V1&HW-CC-Date=20261229T054031Z&HW-CC-Expire=31536000000&HW-CC-Sign=75F1BC5E7AE8BE5FE64B6CBF302DA5DE99BC1C03FB6E2DD6B65946A52CEA06CD)

2. 工程目录结构切换为"project"视图后，APP包体存放至工程的"build"文件夹下。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/SkxQLYo5SgaqDps_v9IleQ/zh-cn_image_0000002366175710.png?HW-CC-KV=V1&HW-CC-Date=20261229T054031Z&HW-CC-Expire=31536000000&HW-CC-Sign=225C427DBBE83B69076EC9C90D35010D372AE17812C00FC737D07A7C173EA449)

   > 说明
   >
   > APP正式包仅做上架使用，无法本地安装。

## 上架元服务

前往[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)配置并上架元服务。详细流程请参见[上架元服务](https://developer.huawei.com/consumer/cn/doc/app/agc-help-harmonyos-releaseservice-0000001946273965)。
> 注意
>
> 上架时请注意，元服务的**应用图标**位置请上传按照216*216尺寸模板设计的元服务图标。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/0LeddSjVSlu9lsdJ3E7nDA/zh-cn_image_0000002399815405.png?HW-CC-KV=V1&HW-CC-Date=20261229T054031Z&HW-CC-Expire=31536000000&HW-CC-Sign=067866D7680C3C6F582C301647A7EDFEA4DAA7085B390C6525C2A71940085FCB)


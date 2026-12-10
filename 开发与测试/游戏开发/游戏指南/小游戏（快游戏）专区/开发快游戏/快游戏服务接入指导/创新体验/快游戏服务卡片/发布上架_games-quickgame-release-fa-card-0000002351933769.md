# 发布上架

在真机设备上反复验证功能后，您可以正式在HarmonyOS 开发者中心上架元服务，并分发至服务中心，为用户提供对应的游戏服务。

## 配置签名信息

在DevEco Studio中配置工程的数字签名信息可以保证元服务的完整性和安全性。正式上架元服务仅支持手动签名方式，您需要手动申请并填写证书、文件信息，详细配置步骤请参见[手动配置签名信息](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-signing-manual)。

## 选择build Variants

打正式发布包前，请在DevEco Studio界面左下角选择"build Variants"，选择"release"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/ufy7BBEaSb2Ys_Xet_vuSA/zh-cn_image_0000002366335594.png?HW-CC-KV=V1&HW-CC-Date=20261210T113232Z&HW-CC-Expire=31536000000&HW-CC-Sign=844F60F16350F04F675DC33E4F398D915F6817EEAE11E4412887F3241B9FDD76)

## 编译构建

1. 编译构建是将元服务的源代码、资源文件等打包成可以发布的APP上架包。菜单栏选择"Build > Build APP(s)"进行构建APP软件包。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/kK9I06q3QRyZx2gOjP9pwA/zh-cn_image_0000002399695525.png?HW-CC-KV=V1&HW-CC-Date=20261210T113232Z&HW-CC-Expire=31536000000&HW-CC-Sign=FC3E25C1BD8A2C6DCA3A763A004E98DC25D66FB071A85E312C138DBC20391761)

2. 工程目录结构切换为"project"视图后，APP包体存放至工程的"build"文件夹下。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/SkxQLYo5SgaqDps_v9IleQ/zh-cn_image_0000002366175710.png?HW-CC-KV=V1&HW-CC-Date=20261210T113232Z&HW-CC-Expire=31536000000&HW-CC-Sign=AF980B9ED9F13485DDB29DB892EA6DC8381CB8B88CA707D29F13913B0152CD9C)

   > 说明
   >
   > APP正式包仅做上架使用，无法本地安装。

## 上架元服务

前往[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)配置并上架元服务。详细流程请参见[上架元服务](https://developer.huawei.com/consumer/cn/doc/app/agc-help-harmonyos-releaseservice-0000001946273965)。
> 注意
>
> 上架时请注意，元服务的**应用图标**位置请上传按照216*216尺寸模板设计的元服务图标。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/0LeddSjVSlu9lsdJ3E7nDA/zh-cn_image_0000002399815405.png?HW-CC-KV=V1&HW-CC-Date=20261210T113232Z&HW-CC-Expire=31536000000&HW-CC-Sign=72BBDFF032AD64EF091F158ECDEC4A5D546467DA0A03459FE14C9346741BB41F)

